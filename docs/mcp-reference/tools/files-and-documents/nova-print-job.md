# `nova.print_job`

> **Tells how a print is doing, waits for its end, or withdraws it.**

* **User Guide:** [Printing](../../../user-guide/agents/printing.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Available from 1.0.0-alpha.26.**

`nova.print_job` looks at a print that [`nova.print`](nova-print.md) started. With `waitSeconds` the call waits until the printer has taken the whole job. `action='cancel'` takes the job out of the queue; what the printer already has may still come out.

Without `printId` it lists the prints of all agents since Nova was started. What the user or another program prints is neither listed nor cancelled.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `printId` | `string` | No | — | ≤ 64 characters | The printId from nova.print. Leave out to list the prints of this session. |
| `action` | `string` | No | `"status"` | `status`, `cancel` | — |
| `waitSeconds` | `integer` | No | `0` | 0–25 | How long this call waits for the job to end. |

Capability bundle: `page_read_debug` (load it with `nova.tools_bundle(bundle='page_read_debug')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova_print_job",
  "arguments": {
    "printId": "print_4f1c09ab",
    "waitSeconds": 25
  }
}
```

### JSON-RPC Response

```json
{
  "structuredContent": {
    "ok": true,
    "status": "sent",
    "printId": "print_4f1c09ab",
    "printer": "Label printer",
    "title": "label.pdf",
    "sheets": 1,
    "warnings": []
  }
}
```

---

## 4. Operational Best Practices

1. **`waiting` needs a person.** Tell the user what the warning says instead of printing again.
2. **`already_printed`** answers a cancel that came too late: the printer has the whole job.

---

## Related Tools

* [`nova.print`](nova-print.md) prints a tab, a PDF or an image.
* [`nova.printers_list`](nova-printers-list.md) names the printers and shows whether they answer.
