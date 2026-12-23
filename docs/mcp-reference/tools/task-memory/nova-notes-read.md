# `nova.notes_read`

Reads one of the user's notes.

---

## 1. Overview

> [!NOTE]
> **Upcoming in v1.0.0-alpha.23 - not in a published release yet.** The current setup does not have this tool.

`nova.notes_read` returns a note's text (without its tag head), its tags, its last change with the author and how many earlier versions Nova keeps. A path that does not exist answers `ok: false` with `reasonCode: notes.not_found`.

The user's Notes are Markdown files in folders that the user reads and edits in the Notes area of Nova's explorer. Agents may read, create and change them too. They are not operator notes (work tips Nova shows to agents) and not domain notes (facts about one website).

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `path` | `string` | Yes | — | — | Note path inside the Notes folder, folders separated by '/', e.g. 'card\_manager/Versand-Regeln'; '.md' is added when missing. No '..', no drive. |

Capability bundle: `system_tools` (load it with `nova.tools_bundle(bundle='system_tools')`).
Tool category: `safe` (lowest risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Examples

### JSON-RPC Request
```json
{
  "name": "nova.notes_read",
  "arguments": {
    "path": "shop/Shipping rules"
  }
}
```

### JSON-RPC Response
```json
{
  "structuredContent": {
    "ok": true,
    "path": "shop/Shipping rules.md",
    "title": "Shipping rules",
    "tags": ["versand"],
    "content": "# Shipping rules\n\nLetters up to 20 EUR, insured above.",
    "changedUtc": "2026-12-23T14:20:00.0000000Z",
    "author": { "name": "user", "isAgent": false },
    "versions": 3
  }
}
```

---

## 4. Operational Best Practices

* **Read before you write:** `nova.notes_write` replaces the whole text.

---

## 5. Related Tools

* [`nova.notes_search`](nova-notes-search.md)
* [`nova.notes_write`](nova-notes-write.md)
* [`nova.notes_delete`](nova-notes-delete.md)
