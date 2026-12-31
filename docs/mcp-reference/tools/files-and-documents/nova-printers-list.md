# `nova.printers_list`

> **Lists the printers installed in Windows, whether each one answers, and whether it prints for agents without a question.**

* **User Guide:** [Printing](../../../user-guide/agents/printing.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Available from 1.0.0-alpha.26.**

`nova.printers_list` names every printer set up in Windows, of any maker. With `printer` it returns the details of one: its papers and labels with their sizes, the paper or roll that is loaded if the printer reports it (`loadedPaper`), resolution, colour, printing on both sides, and its queue.

`connection.state` comes from the printer itself, because Windows sometimes shows a printer as ready although its USB socket hangs:

| `connection.state` | Meaning |
| :--- | :--- |
| `answers` | The printer has just answered. |
| `silent` | Windows takes it for connected, but it does not react. For USB, another socket usually helps. |
| `absent` | It is switched off or not plugged in. |
| `unknown` | This kind of connection cannot be asked, for example a printer shared by another computer. |

`sameDeviceAs` names a second entry of the same printer. Windows adds such a copy when a printer is plugged into another socket.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `printer` | `string` | No | — | ≤ 256 characters | The name of one printer, or a part of it that only one printer has: details of this one. Leave out to list all. |

Capability bundle: `page_read_debug` (load it with `nova.tools_bundle(bundle='page_read_debug')`).
Tool category: `safe` (lowest risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova_printers_list",
  "arguments": {}
}
```

### JSON-RPC Response

```json
{
  "structuredContent": {
    "ok": true,
    "printers": [
      {
        "name": "Label printer",
        "usable": true,
        "windowsDefault": false,
        "states": [],
        "jobsInQueue": 0,
        "connection": {
          "kind": "usb",
          "state": "answers",
          "connectedSince": "2026-12-29T12:14:00+01:00"
        },
        "access": "allow"
      }
    ],
    "sheetsPerHourWithoutAsking": 30
  }
}
```

---

## 4. Operational Best Practices

1. **Entries with `usable: false` do not print on paper.** `note` says what they do instead.
2. **`access` tells whether the user is asked:** `ask`, `allow`, `allow_session` or `deny`.
3. **`loadedPaper` is `null` when the printer does not say what is loaded.** Ask the user when it matters. `paperSetInWindows` is only the setting.

---

## Related Tools

* [`nova.print`](nova-print.md) prints a tab, a PDF or an image.
* [`nova.print_job`](nova-print-job.md) waits for the end of a print or withdraws it.
