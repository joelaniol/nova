# `nova.guarded_login`

High-level guarded macro for login form submissions, featuring integrated Auth Surface Detection (ASD) that distinguishes between authentication rejections and multi-factor (2FA/MFA) follow-up states.

---

## 1. Overview

Logging into websites autonomously is fraught with failure states: incorrect credentials trigger error alerts, rate limits block further attempts, or the application transitions into an intermediate Two-Factor Authentication (2FA/TOTP) screen.

`nova.guarded_login` addresses this with a built-in transition contract built on Nova's Auth Surface Detection (ASD) signals:
* **Precondition:** the page must show a visible login wall (`auth.loginWallVisible`) before the click is dispatched.
* **Success:** the login is verified only once ASD reports `auth.loggedIn`.
* **Explicit Failure Trapping:** an ASD-detected auth error (`auth.authError`) is a forbidden postcondition and fails verification.
* **MFA/Identity-Step Handling:** a detected MFA challenge, a federated-login redirect, or a generic identity step (ASD's `auth.mfaChallenge` / `auth.stage` signals) is matched as an **ambiguous** postcondition rather than a plain failure, so `verifyState` comes back `"indeterminate"` instead of `"failed"` and the agent is not told to just retry the same credentials.

**Upcoming in 1.0.0-alpha.23, not published yet:** when the page then waits for the person (confirm on the phone or in an app, a code, a passkey), the call ends at once with `status: "awaiting_user_approval"` instead of an unverified result.

* `approval` says what the page asks for: `kind` (`app`, `code` or `passkey`), `text` (its own sentence), `number` (a number to enter in the app) and `deadlineUtc`, where the page names a time.
* Nova tells the user with a notification.
* `wait` holds a background command that ends when the page has gone on or its time is over. [`nova.wait_continue`](../downloads/nova-wait-continue.md) with the `watchId` then says how it ended: `signed_in`, `page_went_on`, `sign_in_form_again`, `timed_out`, `tab_closed` or `tab_taken_over`.
* The user can type the code or press "Continue" in the tab; it stays with the agent. If the user opens something else there, the tab is theirs and Nova stops watching it.
* The form must not be sent again meanwhile: that sends the user another request.

* **2FA / MFA Resilient:** Does not crash or panic when two-factor authentication is requested.
* **Rate-Limit Prevention:** `non_idempotent` retry policy means a failed call is never advised to just retry the same credentials.
* **Blocker Clearance:** Not automatic by default. Pass `autoDismissBlockers: true` to have Nova dismiss overlays covering the login button, or detect them via `overlayDetected` and dismiss with `nova.cmp_apply`/`nova.dismiss_blockers` yourself.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `targetId` | `string` | No | `"active"` | — | Target ID from nova.tabs (sandbox or browser tab ID), or 'active' / 'activeBrowserTab'. |
| `activateIfNeeded` | `boolean` | No | `true` | — | For an explicit concrete inactive targetId, temporarily activate that Nova target before physical pointer dispatch (the person sees that tab for that moment). Defaults true. Omitted/'active' targets are never auto-retargeted, and Nova never foregrounds the app window. |
| `restoreActiveTarget` | `boolean` | No | `true` | — | After automatic activation, restore the previously active Nova target whatever the outcome (navigation, popup, failure) if no user or competing target switch occurred. Ignored when no automatic activation happened. |
| `selector` | `string` | No | — | — | CSS selector. Supports ' \>\>\> ' combinator to pierce Shadow DOM boundaries (e.g. 'my-component \>\>\> .inner-button'). |
| `frameId` | `string` | No | — | — | Optional frame ID from nova.perceive(deep=true): frames\[\] or opaqueFrames\[\] (a frame of another site works unless the user turned off agents clicking and typing in embedded content; nova.guarded\_login never signs in there). For selector-based calls, Nova resolves and clicks the selector inside that iframe and also scopes the auto-generated guarded assertions to the same frame. Not supported together with ctaRef. |
| `ctaRef` | `integer` | No | — | — | CTA v3 handle reference (from perceive cta\_detection\_v3). If set, clicks by ref instead of selector. Requires ctaRev. |
| `ctaRev` | `integer` | No | — | — | CTA revision from perceive response. Required when ctaRef is used. |
| `button` | `string` | No | `"left"` | `left`, `middle`, `right` | Mouse button: 'left' (default), 'middle', 'right'. |
| `clickCount` | `integer` | No | `1` | 1–3 | Click count: 1=single, 2=double, 3=triple click. |
| `timeoutMs` | `integer` | No | `10000` | 0–300000 | Max ms to wait for element to appear before failing. Left unset, the click stops early (stoppedEarly says why) when an open modal dialog covers the element, or when on a loaded page that stopped changing nothing matches or the element stays disabled or hidden; set it to wait the full time for content that appears or enables later. |
| `autoDismissBlockers` | `boolean` | No | `false` | — | If true, explicitly auto-dismiss overlays/modals blocking the target element. Default false: use overlayDetected plus cmp\_apply/dismiss\_blockers for consent banners. |
| `autoDismissMode` | `string` | No | `"conservative"` | `conservative`, `aggressive` | Blocker dismissal strategy. 'conservative': common banners only. 'aggressive': all overlay/fixed-position blockers. |
| `pksMode` | `string` | No | `"match"` | `off`, `match`, `telemetry` | PKS phenomenon matching: 'off' suppresses, 'match' returns compact hints, 'telemetry' returns full PKS payload. |
| `pksAdviceMode` | `string` | No | `"match"` | `off`, `match`, `telemetry` | PKS advice lines: 'match' names problems only (failed or drifted selector, file dialog); 'telemetry' adds what an action that worked could teach PKS; 'off' none. |
| `verify` | `string` | No | — | — | Optional post-click JS verification expression. It counts the first moment it is true, so on a page that shows steps before the result it can pass early, and it never satisfies the transition contract. To prove the result: transitionContract.postconditions.success with factKey 'page.textVisible@text=\<text only the result shows\>' plus stabilityMs. |
| `verifyTimeout` | `integer` | No | `3000` | 0–30000 | Max ms to wait for verify expression to become truthy. Only used when verify is set. |
| `waitForNavigation` | `boolean` | No | `false` | — | If true, wait for URL change + page load after clicking. |
| `navigationStrict` | `boolean` | No | `false` | — | If true (with waitForNavigation), ok is true only when click and navigation both succeed. |
| `waitForNavigationTimeoutMs` | `integer` | No | `5000` | 0–30000 | Max ms to wait for navigation (0-30000). Only used when waitForNavigation=true. |
| `includeScreenshot` | `boolean` | No | `false` | — | If true and navigation completes, include a screenshot in the response. |
| `screenshotPolicy` | `string` | No | `"smart"` | `smart`, `always`, `on_failure`, `on_partial_or_failure`, `off` | Capture policy. smart=partial/failure always + sampled success. always=every call. |
| `screenshotMaxWidth` | `integer` | No | — | — | Max screenshot width in pixels. |
| `screenshotMaxHeight` | `integer` | No | — | — | Max screenshot height in pixels. |
| `screenshotFormat` | `string` | No | `"png"` | `png`, `jpeg`, `auto` | Screenshot format. Use 'auto' to fall back to the tool-intent default. |
| `screenshotQuality` | `integer` | No | `80` | 1–100 | JPEG quality (1-100). Only used when screenshotFormat is 'jpeg'. |
| `outputDetail` | `string` | No | `"compact"` | `compact`, `full`, `minimal` | Response verbosity. 'compact': core fields only. 'full': includes diagnostics and telemetry. 'minimal': lean envelope — core contract + actionDispatched/verified + page/target info + never-suppressible safety warnings only; strips guardedCommit, composerResolution, pksAdvice and other inline telemetry. Without outputDetail, a send Nova verified (verifyState='verified') answers in the 'minimal' shape - verifyState, sendEvidence, retryAdvice, reply and every warning stay; an uncertain or failed send keeps the 'compact' diagnostics. Pass outputDetail explicitly to choose the shape yourself. |
| `expectText` | `string` | No | — | — | The label of the button you mean (visible text, aria-label, value or title; contains-match, case and spacing ignored). Among several matches of selector it picks the one reading this text; if none or several read it, nothing is clicked. Use it whenever selector is generic, e.g. selector='form button', expectText='Entwurf speichern'. Not with ctaRef. |
| `expectTextAny` | `array` of `string` | No | — | — | Alternative labels of the same button (1-10); any one is enough. |
| `expectTextExact` | `boolean` | No | `false` | — | Compare the whole label instead of a contained part. |
| `strict` | `boolean` | No | — | — | Refuse the click when selector matches more than one visible element; the refusal lists their labels (candidateLabels). nova.guarded\_submit\_form and nova.guarded\_login do this by default for plain selectors; strict=false turns it off, expectText settles it. |
| `transitionContract` | `object` | No | — | — | Optional extension for the auto-generated guarded transition contract. Use this to add or tighten assertions around the built-in guarded macro template; a list you pass replaces the built-in one, so postconditions.success.any can name the page's own confirmation (e.g. factKey 'page.textVisible@text=\<confirmation text\>', operator eq, expected true); success.any without success.all also drops the built-in success.all, so your signal decides alone. On nova.guarded\_send\_message, built-in send preconditions, success assertions, and retryPolicy stay pinned while your extra assertions are merged additively. Every assertion bucket has the shape { all?, any?, forbidden? }, each a non-empty array of { factKey: string, operator: eq\|not\_eq\|neq\|exists\|not\_exists\|contains\|not\_contains\|gt\|lt\|gte\|lte, expected?: any, frameId?: string }. Full schema and semantics: nova.reference\_doc\_read(docId='mcp'). |
| `transitionContract.actionKind` | `string` | No | — | `dismiss_overlay`, `send_message`, `submit_form`, `select_option`, `custom` | Action classification for stability defaults. 'dismiss\_overlay' tunes for blocker removal, 'send\_message' for chat send actions, 'submit\_form' for classic submits, 'select\_option' for model/sandbox/style switches, 'custom' for caller-defined flows. |
| `transitionContract.preconditions` | `object` | No | — | — | Assertions checked before dispatch. Use this to prove the page is in the expected pre-action state. |
| `transitionContract.postconditions` | `object` | No | — | — | Assertions checked after dispatch. Commit-point actions must include at least one non-empty success/forbidden/ambiguous bucket so Nova can verify the outcome instead of skipping verification. |
| `transitionContract.retryPolicy` | `string` | No | `"non_idempotent"` | `idempotent`, `non_idempotent`, `no_retry` | Retry safety. 'idempotent' is safe to repeat, 'non\_idempotent' allows only cautious retry advice, 'no\_retry' suppresses re-dispatch advice. |
| `transitionContract.ambiguityPolicy` | `string` | No | `"signal"` | `signal`, `retry_once`, `abort` | How ambiguous postcondition matches should be labeled. 'signal' reports indeterminate, 'retry\_once' prefers one safe retry when retryPolicy allows it, 'abort' reports do\_not\_retry. |
| `transitionContract.stabilityWindowMs` | `integer` | No | — | — | Optional stability observation window in milliseconds. Runtime clamps extreme values to guarded-safe bounds. |
| `transitionContract.stabilityMs` | `integer` | No | — | — | Optional stability hold duration in milliseconds. Success must remain true for this long before verification passes. |
| `observe` | `object` | No | — | — | **Upcoming release, not published yet.** See what this action set off, in the same call: requests started by the page's scripts (fetch, XHR, WebSocket, sendBeacon) with method, url, status, ok and duration, whether the page navigated, and optionally the state of an element afterwards. Waits until no request is in flight and nothing new arrived for quietMs, at most waitMs. Pass {} for the defaults. Replaces network\_read before and after the action plus dom\_extract. Document navigations and images are not listed. |
| `observe.waitMs` | `integer` | No | `3000` | 0–15000 | **Upcoming release, not published yet.** Longest wait for the traffic to settle after the action. |
| `observe.quietMs` | `integer` | No | `500` | 100–5000 | **Upcoming release, not published yet.** How long nothing may be in flight or arrive before the traffic counts as settled. |
| `observe.urlContains` | `string` | No | — | ≤ 500 characters | **Upcoming release, not published yet.** List only requests whose URL contains this text (counts still cover all). |
| `observe.maxRequests` | `integer` | No | `20` | 1–100 | **Upcoming release, not published yet.** Most requests listed; requestsOmitted counts the rest. |
| `observe.texts` | `boolean` | No | `true` | — | **Upcoming release, not published yet.** List text that became visible after the action in newTexts: an error next to a field, a toast, a banner, a changed price. Entries inside an alert or live region carry alert:true. Each entry carries a selector that matches exactly its element (when one exists), ready for click\_selector - e.g. a menu item that appeared after opening a menu. The same comparison lists form fields the action changed or emptied in changedFields ({field, from, to}), for example other fields a category choice reset. false skips both. |
| `observe.maxTexts` | `integer` | No | `8` | 1–50 | **Upcoming release, not published yet.** Most new texts listed; newTextsOmitted counts the rest. |
| `observe.after` | `object` | No | — | — | **Upcoming release, not published yet.** Read an element once the traffic settled, like nova.dom\_extract: {selector, properties}. |
| `observe.state` | `object` | No | — | — | **Upcoming release, not published yet.** Also compare the page's client state before the action and after the traffic settled - stores (Redux, Apollo cache, TanStack Query, Relay), localStorage, sessionStorage, cookies (value only as valueChanged), IndexedDB metadata, names of window globals - in observed.stateDiff, as nova.page\_state\_diff does. Pass {} for all sources. Each capture takes up to timeoutMs, the first one before the action runs. |
| `observe.frames` | `object` | No | — | — | **Upcoming release, not published yet.** Also list the WebSocket frames after the action, decoded (Phoenix topic/event/status and the call a reply answers, Socket.IO event and ack, graphql-ws operation), in observed.frames, and put action, requests, responses, frames and observe.state on one clock in observed.timeline with the relation of each link. Pass {} for the defaults. Sockets opened after Nova's network tap was installed on the page are seen fully; of an earlier socket only the page's own sends, undecoded. |
| `observe.bodies` | `boolean` | No | `false` | — | **Upcoming release, not published yet.** Record request and response bodies of the requests this action starts and list them in observed.requests (requestBody, responseBody; each cut at 1000 characters). Arms the network tap's body capture before the action and switches it off again afterwards, so the upload or submit does not have to be repeated after arming. A FormData upload lists its parts: field names, text values, and for files fileName, size, type and lastModified - never the file bytes. Values under secret-looking names (password, token, secret, api\_key, session id) are shown as \[REDACTED\] in url, bodies and protocol, always, and masked lists those names; nova.network\_read with includeBodies shows the values. |
| `observe.stacks` | `boolean` | No | `false` | — | **Upcoming release, not published yet.** List, for each request this action starts, the page's caller stack in observed.requests\[\].stack: up to 16 frames {url, fn, line, col} (1-based) where page code called fetch, XHR, WebSocket or sendBeacon, Nova's own frames removed. Arms the tap's stack capture before the action and switches it off again afterwards. Pass the frames to nova.bundle\_modules(action='locate', frames=\[...\]) for the place in the original source. |
| `observe.maxChars` | `integer` | No | `40000` | 2000–400000 | **Upcoming release, not published yet.** Most characters of JSON observed may take. Over it, bodies are shortened first, then frame payloads dropped, then timeline items, then from the end of whichever of frames, requests and new texts takes the most room, so each keeps its first entries; observed.budget says what was cut. Counts such as requestsTotal stay true. |
| `waitForChange` | `object` | No | — | — | **Upcoming release, not published yet.** Wait until the content of a selector is different from before this action and then holds still - for a result list that reloads after a search, filter or page click while the old list is still shown. Implies observe (defaults, waitMs 10000); the outcome is observed.contentChange (changed, settled, stopReason, countBefore, countAfter), and observe.after is read once it settled. |
| `waitForChange.selector` | `string` | Yes | — | 1–2000 characters | **Upcoming release, not published yet.** CSS selector of the content to compare, e.g. the result list or its rows (the text of all matches counts). |

Capability bundles: `browser_automation`, `form_submission`, `vault_auth`.
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Example Call

```json
{
  "selector": "button#submit-login",
  "waitForNavigation": true,
  "autoDismissBlockers": true
}
```

---

## 4. Return Value Structure

### Successful Full Login
```json
{
  "ok": true,
  "status": "ok",
  "targetId": "tab-101",
  "actionDispatched": true,
  "verified": true,
  "verifyState": "verified",
  "pageUrl": "https://example.com/dashboard"
}
```

### Two-Factor (2FA) / Identity-Step Progression Detected
```json
{
  "ok": false,
  "status": "partial",
  "targetId": "tab-101",
  "actionDispatched": true,
  "verified": false,
  "verifyState": "indeterminate",
  "retryAdvice": "check_postcondition_first",
  "message": "Postcondition ambiguous: credentials were submitted but the page shows an MFA/identity step, not a failure.",
  "pageUrl": "https://example.com/auth/two-factor"
}
```
`retryAdvice` is always one of `safe_to_retry`, `do_not_retry`, or `check_postcondition_first` — never a free-text value.

---

## 5. Operational Best Practices

* **Never Retry Blindly on Indeterminate State:** If `nova.guarded_login` returns `verifyState: "indeterminate"` or `retryAdvice: "check_postcondition_first"`, the credentials were submitted, but the application moved to an intermediate two-factor authentication (2FA/TOTP) or federated identity challenge. Do not resend credentials; inspect the new page state and handle the verification step.
* **Avoid Account Lockouts:** The tool enforces a strict `non_idempotent` retry policy. When an auth error occurs (`auth.authError`), Nova suppresses automated retry advice (`retryAdvice: "do_not_retry"`). Repeatedly submitting rejected credentials risks triggering security lockouts and captcha challenges.
* **Secure Vault Injection:** Always populate password fields using [`nova.vault_prepare_fill`](../vault-and-security/nova-vault-prepare-fill.md) and [`nova.type_selector_secret`](../vault-and-security/nova-type-selector-secret.md). This prevents plaintext user passwords from leaking into LLM prompt contexts and interaction audit logs.

---

## 6. Related Tools & Documentation

* [`nova.vault_prepare_fill`](../vault-and-security/nova-vault-prepare-fill.md) — Request single-use fill token for stored passwords.
* [`nova.type_selector_secret`](../vault-and-security/nova-type-selector-secret.md) — Inject vault password into login input field.
* [`nova.guarded_submit_form`](nova-guarded-submit-form.md) — Generic form submit macro.
* [Guarded Interactions & Form Automation Overview](../../../core-features/guarded-interactions/README.md) — Architecture overview of high-level guarded macros.
* [Transactional Form Submissions & Auth Surface Integration](../../../core-features/guarded-interactions/form-submission/README.md) — Deep dive into client-side validation and 2FA/MFA challenge branching.
* [Auth Surface Detection (ASD)](../../../core-features/auth-surface-detection-asd/README.md) — Architectural overview of Nova's login and session tracking.
