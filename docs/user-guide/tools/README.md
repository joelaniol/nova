# Workspace Tools

> [!NOTE]
> Nova AI Workspace integrates development, automation, document, and forensic tools directly into the browser shell, providing both human operators and AI agents with unified local capabilities beyond standard tab browsing.

---

## 1. Overview

Rather than requiring a patchwork of external utilities, desktop command-line apps, and third-party cloud services, Nova provides a self-contained suite of built-in workspace tools. All tools execute locally on your Windows machine, respecting your configured privacy policies and sandbox boundaries.

```mermaid
flowchart TD
    subgraph UI ["Nova AI Workspace Tools Suite"]
        T1["Terminal & Execution<br/>• Integrated Terminal Dock<br/>• Fastlanes"]
        T2["Media & Perception<br/>• Audio/Video Transcription<br/>• Offline OCR & Barcodes"]
        T3["Data & Office Deliverables<br/>• Tabular Data & SQL Queries<br/>• Word, Excel & PDF Generation"]
        T4["Infrastructure & Forensics<br/>• Remote Connectors (SSH/SFTP/Mail)<br/>• Session Time-Travel Recordings"]
    end
```

---

## 2. Available Tools Directory

| Tool | Focus Area | Key Capabilities |
| :--- | :--- | :--- |
| **[Integrated Terminal Dock](terminal.md)** | ConPTY Shell & PowerShell | Embedded slide-up terminal dock (`Ctrl+~`), multi-session management, AI agent terminal access, workspace isolation. |
| **[Audio & Video Transcription](transcription.md)** | Offline Whisper Speech-to-Text | 100% local speech-to-text via `whisper.cpp`, multi-language support, local model downloads, text and `.srt`/`.vtt` subtitle export. |
| **[Media Intelligence, Local OCR & Barcodes](media-and-ocr.md)** | Offline OCR, Barcodes & Image Processing | Local OCR on images and scanned PDFs (Tesseract + PaddleOCR), number verification, 1D/2D barcode scanning and generation, contact sheets. |
| **[Tabular Data Analysis & Document Workflows](data-and-documents.md)** | SQL Queries & Document Creation | Web table extraction (`nova.extract_table`), local SQL queries on CSV/JSON/SQLite (`nova.data_query`), Markdown conversion, Word (`.docx`), Excel (`.xlsx`), and PDF generation. |
| **[Fastlanes](fastlanes.md)** *(since 1.0.0-alpha.21)* | Event-Driven Automation | Automations your agent sets up once and you approve: react to network monitors, a schedule or files in a folder with notifications or web calls; optional agent wake. Replaces scheduled tasks. |
| **[Explorer](explorer.md)** *(since 1.0.0-alpha.23)* | One Tab for Your Things | Fastlanes and their recipes, project files, notes and domain notes, with the terminal at the bottom. |
| **[Files](project-files.md)** *(since 1.0.0-alpha.23)* | Look Into a Project Folder | Text, code and pictures of a folder on your disk inside Nova's explorer, with a search over all file names. Shows only, changes nothing. |
| **[Notes](notes.md)** *(since 1.0.0-alpha.23)* | Your Own Notebook | Markdown notes in folders, with tags, full-text search, earlier versions and a trash. You and your agent can write in them. |
| **[Remote Connectors & File Synchronization](connectors.md)** | SSH, SFTP, FTP & Mail Pipelines | Remote Linux SSH command execution and interactive shells, SFTP/FTP file sync, automated IMAP/SMTP email verification, and external MCP tool aggregation. |
| **[Network Diagnostics & Discovery](network-and-diagnostics.md)** | Network Probing, DNS, MTR & Proxies | Subnet scanning (`nova.net_scan`), device inventory, DNS diagnostics (`nova.net_dns`), ICMP ping, hop-by-hop path probing (`nova.net_probe`), TLS certificate audits, and HTTP interception. |
| **[Page Inspection, Framework State & QA](page-inspection-and-qa.md)** | React/Vue/Angular, Web Vitals & a11y | Inspect component props/state/stores (`nova.inspect_component`), search/diff client state, audit fingerprinting APIs (`nova.browser_api_evidence`), and check Core Web Vitals, WCAG contrast, and layout overflow. |
| **[Site Crawler & Surface Discovery](crawler-and-discovery.md)** | BFS Crawling & Surface Explorer | Crawl websites in hidden WebViews (`nova.crawl_start`), diff crawls, query the persistent URL index (`nova.site_urls`), and explore hidden in-page UI states (`nova.explore_surface`). |
| **[Device, Clock & Environment Emulation](device-emulation.md)** | Viewports, Touch, Locale & Clock | Emulate mobile devices (`nova.emulation_use_device`), touch input, CSS media features, locale/timezone/geo, and virtual clocks (`nova.emulation_set_clock`). |
| **[Agent-Authored Plugins](plugins.md)** | Jint Runtime & Extensions *(Alpha: disabled)* | Technical overview of agent-authored browser plugins (`nova.plugin_*`), permission gates, and `.novaplugin` bundles. |
| **[Screenshots and Page Snapshots](screenshots.md)** *(button since 1.0.0-alpha.23)* | Keep What You See | A picture of the visible part or the whole page in one click, or the page with its source and files. |
| **[Session Recordings](recordings.md)** | Find Out Why Something Failed | An agent records what a tab did (requests, console, clicks, copies of the page) and reads it afterwards; since 1.0.0-alpha.23 for up to 30 days. |

---

## 3. Related Documentation

* **[User Guide Overview](../README.md)** — Daily browsing, sandboxes, settings, and agent collaboration.
* **[Connectors Settings Guide](../settings/connectors.md)** — Managing server endpoints and authentication credentials.
* **[Core Features Hub](../../core-features/README.md)** — Architectural documentation for all Nova subsystems.
* **[MCP Reference](../../mcp-reference/README.md)** — Model Context Protocol tool catalog and schema definitions.
