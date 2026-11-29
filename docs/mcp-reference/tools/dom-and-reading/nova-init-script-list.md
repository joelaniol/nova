# `nova.init_script_list`

> **Lists your init scripts on a tab and whether each one is active.**

> **Upcoming in v1.0.0-alpha.21 - not in a published release yet.** The current setup does not have this tool.

* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

`nova.init_script_list` shows the scripts your agent session added with [`nova.init_script_add`](nova-init-script-add.md):

| `registrationState` | Meaning |
| :--- | :--- |
| `registered` | Runs in the next document on its origins. |
| `suspended` | The tab is on another origin; the script resumes when the tab returns. |
| `registering` | Nova is registering it right now. |
| `failed` | It could not be registered; `lastError` says why. |

`missedDocuments` counts documents on an allowed origin that started while the script was being registered again; each of them may or may not have run it. `currentDocumentInstrumented` says whether the document open now ran one of the tab's scripts: `true`, `false`, or `null` for such a document - check what your script stored, or reload. Scripts of another agent session are only counted (`otherSessionCount`); then `currentDocumentInstrumented` is `null`.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `targetId` | `string` | Yes | — | — | Tab ID from nova.tabs. Required: the script belongs to exactly this tab. |
| `agentId` | `string` | No | — | — | Optional agent identity for claim authorization at the MCP entry point. Defaults to 'default'. |

The tool also accepts the optional `_meta` object for call metadata, such as `_meta.intent` (a short reason for the call).

Capability bundle: `page_read_debug` (load it with `nova.tools_bundle(bundle='page_read_debug')`).
Tool category: `safe` (lowest risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova.init_script_list",
  "arguments": {
    "targetId": "tab-1"
  }
}
```

### JSON-RPC Response
```json
{
  "content": [
    {
      "type": "text",
      "text": "1 init script(s) on this tab."
    }
  ],
  "structuredContent": {
    "ok": true,
    "targetId": "tab-1",
    "count": 1,
    "otherSessionCount": 0,
    "scripts": [
      {
        "scriptId": "is_1",
        "label": "ws-recorder",
        "sourceHash": "sha256:5c1e...",
        "sourceBytes": 236,
        "origins": ["https://app.example.com"],
        "registrationState": "registered",
        "lastError": null,
        "missedDocuments": 0,
        "createdUtc": "2026-11-27T10:15:00.0000000+00:00"
      }
    ],
    "currentDocumentInstrumented": true,
    "message": "1 init script(s) on this tab."
  }
}
```

---

## 4. Related Tools

* [`nova.init_script_add`](nova-init-script-add.md)
* [`nova.init_script_clear`](nova-init-script-clear.md)
