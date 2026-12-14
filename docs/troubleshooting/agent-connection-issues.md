# Agent & MCP Connection Issues

This guide resolves common connection, discovery, and handshake failures across **Anthropic Claude**, **Antigravity**, **OpenAI Codex**, and custom MCP clients.

---

## Start with your AI program

Check its MCP connection list. In clients that offer **`/mcp`**, use that command; otherwise open the client's connection or tools view. **Nova should be listed as connected.**

After saving a connection in Nova, restart agent sessions and shells that were already open. They may still be using the previous configuration even when Nova's wizard shows a saved entry. Quit Claude Desktop completely, including its tray icon, before reopening it.

**If the agent reaches for `curl` to work with Nova, check the MCP connection first.** From practical experience, this is an indicator that something may be wrong with the connection or that the current session has not loaded it. A manual request to Nova's endpoint is not a check that the agent's registered MCP tools are working. Reopen the connection wizard, check the program's entry, restart its existing sessions, then ask it to use Nova's MCP tools.

If Nova is connected but the agent still chooses the wrong way to work, use [Agent behavior](agent-behavior.md). The technical checks below help when the connection itself fails.

---

## 1. The Agent Cannot Reach Nova

### Symptoms
* The AI program lists Nova as failed or disconnected, or shows no Nova tools at all.
* The agent says it has no browser tools, or its Nova calls time out.

### How the connection works
Your AI program starts Nova's stdio bridge, `NovaAIWorkspace.McpProxy.exe`. The bridge reads Nova's current address and access token from Nova's profile folder and forwards every request to Nova's local server (`http://127.0.0.1:27183/mcp` by default). If Nova is not running, the bridge starts it and waits up to 90 seconds for it to become ready.

Nova's profile folder is `%LOCALAPPDATA%\nova-cognitive\Nova`; installations from before the product rename use `%LOCALAPPDATA%\nova-cognitive\Nova`. Use whichever exists on your machine in the commands below.

### Diagnosis, step by step
1. **Is Nova's server up?** With Nova running:
   ```powershell
   Invoke-RestMethod http://127.0.0.1:27183/health
   ```
   `status : ready` means yes. If you changed Nova's port in the settings, use that port. No answer: start Nova and check that **Allow agents to control the browser** is ticked in its settings (it is by default).
2. **Does the bridge exist and work?**
   ```powershell
   & "$env:LOCALAPPDATA\nova-cognitive\Nova\bin\NovaAIWorkspace.McpProxy.exe" --self-test
   ```
   Expected: `NovaAIWorkspace.McpProxy self-test OK`. If the file is missing, start Nova once; it puts the bridge there.
3. **Does your AI program point at that bridge?** Its `nova` entry must start exactly this file. An entry with `--pipe` or other unknown switches makes the bridge stop with exit code 2 — those come from outdated instructions; remove them. The only switches are `--antigravity-tool-names` (Antigravity only) and `--mirror-structured-content`.
4. **Read the bridge log:** `<profile folder>\Logs\novabrowser-mcp-stdio-proxy.log` records each connection attempt and why it failed. The log rotates automatically at 10 MB.
5. **Enable verbose console tracing (`NOVA_MCP_PROXY_STDERR`):** Set `$env:NOVA_MCP_PROXY_STDERR = "1"` in your terminal before launching the agent CLI. The proxy will output diagnostic lines prefixed with `[novabrowser-mcp-proxy]` directly to stderr without interfering with stdio JSON-RPC framing.
6. **Autostart Lease Lock Contention:** If a previous proxy crashed during browser launch, a stale `mcp-autostart.lock` file may cause subsequent instances to wait as peers. Deleting the file or restarting Nova clears stale locks.
7. **Same Windows user:** Nova and the AI program must run under the same Windows account. The bridge looks in the profile folder of the account it runs under.

The simplest repair for steps 2–3 is to open **Menu → Settings → AI & agents → Setup** and click **Reinstall runner** (or use the Connection Wizard). Restart the AI program afterwards — clients read their MCP configuration only at startup.

---

## 2. Claude Desktop Shows No Nova Tools

### Causes & Diagnosis
1. **Invalid JSON escaping:** In `%APPDATA%\Claude\claude_desktop_config.json`, every backslash in a Windows path must be doubled. A single backslash makes the whole file invalid.
2. **Wrong program:** The entry must start `NovaAIWorkspace.McpProxy.exe`, not `NovaAIWorkspace.exe` — Nova itself is a window application, not an MCP server on stdio.
3. **Claude Desktop still running in the tray:** it reads the config only when it starts. Quit it from the system tray, then start it again.

### Resolution
* The entry should look like this (with your user name in place of `<you>`):
  ```json
  {
    "mcpServers": {
      "nova": {
        "command": "C:\\Users\\<you>\\AppData\\Local\\nova-cognitive\\Nova\\bin\\NovaAIWorkspace.McpProxy.exe"
      }
    }
  }
  ```
* Claude Desktop's own logs are in `%APPDATA%\Claude\logs\` (`mcp.log`, `mcp-server-nova.log`).

---

## 3. Antigravity connection issues

Antigravity has two quirks of its own: it rejects tool names with dots, and it passes only the text of a tool result to the model. Nova's entry for Antigravity therefore starts the bridge with `--antigravity-tool-names`, which handles both. Nova keeps that entry in `%USERPROFILE%\.gemini\config\mcp_config.json` current when automatic sync for Antigravity is enabled.

Symptoms and Nova's compatibility settings are explained in [Antigravity compatibility](antigravity.md). For older Gemini CLI installations, see the [transition note](../integration/google-antigravity.md#coming-from-gemini-cli).

---

## 4. The Agent Sees Only Summaries Instead of Data (`--mirror-structured-content`)

### Symptoms
* Nova executes a tool call successfully (e.g. `nova.tabs`), but the agent only sees a short summary such as *"Use structuredContent.tabs"*, or reports an empty result.

### Cause
Nova returns the actual data as **`structuredContent`** (a JSON object next to the text block), as the MCP specification allows. Some MCP clients pass only the text block to the model and drop `structuredContent`.

### Resolution
Add `--mirror-structured-content` to the `args` of that program's `nova` entry:

```json
{
  "mcpServers": {
    "nova": {
      "command": "C:\\Users\\<you>\\AppData\\Local\\nova-cognitive\\Nova\\bin\\NovaAIWorkspace.McpProxy.exe",
      "args": ["--mirror-structured-content"]
    }
  }
}
```

The bridge then copies the structured data into the text block, so the model sees it. Claude Code and Codex read `structuredContent` and do not need the switch; for Antigravity it is already part of `--antigravity-tool-names`.

---

## 5. Renderer Stalls & Bot Challenge Freezes (`cdp.renderer_stalled`)

### Symptoms
* A navigation or DOM query times out with error `cdp.renderer_stalled`.

### Check the actual page
A renderer timeout does not identify its cause. Inspect the visible page before retrying. If a CAPTCHA or other human verification challenge is present, complete it yourself and let the agent continue afterwards.

For a stuck page without a clear challenge, use [Agent behavior](agent-behavior.md#a-page-is-stuck-or-asks-for-human-verification) and [Diagnostics](diagnostics.md). Do not repeatedly dispatch an action without checking its outcome.

---

## 6. Schema Drift & Stale Tool Invocations (`proxy.catalog_drift`)

### Symptoms
* A tool call fails with `{ "isError": true }` and reason code `proxy.catalog_drift`.
* The tool error message mentions that tool parameters or return schemas have changed since the client listed tools.

### Cause
Nova AI Workspace was restarted or updated with code changes during an active AI agent session. The proxy detected that the tool's signature (`inputSchema` or `outputSchema`) changed in the new runtime. To prevent malformed payloads from breaking the browser, the proxy gates calls to changed tools.

### Resolution
Agents have two options to acknowledge the updated contract:
1. **Refresh All Tools:** Ask the agent to re-fetch its tool list (e.g. run `/mcp` in Claude Code or re-query `tools/list`).
2. **Exact Contract Lookup via `nova.tools_bundle`:** Call `nova.tools_bundle(toolName='<toolName>')` to look up the exact updated contract:
   ```json
   {
     "name": "nova_tools_bundle",
     "arguments": {
       "toolName": "nova.navigate"
     }
   }
   ```
   The proxy captures the updated contract from the response, updates its client-visible signature, and automatically removes the tool from the drift quarantine. Subsequent calls execute normally.

---

## 7. Interrupted In-Flight Calls & Non-Replay Invariant (`proxy.outcome_unknown`)

### Symptoms
* A tool execution fails with `{ "isError": true }` and reason code `proxy.outcome_unknown`.
* The error message states: *"Connection interrupted while waiting for tool execution reply. The outcome is unknown. Inspect current state before retrying."*

### Cause & Safety Guarantee
The proxy successfully delivered the request to Nova, but the network connection was severed, reset, or truncated before Nova's HTTP response was received. 

Because mutating actions (such as clicking a confirmation button, submitting a form, or executing a shell command) may have already taken effect in the browser, the proxy **strictly refuses to automatically replay the request** to prevent duplicate side effects.

### Resolution & Agent Recovery Rules
* **DO NOT automatically repeat the same mutating call.**
* **Inspect the browser state first:** Use non-mutating inspection tools such as `nova.tabs`, `nova.perceive`, or `nova.read_text` to verify whether the intended action took effect.
* If inspection shows the action succeeded (e.g. the expected page loaded, or the form submitted), proceed to the next step. If inspection shows the action was not processed, retry the call manually.

---

## 8. Startup & Boot Blocks (`nova.blocked`, `nova.not_installed`, `nova.exe_missing`, `nova.build_in_progress`)

When the proxy fails to reach Nova during initial autostart, it returns specific error reason codes rather than hanging:

| Reason Code | Root Cause | Operator / Agent Resolution |
| :--- | :--- | :--- |
| `nova.blocked` | Nova is waiting at its license page (beta ended, no license file, or installation incomplete; up to version 1.0.0-alpha.20 the trial sign-in), an interactive sign-in prompt, or a critical modal dialog. | Open the visible Nova desktop application window and complete the pending dialog or step (update Nova, install a license file, or repair the installation). Diagnostic details are written to `%LOCALAPPDATA%\nova-cognitive\Nova\mcp-boot-status.json`. |
| `nova.not_installed` | The profile activation metadata (`mcp-activation.json`) or runtime configuration is missing. | Start Nova interactively at least once to create its initial profile and enable agent control in **Settings → AI & agents**. |
| `nova.exe_missing` | `NovaAIWorkspace.exe` is temporarily absent from its expected directory (typically during software builds or installer upgrades). | Wait for compilation or installation to finish. The proxy maintains a 15-second grace window and provides a 30-second retry-after recommendation. |
| `nova.build_in_progress` | Only during a development build of Nova: the build is still writing Nova's program folder, so the proxy does not start Nova from it yet, even if the program file is already back. | Wait for the build to finish and retry after about 30 seconds. |

---

Return to the [Troubleshooting hub](README.md) for another symptom.
