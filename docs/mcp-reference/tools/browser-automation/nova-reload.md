# `nova.reload`

Reloads the active tab with configurable cache bypassing, SPA settlement verification, session-destruction protection, and stuck-renderer recovery.

---

## 1. Overview

Reloading a tab during automated operations must be handled with extreme care: if an agent triggers a reload on an authenticated banking portal, social network feed, or checkout form, session tokens stored in memory may be wiped out.

`nova.reload` protects against unintended session destruction through **Agent Awareness Gates (AAG)**:
* **Session Destruction Confirmation (`confirmSessionDestruction`):** Because a reload keeps the same URL, cookie- and `sessionStorage`-backed auth survive it. Ephemeral (memory-only) auth does not: reloading destroys the in-memory token. When Nova's Auth Surface Detection (ASD) classifies the page's auth as ephemeral, reload is blocked and requires both `force: true` and `confirmSessionDestruction: true` to proceed.
* **Hard Reload (`hard: true`):** Bypasses browser HTTP caching to fetch fresh assets.
* **Renderer Crash Recovery (`recoverRenderer: true`):** If a heavy script or GPU deadlock freezes the WebView2 renderer process (returning `cdp.renderer_stalled`), passing `recoverRenderer: true` terminates and respawns a fresh renderer process at the same URL.

* **Safe Same-Origin Defaults:** Reload is evaluated as same-origin rather than cross-origin navigation.
* **Renderer Deadlock Self-Healing:** Seamlessly recovers tabs frozen by infinite loops or memory pressure.
* **Settlement Tracking:** Waits for DOM mutation queues to settle (`waitForSettlement: true`).

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `targetId` | `string` | No | `"active"` | — | Target ID from nova.tabs (sandbox or browser tab ID), or 'active' / 'activeBrowserTab'. |
| `hard` | `boolean` | No | `false` | — | If true, bypass cache (hard reload). If false, normal reload using cached resources. |
| `force` | `boolean` | No | `false` | — | If true, bypass the SPA/session-preservation AAG gate and allow a full-document reload even when the current tab is flagged as session-sensitive. If the target has an authenticated session, you must also pass confirmSessionDestruction=true. |
| `confirmSessionDestruction` | `boolean` | No | `false` | — | Required alongside force=true when reloading an authenticated session. Acknowledges that the auth session may be destroyed. Without this flag, force=true on an auth-detected tab is blocked with a recovery hint. |
| `waitForLoad` | `boolean` | No | `false` | — | If true, wait for page load before returning; the result then carries httpStatus, the server's answer to the page (a 404 or 500 page loads like any other, and the message says so). |
| `waitForLoadTimeoutMs` | `integer` | No | `10000` | 0–30000 | Max ms to wait for load (0-30000; outside is refused). Passing it implies waitForLoad=true. Default 10000 fits typical static pages; SPA-heavy domains (LinkedIn, X, Reddit, large dashboards) often need 15000-20000 — bump explicitly on retry after navigation.wait\_for\_load\_timeout if structuredContent.pageUrl matches the request (URL committed, DOM still settling). |
| `waitUntil` | `string` | No | `"load"` | `load`, `domcontentloaded` | What the load wait waits for: 'load' (readyState 'complete', default) or 'domcontentloaded' (readyState 'interactive': the DOM is parsed and usable, late resources such as a tracker or images may still load). For a page that never reaches 'complete'. Passing it implies waitForLoad=true. |
| `waitForSettlement` | `boolean` | No | `false` | — | If true, wait for SPA DOM settlement after readyState=complete. Implies waitForLoad=true. |
| `settlementTimeoutMs` | `integer` | No | `5000` | 1000–15000 | Max ms to wait for settlement (1000-15000; outside is refused). Passing it implies waitForSettlement=true. An unsettled result carries settlement.diagnosis when waiting again will not help. |
| `settlementReadiness` | `object` | No | — | — | What must be on the page after the reload, e.g. {"selector": "#dialog\[open\]"}, as in nova.navigate. Implies waitForSettlement=true (and so waitForLoad=true). ok=true is withheld until selector reaches minMatches continuously for stableForMs and the page is network-idle; a timeout returns status='timeout', an invalid selector status='error', each with an explicit reasonCode. |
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
| `onUnsavedInput` | `string` | No | `"keep"` | `keep`, `discard` | **Upcoming release, not published yet.** What happens when the page asks to confirm leaving because it holds unsaved input (beforeunload). 'keep' (default): stay, nothing is lost, the answer says navigation.beforeunload\_kept\_page. 'discard': leave and lose that input - for throwaway test input; only on a tab you opened with nova.tab\_new or claimed with nova.tab\_claim. unsavedInputDiscarded in the answer says whether the page asked. |
| `recoverRenderer` | `boolean` | No | `false` | — | Recreate the tab's renderer and load the same URL in a fresh one - Chrome's 'Exit page' for an unresponsive tab. Unsaved input on the page is lost. Only on a tab you claimed, and only while the tab is known not to answer (its calls return cdp.renderer\_stalled); otherwise refused with reload.recover\_renderer\_not\_claimed / reload.recover\_renderer\_not\_stalled. hard/force are ignored with it; waitForLoad applies. |
| `agentId` | `string` | No | `"default"` | — | Your agent identity. recoverRenderer requires that this agent holds the claim on the tab. |

Capability bundle: `browser_automation` (load it with `nova.tools_bundle(bundle='browser_automation')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Example Calls

### Standard Refresh with SPA Settlement
```json
{
  "waitForSettlement": true,
  "settlementTimeoutMs": 3000
}
```

### Hard Cache-Bypassing Reload
```json
{
  "hard": true,
  "waitForLoad": true
}
```

### Force Reload on Authenticated Tab (Explicit Session Destruction)
```json
{
  "force": true,
  "confirmSessionDestruction": true,
  "waitForLoad": true
}
```

### Recover Frozen Renderer Process
```json
{
  "recoverRenderer": true,
  "waitForLoad": true
}
```

---

## 4. Return Value Structure

```json
{
  "ok": true,
  "status": "ok",
  "stage": "load_complete",
  "targetId": "tab-101",
  "hard": false,
  "waitForLoad": true,
  "loadCompleted": true,
  "pageUrl": "https://example.com/dashboard",
  "pageTitle": "Dashboard",
  "waitForSettlement": true,
  "settlement": {
    "settled": true,
    "quietMs": 400,
    "pendingResources": 0,
    "elapsedMs": 920
  }
}
```

---

## 5. Common Errors & Troubleshooting

| reasonCode | Cause | Corrective Action |
| :--- | :--- | :--- |
| `navigate.session_destruction_requires_confirmation` | `force: true` on a tab with an active authenticated session, without `confirmSessionDestruction`. | Pass both `force: true` and `confirmSessionDestruction: true`, or reload without `force` if the session should be preserved. |
| `reload.recover_renderer_not_stalled` | `recoverRenderer: true` was called on a tab whose renderer is healthy. | Use standard `nova.reload` without `recoverRenderer`. |
| `reload.recover_renderer_not_claimed` | `recoverRenderer: true` was called on a tab not claimed by the calling `agentId`. | Claim the tab first, or call without `recoverRenderer`. |
| `reload.recover_renderer_failed` | The target was not a recreatable browser tab, or it was already closed. | Verify the `targetId` with `nova.tabs` before retrying. |

---

## 6. Operational Best Practices

* **Agent Awareness Gate Protection:** Hard-reloading an authenticated web application or an unsaved form destroys in-memory state and triggers Nova's Session Destruction Guard (`navigate.session_destruction_requires_confirmation`). Do not blindly pass `confirmSessionDestruction: true` unless you explicitly intend to discard unsaved user progress.
* **Cache Bypass Discretion:** Reserve `hard: true` for scenarios where server assets or scripts are suspected to be stale. Standard refreshes should omit `hard` to leverage browser caching and reduce network transfer latency.
* **Renderer Recovery Preconditions:** Use `recoverRenderer: true` only when a tab's renderer process has frozen or crashed. Ensure the calling `agentId` holds an active claim on the tab via [`nova.tab_claim`](nova-tab-claim.md) prior to attempting recovery.

---

## 7. Related Tools & Documentation

* [`nova.navigate`](nova-navigate.md) — Navigate to a new URL.
* [`nova.route`](nova-route.md) — Same-document client-side routing.
* [Agent Awareness Gates (AAG)](../../../core-features/agent-awareness-gates-aag/README.md) — Session-preservation gates and auth surface detection.
* [Auth Surface Detection (ASD)](../../../core-features/auth-surface-detection-asd/README.md) — How Nova identifies active login sessions.
