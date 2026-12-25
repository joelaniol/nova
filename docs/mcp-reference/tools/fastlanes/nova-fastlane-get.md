# `nova.fastlane_get`

> **Shows one fastlane: whether it runs, its revisions in plain words and what it did lately.**

* **Area:** [Fastlanes](README.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Available since 1.0.0-alpha.21.**

`running`, the approved and the waiting revision (each with contract, hash and confirmation text), and `activity` over about the last two days: events delivered at once, coalesced into an open window, limited by the hourly cap, timers waiting and actions pending. Zero activity is reported as zeros. `sourceGap` appears when events expired before Nova could read them. It only reads.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `fastlaneId` | `string` | No | — | ≤ 32 characters | Fastlane id from nova.fastlane\_create or nova.fastlane\_list (e.g. 'fl\_3f9a1c2b7d4e'). |
| `fastlaneIds` | `array` of `string` | No | — | 1–20 items | **Upcoming release, not published yet.** Instead of fastlaneId: several fastlanes in one call, as status only. |
| `outputDetail` | `string` | No | — | `full`, `status` | **Upcoming release, not published yet.** 'status' for a check (default with fastlaneIds), 'full' with contract, briefing, revisions and activity (default with fastlaneId). |
| `logLimit` | `integer` | No | — | 0–200 | **Upcoming release, not published yet.** How many log lines, newest first (default 20, for a status 3; 0 leaves the log out). The log keeps 14 days. |
| `logSince` | `string` | No | — | — | **Upcoming release, not published yet.** Only lines that changed after this time (ISO 8601), e.g. the newest atUtc or lastUtc of your last read. |
| `diffFrom` | `integer` | No | — | ≥ 1 | **Upcoming release, not published yet.** Compare the contract of this revision (from 'revisions') with diffTo; the answer's diff has '+ ' and '- ' lines. |
| `diffTo` | `integer` | No | — | ≥ 1 | **Upcoming release, not published yet.** The revision diffFrom is compared with; default the newest (waiting, else running). |

The tool also accepts the optional `_meta` object for call metadata, such as `_meta.intent` (a short reason for the call).

Capability bundle: `fastlanes` (load it with `nova.tools_bundle(bundle='fastlanes')`).
Tool category: `safe` (lowest risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova.fastlane_get",
  "arguments": { "fastlaneId": "fl_3f9a1c2b7d4e" }
}
```

---

## 4. Related Tools

* [`nova.fastlane_list`](nova-fastlane-list.md) - all fastlanes.
* [`nova.fastlane_set_state`](nova-fastlane-set-state.md) - pause or resume.
