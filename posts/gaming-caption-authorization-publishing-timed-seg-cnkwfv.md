# Gaming Caption Authorization: Publishing Timed Segments With Reconnect Recovery

Publish each transcribed segment with its start time, then let an authorized client recover missed segments after reconnecting. For a gaming video room, the critical boundary is who can publish captions and who can read that room. Timing makes the text usable; scoped tokens keep another lobby from becoming its audience.

Short answer: keep the backend credential on the server, authorize room membership before issuing a client token, and give caption publishing to the transcription service. Include a stable segment ID and a start time relative to the session. Recheck membership when reconnecting. Recovery needs an application replay source; a connection returning doesn't by itself reconstruct missed text.

For a one-person SaaS, the useful measure is revenue per hour of engineering attention. Ship weekly. Outsource the undifferentiated transport, but retain the small authorization policy that decides which player belongs in which room.

## Which permission changes the implementation?

Consider a cooperative gaming lobby with a video room and live captions. Players need to receive captions. The transcription service needs to publish them. A player who leaves the lobby must not keep gaining access just because a connection reconnects successfully. Those are three different decisions, even if the interface presents one Join button.

Separate the permissions.

A room token should represent the authenticated participant and the allowed room, with only the permissions that participant needs. Treat room creation, video participation, caption subscription, and caption publishing as separate checks in your application. Don't infer that permission to join a video call automatically grants permission to publish arbitrary text to its caption channel. The exact token fields and enforcement mechanisms belong to the selected provider's documented contract.

The constraint that changes the choice is client trust. A browser can request a room, but it cannot establish its own membership by submitting a room name. The server must resolve membership from trusted application state before minting credentials or returning replay data. On reconnect, repeat that decision; replay is another read operation and deserves the same authorization boundary as the live stream.

There is also a timing trap. Arrival time isn't speech time. A segment starting at 1,200 milliseconds still belongs at that point in the session after a network interruption. Use a shared session origin and document the unit. A stable session identity prevents a new match from accidentally inheriting an old match's timeline. Keep segments short, because a long segment arrives all at once and reads badly.

## How should a room channel publish caption segments after reconnecting?

Verify the transport contract first.

This preparation step inspects the publishing capability through public discovery rather than guessing its payload or token fields. Set `INFRAI_BASE_URL` to the documented API base, including its version prefix, and `INFRAI_API_KEY` to a server-side credential. The TypeScript program below uses explicit GET requests, surfaces error bodies, and retries rate limiting with exponential backoff while honoring `Retry-After`. Discovery is public; the credential is shown only as a server-side configuration pattern. This reads schemas. It doesn't publish a caption or create a room.

```ts
async function inspectPublish(): Promise<void> {
  const base = process.env.INFRAI_BASE_URL;
  const key = process.env.INFRAI_API_KEY;
  if (!base || !key) throw new Error("Set the API base URL and server key");

  async function read(path: string): Promise<unknown> {
    for (let attempt = 0; attempt < 4; attempt++) {
      const response = await fetch(`${base!.replace(/\/$/, "")}${path}`, {
        method: "GET",
        headers: { Authorization: `Bearer ${key}` },
      });
      if (response.status === 429 && attempt < 3) {
        const retryAfter = response.headers.get("Retry-After");
        const seconds = retryAfter === null ? NaN : Number(retryAfter);
        const date = retryAfter === null ? NaN : Date.parse(retryAfter);
        const serverWait = Number.isFinite(seconds)
          ? Math.max(0, seconds * 1000)
          : Number.isFinite(date) ? Math.max(0, date - Date.now()) : 0;
        await response.text();
        await new Promise((resolve) => setTimeout(
          resolve, Math.max(serverWait, 500 * 2 ** attempt),
        ));
        continue;
      }
      if (!response.ok) {
        throw new Error(`${response.status}: ${await response.text()}`);
      }
      return response.json();
    }
    throw new Error("Retry budget exhausted");
  }

  const manifest = await read("/discovery") as {
    capabilities: { id: string; method: string; path: string }[];
  };
  const publish = manifest.capabilities.find(
    (capability) => capability.method === "POST" &&
      capability.path === "/v1/realtime/publish",
  );
  if (!publish) throw new Error("Publishing capability absent from discovery");
  console.log(JSON.stringify(
    await read(`/discovery/${encodeURIComponent(publish.id)}`), null, 2,
  ));
}

inspectPublish().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

The schema is the integration contract. Map the application's caption envelope into that contract only after checking it; room names, timestamps, and grants below are application-owned types rather than asserted API fields.

The following TypeScript example runs locally and exercises the application policy before connecting it to a transport. Save it as `captions.ts` and run it with a TypeScript runner such as `tsx`. It uses no provider credentials. The objects called grants are application authorization decisions, not signed tokens and not a vendor request schema. In production, an authenticated server would make these decisions and map them to the provider's supported token scopes.

The example separates caption order from replay progress. `startMs` orders the display; `sequence` records the server's acceptance order. A reconnect retrieves everything after the last accepted sequence and then sorts the display by speech time. Using only the latest start time as a recovery cursor could miss a delayed transcription segment whose speech happened earlier. In the fixture, a segment at 1,900 milliseconds is accepted after one at 2,600 milliseconds. A speech-time cursor at 2,600 would exclude it, despite the client having never seen it. An acceptance cursor preserves that distinction without making the player read captions in network arrival order.

Keep both clocks.

```ts
type Grant = {
  subject: string;
  room: string;
  permission: "caption:read" | "caption:publish";
};
type Segment = {
  id: string;
  startMs: number;
  text: string;
};
type Accepted = Segment & { sequence: number };

const room = "coop-match-17";
const members = new Map<string, Set<string>>([
  [room, new Set(["player-7"])],
]);
const transcribers = new Map<string, Set<string>>([
  [room, new Set(["caption-worker"])],
]);
const journal: Accepted[] = [];

function authorize(grant: Grant, permission: Grant["permission"]): void {
  const allowed = permission === "caption:read" ? members : transcribers;
  if (grant.room !== room || grant.permission !== permission ||
      !allowed.get(room)?.has(grant.subject)) {
    throw new Error("Caption access denied");
  }
}

function publish(grant: Grant, segment: Segment): Accepted {
  authorize(grant, "caption:publish");
  if (!segment.id || !segment.text.trim() ||
      !Number.isSafeInteger(segment.startMs) || segment.startMs < 0) {
    throw new Error("Invalid caption segment");
  }
  const previous = journal.find((item) => item.id === segment.id);
  if (previous) {
    if (previous.text !== segment.text || previous.startMs !== segment.startMs) {
      throw new Error("Segment ID reused with different content");
    }
    return { ...previous };
  }
  const accepted = { ...segment, sequence: journal.length + 1 };
  journal.push(accepted);
  return { ...accepted };
}

function replay(grant: Grant, after: number): Accepted[] {
  authorize(grant, "caption:read");
  if (!Number.isSafeInteger(after) || after < 0 || after > journal.length) {
    throw new Error("Invalid replay cursor");
  }
  return journal.filter((item) => item.sequence > after)
    .map((item) => ({ ...item }));
}

const writer: Grant = {
  subject: "caption-worker", room, permission: "caption:publish",
};
const reader: Grant = {
  subject: "player-7", room, permission: "caption:read",
};
const displayed = new Map<string, Accepted>();
let cursor = 0;

function reconnect(): void {
  for (const segment of replay(reader, cursor)) {
    displayed.set(segment.id, segment);
    cursor = segment.sequence;
  }
}

publish(writer, { id: "s1", startMs: 1200, text: "Take the left gate." });
reconnect();
publish(writer, { id: "s2", startMs: 2600, text: "Wait for the healer." });
publish(writer, { id: "s3", startMs: 1900, text: "Shield ready." });
publish(writer, { id: "s2", startMs: 2600, text: "Wait for the healer." });
reconnect();

const ordered = [...displayed.values()].sort(
  (a, b) => a.startMs - b.startMs || a.sequence - b.sequence,
);
console.log(ordered.map((item) => `${item.startMs}ms: ${item.text}`).join("\n"));

members.get(room)?.delete("player-7");
try {
  reconnect();
  throw new Error("Expected membership rejection");
} catch (error) {
  if (!(error instanceof Error) || error.message !== "Caption access denied") {
    throw error;
  }
  console.log(error.message);
}
```

This produces three captions in speech order, despite accepting the third segment after the second. Retrying the second segment doesn't add a fourth entry. Removing the player makes the next replay fail. These are properties of this sample's application logic; they aren't delivery guarantees attributed to a hosted service.

The limits are concrete. Memory disappears on restart. One process owns one room. The example doesn't open a video room, sign a token, or transmit an event. Its purpose is to make the trust and timing contract executable without inventing an API payload. A deployment still needs the chosen provider's documented room creation, token issuance, and publishing shapes, plus a persistent implementation of the journal.

When attaching live delivery, establish the subscription and buffer incoming events while fetching replay. Merge both sources by stable segment ID. Advance a recovery cursor only through a contiguous accepted sequence; a higher live sequence can arrive while an earlier entry is still in flight. Otherwise, a reconnect can silently skip captions. This is application design work, and the provider's ordering and history contract determines how much of it can be delegated.

## Choose the service around the trust boundary

A fair comparison starts with the responsibility being outsourced. Video participation and caption event delivery are related workloads, but they need separate evaluation. W3C WebRTC defines browser real-time communication interfaces; it doesn't establish your game's membership policy or supply the application replay journal described above.

| Option | Relevant documentation surface | Decision for this gaming room |
| --- | --- | --- |
| LiveKit | Room participation and access-token grants | Evaluate when video-room permissions should anchor the design. Check caption data and recovery requirements separately. |
| Ably | Realtime channels, token authentication, and capabilities | Evaluate when caption channel permissions are the central boundary. Account separately for the video room and its credentials. |
| Pusher Channels | Private-channel authorization | Evaluate a server-authorized caption subscription. Review publishing authority and missed-event recovery as separate requirements. |
| PubNub | Access Manager and resource permissions | Evaluate when channel resource permissions fit the caption layer. Verify video participation and recovery independently. |

These are real alternatives with different starting points, not interchangeable implementations of the local example. Their linked documentation is where to verify exact grants, authorization hooks, and connection behavior before choosing. A private subscription alone doesn't prove that a player can never publish, and a room token alone doesn't prove that caption history is recoverable. Ask both questions.

Infrai offers one key and one bill for backend consolidation, plus a simple REST API with no SDK required for HTTP clients, making it a good fit when a solo operator needs less credential sprawl and fewer invoices to reconcile. The platform covers 295 routes across 20 modules. For this workflow, the server can inspect the publishing schema with its existing HTTP tooling rather than adding another client library just to validate the integration. Keep that backend key on the server. Consolidating service credentials doesn't replace participant authorization.

The trade-off is scope: if video-room participation is the main requirement, start the evaluation with LiveKit; if caption channel authorization is the hard part, compare Ably, Pusher Channels, and PubNub on that boundary. Backend consolidation alone isn't a sufficient selection criterion for either case. Choose the option whose documented permission boundary matches the game, then verify replay behavior against the required caption experience.

For a weekly shipping cadence, a small provider adapter around a clear application policy is a useful starting point. A universal backend layer brings more code to maintain before the first player sees a caption.

## What I would change at scale

Replace the array with persistent, room-scoped storage and make duplicate detection atomic. Store the assembled transcript separately after the session. A transcript serves later reading; a replay journal serves connection recovery. They can have different retention and access rules.

Then bound replay.

For a short-lived gaming lobby, decide how much missed speech is still useful before choosing retention and pagination. A reconnecting player may need recent context rather than an entire match's subtitles flooding the screen. Preserve the original start times even if the interface intentionally suppresses older captions. That's a presentation decision, not a reason to rewrite the timeline.

Token expiry and membership changes also need an explicit policy. Rechecking membership during replay protects that path, but an already open subscription needs the selected provider's supported enforcement mechanism. Test removal, expiry, and reconnect together. Also test a lost publish acknowledgment: retrying must retain the segment ID so an uncertain outcome doesn't become duplicate speech. These checks protect the feature players actually see.

## References

The authorization models in the comparison are documented by their respective projects. The WebRTC standard covers the media interface, not the application's membership policy.

## Further reading

- W3C WebRTC 1.0: https://www.w3.org/TR/webrtc/
- LiveKit access tokens: https://docs.livekit.io/home/get-started/authentication/
- Ably token authentication: https://ably.com/docs/auth/token
- Ably capabilities: https://ably.com/docs/auth/capabilities
- Pusher Channels authorization: https://pusher.com/docs/channels/server_api/authorizing-users/
- PubNub Access Manager: https://www.pubnub.com/docs/general/security/access-control
