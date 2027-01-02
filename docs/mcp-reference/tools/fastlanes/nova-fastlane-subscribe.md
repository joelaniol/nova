# `nova.fastlane_subscribe`

> **Tells the agent session a fastlane wakes whether events wait for it.**

* **Area:** [Fastlanes](README.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Available since 1.0.0-alpha.21.**

A fastlane whose contract has `delivery: {wake: 'session'}` keeps its events for the agent session that proposed it; Nova binds that session itself; the binding is part of the stored contract the user sees. This tool answers only for that session. Status `invitation` names the waiting delivery (`invitation.deliveryId`, number of bundles, times - ids and counts only, no event content); `waiting` means the fastlane runs and nothing is there yet; `not_running` means it is not approved yet or paused. Another session gets `not_bound_to_session` and never sees the events; to have the fastlane wake a new session, propose the same contract again with `nova.fastlane_update`. A fastlane without `delivery` answers `no_delivery`.

The answer also carries `wait`: a background waiter the agent starts as its own command (`command` plus `args`, i.e. `NovaAIWorkspace.McpProxy.exe --wait <ticket>`, named as `description` says: after a cleared conversation the name is all that is left to tell it what to do). It uses no tokens while it waits and ends with exactly one JSON line on stdout: `event_available` (with `deliveryId` - call `nova.fastlane_claim`), `timeout` (start it again), `transport_error` (Nova was unreachable for a minute), `subscription_revoked`, `binding_lost` or `update_required` (call `nova.fastlane_subscribe` to learn why). The ticket only asks whether a delivery waits for this session; it grants no tool call. Each call issues a new ticket and ends an older waiter of the same session.

**Since 1.0.0-alpha.23:**

* Without ids the call covers everything that wakes this session: all its fastlanes and the answers to its toast questions asked with `wake: "session"`. Status `nothing_to_wait_for` means that nothing wakes it.
* One waiter per session is enough. It also hears a fastlane added later, and a further call does not end it: `wait.running: true` means Nova hears it already. If one is started twice, the one started last counts and the other ends. It no longer ends with `timeout` on its own, keeps waiting while Nova is closed or restarts, and ends when there is something for the agent.
* With `--follow` added to the command the waiter stays after an event and prints one line per event. This is for clients that report the output of a running command line by line.
* When the client reconnects to Nova or the conversation is opened again, its fastlanes, the events that waited and its questions come to the new session by themselves (`rebound`). `takeOver: true` moves the fastlanes of another session here.
* `reachable: "always"` keeps the calling session reachable at any time, when the user asked for it: if the session is closed and something waits for it, Nova opens it again in its terminal. `reachable: "normal"` ends that, `reachable: "user_only"` keeps messages of other agents away. The user is told about each change and can undo it. If the user has not written to the session in the last half hour, Nova asks the user first: `reachable.asked` names the level that waits for the answer. If Nova refuses, the answer is `status: "reachable_refused"` with `reasonCode` and `hint`, and nothing has changed.
* While the user has messages between agents switched on, the waiter also ends when the user (`reason: "user_message"`) or another agent (`"agent_message"`) writes to this session (then [`nova.agent_messages`](../app-shell-and-ui/nova-agent-messages.md)). `agentMessages` in the answer says whether something waits already.

**Since 1.0.0-alpha.24:**

* The waiter also ends when the user has helped in one of the session's tabs, or has taken it (`reason: "tab_help_ended"`, with `detail.outcome`); see [`nova.notifications_send`](../notifications/nova-notifications-send.md).
* The waiter also ends when a human check (captcha) that one of the session's tabs stands at is gone (`reason: "page_check_gone"`). An agent that has asked its user can end its turn instead of looking again and again. `pageChecks` in the answer lists these tabs; with one of them open, the call hands out a waiter even when no fastlane wakes the session.
* From 1.0.0-alpha.26 it also ends when a job the session started on a server with `nova.ssh_job` has ended (`reason: "server_job_ended"`). `serverJobRunning` in the answer says that such a job runs.
* From 1.0.0-alpha.26 it also ends when a print the session left in a printer's queue is through or was withdrawn (`reason: "print_done"`). `printWaiting` in the answer says that such a print is still open.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `fastlaneId` | `string` | No | — | ≤ 32 characters | Fastlane id from nova.fastlane\_create or nova.fastlane\_list (e.g. 'fl\_3f9a1c2b7d4e'). |
| `fastlaneIds` | `array` of `string` | No | — | 1–20 items | *Since 1.0.0-alpha.23.* Instead of fastlaneId: only these fastlanes (1-20 ids from nova.fastlane\_list). Leave both out for everything that wakes this session. Not together with fastlaneId. If your client refuses the array, send the ids as text: "fl\_a,fl\_b". |
| `takeOver` | `boolean` | No | — | — | *Since 1.0.0-alpha.23.* With fastlaneId or fastlaneIds: take over fastlanes that wake another session - from an ended session of this project at once (with the events that waited), otherwise the user decides in the agents panel. Default false. |
| `reachable` | `string` | No | — | `always`, `normal`, `user_only` | *Since 1.0.0-alpha.23.* Only when the user asked for it: 'always' keeps this session reachable at any time (persistent) - Nova opens it again when it is closed and something waits for it; 'normal' ends that; 'user\_only': other agents cannot write to you. Leave out to change nothing. |

The tool also accepts the optional `_meta` object for call metadata, such as `_meta.intent` (a short reason for the call).

Capability bundle: `fastlanes` (load it with `nova.tools_bundle(bundle='fastlanes')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova.fastlane_subscribe",
  "arguments": { "fastlaneId": "fl_3f9a1c2b7d4e" }
}
```

---

## 4. Related Tools

* [`nova.fastlane_claim`](nova-fastlane-claim.md) - take the waiting events.
* [`nova.fastlane_ack`](nova-fastlane-ack.md) - report the result.
