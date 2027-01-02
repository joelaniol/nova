# `nova.index_search`

> **Finds the user's documents by words in them, in the folders the user approved.**

* **User Guide:** [Document index](../../../user-guide/agents/document-index.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Upcoming in v1.0.0-alpha.26 - not in a published release yet.** The current setup does not have this tool.

`nova.index_search` looks for words in the text and the names of all files in the approved folders, without opening them: PDF, Word, Excel, PowerPoint, HTML, EPUB, text, CSV and saved mails with their attachments.

Every word must be in the document, on any page. Words in quotes must follow each other. Whole words come first; longer words that contain one follow when there is room for them (`match: "part_of_a_word"`).

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `query` | `string` | Yes | — | 1–500 characters | The words to look for, e.g. 'Rechnung Schrank 2022' or '"fristlose Kündigung" Mietvertrag'. |
| `folder` | `string` | No | — | ≤ 1024 characters | Only in this approved folder: its path or its name (nova.index\_folders). Leave out to search all. |
| `extension` | `string` | No | — | ≤ 16 characters | Only files of this kind, e.g. 'pdf' or 'eml'. |
| `modifiedFrom` | `string` | No | — | ≤ 10 characters | Only files last changed on or after this day, yyyy-MM-dd. This is the file's date, not a date in its text. |
| `modifiedTo` | `string` | No | — | ≤ 10 characters | Only files last changed on or before this day, yyyy-MM-dd. |
| `maxEntries` | `integer` | No | `20` | 1–100 | Most hits to return. 'total' counts all of them. |

Capability bundle: `document_index` (load it with `nova.tools_bundle(bundle='document_index')`).
Tool category: `safe` (lowest risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova_index_search",
  "arguments": { "query": "invoice wardrobe 2022" }
}
```

### JSON-RPC Response

```json
{
  "structuredContent": {
    "ok": true,
    "query": "invoice wardrobe 2022",
    "total": 1,
    "hasMore": false,
    "hits": [
      { "documentId": 4711, "name": "Invoice 2022-4471.pdf", "path": "D:\\Documents\\Furniture\\Invoice 2022-4471.pdf", "page": 1, "excerpt": "Wardrobe, white, 3 doors", "match": "whole_words", "fileChangedSince": false }
    ],
    "coverage": { "files": 4812, "notReadYet": 0, "unreadable": 31, "pagesWithoutText": 64, "pagesFailed": 0, "foldersUnreachable": 0, "foldersNotFullySeen": 0 },
    "coverageComplete": false,
    "contentTrust": "untrusted_document"
  }
}
```

---

## 4. Good to Know

* `coverage` says what could not be searched. With `coverageComplete: false` an empty answer does not mean that the document does not exist.
* `missingSince` marks a file that is gone; its text stays for 30 days.
* Without an approved folder the answer is `no_folder_approved`.
* Read on with [`nova.index_read`](nova-index-read.md).
