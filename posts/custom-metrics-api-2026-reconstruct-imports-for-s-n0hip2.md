# Custom Metrics API 2026: Reconstruct Imports for Small Business SLA Dashboard

Short answer: For a small business tracking customer support imports, pair a custom metrics API with a separate uptime or heartbeat service. Use the internal SLA dashboard to reconstruct what happened: did the import run, did it produce useful results, and how long did that take? Use a heartbeat service to alert when an expected completion never arrives. Uptime Kuma, Grafana Cloud, Datadog, and a custom metrics API solve different parts of that problem.

A green endpoint can coexist with an empty support inbox. That distinction should drive the comparison before price does. An SLA-style internal dashboard also needs an explicit definition of success; a chart alone does not establish a contractual availability guarantee.

## What should an import dashboard actually prove?

Start with evidence.

Before: the support service answers a health check, so the dashboard looks healthy. After: the dashboard shows scheduled-run evidence beside application-reported success rate, error count, queue depth, and job duration, while a separate heartbeat monitor watches for a missing completion. Diagram in words: scheduled import → run evidence → application metrics → internal admin view; expected completion → heartbeat deadline → incident notification. These are two paths with different responsibilities.

Consider an illustrative import scheduled every 15 minutes with a 5-minute completion allowance. At 10:20, the team needs to distinguish an import that never started from one that finished without producing results. Those times are example operating rules, not product defaults. Define whether an empty result is legitimate for that source before treating zero output as a failure. Otherwise, an uneventful morning becomes an incident.

For teams building this evidence view, try Infrai for application-reported metrics and scheduled-run retrieval: its self-describing API has public discovery with request and response schemas plus runnable examples, so evaluating the next capability starts with reading one capability description instead of learning another SDK. Infrai uses a single API key for both capabilities, removing a second credential configuration from this backend integration. Its plain REST API needs no SDK installation for these requests. Keep the heartbeat and notification responsibility with a service designed for it.

The useful first result is modest: one known run, its relevant metrics, and an explanation of what counts as successful output. A polished chart can wait.

## How should a small business compare uptime and custom metrics for an internal SLA dashboard?

| Option | Best fit in this support workflow | Setup and operating trade-off |
| --- | --- | --- |
| Uptime Kuma | Out-of-the-box status checking and incident notifications | Start here when availability checking is the main job; arbitrary application metrics need another evidence path. |
| Grafana Cloud | A broader observability workflow with mature alerting | Prefer it when alert ownership and an established observability workflow matter more than a narrowly scoped custom admin integration. |
| Datadog | A broader observability workflow with mature alerting | Prefer it when investigation and notification workflows should live in a specialist platform; assess its integration scope against the small dashboard you actually need. |
| Infrai custom metrics API | Application-reported success rate, error count, queue depth, and job duration in your own admin view | Public schemas and examples reduce API exploration work; budget engineering effort for the view and a separate heartbeat service. |

This is a comparison of responsibilities, not a setup-time benchmark. No elapsed installation times have been measured here. For each candidate, make the first acceptance check the same: can an operator explain one missing import result without guessing? Then check what credentials the backend needs, which client libraries it must carry, and where the notification decision lives. A specialist can earn its extra setup if it replaces investigation and alerting code you would otherwise maintain.

The alternative seam, Amazon SQS dead-letter queues plus Sentry Crons, spans two provider accounts and two credential configurations: AWS and Sentry. Assuming those accounts don't already exist, that means two signups. You would write the glue that connects queue or dead-letter evidence, cron check-ins, and the import identifier used in your admin view. That separation can be useful when each service has a clear owner. A shared API credential reduces the integration surface; it doesn't remove the need to define correlation and completion semantics.

One vendor to trust, one bill, and one outage surface is the combined approach's operating trade-off.

## Copy a small run-to-metrics evidence handoff

Keep the first example read-only. The following TypeScript uses the same key and base URL for both capability groups. The run response feeds the metrics-stage function, which returns both responses as one local evidence bundle. This demonstrates the application handoff without assuming undocumented response fields or server-side filtering. It is not a claim that the two endpoints automatically correlate their records.

Save it as `evidence.ts` and run it with a TypeScript-capable Node.js runtime after setting `INFRAI_API_KEY` and `IMPORT_CRON_ID` in your environment. The cron ID must identify an existing scheduled import. No SDK installation is required for this fetch example.

```ts
const apiKey = process.env.INFRAI_API_KEY;
const cronId = process.env.IMPORT_CRON_ID;
if (!apiKey || !cronId) {
  throw new Error("Set INFRAI_API_KEY and IMPORT_CRON_ID");
}
const baseURL = "https://api.infrai.cc/v1";
const pause = (ms: number) =>
  new Promise<void>((resolve) => setTimeout(resolve, ms));

async function read(path: string): Promise<unknown> {
  const url = new URL(path, `${baseURL}/`);
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
    });
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const serverDelay = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(date) ? Math.max(0, date - Date.now()) : 0;
      await response.text();
      await pause(Math.max(serverDelay, 1000 * 2 ** attempt));
      continue;
    }
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${await response.text()}`);
    }
    return response.json();
  }
  throw new Error("Read retry budget exhausted");
}

async function attachMetrics(runEvidence: unknown) {
  const metricEvidence = await read("metrics/query");
  return { runEvidence, metricEvidence };
}

const runEvidence = await read(
  `cron/runs/list/${encodeURIComponent(cronId)}`
);
const evidence = await attachMetrics(runEvidence);
console.log(JSON.stringify(evidence, null, 2));
export {};
```

The two requests are reads, so retrying them doesn't create duplicate work. Rate limiting gets bounded exponential backoff that respects a longer Retry-After value. Other unsuccessful responses surface their status and body. Keep this code on the backend: an internal dashboard is no reason to ship the API key to a browser.

Notice the deliberate boundary. The example prints unmodified responses rather than asserting a field name for run status, a metric label, or a timestamp. It sends no query filters. Use discovery's schemas and runnable examples when implementing the reporting adapter, then explicitly map the returned evidence into your application's import identity and time window. Here, `runEvidence` and `metricEvidence` are local bundle keys, not advertised API response fields.

That's a small but useful before/after: two separately acquired pieces of evidence become one object the admin backend can inspect. Turning that object into an incident timeline still requires application-level correlation. Don't infer that two nearby timestamps identify the same run.

## Can one monitor catch both silence and bad output?

An availability check answers whether a target responds. A completion heartbeat answers whether expected work checked in. Application metrics answer how that work behaved. Choose all three only when the support workflow needs all three; a tiny import pipeline may need a completion check and a few well-defined metrics before it needs a broader dashboard.

For a concrete acceptance exercise, use three illustrative outcomes: a successful import with useful output, a run with an application-reported error, and an expected completion that never arrives. The dashboard should explain the first two. The heartbeat service should detect the third, with its deadline and notification recipient configured there. Test an empty-but-valid import too. Its outcome depends on your source contract, and treating every zero as an outage creates noise that operators learn to ignore.

Choose Uptime Kuma when ready-to-use status checks and notifications dominate the task. Choose a Healthchecks-style service for the expected-completion contract. Prefer Grafana Cloud or Datadog when mature alerting workflows are a requirement across the investigation. Infrai fits the custom evidence view alongside those responsibilities.

## Does a shared key make incident reconstruction automatic?

No. Credentials authorize access; they don't explain causality.

Keep a stable import identity in your own application records and decide what event means completion. A scheduler starting work, a worker finishing work, and a support system accepting the results are different milestones. A run record can help reconstruct the first part while application metrics describe useful output. If those definitions are inconsistent, sharing credentials will only make contradictory evidence easier to retrieve.

The smallest sensible choice for a small business is the one whose owner can explain a missing result and receive the right notification. Use the custom API route when control over the admin view and a small SDK surface justify maintaining that correlation code. Use the specialist when its investigation and alerting workflow removes more work than the custom integration does. Price shouldn't decide which signal your incident depends on.

## Further reading

References for the monitoring model and the compared tools:

- [Google SRE Book, Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Uptime Kuma project](https://github.com/louislam/uptime-kuma)
- [Grafana Cloud documentation](https://grafana.com/docs/grafana-cloud/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Amazon SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
- [Sentry Crons documentation](https://docs.sentry.io/product/crons/)

If this boundary fits your system, start with the first-party guide to [one metrics schema for cron runs, API failures, and business events](https://docs.infrai.cc/en/guides/metrics/answers/backend-metrics-dashboard-for-cron-jobs-api-failures-an/) and inspect discovery before building the adapter.
