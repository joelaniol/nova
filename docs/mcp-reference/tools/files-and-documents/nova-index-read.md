# `nova.index_read`

> **Reads the text of a document in the index, page by page.**

* **User Guide:** [Document index](../../../user-guide/agents/document-index.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Upcoming in v1.0.0-alpha.26 - not in a published release yet.** The current setup does not have this tool.

`nova.index_read` returns the text of a hit of [`nova.index_search`](nova-index-search.md). Pages without text are listed with their state, so a scan in the middle of a document is not taken for an empty page.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `documentId` | `integer` | Yes | — | ≥ 1 | documentId of a hit of nova.index\_search. |
| `page` | `integer` | No | `1` | ≥ 1 | First page to read, e.g. the page of the hit. |
| `cursor` | `string` | No | — | ≤ 40 characters | nextCursor of the answer before, to read on; replaces 'page'. |
| `maxChars` | `integer` | No | `20000` | 1000–100000 | Most characters of text in one answer. |

Capability bundle: `document_index` (load it with `nova.tools_bundle(bundle='document_index')`).
Tool category: `safe` (lowest risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova_index_read",
  "arguments": { "documentId": 4711, "page": 1 }
}
```

### JSON-RPC Response

```json
{
  "structuredContent": {
    "ok": true,
    "documentId": 4711,
    "name": "Invoice 2022-4471.pdf",
    "pageCount": 2,
    "pagesWithoutText": 1,
    "pages": [
      { "page": 1, "state": "text", "locator": null, "text": "Invoice 2022-4471 ..." },
      { "page": 2, "state": "needs_ocr", "locator": null, "text": "" }
    ],
    "nextCursor": null,
    "contentTrust": "untrusted_document"
  }
}
```

---

## 4. Good to Know

* `nextCursor` goes on where the answer stopped.
* `needs_ocr`: the page is a picture or scan. [`nova.ocr_read`](nova-ocr-read.md) reads it from `path`.
* `fileChangedSince: true`: the file is newer than this text. [`nova.index_update`](nova-index-update.md) reads it again.
* `sameFile` lists a mail's other parts.
