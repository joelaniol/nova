# `nova.notes_delete`

Moves one of the user's notes, or a folder, into the notes trash.

---

## 1. Overview

> [!NOTE]
> **Upcoming in v1.0.0-alpha.23 - not in a published release yet.** The current setup does not have this tool.

`nova.notes_delete` moves a note, or with `folder: true` a folder and everything in it, into Nova's notes trash. Nothing is erased; the user can take it back from there. A path that does not exist answers `ok: false` with `reasonCode: notes.not_found`.

The user's Notes are Markdown files in folders that the user reads and edits in the Notes area of Nova's explorer. Agents may read, create and change them too. They are not operator notes (work tips Nova shows to agents) and not domain notes (facts about one website).

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `path` | `string` | Yes | — | — | Note path inside the Notes folder, folders separated by '/', e.g. 'card\_manager/Versand-Regeln'; '.md' is added when missing. No '..', no drive. With folder=true the folder's path. |
| `folder` | `boolean` | No | `false` | — | true: path names a folder, which goes to the trash with all its notes. |

Capability bundle: `system_tools` (load it with `nova.tools_bundle(bundle='system_tools')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Examples

### JSON-RPC Request
```json
{
  "name": "nova.notes_delete",
  "arguments": {
    "path": "shop/Handover 23.12."
  }
}
```

### JSON-RPC Response
```json
{
  "structuredContent": {
    "ok": true,
    "path": "shop/Handover 23.12..md",
    "deleted": true,
    "movedToTrash": true
  }
}
```

---

## 4. Operational Best Practices

* **Delete only what the user wants gone:** prefer updating an outdated note with `nova.notes_write`.

---

## 5. Related Tools

* [`nova.notes_search`](nova-notes-search.md)
* [`nova.notes_read`](nova-notes-read.md)
* [`nova.notes_write`](nova-notes-write.md)
