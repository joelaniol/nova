# `nova.init_script_clear`

> **Removes your init scripts from a tab, so no new document runs them.**

> **Upcoming in v1.0.0-alpha.21 - not in a published release yet.** The current setup does not have this tool.

* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

`nova.init_script_clear` removes all of your scripts on a tab, or one by `scriptId`. It takes effect for the next document. The document open now already ran the scripts, so their hooks can still be active there: the answer then says `currentDocument: "potentially_modified"` and `requiresReload: true`. Reload the tab for a clean page.

It is the emergency stop for [`nova.init_script_add`](nova-init-script-add.md) and never waits for a confirmation. Nothing to remove answers `ok: false` with `init_script.nothing_active` or `init_script.not_found`; scripts of another agent session answer `init_script.tab_owned_by_other_session`.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `targetId` | `string` | Yes | — | — | Tab ID from nova.tabs. Required: the script belongs to exactly this tab. |
| `scriptId` | `string` | No | — | — | Remove only this script (from nova.init_script_add or _list). Omit to remove all of yours on the tab. |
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
  "name": "nova.init_script_clear",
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
      "text": "Removed 1 init script(s); no new document runs them. The document open now already ran them and may still carry their hooks - reload the tab for a clean page."
    }
  ],
  "structuredContent": {
    "ok": true,
    "status": "ok",
    "targetId": "tab-1",
    "removedCount": 1,
    "removed": [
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
    "registration": "removed",
    "currentDocument": "potentially_modified",
    "requiresReload": true
  }
}
```

---

## 4. Related Tools

* [`nova.init_script_add`](nova-init-script-add.md)
* [`nova.init_script_list`](nova-init-script-list.md)
* [`nova.reload`](../browser-automation/nova-reload.md)
