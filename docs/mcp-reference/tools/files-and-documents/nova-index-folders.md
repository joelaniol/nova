# `nova.index_folders`

> **Lists the folders in the document index or suggests one to the user.**

* **User Guide:** [Document index](../../../user-guide/agents/document-index.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Upcoming in v1.0.0-alpha.26 - not in a published release yet.** The current setup does not have this tool.

`nova.index_folders` lists the approved and the suggested folders. With `action='propose'` an agent suggests one and says why. Nothing of it is read before the user approves it in Nova's explorer under **Index**; no tool can approve a folder.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `action` | `string` | No | `"list"` | `list`, `propose`, `leave_out` | 'list' shows the folders, 'propose' suggests one to the user, 'leave\_out' changes the folder names the index does not enter. |
| `add` | `array` of `string` | No | — | ≤ 50 items | For leave\_out: folder names to leave out, names only, no paths. Text already read from such folders leaves the index, so never a name the user's documents lie under. |
| `remove` | `array` of `string` | No | — | ≤ 50 items | For leave\_out: names to take off the list, so that such folders are read. |
| `path` | `string` | No | — | ≤ 1024 characters | For propose: full path of the folder. |
| `why` | `string` | No | — | ≤ 300 characters | For propose: what the folder is needed for, in the user's language; the user reads it. |
| `maxMbPerSecond` | `integer` | No | — | 0–1000 | For propose: load at most this many MB per second from the folder, for a NAS or network that fails under load. Set it here, because the first reading is the largest. Leave out for no limit. |

Capability bundle: `document_index` (load it with `nova.tools_bundle(bundle='document_index')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova_index_folders",
  "arguments": { "action": "propose", "path": "D:\\Tax 2026", "why": "Find the receipts for the tax return" }
}
```

### JSON-RPC Response

```json
{
  "structuredContent": {
    "ok": true,
    "status": "waits_for_the_user",
    "path": "D:\\Tax 2026"
  }
}
```

---

## 4. Good to Know

* Nova's own data, program folders and folders with keys are refused.
* `already_approved`: the folder is in the index already.
