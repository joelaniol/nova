# `nova.back`

Navigates backward in browser history, with optional load/settlement waiting and a screenshot sidecar.

---

## 1. Overview

`nova.back` moves the target tab one step back through its WebView2 history stack. This is a same-document history operation — it does not trigger the full-document-unload Agent Awareness Gate that [`nova.navigate`](nova-navigate.md) and [`nova.reload`](nova-reload.md) enforce, because stepping through history this way cannot break an in-memory SPA session the way a hard navigation can.

* **Settlement Tracking (`waitForSettlement: true`):** Waits for SPA DOM mutations and network activity to quiet down after the page reports `readyState=complete`, so client-side rendering has a chance to settle before the next tool call.
* **Screenshot Sidecar (`includeScreenshot`):** Optionally captures a screenshot in the same round-trip; a capture failure does not change the navigation result.
* **Output Tiers:** Supports `"full"`, `"compact"`, or `"minimal"` response envelopes.

The `force` parameter exists for parity with `nova.navigate`/`nova.reload`, but since `nova.back` never runs their full-document-unload gate, it has no effect on this tool.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `targetId` | `string` | No | `"active"` | — | Target ID from nova.tabs (sandbox or browser tab ID), or 'active' / 'activeBrowserTab'. |
| `force` | `boolean` | No | `false` | — | If true, bypass the SPA/session-preservation AAG gate and allow a hard history back even when the current tab is flagged as session-sensitive. |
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

Capability bundle: `browser_automation` (load it with `nova.tools_bundle(bundle='browser_automation')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Example Calls

### Standard History Back with SPA Settlement
```json
{
  "waitForSettlement": true,
  "settlementTimeoutMs": 4000
}
```

---

## 4. Return Value Structure

```json
{
  "ok": true,
  "status": "ok",
  "stage": "history_back",
  "targetId": "tab-101",
  "waitForLoad": true,
  "loadCompleted": true,
  "pageUrl": "https://example.com/products",
  "pageTitle": "Products",
  "waitForSettlement": true,
  "settlement": {
    "settled": true,
    "quietMs": 300,
    "pendingResources": 0,
    "elapsedMs": 850
  }
}
```

If there is no previous history entry to go back to, the call returns `ok: false` with `reasonCode: "navigation.cannot_go_back"`.

---

## 5. Operational Best Practices

* **SPA DOM Settlement:** Always pass `waitForSettlement: true` on modern single-page applications. Pushing the history stack in frameworks like React, Next.js, or Angular triggers client-side route transitions without a traditional document reload. Settlement tracking ensures hydration and background fetch requests quiet down before the next action.
* **History Boundary Checks:** If the target tab was newly opened or its navigation stack was replaced, `nova.back` returns `ok: false` with `reasonCode: "navigation.cannot_go_back"`. Check this reason code rather than issuing redundant retries.
* **Non-Blocking Screenshot Sidecar:** If `includeScreenshot: true` is enabled and frame capture encounters a transient timeout, the navigation state remains fully committed. Do not repeat `nova.back` solely to retrieve the image.

---

## 6. Related Tools

* [`nova.forward`](nova-forward.md) — Navigate forward in history.
* [`nova.route`](nova-route.md) — Single Page Application client-side routing.
* [`nova.navigate`](nova-navigate.md) — Navigate to an absolute or relative URL.
