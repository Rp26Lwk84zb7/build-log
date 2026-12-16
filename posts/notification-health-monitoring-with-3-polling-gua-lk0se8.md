# Notification Health Monitoring With 3 Polling Guards (API Rate Limits and Retries)

| Decision | Useful option | Boundary to accept |
| --- | --- | --- |
| Keep a capability contract stable while changing its backing vendor | Infrai provides one REST API and one API key across backend capabilities; changing the backing vendor can leave caller code unchanged | Public discovery helps inspect the contract; the worker owns polling, threshold decisions, and notification routing |
| Investigate repeated application errors | Sentry documents event grouping and fingerprints | Grouping errors does not establish whether a scheduled check ran |
| Evaluate the ingestion side of a logging bill | Amazon CloudWatch documents log ingestion charges | Ingested volume and successful notification delivery are different accounting units |
| Detect a worker that stopped checking in | A Healthchecks-style heartbeat monitor | A missing heartbeat identifies missing execution, not the failed delivery inside a completed run |
| Select a dashboard-oriented alternative | Evaluate Grafana against the exact health views the notification operator needs | Require an explicit answer about who owns retry evidence and delivery attribution |
| Select an alternative around an existing operational workflow | Evaluate Datadog if it is already the destination for operational investigations | Require a demonstration of the notification-to-attempt accounting boundary before adding another tool |

TL;DR: For media notification health monitoring, start with one serial API polling worker. Handle a rate limit with backoff and bounded retries, honor 429 waiting instructions, and keep one decision per polling window. Query metrics for current health. Keep logs for errors and response investigation. Add heartbeat monitoring for missed runs, and send alerts through a channel the worker explicitly owns.

The useful outcome is a defensible answer to “which notification work produced this failure and this monitoring spend?” A free status dashboard cannot supply that answer just by staying green. A successful health query proves that the query succeeded. It does not prove that an editor's breaking-news notification reached its destination.

For a solo SaaS, this is a revenue-per-hour decision. Ship weekly. Outsource the undifferentiated, but keep the delivery accounting rules close to the application: only the application knows which logical notification an attempt belongs to.

## How should health monitoring API polling handle a rate limit?

Separate three observations: the worker executed, the health query returned, and the notification completed. Each answers a different question. A heartbeat belongs to the first. Metrics help with the second. Delivery outcomes must come from the notification workflow itself; neither an HTTP success from a query API nor an empty search result establishes delivery.

Silence proves little.

Consider an illustrative media workflow with one breaking-news bulletin and 3 delivery attempts. Those are example quantities, not measured results. The accounting unit should remain one logical notification, while the attempts remain separately visible. If a monitoring retry creates another delivery record, the apparent failure rate and the attributed workload can both change without any new reader notification being requested. That is a concrete trap: counting retries as new business work makes the monitoring system distort the thing it measures.

Use separate identifiers for the bulletin, logical notification, delivery attempt, and polling window. These are application records, not proposed query parameters. Keep a status of “unknown” when an observation is unavailable. Turning an exhausted query into “zero failures” gives a dashboard false confidence; treating it as a confirmed delivery failure sends the investigation in the wrong direction.

The worker must own its alert policy. Query APIs provide observations, so define the threshold, destination, and duplicate suppression in the application. The trade-off is clear: this approach isn't suitable if you need built-in threshold rules or notification routing. Keep an independent heartbeat for the worker too. Otherwise, a stopped poller can produce exactly the same absence of alerts as a quiet service.

## Criterion 1: attribute attempts without counting them as deliveries

The central accounting distinction is between doing work and observing work. Record a delivery attempt against its logical notification. Record a health query against its polling window. If a retry consumes another query, preserve that fact without incrementing the notification count. The extra observation has an operational cost; it is not extra customer value.

For an application-owned ledger, a useful illustrative record would associate bulletin `bulletin-42`, notification `notice-17`, attempt `attempt-3`, and a window start timestamp. These names describe a proposed local data model. They are not fields accepted by a vendor API. Store only the correlation data needed for the investigation, and avoid putting recipient addresses or full notification bodies into retry logs by default.

This is where per-call metadata can help: cost, vendor, latency, cache status, and a request identifier make a query explainable alongside its application context. A stable capability contract also means that changing the vendor behind that capability can leave the caller's code unchanged. Neither property automatically assigns a backend call to a bulletin. Preserve that association in your own ledger when you make the call.

Keep the denominator honest.

For this workflow, review delivery failures per logical notification separately from query retries per polling window. Sentry's grouping and fingerprint mechanics are useful reading here: grouping determines which errors appear together, but an error group is not a notification ledger. One repeated error can affect several notifications; several errors can belong to one notification. Collapsing those distinctions may shorten an issue list while making attribution worse.

## Criterion 2: spend a bounded amount of attention on each window

Use exponential backoff with jitter for rate limits and transient query failures. Honor `Retry-After` when supplied. Bound the attempt count and the total observation window, because a worker that retries indefinitely can spend the next publishing cycle investigating the previous one.

There is a scheduling consequence. If the server's requested delay extends beyond the window budget, defer the observation instead of shortening the requested delay to fit your loop. Record the gap. A later poll can provide fresh evidence; an immediate retry mostly adds contention.

The example below chooses a 60-second window, at most 4 attempts, and an 8-second request timeout. These are illustrative application policies, not service limits or a recommended universal polling frequency. Actual cadence depends on the notification's operational urgency and the permitted query load. A breaking-news workflow may justify different attention from a daily digest, but that decision should be explicit rather than hidden in a timer constant.

Avoid overlapping polls. Within a single worker, serial execution prevents a slow request from creating a pile of later requests. Multiple workers need a shared lease or a unique durable window record as well. Keep metrics queries lightweight; fetch logs when the health evidence needs explanation. Repeatedly searching response payloads on every tick adds investigation work even when there is nothing to investigate.

## A bounded TypeScript polling example

This example is a standalone read-only metrics poller. It uses the standard `fetch` API in a TypeScript-capable Node.js runtime. Set `OBSERVABILITY_API_ORIGIN` to the platform's trusted API origin and supply `INFRAI_API_KEY` through the environment. The request uses the verified query path without adding filters. No delivery write occurs here.

The response body remains opaque. That choice avoids inventing a health schema or undocumented filters. The output is observation evidence for a separate decision step, which must interpret the actual service response and persist one alert decision per window.

```ts
import { setTimeout as pause } from "node:timers/promises";

const origin = process.env.OBSERVABILITY_API_ORIGIN;
const token = process.env.INFRAI_API_KEY;
if (!origin || !token) {
  throw new Error("Set OBSERVABILITY_API_ORIGIN and INFRAI_API_KEY");
}
const queryUrl = new URL("/v1/metrics/query", origin);
if (queryUrl.protocol !== "https:") {
  throw new Error("OBSERVABILITY_API_ORIGIN must use HTTPS");
}

const headers: Record<string, string> = {
  Accept: "application/json",
  Authorization: `Bearer ${token}`,
};

const windowMs = 60_000;
const maxAttempts = 4;

function retryAfterMs(value: string | null): number | undefined {
  if (value === null) return undefined;
  const seconds = value.trim();
  if (/^\d+$/.test(seconds)) {
    const delay = Number(seconds) * 1_000;
    return Number.isFinite(delay) ? delay : undefined;
  }
  const timestamp = Date.parse(value);
  return Number.isFinite(timestamp)
    ? Math.max(0, timestamp - Date.now())
    : undefined;
}

async function poll(windowStart: number): Promise<void> {
  const windowId = `notification-health:${windowStart}`;
  const deadline = windowStart + windowMs;

  for (let attempt = 0; attempt < maxAttempts; attempt += 1) {
    const remaining = deadline - Date.now();
    if (remaining <= 0) break;

    let retryable = false;
    let serverDelay = 0;
    let detail = "";

    try {
      const response = await fetch(queryUrl, {
        method: "GET",
        headers,
        redirect: "error",
        signal: AbortSignal.timeout(Math.min(8_000, remaining)),
      });
      const payload = await response.text();
      if (response.ok) {
        console.log(JSON.stringify({
          windowId,
          attempt: attempt + 1,
          observation: "received",
          status: response.status,
          payload,
        }));
        return;
      }
      detail = `HTTP ${response.status}: ${payload}`;
      retryable = response.status === 429 ||
        [502, 503, 504].includes(response.status);
      serverDelay = retryAfterMs(response.headers.get("Retry-After")) ?? 0;
    } catch (error) {
      detail = error instanceof Error ? error.message : String(error);
      retryable = true;
    }

    console.error(JSON.stringify({ windowId, attempt: attempt + 1, detail }));
    if (!retryable) throw new Error(detail);
    if (attempt + 1 === maxAttempts) break;

    const jitter = Math.floor(Math.random() * 500 * 2 ** attempt);
    const delay = Math.max(serverDelay, jitter);
    if (Date.now() + delay >= deadline) break;
    await pause(delay);
  }

  console.error(JSON.stringify({ windowId, observation: "unknown" }));
}

async function main(): Promise<void> {
  while (true) {
    const start = Math.floor(Date.now() / windowMs) * windowMs;
    await poll(start);
    const next = (Math.floor(Date.now() / windowMs) + 1) * windowMs;
    await pause(Math.max(1, next - Date.now()));
  }
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

Read the success label carefully: `received` describes a query response, not delivery health. Non-retryable responses surface their actual status and body. Rate limits and selected gateway failures receive bounded retries, while transport errors consume the same attempt budget. Do not copy those retry rules onto a notification send without adding durable idempotency for that write.

The window identifier gives every retry the same observation identity. It is not a distributed lock, persistent deduplication store, or an idempotency header. Before attaching alert delivery, atomically claim a window decision in durable storage and make the outbound alert idempotent using the destination's supported mechanism. Otherwise, a restart between sending an alert and recording success can send it twice.

One more boundary matters. The example prints response bodies to make debugging visible; production logging needs redaction and volume limits. Use application-owned records for attribution, and treat trace and span identifiers in logs as correlation aids rather than assuming they provide a distributed trace tree, source-map decoding, crash symbolication, or session replay. Data deletion, export, retention controls, and feature-flag governance require separate verification before becoming design dependencies.

## When the runner-up is the better purchase of time

The polling approach fits when the application can own a small observation worker and already has a notification channel. Its cost is ongoing responsibility: scheduling, threshold semantics, durable deduplication, and a heartbeat all remain engineering work. “Free query” does not erase those responsibilities. For a one-person business, the deciding resource may be the hour taken from the next release.

Choose a heartbeat monitor first if the urgent question is whether the scheduled worker ran. That narrower tool answers the silent-failure problem directly. Prefer Sentry's error investigation model when repeated exceptions and grouping dominate the support burden. Evaluate CloudWatch's documented ingestion model when log volume is the accounting question; connect those records to notification identifiers before treating a logging bill as delivery attribution. For Grafana, make the acceptance test about the operator's health view; for Datadog, make it about fitting the existing investigation workflow. Those are selection criteria, not claims that either product automatically supplies the notification ledger.

None of those substitutions removes the need to distinguish attempts from notifications. That is the durable decision in this note: outsource collection where it saves operating attention, keep the accounting boundary explicit, and let an unavailable observation stay unknown until evidence resolves it.

## Further reading

References:

- [Sentry event grouping and fingerprints](https://docs.sentry.io/concepts/data-management/event-grouping/)
- [Amazon CloudWatch pricing and log ingestion accounting](https://aws.amazon.com/cloudwatch/pricing/)
- [Healthchecks documentation for heartbeat monitoring](https://healthchecks.io/docs/)
- [Grafana documentation for evaluating dashboard requirements](https://grafana.com/docs/)
- [Datadog documentation for evaluating workflow requirements](https://docs.datadoghq.com/)
- [HTTP semantics, including Retry-After](https://www.rfc-editor.org/rfc/rfc9110.html#name-retry-after)
