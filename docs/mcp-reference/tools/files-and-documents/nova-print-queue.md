# `nova.print_queue`

> **Shows everything that waits at the printers and what blocks it, and clears it.**

* **User Guide:** [Printing](../../../user-guide/agents/printing.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Available from 1.0.0-alpha.26.**

`nova.print_queue` lists the waiting jobs of one printer or of all of them, with state, size and waiting time. `heldUpBy` says what blocks the queue. The other actions cancel, pause, resume or restart several jobs at once, pause a whole printer, or restart Windows' print service.

Jobs that agents printed (`ofAgent`) can be changed without a question. For jobs of the user or of other programs, and for a whole printer, Nova asks the user once for all of them together. The agent never sees what these documents are called.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `printer` | `string` | No | — | ≤ 256 characters | The printer's name from nova.printers\_list, or a part of it that only one printer has. Needed for every action but list and restart\_service. |
| `action` | `string` | No | `"list"` | `list`, `cancel`, `pause`, `resume`, `restart`, `pause_printer`, `resume_printer`, `restart_service`, `open_window` | Queue action: list, cancel/pause/resume/restart jobs, pause\_printer/resume\_printer, restart\_service (spooler), or open\_window. |
| `jobs` | `array` of `integer` | No | — | 1–200 items | The jobId numbers from action='list'. |
| `which` | `string` | No | — | `mine`, `all` | Instead of jobs. mine: what this session printed. all: everything at this printer, also jobs of the user and of other programs. |
| `window` | `string` | No | `"queue"` | `queue`, `settings`, `properties` | For action='open\_window'. queue: the waiting jobs. settings: paper, quality and colour for this user. properties: port, driver, sharing. |

Capability bundle: `page_read_debug` (load it with `nova.tools_bundle(bundle='page_read_debug')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova_print_queue",
  "arguments": {
    "printer": "Label printer"
  }
}
```

### JSON-RPC Response

```json
{
  "structuredContent": {
    "ok": true,
    "queues": [
      {
        "printer": "Label printer",
        "needsPerson": [],
        "heldUpBy": "Job 12 is paused. action='resume' lets it go on.",
        "jobCount": 1,
        "jobsOfAgents": 1,
        "jobs": [
          { "jobId": 12, "state": "queued", "flags": ["paused"], "ofAgent": true, "printId": "print_4f1c09ab", "title": "label.pdf", "waitingMinutes": 14 }
        ]
      }
    ]
  }
}
```

---

## 4. Operational Best Practices

1. **Look first.** `action='list'` shows whether the printer needs a person. Deleting jobs does not put paper in.
2. **Name the jobs.** Use `jobs=[...]` or `which='mine'`. `which='all'` also takes the user's own documents.
3. **`restart` prints again from the first page.** Pages that already came out come out twice.
4. **`restart_service` is the last step**, for a job in `stillDeleting` that does not go away. The user has to agree in Nova and in Windows.

---

## Related Tools

* [`nova.print_job`](nova-print-job.md) follows one print and finds earlier ones.
* [`nova.printers_list`](nova-printers-list.md) names the printers and shows whether they answer.
