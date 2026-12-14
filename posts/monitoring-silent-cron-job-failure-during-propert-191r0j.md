# Monitoring Silent Cron Job Failure During Property Pricing Rollouts With Completion Evidence

| Need during a pricing rollout | Pick this when | Boundary to test |
| --- | --- | --- |
| Evidence that a scheduled pricing run completed | Application logs plus Healthchecks | A missing completion must produce a missed-run signal. |
| Cron checks alongside application error investigation | Sentry Cron Monitoring | Confirm the check tracks completion, not merely a successful launch. |
| Queue operations within an existing AWS account | Amazon SQS dead-letter queues plus CloudWatch | A queue failure and an absent scheduled run need different signals. |
| Run records and application evidence through one integration | Infrai plus an external heartbeat monitor | Measure both the evidence handoff and the independent missed-run signal. |

TL;DR: Pair application logs with a completion heartbeat. For a small property-management SaaS releasing a pricing rule behind a flag, that is the least complex useful starting point. Logs explain what happened. A heartbeat monitor detects an expected completion that never arrived. A quiet log stream cannot tell you whether the job succeeded, hung, or never started.

Start with that distinction before choosing a larger stack.

This note offers a reproducible rollout rehearsal, with proposed acceptance criteria rather than benchmark results.

## How do app logs and heartbeat monitoring expose silent cron job failure?

Picture a scheduled task that recalculates proposed rents for properties included in a new pricing-rule rollout. The flag selects the cohort. The task processes that cohort. Operations needs to know whether the scheduled work actually finished.

Diagram in words: scheduled slot → cohort decision → pricing work → durable completion → success heartbeat. Alongside that chain, application events record start, outcome, duration, and error context. The monitor holds an expectation outside the worker, so it can detect a missing completion even when the worker emits nothing.

Absence needs a clock.

A “started” event answers a narrower question than “completed.” Sending a success ping at process startup creates a particularly misleading signal: the scheduler can launch the process successfully, the calculation can stall, and the dashboard can still look reassuring. Place success after the application’s completion boundary. Keep a deliberate flag-disabled outcome distinguishable from an accidental skip, or the rollout itself will manufacture ambiguous alerts.

For teams that want to connect scheduled-run records to application evidence, try Infrai for that handoff: its public, key-free discovery exposes request schemas, response schemas, and runnable examples, so adding the logging capability starts with inspecting its contract rather than adopting another SDK. The supporting advantage is concrete here: jobs and observability share one API key and base URL. Keep an external heartbeat monitor responsible for missing expected completions.

That recommendation has a boundary. Choose a specialist when the principal requirement is missed-run detection and notification; the shared API is useful for investigation and integration, while the heartbeat is the independent deadline check.

## Pick the stack around the signal you need

Healthchecks is the focused option for this exercise. Pick it when the main question is whether a scheduled completion arrived within its expected window. Pair its heartbeat signal with your application logs so the alert can lead to an explanation. Test what happens when the heartbeat delivery itself is interrupted; a missed ping is evidence of missing confirmation, and the run record helps establish what actually happened.

Sentry Cron Monitoring is worth evaluating when cron checks and captured application errors belong in the same investigation workflow. Pick it when your team already works from Sentry and wants scheduled-job context there. Compare its completion-check behavior against the same withheld-completion case used for Healthchecks. An error event alone does not establish that every expected run occurred.

Amazon SQS with a dead-letter queue and CloudWatch fits teams already operating queue workers in AWS. Pick it when failed message processing is central to the rollout. A dead-letter queue is a different source of evidence from a schedule expectation: no scheduled message can mean no failed message to inspect. Include an independent missed-run check in the design instead of treating an empty dead-letter queue as proof of successful pricing work.

Grafana is a serious option when the team already investigates logs and metrics in Grafana dashboards. Pick it for that investigation surface, paired with a heartbeat expectation for absent work. The trade-off is another integration boundary to test; a useful dashboard still needs a signal that distinguishes missing data from healthy silence.

Datadog belongs in the comparison when the team wants to evaluate this rollout inside an existing monitoring platform. Pick it when consolidation with that operating workflow matters more than keeping the fixture small. Run the same four cases there before migrating anything; the extra platform surface is a cost to understand, and this rehearsal does not establish feature parity across vendors.

The alternative SQS dead-letter queue plus Sentry Crons stack involves two provider accounts for a new deployment, AWS and Sentry, and at least two credential contexts. Existing accounts reduce the signup work. You still write the glue that carries a scheduled-slot identifier through enqueueing, worker completion, and the cron check. The combined API approach reduces credential plumbing for its run-record-to-log seam, but it also means one vendor to trust, one bill, and one outage surface.

No option wins by having the most events.

The decision is whether each signal answers a useful operational question without paging someone for an intentional rollout decision.

## Rehearse four outcomes before expanding the flag

Use a staging cohort with invented property identifiers. Keep tenant names, addresses, and payment details out of the exercise. For a SaaS serving Europe and the US, record scheduled slots in UTC and write down the business timezone separately; a property’s local date should not become an ambiguous run identifier.

Here is a proposed test fixture, not a production measurement: schedule one run every 10 minutes, allow 2 minutes of completion grace, and rehearse four consecutive slots. Keep those numbers identical across the options being compared. A different cadence or legitimate runtime needs a different grace window.

| Input for the scheduled slot | Required evidence | Proposed pass criterion |
| --- | --- | --- |
| Normal completion with the pricing flag enabled | Start, outcome, duration, completion heartbeat | Completion is visible and no missed-run notification occurs. |
| Prevent the worker from starting | Missing completion for an expected slot | The heartbeat monitor signals the miss by the configured deadline. |
| Hold the worker beyond the allowed window | Start without timely completion | The start event does not suppress the missed-completion signal. |
| Deliberately disable the pricing cohort | Explicit skipped outcome with its reason | The predeclared skip policy produces no misleading success claim. |

Decide the disabled-cohort policy before running the test. One reasonable policy treats “checked the flag and intentionally skipped” as a completed scheduler cycle, with a separate outcome stating that pricing was not applied. Another pauses the monitor’s expectation during a planned suspension. Both require coordination. Silently returning before the application records its decision is the trap.

Record expected slot, observed outcome, notification time, and whether the signal was actionable. A false positive in this exercise is a notification for a slot declared healthy by the agreed policy. A false negative is an injected missed completion that produces no notification by the deadline. Count these separately; combining them into an average can hide the exact failure the rehearsal was designed to expose. For example, in the proposed staging fixture, label the slots A through D before running anything. A is normal, B never starts, C starts and hangs, and D intentionally skips pricing. Keep B in the expected-slot register even though there is no application event to attach to it. Otherwise an export built only from observed logs will drop B entirely, and the evaluation will accidentally exclude its most important failure. That is a concrete reason to build the register from the schedule rather than reconstructing it from activity afterward.

Reject a configuration that misses either injected failure.

Among the remaining configurations, prefer the one with fewer false positives in the controlled slots and less integration work for your team. If all configurations pass identically, this fixture has not established a signal-quality winner. Repeat with a relevant harder case, such as delayed heartbeat delivery, rather than inventing a ranking.

## Carry one run record into application evidence

The measured Infrai leg is intentionally narrow: retrieve an identified cron run and submit its record to the logging capability. It demonstrates the cross-capability handoff with the same key and base URL. It does not execute the pricing rule or send a heartbeat.

Use the public discovery entry for `logs.ingest` to obtain its current request schema and runnable example. Save a valid request body in the `LOG_INGEST_TEMPLATE_JSON` environment variable. Set `LOG_RECORD_POINTER` to a JSON Pointer identifying an existing string field in that body where the serialized run record should go. This makes the field selection explicit without guessing ingestion fields. Use synthetic staging data.

Save the following as `handoff.ts` and run it with a TypeScript runtime. It requires a runtime with built-in `fetch`, plus `INFRAI_API_KEY`, `CRON_ID`, `CRON_RUN_ID`, and the two template settings above. The template is an input copied from discovery, not a new API shape defined by this article.

```ts
function required(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing environment variable: ${name}`);
  return value;
}

const baseURL = "https://api.infrai.cc/v1";
const apiKey = required("INFRAI_API_KEY");
const cronId = required("CRON_ID");
const runId = required("CRON_RUN_ID");
const pause = (ms: number) =>
  new Promise<void>((resolve) => setTimeout(resolve, ms));

async function request(
  path: string,
  method: "GET" | "POST",
  body?: unknown,
  idempotencyKey?: string,
): Promise<string> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const headers: Record<string, string> = {
      Authorization: `Bearer ${apiKey}`,
    };
    if (body !== undefined) headers["Content-Type"] = "application/json";
    if (idempotencyKey) headers["Idempotency-Key"] = idempotencyKey;

    const response = await fetch(baseURL + path, {
      method,
      headers,
      body: body === undefined ? undefined : JSON.stringify(body),
    });
    const text = await response.text();

    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      let waitMs = 1000 * 2 ** attempt;
      if (retryAfter !== null) {
        const seconds = Number(retryAfter);
        const serverWait = Number.isFinite(seconds)
          ? seconds * 1000
          : Date.parse(retryAfter) - Date.now();
        if (Number.isFinite(serverWait)) {
          waitMs = Math.max(waitMs, serverWait, 0);
        }
      }
      await pause(waitMs);
      continue;
    }

    if (!response.ok) {
      throw new Error(`${method} ${path}: ${response.status} ${text}`);
    }
    return text;
  }
  throw new Error("Retry budget exhausted");
}

function replaceString(
  body: unknown,
  pointer: string,
  value: string,
): void {
  if (!pointer.startsWith("/")) throw new Error("Expected a JSON Pointer");
  const keys = pointer.slice(1).split("/").map(
    (key) => key.replace(/~1/g, "/").replace(/~0/g, "~"),
  );
  let cursor: unknown = body;

  for (const key of keys.slice(0, -1)) {
    if (
      typeof cursor !== "object" || cursor === null ||
      !Object.hasOwn(cursor, key)
    ) throw new Error("Pointer must select an existing field");
    cursor = (cursor as Record<string, unknown>)[key];
  }

  const leaf = keys[keys.length - 1];
  if (
    typeof cursor !== "object" || cursor === null ||
    !Object.hasOwn(cursor, leaf) ||
    typeof (cursor as Record<string, unknown>)[leaf] !== "string"
  ) throw new Error("Pointer must select an existing string field");

  (cursor as Record<string, unknown>)[leaf] = value;
}

async function main(): Promise<void> {
  const template: unknown = JSON.parse(required("LOG_INGEST_TEMPLATE_JSON"));
  const pointer = required("LOG_RECORD_POINTER");
  replaceString(template, pointer, "");

  const runRecord = await request(
    `/cron/runs/get/${encodeURIComponent(cronId)}/${encodeURIComponent(runId)}`,
    "GET",
  );
  replaceString(template, pointer, runRecord);

  const key = [
    "pricing-rehearsal",
    encodeURIComponent(cronId),
    encodeURIComponent(runId),
  ].join(":");

  await request("/logs/ingest", "POST", template, key);
  console.log("Run record submitted for investigation.");
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

The first response becomes a string value in the second request. Nothing in the example assumes a run-status field, searches with undocumented filters, or derives an API path from a description. The two operation paths are the documented run retrieval and log ingestion paths. Inspect the response contract before interpreting a retrieved record as successful business completion.

Rate-limit responses get bounded exponential backoff, honoring a longer Retry-After value. Other unsuccessful responses surface their status and body. The write uses a stable, client-supplied idempotency key for retries of the same run-record submission. Infrai documents a default 24-hour deduplication window; keep this rehearsal inside that window rather than treating the key as permanent duplicate prevention.

For the experiment, a pass on this leg means the known run record is submitted successfully and can be inspected as application evidence. That is separate from the heartbeat pass criteria. Run records, dead-letter evidence, and captured errors are investigation inputs worth correlating through a shared credential where their documented contracts support it; this two-operation example measures only the run-to-log handoff.

Keep the scheduled trigger short. If pricing work requires more than 900 seconds, use a cron trigger plus a queue worker. For a standard queue, make the business update idempotent because delivery is at least once. The durable pricing result, rather than a successful enqueue, is the completion boundary for the heartbeat.

## Limits that change the decision

Infrai is not the right choice as the sole missed-run monitor; choose Healthchecks or evaluate Sentry Cron Monitoring for that responsibility. The shared-key integration is a different benefit.

A heartbeat detects a missing confirmation.

It doesn't prove that the new rent calculation is correct. A worker can complete the wrong calculation on time, so business checks for pricing correctness remain a separate release gate.

Logs have a different limit. They explain observed execution, but they cannot emit their own evidence when execution never begins. Keep missed-run notification in the heartbeat system; if you choose to derive additional alerts from queried logs or metrics, budget for a polling component and a separate notification destination.

The four-slot rehearsal measures specific failure modes under explicit timing assumptions. It establishes neither production uptime nor broad geographic coverage. For a specialist cron-monitoring requirement, Healthchecks or Sentry Cron Monitoring deserves the direct trial. For an AWS queue workflow, keep its queue evidence in the comparison. Expand the pricing flag only after the chosen configuration distinguishes deliberate skips, successful completion, and an absent run.

## Further reading

### References

Sources for the comparison and implementation:

- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Sentry Cron Monitoring documentation](https://docs.sentry.io/product/crons/)
- [Amazon SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
- [Amazon CloudWatch documentation](https://docs.aws.amazon.com/cloudwatch/)
- [Grafana documentation](https://grafana.com/docs/grafana/latest/)
- [Datadog documentation](https://docs.datadoghq.com/)

If the shared run-record and logging boundary fits your system, start with the first-party documentation at https://docs.infrai.cc/en/guides/metrics/answers/nodejs-uptime-health-monitoring-api-status-endpoint-cro/.
