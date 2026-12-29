# About Nova & Updates Settings

> [!NOTE]
> Open **Menu → Settings → About Nova** (or press `Alt+F` / `Alt+E` and select **Settings → About**) to verify version details, inspect underlying runtime components, see your license, and configure browser engine update policies.

---

## 1. Overview

The **About Nova** panel provides authoritative system information regarding your active installation of **Nova AI Workspace** (`NovaAIWorkspace.exe`). It details the exact versions of the user interface shell, underlying rendering engine, and background helper processes, and shows which license Nova runs on.

```mermaid
flowchart TD
    subgraph HostApp ["Nova AI Workspace Architecture"]
        WinUI["WinUI 3 Host Shell (Windows App SDK)"]
        DotNet[".NET 10 Self-Contained Desktop Runtime"]
        WebView["Microsoft WebView2 (Chromium Engine)"]
        Outrider["Outrider External Helper Process"]
    end

    subgraph AboutPanel ["About Nova Settings Panel"]
        VerInfo["Version & Channel Display"]
        LicenseMgr["License"]
        EngineUpdate["autoApplyWebViewRuntimeUpdate (Protected)"]
        DiagProbe["Runtime Component Health Probe"]
    end

    HostApp --> AboutPanel
```

---

## 2. Product Identity & Runtime Architecture

Nova AI Workspace is built on modern, performant Windows desktop technologies:

* **Application Shell:** WinUI 3 powered by the Windows App SDK, providing fluid Windows design, dark/light theme integration, and hardware-accelerated desktop windowing.
* **Core Framework:** Modern **.NET 10** running self-contained, ensuring high-speed concurrency and memory safety without external runtime dependencies.
* **Rendering Engine:** Microsoft WebView2 (Evergreen Chromium), delivering compatibility with modern web standards, HTML5 video, WebAssembly, and CSS grid layouts.
* **Outrider Process:** `NovaAIWorkspace.Outrider.exe`, Nova's external native helper process used for isolated hardware probes, crash isolation, and process sandboxing.

---

## 3. License

Since version 1.0.0-alpha.21, the **License** card shows what Nova runs on. Nova checks the license offline against a signed license file; nothing is sent for it.

* **Beta:** every setup brings a free beta license for exactly that version. The card shows the date it runs until; every update brings a new beta period, and Nova reminds you 14 days before the date.
* **Purchased license** (once purchases are offered): the card shows the license type, who it is licensed to, the license ID and the date until which new features are included. Nova keeps working after that date.
* **Install license file...:** choose a `.novalicense` file. You can also drag it into the window or double-click it in Explorer. Nova checks the file first and asks before a different license replaces the installed one; a double-clicked file is always confirmed first.

Versions up to 1.0.0-alpha.20 activated online; their license server has been shut down. How to move on from one of them: [Alpha Trial License](../../getting-started/trial-license.md).

---

## 4. Updates of Nova

* **Check for new versions automatically:** Nova looks for a new version shortly after it starts, about once a day, and shows it in the toolbar and on the **Nova updates** card. **Check for updates** looks right away.
* **Download and install:** Nova downloads the setup and checks that it is the published file with Nova's signature. Then it asks: **Install now** or **Later**. If an agent is working, Nova waits up to 60 seconds for its current step to finish.
* **While it installs:** the setup asks for administrator rights and shows its progress. Nova closes and comes back on the new version with your open tabs. If you decline, nothing changes, and you can try again at any time.

> **Available since 1.0.0-alpha.24:** the card says what is happening while the setup starts, for example that Windows is still checking the file, and that the update was postponed when you declined the administrator prompt.

---

## 5. Protected Engine Updates (`autoApplyWebViewRuntimeUpdate`)

Maintaining an up-to-date web rendering engine is essential for safeguarding against newly discovered zero-day browser vulnerabilities:

* **Automatic WebView2 Updates:** When enabled, Nova automatically coordinates with Microsoft's Evergreen WebView2 installer to apply security patches and rendering improvements as soon as they are published.
* **The Protected Setting Invariant:**
  * Key Name: `autoApplyWebViewRuntimeUpdate`
  * In the agent settings catalog, this switch is strictly **protected**.
  * Connected AI agents can read its state via `nova.app_settings_get(keys=['autoApplyWebViewRuntimeUpdate'])`.
  * AI agents cannot disable automatic runtime updates programmatically via `nova.app_settings_set`. Any attempt returns `reasonCode: "app_settings.protected"` with the rationale *Engine updates carry security fixes.*
  * Only human administrators may alter runtime update policies.

---

## 6. Runtime Component Health Probe

The About panel includes an automated diagnostic probe that tests the health of all core subsystem boundaries:

* **Component Reachability:** Verifies that the WinUI 3 message loop, WebView2 environment, and Outrider process are communicating cleanly.
* **MCP Server Listener:** Confirms that Nova's internal Model Context Protocol listener is active and ready to accept connections from local AI agents.
* **Disk Space & Memory Check:** Measures available disk space on the profile volume and checks RAM allocation to ensure sufficient operating overhead.

---

## 7. Related Documentation

* **[Settings Hub](README.md)** — Main overview of all 14 settings panels.
* **[Developer Options Settings](developer-options.md)** — DevTools launch behaviors and minidumps.
* **[Tools & Capabilities Settings](tools-and-diagnostics.md)** — Capability bundles and diagnostic probes.
* **[Agent Governance & MCP](agent-governance-and-mcp.md)** — Programmatic settings access and protected switches.
