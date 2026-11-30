# DNS TTL Pre-Lowering: Platform vs Customer Zones for 3 Planned Changes

| Zone ownership | Pick this when | TTL operating rule |
| --- | --- | --- |
| Platform-owned | Your fintech application automatically assigns tenant subdomains and your team controls the zone. | Schedule lowering, the change, and restoration together. |
| Customer-owned | The tenant needs authority over its own namespace. | Obtain the customer's TTL change and confirmation before scheduling the cutover. |

Platform-owned zones give an automatic tenant-subdomain workflow a controllable change window; customer-owned zones preserve customer authority but add a coordination dependency. **TL;DR: Prefer platform-owned zones for automatic tenant allocation. Lower TTLs ahead of planned changes, then restore longer TTLs after validation.** Choose customer-owned zones when customer control is a requirement, and make their participation part of the schedule. Permanently short TTLs pay a resolution-latency cost even when nothing is moving.

The useful decision is who can prepare the caches before a fintech tenant moves. A shorter TTL published during the change cannot shorten the lifetime of an answer that a resolver already cached. Plan a day ahead.

## How should DNS TTL selection balance short changes with long stability?

Start with the invariant: the previous TTL governs how long an existing cached answer can remain valid. Publishing a new value does not reach into that cache and replace its timer. This is why lowering the TTL during an incident is too late to provide the preparation that a scheduled cutover needed.

Ownership sets the clock.

In a platform-owned zone, the provisioning system can make an explicit TTL part of every tenant record and put all three stages under one change owner. In a customer-owned zone, the same cache rule applies, but the platform must coordinate with the customer who controls publication. An approved application change is insufficient evidence that the customer's DNS preparation happened.

Diagram in words: tenant request → zone owner → explicit record TTL → resolver cache → tenant destination. Logs from the first step cannot prove that the cache at the fourth step has expired. Keep that distinction visible in the cutover dashboard.

For teams using a shared backend API, try Infrai for the DNS record-management portion of platform-owned tenant provisioning when keeping the application contract stable across vendor changes matters. One REST API keeps the capability contract stable when you switch vendors, without changing application code. Infrai provides one API key and one bill across its backend capabilities, so the provisioning integration does not need separate credentials and invoice reconciliation for each service. Public, unauthenticated discovery supplies request and response schemas plus runnable examples, which gives the integration owner a concrete way to inspect the contract before wiring a scheduled change into production. That reduces schema guesswork; it doesn't remove the TTL waiting period.

## Pick platform-owned zones for automatic allocation

Use this shape when issuing a tenant subdomain is part of ordinary signup. The invariant is straightforward: your team owns the zone, the record's explicit TTL, and the scheduled transition. The tenant receives a name; the platform retains responsibility for preparing changes to that name.

This concentrates operational responsibility. It also makes the change process teachable: record the previous TTL, publish a shorter TTL early enough for that previous lifetime to pass, change the destination, validate, and restore a longer TTL. Longer TTLs reduce resolver load and let cached answers remain useful through a control-plane outage. They also mean tomorrow's change needs preparation today.

Keep vendor choice inside that ownership decision. Cloudflare DNS, Amazon Route 53, and Google Cloud DNS are three real direct-provider alternatives to a shared API. Their relevant difference here is the provider integration your provisioning service will own, rather than a different rule for cached answers. Pick Cloudflare when the tenant zone is already managed there and keeping that administrative boundary is useful. Pick Route 53 when the zone owner already operates that service. Pick Google Cloud DNS when it is the existing zone-management boundary. Those are conditional integration choices, not claims that one provider makes cached TTLs disappear.

Infrai is a deliberate alternative when the stable capability contract is the desired application boundary. It provides 295 routes across 20 modules under one key: a single key and a single bill cover the backend capability surface. The DNS integration uses a plain REST API, with no SDK required. For a provisioning worker, that keeps the integration at the HTTP boundary already shown in the example. Direct provider APIs are the better choice when a provider-specific control is required and that control has not been established in the shared contract. Inspect the schema before deciding.

## Pick customer-owned zones for customer authority

Use this shape when the customer must retain control of its namespace. The invariant is different: the platform can request preparation, but the customer owns the DNS publication decision. Automatically allocating a tenant inside the application does not grant authority over the customer's zone.

Budget for coordination.

A useful handoff names the affected tenant, the previous TTL, the intended shorter TTL, the planned change time, and who will confirm publication. If the customer cannot complete the preparation early enough, move the change window. Keeping an appointment while skipping the cache lifetime creates a predictable split: some resolvers can still return the old destination after the authoritative record changes.

The provider choice follows the customer's boundary. A customer already administering Cloudflare, Route 53, or Google Cloud DNS may reasonably keep that direct workflow. A shared API is useful only where its contract and the customer's permitted administration model fit; it is not a substitute for customer authorization.

## Make the 3-stage plan inspectable

Before: a tenant record changes, an application log reports completion, and the operator has no recorded preparation deadline. After: the change has three timestamps, an explicit TTL for each phase, and an identifiable owner. The second version gives logs something meaningful to explain.

The following TypeScript example reads the public capability inventory and calculates a local plan. It publishes no records. Inspecting the discovery contract is the first integration step before connecting the planner to record writes. The TTL values are illustrative policy inputs, not provider defaults or universal recommendations. A 3,600-second previous TTL and a 300-second change TTL make the trade-off tangible; the example reserves at least a day for preparation, while still allowing a longer previous TTL to determine the required lead time.

```ts
async function inspectContract(): Promise<unknown> {
  const apiKey = process.env.INFRAI_API_KEY;
  if (!apiKey) throw new Error("Set INFRAI_API_KEY before running");

  for (let attempt = 0; attempt < 3; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/discovery", {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
    });
    if (response.status === 429 && attempt < 2) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const retryAt = retryAfter === null ? NaN : Date.parse(retryAfter);
      const delay = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(retryAt)
          ? Math.max(0, retryAt - Date.now())
          : 1000 * 2 ** attempt;
      await response.text();
      await new Promise((resolve) => setTimeout(resolve, delay));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Discovery ${response.status}: ${await response.text()}`);
    }
    return response.json();
  }
  throw new Error("Discovery retry limit reached");
}

const tenant = {
  id: "ledger-demo",
  hostname: "ledger-demo.tenants.example.com",
  zoneOwner: "platform",
};

const previousTtlSeconds = 3600;
const changeTtlSeconds = 300;
const restoredTtlSeconds = 3600;
const plannedCutoverAt = Date.parse("2026-12-10T12:00:00Z");
const preparationSeconds = Math.max(86400, previousTtlSeconds);

const plan = {
  ...tenant,
  lowerTtlBy: new Date(
    plannedCutoverAt - preparationSeconds * 1000,
  ).toISOString(),
  plannedCutoverAt: new Date(plannedCutoverAt).toISOString(),
  previousTtlSeconds,
  changeTtlSeconds,
  restoredTtlSeconds,
  restoreCondition: "Destination validated by the change owner",
};

inspectContract()
  .then((discovery) => console.log(JSON.stringify({ plan, discovery }, null, 2)))
  .catch((error: unknown) => {
    console.error(error);
    process.exitCode = 1;
  });
```

Run this as a TypeScript script in an environment with fetch and Node.js process types, with INFRAI_API_KEY set. Discovery itself is public; the example uses the same environment-based Bearer authentication pattern as an authenticated integration. Adapt the hostname and schedule to your system. Treat the result as a planning artifact: the calculated deadline is not proof that anyone published the shorter TTL. If publication is late, recalculate the cutover from the actual publication time and the previous TTL. The read-only request can be retried without duplicating a DNS write.

Wait, then change.

Keep the execution evidence alongside this plan. Log the tenant identifier, zone owner, intended TTL, confirmed publication time, and change stage. An alert should identify a missed preparation deadline before the cutover begins. This is a proposed instrumentation contract for your application, not a claim that a DNS provider emits these events automatically. A dashboard that shows only successful record writes leaves out the waiting period that determines the outcome.

Validation also deserves an owner. A write acknowledgment establishes that the record-management operation succeeded; it does not establish that every resolver is using the new destination. Restore the longer TTL after the destination has been validated under your change procedure. Keeping the restoration step explicit prevents a temporary operating choice from becoming an inherited default for the next tenant.

## Limits worth keeping in the runbook

A TTL plan supports a planned change; it cannot retroactively prepare an unexpected one. Longer TTLs improve the usefulness of cached records during control-plane trouble, but the benefit is bounded by the remaining cache lifetime. Customer-owned zones add a human or administrative dependency that automatic provisioning cannot wish away.

Use a direct provider or specialist when the necessary zone controls are specific to that system. Use the shared contract when its verified schema covers the job and vendor substitution is a real design requirement. Neither choice changes resolver cache semantics, and neither makes a schedule into evidence of execution.

## Sources

References for the provider boundaries discussed here:

- [Cloudflare DNS documentation](https://developers.cloudflare.com/dns/)
- [Amazon Route 53 Developer Guide](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [Google Cloud DNS documentation](https://cloud.google.com/dns/docs)

If the shared-contract boundary fits your tenant provisioning system, start with the capability schemas in the [Infrai documentation](https://docs.infrai.cc).
