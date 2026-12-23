# `nova.notes_write`

Creates or replaces one of the user's notes.

---

## 1. Overview

> [!NOTE]
> **Upcoming in v1.0.0-alpha.23 - not in a published release yet.** The current setup does not have this tool.

`nova.notes_write` writes a note's whole text in Markdown and creates missing folders. The text before is kept as a version the user can restore in the explorer, and the user sees a mark on the note until they open it. `tags` replaces the note's tags; leaving it out keeps them, `[]` removes them. The answer says whether the note was `created`, whether anything `changed` (false when text and tags were already so) and whether a version was kept.

The user's Notes are Markdown files in folders that the user reads and edits in the Notes area of Nova's explorer. Agents may read, create and change them too. They are not operator notes (work tips Nova shows to agents) and not domain notes (facts about one website).

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `path` | `string` | Yes | — | — | Note path inside the Notes folder, folders separated by '/', e.g. 'card\_manager/Versand-Regeln'; '.md' is added when missing. No '..', no drive. |
| `content` | `string` | Yes | — | — | The note's whole new text in Markdown (at most 1,000,000 characters). |
| `tags` | `array` of `string` | No | — | — | The note's tags without '#', e.g. \['versand', 'preise'\]; at most 20. Omit to keep the current tags, \[\] removes them. |

Capability bundle: `system_tools` (load it with `nova.tools_bundle(bundle='system_tools')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Examples

### JSON-RPC Request
```json
{
  "name": "nova.notes_write",
  "arguments": {
    "path": "shop/Handover 23.12.",
    "content": "# Handover\n\nThree parcels are ready to ship.",
    "tags": ["handover"]
  }
}
```

### JSON-RPC Response
```json
{
  "structuredContent": {
    "ok": true,
    "path": "shop/Handover 23.12..md",
    "created": true,
    "changed": true,
    "tags": ["handover"],
    "versionKept": false
  }
}
```

---

## 4. Operational Best Practices

* **Write the whole text:** read the note first and send it complete; `content` replaces it.
* **Paths:** folders are separated by `/`; `..`, drives, Windows-reserved names and a dot at the end are refused with `-32602`.

---

## 5. Related Tools

* [`nova.notes_search`](nova-notes-search.md)
* [`nova.notes_read`](nova-notes-read.md)
* [`nova.notes_delete`](nova-notes-delete.md)
