# AI & Agents Settings

> [!NOTE]
> Open **Menu → Settings → AI & agents** to configure local browser control, set autonomy levels, establish tool confirmation gates, and inspect audit logs of agent actions.

---

## 1. Overview

Nova AI Workspace is built from the ground up for seamless human-agent collaboration. Unlike conventional browsers where automation tools run in external headless environments, Nova connects directly with local AI coding agents (such as Claude Code, Codex, or custom MCP clients) within your actual browser windows.

The **AI & agents** settings panel gives you complete governance over what connected agents are allowed to do, when they must ask for your explicit approval, and how long they can reserve tabs.

```mermaid
flowchart TD
    Settings["AI & Agents Settings"]
    Settings --> Access["Access & Rules (Autonomy & Limits)"]
    Settings --> Setup["Connection & Setup (MCP Server)"]
    Settings --> Audit["Confirmations & Audit Log"]
    Settings --> Plugins["Features & Plugins"]
    Settings --> Terminal["Tasks & Terminal Dock"]
    Settings --> Memory["Memory, Notes & Knowledge Board"]
```

---

## 2. Master Browser Control & Autonomy Levels

Under the **Access & rules** sub-tab, you establish the baseline autonomy policy for all connected AI agents:

* **Master Browser Control:** The top-level toggle (**Allow agents to control the browser**) acts as a software kill-switch. When disabled, the internal MCP server rejects all incoming agent tool commands, preventing any agent from inspecting or manipulating browser tabs.
* **Autonomy Levels:**
  * **Fully Automatic (Recommended):** The agent executes tasks independently within the bounds of granted permissions and configured confirmation policies. Ideal for smooth, multi-step research and automated workflows.
  * **Semi-Automatic:** The agent can navigate and inspect pages independently, but prompts you with an approval dialog before clicking buttons, submitting forms, or typing text.
  * **Supervised:** Requires explicit human confirmation for every action that lacks an existing standing approval.

> [!TIP]
> **Client-Level Approvals:** The autonomy level configured in Nova controls Nova's internal policy gates. Your external AI program (such as Claude Code or Codex) maintains its own client-side confirmation settings. Changing Nova's autonomy level to Fully Automatic does not override client-side safety prompts.

---

## 3. Advanced Agent Capabilities

To prevent rogue automation from interfering with your active work, Nova provides granular operational limits:

* **Agent May Open New Tabs:** Allows agents to spawn new browser tabs during multi-source research tasks without hijacking your current page.
* **Agent May Navigate in Other Tabs:** Governs whether an agent can redirect or navigate tabs other than the currently active tab.
* **Claim Interaction Protection:** When an agent claims a tab to execute a sequence of actions, Nova temporarily protects the tab from accidental human keyboard and mouse input. This ensures that you do not unintentionally disrupt an ongoing form fill or checkout flow.
* **Tab Claim Idle Timeout:** Automatically releases an agent's exclusive claim on a tab if no tool commands are issued within a specified number of minutes (default is 5 minutes; set to `0` to disable timeout).
* **Agent May Use Saved Passwords:** Determines whether an agent can request credentials from the encrypted [Nova Vault](../identity-and-security/passwords-and-vault.md) to log into authorized websites automatically.

---

## 4. Built-In Tools & Approval Timeouts

* **File and Command Access Mode:**
  * **Browser-only (Recommended):** Restricts the agent strictly to web browsing, tab navigation, and DOM interaction. Local shell commands and filesystem access through Nova's terminal dock are disabled.
  * **Filesystem Access:** Allows the agent to read and write files within designated working directories.
  * **Full Terminal Access:** Enables agent execution of CLI commands and terminal runners.
  * **Since 1.0.0-alpha.23:** Until you choose a mode here, a Claude Code session that is opened again keeps the access it already had. A mode you chose applies to it as well.
* **Unanswered questions:** With **Wait for my answer** (default) a question stays open until you decide. Otherwise Nova denies it after the time in **Deny if unanswered after (seconds)**, from 5 to 3600. The gear in the approval dialog sets the same. See [Questions and approvals](../agents/questions-and-approvals.md).

---

## 5. Confirmations, Gates & Audit Log

Under the **Confirmations & audit** sub-tab, you define precise safety boundaries for high-risk operations:

```mermaid
flowchart LR
    ToolCall["Agent Dispatches Tool"] --> GateCheck{"High-Impact Gate"}
    GateCheck -->|Never Ask| Execute["Execute Action"]
    GateCheck -->|Once Per Session| SessionCheck{"Approved This Session?"}
    SessionCheck -->|Yes| Execute
    SessionCheck -->|No| Prompt["User Approval Dialog"]
    GateCheck -->|Always Ask| Prompt
    Prompt -->|User Confirms| Execute
    Prompt -->|User Rejects| Deny["Abort & Return Error"]
```

* **High-Impact Tools Confirmation:** Configure whether high-consequence operations (such as clearing browsing history, changing browser proxy settings, or triggering financial forms) require confirmation:
  * **Always ask:** Displays a confirmation prompt every single time.
  * **Once per session:** Asks on the first occurrence and remembers the grant until Nova is closed.
  * **Never ask:** Bypasses prompts for fully automated environments.
* **Granular Policy Categories:** Set independent confirmation rules for:
  * **Mutating Remote Operations:** Submitting forms, executing remote API calls, or modifying online accounts.
  * **Persistent Disk Writes:** Modifying local settings, writing session recordings, or exporting data.
  * **Sensitive Data Reads:** Reading stored passwords, dumping session cookies, or extracting clipboard history.
* **Let Agents Answer Captchas** (under **Gates & access**, off by default): Some sites first check whether a person is there, usually with a checkbox to tick. While this is off, an agent that meets such a page stops, asks you to solve it, and tells you that this switch exists; Nova also sends you a notification that opens the tab, so a run in a background tab does not wait unnoticed. Once you have solved it, the agent usually goes on by itself. While it is on, the agent may tick such a checkbox itself; image, text and audio puzzles always stay with you, and rate limits are waited out, not answered. The switch needs developer options and browser control.
  > [!WARNING]
  > Use this for your own services, for testing, or where the service explicitly allows automated access. Many services forbid automated access or answering their checks in their terms of service; check the terms of the site first. This switch is no permission from the service, and the [Acceptable Use Policy](../../../ACCEPTABLE-USE.md) still applies.
* **Ambient Auto-Apply:** Controls whether learned background actions (such as closing cookie banners) can execute automatically without prompting.
* **Persistent & Session Grants:** Review all active permission allowances granted during the current session, with one-click revocation buttons.
* **Live Audit Log:** A real-time, searchable chronological log recording every tool invocation, timestamp, payload, and result code received by Nova's MCP server.

---

## 6. Agent Messages

> **Available since 1.0.0-alpha.23.**

Under **Features & plugins → Agent messages** you let your agents write to each other through Nova and write along yourself. It is off by default. Here you also set who may be woken, how many messages in a row are allowed, how long they are kept and when a tone sounds. See [Agent messages](../agents/agent-messages.md).

---

## 7. Shared Knowledge Board

Under the **Knowledge board** sub-tab, you can enable Nova's experimental multi-agent memory feature:

* **Cross-Session Discoveries:** Allows agents to publish verified findings, site-specific navigation notes, and operational tips to a shared local database.
* **Human Visibility:** Review, inspect, and delete stored knowledge cards at any time.
* **Server Dependency:** The Knowledge Board requires the local MCP server to be active.

---

## 8. Immediate Intervention: Emergency Stop

If an agent behaves unexpectedly, you have two primary ways to take back control immediately:

1. **Global Emergency Stop:** Click **Menu → Emergency stop** to immediately terminate all active MCP tool requests, halt running scripts, interrupt terminal docks, and revoke all tab claims. See [Staying in control](../agents/taking-over-and-emergency-stop.md#3-global-emergency-stop).
2. **Tab Claim Release:** To take over a single tab without killing all background work, click the **Release agent** button on the tab's sandbox pill in the title bar.

---

## 9. Related Documentation

* **[Settings Hub](README.md)** — Main overview of all 14 settings panels.
* **[Agent Governance & MCP](agent-governance-and-mcp.md)** — Programmatic settings access and curated keys.
* **[Tools & Capabilities Settings](tools-and-diagnostics.md)** — Capability bundles and diagnostic probes.
* **[Passwords & Vault Settings](passwords-and-vault.md)** — Master password, credentials, and agent autofill access.
* **[Privacy & Security Settings](privacy-and-security.md)** — History recording and search suggestion privacy.
* **[Connecting an Agent](../agents/connecting-an-agent.md)** — Connecting Claude Code, Codex, and Antigravity.
* **[Staying in Control](../agents/taking-over-and-emergency-stop.md#3-global-emergency-stop)** — Emergency stop and human-in-the-loop takeover.

---

[Back to settings](README.md) · [Connecting an agent](../agents/connecting-an-agent.md) · [Watching agent work](../agents/watching-agent-work.md) · [Staying in control](../agents/taking-over-and-emergency-stop.md#3-global-emergency-stop) · [Terminal dock](../tools/terminal.md) · [All user guides](../README.md)
