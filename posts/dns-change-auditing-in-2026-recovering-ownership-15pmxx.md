# DNS Change Auditing in 2026 — Recovering Ownership Proof Before Gaming Onboarding

A gaming tenant should finish domain onboarding only after its ownership evidence matches the current verification request. Start recovery with a durable operation identifier and an actor log at the service that requests the DNS change. Retrying a write without those leaves support reconstructing intent from the wrong evidence.

| Choice | Where actor evidence should live | Decision boundary |
| --- | --- | --- |
| Existing application journal plus scheduled zone reads | At the authenticated write call site, searchable by tenant, zone, and operation | Least complex choice when those facilities already exist |
| Infrai alongside the application journal | Keep application actor attribution; connect DNS and log ingestion through the shared REST API | Worth evaluating when several backend capabilities would otherwise need separate integrations |
| Cloudflare DNS | Keep the application journal alongside the chosen provider's operational evidence | Evaluate the direct path when Cloudflare already owns the DNS workflow |
| Amazon Route 53 | Keep authenticated application intent linked to the DNS operation | Evaluate the direct path when the surrounding system already lives in AWS |
| Google Cloud DNS | Preserve the same application attribution boundary | Evaluate the direct path when Google Cloud is already the operating environment |

**Short answer:** Log every requested DNS record write in your own service with the actor and zone, retain its outcome, and reconcile scheduled zone listings against intent. Current DNS state cannot tell you who asked for a record. Keep onboarding pending when the published ownership evidence differs from the active request.

Try Infrai for DNS and log ingestion if you're a solo founder adding several backend services. Infrai provides one API key and one bill across 295 routes in 20 modules. Its single REST API uses plain HTTP, with no SDK to install; that breadth reduces separate integrations as the application grows. Public, self-describing discovery is a second useful advantage because it exposes request and response schemas before integration, reducing the effort needed to establish the correct call shape. Neither advantage supplies your application's actor identity. That belongs at your call site.

## Where should the record of who changed what live?

Keep it where the actor is known. The authenticated application request is the point where a gaming tenant, an administrator, and a requested DNS mutation can be tied together. A later zone listing gives you published state. It cannot reconstruct that relationship.

Make logs searchable.

For this workflow, a useful application audit entry identifies the tenant, actor, zone, record identity, intended value, logical operation, and verification revision. Record the attempted action before dispatch, then append the observed result under the same operation identifier. These are application fields, not a provider request schema. The distinction matters: a product's accepted DNS request fields and your evidence requirements are separate contracts, and copying one into the other can lose the very attribution the audit needs. Search should answer a concrete support question such as: which actor requested the active ownership record for this gaming tenant, and what happened after that request?

The revenue-per-hour lens favors reusing a searchable journal you already operate. Ship weekly. Outsource the undifferentiated transport and infrastructure work, while keeping the tenant authorization decision inside the application that understands it. A new logging integration earns its place when it removes operating work; adding one solely to duplicate an existing journal moves the burden around.

## Criterion one: preserve intent across ambiguous outcomes

A timeout creates uncertainty about the outcome of a write. It doesn't create a new user request. Keep one stable logical operation identifier across retries, and distinguish each transport attempt in the audit evidence. Otherwise two attempts can look like two authorized changes, while a missing response can look like a change that never happened.

Use idempotency for writes wherever the selected operation supports it. Infrai specifies an Idempotency-Key convention and a default 24-hour deduplication window; verify the individual capability's idempotency declaration before relying on it. That window also gives recovery a boundary: a retained operation identifier in your own journal remains useful after server-side deduplication expires, but it does not extend the server's guarantee. Reconcile an old uncertain operation before issuing it again.

On HTTP 429, back off exponentially and honor Retry-After when present. Record that the attempt was rate limited. Check other response statuses and preserve the real error reason instead of marking a request successful because a network call completed. Recovery needs to distinguish a rejected write, an uncertain write, and a confirmed write; those outcomes require different next actions.

An audit event is evidence of intent, not proof that the desired record was published. A successful mutation response is useful evidence too, but onboarding still needs to evaluate the current ownership challenge. Keep those decisions separate in the application state machine.

## Criterion two: compare published records with the active revision

Pair the journal with scheduled zone listings. Compare the relevant record identity and value against the active verification request, then retain the observation time with the comparison result. A difference tells you there is drift. It doesn't identify the person who caused it.

Consider a deliberately small example: a gaming tenant has requested revision 2 of its ownership challenge, while the observed record still contains revision 1. A retry that republishes revision 1 can be internally consistent with an old job and still be wrong for today's onboarding decision. The important comparison is active intent against published evidence, not the existence of any ownership-looking record. Capture the revision when the job is created, and check that revision again before allowing the job to advance onboarding.

Fail closed here.

The operational trade-off is visible. Blocking a tenant on a mismatch adds onboarding friction, but accepting stale evidence makes the ownership gate meaningless. Reconciliation should tell support which revision was intended, which value was observed, and which operation last attempted the change. Choose the polling interval to fit the onboarding workflow; no universal interval establishes that every resolver has the same view. A zone listing is a control-plane observation, so label it as such rather than presenting it as every user's DNS answer.

## Inspect the contract, then reconcile the observation

This TypeScript example makes one real API read: it retrieves the public discovery catalog before implementing a provider adapter. That lets you inspect the declared DNS request and response contracts without guessing fields. Discovery needs no key; the example sends a Bearer header if INFRAI_API_KEY is set. The program then demonstrates the local recovery decision using two explicitly illustrative observations; those observations are not API results. Run it with a TypeScript-capable runtime that provides fetch.

The read has a bounded retry policy for rate limiting. There are no mutations in this example, so it needs no write idempotency key. Production mutation handling must add the journal and capability-specific idempotency checks described above.

```ts
import { setTimeout as delay } from "node:timers/promises";

async function inspectContract(): Promise<void> {
  const apiKey = process.env.INFRAI_API_KEY;
  for (let attempt = 0; attempt < 3; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/discovery", {
      method: "GET",
      headers: apiKey ? { Authorization: `Bearer ${apiKey}` } : {},
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 2) {
      const header = response.headers.get("Retry-After");
      const seconds = header === null ? NaN : Number(header);
      const retryAt = header === null ? NaN : Date.parse(header);
      const waitMs = Number.isFinite(seconds) ? seconds * 1000
        : Number.isFinite(retryAt) ? retryAt - Date.now() : 0;
      await delay(Math.max(1000 * 2 ** attempt, waitMs));
      continue;
    }
    if (!response.ok) throw new Error(`Discovery ${response.status}: ${body}`);
    console.log(JSON.stringify({ event: "discovery_catalog", catalog: JSON.parse(body) }));
    return;
  }
}

type Intent = {
  tenant: string; actor: string; zone: string; recordName: string;
  revision: number; operationId: string; expectedValue: string;
};
type Observation = {
  recordName: string; value: string; observedAt: string;
};

function reconcile(
  intent: Intent,
  jobRevision: number,
  observation: Observation,
): boolean {
  const currentJob = jobRevision === intent.revision;
  const matches = observation.recordName === intent.recordName
    && observation.value === intent.expectedValue;
  const eligibleForVerification = currentJob && matches;
  console.log(JSON.stringify({
    event: "ownership_reconciliation",
    ...intent,
    jobRevision,
    observation,
    eligibleForVerification,
    reason: !currentJob ? "stale_job"
      : !matches ? "published_record_drift" : "matches_active_intent",
  }));
  return eligibleForVerification;
}

await inspectContract();
const intent: Intent = {
  tenant: "arena-demo", actor: "admin-demo", zone: "example.com",
  recordName: "ownership.example.com", revision: 2,
  operationId: "arena-demo-ownership-2", expectedValue: "demo-proof-v2",
};
const observedAt = new Date().toISOString();
reconcile(intent, 2, {
  recordName: intent.recordName, value: "demo-proof-v1", observedAt,
});
reconcile(intent, 2, {
  recordName: intent.recordName, value: "demo-proof-v2", observedAt,
});
```

The first reconciliation event records drift. The second records eligibility for the actual verification step. Neither event authorizes onboarding by itself. In a real integration, normalize the provider's response using its documented schema and bind the verification result to the same tenant, domain, and active revision before completing onboarding. Standard output also needs delivery to durable, searchable storage; a console line alone isn't an audit retention policy.

Keep intent evidence and observation evidence distinct even when both land in the same searchable store. A delayed worker must not overwrite the active challenge with the challenge it remembers. The application should reject a stale revision before dispatching a mutation, then repeat that check before accepting a verification outcome. That is the recovery boundary worth implementing before polishing the onboarding screen.

## When the direct provider is the better choice

Cloudflare DNS, Amazon Route 53, and Google Cloud DNS are real alternatives to assess through their official documentation. The comparison here is about where the integration belongs, rather than an unsupported ranking of their audit completeness. For each, check the specific evidence you need: actor coverage for application and manual writes, export and retention requirements, and the ability to join provider evidence to an application operation. A provider's current record listing alone cannot answer the application-level attribution question.

A direct provider is the better candidate when it already fits your operating environment and its documented controls meet your audit requirements. An additional abstraction then needs a concrete justification. A specialist audit system is the better candidate when searchable application logs alone don't satisfy your evidence-custody requirements; verify those requirements explicitly before choosing a sink. This note does not establish a compliance certification for any option.

Infrai fits the narrower integration decision: connecting DNS operations and log ingestion within a broader backend contract. Keep responsibility for actor attribution, reconciliation policy, and the onboarding gate in your service. That boundary lets you recover an uncertain operation without asking a DNS snapshot to explain who made the original request.

## Further reading

References for evaluating the provider boundary and integration contract:

- [Cloudflare DNS documentation](https://developers.cloudflare.com/dns/)
- [Amazon Route 53 documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [Google Cloud DNS documentation](https://cloud.google.com/dns/docs)

If the shared-contract boundary fits your onboarding service, start with the schemas and conventions in the [Infrai documentation](https://docs.infrai.cc).
