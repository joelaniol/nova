# `nova.notes_search`

Finds the user's notes by title, tag or text.

---

## 1. Overview

> [!NOTE]
> **Upcoming in v1.0.0-alpha.23 - not in a published release yet.** The current setup does not have this tool.

`nova.notes_search` returns the notes whose title, tags or text contain `query`, newest change first, each with a short snippet around the match and who changed it last. Without `query` it lists every note and every folder. `tag` and `folder` narrow the result; `hasMore` says when more than `limit` notes match.

The user's Notes are Markdown files in folders that the user reads and edits in the Notes area of Nova's explorer. Agents may read, create and change them too. They are not operator notes (work tips Nova shows to agents) and not domain notes (facts about one website).

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `query` | `string` | No | — | — | Words to find in title, tags ('#versand' or 'versand') or text, case-insensitive. Omit to list. |
| `tag` | `string` | No | — | — | Only notes with this tag (with or without '#'). |
| `folder` | `string` | No | — | — | Only notes inside this folder and its subfolders, e.g. 'card\_manager'. |
| `limit` | `integer` | No | `20` | 1–100 | Most notes to return (1-100, default 20); hasMore says when there are more. |

Capability bundle: `system_tools` (load it with `nova.tools_bundle(bundle='system_tools')`).
Tool category: `safe` (lowest risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Examples

### JSON-RPC Request
```json
{
  "name": "nova.notes_search",
  "arguments": {
    "query": "versand",
    "limit": 10
  }
}
```

### JSON-RPC Response
```json
{
  "structuredContent": {
    "ok": true,
    "total": 1,
    "hasMore": false,
    "notes": [
      {
        "path": "shop/Shipping rules.md",
        "title": "Shipping rules",
        "tags": ["versand"],
        "changedUtc": "2026-12-23T14:20:00.0000000Z",
        "author": { "name": "shop", "isAgent": true },
        "snippet": "#versand"
      }
    ]
  }
}
```

---

## 4. Operational Best Practices

* **Search before writing:** look for an existing note on the topic and extend it instead of creating a second one.
* **author null** means the note was last changed outside Nova, for example in an editor.

---

## 5. Related Tools

* [`nova.notes_read`](nova-notes-read.md)
* [`nova.notes_write`](nova-notes-write.md)
* [`nova.notes_delete`](nova-notes-delete.md)
