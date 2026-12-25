# `nova.input_key`

Dispatches a physical keyboard keypress (`keydown` followed by `keyup`) to the currently focused DOM element or active viewport.

* **Interaction Guide:** [Input Dispatch](../../../core-features/browser-interaction/input-dispatch/README.md)

---

## 1. Overview

`nova.input_key` simulates low-level physical keystrokes for control keys, navigation keys, and shortcuts that cannot be sent via standard text input (e.g. `Enter` to submit a form, `Escape` to dismiss a popover, `Tab` to navigate focus rings, or arrow keys to navigate autocomplete menus).

* **Hardware-Level Dispatch:** Uses direct CDP keyboard input events with correct virtual key codes and scan codes.
* **Focused Target:** Sends keys to whatever element currently has focus.

---

## 2. Key Capabilities & Features

### A. Supported Special Keys
The `key` parameter accepts standardized key names:
* **Submission / Action:** `Enter`, `Space`
* **Navigation:** `Tab`, `ArrowUp`, `ArrowDown`, `ArrowLeft`, `ArrowRight`, `Home`, `End`, `PageUp`, `PageDown`
* **Editing:** `Backspace`, `Delete`
* **Dismissal:** `Escape`
* **Function Keys:** `F1` through `F12`

### B. Form Submission & Autocomplete Selection
When navigating custom comboboxes or dropdown search bars (e.g. search bars with instant suggestions), agents combine typing with arrow keys and `Enter`:
1. `nova.type_selector` enters the query.
2. `nova.input_key` with `key: "ArrowDown"` highlights the desired item.
3. `nova.input_key` with `key: "Enter"` selects it.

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
| `observe.stacks` | `boolean` | No | `false` | — | **Upcoming release, not published yet.** List, for each request this action starts, the page's caller stack in observed.requests\[\].stack: up to 16 frames {url, fn, line, col} (1-based) where page code called fetch, XHR, WebSocket or sendBeacon, Nova's own frames removed. Arms the tap's stack capture before the action and switches it off again afterwards. Pass the frames to nova.bundle\_modules(action='locate', frames=\[...\]) for the place in the original source. |
| `observe.maxChars` | `integer` | No | `40000` | 2000–400000 | **Upcoming release, not published yet.** Most characters of JSON observed may take. Over it, bodies are shortened first, then frame payloads dropped, then timeline items, then from the end of whichever of frames, requests and new texts takes the most room, so each keeps its first entries; observed.budget says what was cut. Counts such as requestsTotal stay true. |
| `waitForChange` | `object` | No | — | — | Wait until the content of a selector is different from before this action and then holds still - for a result list that reloads after a search, filter or page click while the old list is still shown. Implies observe (defaults, waitMs 10000); the outcome is observed.contentChange (changed, settled, stopReason, countBefore, countAfter), and observe.after is read once it settled. |
| `waitForChange.selector` | `string` | Yes | — | 1–2000 characters | CSS selector of the content to compare, e.g. the result list or its rows (the text of all matches counts). |
| `key` | `string` | Yes | — | — | Key name: Enter, Tab, Escape, Backspace, Delete, ArrowUp, ArrowDown, ArrowLeft, ArrowRight, Home, End, PageUp, PageDown, F1-F24, Space. |

Capability bundles: `browser_automation`, `form_submission`.
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 4. Example Calls

### Submit Focused Form with Enter
```json
{
  "key": "Enter"
}
```

### Dismiss Active Dialog with Escape
```json
{
  "key": "Escape",
  "targetId": "tab-102"
}
```

### Navigate Focus Ring with Tab
```json
{
  "key": "Tab"
}
```

---

## 5. Operational Best Practices

* **Ensure Prior Focus:** `nova.input_key` dispatches raw keystroke events to the active element holding DOM focus. Before pressing keys like `Enter`, `Tab`, or arrows, ensure the target input or control is focused by first clicking it with [`nova.click_selector`](nova-click-selector.md) or typing into it with [`nova.type_selector`](nova-type-selector.md).
* **Modal and Popover Dismissal:** For accessible dialogs, tooltips, or dropdown menus, sending `Escape` via `nova.input_key` is often faster and less brittle than hunting for small close buttons in the DOM.
* **Observe Async Key Side-Effects:** Pass the `observe` block when pressing keys that initiate network requests (such as `Enter` submitting a query or arrow keys populating autosuggestions). Nova automatically waits for the resulting HTTP/fetch traffic to settle before returning.

---

## 6. Related Tools & Documentation

* [`nova.type_selector`](nova-type-selector.md) — For typing textual strings into inputs.
* [`nova.click_selector`](nova-click-selector.md) — For clicking interactive elements.
* [Agent Awareness Gates (AAG)](../../../core-features/agent-awareness-gates-aag/README.md) — Checks that warn or block `nova.input_key` and other input tools when the agent has not looked at the page since its last navigation.
