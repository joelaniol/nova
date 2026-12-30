# `nova.printer_note`

> **Saves what was found out about a printer, for every later agent and the user.**

* **User Guide:** [Printing](../../../user-guide/agents/printing.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Available from 1.0.0-alpha.26.**

`nova.printer_note` keeps a short note about one printer: which label roll is loaded, which settings came out right, what an error meant and what helped. The same `key` replaces the note, `remove=true` deletes it.

The notes come back by themselves with [`nova.printers_list`](nova-printers-list.md) and with a preview on that printer, also after it was plugged into another USB socket and Windows gave it a new name. The user reads and changes them in Nova's explorer under **Printing**.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `printer` | `string` | Yes | — | ≤ 256 characters | The printer's name from nova.printers\_list, or a part of it that only one printer has. |
| `key` | `string` | Yes | — | ≤ 60 characters | A short title, e.g. 'loaded roll' or 'red light blinks'. |
| `text` | `string` | No | — | ≤ 2000 characters | The whole note, with the date where it matters ('62 x 100 mm die-cut labels loaded, seen 2026-12-30'). Leave out with remove=true. |
| `remove` | `boolean` | No | `false` | — | Delete the note with this key. |

Capability bundle: `page_read_debug` (load it with `nova.tools_bundle(bundle='page_read_debug')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova_printer_note",
  "arguments": {
    "printer": "Label printer",
    "key": "loaded roll",
    "text": "62 x 100 mm die-cut labels, seen 2026-12-30"
  }
}
```

### JSON-RPC Response

```json
{
  "structuredContent": {
    "ok": true,
    "status": "saved",
    "printer": "Label printer",
    "note": {
      "key": "loaded roll",
      "text": "62 x 100 mm die-cut labels, seen 2026-12-30",
      "by": "agent (shipping)"
    }
  }
}
```

---

## 4. Operational Best Practices

1. **Write the date where it matters.** A roll gets changed.
2. **A note is no permission.** Who may print is decided in Nova's settings.
3. **`user_note`** means that the user wrote or changed the note: write yours under another key.
4. **Settings belong into a template:** `nova.print(preview=true, saveTemplate='...')`.

---

## Related Tools

* [`nova.printers_list`](nova-printers-list.md) shows the notes and templates of every printer.
* [`nova.print`](nova-print.md) prints a tab, a PDF or an image, also with a template.
