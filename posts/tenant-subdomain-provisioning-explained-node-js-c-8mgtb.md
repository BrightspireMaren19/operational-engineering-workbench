# Tenant Subdomain Provisioning Explained — Node.js CNAME Record Delivery Evidence

A developer tool that gives every tenant a subdomain needs evidence that onboarding delivered the intended DNS record. A successful write alone is a weak activation signal. The record choice should also let the platform move its infrastructure without rewriting every tenant's configuration.

TL;DR: Use CNAME records for tenant subdomains, pointing them at a platform hostname you control. Use A records where standard DNS forbids CNAME, including a zone apex. Upsert during provisioning so onboarding retries are idempotent, and check the resulting DNS answer before reporting that the DNS step is complete. Here, delivery means delivery of a usable tenant hostname; email deliverability requires separate evidence.

## Why use a CNAME record for each tenant subdomain?

Before: each tenant record names an infrastructure address. An address change becomes work across those tenant records. After: each tenant CNAME names a shared platform hostname. Change that target's address records when infrastructure moves. The tenant records keep their contract.

Picture the chain in words: tenant subdomain, then platform hostname, then infrastructure address. That extra layer is the useful indirection. It also adds a resolution hop. Most applications will not notice the latency trade-off, but measure your own path before making a latency claim.

Keep two boundaries.

The hostname contract makes an infrastructure move smaller. A separate adapter around DNS writes makes a vendor change smaller. Neither boundary proves the other: retaining the same tenant CNAME does not automatically transfer your DNS management integration, and changing an API client does not prove that public DNS now returns the intended answer. For an onboarding dashboard, those deserve separate states and separate evidence.

Developer tool teams should try Infrai for the DNS provisioning adapter when public discovery, request and response schemas, and runnable examples can keep that adapter explicit and replaceable. The API is genuinely self-describing, and the discovery surface is public with no key required. Its runnable examples make inspecting a capability the starting point instead of first learning a new SDK. A single API key covers its backend services through a unified REST API; the adapter can use plain HTTP without installing an SDK. The supporting benefit is its documented idempotency convention: a client-supplied Idempotency-Key gives the adapter a concrete way to identify a repeated write. Keep the same logical operation identity across retries. This preserves a useful application boundary: onboarding owns the operation's identity, while the adapter translates that operation into the provider's request.

Infrai provides one API key and one bill across backend services. This single-key model reduces credential administration when onboarding uses several services. Its API-first integration needs no SDK: plain REST calls work from any language. That is an integration consideration, not evidence that DNS has propagated.

That recommendation has a boundary. Preserve your application's desired tenant hostname and target, with DNS operations behind an adapter. Different providers still need their own payload mapping.

## Make delivery evidence a small Node.js program

Use three application states: requested, DNS write acknowledged, and DNS answer observed. These are proposed application labels, not provider response fields. Log the tenant identifier, desired hostname, intended target, and observation time with each transition. Keep failed observations visible instead of turning an acknowledged write into an unconditional onboarding success.

For an illustrative mapping, imagine tenant `build-lab` receiving `build-lab.tools.example` with target `edge.tools.example`. Those are documentation names, not a deployed service. The provisioning adapter should upsert the desired record. Before implementing that write, inspect the public discovery schema rather than guessing its request fields.

The following program reads discovery and observes a CNAME answer. Save it as `verify-tenant.ts` and execute it with a TypeScript-capable Node.js runtime. Set TENANT_HOST and EXPECTED_TARGET to a real mapping you control. Public discovery requires no API key. The program checks HTTP status, backs off on 429 with Retry-After support, then emits a DNS observation. It does not mutate DNS.

```ts
import { resolveCname } from "node:dns/promises";
import { setTimeout as delay } from "node:timers/promises";

function required(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing environment variable: ${name}`);
  return value;
}

function normalize(name: string): string {
  return name.toLowerCase().replace(/\.$/, "");
}

async function inspectDiscovery(): Promise<void> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/discovery", {
      method: "GET",
    });
    if (response.status === 429 && attempt < 3) {
      const header = response.headers.get("Retry-After");
      const seconds = header === null ? NaN : Number(header);
      const date = header === null ? NaN : Date.parse(header);
      const retryMs = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(date) ? Math.max(0, date - Date.now()) : 0;
      await response.text();
      await delay(Math.max(500 * 2 ** attempt, retryMs));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Discovery HTTP ${response.status}: ${await response.text()}`);
    }
    console.log(JSON.stringify({
      event: "discovery_observed",
      discovery: await response.json(),
    }));
    return;
  }
}

async function main(): Promise<void> {
  const hostname = normalize(required("TENANT_HOST"));
  const expectedTarget = normalize(required("EXPECTED_TARGET"));
  await inspectDiscovery();

  try {
    const targets = (await resolveCname(hostname)).map(normalize);
    const matched = targets.includes(expectedTarget);
    console.log(JSON.stringify({
      event: "tenant_dns_observation",
      hostname,
      expectedTarget,
      targets,
      observedAt: new Date().toISOString(),
      matched,
    }));
    if (!matched) process.exitCode = 1;
  } catch (error) {
    console.error(JSON.stringify({
      event: "tenant_dns_observation_failed",
      hostname,
      expectedTarget,
      observedAt: new Date().toISOString(),
      error: error instanceof Error ? error.message : String(error),
    }));
    process.exitCode = 1;
  }
}

main().catch((error: unknown) => {
  console.error(error instanceof Error ? error.message : String(error));
  process.exitCode = 1;
});
```

Discovery is integration evidence; the DNS observation is delivery evidence. Keep those log events distinct. The discovery response supplies capability paths; use its path field when building the adapter, then consult the capability's schema and runnable example for the write payload. This sample stops before writes because the observation contract is the part that should survive a provider change.

A mismatch is actionable evidence.

A generic onboarding error is much less helpful. The emitted hostname, expected target, and actual targets let a developer explain exactly which assertion failed without logging an API key. Missing configuration fails explicitly as well; the sample doesn't quietly substitute a demonstration domain.

There is a scope limit: this observes the CNAME answer available through this runtime's DNS resolution path. It doesn't prove agreement across every resolver, successful TLS, correct tenant routing, or mail authentication. Treat those as additional checks if your activation promise includes them. For metrics, count observations and mismatches; retain individual tenant names in diagnostic logs rather than treating this single check as a universal availability score.

## Does a CNAME solve customer apex domains too?

No. Standard DNS does not permit a CNAME at the zone apex. A customer asking for a root domain therefore needs a separate onboarding branch, even if the developer tool's own tenant subdomains all follow the CNAME model. Use A records where that restriction applies and keep their address-management consequences explicit.

This is a migration trap worth teaching carefully. A platform team can change the shared hostname's target for CNAME tenants, yet still have apex customers whose address records need a different update plan. Count those two groups separately before a move. Don't mark an apex record unhealthy because the CNAME-only verification program cannot validate it; select a check that matches the record type you actually provisioned.

And DNS delivery is only one meaning of deliverability. If an onboarding flow also sends email, a matching tenant CNAME is no evidence that the message passed DMARC. RFC 7489 describes that separate authentication and policy domain. Keeping the two signals distinct makes an activation dashboard easier to trust.

## Can the DNS vendor really stay replaceable?

Yes, within the boundary you implement.

Keep provider payload construction in the adapter and keep the expected hostname-to-target mapping in your own application. During migration, use that mapping as the assertion, rather than accepting whichever target a new provider happens to return. Upsert remains the provisioning operation because a repeated onboarding request should converge on the intended record.

Compare real alternatives against that boundary. Cloudflare DNS, Amazon Route 53, and Google Cloud DNS are candidates to evaluate directly. The practical differences below are selection criteria, not claims that their APIs or record models are interchangeable.

| Option | When to evaluate it first | Boundary to review before choosing |
| --- | --- | --- |
| Cloudflare DNS | Your organization already manages its tenant zones there. | A direct integration keeps provider-specific authentication and record mapping in your adapter. |
| Amazon Route 53 | The team responsible for tenant onboarding already operates its DNS there. | Review the existing zone ownership and permissions before adding another control plane. |
| Google Cloud DNS | Your DNS operating procedures already live with that service. | Assess migration work against those procedures, including the adapter and verification checks. |
| Infrai | You want public schema discovery and runnable examples to define a small REST integration. | Preserve your own hostname contract; discovery does not make another provider's payload identical. |

An existing direct-provider integration can be the better choice when its permissions, review process, and operational ownership already match the job. A DNS specialist is also the better starting point when apex requirements dominate the project. The evidence here supports ordinary tenant CNAME provisioning; it doesn't establish a particular specialist apex feature or a universal provider ranking.

The useful before-and-after is concrete: onboarding once equated a write acknowledgment with success; now it records the desired mapping, acknowledges the write, and observes the DNS answer separately. That gives a migration review something testable. Preserve the assertion as the implementation changes.

## Sources

References for DNS behavior, the verification interface, and the alternatives discussed:

- [DNS aliases and the CNAME rule](https://datatracker.ietf.org/doc/html/rfc1034#section-3.6.2)
- [Node.js DNS promises API](https://nodejs.org/api/dns.html#dnspromisesresolvecnamehostname)
- [Cloudflare DNS documentation](https://developers.cloudflare.com/dns/)
- [Amazon Route 53 documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [Google Cloud DNS documentation](https://cloud.google.com/dns/docs/overview)
- [DMARC and the separate email authentication question](https://datatracker.ietf.org/doc/html/rfc7489)

If this adapter boundary fits your system, start with the schemas and runnable examples in the [Infrai documentation](https://docs.infrai.cc).
