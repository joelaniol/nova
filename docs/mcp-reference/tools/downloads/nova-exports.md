# `nova.exports`

> **Lists the finished files Nova and its agents made, or shows the user a file the agent made itself.**

* **User Guide:** [Downloads and exports](../../../user-guide/browser/downloads.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Available from 1.0.0-alpha.26.**

The user sees every finished file in Nova's panel **Downloads and exports**: PDFs, labels, spreadsheets, images, charts, clips, recordings and transcripts. Nova's own tools list what they write by themselves, also with a `savePath` outside the exports folder, so there is nothing to do for them.

* `action='list'` (the default) finds an earlier file again, also one another agent made: its path, who made it, when, and when it was printed last.
* `action='add'` lists a file you wrote with your own script or editor, so that the user need not look for it. Only `path` is needed. The file stays where it is.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `action` | `string` | No | `"list"` | `list`, `add` | list: finished files, newest first. add: show the user a file or folder you made. |
| `path` | `string` | No | — | — | For add: absolute path of the finished file or folder. It stays where it is. Outside Downloads and Exports the user must have allowed local files. |
| `isWorkingFile` | `boolean` | No | `false` | — | For add: a check picture or another step on the way, not the result. |
| `query` | `string` | No | — | — | For list: part of the file name or of the agent's name. |
| `includeWorkingFiles` | `boolean` | No | `false` | — | For list: also screenshots, raw answers and other steps on the way. |
| `limit` | `integer` | No | `20` | 1–100 | For list: how many files. |

Capability bundle: `app_shell_recovery` (load it with `nova.tools_bundle(bundle='app_shell_recovery')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova_exports",
  "arguments": {
    "action": "add",
    "path": "D:\\Work\\price-list.xlsx"
  }
}
```

### JSON-RPC Response

```json
{
  "structuredContent": {
    "ok": true,
    "status": "added",
    "file": {
      "path": "D:\\Work\\price-list.xlsx",
      "name": "price-list.xlsx",
      "madeBy": "agent (sales)",
      "ofThisSession": true,
      "tool": "nova.exports",
      "isWorkingFile": false,
      "isFolder": false,
      "bytes": 36120,
      "madeAt": "2026-12-31T09:12:00+01:00",
      "exists": true
    }
  }
}
```

---

## 4. Operational Best Practices

1. **List results, not steps.** A check picture or raw data gets `isWorkingFile=true`; the user sees it only on request.
2. **`exists=false`** in the list means that the file was moved or deleted since.
3. **`workingFilesLeftOut`** says how many working files the list left out; `includeWorkingFiles=true` shows them.
4. **`exports.not_found`** means that nothing lies at the path; nothing was listed.
5. Files a website sent are downloads: [`nova.downloads_list`](nova-downloads-list.md).

---

## Related Tools

* [`nova.downloads_list`](nova-downloads-list.md) lists what was downloaded from websites.
* [`nova.print_job`](../files-and-documents/nova-print-job.md) finds what agents printed before.
