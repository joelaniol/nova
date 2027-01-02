# `nova.type_selector`

Focuses an input field or contenteditable element, optionally clears existing text, and enters text through CDP-level text insertion or an editor's own model API.

* **Interaction Guide:** [Selectors & Shadow DOM](../../../core-features/browser-interaction/selectors-and-shadow-dom/README.md)

---

## 1. Overview

`nova.type_selector` handles text entry across textboxes, search inputs, textareas, rich-text editors (`contenteditable`), and Monaco/CodeMirror code editors. Rather than setting `input.value` directly (which often bypasses React/Vue/Angular `onChange` state synchronization), native mode drives Chromium's `Input.insertText` (chunked for long text) plus keyboard events for actions like select-all, clear, and Enter.

* **Shadow-DOM Syntax:** Supports ` >>> ` combinator for encapsulated inputs.
* **Input Strategies:** `native` (default, CDP text insertion into the focused selector), `monaco_model` (Monaco editor API), `codemirror_model` (CodeMirror 5/6 model API).

---

## 2. Key Capabilities & Features

### A. Framework-Safe Text Entry
Frameworks like React, Angular, and Vue track input values using internal state proxies. Setting `input.value = "text"` often results in forms submitting empty strings. `nova.type_selector`'s native mode inserts text through the browser's own input pipeline so frameworks see the resulting `input`/`beforeinput` events instead of a raw property write.

### B. Input Modes (`inputMode`)
* **`native` (Default):** Focuses the selector and inserts text via CDP, with select-all/backspace and Enter handled as real key events.
* **`monaco_model`:** Replaces the model value of a `.monaco-editor` surface through `window.monaco`'s editor API and verifies the result by content length and SHA-256.
* **`codemirror_model`:** Replaces the model value of a `.CodeMirror`/`.cm-editor` surface (CodeMirror 5, CodeMirror 6 `EditorView`, or a page-provided `window.__novaCodeMirrorAdapter`) and verifies the same way.

### C. Press Enter on Finish (`pressEnter: true`)
Search bars and command palettes frequently submit upon pressing the Enter key. Passing `pressEnter: true` dispatches the Enter keypress immediately after native typing finishes, without requiring a secondary tool call. Not supported for the editor-model modes.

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
| `selector` | `string` | Yes | — | ≤ 10000 characters | CSS selector. Supports ' \>\>\> ' combinator to pierce Shadow DOM boundaries (e.g. 'my-component \>\>\> .inner-button'). Matching several elements is fine: hidden copies are skipped (a closed twin of an open dialog, display:none, no box), then the focused match wins, then the shown one nearest the middle of the viewport - the same rule as nova.click\_selector, so there is no need to mark the visible element with eval first. Editor-model modes require exactly one visible .monaco-editor, .CodeMirror, or .cm-editor surface. |
| `withinText` | `string` | No | — | 1–200 characters | Pick the match that sits in the form row or section labelled with this text, for a control whose own text is its current value or empty (a menu button reading 'Tommy Hilfiger' in the row 'Brand'). selector names the controls to choose from (e.g. 'button'); the row of a match is the part of the page around it that holds no other match, plus a label just before it. A row whose label equals the text wins over rows that only contain it; case, spacing and a trailing '\*' or ':' are ignored. None or several rows: nothing happens and the result lists the rows it saw. Main document only (not with frameId or ctaRef). When the page redraws the row before the action, it is found again within timeoutMs. |
| `frameId` | `string` | No | — | — | Optional frame ID for native typing: frames\[\].frameId from nova.perceive(deep=true). Editor-model modes are top-document only and reject frameId. A frame of another site (perceive opaqueFrames\[\].frameId) works too, unless the user turned off 'Let agents click and type in embedded content from other websites' (on by default); then the call is refused with reasonCode frame.cross\_origin\_interaction\_off. Password, one-time-code and card fields inside a frame of another site are always refused (frame.cross\_origin\_sensitive\_field). |
| `text` | `string` | No | — | ≤ 500000 characters | Text to type or set. Maximum 500000 characters. Native long text is auto-chunked transparently; editor-model modes replace the selected model atomically. Empty only together with clear=true, which empties the field and verifies it is empty. Either text or textPath. |
| `textPath` | `string` | No | — | 4–1000 characters | *Since 1.0.0-alpha.25.* Instead of text: the absolute path of a local .txt or .md file (UTF-8, at most 1 MB) whose content is typed, so a long text need not be written out in the call. One line break at the end of the file is left out. Needs the user's setting for local file access, like nova.file\_upload. Also in nova.run\_sequence steps. |
| `inputMode` | `string` | No | `"native"` | `native`, `keyboard`, `monaco_model`, `codemirror_model` | Input strategy. 'native' preserves selector focus plus CDP text insertion. 'keyboard' clicks the field (unless it has the focus) and presses one key per character on the user's keyboard layout, 40-160 ms apart, for pages that listen to keydown/keyup (autocomplete, counters, input masks); also inside a frame (frameId), up to 500 characters per call unless keyboardMaxChars raises it (longer text: several calls, the rest with clear=false); characters without a key go in as text (keyboardInput.insertedChars names them), a line break in a textarea or editable region is Shift+Enter; result.keyboardInput counts what was typed. 'monaco\_model' uses the exposed window.monaco editor API. 'codemirror\_model' uses a CodeMirror 5 instance, CodeMirror 6 EditorView.findFromDOM(), or window.\_\_novaCodeMirrorAdapter.resolve(surface). Model modes replace exactly one top-document editor value and verify counts plus SHA-256 without clipboard/native fallback. |
| `keyboardMaxChars` | `integer` | No | `500` | 1–5000 | *Since 1.0.0-alpha.23.* Most characters inputMode='keyboard' types in this call. A key press takes 40-160 ms (about 0.1 s on average), so the default 500 keeps a call under about 60 s, the tool-call limit of some MCP clients. Raise it when your client waits longer for a tool call: 1000 characters take about 1-3 minutes, and the call holds the tab that long. Ignored for other input modes. |
| `modelUri` | `string` | No | — | 1–10000 characters | Optional exact Monaco model URI match (String(model.uri)) for inputMode='monaco\_model'. When getEditors/getDomNode/getModel binds exactly one model to the selected surface, modelUri may be omitted even if the page has multiple models; without that surface-binding proof, exactly one global model must exist. Rejected for native and CodeMirror modes. |
| `clear` | `boolean` | No | `false` | — | true removes what the field holds before typing (select-all + delete); with text='' it only empties the field, and the readback then checks for an empty value. false, when you pass it, means the old text stays: the new one goes to the end, wherever the caret was, and verify checks old and new text together. Left out, an exact verify fails on a field that was not empty. Editor-model modes always replace the complete editor value. |
| `insertAfter` | `string` | No | — | 1–2000 characters | *Since 1.0.0-alpha.23.* Type at a place inside the text the field already holds instead of retyping all of it: right after this piece of it, e.g. the sentence the new one follows. It must stand in the field exactly once (case counts, spaces and line breaks count as one space); otherwise nothing is typed or clicked (type.insertion\_not\_found, type.insertion\_ambiguous with matches). Put the space or line break between the two into text. insertedAt names the place, and verify checks the whole field: its old text with the new one there. Not with clear=true, insertBefore or an editor-model mode. |
| `insertBefore` | `string` | No | — | 1–2000 characters | *Since 1.0.0-alpha.23.* Like insertAfter, but right before this piece of the field's text. |
| `pressEnter` | `boolean` | No | `false` | — | If true, press Enter after native typing (useful for form submission or search). Unsupported for editor-model modes; verify the editor result, then submit with a separate guarded action. |
| `timeoutMs` | `integer` | No | `10000` | 0–300000 | Max ms to wait for element to appear before failing. |
| `autoDismissBlockers` | `boolean` | No | `false` | — | If true, explicitly auto-dismiss overlays/modals blocking the target element. Default false: use overlayDetected plus cmp\_apply/dismiss\_blockers for consent banners. |
| `autoDismissMode` | `string` | No | `"conservative"` | `conservative`, `aggressive` | Blocker dismissal strategy. 'conservative': common banners only. 'aggressive': all overlay/fixed-position blockers. |
| `pksMode` | `string` | No | `"match"` | `off`, `match`, `telemetry` | PKS phenomenon matching: 'off' suppresses, 'match' returns compact hints, 'telemetry' returns full PKS payload. |
| `pksAdviceMode` | `string` | No | `"match"` | `off`, `match`, `telemetry` | PKS advice lines: 'match' names problems only (failed or drifted selector, file dialog); 'telemetry' adds what an action that worked could teach PKS; 'off' none. |
| `verify` | `boolean` | No | `true` | — | If true (default), verifies native typed text by reading back the target field value/text; false skips the readback. Editor-model modes always perform exact SHA-256 verification regardless of this flag. |
| `verifyMode` | `string` | No | `"exact"` | `exact`, `contains` | exact: the field holds this text and nothing else. contains: the text stands in it. Either way a plain number also counts as the page writes it ('12,00' typed, '12.00' or '12,00 €' shown); actual is what the field shows. |
| `verifyNormalizeWhitespace` | `boolean` | No | `true` | — | If true, collapses whitespace before verification comparison. |
| `checkValidation` | `boolean` | No | `false` | — | After typing (before pressEnter), leave the field and read what the page then says about the value: validation.invalid (aria-invalid or the browser's constraint check) and validation.messages (the field's aria-errormessage/aria-describedby texts and alert or error text next to it). Many forms check a field only when it loses focus, without maxlength, so verify alone reports a value the page rejects. Moves focus out of the field. |
| `waitForNavigation` | `boolean` | No | `false` | — | If true (and pressEnter=true), wait for the navigation it starts (another address, or the same page loaded again) + page load. |
| `waitForNavigationTimeoutMs` | `integer` | No | `5000` | 0–30000 | Max ms to wait for navigation (0-30000). Only used when waitForNavigation=true. |
| `includeScreenshot` | `boolean` | No | `false` | — | If true and navigation completes, include a screenshot in the response. Screenshot delivery is an optional sidecar: if capture fails, this result stays authoritative and structuredContent.screenshotStatus/screenshotReasonCode/screenshotRetryable/screenshotError describe the capture-only failure - do not repeat the action to get the image. |
| `screenshotMaxWidth` | `integer` | No | — | — | Max screenshot width px. Above 512 (or screenshotMaxHeight above 320) the screenshot comes inline at that size instead of as a 512 px preview plus resource link. |
| `screenshotMaxHeight` | `integer` | No | — | — | Max screenshot height in pixels. |
| `screenshotFormat` | `string` | No | `"png"` | `png`, `jpeg`, `auto` | Screenshot format. Use 'auto' to fall back to the tool-intent default. |
| `screenshotQuality` | `integer` | No | `80` | 1–100 | JPEG quality (1-100). Only used when screenshotFormat is 'jpeg'. |
| `forceSafety` | `boolean` | No | `false` | — | If true, bypass honeypot/trap detection and force the interaction. NOT recommended — may trigger anti-bot defenses. |
| `outputDetail` | `string` | No | `"full"` | `full`, `minimal` | Response verbosity. 'full' (default) is the unchanged payload. 'minimal' is the lean envelope: core contract (ok/status/reasonCode/stage/retryable), the typing proof (actionDispatched/dispatchAttempted/verified) plus the truncation warning, target and page info, and the never-suppressible safety warnings; it strips pksAdvice, the element/safety diagnostics, the readback echoes (expected/actual) and the byte accounting. There is no 'compact' step here - unlike nova.click\_selector this tool has no full-only add-ons to leave out, so the choice is the full payload or the lean envelope. No setting can hide a warning. |
| `transitionContract` | `object` | No | — | — | Closed-loop transition contract for guarded commit points. When provided, preconditions are verified before typing and postconditions are verified after typing or pressEnter submission. Required for commit-point actions such as form submit via typing. Response includes 'guardedCommit' with dispatchStatus, verificationStatus, and retryAdvice. Every assertion bucket has the shape { all?, any?, forbidden? }, each a non-empty array of { factKey: string, operator: eq\|not\_eq\|neq\|exists\|not\_exists\|contains\|not\_contains\|gt\|lt\|gte\|lte, expected?: any, frameId?: string }. Full schema and semantics: nova.reference\_doc\_read(docId='mcp'). |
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

### Search Input with Immediate Enter Key
```json
{
  "name": "nova.type_selector",
  "arguments": {
    "targetId": "tab-1",
    "selector": "input[type='search']",
    "text": "wireless mechanical keyboard",
    "pressEnter": true,
    "waitForNavigation": true
  }
}
```

### Entering Comments into a Shadow-DOM Rich Text Area
```json
{
  "name": "nova.type_selector",
  "arguments": {
    "targetId": "tab-1",
    "selector": "comment-widget >>> textarea.editor",
    "text": "Great article! Thanks for the deep dive.",
    "clear": true,
    "inputMode": "native"
  }
}
```

---

## 5. Best Practices & Common Traps

* **Never Use for Passwords:** When entering sensitive credentials (passwords, 2FA tokens, API keys), **never** pass plaintext to `nova.type_selector`. Use [`nova.type_selector_secret`](../vault-and-security/nova-type-selector-secret.md) to keep secrets zero-leak and out of the LLM context.
* **Auto-Clear:** `clear` defaults to `false`. Pass `clear: true` to select existing text and delete it before native typing; leave it `false` when appending text to an existing value.

---

## Related Tools

* [`nova.click_selector`](nova-click-selector.md) — Click buttons and links.
* [`nova.type_selector_secret`](../vault-and-security/nova-type-selector-secret.md) — Secure, zero-leak credential injection.
* [`nova.guarded_send_message`](../guarded-actions/nova-guarded-send-message.md) — High-level chat message macro.
