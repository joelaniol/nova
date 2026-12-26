# `nova.select_option`

> **Selects an option in a standard HTML <select> dropdown by its value attribute or visible text.**

* **Core Feature Guide:** [Selectors & Shadow DOM](../../../core-features/browser-interaction/selectors-and-shadow-dom/README.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

`nova.select_option` targets standard HTML dropdown elements and dispatches appropriate change events.

---

## 2. Parameter Reference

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
| `selector` | `string` | Yes | — | — | CSS selector for the native \<select\> element. Supports ' \>\>\> ' combinator to pierce Shadow DOM boundaries. |
| `value` | `string` | No | — | — | Option value attribute to select. Preferred when the option value is stable. |
| `values` | `array` of `string` | No | — | — | Option value attributes to select for \<select multiple\>. Each item must be a string. Use this instead of value when selecting multiple options. |
| `text` | `string` | No | — | — | Visible option label to select when the value attribute is unknown. Whitespace is normalized before matching. |
| `texts` | `array` of `string` | No | — | — | Visible option labels to select for \<select multiple\>. Each item must be a string and is whitespace-normalized before matching. |
| `verify` | `boolean` | No | `true` | — | If true (default), verify that the final selected option or option set matches the requested selection. |
| `inputMode` | `string` | No | `"native"` | `native`, `keyboard` | 'native' sets the option and dispatches input/change from script. 'keyboard' chooses like a person: a real click opens the select, arrow keys walk to the option, Enter takes it - the page sees one trusted input/change. Single-choice selects that open as a list only; if the click does not open it, no key is pressed (select.keyboard\_not\_open). result.keyboardInput counts the presses. |
| `timeoutMs` | `integer` | No | `10000` | 0–300000 | Max ms to wait for the select element to become visible and ready. |
| `autoDismissBlockers` | `boolean` | No | `false` | — | If true, explicitly auto-dismiss overlays/modals blocking the target element before selecting. Default false: use overlayDetected plus cmp\_apply/dismiss\_blockers for consent banners. |
| `autoDismissMode` | `string` | No | `"conservative"` | `conservative`, `aggressive` | Blocker dismissal strategy. 'conservative': common banners only. 'aggressive': all overlay/fixed-position blockers. |
| `includeScreenshot` | `boolean` | No | `false` | — | If true, include a screenshot in the response after the selection attempt. Screenshot delivery is an optional sidecar: if capture fails, this result stays authoritative and structuredContent.screenshotStatus/screenshotReasonCode/screenshotRetryable/screenshotError describe the capture-only failure - do not repeat the action to get the image. |
| `screenshotMaxWidth` | `integer` | No | — | — | Max screenshot width px. Above 512 (or screenshotMaxHeight above 320) the screenshot comes inline at that size instead of as a 512 px preview plus resource link. |
| `screenshotMaxHeight` | `integer` | No | — | — | Max screenshot height in pixels. |
| `screenshotFormat` | `string` | No | `"png"` | `png`, `jpeg`, `auto` | Screenshot format. Use 'auto' to fall back to the tool-intent default. |
| `screenshotQuality` | `integer` | No | `80` | 1–100 | JPEG quality (1-100). Only used when screenshotFormat is 'jpeg'. |

Capability bundles: `browser_automation`, `form_submission`.
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova.select_option",
  "arguments": {
    "selector": "select#state",
    "value": "CA"
  }
}
```

### JSON-RPC Response (abbreviated)
```json
{
  "content": [
    {
      "type": "text",
      "text": "Selected option for 'select#state'."
    }
  ],
  "structuredContent": {
    "ok": true,
    "status": "ok",
    "selector": "select#state",
    "value": "CA",
    "verified": true
  }
}
```
The full payload also carries `targetId`, `stage`, the raw selection `result`, and screenshot-sidecar fields; this is a trimmed excerpt.

---

## 4. Operational Best Practices

* **Native Selects:** Fast and reliable for standard HTML forms.
* **Custom Widgets:** For ARIA or JavaScript-driven dropdowns, use `nova.choose_option` instead.

---

## 5. Related Tools

* [`nova.choose_option`](nova-choose-option.md)
