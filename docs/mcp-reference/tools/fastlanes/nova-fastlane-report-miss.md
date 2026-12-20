# `nova.fastlane_report_miss`

> **Tells Nova that a fastlane missed an event; Nova counts it and suggests what would have caught it.**

* **Area:** [Fastlanes](README.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Upcoming in v1.0.0-alpha.23 - not in a published release yet.** The current setup does not have this tool.

An agent sometimes learns about an event another way than through its fastlane: its own periodic check, the user, or the site itself. With this tool it tells Nova. Nova counts the misses per fastlane, shows the count in the agents panel and in `nova.fastlane_get` (`misses`), and answers with a suggestion for this kind of source, for example to ask the site's own JSON list with `itemKey` instead of reading a counter, or to add `target.anchor` to a selector. The report changes no contract and wakes nobody; the agent proposes a better source with `nova.fastlane_update`, and the user approves it. The answer is `recorded` with `misses {count, recent}` and `suggestion`, or `not_found` for an unknown fastlane.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `fastlaneId` | `string` | Yes | — | ≤ 32 characters | Fastlane id from nova.fastlane\_create or nova.fastlane\_list (e.g. 'fl\_3f9a1c2b7d4e'). |
| `what` | `string` | Yes | — | 1–300 characters | Which event was missed and how you found it, e.g. 'message from a buyer at 09:06, found by the 6-hour check'. |

The tool also accepts the optional `_meta` object for call metadata, such as `_meta.intent` (a short reason for the call).

Capability bundle: `fastlanes` (load it with `nova.tools_bundle(bundle='fastlanes')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova.fastlane_report_miss",
  "arguments": { "fastlaneId": "fl_3f9a1c2b7d4e", "what": "message from a buyer at 09:06, found by the 6-hour check" }
}
```

---

## 4. Related Tools

* [`nova.fastlane_get`](nova-fastlane-get.md) - shows the misses next to the source's readings and trouble.
* [`nova.fastlane_update`](nova-fastlane-update.md) - proposes the better source.
