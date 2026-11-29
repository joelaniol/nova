# `nova.init_script_add`

> **Runs your JavaScript in a tab before the page's own code, in every new document on the origins you name.**

> **Upcoming in v1.0.0-alpha.21 - not in a published release yet.** The current setup does not have this tool.

* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

`nova.eval` runs once, in the document that is already open - too late for what a page sets up while it loads. `nova.init_script_add` registers a script that runs at the start of every new document of one tab, before the page's scripts: after each navigation and reload on the allowed origins, until it ends.

Typical uses:

* Wrap `WebSocket` or `fetch` before the app opens its connection, to record the arguments.
* Read an object the app builds once at start-up.
* Replace a browser API before the app reads it.

Rules that keep it contained:

| Rule | Effect |
| :--- | :--- |
| Exact origins | Runs only on the http(s) origins listed in `origins` (default: the origin of the page open now). No paths, wildcards or implied subdomains. |
| Top frame only | Not in iframes, pop-ups or workers. |
| Complete script | The text must parse as a complete script on its own, otherwise the call is refused. |
| One owner | The scripts of a tab belong to one agent session. Another session can list only their count. |
| Ends on its own | With the agent session, when the tab closes, when remote control is switched off and when Nova exits. `nova.init_script_clear` ends it at once. |

The document open when you add the script is not touched: reload or navigate afterwards. When the tab leaves the allowed origins the script pauses (`registrationState: "suspended"`) and resumes on return; the first document back starts while it is being registered again, may or may not run it, and is counted in `missedDocuments`.

The script runs in the page's own JavaScript world. Store what it collects on `window` and read it with `nova.eval(worldMode='main')`.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `targetId` | `string` | Yes | — | — | Tab ID from nova.tabs. Required: the script belongs to exactly this tab. |
| `source` | `string` | No | — | — | The code, at most 64 KB. It must parse as a complete script on its own; it runs as the body of a function, so top-level var/let/const stay local - put what should survive on window. Pass this or scriptPath. |
| `scriptPath` | `string` | No | — | — | Instead of source: absolute path to a local .js file, read once now (later edits of the file change nothing). Needs the user's 'Allow local files' setting. |
| `origins` | `array` of `string` | No | — | — | Where the script may run: exact http(s) origins, no paths, no wildcards, no subdomains implied (at most 10). Default: the origin of the page open in the tab now. |
| `label` | `string` | No | — | — | Short name shown in lists and in Nova's indicator, e.g. 'ws-recorder'. |
| `agentId` | `string` | No | — | — | Optional agent identity for claim authorization at the MCP entry point. Defaults to 'default'. |

The tool also accepts the optional `_meta` object for call metadata, such as `_meta.intent` (a short reason for the call).

Capability bundle: `page_read_debug` (load it with `nova.tools_bundle(bundle='page_read_debug')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova.init_script_add",
  "arguments": {
    "targetId": "tab-1",
    "source": "const Native = window.WebSocket; window.__wsUrls = []; window.WebSocket = function (url, protocols) { window.__wsUrls.push(String(url)); return new Native(url, protocols); }; window.WebSocket.prototype = Native.prototype;",
    "origins": ["https://app.example.com"],
    "label": "ws-recorder"
  }
}
```

### JSON-RPC Response
```json
{
  "content": [
    {
      "type": "text",
      "text": "Init script is_1 is registered on tab-1. It runs before the page's code in the next document on https://app.example.com (reload or navigate); the document open now is not touched."
    }
  ],
  "structuredContent": {
    "ok": true,
    "status": "ok",
    "targetId": "tab-1",
    "scriptId": "is_1",
    "sourceHash": "sha256:5c1e...",
    "sourceBytes": 236,
    "origins": ["https://app.example.com"],
    "frames": "top",
    "registrationState": "registered",
    "appliesFrom": "next_eligible_document",
    "currentDocumentAffected": false,
    "readResultsWith": "nova.eval(worldMode='main') reading what the script stored on window",
    "guardrails": {
      "endsWithAgentSession": true,
      "endsOnTabClose": true,
      "endsOnAppExit": true,
      "notInPopupsOrWorkers": true,
      "emergencyStop": "nova.init_script_clear"
    }
  }
}
```

Refusals come back with `ok: false` and a `reasonCode`: `init_script.tab_owned_by_other_session`, `init_script.limit_reached` (at most 8 scripts per tab), `init_script.register_failed`. `scriptPath` without the user's "Allow local files" setting answers `init_script.local_files_off`.

---

## 4. Operational Best Practices

* **Only watching traffic?** No hook is needed: `nova.session_record_start` before navigating records requests, responses and WebSocket frames from the first byte.
* **Reload after adding** and check `nova.init_script_list` for `missedDocuments` when the tab moved between origins.
* **Clear when done** with `nova.init_script_clear`, then reload for a clean page.

---

## 5. Related Tools

* [`nova.init_script_list`](nova-init-script-list.md)
* [`nova.init_script_clear`](nova-init-script-clear.md)
* [`nova.eval`](nova-eval.md)
* [`nova.wait_for_eval`](nova-wait-for-eval.md)
