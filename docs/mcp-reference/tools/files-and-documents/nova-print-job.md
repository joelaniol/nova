# `nova.print_job`

> **Tells how a print is doing, waits for its end, withdraws it, or finds earlier prints.**

* **User Guide:** [Printing](../../../user-guide/agents/printing.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Available from 1.0.0-alpha.26.**

`nova.print_job` looks at a print that [`nova.print`](nova-print.md) started. With `waitSeconds` the call waits until the printer has taken the whole job. `action='cancel'` takes the job out of the queue; what the printer already has may still come out.

Without `printId` it lists what agents printed, newest first, also in other sessions and before a restart of Nova. `search` finds a print by its title, file name, printer or agent, or by the beginning of the file's SHA-256 checksum. What the user or another program prints is not listed; [`nova.print_queue`](nova-print-queue.md) shows everything that waits at a printer.

When an agent leaves a job in the queue, its waiter ends with `reason: "print_done"` once the job is through or was withdrawn. The agent need not look again and again.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `printId` | `string` | No | — | ≤ 64 characters | The printId from nova.print. Leave out to list what agents printed. |
| `action` | `string` | No | `"status"` | `status`, `cancel` | status: check the job's state (or list history when printId is omitted). cancel: withdraw the job from the queue. |
| `waitSeconds` | `integer` | No | `0` | 0–25 | How long this call waits for the job to end. |
| `search` | `string` | No | — | ≤ 200 characters | Without printId: only prints with this in the title, file name, printer or agent, or whose file's SHA-256 begins with it (at least 8 characters). |
| `printer` | `string` | No | — | ≤ 256 characters | Without printId: only this printer, by its name or a part of it. |
| `days` | `integer` | No | — | 1–3650 | Without printId: not older than so many days. Default: everything that is kept. |
| `limit` | `integer` | No | `30` | 1–200 | Without printId: maximum number of print history entries to return. |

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
2. **`left_queue`** means that the job left the queue while Nova was closed. It was printed or withdrawn: ask the user before you print it again.
3. **`already_printed`** answers a cancel that came too late: the printer has the whole job.

---

## Related Tools

* [`nova.print`](nova-print.md) prints a tab, a PDF or an image.
* [`nova.print_queue`](nova-print-queue.md) shows and clears the whole queue of a printer.
* [`nova.printers_list`](nova-printers-list.md) names the printers and shows whether they answer.
