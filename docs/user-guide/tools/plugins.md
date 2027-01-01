# Agent-Authored Plugins

> [!WARNING]
> **Unavailable during the public alpha.** The plugin subsystem is currently disabled in Nova AI Workspace and cannot be activated via settings. This guide summarizes the plugin tools for technical reference and developer preview. See [Alpha status and limitations](../../../ALPHA.md).

---

## 1. What It Is

Agent-Authored Plugins (AAP) let AI agents write, test, and run JavaScript browser extensions inside an isolated **Jint JavaScript engine** in Nova's host process, with explicit user permission gates and reversible page mutations.

---

## 2. Plugin Lifecycle & Management (`nova.plugin_*`)

* **Authoring & Updating:** [`nova.plugin_create`](../../mcp-reference/tools/plugins/nova-plugin-create.md) installs a plugin from a manifest and source code; [`nova.plugin_update`](../../mcp-reference/tools/plugins/nova-plugin-update.md) updates code or manifest; [`nova.plugin_rollback`](../../mcp-reference/tools/plugins/nova-plugin-rollback.md) restores an earlier version from history; [`nova.plugin_uninstall`](../../mcp-reference/tools/plugins/nova-plugin-uninstall.md) removes a plugin.
* **Activation & Permissions:** [`nova.plugin_enable`](../../mcp-reference/tools/plugins/nova-plugin-enable.md), [`nova.plugin_disable`](../../mcp-reference/tools/plugins/nova-plugin-disable.md), [`nova.plugin_grant_active_tab`](../../mcp-reference/tools/plugins/nova-plugin-grant-active-tab.md), and [`nova.plugin_request_permission`](../../mcp-reference/tools/plugins/nova-plugin-request-permission.md) control runtime activation and review-gated permissions.
* **Testing, Inspection & Logs:** [`nova.plugin_test`](../../mcp-reference/tools/plugins/nova-plugin-test.md) runs a script in the plugin's Jint runtime; [`nova.plugin_list`](../../mcp-reference/tools/plugins/nova-plugin-list.md), [`nova.plugin_inspect`](../../mcp-reference/tools/plugins/nova-plugin-inspect.md), [`nova.plugin_get_code`](../../mcp-reference/tools/plugins/nova-plugin-get-code.md), [`nova.plugin_get_version_code`](../../mcp-reference/tools/plugins/nova-plugin-get-version-code.md), [`nova.plugin_logs`](../../mcp-reference/tools/plugins/nova-plugin-logs.md), and [`nova.plugin_security_log`](../../mcp-reference/tools/plugins/nova-plugin-security-log.md) inspect state, code, errors, and policy violations.
* **Page Cleanup, Storage & Packaging:** [`nova.plugin_css_reset`](../../mcp-reference/tools/plugins/nova-plugin-css-reset.md) and [`nova.plugin_inject_reset`](../../mcp-reference/tools/plugins/nova-plugin-inject-reset.md) remove injected styles and overlays; [`nova.plugin_managed_storage_get`](../../mcp-reference/tools/plugins/nova-plugin-managed-storage-get.md) and [`nova.plugin_managed_storage_update`](../../mcp-reference/tools/plugins/nova-plugin-managed-storage-update.md) manage host-controlled storage; [`nova.plugin_export`](../../mcp-reference/tools/plugins/nova-plugin-export.md) and [`nova.plugin_import`](../../mcp-reference/tools/plugins/nova-plugin-import.md) package or import `.novaplugin` ZIP bundles; [`nova.plugin_icons_list`](../../mcp-reference/tools/plugins/nova-plugin-icons-list.md) lists available UI icons.

---

## 3. Related Documentation

* **[Agent-Authored Plugins Architecture](../../core-features/plugins/README.md)** — Deep dive into the Jint sandbox, manifest permissions, and Shadow DOM overlays.
* **[Plugins Tool Reference](../../mcp-reference/tools/plugins/README.md)** — Full parameter schemas for all 22 tools.
* **[Tools Overview](README.md)** — Master hub for all built-in workspace tools.
