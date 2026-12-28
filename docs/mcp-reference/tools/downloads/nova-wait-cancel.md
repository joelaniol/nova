# `nova.wait_cancel`

Ends a resumable wait that is no longer needed.

---

## 1. Overview

> [!NOTE]
> **Available since 1.0.0-alpha.21.**

A wait started with `resumable=true` stays open until it finishes, expires or is cancelled. Each agent session can hold 16 open waits; `nova.wait_cancel` frees a slot when a workflow is abandoned. It changes nothing on the page or in the downloads.

Since 1.0.0-alpha.24, a sequence that runs on after [`nova.run_sequence`](../browser-automation/nova-run-sequence.md) with `wait` is stopped itself: no further step starts, and the answer says how far it got (`stopped`, `completedSteps`, `stoppedAtStep`, `trace`).

* `status='cancelled'` - the wait was open and is now ended.
* `status='noop'` with `reasonCode='wait.already_ended'` - the wait had already ended; nothing was cancelled.
* Unknown, foreign or pre-restart ids fail like in [`nova.wait_continue`](nova-wait-continue.md).

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `watchId` | `string` | Yes | — | — | The watchId of the wait to end. |

The tool also accepts the optional `_meta` object for call metadata, such as `_meta.intent` (a short reason for the call).

Capability bundles: `app_shell_recovery`, `browser_automation`, `form_submission`, `notifications`.
Tool category: `safe` (lowest risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Examples

### JSON-RPC Request
```json
{
  "name": "nova.wait_cancel",
  "arguments": { "watchId": "w_3f9c21_0a1b2c3d4e5f" }
}
```

### Result
```json
{
  "ok": true,
  "status": "cancelled",
  "message": "The wait was cancelled; nothing on the page or in the downloads was changed.",
  "watchId": "w_3f9c21_0a1b2c3d4e5f",
  "watchState": "cancelled"
}
```

---

## 4. Operational Best Practices

* **Free Up Wait Slots Promptly:** Each agent session maintains a hard pool of up to 16 concurrent resumable wait slots. When an agent decides to pivot to another workflow or abandon an unresolved polling cycle, call `nova.wait_cancel` to release the observer slot.
* **Idempotent Teardown:** If the watched task already concluded, failed, or reached its expiration deadline before cancellation was called, `nova.wait_cancel` returns `status: "noop"` with `reasonCode: "wait.already_ended"`. It does not produce an error.
* **Non-Destructive Observation Teardown:** Cancelling an active watch terminates only Nova's background polling listener. It does not cancel in-flight downloads, interrupt page scripts, or alter DOM state. The exception is a sequence that runs on after `nova.run_sequence` with `wait`: its remaining steps do not run, and what the finished ones did stays done.

---

## 5. Related Tools

* [`nova.wait_continue`](nova-wait-continue.md) — Continues a long-running resumable wait.
* [`nova.run_sequence`](../browser-automation/nova-run-sequence.md) — Runs several steps in one call; with `wait` it runs on after the answer.
* [`nova.downloads_wait`](nova-downloads-wait.md) — Waits deterministically for active downloads.
* [`nova.downloads_list`](nova-downloads-list.md) — Lists active and recent downloads
