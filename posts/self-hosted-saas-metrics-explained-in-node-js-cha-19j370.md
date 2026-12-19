# Self-Hosted SaaS Metrics Explained in Node.js (Charts or a Managed API)

Choose self-hosted charts or a managed metrics API for an in-app SaaS KPI dashboard by testing whether its evidence can explain a failed game notification after the reporting window closes. Start with incident reconstruction, then decide who operates the display.

| Choice | Use it when | Evidence to require before committing |
| --- | --- | --- |
| Self-hosted query and chart layer | Incident questions require changing the query over retained delivery records | A tenant-scoped query that reconstructs attempts and their outcomes |
| Managed metrics API feeding an embedded chart | The application needs stable, predefined KPI queries | Documented aggregation, retention, export, and missing-data behavior |

TL;DR: For a one-person gaming SaaS tracking notification delivery failures, start with retained delivery evidence and a small application-owned KPI definition. Choose self-hosted charts when investigating individual attempts is the dominant workload. Choose a managed metrics API when a tested evidence path already exists and operating the dashboard would take time away from shipping. Neither deployment model, by itself, establishes what happened.

The reader asking for the cheapest way to put SaaS KPIs in an app is making a labor decision as well as an infrastructure decision. Use a revenue-per-hour lens: count the hours needed to maintain the evidence, restore service, and explain a disputed number. Ship weekly. Outsource the undifferentiated work when the contract fits, but keep the meaning of a failed delivery in application code.

## Should self-hosted charts or a managed metrics API show SaaS KPIs in the app?

For this decision note, consider a proposed notification service that sends match invitations. Its embedded dashboard shows terminal delivery attempts for each game studio. The incident question is specific: did the invitation fail outright, or did an initial failure precede a successful retry?

Keep the attempts.

A single red total cannot answer that question if the underlying attempt records are gone. In this design, each notification has a stable notification ID; each send attempt has a separate attempt ID. The evidence contract also records the tenant, event time, terminal outcome, failure category, and release identifier. These are proposed application fields, not promises about a dashboard product. Keep recipient addresses and message bodies out of this reporting dataset unless an explicit investigation requirement justifies them.

Define the denominator before drawing the chart.

Failed attempts divided by terminal attempts measures something different from notifications that never reach a successful outcome. A notification with one failed attempt and one successful retry contributes two attempts to the former calculation. Under a notification-level definition, its eventual success may remove it from the unresolved set. That distinction changes the incident narrative without changing a single underlying event. In the synthetic fixture below, 2 terminal attempts include 1 failure, producing a 50% attempt failure ratio. The invitation also has a successful retry. Calling the same result a 50% notification loss rate would change both the denominator and the claimed outcome. An incident investigator needs the attempt identities to see why these readings disagree, plus an explicit cutoff for deciding whether another retry could still arrive. Preserve that cutoff with the report so that a later investigation can reproduce the original view instead of accidentally applying today's outcome to yesterday's snapshot.

The first decision criterion is evidence granularity. Ask each candidate path to answer the same investigation: select a reporting window, identify failed attempts, group them by notification, and find subsequent outcomes. If a path exposes only aggregate counts, specify where the attempt-level investigation will happen and how the two views will be reconciled. An aggregate interface can still be a good display boundary. It needs a companion evidence path for this job.

There is a concrete trap here: adding an attempt failure counter to an eventual-delivery counter produces a dashboard whose tiles describe different populations. Labeling both tiles as delivery KPIs hides the mismatch. Put the unit, time basis, and finality rule next to the definition in the repository. A future weekly release should not silently reinterpret last week's numbers.

## The second criterion is the work behind the number

Operator time counts.

Treat maintenance as part of the dashboard's operating budget. A self-hosted choice should be evaluated against a written list of responsibilities: upgrades, access controls, recovery, query limits, and someone checking that the recovered data still supports an investigation. For a solo founder, that someone is also the person trying to ship the next feature. This is a proposed evaluation checklist, not a claim that every chart package assigns those responsibilities identically.

A managed interface deserves an equally concrete contract review. Request its retention and aggregation rules, the behavior of late records, export boundaries, and the dimensions available to each query. Test the answers against the match-invitation example. Avoid treating a convenient chart response as proof that historical evidence remains available somewhere else.

The trade-off is explicit: outsourcing queries limits the investigation to the interface's contract. An aggregate-only design is not suitable as the sole incident evidence store. Self-hosting has limitations too: it doesn't remove the need for access controls, recovery checks, or query maintenance. Neither option is maintenance-free.

The pricing model belongs here, after the evidence requirements. For example, Datadog's pricing page separates log ingestion and indexing considerations; that is a reason to distinguish accepting records from making those records available for investigation. It does not establish a cheapest option for this application. Compare the workload you actually require, including retention and operator time, without projecting a headline unit price onto an unspecified dataset.

Make the application boundary explicit too. In the proposed design, the authenticated server determines the studio scope before requesting KPIs. A browser-supplied tenant identifier is not the authority for that scope. Use a fixture containing two studios with deliberately similar notification IDs, and verify that each dashboard response includes only the authorized studio's records. This check is small enough to retain through weekly releases.

Display performance has its own acceptance criteria. The Core Web Vitals guidance evaluates LCP, INP, and CLS at the 75th percentile. Use that guidance to assess the embedded experience; use reconciliation tests to assess the numbers. A fast chart with the wrong denominator still gives the wrong answer.

## A minimal projection with an explicit evidence boundary

The following TypeScript example defines a deliberately narrow input: one terminal record per attempt, with identical duplicate records allowed. All records are assumed to have passed schema validation. Times are integer milliseconds, and the reporting window is half-open. The synthetic data describes two attempts for one match invitation, not a production incident.

```ts
type TerminalAttempt = {
  tenantId: string;
  notificationId: string;
  attemptId: string;
  terminalAtMs: number;
  outcome: "delivered" | "failed";
};

function projectAttempts(
  records: readonly TerminalAttempt[],
  authorizedTenantId: string,
  startMs: number,
  endMs: number,
) {
  const unique = new Map<string, TerminalAttempt>();

  for (const record of records) {
    if (record.tenantId !== authorizedTenantId) continue;
    const key = JSON.stringify([
      record.notificationId,
      record.attemptId,
    ]);
    const previous = unique.get(key);
    if (previous && (
      previous.terminalAtMs !== record.terminalAtMs ||
      previous.outcome !== record.outcome
    )) {
      throw new Error("Conflicting terminal evidence");
    }
    unique.set(key, record);
  }

  const evidence = [...unique.values()].filter(
    (record) => record.terminalAtMs >= startMs &&
      record.terminalAtMs < endMs,
  );
  const failed = evidence.filter(
    (record) => record.outcome === "failed",
  ).length;

  return {
    terminalAttempts: evidence.length,
    failedAttempts: failed,
    failureRatio: evidence.length === 0
      ? null
      : failed / evidence.length,
    evidence,
  };
}

const fixture: TerminalAttempt[] = [
  { tenantId: "studio-a", notificationId: "match-42",
    attemptId: "send-1", terminalAtMs: 1000, outcome: "failed" },
  { tenantId: "studio-a", notificationId: "match-42",
    attemptId: "send-2", terminalAtMs: 2000, outcome: "delivered" },
];

const result = projectAttempts(fixture, "studio-a", 0, 3000);
// Two terminal attempts; one failed attempt; failureRatio is 0.5.
```

This projection counts attempts. It does not claim that half the invitations were lost. Returning the selected evidence makes the fixture easy to inspect; a real embedded response should expose only the authorized fields needed by that view, with investigation access handled separately. The example assumes a small in-memory dataset to show semantics. Production storage and pagination need their own implementation.

Reject contradictory evidence.

The conflict check runs before the window filter so that a duplicate with a conflicting timestamp cannot quietly move the same attempt across a reporting boundary. A service that supports corrections would need a different, versioned contract.

Before deployment, test an identical duplicate, a conflicting outcome, an empty window, a record exactly at the end boundary, and another studio's records. The empty result deliberately produces a null ratio. Render that as no terminal evidence, rather than claiming a zero failure rate. Also show the window and freshness of the underlying data so that an incomplete reporting period is visible.

For a weekly release, replay the fixture through both the previous and proposed KPI definition. Review any changed output as a semantic change. Keep the old definition available for historical interpretation; a code rollback alone is insufficient if the evidence has already been aggregated under a new meaning.

## When the alternative earns its place

Choose by workload.

Self-hosted charts are the stronger candidate when frequent incident questions require queries beyond a fixed KPI contract, provided the founder accepts the operating responsibilities and verifies the needed access boundaries. The cost is time spent maintaining that investigative surface. Budget it explicitly.

The managed metrics path becomes the stronger candidate when the application already retains independently queryable delivery evidence and the embedded dashboard needs only a stable projection. In that case, removing routine dashboard operations can support weekly shipping. Verify that the managed projection reproduces the fixture and that an investigator can still reach the retained attempts.

Make the final choice with a replay, not a screenshot: reconstruct the failed invitation, explain its successful retry, and reconcile the displayed attempt count. Pick the arrangement that preserves that explanation within the hours the business can actually afford.

## References

- Core Web Vitals: definitions and percentile guidance. https://web.dev/articles/vitals
- Log ingestion and indexing pricing considerations. https://www.datadoghq.com/pricing/
