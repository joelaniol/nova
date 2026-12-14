# `nova.wait_for_eval`

> **Polls the target tab until a JavaScript expression evaluates to a truthy value or times out.**

* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

`nova.wait_for_eval` evaluates a JavaScript predicate periodically until it returns true, enabling synchronization on custom SPA state.

* **Resumable waits (upcoming in v1.0.0-alpha.21 - not in a published release yet):** `resumable: true` keeps a wait that ran out as a watch you continue with [`nova.wait_continue`](../downloads/nova-wait-continue.md) in short calls.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `targetId` | `string` | No | `"active"` | — | Target ID from nova.tabs (sandbox or browser tab ID), or 'active' / 'activeBrowserTab'. |
| `expression` | `string` | Yes | — | — | JavaScript expression to evaluate. Polling continues until it returns a truthy value. Each check runs in its own scope, so const/let do not collide between checks; several statements end in their last value, and top-level return/await work. Code that does not parse ends the wait at once (wait_for_eval.invalid_expression); a check while the page navigates counts as unanswered (probeTimeouts) and the wait goes on. |
| `timeoutMs` | `integer` | No | `10000` | 0–1800000 | Max ms to wait (up to 1800000 = 30 min). Keep the default for quick checks and raise it only for long page work such as a build or render. When it runs out while the condition is simply not met yet, the result is not a failed call: ok=false, status='timeout', waitExpired=true, with the last observed state - calling the same wait again is safe. A check the busy page does not answer in time is skipped and counted (probeTimeouts); only if the last check before the deadline got no answer does the wait end as '<tool>.page_unresponsive', a failed call. |
| `resumable` | `boolean` | No | `false` | — | If true and timeoutMs runs out before the condition holds, the answer carries a watchId: continue with nova.wait_continue(watchId) instead of repeating this call. With wait_for_selector(stableMs) the quiet window carries over, so a stream that runs longer than one call is awaited in several (a stream that has not started at all still ends as no_change). |
| `pollMs` | `integer` | No | `250` | 50–2000 | Polling interval in ms. Alias: pollIntervalMs (accepted, normalized to pollMs; pollMs wins when both are sent). |
| `includeScreenshot` | `boolean` | No | `false` | — | If true and condition is met, include a screenshot in the response. |
| `screenshotMaxWidth` | `integer` | No | — | — | Max screenshot width in pixels. |
| `screenshotMaxHeight` | `integer` | No | — | — | Max screenshot height in pixels. |
| `screenshotFormat` | `string` | No | `"png"` | `png`, `jpeg`, `auto` | Screenshot format; 'auto' picks PNG or JPEG per region. |
| `screenshotQuality` | `integer` | No | `80` | 1–100 | JPEG quality (1-100). Only used when screenshotFormat is 'jpeg'. |
| `screenshotResponseMode` | `string` | No | `"inline"` | `inline`, `reference`, `thumbnail+reference`, `auto` | Screenshot delivery mode when includeScreenshot=true. inline returns the image directly; reference stores a nova://screenshot resource; thumbnail+reference returns a small preview plus resource; auto lets Nova choose based on budget. |

Capability bundles: `browser_automation`, `form_submission`, `page_read_debug`.
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova.wait_for_eval",
  "arguments": {
    "targetId": "tab-1",
    "expression": "window.__dataLoaded === true",
    "timeoutMs": 10000
  }
}
```

### JSON-RPC Response
```json
{
  "content": [
    {
      "type": "text",
      "text": "Condition met after 1200ms. Result: true"
    }
  ],
  "structuredContent": {
    "targetId": "tab-1",
    "ok": true,
    "waitedMs": 1200,
    "result": true
  }
}
```

On timeout, `ok` is `false`, `waitedMs` is replaced by `reasonCode: "wait_for_eval.timeout"` plus
`reason: "timeout"`, and `lastResult` carries the last (falsy) value observed — the call never
throws for a timeout.

---

## 4. Operational Best Practices

* **SPA Settlement:** Wait for framework-specific hydration flags before initiating automation.

---

## 5. Related Tools

* [`nova.eval`](nova-eval.md)
* [`nova.wait_for_selector`](../browser-automation/nova-wait-for-selector.md)
