# `nova.index_status`

> **Shows what the document index is doing, the state of each folder and what cannot be searched.**

* **User Guide:** [Document index](../../../user-guide/agents/document-index.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Upcoming in v1.0.0-alpha.26 - not in a published release yet.** The current setup does not have this tool.

`nova.index_status` shows what runs right now (progress, last file, share of the processor), the approved folders with their last look, what is planned and what is left out. `gaps=true` also lists the documents without searchable text, by reason.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `folder` | `string` | No | — | ≤ 1024 characters | Only this approved folder: its path or its name. |
| `gaps` | `boolean` | No | `false` | — | true also lists documents and pages without reliable text, the first ones for each reason. |
| `reason` | `string` | No | — | ≤ 60 characters | Only this reasonCode of the gaps, and up to 200 of its documents instead of 20. |

Capability bundle: `document_index` (load it with `nova.tools_bundle(bundle='document_index')`).
Tool category: `safe` (lowest risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova_index_status",
  "arguments": { "gaps": true }
}
```

### JSON-RPC Response

```json
{
  "structuredContent": {
    "ok": true,
    "status": "reading",
    "running": { "folder": "D:\\Mail", "activity": "reading", "done": 640, "total": 2300, "lastFile": "D:\\Mail\\Order.eml", "cpuPercent": 6.2 },
    "folders": [
      { "path": "D:\\Mail", "state": "ok", "paused": false, "everyHours": 6, "planned": [] }
    ],
    "gaps": [
      { "reasonCode": "password", "documents": 12, "first": [] }
    ]
  }
}
```

---

## 4. Good to Know

* `state`: `never`, `ok`, `partial`, `offline` or `denied`.
* `leftOut` counts files of other kinds, files that are only in the cloud, and files with keys.
