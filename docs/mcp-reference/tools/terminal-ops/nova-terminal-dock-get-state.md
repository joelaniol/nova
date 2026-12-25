# `nova.terminal_dock_get_state`

Reads the presentation state of the visible terminal dock in the Nova application shell.

---

## 1. Overview

`nova.terminal_dock_get_state` inspects the visual state of the interactive terminal dock inside the Nova desktop window. This is purely UI chrome inspection and does not alter or inspect terminal content.

From 1.0.0-alpha.23 (not published yet), `place` says where the terminal is: `floating` over the page, or `explorer` while the `nova://explorer` tab is in front and the terminal is docked at its bottom. Each place keeps its own state.

* **Architecture Guide:** [Terminal Workspaces & ConPTY Integration](../../../core-features/terminal-workspaces/README.md)

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
This tool takes no parameters.

Capability bundle: `app_shell_recovery` (load it with `nova.tools_bundle(bundle='app_shell_recovery')`).
Tool category: `safe` (lowest risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Examples

### JSON-RPC Request
```json
{
  "name": "nova.terminal_dock_get_state",
  "arguments": {}
}
```

### JSON-RPC Response
```json
{
  "content": [
    {
      "type": "text",
      "text": "Terminal dock state: expanded (place=floating, enabled=True, agentControlAllowed=True)."
    }
  ],
  "structuredContent": {
    "ok": true,
    "state": "expanded",
    "enabled": true,
    "visible": true,
    "collapsed": false,
    "sessionCount": 1,
    "hasActiveSession": true,
    "place": "floating",
    "agentControlAllowed": true,
    "sessionsPreservedByHidden": true
  }
}
```

---

## 4. Operational Best Practices

* **Visual Clearance:** Before taking full-window app screenshots, inspect dock state to know if terminal output is currently occupying bottom viewport space.

---

## Related Tools

* [`nova.terminal_dock_set_state`](nova-terminal-dock-set-state.md) - Expand, collapse, or hide dock.
* [Headless Terminal Workspaces Category](README.md)
* [MCP Tool Catalog](../../tool-catalog.md)
