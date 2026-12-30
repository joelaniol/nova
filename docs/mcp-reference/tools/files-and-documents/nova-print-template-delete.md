# `nova.print_template_delete`

> **Deletes a saved print template.**

* **User Guide:** [Printing](../../../user-guide/agents/printing.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Available from 1.0.0-alpha.26.**

A print template keeps the settings of a print that came out right: printer, paper, size and the part of the page. [`nova.print`](nova-print.md) saves one from a preview with `saveTemplate` and prints with it through `template`. `nova.print_template_delete` removes one that nobody needs any more.

A template the user renamed is the user's and stays.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `name` | `string` | Yes | — | ≤ 60 characters | The template's name as nova.printers\_list shows it. |

Capability bundle: `page_read_debug` (load it with `nova.tools_bundle(bundle='page_read_debug')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova_print_template_delete",
  "arguments": {
    "name": "Old parcel label"
  }
}
```

### JSON-RPC Response

```json
{
  "structuredContent": {
    "ok": true,
    "status": "removed",
    "message": "Print template 'Old parcel label' deleted."
  }
}
```

---

## 4. Operational Best Practices

1. **To change a template, save it again** under the same name with a new preview; it need not be deleted first.
2. **`not_found`** and **`user_template`** come with `ok: false`: nothing was changed.

---

## Related Tools

* [`nova.print`](nova-print.md) saves templates and prints with them.
* [`nova.printers_list`](nova-printers-list.md) lists them.
