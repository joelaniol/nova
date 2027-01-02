# `nova.click_selector`

Executes a verified click on a DOM element matching a CSS selector or CTA handle, featuring deep Shadow-DOM piercing, backdrop dismissal, and postcondition verification.

* **Interaction Guide:** [Selectors & Shadow DOM](../../../core-features/browser-interaction/selectors-and-shadow-dom/README.md)

---

## 1. Overview

`nova.click_selector` is the primary interaction tool for activating buttons, links, toggles, and interactive DOM nodes. Unlike naive browser clicks, Nova enforces **Pre-Click Visibility & Clickability Verification**, **Deep Shadow-DOM Piercing**, and **Postcondition Settlement** to eliminate silent click failures.

* **Shadow-DOM Syntax:** Uses ` >>> ` to pierce through open shadow roots (closed shadow roots are not reachable this way).
* **Pre-Check Safety:** Verifies element is not covered by modal backdrops or cookie banners.

---

## 2. Key Capabilities & Features

### A. Deep Shadow-DOM Piercing (` >>> `)
Standard CSS selectors fail when an element resides inside a Web Component or Shadow Root. Nova's selector engine supports the deep combinator ` >>> `:
```css
custom-checkout >>> payment-module >>> button.pay-now
```
Nova traverses shadow root boundaries recursively to locate the target node.

### B. Auto-Dismiss Blockers (`autoDismissBlockers: true`)
If a click cannot land because a cookie banner, modal backdrop, or promotional popover covers the element:
* When `autoDismissBlockers: true` is set, Nova automatically identifies the obscuring overlay, dismisses it, and retries the click seamlessly in a single step.

### C. Postcondition Verification (`verify`)
Prevents clicking and immediately declaring victory while the page is still mutating: `verify` takes a JS expression (e.g. `'!document.querySelector(".ad-showing")'`) that Nova polls until truthy, confirming the click had the expected effect. Pair it with `transitionContract` for commit-point actions (send, submit, login) that need stronger pre/postcondition checks.

### D. Multi-Match Strictness (`strict: true`)
If multiple visible elements match the selector and `strict: true` is passed, Nova refuses the click (`ok: false`, `reasonCode: "selector.ambiguous"`) and reports `matchCount`/`candidateCount` instead of clicking the wrong element arbitrarily. If Nova cannot count matches at all (e.g. across shadow-DOM chains), it refuses with `reasonCode: "selector.uniqueness_unverified"` instead.

---

## 3. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `targetId` | `string` | No | `"active"` | — | Target ID from nova.tabs (sandbox or browser tab ID), or 'active' / 'activeBrowserTab'. |
| `observe` | `object` | No | — | — | See what this action set off, in the same call: requests started by the page's scripts (fetch, XHR, WebSocket, sendBeacon) with method, url, status, ok and duration, whether the page navigated, and optionally the state of an element afterwards. Waits until no request is in flight and nothing new arrived for quietMs, at most waitMs. Pass {} for the defaults. Replaces network\_read before and after the action plus dom\_extract. Document navigations and images are not listed. |
| `observe.waitMs` | `integer` | No | `3000` | 0–15000 | Longest wait for the traffic to settle after the action. |
| `observe.quietMs` | `integer` | No | `500` | 100–5000 | How long nothing may be in flight or arrive before the traffic counts as settled. |
| `observe.urlContains` | `string` | No | — | ≤ 500 characters | List only requests whose URL contains this text (counts still cover all). |
| `observe.maxRequests` | `integer` | No | `20` | 1–100 | Most requests listed; requestsOmitted counts the rest. |
| `observe.texts` | `boolean` | No | `true` | — | List text that became visible after the action in newTexts: an error next to a field, a toast, a banner, a changed price. Entries inside an alert or live region carry alert:true. Each entry carries a selector that matches exactly its element (when one exists), ready for click\_selector - e.g. a menu item that appeared after opening a menu. The same comparison lists form fields the action changed or emptied in changedFields ({field, from, to}), for example other fields a category choice reset. false skips both. |
| `observe.maxTexts` | `integer` | No | `8` | 1–50 | Most new texts listed; newTextsOmitted counts the rest. |
| `observe.after` | `object` | No | — | — | Read an element once the traffic settled, like nova.dom\_extract: {selector, properties}. |
| `observe.state` | `object` | No | — | — | Also compare the page's client state before the action and after the traffic settled - stores (Redux, Apollo cache, TanStack Query, Relay), localStorage, sessionStorage, cookies (value only as valueChanged), IndexedDB metadata, names of window globals - in observed.stateDiff, as nova.page\_state\_diff does. Pass {} for all sources. Each capture takes up to timeoutMs, the first one before the action runs. |
| `observe.frames` | `object` | No | — | — | Also list the WebSocket frames after the action, decoded (Phoenix topic/event/status and the call a reply answers, Socket.IO event and ack, graphql-ws operation), in observed.frames, and put action, requests, responses, frames and observe.state on one clock in observed.timeline with the relation of each link. Pass {} for the defaults. Sockets opened after Nova's network tap was installed on the page are seen fully; of an earlier socket only the page's own sends, undecoded. |
| `observe.bodies` | `boolean` | No | `false` | — | Record request and response bodies of the requests this action starts and list them in observed.requests (requestBody, responseBody; each cut at 1000 characters). Arms the network tap's body capture before the action and switches it off again afterwards, so the upload or submit does not have to be repeated after arming. A FormData upload lists its parts: field names, text values, and for files fileName, size, type and lastModified - never the file bytes. Values under secret-looking names (password, token, secret, api\_key, session id) are shown as \[REDACTED\] in url, bodies and protocol, always, and masked lists those names; nova.network\_read with includeBodies shows the values. |
| `observe.stacks` | `boolean` | No | `false` | — | *Since 1.0.0-alpha.23.* List, for each request this action starts, the page's caller stack in observed.requests\[\].stack: up to 16 frames {url, fn, line, col} (1-based) where page code called fetch, XHR, WebSocket or sendBeacon, Nova's own frames removed. Arms the tap's stack capture before the action and switches it off again afterwards. Pass the frames to nova.bundle\_modules(action='locate', frames=\[...\]) for the place in the original source. |
| `observe.maxChars` | `integer` | No | `40000` | 2000–400000 | *Since 1.0.0-alpha.23.* Most characters of JSON observed may take. Over it, bodies are shortened first, then frame payloads dropped, then timeline items, then from the end of whichever of frames, requests and new texts takes the most room, so each keeps its first entries; observed.budget says what was cut. Counts such as requestsTotal stay true. |
| `waitForChange` | `object` | No | — | — | Wait until the content of a selector is different from before this action and then holds still - for a result list that reloads after a search, filter or page click while the old list is still shown. Implies observe (defaults, waitMs 10000); the outcome is observed.contentChange (changed, settled, stopReason, countBefore, countAfter), and observe.after is read once it settled. |
| `waitForChange.selector` | `string` | Yes | — | 1–2000 characters | CSS selector of the content to compare, e.g. the result list or its rows (the text of all matches counts). |
| `activateIfNeeded` | `boolean` | No | `true` | — | For an explicit inactive targetId: briefly bring that tab to the front for the click (default true); the person sees that tab for the moment of the click. Never retargets 'active', never foregrounds the window. |
| `restoreActiveTarget` | `boolean` | No | `true` | — | After such an activation, give the user's previous tab back, whatever the outcome (navigation, popup, failure); the result tells you what happened (default true). false keeps your tab in front. |
| `selector` | `string` | No | — | — | CSS selector; ' \>\>\> ' pierces shadow DOM (e.g. 'my-comp \>\>\> .btn'). |
| `frameId` | `string` | No | — | — | Click inside an iframe: frames\[\] or opaqueFrames\[\] frameId from nova.perceive(deep=true). Not with ctaRef. Other-site frames can be switched off by the user (frame.cross\_origin\_interaction\_off); scaled/rotated/nested ones return unsupported\_frame\_geometry. |
| `button` | `string` | No | `"left"` | `left`, `middle`, `right` | 'left' (default), 'middle' (new tab), 'right' (context menu). |
| `clickCount` | `integer` | No | `1` | 1–3 | 1 single, 2 double (select word), 3 triple (select line). |
| `timeoutMs` | `integer` | No | `10000` | 0–300000 | Max ms to wait for the element to appear. Left unset, the click stops early (stoppedEarly says why) when an open modal dialog covers the element, or when on a loaded page that stopped changing nothing matches or the element stays disabled or hidden; set it to wait the full time for content that appears or enables later. |
| `autoDismissBlockers` | `boolean` | No | `false` | — | true: remove overlays blocking the element before clicking. Default false - prefer nova.cmp\_apply / dismiss\_blockers for consent banners. |
| `autoDismissMode` | `string` | No | `"conservative"` | `conservative`, `aggressive` | 'conservative': common banners only. 'aggressive': any overlay/fixed blocker. |
| `pksMode` | `string` | No | `"match"` | `off`, `match`, `telemetry` | PKS matching: off \| match (compact hints) \| telemetry (full). |
| `pksAdviceMode` | `string` | No | `"match"` | `off`, `match`, `telemetry` | PKS advice lines: 'match' names problems only (failed or drifted selector, file dialog); 'telemetry' adds what an action that worked could teach PKS; 'off' none. |
| `verify` | `string` | No | — | — | JS expression polled after the click until truthy - proves the effect. E.g. 'document.querySelector(".modal") === null'. |
| `verifyTimeout` | `integer` | No | `3000` | 0–30000 | Max ms to wait for verify (default 3000). |
| `waitForNavigation` | `boolean` | No | `false` | — | Wait for a new page (another address, or the same one loaded again) + page load after the click. |
| `navigationStrict` | `boolean` | No | `false` | — | With waitForNavigation: ok only if the navigation happened too. |
| `strict` | `boolean` | No | `false` | — | Click only if exactly one visible element matches; otherwise refuse (selector.ambiguous / selector.uniqueness\_unverified), nothing clicked. Default: click best visible match and warn. |
| `expectText` | `string` | No | — | 1–300 characters | Click the element that reads this text (visible text, else aria-label/value/title; case and spacing ignored). When the selector matches several, Nova picks the one with this text - a whole-label match wins over partial ones - so 'li \> button' plus expectText clicks one entry of a list. None reads it: Nova waits for it like for a missing element (pass timeoutMs when a window opens later), then selector.text\_mismatch; several do: selector.text\_ambiguous; nothing clicked either way. Also guards buttons that share generic classes ('Move to list' vs 'Delete selected'). Selector clicks only, not ctaRef. |
| `withinText` | `string` | No | — | 1–200 characters | Pick the match that sits in the form row or section labelled with this text, for a control whose own text is its current value or empty (a menu button reading 'Tommy Hilfiger' in the row 'Brand'). selector names the controls to choose from (e.g. 'button'); the row of a match is the part of the page around it that holds no other match, plus a label just before it. A row whose label equals the text wins over rows that only contain it; case, spacing and a trailing '\*' or ':' are ignored. None or several rows: nothing happens and the result lists the rows it saw. Main document only (not with frameId or ctaRef). When the page redraws the row before the action, it is found again within timeoutMs. |
| `expectTextExact` | `boolean` | No | `false` | — | With expectText or expectTextAny: the whole text must equal it instead of containing it. |
| `expectTextAny` | `array` of `string` | No | — | 1–10 items | Like expectText, for an element whose label changes: any one of these texts is enough, e.g. \['Choose your category', 'Choose another category'\] for a link that reads differently once suggestions load. Can be combined with expectText. |
| `fieldCheck` | `string` | No | `"warn"` | `warn`, `block`, `off` | Field hold check before this click. Nova tracks the form fields of the page across calls - values seen on the page, values Nova input tools set, and expectedFields - and reports in fieldCheck when the page emptied or changed one (forms that rebuild on every input). 'warn' (default): report only, the click runs. 'block': do not click while a field set by a Nova input tool or named in expectedFields is emptied, changed, gone or ambiguous (reasonCode form.field\_check\_failed, actionDispatched=false); values merely seen on the page never block. In every mode but 'off', guarded\_submit\_form does not submit right after a Nova input into a field of the page failed (ok=false or verified=false; reasonCode form.input\_failed) until an input there succeeds, the field holds what was to be typed, or expectedFields names the value it holds now. 'off': no report and no refusal. A submit by eval or Enter does not pass this check, and a call with frameId is not checked (only the top document's fields are tracked). |
| `expectedFields` | `array` of `object` | No | — | 1–50 items | Fields that must hold these values when the click runs, e.g. \[{selector:'input\[name=price\]', value:'25,00'}\]. Compared as text (trimmed, CRLF counts as LF; a plain number also as the page writes it: '12,00' holds where it shows '12.00' or '12,00 €'); a changed field names where the values part in difference {index, expectedAround, currentAround}. With fieldCheck='block' a mismatch, a missing field or a selector that matches several fields stops the click; otherwise it is reported. Name only the fields that matter, not the whole form. |
| `waitForNavigationTimeoutMs` | `integer` | No | `5000` | 0–30000 | Max ms to wait for navigation (0-30000). |
| `includeScreenshot` | `boolean` | No | `false` | — | Add a screenshot after navigation. Optional sidecar: if only the capture fails (screenshotStatus/screenshotReasonCode), the click result still stands - do not repeat the click. |
| `screenshotPolicy` | `string` | No | `"smart"` | `smart`, `always`, `on_failure`, `on_partial_or_failure`, `off` | With includeScreenshot: smart (failures always, successes sampled) \| always \| on\_failure \| on\_partial\_or\_failure \| off. |
| `screenshotMaxWidth` | `integer` | No | — | — | Max screenshot width px. Above 512 (or screenshotMaxHeight above 320) the screenshot comes inline at that size instead of as a 512 px preview plus resource link. |
| `screenshotMaxHeight` | `integer` | No | — | — | Max screenshot height px. |
| `screenshotFormat` | `string` | No | `"png"` | `png`, `jpeg`, `auto` | png (default) \| jpeg \| auto. |
| `screenshotQuality` | `integer` | No | `80` | 1–100 | JPEG quality 1-100. |
| `ctaRef` | `integer` | No | — | — | CTA handle from nova.perceive; needs ctaRev. |
| `ctaRev` | `integer` | No | — | — | CTA revision from the same perceive; stale refs error. |
| `outputDetail` | `string` | No | `"compact"` | `compact`, `full`, `minimal` | Response verbosity. 'compact' (default): core fields only (status, nav summary, page state, side-effects). 'full': includes navEvidence, telemetry, diagnostics, dismiss details for debugging. 'minimal': lean envelope — only the core contract (ok/status/reasonCode/stage/retryable), actionDispatched/verified, page/target info, and never-suppressible safety warnings; strips pksAdvice, guardedCommit, fileInputRisk, popup/download flags and other inline telemetry. |
| `transitionContract` | `object` | No | — | — | Closed-loop transition contract for guarded commit points. When provided, preconditions are verified before the click and postconditions are verified after. Required for commit-point actions like send, submit, login, and other state-changing clicks. Response includes 'guardedCommit' with dispatchStatus, verificationStatus, and retryAdvice. Every assertion bucket has the shape { all?, any?, forbidden? }, each a non-empty array of { factKey: string, operator: eq\|not\_eq\|neq\|exists\|not\_exists\|contains\|not\_contains\|gt\|lt\|gte\|lte, expected?: any, frameId?: string }. Full schema and semantics: nova.reference\_doc\_read(docId='mcp'). |
| `transitionContract.actionKind` | `string` | No | — | `dismiss_overlay`, `send_message`, `submit_form`, `select_option`, `custom` | Action classification for stability defaults. 'dismiss\_overlay' tunes for blocker removal, 'send\_message' for chat send actions, 'submit\_form' for classic submits, 'select\_option' for model/sandbox/style switches, 'custom' for caller-defined flows. |
| `transitionContract.preconditions` | `object` | No | — | — | Assertions checked before dispatch. Use this to prove the page is in the expected pre-action state. |
| `transitionContract.postconditions` | `object` | No | — | — | Assertions checked after dispatch. Commit-point actions must include at least one non-empty success/forbidden/ambiguous bucket so Nova can verify the outcome instead of skipping verification. |
| `transitionContract.retryPolicy` | `string` | No | `"non_idempotent"` | `idempotent`, `non_idempotent`, `no_retry` | Retry safety. 'idempotent' is safe to repeat, 'non\_idempotent' allows only cautious retry advice, 'no\_retry' suppresses re-dispatch advice. |
| `transitionContract.ambiguityPolicy` | `string` | No | `"signal"` | `signal`, `retry_once`, `abort` | How ambiguous postcondition matches should be labeled. 'signal' reports indeterminate, 'retry\_once' prefers one safe retry when retryPolicy allows it, 'abort' reports do\_not\_retry. |
| `transitionContract.stabilityWindowMs` | `integer` | No | — | — | How long to wait for the postconditions after the action, in ms (500-30000; a submit waits 8000 by itself, and longer while the page's own request still runs). Raise it for a slow page. |
| `transitionContract.stabilityMs` | `integer` | No | — | — | Optional stability hold duration in milliseconds. Success must remain true for this long before verification passes. |

Capability bundles: `browser_automation`, `form_submission`.
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 4. Example Calls

### Standard Button Click with Verification
```json
{
  "name": "nova.click_selector",
  "arguments": {
    "targetId": "tab-1",
    "selector": "button#submit-order",
    "verify": "document.querySelector('.order-confirmation-badge') !== null",
    "timeoutMs": 10000
  }
}
```

### Shadow-DOM Click with Blocker Dismissal
```json
{
  "name": "nova.click_selector",
  "arguments": {
    "targetId": "tab-1",
    "selector": "app-root >>> user-profile >>> button.save-changes",
    "autoDismissBlockers": true,
    "strict": true
  }
}
```

---

## 5. Best Practices & Common Traps

* **The Shadow-DOM Trap:** If `document.querySelector` fails in regular browsers, check if the button is hosted inside a Web Component. Use `host >>> target` syntax.
* **Navigation Timeouts:** When clicking a link that opens a new tab (`target="_blank"`), the originating tab does not navigate. Inspect the response payload: Nova reports `newTabOpened: true` and `newTabIds: [...]` instead of timing out.

---

## Related Tools

* [`nova.type_selector`](nova-type-selector.md) — Type text into inputs.
* [`nova.scroll_smart`](nova-scroll-smart.md) — Bring off-screen elements into view.
* [`nova.dismiss_blockers`](../guarded-actions/nova-dismiss-blockers.md) — Standalone modal and banner dismissal.
* [Core Feature: Browser Interaction](../../../core-features/browser-interaction/README.md)
