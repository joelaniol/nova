# `nova.app_quit`

> **Gracefully terminates the Nova host application process and all child WebView2 runtimes.**

* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

`nova.app_quit` requests a shutdown of the Nova host application. The response is returned to the caller before the process actually exits, so a dropped connection right after this call is expected. Steps of other agents that are under way may finish first, for at most 30 seconds: the answer names them in `openSteps` and `maxWaitSeconds`, new calls are refused with `app.restart_pending`, and a `nova.run_rows` run stops after its current row and can be resumed. `force=true` skips the wait.

To restart Nova or replace its files, pass `backWithinSeconds`: agent calls then wait until Nova runs again instead of starting it. A call waits up to 90 seconds; after that it is answered `nova.restarting` and was not executed. The pause ends as soon as Nova starts, and after 15 minutes at the latest. With `announceSeconds` Nova works on for that long and tells every other agent once, in its next answer (`restartNotice`); after the restart the same agents find `restartDone` in their first answer. If no other agent called in the last five minutes, Nova quits at once. `cancel=true` takes an announced restart back.

This programmatic close skips the "Close Nova?" confirmation prompt that a human closing the window would see; it does not restore tabs on the next launch.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `force` | `boolean` | No | `false` | — | Exit immediately even if the UI thread is unresponsive (shortens the internal shutdown watchdog). Normal shutdown still runs cleanup; only set this if a graceful quit appears to hang. |
| `reason` | `string` | No | — | — | Optional free-text reason: recorded in the app log and named to agents in the announcement. |
| `announceSeconds` | `integer` | No | `0` | 0–300 | **Upcoming release, not published yet.** Seconds Nova works on before it quits, while each other agent hears of the restart once with its next call (restartNotice). Skipped when no other agent called in the last 5 minutes: Nova then quits at once (shuttingDown=true). Not with force. |
| `backWithinSeconds` | `integer` | No | — | 30–900 | **Upcoming release, not published yet.** You start Nova again within this many seconds. Until then agent calls do not start it: they wait up to 90 s and are then answered nova.restarting, not executed. Nova's start ends this early. Left out: the next agent call starts Nova. |
| `cancel` | `boolean` | No | `false` | — | **Upcoming release, not published yet.** Take back a restart announced with announceSeconds, as long as Nova has not begun to quit. Alone, without the other options. |

**`_meta.intent` is required.** Pass a short reason for the call, e.g. `"_meta": { "intent": "why this call is needed" }`; calls without it are rejected.

Capability bundle: `app_shell_recovery` (load it with `nova.tools_bundle(bundle='app_shell_recovery')`).
Tool category: `high_impact` (highest risk class; Nova's agent permission settings can ask before it runs).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova_app_quit",
  "arguments": {
    "reason": "Installing a new build",
    "announceSeconds": 60,
    "backWithinSeconds": 300,
    "_meta": { "intent": "Restart Nova on the new build" }
  }
}
```

### JSON-RPC Response
```json
{
  "content": [
    {
      "type": "text",
      "text": "Restart announced: Nova works on and quits by itself in 60 s. 2 other agent(s) at work hear of it with their next call. Take it back with nova.app_quit(cancel=true). For 300 s after that no agent call starts Nova; calls wait. Start Nova again yourself: its start ends the pause."
    }
  ],
  "structuredContent": {
    "ok": true,
    "force": false,
    "shuttingDown": false,
    "announced": true,
    "quitInSeconds": 60,
    "agentsAtWork": 2,
    "backWithinSeconds": 300
  }
}
```

---

## 4. Operational Best Practices

* **Final Step Only:** Only invoke when task objectives require full process teardown; this is a clean exit and does not trigger tab restoration on the next launch.
* **Pending State:** Ensure background downloads and tasks are finished or paused prior to quitting.

---

## 5. Related Tools

* [`nova.ui_get_state`](nova-ui-get-state.md)
