# `nova.window_set_state`

> **Sets host application window state: minimize, maximize, restore, or bring to foreground.**

* **Core Feature Guide:** [Native Dialogs & UI Prompts](../../../core-features/native-dialogs-and-prompts/README.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

`nova.window_set_state` controls the OS window display state, allowing automated agents to maximize the browser, minimize it, or focus it.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `state` | `string` | Yes | — | `minimize`, `maximize`, `restore`, `foreground`, `restore_no_activate`, `minimize_no_activate` | Target state. 'minimize' uses normal OS minimize. 'foreground' restores if needed and brings the window to front. 'restore' un-minimizes and activates the window. 'restore\_no\_activate' un-minimizes to the previous size (maximized stays maximized) without activating it, so the person keeps typing where they are. 'minimize\_no\_activate' minimizes without activating another window. From the notification area Nova always comes to the front. |

Capability bundle: `app_shell_recovery` (load it with `nova.tools_bundle(bundle='app_shell_recovery')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova_window_set_state",
  "arguments": {
    "state": "maximize"
  }
}
```

### JSON-RPC Response
```json
{
  "content": [
    {
      "type": "text",
      "text": "Window state set to 'maximize'."
    }
  ],
  "structuredContent": {
    "ok": true,
    "status": "ok",
    "state": "maximize"
  }
}
```

---

## 4. Operational Best Practices

* **Bring to Foreground:** Use `state: "foreground"` when handing control over to human operators.
* **Maximized Workflows:** Ensure window is maximized during responsive layout testing.

---

## 5. Related Tools

* [`nova.window_get_bounds`](nova-window-get-bounds.md)
* [`nova.window_set_size`](nova-window-set-size.md)
