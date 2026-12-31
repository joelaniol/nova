# How Nova works inside

For developers and the curious. New here? The [start page](../README.md) says what Nova does for you.

Nova is a Windows app with an MCP server: your AI program connects to it and gets browser tabs, a terminal, files, email and [480+ tools](mcp-reference/tool-catalog.md). Your conversation stays in the AI program.

## What you see and control

* **See the work:** an optional on-screen cursor labelled "AI" shows where the agent acts, with an optional card for the current and next step.
* **Take control:** a tab an agent is working in says so; click it and confirm **Take over**. **Emergency stop** in the main menu halts agent activity in Nova, releases agent-controlled tabs and pauses terminal sessions; it does not close your AI program. Typing or moving the mouse does not pause the agent by itself.
* **Reuse experience:** Nova can store useful website procedures, retrieve them on later visits and check whether they still apply. Automatic reuse depends on their verification and trust state.

## Building blocks

* **Staying in control:** take over a tab at a payment checkout or 2FA screen, solve it yourself and hand it back; **Emergency stop** halts agent activity in Nova. → [Guide](user-guide/agents/watching-agent-work.md)
* **Separate sandboxes:** work, staging and personal accounts in one window, each with its own cookies, storage and cache, marked by tab colour. → [Guide](user-guide/identity-and-security/sandboxes-and-profiles.md)
* **Stored passwords stay out of agent responses:** Nova fills vault passwords into login forms itself instead of returning them to the agent; they are protected with Windows DPAPI. API keys you authorize go to terminal programs as environment variables, which those programs can read. → [Guide](core-features/privacy/vault-and-secrets/README.md)
* **Browser tools for agents:** inspect pages, measure layout, compare screenshots, download files, crawl, manage tabs, grouped into bundles an agent loads as needed. → [Tool Catalog](mcp-reference/tool-catalog.md)
* **Terminal dock:** PowerShell next to the page you are working on. → [Guide](user-guide/tools/terminal.md)
* **Local speech transcription:** Whisper models run offline on your PC. → [Guide](core-features/media-intelligence/transcription/README.md)

## Memory and checking

Clicking a button is only part of an agent's job. Nova also gives agents tools to check whether the intended result happened, keeps useful website procedures between sessions and checks them again when a page changes. The components below explain how.

| Cognitive Function | What Nova Contributes | Architecture Guide |
| :--- | :--- | :--- |
| **Agent-Native Interface** | Built with agents: familiar action names and scoped aliases connect learned expectations to Nova's canonical tools | [Agent-Native Affordances](core-features/agent-native-affordances/README.md) |
| **Evidence-Based Research** | Supplies claim tests, source requirements and tools to capture and compare visible evidence | [Evidence Verification Mode (EVM) & Visual Evidence](research/evidence-verification-mode-evm/README.md) |
| **Procedural Memory** | Remembers website interaction recipes, state, health, and visual drift | [Phenomenological Knowledge Store (PKS)](core-features/learning/phenomenological-knowledge-store-pks/README.md) |
| **Operational Awareness** | Login state, plan and active model of a site, preserved as reported observations | [Operational Knowledge (OK) & Real-Time Environment State](core-features/learning/operational-knowledge-ok/README.md) |
| **Episodic Task Memory** | Preserves recurring tasks, work units, progress, and learned guidance | [Episodic Task Memory (ETM)](core-features/learning/episodic-task-memory-etm/README.md) |
| **User Context** | Opt-in domain notes and preferences preserved across sessions | [Browser Memory](core-features/learning/browser-memory/README.md) |
| **Executive Control** | Goal Register and safety/reflection gates keep intent and steps visible | [Agent Awareness Gates (AAG)](core-features/agent-awareness-gates-aag/README.md) |
| **Closed-Loop Verification** | Expected state → action → verified outcome; evidence-based claims | [Closed-Loop System (CLS)](core-features/closed-loop-system-cls/README.md) |
| **Adaptive Learning** | Candidate promotion pipeline that validates and re-checks on site drift | [Agent Learning Pipeline (ALP)](core-features/learning/agent-learning-pipeline-alp/README.md) |

What agents say after a working session: [agent reviews](agent-reviews.md).

## Architecture

```mermaid
flowchart TD
    subgraph Agents["AI Assistants & Coding Agents"]
        Claude["Anthropic Claude Code / Desktop"]
        Codex["OpenAI Codex"]
        Antigrav["Google Antigravity"]
        Custom["Custom Python / Node.js MCP Clients"]
    end

    subgraph HostProcess["Nova AI Workspace Host (NovaAIWorkspace.exe)"]
        MCPServer["MCP JSON-RPC 2.0 Server<br>(Streamable HTTP, 127.0.0.1)"]
        AAG["Agent Awareness Gates (AAG)<br>(Safety Checks)"]
        WinUI["WinUI 3 Window<br>(Tab Strip, Panels)"]
        Terminal["Embedded ConPTY Dock<br>(PowerShell)"]
        WebView["Microsoft WebView2 Runtimes<br>(Isolated Sandbox Partitions)"]
    end

    subgraph OutriderWorker["Outrider Subprocess (NovaAIWorkspace.Outrider.exe)"]
        Whisper["Whisper.cpp Local Speech Ingestion"]
        AudioParser["Native Audio Duration Probes"]
        HardProbes["Hardware & Device Probes"]
    end

    Agents <-->|"JSON-RPC 2.0 (stdio bridge or HTTP)"| MCPServer
    MCPServer --> AAG
    AAG --> WebView
    AAG --> WinUI
    MCPServer --> Terminal
    HostProcess <-->|Supervised Pipe & Watchdog| OutriderWorker
```

More: [components and processes](components/README.md).

## Security and data

* **Local Execution:** Nova AI Workspace runs on your Windows machine and keeps its data in your profile folder. It collects no usage analytics. Which connections it makes (optional crash reports up to version 1.0.0-alpha.24, search suggestions, update checks, optional features) and what your AI provider receives is listed in the [Privacy Policy](../PRIVACY.md#connections-to-other-services).
* **Encrypted Storage:** Vault passwords, stored secrets and the MCP access token are encrypted with the Windows Data Protection API (DPAPI) for your user account; session recordings are encrypted with AES-GCM under a DPAPI-protected key.
* **Supervised Outrider Process:** Native hardware access and audio parsing are quarantined in a dedicated child process with hard timeouts and watchdog supervision.
