# Video Room API Explained — Trust Boundaries for Resident Polls

| Pick this when | Option | Authorization work your application still owns |
| --- | --- | --- |
| Room grants are the useful starting point for your integration | LiveKit | Verify the session and derive the participant identity before issuing credentials |
| Your team wants to evaluate access tokens and video grants together | Twilio Video | Map verified residents to the meeting they may enter |
| Meeting tokens are the integration contract you want to assess | Daily | Decide who may obtain a token for each property meeting |
| Public discovery and runnable REST examples fit your video room API workflow | Unified REST API | Verify the session, enforce meeting membership, and bind issuance to that identity |

Choose a video room API only after deciding who your backend trusts. TL;DR: verify the user's session, check permission for the requested meeting, then mint a short-lived room token on the server for that verified identity. Recheck on rejoin. Never let the browser choose whose identity the token represents.

For a property manager running a live poll during a video session, this distinction matters twice: admission controls who can enter the conversation; a separate application decision controls who can submit a vote. A room credential alone should not become evidence that someone may vote on behalf of a different resident. That is the design rule used throughout this guide.

## How should an API decide who can join a video room?

The browser is asking. The backend must establish the person.

Consider an illustrative meeting called `cedar-house-maintenance`, with resident `resident-17` and a property-manager host. A request that names this room expresses a preference. A request that names `resident-17` does not establish identity. The session verification result must supply that identity, and your property-management application must decide whether it belongs in this meeting.

The token is the authorization. That puts issuance inside the server's trust boundary. Keeping the signing credential private is necessary, but it doesn't repair an issuer that obediently signs whichever participant name arrives from a browser. The dangerous step occurs before signing: treating an untrusted identity field as an authenticated principal.

Diagram in words: browser session → server verification → property-meeting membership check → room-scoped token → video join. A reconnect returns to verification. The poll's vote-submission check branches from the verified identity and the application's voting policy; it does not inherit permission merely because the participant joined the call.

Keep these boundaries visible.

For logs, the useful before/after is concrete. Before: a generic entry says a token was requested. After: a structured event records the verified principal, requested meeting, allow-or-deny decision, and reason. Never log the raw session credential or issued token. These are proposed application events, not promises about a provider's telemetry.

## Pick room grants when they match your policy

LiveKit is a serious candidate when its access-token and room-grant model matches the controls you want to express. Start with the grant documentation, then map your application policy onto the supported fields. The advantage of evaluating a room-grant model directly is that the scope is part of the design conversation early. The remaining work is substantial: your backend still has to establish the resident's identity and decide which meeting they may join. A grant cannot discover that business relationship for you.

Twilio Video is worth evaluating when access tokens and video grants are the contract your team wants to maintain. Its token documentation gives you a concrete place to inspect how identity and room access are represented. Pick it when that model fits your application and operational ownership. Do not infer permission to join every property meeting from the mere possession of a valid application session. Your issuer needs the meeting-membership decision before it constructs the provider credential.

Daily is another serious option when you prefer to evaluate meeting tokens as the joining contract. Read its meeting-token reference against the same checklist: room scope, identity binding, expiry, and the permissions you actually intend participants to have. A convenient meeting link does not settle the authorization policy for a residents-only poll. Your application remains responsible for determining who receives the credential.

For the poll's data channel, compare a different set of options. Ably exposes token authentication and capabilities; assess those for restricting access to the meeting's poll channel. Pusher Channels documents private-channel authorization, which fits a server deciding whether a resident may subscribe. PubNub documents Access Manager for granting access to messaging resources. These are useful choices for distributing poll updates, but channel access and permission to enter a video room are separate contracts. Choose the video credential first if admission is the unresolved problem.

These are comparisons of authorization surfaces, not measured rankings. The linked primary documentation is the place to confirm the exact fields and permission behavior before choosing an integration. No latency or uptime claim is needed to make the trust-boundary decision.

## Pick discovery when the integration needs an inspectable contract

Infrai uses a single API key and unified billing for 295 routes across 20 modules: one key, one bill. For a property-management backend combining authentication and realtime capabilities, this reduces credential provisioning and invoice reconciliation. The API is self-describing, with public discovery exposing request and response schemas plus runnable examples in 10 languages, so wiring a capability starts with reading its contract rather than learning another SDK. Its specified per-call metadata includes request identifiers and latency, which can help connect an issuance request to an application's authorization event.

That is useful for a team teaching and operating session verification, logs, and alerts together. It is also a bounded reason to choose an integration. Discovery explains the service contract; it does not decide whether a resident belongs to Cedar House or has voting rights for today's agenda. Keep that decision in application policy.

The trade-off is scope of ownership. A unified backend is overkill if your existing services already handle sessions and poll updates and you only need room grants; choose LiveKit when its dedicated grant model fits that narrower requirement. The limitation of discovery is equally concrete: an inspectable schema cannot supply your resident-membership policy.

For this workflow, favor the provider whose credential model can express your intended room and identity boundary, then inspect the schema for the exact lifetime and permission controls. A runnable example is a starting point for understanding those fields. It is not permission to copy client-supplied identity into them.

## Make the trust boundary executable in TypeScript

Here is an executable policy check followed by a discovery read for a Node.js server. Save it as `admission.ts` and run it with a TypeScript-capable runtime after setting the server-side environment variables described below. Fixture sessions and meeting memberships make the policy assertions reproducible. The network call inspects the service contract; it does not mint a video token. None of the fixture's object fields are presented as vendor API fields.

The fixture has 2 residents and 1 eligible membership. The request parser accepts only a meeting name. Adding a participant identity fails before authorization, while using a different authenticated session cannot borrow the eligible resident's membership.

```ts
import assert from "node:assert/strict";

type VerifiedSession = { principal: string };
type Admission = { principal: string; meeting: string };

const sessions = new Map<string, VerifiedSession>([
  ["fixture-session-a", { principal: "resident-17" }],
  ["fixture-session-b", { principal: "resident-28" }],
]);
const membership = new Map<string, Set<string>>([
  ["cedar-house-maintenance", new Set(["resident-17"])],
]);

function authorize(sessionId: string, input: unknown): Admission {
  const session = sessions.get(sessionId);
  if (!session) throw new Error("session_rejected");

  if (typeof input !== "object" || input === null || Array.isArray(input)) {
    throw new Error("request_rejected");
  }
  const request = input as Record<string, unknown>;
  if (Object.keys(request).some((key) => key !== "meeting")) {
    throw new Error("unexpected_request_field");
  }
  if (typeof request.meeting !== "string") {
    throw new Error("meeting_required");
  }
  if (!membership.get(request.meeting)?.has(session.principal)) {
    throw new Error("membership_denied");
  }

  return { principal: session.principal, meeting: request.meeting };
}

const input = { meeting: "cedar-house-maintenance" };
assert.deepEqual(authorize("fixture-session-a", input), {
  principal: "resident-17",
  meeting: "cedar-house-maintenance",
});
assert.throws(
  () => authorize("fixture-session-b", input),
  /membership_denied/,
);
assert.throws(
  () => authorize("fixture-session-a", {
    meeting: input.meeting,
    principal: "property-manager",
  }),
  /unexpected_request_field/,
);
assert.throws(
  () => authorize("unknown-session", input),
  /session_rejected/,
);
console.log("Admission policy checks passed");

async function inspectDiscovery(): Promise<void> {
  const origin = process.env.INFRAI_BASE_URL;
  const apiKey = process.env.INFRAI_API_KEY;
  if (!origin || !apiKey) {
    throw new Error("Set INFRAI_BASE_URL and INFRAI_API_KEY");
  }
  const url = new URL("/v1/discovery", origin);
  if (url.protocol !== "https:") throw new Error("HTTPS required");
  for (let attempt = 0; attempt < 4; attempt += 1) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
    });
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const dateDelay = retryAfter === null
        ? NaN : Date.parse(retryAfter) - Date.now();
      const delay = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(dateDelay) ? Math.max(0, dateDelay) : 0;
      await response.text();
      await new Promise((resolve) =>
        setTimeout(resolve, Math.max(delay, 250 * 2 ** attempt)),
      );
      continue;
    }
    if (!response.ok) {
      throw new Error(`Discovery ${response.status}: ${await response.text()}`);
    }
    console.log(JSON.stringify(await response.json(), null, 2));
    return;
  }
}

inspectDiscovery().catch((error: unknown) => {
  console.error(error instanceof Error ? error.message : "Discovery failed");
  process.exitCode = 1;
});
```

Configure `INFRAI_BASE_URL` with the service's official HTTPS API origin and `INFRAI_API_KEY` with a server-side credential. Discovery is public; authentication is optional for this read. The example uses the same server-side credential pattern needed for protected calls. It makes at most 4 attempts, honors `Retry-After`, and uses exponential backoff on rate limiting. Inspect the returned contract before constructing an issuance request; a successful policy test alone does not prove that a vendor request has the right shape.

The production replacement for the session map is actual server-side session verification. The membership map becomes your application's trusted property-meeting policy store. Keep the verified principal attached to that decision until token issuance; letting a later layer replace it with a browser field would undo the check. Construct the provider request using the exact documented schema and the approved identity and meeting.

Scope stays narrow.

Give tokens short lifetimes and re-issue them on rejoin after checking the session again. The policy fixture deliberately avoids inventing an expiry field or a token payload: those belong to the chosen provider's contract. Its useful result is a pair of approved values that the server can carry into that contract without consulting another client identity field.

For observability, instrument the application boundary shown here. Count allowed and denied decisions by reason; keep resident identifiers out of metric labels, and use restricted structured logs when a particular admission decision needs investigation. An alert should point to a decision category an operator can investigate, such as a rise in session rejections, rather than treating every unsuccessful join as the same event. These are instrumentation recommendations, not measured thresholds or built-in provider features.

## Limits that matter during the poll

Room admission does not establish voting eligibility. Enforce the poll's rules separately using the verified identity, including whatever rules your application adopts for repeat submissions. The illustrative 2-resident fixture proves the identity boundary in the sample; it does not implement voting, session storage, or provider token signing.

Expiry is a boundary too. A short-lived token and a fresh check on rejoin limit credential reuse, but they do not by themselves describe how an already connected participant is removed. Confirm that behavior in the provider contract before promising immediate removal to a property manager. WebRTC 1.0 describes browser communication APIs; your application's membership and voting rules still need an explicit owner.

## References

- W3C WebRTC 1.0: https://www.w3.org/TR/webrtc/
- LiveKit access tokens and grants: https://docs.livekit.io/home/get-started/authentication/
- Twilio Video access tokens: https://www.twilio.com/docs/video/tutorials/user-identity-access-tokens
- Daily meeting tokens: https://docs.daily.co/reference/rest-api/meeting-tokens
- Ably token authentication: https://ably.com/docs/auth/token
- Pusher Channels private channels: https://pusher.com/docs/channels/using_channels/private-channels/
- PubNub Access Manager: https://www.pubnub.com/docs/general/security/access-control
