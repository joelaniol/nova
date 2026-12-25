# `nova.tab_protect`

> **Write protection for one tab: click through a live page without changing anything.**

* **Core Feature Guide:** [Network Interception & Replay](nova-network-intercept-add.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Upcoming in v1.0.0-alpha.23 - not in a published release yet.** The current setup does not have this tool.

`nova.tab_protect` with `mode: "read_only"` stops every request of the tab that would write (anything but GET, HEAD and OPTIONS), in the page, its iframes and its pop-ups. GraphQL queries sent by POST still pass, mutations do not. `blockUrls` stops further addresses whatever their method, for example a logout link. Printing, file choosers and clipboard writes do nothing. Clicking and typing stay free.

The page receives a 403 for a stopped request, so an error message after a click is expected. `mode: "status"` lists the stopped requests, `mode: "off"` ends the protection and returns the final list. It stays on across navigations until it is switched off or the tab closes.

Not covered: WebSocket messages, and what the page keeps in its own cookies and storage.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `targetId` | `string` | No | `"active"` | — | Target ID from nova.tabs, or 'active'. The protection belongs to this tab until mode='off' or the tab closes; it survives navigations. |
| `mode` | `string` | Yes | — | `read_only`, `off`, `status` | read\_only = protect (again: replaces blockUrls, keeps the list of stopped requests). off = end it. status = read it. |
| `blockUrls` | `array` of `string` | No | — | ≤ 50 items | Only with mode='read\_only': addresses to stop for every method, as globs with '\*' and '?' and at least 4 literal characters, e.g. \['\*/logout\*', '\*action=delete\*'\]. |
| `maxBlocked` | `integer` | No | `100` | 1–500 | How many stopped requests to list, newest first. blockedTotal always counts all. |

Capability bundle: `page_read_debug` (load it with `nova.tools_bundle(bundle='page_read_debug')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova_tab_protect",
  "arguments": {
    "targetId": "tab-1",
    "mode": "read_only",
    "blockUrls": ["*/logout*"]
  }
}
```

### JSON-RPC Response
```json
{
  "structuredContent": {
    "ok": true,
    "status": "read_only",
    "targetId": "tab-1",
    "state": "active",
    "blockUrls": ["*/logout*"],
    "blockedTotal": 0,
    "blocked": [],
    "blockedOmitted": 0
  }
}
```
