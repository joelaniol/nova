# `nova.guarded_switch_sandbox`

> **Clicks a workspace switcher entry in a web app and verifies that the workspace changed.**

* **Core Feature Guide:** [Autonomous Agent Guard (AAG)](../../../core-features/agent-awareness-gates-aag/README.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

`nova.guarded_switch_sandbox` is `nova.click_selector` with a built-in check for workspace switches inside a web application (for example a workspace or sandbox switcher in a SaaS dashboard). It does not change Nova's own sandboxes; for those use `nova.resolve_sandbox` and the sandbox tools. Pass the element to click (`selector` or `ctaRef`/`ctaRev`). Before the click Nova checks that the page shows a workspace or sandbox element; afterwards it checks that the page route or the selected workspace changed. Use `transitionContract` to add or tighten checks.

If nothing changed, the call returns `ok: false` with `reasonCode: "guarded_commit.postcondition_failed"`, even though the click was dispatched (`actionDispatched: true`). The response example below is an excerpt of the click result.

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
| `pksAdviceMode` | `string` | No | `"match"` | `off`, `match`, `telemetry` | Controls verbosity of pksAdvice in the response. |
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

Capability bundle: `browser_automation` (load it with `nova.tools_bundle(bundle='browser_automation')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova_guarded_switch_sandbox",
  "arguments": {
    "targetId": "tab-1",
    "selector": "[data-testid='workspace-item-marketing']"
  }
}
```

### JSON-RPC Response
```json
{
  "content": [
    {
      "type": "text",
      "text": "Clicked selector: [data-testid='workspace-item-marketing']"
    }
  ],
  "structuredContent": {
    "targetId": "tab-1",
    "selector": "[data-testid='workspace-item-marketing']",
    "button": "left",
    "clickCount": 1,
    "ok": true,
    "status": "ok",
    "actionDispatched": true,
    "verified": true,
    "verifyState": "verified",
    "verifySource": "guarded_commit"
  }
}
```

---

## 4. Operational Best Practices

* **Verification Gate:** Read `verifyState` (`verified`, `failed`, `uncertain`) before acting in the new workspace.

---

## 5. Related Tools

* [`nova.guarded_switch_model`](nova-guarded-switch-model.md)
* [`nova.resolve_sandbox`](../site-data-and-identity/nova-resolve-sandbox.md)
