# `nova.index_update`

> **Tells the document index that a document or folder is out of date.**

* **User Guide:** [Document index](../../../user-guide/agents/document-index.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Upcoming in v1.0.0-alpha.26 - not in a published release yet.** The current setup does not have this tool.

`nova.index_update` has one document read again, now or not before a time, or looks through a folder for new, changed and missing files. Use it when a file was not where the index said, or when its text is old.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `documentId` | `integer` | No | — | ≥ 1 | The document to read again. Exactly one of documentId, path and folder. |
| `path` | `string` | No | — | ≤ 1024 characters | Full path of the file to read again, also one the index does not know yet or one that is gone. |
| `folder` | `string` | No | — | ≤ 1024 characters | Approved folder (path or name) to look through now. |
| `why` | `string` | No | — | ≤ 300 characters | What was wrong, in a few words; the user sees it beside the planned reading. |
| `note` | `string` | No | — | ≤ 2000 characters | With documentId: what you saw in the original, with the words someone would search for, e.g. 'Rechnung Möbelhaus 20.11.2020, Kleiderschrank, 289,00 EUR; the 8 is a stain'. Only what is there, no guesses, never a password. |
| `page` | `integer` | No | — | ≥ 1 | With note: the page it is about. Leave out for the whole document, e.g. a file that cannot be opened. |
| `removeNote` | `integer` | No | — | ≥ 1 | With documentId: noteId of a note that is wrong; together with note it is replaced. |
| `scansNow` | `boolean` | No | — | — | Alone. true: read all waiting scans now, although the user is at the computer, which can slow it down; about ten seconds a page, so first look at scans.pagesWaiting in nova.index\_status. One document is faster with documentId. false: only in breaks again. |
| `notBefore` | `string` | No | — | ≤ 40 characters | For a document: earliest time, e.g. 2027-03-14T20:00 (local time). Leave out for now. |
| `maxMbPerSecond` | `integer` | No | — | 0–1000 | With folder: load at most this many MB per second from it, now and in later rounds, e.g. 5 for a NAS or network that fails under load. 0 ends the limit. Without it nothing changes; by default there is no limit. A lower limit of the user stays. |

Capability bundle: `document_index` (load it with `nova.tools_bundle(bundle='document_index')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova_index_update",
  "arguments": { "path": "D:\\Documents\\Invoice 2022-4471.pdf", "why": "The total is missing in the text" }
}
```

### JSON-RPC Response

```json
{
  "structuredContent": {
    "ok": true,
    "status": "reading_soon",
    "message": "Nova reads the file again next.",
    "next": "nova.index_status shows when it is done."
  }
}
```

---

## 4. Good to Know

* Exactly one of `documentId`, `path` and `folder`.
* `status`: `reading_soon`, `planned` (with `notBefore`) or `looking` (the folder is looked through first).
* Only files in approved folders; others are refused with `folder_not_approved`.
