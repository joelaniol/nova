# `nova.history_go`

> **Navigates forward or backward in tab history by a relative delta offset.**

* **Related Tool Group:** [Browser Navigation & Automation](README.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

`nova.history_go` jumps within the tab's session history, either by a relative `offset` (e.g. -1 for back, +1 for forward, -3 to skip back 3 steps) or to a stable `entryId` from `nova.history_get`. Pass exactly one of the two. The response example below is an excerpt.

An offset outside the history returns `ok: false` with `reasonCode: "navigation.history_index_out_of_range"`; an unknown `entryId` returns `navigation.history_entry_not_found`. A jump of zero steps returns `status: "noop"`. Multi-step jumps on a tab whose session Nova protects need `force: true` (`navigation.history_multi_step_requires_force` otherwise).

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `targetId` | `string` | No | `"active"` | — | Target ID from nova.tabs (sandbox or browser tab ID), or 'active' / 'activeBrowserTab'. |
| `entryId` | `integer` | No | — | — | Stable entryId from nova.history\_get. Mutually exclusive with offset. |
| `offset` | `integer` | No | — | — | Relative step count from currentIndex. -1 = back one step, +2 = forward two steps. Mutually exclusive with entryId. |
| `force` | `boolean` | No | `false` | — | If true, bypass the SPA/session-preservation AAG gate. Required for multi-step jumps on session-flagged tabs. |
| `confirmSessionDestruction` | `boolean` | No | `false` | — | Required alongside force=true when the tab has an authenticated session. Acknowledges that the session may be destroyed by the jump. |
| `waitForLoad` | `boolean` | No | `false` | — | If true, wait for page load before returning; the result then carries httpStatus, the server's answer to the page (a 404 or 500 page loads like any other, and the message says so). |
| `waitForLoadTimeoutMs` | `integer` | No | `10000` | 0–30000 | Max ms to wait for load (0-30000; outside is refused). Passing it implies waitForLoad=true. Default 10000 fits typical static pages; SPA-heavy domains (LinkedIn, X, Reddit, large dashboards) often need 15000-20000 — bump explicitly on retry after navigation.wait\_for\_load\_timeout if structuredContent.pageUrl matches the request (URL committed, DOM still settling). |
| `waitUntil` | `string` | No | `"load"` | `load`, `domcontentloaded` | What the load wait waits for: 'load' (readyState 'complete', default) or 'domcontentloaded' (readyState 'interactive': the DOM is parsed and usable, late resources such as a tracker or images may still load). For a page that never reaches 'complete'. Passing it implies waitForLoad=true. |
| `waitForSettlement` | `boolean` | No | `false` | — | If true, wait for SPA DOM settlement after readyState=complete. Implies waitForLoad=true. |
| `settlementTimeoutMs` | `integer` | No | `5000` | 1000–15000 | Max ms to wait for settlement (1000-15000; outside is refused). Passing it implies waitForSettlement=true. An unsettled result carries settlement.diagnosis when waiting again will not help. |
| `settlementReadiness` | `object` | No | — | — | Optional expected surface after the history move, as in nova.navigate. Implies waitForSettlement=true (and so waitForLoad=true). ok=true is withheld until selector reaches minMatches continuously for stableForMs and the page is network-idle; a timeout returns status='timeout', an invalid selector status='error', each with an explicit reasonCode. |
| `settlementReadiness.selector` | `string` | Yes | — | 1–2048 characters | CSS selector for the expected ready surface in the top document. |
| `settlementReadiness.minMatches` | `integer` | No | `1` | 1–10000 | Minimum matching elements required for readiness. |
| `settlementReadiness.stableForMs` | `integer` | No | `750` | 0–5000 | Milliseconds the required match count must remain satisfied before readiness is accepted. |
| `settlementReadiness.notSelector` | `string` | No | — | 1–2048 characters | Optional CSS selector of what must be gone first (a spinner or skeleton, e.g. '.spinner, .skeleton'): readiness waits while it matches a visible element. A hidden element does not count. |
| `settlementReadiness.textContains` | `string` | No | — | 1–2048 characters | Optional text a selector match must contain (case-insensitive) to count, for a container that exists while it still says 'Loading'. |
| `includeScreenshot` | `boolean` | No | `false` | — | If true and load completes, include a screenshot in the response. Screenshot delivery is an optional sidecar: if capture fails, this result stays authoritative and structuredContent.screenshotStatus/screenshotReasonCode/screenshotRetryable/screenshotError describe the capture-only failure - do not repeat the action to get the image. |
| `screenshotMaxWidth` | `integer` | No | — | — | Max screenshot width px. Above 512 (or screenshotMaxHeight above 320) the screenshot comes inline at that size instead of as a 512 px preview plus resource link. |
| `screenshotMaxHeight` | `integer` | No | — | — | Max screenshot height in pixels. |
| `screenshotFormat` | `string` | No | `"png"` | `png`, `jpeg`, `auto` | Screenshot format; 'auto' picks PNG or JPEG per region. |
| `screenshotQuality` | `integer` | No | `80` | 1–100 | JPEG quality (1-100). Only used when screenshotFormat is 'jpeg'. |
| `outputDetail` | `string` | No | `"compact"` | `full`, `compact`, `minimal` | Response verbosity. 'compact' (default) leaves out the advisory blocks you did not ask for (pks/pksMeta unless pksInclude is 'summary' or 'full' or auto delivered them on your first visit to the domain, discoverySignals, routingHint, taskDiscoveryWarning, byte accounting, coordinateMeta, empty fields) and keeps everything you did - state, screenshot, settlement. 'full' adds those blocks back. 'minimal' is the lean envelope: core contract (ok/status/reasonCode/stage/retryable), the navigation proof (url/requestedUrl/loadCompleted/navigationFailed/webErrorStatus/settlement), target and page info, claim/private state, screenshot sidecar status, and the never-suppressible safety warnings. No setting can hide a warning. A reduced answer carries outputDetail='compact' (or 'minimal'): a field missing there was not sent, it is not absent - repeat with outputDetail='full' to see it. |

The tool also accepts the optional `_meta` object for call metadata, such as `_meta.intent` (a short reason for the call).

Capability bundle: `browser_automation` (load it with `nova.tools_bundle(bundle='browser_automation')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova_history_go",
  "arguments": {
    "targetId": "tab-1",
    "offset": -2,
    "waitForLoad": true
  }
}
```

### JSON-RPC Response
```json
{
  "content": [
    {
      "type": "text",
      "text": "History jumped -2 step(s) (page loaded)."
    }
  ],
  "structuredContent": {
    "targetId": "tab-1",
    "ok": true,
    "status": "ok",
    "stage": "load_complete",
    "retryable": false,
    "waitForLoad": true,
    "loadCompleted": true,
    "waitedMs": 412,
    "waitForSettlement": false,
    "pageTitle": "Example Domain",
    "pageUrl": "https://example.com/",
    "targetIndex": 1,
    "targetEntryId": 7,
    "movedSteps": -2
  }
}
```

---

## 4. Operational Best Practices

* **Bounds Checking:** Verify current stack boundaries with `nova.history_get` before passing large offsets.

---

## 5. Related Tools

* [`nova.history_get`](nova-history-get.md)
* [`nova.back`](nova-back.md)
* [`nova.forward`](nova-forward.md)
