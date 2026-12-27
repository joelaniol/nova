# `nova.fastlane_set_state`

> **Pauses or resumes an approved fastlane.**

* **Area:** [Fastlanes](README.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Available since 1.0.0-alpha.21.**

Pausing is always allowed and needs no approval; events while paused are not caught up later. Resuming works only for a fastlane an agent paused: one the user paused answers `paused_by_user` and stays paused until the user resumes it. One Nova paused answers `paused_for_overload` (its hourly limit reached three hours in a row) or `paused_for_refusal` (its recipe made a call that was refused); only the user resumes those too. A fastlane without an approved revision answers `not_approved`.

> [!NOTE]
> **Upcoming:** `user_answers` and `agent_answers` are part of the next release.

`action: "user_answers"` hands a chat to the user: events wake no agent, appear as a quiet line in the notification center and come with the agent's next claim under `later`. The fastlane keeps watching. `action: "agent_answers"` takes it back; if the user took over with the switch in Nova, the answer is `held_by_user`.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `fastlaneId` | `string` | Yes | — | ≤ 32 characters | Fastlane id from nova.fastlane\_create or nova.fastlane\_list (e.g. 'fl\_3f9a1c2b7d4e'). |
| `state` | `string` | No | — | `paused`, `active` | 'paused' (stop reacting; events that began and ended while paused are not caught up) or 'active' (react again; a disturbance still open counts once). Not together with action. |
| `action` | `string` | No | — | `recheck_now`, `reload_surface`, `reset_baseline`, `user_answers`, `agent_answers`, `mute_trouble`, `unmute_trouble`, `mute_trouble_ended`, `unmute_trouble_ended` | **Upcoming release, not published yet.** Instead of state: recheck\_now, reload\_surface, reset\_baseline, user\_answers, agent\_answers, mute\_trouble, unmute\_trouble, mute\_trouble\_ended or unmute\_trouble\_ended (see the description). |
| `trouble` | `object` | No | — | — | **Upcoming release, not published yet.** Only with mute\_trouble (kind, hours and note required) and unmute\_trouble (kind, or nothing for all). |
| `trouble.kind` | `string` | No | — | `fetch_failing`, `invalid_selector`, `model_rejected`, `no_page_open`, `page_changed`, `run_failed`, `runs_used_up`, `source_stale`, `target_never_seen` | **Upcoming release, not published yet.** The trouble as nova.fastlane\_get and the waiter name it. |
| `trouble.httpStatus` | `integer` | No | — | 100–599 | **Upcoming release, not published yet.** Only while the site answers this status, e.g. 403. |
| `trouble.hours` | `integer` | No | — | 1–168 | **Upcoming release, not published yet.** How long the mute holds. |
| `trouble.note` | `string` | No | — | ≤ 200 characters | **Upcoming release, not published yet.** Why; the user reads it. |
| `trouble.afterMinutes` | `integer` | No | — | 1–1440 | **Upcoming release, not published yet.** Tell the trouble after all once it lasted this long. |
| `trouble.everyHours` | `integer` | No | — | 1–168 | **Upcoming release, not published yet.** Tell the trouble at most once in this time, with how often it stayed silent. |
| `sourceId` | `string` | No | — | ≤ 40 characters | **Upcoming release, not published yet.** One source of a fastlane with sources (its key in 'sources'; nova.fastlane\_get lists them): state or action then acts on that source only. |

The tool also accepts the optional `_meta` object for call metadata, such as `_meta.intent` (a short reason for the call).

Capability bundle: `fastlanes` (load it with `nova.tools_bundle(bundle='fastlanes')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova.fastlane_set_state",
  "arguments": { "fastlaneId": "fl_3f9a1c2b7d4e", "state": "paused" }
}
```

---

## 4. Related Tools

* [`nova.fastlane_delete`](nova-fastlane-delete.md) - remove it for good.
