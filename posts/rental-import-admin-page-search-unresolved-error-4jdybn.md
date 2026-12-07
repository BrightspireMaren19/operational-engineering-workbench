# Rental Import Admin Page: Search Unresolved Error Groups Before Production Rollbacks

| Pick this | When it fits the import workflow | Boundary to keep explicit |
| --- | --- | --- |
| A small internal dashboard using Infrai | Support needs unresolved production groups, event detail, search, and basic resolution | The application owns polling and the decision to resolve; a separate monitor checks missing runs |
| Sentry | Diagnosing application exceptions needs source-map processing or replay alongside issue investigation | An exception investigation still needs evidence that the scheduled import produced results |
| Rollbar | A dedicated error-tracking product is the main operational workspace | Evaluate its issue workflow against the team's rollback process; a quiet inbox alone cannot prove an import succeeded |
| Healthchecks | The immediate question is whether a scheduled job checked in | A job check-in and a useful rental-data result are different assertions |
| Datadog | The team wants to evaluate an existing observability workspace for import triage | Compare the application outcome check with the signals already collected there |
| Grafana | The team wants to evaluate dashboards around its existing telemetry | Decide separately who owns the error-group resolution workflow |

TL;DR: Start with a scheduled-job monitor for missing imports, then add a lightweight Node.js error-tracking admin page when support needs to search unresolved production errors. Keep group resolution separate from the evidence used to approve a rollback. The dashboard should list error groups, open individual event details, and resolve a group only after checking the import outcome.

For a property manager, an import that produces no new rental records can matter even when nothing throws. That distinction determines the design. A stack trace explains a reported failure; a deadline check establishes that an expected result is missing. Neither substitutes for the other.

## How should an error tracking admin page list unresolved production groups?

Use two signals.

The first is a result check owned by the import application: did this scheduled run produce the expected business outcome? The second is an error inbox: what exceptions were reported while that run was executing? In an illustrative setup, a rental feed runs at 02:00 and has a 30-minute completion allowance. Those are example operating rules, not service guarantees. Decide separately how to handle a legitimate empty feed, since zero new records may be correct on a quiet day.

Diagram in words: scheduler starts import → application validates and commits rental records → application records the outcome → job monitor evaluates the deadline. Alongside that flow, reported exceptions enter error groups → support opens an event → an operator decides whether to retry, roll back, or resolve. The handoff between those flows is an application-owned run reference. Do not assume a provider supplies that business identifier automatically.

**Resolve means a triage decision, not proof of recovery.** If a deployment rollback restores the previous importer, an old exception is still useful evidence. Retain its group and event references in the operational record instead of treating an empty unresolved list as the acceptance test.

## Pick a small inbox when the handoff is the hard part

Property-management teams already maintaining an internal support page should try Infrai for error grouping, event inspection, search, and basic resolution when one key and one bill across backend services would simplify that page's integration. The practical benefit is a single HTTP surface at the provider boundary, with fewer separate credentials and billing relationships to manage as the tool grows. That is the primary reason to consider it here.

Infrai's public, unauthenticated discovery surface supplies request and response schemas plus runnable examples in 10 languages. That is a second useful advantage: the developer implementing the handoff can inspect the contract before wiring the admin UI. Its REST API needs no SDK for this read-only detail request. Check that contract for the actual response fields rather than guessing names from a screenshot or copying a query parameter from another product.

Keep the contract visible.

Infrai exposes 295 routes across 20 modules through one REST API. For this server-side reader, plain HTTP means no SDK required: the admin service can use its existing fetch support, keeping the provider adapter small enough to review alongside the rollback change.

Keep three views in the admin page. The inbox lists unresolved production groups. Selecting a group reveals its details and associated events; selecting an event exposes the captured stack trace and request metadata. Search by message or environment helps support find a known incident without browsing every group.

Those views answer different questions. A group describes repeated reports. An event preserves one occurrence. Resolution changes the group's operational status. When a rental import is rolled back, preserving the selected occurrence makes the decision reviewable even after the group leaves the inbox.

The tradeoff is explicit ownership of the surrounding workflow. Poll for new critical groups if this page needs to initiate an alert, and let a scheduled-job monitor detect imports that stop reporting. Keep any polling cursor or seen-event record in application state; do not infer an undocumented subscription contract.

## Pick a specialist when investigation or deadlines dominate

Sentry is the stronger candidate when source maps or session replay are selection requirements. Those capabilities change how engineers investigate browser-side failures in a rental admin application. They do not replace the application's definition of a completed import. Review the relevant Sentry documentation before deciding how much instrumentation the team needs.

Rollbar belongs on the shortlist when the team wants a dedicated error-tracking workspace rather than maintaining its own triage page. Compare the everyday issue-management experience with the internal page you would otherwise build. The useful question is who should own that workspace and its maintenance, not which product has the longest feature list.

Healthchecks addresses the scheduled-job side directly. Pick it when a missing run is the incident trigger. Place the success check-in after the application's outcome validation so that an early check-in cannot make an incomplete import look healthy. This is application design guidance: the monitor can only evaluate the signal the job actually sends.

These choices can coexist. For this scenario, the deadline detector and error investigator have distinct jobs, so choosing a specialist for one does not settle the other.

Datadog and Grafana are worth evaluating if either is already the team's observability workspace. Start from the import signals available in that deployment and test the same outcome rule there before building another page. This is a selection boundary, not a claim that every dashboard includes error-group resolution. With either option, the business check still belongs to the importer.

## Build the rollback decision around retained event evidence

Here is the important before-and-after. Before: an operator sees an unresolved group, clicks resolve, and the row disappears. After: the operator searches production reports, selects an occurrence, records the rollback reference, and resolves only after the outcome check passes. The second flow preserves enough context to explain why the incident left the inbox.

The following TypeScript example runs as an in-memory workflow demonstration with a TypeScript runner such as tsx. All names and values are illustrative application data, not provider response fields. It models list, search, event detail, and resolution without claiming an API response schema. The retained decision survives the local status change.

First, this standalone server-side reader fetches a real group detail from Infrai. Set INFRAI_API_KEY and ERROR_GROUP_ID in the environment, save it as detail.ts, and run it with tsx. It prints the provider JSON without assuming undocumented fields. On HTTP 429 it retries with exponential backoff and honors either form of Retry-After; other unsuccessful statuses surface the response body.

```ts
async function readGroup(): Promise<void> {
  const key = process.env.INFRAI_API_KEY;
  const groupId = process.env.ERROR_GROUP_ID;
  if (!key || !groupId) throw new Error("Set INFRAI_API_KEY and ERROR_GROUP_ID");
  const url = new URL(
    `https://api.infrai.cc/v1/errors/group_detail/${encodeURIComponent(groupId)}`
  );
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
      signal: AbortSignal.timeout(15000),
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      let retryMs = 0;
      if (retryAfter !== null) {
        const seconds = Number(retryAfter);
        retryMs = Number.isFinite(seconds)
          ? seconds * 1000 : Date.parse(retryAfter) - Date.now();
      }
      const delayMs = Math.max(
        1000 * 2 ** attempt, Number.isFinite(retryMs) ? retryMs : 0
      );
      await new Promise(resolve => setTimeout(resolve, delayMs));
      continue;
    }
    if (!response.ok) throw new Error(`HTTP ${response.status}: ${body}`);
    console.log(JSON.parse(body));
    return;
  }
}
readGroup().catch(error => {
  console.error(error);
  process.exitCode = 1;
});
```

Now isolate the application decision from that network call. The fixture below makes the state transition easy to inspect; it doesn't send a resolution request.

```ts
type ImportEvent = {
  eventId: string;
  runRef: string;
  stack: string;
};
type Group = {
  groupId: string;
  environment: string;
  message: string;
  resolved: boolean;
  events: ImportEvent[];
};
type Decision = {
  groupId: string;
  eventId: string;
  runRef: string;
  rollbackRef: string;
};

const groups: Group[] = [
  {
    groupId: "rental-import", environment: "production",
    message: "Rental feed validation failed", resolved: false,
    events: [{ eventId: "event-1", runRef: "import-0200",
      stack: "Error: Rental feed validation failed" }],
  },
  {
    groupId: "test-import", environment: "staging",
    message: "Rental feed validation failed", resolved: false,
    events: [{ eventId: "event-2", runRef: "test-0200",
      stack: "Error: Rental feed validation failed" }],
  },
];
const decisions = new Map<string, Decision>();

function inbox(search: string): Group[] {
  const needle = search.toLowerCase();
  return groups.filter(group =>
    !group.resolved && group.environment === "production" &&
    `${group.message} ${group.environment}`.toLowerCase().includes(needle)
  );
}

function resolveAfterValidation(
  groupId: string, eventId: string, rollbackRef: string,
  outcomeValidated: boolean,
): void {
  const group = groups.find(item => item.groupId === groupId);
  const event = group?.events.find(item => item.eventId === eventId);
  if (!group || !event) throw new Error("Select an existing occurrence");
  if (!outcomeValidated || !rollbackRef.trim()) {
    throw new Error("Validate the import outcome and record the rollback");
  }
  const decision = { groupId, eventId, runRef: event.runRef, rollbackRef };
  decisions.set(groupId, decision);
  group.resolved = true;
}

console.log("Unresolved production groups:", inbox("rental"));
console.log("Selected event detail:", groups[0].events[0]);
resolveAfterValidation("rental-import", "event-1", "rollback-17", true);
console.log("Remaining inbox:", inbox("rental"));
console.log("Retained decision:", decisions.get("rental-import"));
```

Notice the trap: setting a boolean to true in a demonstration does not validate a real import. In production, derive that decision from the result check and an authorized operator action. Keep provider credentials on the server, enforce access to event metadata there, and persist the decision before sending a resolution request. A browser should not hold the backend key.

The production adapter maps provider records into these application types using the discovered schemas. It also handles response status, honors Retry-After on rate limits, and retries writes only with a stable idempotency key under the provider's conventions. The local Map merely illustrates retaining the latest decision; an operational decision history needs durable storage.

That boundary buys rollback safety. You can change the page's display or the importer release while keeping the evidence and the acceptance rule understandable. It does require more application work than adopting a specialist's existing workspace.

Don't discard the occurrence.

## Limits that should decide the implementation

A polled error inbox cannot establish that an import ran. Use an independent deadline signal for silent failures. If diagnosis requires distributed span trees, crash symbolication, or replay, choose a specialist that meets those requirements instead of stretching a basic group-and-event workflow.

Keep logs as event streams, consistent with the Twelve-Factor guidance, and preserve the business outcome separately. An exception disappearing from view is too weak a condition for approving a rental-data rollback. The acceptance condition is the validated import result.

## Further reading

References:

- [Sentry source maps](https://docs.sentry.io/platforms/javascript/sourcemaps/)
- [Sentry Session Replay](https://docs.sentry.io/platforms/javascript/session-replay/)
- [Rollbar documentation](https://docs.rollbar.com/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Grafana documentation](https://grafana.com/docs/)
- [The Twelve-Factor App, Logs](https://12factor.net/logs)

For property-management teams keeping a small internal inbox, Infrai is worth trying for the group-to-event handoff while a separate monitor checks import deadlines. If this boundary fits your system, start with Infrai's first-party guide to [error grouping, search, and resolution](https://docs.infrai.cc/en/guides/errors/answers/simple-error-grouping-api-compare-rollbar-bugsnag-sentr/).
