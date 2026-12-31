# Store Logistics Video Session Recordings — Expiring Links With Recoverable Chat Delivery

TL;DR: Store the video session recording in your own private bucket, then have an authenticated Express handler issue an expiring playback link. For logistics chat rooms that must survive reconnects, fan out a stable recording reference. Issue the link when an authorized dispatcher actually requests playback. Keep retention under your control and schedule deletion separately.

The useful delivery guarantee is that a reconnecting dispatcher can discover the handoff recording and request fresh access. Delivering a socket event containing an expired URL doesn't meet that requirement. This build note uses Node.js, Express, and private object storage to show the access boundary; the chat application must supply the durable timeline around it.

## What must survive a dispatcher reconnect?

The recording reference must survive. The playback credential should expire.

Consider an illustrative shipment room, `shipment-482`, with a completed video handoff. Its durable announcement should identify the recording, the room, and an application-owned event position. It shouldn't carry a credential that a reconnecting client might discover only after that credential has expired. This is a proposed application contract, not a provider event schema.

The constraint that changes the choice is the offline recipient. Publishing once to everybody currently connected doesn't establish what an absent dispatcher can recover later. Define the acceptance condition around durable application state: after reconnect, an authorized dispatcher can discover the recording reference and request a new playback link. An expired link in a successfully replayed event fails that condition even if the event transport delivered every byte correctly. That distinction matters at fan-out, where receipt, replay, and permission to retrieve the recording are separate responsibilities.

Keep those boundaries explicit.

Owning the bucket gives the application control over retention and access. Presigned links supply temporary access instead of turning a copied vendor recording URL into the sharing mechanism. Link expiration isn't a deletion policy, though. Schedule deletion of the underlying recordings separately; recordings are the part of this feature that can grow fastest.

For a one-person SaaS, the revenue-per-hour question is which boundary deserves custom work. The room's authorization and recovery contract do. Storage signing is a good place to outsource the undifferentiated. Ship weekly, with a small access service whose behavior can be explained and checked.

## How can Express store a video session recording behind an expiring link?

The following Node.js example uses Express and an Amazon S3 bucket. It uploads an existing local recording before accepting requests, then exposes one application route for playback access. Recording capture and room messaging are inputs to this build.

Install `express`, `@aws-sdk/client-s3`, and `@aws-sdk/s3-request-presigner`; use `tsx` to run the TypeScript file, with `@types/express` and `@types/node` available for type checking. Configure AWS credentials through the SDK's credential chain and set `AWS_REGION`, `RECORDING_BUCKET`, `RECORDING_FILE`, and `PLAYBACK_SERVICE_TOKEN`. The bucket must have public access blocked, ACLs disabled through S3 Object Ownership, and no policy granting anonymous reads. The AWS identity needs permission to put and read the target object.

This intentionally serves one room. The bearer token authenticates a trusted room backend that has already checked the dispatcher's membership. Keep it on that backend. Never distribute this service token to browsers or treat possession of a recording identifier as authorization.

```ts
import express from "express";
import { readFile } from "node:fs/promises";
import { createHash, timingSafeEqual } from "node:crypto";
import { S3Client, PutObjectCommand, GetObjectCommand } from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";

function required(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing environment variable: ${name}`);
  return value;
}

async function main(): Promise<void> {
  const region = required("AWS_REGION");
  const bucket = required("RECORDING_BUCKET");
  const file = required("RECORDING_FILE");
  const serviceToken = required("PLAYBACK_SERVICE_TOKEN");
  const roomId = "shipment-482";
  const bytes = await readFile(file);
  const recordingId = createHash("sha256").update(bytes).digest("hex");
  const key = `rooms/${roomId}/recordings/${recordingId}.webm`;
  const s3 = new S3Client({ region, retryMode: "standard", maxAttempts: 4 });

  await s3.send(new PutObjectCommand({
    Bucket: bucket,
    Key: key,
    Body: bytes,
    ContentType: "video/webm"
  }));

  const expectedTokenHash = createHash("sha256").update(serviceToken).digest();
  const app = express();
  app.disable("x-powered-by");

  app.post("/recordings/:recordingId/link", async (req, res) => {
    res.setHeader("Cache-Control", "no-store");
    const authorization = req.get("authorization") ?? "";
    const token = authorization.startsWith("Bearer ")
      ? authorization.slice(7)
      : "";
    const suppliedTokenHash = createHash("sha256").update(token).digest();
    if (!timingSafeEqual(suppliedTokenHash, expectedTokenHash)) {
      res.status(401).json({ error: "Unauthorized" });
      return;
    }
    if (req.params.recordingId !== recordingId) {
      res.status(404).json({ error: "Recording not found" });
      return;
    }
    try {
      const expiresInSeconds = 300;
      const url = await getSignedUrl(s3, new GetObjectCommand({
        Bucket: bucket,
        Key: key
      }), { expiresIn: expiresInSeconds });
      res.json({ recordingId, roomId, url, expiresInSeconds });
    } catch (error) {
      console.error("Playback signing failed", error);
      res.status(502).json({ error: "Playback signing failed" });
    }
  });

  app.listen(3000, "127.0.0.1", () => {
    console.log(JSON.stringify({ roomId, recordingId, port: 3000 }));
  });
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

Use a WebM input file. Save the example as `recording-access.ts` and run it with `npx tsx recording-access.ts` after configuring the environment. The startup output supplies the recording identifier for the route. Call it with an explicit POST method and the backend service token; retrieve the returned URL with GET and without forwarding that token or any other backend authorization header. Terminate HTTPS at your application gateway before exposing the service beyond loopback.

The object remains private: the upload deliberately sends no object ACL, which is compatible with the required bucket configuration. This is signed-only playback. The content hash gives repeated uploads of the same bytes the same key; SDK retries therefore target the same logical artifact. Bucket versioning can still retain multiple physical versions, so include noncurrent versions in the retention policy if versioning is enabled. The SDK's standard retry configuration handles transient storage request failures; there is no custom HTTP retry loop here.

The trade-off is explicit. This pilot buffers the file in memory and uploads it on every process start. Use it for a bounded recording that fits the process memory budget; move ingestion into a streaming worker before accepting large files. Signing a URL doesn't confirm the object still exists, and a response reporting a 300-second lifetime isn't a promise that temporary AWS credentials will remain valid that long. Playback needs to account for deletion and credential expiry.

## Fan-out should carry identity and a recoverable event position

After storage completes, persist the recording reference in application state before attempting the room announcement. Give the announcement an application event ID and let clients deduplicate by that ID. A reconnect should resume from an application cursor or reload the authoritative room timeline; choose a transport only after checking how its documented recovery window fits that contract. These are design requirements, not a blanket assertion that every provider supplies durable replay.

The sharp edge is the gap between persistence and publish. A process can stop after saving a recording reference but before announcing it. A transactional outbox is one way to make the pending announcement recoverable alongside the application's state change. A worker can retry publication, while clients tolerate repeated announcements. Idempotent storage writes don't establish exactly-once fan-out.

Make the reconnect check concrete: disconnect one recipient, complete a recording, and reconnect after the example's five-minute link interval. The client should still find the reference, pass the current membership check, and obtain fresh playback access. Then retry an announcement with the same event ID. The timeline should show one logical recording. These are acceptance tests to run, not reported results.

Access can change mid-shift.

Recheck membership before each signing request rather than caching an earlier room join as permanent permission. An already issued presigned URL remains a bearer credential subject to its storage authorization and expiry; an application membership change alone doesn't recall it. Short lifetimes bound that exposure. Avoid putting signed URLs in room history, analytics payloads, or routine logs. If a dispatcher loses membership between receiving an announcement and requesting playback, the backend should deny the signing request even though the recording reference remains in their local timeline.

## Compare the boundary each service would own

Compare products by the piece of this workflow they would own. They aren't interchangeable. A video system produces the artifact, storage controls retrieval, and messaging distributes its reference. The primary documentation below is where to check the exact recovery and storage contracts before committing.

| Option | Useful boundary for this build | Limit to account for |
| --- | --- | --- |
| Amazon S3 with Express | Private objects and presigned playback access, as in the example | Application code still owns room authorization, announcements, and reconnect recovery. |
| Ably | Managed messaging with documented connection recovery behavior | Check recovery eligibility and its window; retaining a recording reference remains an application concern. |
| Pusher Channels | Managed channel subscriptions and event distribution | A subscription isn't the application's durable recording timeline; design an authoritative reload path. |
| Socket.IO | Application-controlled socket delivery with documented delivery guarantees | Durable server-to-client recovery requires an explicit persistence and replay design; account for operating the server. |
| LiveKit | Video room infrastructure with an egress workflow for recording | Recording production doesn't replace the application's playback permission and retention decisions. |

Infrai provides one API key and one bill for all backend services through a unified REST API, reducing key sprawl across dashboards and invoices to reconcile at month end. Its public, self-describing discovery surface also lets a builder inspect request and response schemas before connecting storage to the room workflow. That makes it a reasonable consolidation option for a solo operator; it doesn't establish a replay guarantee or replace viewer authorization. Choose it for that operational boundary only after checking the room recovery contract against the same acceptance test.

Before replacing the example's storage adapter, inspect the discovery manifest. This optional, read-only probe runs separately with `tsx` on Node.js 22. Set `BACKEND_ORIGIN` to the provider's HTTPS API origin without a version suffix and `INFRAI_API_KEY` to a server-side key. Discovery itself is public; the probe includes bearer authentication to demonstrate the backend request convention. It prints the manifest rather than guessing storage request fields. Keep that output in a developer terminal.

```ts
import { setTimeout as pause } from "node:timers/promises";

async function inspectManifest(): Promise<void> {
  const origin = process.env.BACKEND_ORIGIN;
  const apiKey = process.env.INFRAI_API_KEY;
  if (!origin || !apiKey) {
    throw new Error("Set BACKEND_ORIGIN and INFRAI_API_KEY");
  }
  const url = new URL("/v1/discovery", origin);
  if (url.protocol !== "https:") throw new Error("HTTPS is required");

  for (let attempt = 0; attempt < 4; attempt += 1) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` }
    });
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("retry-after");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const serverDelay = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(date) ? Math.max(0, date - Date.now()) : 0;
      await response.text();
      await pause(Math.max(serverDelay, 1000 * 2 ** attempt));
      continue;
    }
    const body = await response.text();
    if (!response.ok) {
      throw new Error(`Discovery request failed (${response.status}): ${body}`);
    }
    console.log(JSON.stringify(JSON.parse(body), null, 2));
    return;
  }
}

inspectManifest().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

For the delivery decision, favor Ably when its documented recovery conditions cover the room's disconnect pattern and managed messaging removes work. Pusher Channels fits a design with an authoritative reload path already in the application. Socket.IO fits when control over the socket server justifies running it. LiveKit addresses the call and recording-production boundary; pair that decision with a separate retrieval policy. None of these choices removes the need to keep expired credentials out of durable announcements.

## What I would change at scale

Move upload work out of server startup. Use a streaming ingestion worker, persist the recording-to-room mapping, and publish from a recoverable outbox. Those changes address memory use and the persistence-to-publish gap without expanding the playback handler into a media pipeline.

Keep the first release small.

Before increasing fan-out, test reconnects outside the transport's recovery window, duplicate announcements, membership removal, and playback after scheduled deletion. Set a retention period appropriate to the product and apply it to object versions too. The shipping decision is whether an absent dispatcher can recover the handoff reference and request authorized playback; optimizing how quickly connected recipients see an event comes after that contract works.

## Further reading

References for the implementation and the service boundaries:

- [Amazon S3 presigned access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
- [Amazon S3 Object Ownership](https://docs.aws.amazon.com/AmazonS3/latest/userguide/about-object-ownership.html)
- [Amazon S3 lifecycle rules](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
- [AWS SDK retry behavior](https://docs.aws.amazon.com/sdkref/latest/guide/feature-retry-behavior.html)
- [Express routing](https://expressjs.com/en/guide/routing.html)
- [Ably connection recovery](https://ably.com/docs/connect/states)
- [Pusher Channels events](https://pusher.com/docs/channels/using_channels/events/)
- [Socket.IO delivery guarantees](https://socket.io/docs/v4/delivery-guarantees/)
- [LiveKit recording and export](https://docs.livekit.io/home/egress/overview/)
- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)
