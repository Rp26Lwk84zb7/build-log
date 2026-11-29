# Health Check Endpoint Evidence with Metrics and Logging (3 Patient States)

Retain Express health check endpoint state changes as incident evidence, and use metrics for routine probe results rather than logging every success. For a one-person healthtech SaaS, the deciding constraint is signal quality: a successful probe cannot establish that a patient notification reached its destination, while thousands of identical success logs make the useful timeline harder to read.

TL;DR: In an Express application running on Node.js, let `/live` answer whether the process can serve a local request, let `/ready` answer whether it should accept work, and make `/health` an explicit alias for readiness. Keep patient workflow outcomes in separate evidence. Record readiness transitions with a release identifier and process identity; aggregate repeated probe results. This is a proposed implementation contract, not a report of a production incident.

## How should an Express health check endpoint preserve incident evidence?

Consider a hypothetical patient reminder workflow with 3 application states: accepted, queued, and completed. These are example business states, not probe states. An HTTP response from the health handler proves none of those transitions happened for a particular reminder. A customer asking why a reminder did not complete needs a workflow timeline, including the last recorded transition and any terminal failure.

Keep that distinction.

A useful reconstruction joins two timelines. The workflow timeline uses an opaque operation identifier to connect acceptance, queueing, and completion. The service timeline explains when an instance became ready, stopped accepting work, or changed release. Those records answer different questions. A service can remain ready while one workflow fails; conversely, a readiness failure does not prove that every previously accepted operation failed. Treat the association as evidence to investigate, not a causal conclusion. In the hypothetical reminder example, an acceptance event followed by a queueing event establishes a narrower search window than a dashboard full of successful probes. If completion is absent, inspect the worker's outcome evidence and the service transitions during that window. Don't infer that the reminder was lost merely because a completion record is missing: missing evidence and confirmed failure require different responses. This is why the workflow's acceptance contract and the evidence sink's delivery contract need to be understood together before the support investigation begins.

The revenue-per-hour lens changes what deserves implementation time. Ship weekly, outsource the undifferentiated collection and storage work where appropriate, and spend the custom engineering budget on the transitions that explain customer outcomes. Storage location is a separate decision from evidence quality. No collector can infer an unrecorded business transition.

## The constraint that changes the logging choice

Suppose a probe runs every 10 seconds. That schedule produces 8,640 requests per day per instance for one endpoint, before retries or additional probes. This is arithmetic for the example, not a recommended interval or a measured workload. Logging each successful request would create a substantial repetitive stream without adding another business transition.

Count those requests. Preserve changes.

OpenTelemetry describes metrics as measurements aggregated over time. Use that model for probe counts grouped by a bounded probe name and result. Keep operation identifiers out of metric dimensions; their place in this design is a restricted event stream. A count can show that readiness checks failed during a window, but it cannot reconstruct the exact order of state changes. The transition events supply that order within an instance.

RFC 5424 defines informational severity as 6, warning as 4, and error as 3. Its severity vocabulary is useful here, although the JSON events below are not a syslog wire-format implementation. A routine lifecycle transition can be informational. Unexpected loss of a required dependency can be a warning. Record a failed business operation separately with the severity its outcome warrants; do not classify every probe failure as a business error.

A concrete trap is sending successful probes through the same request logger as customer operations. The transition logger may be quiet while the access log still fills with routine checks. Configure the request logger deliberately, and retain aggregate probe counts so suppressing repetitive access entries does not erase the failure signal.

## A small implementation with explicit evidence boundaries

This TypeScript module installs the three routes and returns a state updater for application lifecycle code. Start in `starting`. Move to `ready` after the application has established its required dependencies, move to `dependency_unavailable` when a required dependency becomes unusable, and move to `draining` before withdrawing an instance. Those conditions are application decisions; a handler should not invent them by opening a fresh dependency connection on each probe.

```ts
import type { Express, Request, Response } from "express";

type State =
  | "starting"
  | "ready"
  | "dependency_unavailable"
  | "draining";
type Probe = "live" | "ready";
type Result = "pass" | "fail";
type Transition = {
  event: "readiness_transition";
  at: string;
  bootId: string;
  release: string;
  sequence: number;
  previous: State | null;
  current: State;
  severity: 4 | 6;
};

export function installHealthChecks(
  app: Express,
  identity: { bootId: string; release: string },
  countProbe: (probe: Probe, result: Result) => void,
  enqueueEvidence: (event: Transition) => void,
) {
  let state: State = "starting";
  let sequence = 0;

  function emit(previous: State | null) {
    enqueueEvidence({
      event: "readiness_transition",
      at: new Date().toISOString(),
      ...identity,
      sequence: ++sequence,
      previous,
      current: state,
      severity: state === "dependency_unavailable" ? 4 : 6,
    });
  }

  emit(null);

  function respond(res: Response, probe: Probe, ok: boolean) {
    countProbe(probe, ok ? "pass" : "fail");
    res.setHeader("Cache-Control", "no-store");
    res.status(ok ? 200 : 503).json({ status: ok ? "ok" : "unavailable" });
  }

  app.get("/live", (_req: Request, res: Response) => {
    respond(res, "live", true);
  });
  app.get(["/ready", "/health"], (_req: Request, res: Response) => {
    respond(res, "ready", state === "ready");
  });

  return function setState(next: State) {
    if (next === state) return;
    const previous = state;
    state = next;
    emit(previous);
  };
}
```

The hooks are application-owned interfaces.

`countProbe` must do bounded local work; `enqueueEvidence` must enqueue without blocking the request path. Neither hook may throw into the handlers. Implement and test those contracts before using this module. A queue also needs an explicit overflow policy and a signal for dropped evidence. Calling a function named `enqueueEvidence` does not establish durable storage.

Supply a new opaque `bootId` for each process start and a stable release identifier for the deployed build. The sequence orders transitions within that process. Across instances, timestamps help locate a window, but this design does not promise a global event order. Keep patient names, message bodies, tokens, and connection strings out of both the probe response and these transition records. This is a data-minimization choice, not a claim of regulatory compliance.

The liveness handler deliberately has no dependency check.

A dependency failure should change readiness under this contract; it should not automatically request a process restart. The reverse limitation matters too: a handler that responds successfully provides no evidence about a background worker unless the application explicitly feeds worker health into the appropriate state decision.

## Verify the timeline before relying on it

Test behavior that could mislead an incident review. With state `starting`, readiness should fail while liveness succeeds. After changing to `ready`, repeated readiness requests should add counts without producing duplicate transitions. A subsequent dependency loss should change readiness, preserve liveness, and produce one event with the prior state. Test the alias as well: callers must not receive a different readiness decision merely because they use `/health`.

Then test a deployment boundary. Enter `draining` before stopping admission, allow accepted work its defined shutdown window, and verify that the workflow evidence records what happened to unfinished work. The health module does not implement draining, retry safety, or durable acceptance. Application code must establish those guarantees. Otherwise, a neat service timeline can sit next to an unexplained customer outcome.

Use a synthetic reminder identifier in this exercise. Confirm that the workflow record can be found, its service instance can be identified, and the relevant release and readiness transitions remain queryable for the intended investigation window. Choose retention from the actual support and data-handling requirements. There is no evidence here for a universal retention duration.

## What I would change at scale

At larger instance counts, I would define how dependency observations age out, monitor evidence queue loss, and separate worker readiness from HTTP admission when their failure domains differ. These are proposed extensions, not claims about an existing deployment.

The trade-off stays concrete: state-change logs reduce repetition but require confidence that transitions reach storage; aggregate metrics reveal frequency but lose individual event order. Keep both, test their connection to the customer workflow, and preserve the smallest evidence set that can explain an incident. A green probe is one observation in that record.

## References

- OpenTelemetry, Metrics signal concepts: https://opentelemetry.io/docs/concepts/signals/metrics/
- RFC 5424, The Syslog Protocol, including severity values: https://datatracker.ietf.org/doc/html/rfc5424
