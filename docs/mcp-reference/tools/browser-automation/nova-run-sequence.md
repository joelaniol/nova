# `nova.run_sequence`

> **Executes an ordered sequence of tool calls (navigation, click, type, wait, and more) in a single RPC round-trip.**

* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

`nova.run_sequence` bundles multiple UI actions together, minimizing network latency when performing multi-step interactions like filling a 5-field registration form.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `targetId` | `string` | No | `"active"` | — | Target ID from nova.tabs. Resolved once and injected only into target-aware steps. |
| `agentId` | `string` | No | `"default"` | — | Optional agent identity for claim ownership checks. Propagated only to claim-sensitive inner step tools. Defaults to 'default'. |
| `totalTimeoutMs` | `integer` | No | `120000` | 5000–1800000 | Sequence-level timeout budget in milliseconds (default 2 minutes, at most 30); raise it for a long sequence. |
| `record` | `object` | No | — | — | Film the sequence: the arguments of nova.screen\_record\_start (area, privacy, maskSelectors, fps, ...; not agentId, the sequence's agentId owns the recording). The recording starts before the first step and returns only once its first frame is recorded, every step is marked on its evidence timeline, and it stops after the last step - also when a step fails. The sequence's own tab is filmed: when Nova shows another tab, it is recorded in the background (as with targetId of nova.screen\_record\_start: no sound, the user's view stays); only area='window' films Nova itself, whatever it shows. The result carries recording (as nova.screen\_record\_stop returns it, plus targetId: the tab in the picture at the start). If the recording cannot start (permission, another recording), no step runs. |
| `sequencePath` | `string` | No | — | — | *Since 1.0.0-alpha.23.* Instead of steps: absolute path to a local .json file (UTF-8, at most 256 KB) holding a saved sequence, so a flow that differs only in a few values is not sent again each time. The file holds {"steps": \[...\]} and may add paramDefaults (name: value), description, defaults, options, totalTimeoutMs and record; arguments of this call win over the file's. Anywhere in it {"$param": "amount"} is replaced by params.amount (or paramDefaults.amount) with its JSON type, when the call arrives and before any check, so the steps meet exactly the checks of steps sent inline; eval steps with scriptPath inside are read too. A missing value or a params name the file never reads is refused (-32602, sequence.file\_invalid) before the first step. Needs local file access on. The result names the file in sequenceFile {path, sha256, params}. |
| `params` | `object` | No | — | — | *Since 1.0.0-alpha.23.* Only with sequencePath: values for the file's {"$param": "name"} placeholders, e.g. {"amount": 12.5, "text": "Hallo"} (at most 16 KB). Each value keeps its JSON type; a value may itself be a {"$from": ...} reference. |
| `resumeToken` | `string` | No | — | — | *Since 1.0.0-alpha.23.* Instead of steps: goes on with a sequence that stopped at one step without running it: a check held it (the shopping check, for example), or the step waits for the user's decision (status approval\_pending; go on once it is approved). The held answer carries resume {resumeToken, fromStep, expiresInSeconds}; the call continues with that step on the same tab, the steps before it are not repeated, and $from references to them keep working. Works once, for 10 minutes, for the same agent session. Only targetId, agentId, totalTimeoutMs, record, wait and \_meta may be sent with it. |
| `wait` | `integer` | No | — | 0–600 | *Since 1.0.0-alpha.24.* Seconds this call waits for the end of the sequence, counted from its first step. Unset: as long as it runs. Set it (30, for example) for a sequence of minutes, so that the call does not hold you until your client gives up on it or moves it to the background; totalTimeoutMs still limits the whole run. If the sequence has not ended by then, it runs on and the answer is status 'running' with completedSteps, totalSteps, a watchId and 'wait', a background command that wakes you when it has ended. nova.wait\_continue(watchId) then returns its result as this call would have, before that how far it is; nova.wait\_cancel(watchId) stops it. Until it ends it holds the tab: other calls on it get sequence.tab\_busy. It also stops when your session ends. What Nova refuses or asks before the first step is answered directly. Not in a step that starts another sequence. |
| `steps` | `array` of `object` | No | — | 1–400 items | Ordered list of tool calls to execute (at most 400). Required unless sequencePath names a saved sequence or resumeToken goes on with a held one. |
| `defaults` | `object` | No | — | — | Default retry/onError policy applied to all steps unless a step overrides it. |
| `defaults.stepPolicy` | `object` | No | — | — | Default retry policy applied to steps that do not provide their own policy. |
| `defaults.onError` | `object` | No | — | — | Default error handling applied to all steps. |
| `options` | `object` | No | — | — | Sequence-level response and PKS options. |
| `options.compactTrace` | `boolean` | No | `true` | — | If true, return condensed per-step results (status + timing only). |
| `options.includeTabState` | `boolean` | No | `true` | — | If true, include tab URL/title after the sequence completes. |
| `options.includeSummary` | `boolean` | No | `true` | — | If true, include pass/fail/skip counts after the sequence completes. |
| `options.verboseStepResults` | `boolean` | No | `false` | — | If true, include each step's tool result in the trace, shaped by that step's own outputDetail (outputDetail='minimal' on a step keeps its trace entry lean; navigation steps default to compact). A step that worked leaves out what its trace entry or tabState already says (host, tool name, timing, empty fields; the page address only when it changed); outputDetail='full' on the step keeps everything. This can be large. Not needed to get a file path: a step that wrote its answer to a file (eval resultDelivery='file' → resultFile, outputPath, savePath) or produced an image always shows its result. |
| `options.maxTraceSteps` | `integer` | No | `200` | 1–1000 | Maximum number of trace entries (including retries) before truncation. Unset: 200, or the number of steps when the sequence is longer. |
| `options.pksMode` | `string` | No | `"match"` | `off`, `match`, `telemetry` | off suppresses PKS hints, match returns compact PKS hints, telemetry returns the full PKS payload and advice. |

Capability bundles: `browser_automation`, `form_submission`.
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

Each step is a tool call: `tool` names an existing MCP tool (e.g. `nova.type_selector`), and `args` carries that tool's own arguments. There is no shorthand `action`/`selector` step syntax — resolve each step's argument contract from `tools/list` or `nova.tools_bundle(includeInputSchema=true)`.

### JSON-RPC Request
```json
{
  "name": "nova.run_sequence",
  "arguments": {
    "targetId": "tab-1",
    "steps": [
      {
        "tool": "nova.type_selector",
        "args": { "selector": "#first-name", "text": "Jane" }
      },
      {
        "tool": "nova.type_selector",
        "args": { "selector": "#last-name", "text": "Doe" }
      },
      {
        "tool": "nova.click_selector",
        "args": { "selector": "#submit" }
      }
    ]
  }
}
```

### JSON-RPC Response (abbreviated)
```json
{
  "content": [
    {
      "type": "text",
      "text": "Sequence OK: 3/3 steps, 842ms."
    }
  ],
  "structuredContent": {
    "ok": true,
    "completedSteps": 3,
    "totalSteps": 3,
    "durationMs": 842,
    "failedAt": null,
    "failedTool": null,
    "reasonCode": null,
    "summary": "Sequence completed: 3/3 steps in 842ms."
  }
}
```
The full payload also carries `trace[]` (per-step results), `tabState`, and `pksMode`/`advice`; this is a trimmed excerpt. On failure, `failedAt` is the 1-based step index and `failedTool` names the tool that failed.

---

## 4. Operational Best Practices

* **Multi-Field Forms:** Reduces round-trip overhead when filling several fields and submitting in one call.
* **Long Sequences (`wait`, since 1.0.0-alpha.24):** Without `wait` the call stays open until the last step has ended, which can take longer than your client waits. With `wait: 30` it answers after 30 seconds at the latest, with `status='running'`, how many steps are done and a `watchId`; the sequence runs on in Nova and holds its tab until it has ended. [`nova.wait_continue`](../downloads/nova-wait-continue.md) returns its result, [`nova.wait_cancel`](../downloads/nova-wait-cancel.md) stops it.
* **A Stopped Sequence Says How Far It Got (since 1.0.0-alpha.24):** When you, the user or a closed tab ends a sequence early, the answer carries `completedSteps`, `stoppedAtStep` and the trace. Read the page before you run the rest.
* **Fail-Fast by Default:** The default `onError.action` is `abort`, which halts the sequence at the first failing step. Pass `defaults.onError` or a per-step `onError` to `continue`, `retryStep`, or run recovery steps (`runThenRetry`) instead.

---

## 5. Related Tools

* [`nova.click_selector`](nova-click-selector.md)
* [`nova.type_selector`](nova-type-selector.md)
* [`nova.wait_continue`](../downloads/nova-wait-continue.md) and [`nova.wait_cancel`](../downloads/nova-wait-cancel.md) for a sequence that runs on
