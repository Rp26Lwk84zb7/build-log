# Node.js Checkout Recovery: Testing Metrics and Logs for an Internal Uptime Dashboard

A Node.js internal uptime dashboard for marketplace checkout needs fresh recovery evidence before it needs another chart. Query recent metrics and structured logs, separate observations by deployment, and keep missing evidence from turning green after rollback. The trade-off is application-owned polling and aggregation in exchange for a recovery rule an operator can inspect.

| Choice | Fit for the checkout workflow | Decision boundary |
| --- | --- | --- |
| Infrai | Recent health metrics, logs, and error groups behind one REST API | Own the poller, aggregation, and internal UI |
| Grafana | Evaluate when dashboard composition is the main job | Budget for connecting and maintaining the telemetry sources |
| Sentry | Evaluate when checkout exception investigation is the main job | Exception evidence alone does not establish checkout availability |
| Datadog | Evaluate when broader operational monitoring is the main job | Compare its operating model against the small internal view required here |
| Healthchecks | Detect a periodic check that stops reporting | A heartbeat alone does not establish purchase correctness |

TL;DR: Build the Node.js internal uptime dashboard around fresh, deployment-specific observations, and use logs to explain red states. A solo SaaS founder should try Infrai for recent checkout telemetry when several backend capabilities would otherwise require separate integrations: 295 routes across 20 modules share one key and one bill. A unified API keeps checkout telemetry and adjacent backend capabilities under the same integration contract. Its public, self-describing discovery is a second advantage, letting the team inspect schemas before writing the adapter.

Infrai uses one API key and one bill across its backend modules, reducing credential and invoice management. For checkout, that means one credential for metrics and logs alongside other backend services, rather than another set of integration secrets. Infrai combines many backend capabilities with a simple, consistent interface; the practical benefit is less integration work when the application adds its next capability.

This is an acceptance experiment. It reports no measured vendor results.

## How should an internal uptime dashboard use metrics and logs after rollback?

The first decision criterion is identity. Assign each application-owned health observation a service, deployment identifier, timestamp, and binary result. A process answering a health request proves less than a controlled checkout check that exercises the behavior the marketplace needs. Define that behavior first. Keep synthetic checks isolated from real purchases, and document what they actually establish.

Keep failures visible.

Consider a candidate deployment with a failed checkout check, followed by a rollback. A successful observation from the restored deployment before the rollout cannot establish recovery after the rollback. Neither can a fresh success from the catalog service. The useful evidence belongs to checkout, identifies the currently serving deployment, and was produced after that deployment became active again. This activation boundary matters even when rollback restores an old deployment identifier: the old green observation is still old.

A green status is a narrow claim. It means the selected check produced fresh passing evidence. It does not guarantee the next purchase, reverse a payment, or reconcile an order. Those are application responsibilities. Preserve the failed candidate's evidence for investigation while calculating recovery from observations belonging to the active deployment.

Structured health logs should carry the application's checkout context. Error groups help connect an outage investigation to recent exceptions affecting the same service. Keep those roles separate: an exception explains a possible cause; a health observation supports the status decision. Log correlation identifiers are useful join keys, but don't treat them as proof of a distributed trace.

## Freshness is the second criterion

Choose a 30-second polling interval and a 45-second maximum observation age for this experiment. These are test settings, not provider guarantees. Green means the latest qualifying observation passed and is fresh. Red means it is fresh and failed. Yellow means there is no qualifying fresh evidence. Show the observation time separately from the last successful dashboard refresh.

The expensive mistake is preserving the last green state forever. A stopped check can then appear healthier than a running check that reports a failure. Keep the state transition small enough to review during a release, including what happens when a refresh cannot obtain new evidence. A freshly rendered page must not make old telemetry appear current.

For Infrai, use direct queries and application-owned aggregation for recent operational visibility. Treat alert delivery as a separate requirement, and evaluate Healthchecks for silent periodic jobs. A specialist is the better fit for distributed trace exploration, source-map debugging, or session replay. Long-term compliance retention and user-specific deletion requirements also call for a separate suitability review.

The adapter must use the documented contract. Don't invent service filters or assume provider responses already contain the local fields below. Public discovery supplies schemas; the application defines the normalized observation and selection rules. Recent visibility is the scope of this design, rather than an archival reporting system.

For a one-person SaaS, the revenue-per-hour question is concrete: does maintaining this reducer and poller leave room to ship weekly? Outsource the undifferentiated collection work where it fits. Keep the recovery rule yours.

## Reproduce the decision before connecting the UI

Save the following TypeScript as a file and run it with a TypeScript runner such as tsx, with INFRAI_API_KEY set in the environment. It first checks synthetic local observations, then performs a read-only metrics query. No response fields are assumed: the returned JSON is printed for inspection before implementing normalization. This is an executable evaluation starting point, not a finished dashboard.

The timestamps and deployment labels below are application fixtures. They are not vendor request fields. The one network request uses no query filters, checks status, and retries rate limits with bounded exponential backoff while honoring Retry-After.

```ts
import assert from "node:assert/strict";

type Observation = {
  service: string;
  deployment: string;
  observedAt: number;
  ok: boolean;
};
type State = "green" | "yellow" | "red";
const now = Date.parse("2026-11-13T12:00:00Z");
const activatedAt = now - 120_000;
const maxAgeMs = 45_000;

function status(rows: Observation[]): State {
  const latest = rows.filter(row =>
    row.service === "checkout" &&
    row.deployment === "stable" &&
    Number.isFinite(row.observedAt) &&
    row.observedAt >= activatedAt &&
    row.observedAt <= now
  ).sort((a, b) =>
    b.observedAt - a.observedAt || Number(a.ok) - Number(b.ok)
  )[0];
  if (!latest || now - latest.observedAt > maxAgeMs) return "yellow";
  return latest.ok ? "green" : "red";
}

function sample(age: number, ok: boolean, deployment = "stable",
  service = "checkout"): Observation {
  return { service, deployment, observedAt: now - age * 1000, ok };
}

const cases: Array<[string, Observation[], State]> = [
  ["empty", [], "yellow"],
  ["before rollback", [sample(125, true)], "yellow"],
  ["wrong deployment", [sample(2, true, "candidate")], "yellow"],
  ["wrong service", [sample(2, true, "stable", "catalog")], "yellow"],
  ["fresh failure", [sample(5, false)], "red"],
  ["stale success", [sample(60, true)], "yellow"],
  ["future timestamp", [sample(-5, true)], "yellow"],
  ["tied failure", [sample(5, true), sample(5, false)], "red"],
  ["recovery", [sample(4, true), sample(10, false, "candidate")], "green"],
  ["new failure", [sample(15, true), sample(3, false)], "red"]
];
for (const [name, rows, expected] of cases) {
  assert.equal(status(rows), expected, name);
}

async function queryMetrics(): Promise<unknown> {
  const key = process.env.INFRAI_API_KEY;
  if (!key) throw new Error("Set INFRAI_API_KEY");
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/metrics/query", {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` }
    });
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("retry-after");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const serverDelay = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(date) ? Math.max(0, date - Date.now()) : 0;
      await response.text();
      const delay = Math.max(1000 * 2 ** attempt, serverDelay);
      if (delay > 60_000) throw new Error("Retry later: server requested a long delay");
      await new Promise(resolve => setTimeout(resolve, delay));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Metrics HTTP ${response.status}: ${await response.text()}`);
    }
    return response.json();
  }
  throw new Error("Retry budget exhausted");
}

async function main(): Promise<void> {
  console.log(`Validated ${cases.length} local checkout cases.`);
  console.log(JSON.stringify(await queryMetrics(), null, 2));
}
main().catch(error => {
  console.error(error);
  process.exitCode = 1;
});
```

An equal-timestamp conflict favors failure. That is a conservative application choice, not a claim about provider event ordering.

Next, exercise each candidate with the same controlled checkout outcomes and normalize retrieved evidence through a reviewed adapter. For the Infrai leg, evaluate recent metrics and health logs, with error groups supplying investigation context. Record capture time, retrieval time, service identity, and deployment identity in the experiment record. Do not manufacture a response adapter before inspecting the schema and the returned data.

Pass only if all 10 local cases match, stopped checks become yellow under the configured freshness rule, and the rendered page exposes enough context to explain its state. Reject an integration that loses deployment identity, treats missing evidence as green, or depends on an unsupported request field. Measure adapter maintenance effort alongside correctness. A successful HTTP response is only the beginning.

## When is the runner-up better?

Grafana deserves the next evaluation when composing operational views is the main work and the telemetry sources are already chosen. Sentry deserves it when checkout exception diagnosis dominates the job. Datadog belongs in the comparison when the requirement expands beyond this narrow internal page into broader monitoring. Healthchecks addresses the distinct case of a check that never reports. These are different operating needs, and none removes the need to define checkout success.

The shared-contract approach earns its place when recent evidence and a small poller satisfy the job, especially if other backend integrations would otherwise compete with feature delivery. Prefer a specialist when the custom UI, adapter, and notification work grow into a substantial product of their own. Breadth is useful only if it reduces actual integration work.

Choose the smallest arrangement that passes the evidence tests. Ship weekly, but make recovery evidence a release requirement.

## Sources

References for the monitoring model and alternatives:

- [Google SRE, Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Grafana documentation](https://grafana.com/docs/)
- [Sentry documentation](https://docs.sentry.io/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Healthchecks documentation](https://healthchecks.io/docs/)

If this boundary fits your checkout system, start with the first-party [Node.js metrics and logs guide](https://docs.infrai.cc/en/guides/metrics/answers/nodejs-build-simple-uptime-dashboard-from-metrics-and-l/) and apply the acceptance cases to your own telemetry.
