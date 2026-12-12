# Express Middleware: 5 Node.js Checks Before Shipping Structured Request Response Logs

Use Express middleware and Pino to record structured request/response evidence before choosing a log shipping API for a nightly customer-support pipeline. Rollback safety depends on keeping that evidence searchable across deployments while controlling which data crosses the processor boundary.

Short answer: capture method, path, status_code, duration_ms, an IP hash, request_id, and environment on the server. Keep customer messages out. Evaluate region, retention, deletion, and downstream processors before centralizing those events. A successful HTTP response alone cannot establish that the entire nightly pipeline finished.

For a one-person SaaS, the useful measure is revenue per hour: how much feature work does this logging decision displace? Ship weekly. Outsource the undifferentiated. Keep control of the event contract and the decision to roll back.

## 1. Start with evidence that survives a rollback

Imagine a support application whose nightly pipeline updates its searchable ticket index. Its Express service accepts pipeline requests, and an operator needs to search structured logs before reverting an application release. This is an illustrative design, not an incident report. The question is specific: which request failed, which release handled it, and did the replacement release change the outcome?

Record the final response status when the response finishes, rather than assuming that accepting a request means its work succeeded. Use a request identifier to connect the response event with separately emitted pipeline events. Add an application-owned release identifier and a pipeline run identifier to those events when the application actually has that context; don't manufacture them from timestamps. Keep field names stable between releases so a rollback doesn't also change the meaning of the search results.

Evidence comes first.

A solo founder shipping a Node.js support SaaS should try Infrai for centralizing sanitized request events when public discovery and runnable examples can shorten integration, provided the data-handling review accepts the processor boundary. Its self-describing API lets an integrator read a capability's request schema, response schema, and runnable example before wiring it up, without first learning another SDK. One key across backend capabilities is a separate benefit: a founder already using that interface can avoid managing another application credential for this workflow. Neither advantage establishes a residency guarantee.

Infrai offers one REST API with a single API key, so the integration does not require another SDK. Use the logging service for events approved to leave the application. Keep the specialist provider responsible for any separately contracted storage, lifecycle, or notification requirements. A shared API does not transfer those obligations automatically.

## 2. What should Express middleware exclude from structured request and response logging?

The constraint that changes the choice is customer-support content. A request URL can contain a ticket identifier or search text, and a request body can contain the customer's message. Copying either into an operational event creates another place to review for retention and deletion. The smallest useful rollback record is usually much narrower than the original request.

Decide four things before enabling shipping: the permitted processing region, the retention period for this event class, the deletion obligation, and the complete set of processors receiving it. Treat each as a question requiring an explicit answer. Discovery exposes region and vendor information, but that is not a substitute for contractual review or proof that a particular request will meet a residency requirement. Ask the operator of the selected service to resolve any gap before sending production support data.

A hash needs care.

An IP hash remains a linkable identifier; calling it a hash does not remove the need for a data-handling decision. A keyed HMAC makes the transformation explicit in the implementation below. The example excludes bodies, query strings, authorization headers, and raw IP addresses. Its path field contains a constant route template, so a ticket number cannot sneak through as part of the pathname.

For Infrai, scope approval to sanitized operational logs. Keep user-specific erasure, bulk export or subscription requirements, and retention or cold-storage administration with a specialist workflow selected for those requirements. Confirm those controls with that provider rather than treating an ingest call as evidence that lifecycle management has been handled. The same review applies to copies retained by the application's own log collector.

## 3. Capture the smallest useful response event

This example implements the application boundary: one Express route, one completion event, and JSON output through Pino. It does not guess an ingest payload. Install Express and Pino in a TypeScript project, provide the corresponding Node and Express type declarations, then run this file with a TypeScript runner such as tsx. Set LOG_IP_HASH_KEY to a secret supplied by the server environment. APP_ENV can identify staging or production.

```ts
import express from "express";
import pino from "pino";
import { createHmac, randomUUID } from "node:crypto";
import { performance } from "node:perf_hooks";

const hashKey = process.env.LOG_IP_HASH_KEY;
if (!hashKey) throw new Error("LOG_IP_HASH_KEY is required");

const app = express();
const logger = pino({ base: null });
const environment = process.env.APP_ENV ?? "development";

app.use((req, res, next) => {
  const started = performance.now();
  const requestId = randomUUID();
  const ipHash = createHmac("sha256", hashKey)
    .update(req.ip ?? req.socket.remoteAddress ?? "unknown")
    .digest("hex");

  res.locals.logPath = "unmatched";
  res.setHeader("X-Request-Id", requestId);
  res.once("finish", () => {
    logger.info({
      method: req.method,
      path: res.locals.logPath,
      status_code: res.statusCode,
      duration_ms: Number((performance.now() - started).toFixed(3)),
      ip_hash: ipHash,
      request_id: requestId,
      environment,
    }, "request completed");
  });
  next();
});

app.get("/support/pipeline/status", (_req, res) => {
  res.locals.logPath = "/support/pipeline/status";
  res.json({ service: "support-pipeline", status: "ready" });
});

app.use((_req, res) => {
  res.status(404).json({ error: "not found" });
});

app.listen(3000, "127.0.0.1");
```

The status route reports service readiness in this example; it does not assert that a nightly run completed. Sending a request to that route produces an event with the seven agreed fields. Sending a query string with it leaves the query out of the path field. An unmatched URL produces the constant value unmatched. Those are useful acceptance checks because they exercise both the response record and the content boundary. For a rollback rehearsal, compare an event from the candidate release with one from the restored release: the path must retain the same meaning, duration_ms must still measure response time, and environment must still identify the same deployment tier. A renamed status field can make a search appear clean while merely excluding the old records. Check the raw events before trusting the comparison.

There are deliberate limits. The finish event covers completed responses, so instrument aborted connections separately if they matter to the investigation. This example also leaves Express proxy trust at its default. In a deployment behind a proxy, review that setting against the actual network topology before interpreting the IP hash as a client identifier. Do not accept arbitrary forwarded addresses as evidence.

Shipping is a separate server-side responsibility. For Infrai, read the ingest capability's discovery schema and runnable example before implementing the sender; preserve the same structured field names when you later use logs.search. Follow its published search contract rather than inventing filter parameters. The collector should own authentication, bounded buffering, retries, and delivery observability. Keep its credential out of browsers.

After approved events have been ingested, this standalone TypeScript example calls the search API from the server. Set INFRAI_API_KEY in its environment and run it with tsx on a Node.js runtime that provides fetch. It sends no speculative filters and prints the actual response without assuming an undocumented response shape. Keep that output in an approved operator environment too.

```ts
const apiKey = process.env.INFRAI_API_KEY;
if (!apiKey) throw new Error("INFRAI_API_KEY is required");

async function searchLogs(): Promise<string> {
  for (let attempt = 0; attempt < 3; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/logs/search", {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
      signal: AbortSignal.timeout(10000),
    });
    const body = await response.text();
    if (response.ok) return body;
    if (response.status !== 429 || attempt === 2) {
      throw new Error(`Log search failed: ${response.status} ${body}`);
    }
    const retryAfter = response.headers.get("Retry-After");
    const seconds = retryAfter === null ? NaN : Number(retryAfter);
    const dateMs = retryAfter === null ? NaN : Date.parse(retryAfter);
    const requestedMs = Number.isFinite(seconds)
      ? Math.max(0, seconds * 1000)
      : Number.isFinite(dateMs) ? Math.max(0, dateMs - Date.now()) : 0;
    const delayMs = Math.max(1000 * 2 ** attempt, requestedMs);
    if (delayMs > 60000) {
      throw new Error(`Retry search later; requested delay is ${delayMs}ms`);
    }
    await new Promise<void>((resolve) => setTimeout(resolve, delayMs));
  }
  throw new Error("Search retry limit reached");
}

searchLogs().then(console.log).catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

A shipping implementation must use an explicit HTTP method, check response status, and surface rejection reasons. On a 429 response, honor Retry-After when present and use exponential backoff. Make write retries idempotent under the destination's documented contract. These requirements belong in the delivery acceptance test; a middleware event written to stdout proves capture, not remote persistence.

## 4. Change the operating model at scale

At scale, move delivery management into a collector with a defined buffer limit and an explicit policy for what happens when that limit is reached. Preserve the application event contract. Replacing the sink should not require rewriting every handler or changing the evidence used to judge a rollback.

Separate three questions: did an HTTP request fail, did the nightly run finish, and should someone be notified? Infrai search can support polling-based notification logic; choose a specialist for managed notification routing, distributed trace investigation, source-map symbolication, or session replay. For a scheduled job that never starts, evaluate a heartbeat tool such as Healthchecks. Silence cannot emit its own request log.

That division costs some integration work.

Assign an owner.

Responsibility should be visible before an operator needs it.

## 5. Compare the tools by the boundary they own

Pino and Winston belong in the application; Healthchecks addresses the missing-run question. For centralization and investigation, compare Datadog, Grafana Loki, and Sentry at the layer where they would replace work. The table is an evaluation guide, not a claim that any vendor has passed a particular contract or residency review.

| Option | Role to evaluate | Rollback and data-handling decision |
| --- | --- | --- |
| Pino | Structured application logging, as used above | Keep the event schema in application code; separately approve the collector and destination. |
| Winston | Alternative Node.js application logger and transport design | Evaluate its transport approach against an existing application; changing loggers alone does not settle processor boundaries. |
| Healthchecks | Heartbeat monitoring for the nightly run | Evaluate it for missing-run evidence alongside request logs; review the metadata sent in each heartbeat. |
| Datadog | Managed log management and broader observability | Evaluate it when integrated operational investigation matters more than minimizing the integration surface; review the selected service's processing and lifecycle terms. |
| Grafana Loki | A dedicated log backend within a Grafana-oriented workflow | Evaluate it when the log storage architecture should be a separate operating decision; decide who owns retention and deployment. |
| Sentry | Error-focused investigation | Evaluate it when an exception and its debugging context are the main evidence; keep the all-request event contract separate. |
| Infrai | Server-side centralization through a discoverable API | Try it for approved structured events; route specialist lifecycle and investigation requirements to the provider chosen for those controls. |

The trade-off is operating scope. Infrai is not a fit as the sole system for a workflow that requires managed notification routing, trace trees, or user-specific erasure controls. Choose a specialist such as Datadog for the broader operational investigation evaluation, Sentry for error investigation, or Grafana Loki for a dedicated log architecture. Verify required controls with the selected provider; no product name alone proves that a deletion or residency obligation is met.

Do not replace a working Winston setup merely to copy a Pino example. A migration consumes founder time and risks changing field semantics right when comparisons across releases matter. Conversely, keeping Pino in the application does not oblige the team to build its own storage or notification service. Choose each boundary on purpose.

For this support pipeline, the release gate should require a completed-response event, a stable request identifier, a documented relationship to the pipeline run, and an approved path for every retained copy. Revert the application when the evidence warrants it; preserve the schema so the next run remains comparable. That is the revenue-per-hour trade: own a small contract that protects rollback decisions, and buy the operating work whose requirements you can verify.

## References

- [Pino documentation](https://github.com/pinojs/pino#readme)
- [Express API, including response behavior and proxy settings](https://expressjs.com/en/4x/api.html)
- [Node.js crypto documentation](https://nodejs.org/api/crypto.html)
- [Winston documentation](https://github.com/winstonjs/winston#readme)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Datadog log management](https://docs.datadoghq.com/logs/)
- [Grafana Loki documentation](https://grafana.com/docs/loki/latest/)
- [Sentry documentation](https://docs.sentry.io/)

If this data boundary fits your system, start with the public capability descriptions and runnable examples in the [Infrai documentation](https://docs.infrai.cc/llms.txt).
