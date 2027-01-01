# Downloads, Exports & Download Safety

> [!NOTE]
> Nova AI Workspace keeps what you download and what your agents make for you in one drawer, **Downloads and exports** *(exports since 1.0.0-alpha.26)*. It provides real-time transfer tracking, incremental card updates for buttery-smooth performance during heavy downloads, an automated safety barrier for runnable Windows files, and full Model Context Protocol (MCP) tool integration for autonomous agents.

---

## 1. High-Level Architecture: The Download Pipeline

Nova coordinates downloads across human browsing, isolated sandboxes, and autonomous AI agents through a dedicated download management engine:

```mermaid
flowchart TD
    subgraph Trigger ["Download Request Triggers"]
        HumanClick["Web Page Link / Form Download"]
        AgentAction["Agent MCP Tool (e.g., file retrieval)"]
        SandboxTab["Sandboxed Origin Transfer"]
    end

    subgraph Pipeline ["Nova Download Controller"]
        Inspect["Inspect File MIME & Extension"]
        IsExe{"Is Runnable Format?<br/>.exe, .msi, .bat, .cmd, .ps1"}
        SafetyPrompt["Security Guard Modal<br/>'Keep this file?'"]
        DirectStream["Write Stream to Disk<br/>Downloads Folder"]
    end

    subgraph UI ["User & Agent Controls"]
        Drawer["Downloads Drawer (Ctrl+J)<br/>• Active progress & speed<br/>• Pause / Resume / Cancel<br/>• Auto-open file rules"]
        McpApi["MCP Downloads Tools<br/>• nova.downloads_wait<br/>• nova.downloads_list<br/>• nova.downloads_preview"]
    end

    HumanClick --> Inspect
    AgentAction --> Inspect
    SandboxTab --> Inspect

    Inspect --> IsExe
    IsExe -- "Yes" --> SafetyPrompt
    IsExe -- "No" --> DirectStream
    SafetyPrompt -- "Keep" --> DirectStream
    SafetyPrompt -- "Discard" --> Discarded["Transfer Canceled & File Discarded"]

    DirectStream --> Drawer
    DirectStream --> McpApi
```

---

## 2. The Downloads and Exports Panel (`Ctrl+J`)

Open the downloads panel at any time by pressing <kbd>Ctrl</kbd>+<kbd>J</kbd>, choosing **Menu → Downloads and exports**, or clicking the button with the arrow in the main toolbar (which appears automatically whenever there is something to show).

The tab **All** shows everything in one list, **Downloads** what came from websites, **Exports** what was made for you. What is running always stands on top; below it, the files are sorted by day.

```
+-------------------------------------------------------------------+
|  Downloads and exports                       [ folder ] [ close ] |
|  * 1 running                                                      |
|  [ All 5 ]        [ Downloads 2 ]        [ Exports 3 ]            |
|-------------------------------------------------------------------|
|  Running now                                    Direct connection |
|  [zip]  kubernetes-client-x64.zip                 [pause] [cancel]|
|         github.com  142.5 MB / 210.0 MB (68%)  4.8 MB/s           |
|  Today                                                            |
|  [clip] house-clip.mp4                             [folder] [...] |
|         by Website - 06:02 - 8.4 MB                               |
|  [pdf]  shipping-label.pdf                         [folder] [...] |
|         by Sales - 05:31 - 74.0 KB - printed 05:33                |
|  Yesterday                                                        |
|  [pdf]  quarterly-report.pdf                       [folder] [...] |
|         finance.example  14:07  4.2 MB                            |
|-------------------------------------------------------------------|
|  5 files                          [ Show working files ] [ Clear ]|
+-------------------------------------------------------------------+
```

### 2.1 Drawer Interface Highlights
* **Right-Side Slide-Out Drawer:** Slides smoothly over the right edge of the browser viewport without resizing the active webpage or shifting its layout.
* **Network Route Indicator:** Displays the egress network path beside the first heading (e.g., *Route: Direct* or *Route: SOCKS5: Corporate Staging*). This ensures you always know if a download was routed through an enterprise proxy or direct ISP connection.
* **Status line:** Says below the title how many files are running, or that all are done.
* **Incremental Card Updates:** Nova uses an event-driven incremental rendering architecture. Progress ticks update text and progress bars in place without rebuilding the DOM tree or freezing the UI thread, ensuring zero lag even with multiple concurrent gigabit transfers.

### 2.2 Download Card States
Every transfer card indicates its current lifecycle phase:
* **Active:** Actively receiving bytes over the network, displaying real-time transfer speed and remaining time estimate.
* **Queued:** Waiting for an available network connection slot.
* **Paused:** Temporarily halted; transfer can be resumed from the exact byte offset if supported by the server (`Range` headers).
* **Done:** File fully downloaded, verified, and saved to disk.
* **Failed:** Transfer halted due to network timeout, HTTP error, or connection reset. The card displays the failure reason.
* **Canceled:** Transfer intentionally terminated by user or agent.

### 2.3 Exports: What Nova and Your Agents Made
*(since 1.0.0-alpha.26)*

Whenever a Nova tool writes a file for you, it appears here, wherever the file lies: PDFs, labels, spreadsheets, charts, images, clips, screen recordings, transcripts, extracted archives and your own page screenshots. An agent can also list a file it made with its own script.

* **At a glance:** a small preview of pictures and clips, the length of a clip, who made it, when, how large it is, and when an agent last printed it.
* **While it is being made:** the file stands on top under *Running now*. When an agent films a page as a clip, its row shows how far it is and about how long it still takes.
* **A click opens the file.** The folder button beside it shows it in Windows Explorer. Programs and scripts are never started from here, only shown in their folder.
* **The `...` menu:** Open, Show in folder, Print (PDFs and pictures), Save a copy as, Copy path, Remove from the list, Delete file. **Delete file** asks first and moves the file to the recycle bin; **Remove from the list** leaves the file where it is.
* **A notice when it is ready:** when an agent finishes a file while the panel is closed, a notice offers **Open** and **Show in folder**. Several files in a row become one notice.
* **Working files stay hidden:** check pictures, raw answers and other steps on the way only appear after **Show working files** at the bottom of the panel.
* **InPrivate:** files made from an InPrivate tab leave the list when the private session ends and are never written to it on disk.
* **The folder button** in the title row opens Nova's exports folder.

The list keeps the newest 1,000 results and 300 working files. It only remembers where a file lies; a file you moved or deleted is shown as *no longer there*.

---

## 3. Controlling Individual Downloads

Each download card provides context-sensitive quick actions:

### 3.1 Primary Actions
* **Open:** Launches the downloaded file using Windows' default registered application (e.g., Acrobat Reader for `.pdf`, Word for `.docx`).
* **Open folder:** Reveals the downloaded file directly in Windows File Explorer with the file selected.
* **Preview:** Opens the file in a new Nova tab via a secure local `file://` URI (ideal for viewing PDFs, images, videos, audio, or text files immediately; SVG and HTML files are not previewed because they can contain scripts). Tables (CSV, TSV, Excel `.xlsx`/`.xlsm`) open in Nova's read-only table view with sheet tabs, a frozen header, and numbers formatted as in Excel *(since 1.0.0-alpha.21)*.
* **Pause & Resume:** Halts or restarts active byte streaming.
* **Cancel:** Aborts the transfer and deletes any partial temporary download files (`.crdownload` / `.tmp`).
* **Retry:** Re-initiates a failed or interrupted transfer from scratch.
* **Remove:** Removes the card from the download history list. The downloaded file **remains safely on your hard drive**.

### 3.2 The Details Flyout
Clicking **Details** on any card opens a context flyout with technical metadata:
* **Copy URL:** Copies the source web address from which the file was fetched.
* **Copy path:** Copies the absolute local filesystem path of the saved file to your clipboard.
* **Copy error:** If the transfer failed, copies the exact network stack error message for diagnostics.
* **Always open {type} files:** Toggles the automatic opening preference for files with that specific extension.

---

## 4. Bulk Controls & History Management

Manage multiple downloads simultaneously using the global drawer buttons:

* **Pause All:** Pauses all currently active transfers in a single click.
* **Resume All:** Resumes all paused transfers.
* **Cancel All:** Cancels all in-flight transfers and discards partial data.
* **Clear:** Empties the list of the tab you are looking at after a confirmation prompt; what is running stays. Downloaded files on your hard drive are **never deleted**.
* **Load More:** If you have extensive download history, clicks load older archived transfer records.

---

## 5. Executable Safety Barrier: "Keep this file?"

Downloading executable binaries or script files from the internet carries substantial security risks. Nova intercepts all runnable file types before they are written to disk:

```
+-------------------------------------------------------------------+
|  Keep this file?                                                  |
|  "setup-worker-node.exe" (14.2 MB)                                |
|  Downloaded from: https://builds.internal-cluster.org             |
|                                                                   |
|  This type of file can harm your computer if from an unknown      |
|  source. Confirm that you trust this provider.                    |
|                                                                   |
|  [ Discard ]                                             [ Keep ] |
+-------------------------------------------------------------------+
```

### 5.1 Intercepted File Formats
Nova evaluates file extensions and MIME headers to intercept all executable types, including:
* **Executables & Installers:** `.exe`, `.msi`, `.msp`, `.com`, `.scr`
* **Windows Scripts:** `.bat`, `.cmd`, `.ps1`, `.vbs`, `.vbe`, `.js`, `.jse`, `.wsf`
* **System Files & Shortcuts:** `.lnk`, `.reg`, `.inf`, `.pif`, `.hta`

### 5.2 Security Enforcements
1. **Zero Pre-Selection:** When the prompt opens, neither button has default keyboard focus. Pressing <kbd>Enter</kbd> will not accidentally approve the file.
2. **Keyboard Dismissal:** Pressing <kbd>Esc</kbd> immediately discards the download.
3. **Unattended Protection:** If an executable download is triggered in a background tab or on a surface with no active human or agent focus, Nova automatically **refuses and discards** the file to protect against drive-by download attacks.
4. **Agent Resolution:** Agents can resolve the prompt via [`nova.ui_download_security_prompt_resolve`](../../mcp-reference/tools/app-shell-and-ui/nova-ui-download-security-prompt-resolve.md) (`decision="keep"` or `decision="discard"`). All decisions are recorded in the security audit trail.

> [!WARNING]
> Choosing **Keep** only confirms that you intend to save the file; it does not constitute a malware scan or guarantee safety. Always verify hashes or scan binaries with antivirus software before running them.

---

## 6. Auto-Open Configuration & Preferences

Under **Settings → General → Downloads**, you can customize download behavior:

* **Download Folder Location:** Choose between your system's default Windows Downloads folder (`%USERPROFILE%\Downloads`) or set a custom directory.
* **Always Ask Where to Save:** Toggle whether Nova prompts for a destination folder on every individual download.
* **Auto-Open File Types:** Review the extensions configured to launch automatically upon completion (e.g., `.pdf`, `.png`).
* **Security Prohibition:** Executable formats (`.exe`, `.bat`, etc.) are strictly prohibited from the auto-open list. Nova will reject any attempt to add an executable extension.

---

## 7. Working Beside AI Agents

Autonomous agents interacting with Nova via MCP have full programmatic control over downloads:

* **Monitoring Transfers:** Agents inspect download progress, paths, and completion status using [`nova_downloads_list`](../../mcp-reference/tools/downloads/nova-downloads-list.md) and [`nova_downloads_wait`](../../mcp-reference/tools/downloads/nova-downloads-wait.md).
* **Controlling Transfers:** Agents can pause, resume, cancel, or retry downloads via dedicated MCP tools.
* **Finished files:** Agents find each other's exports and list their own files with [`nova.exports`](../../mcp-reference/tools/downloads/nova-exports.md).
* **File Operations:** Agents can open or preview downloaded assets in browser tabs to inspect rendered output.
* **InPrivate Downloads:** Files downloaded while in an InPrivate tab remain saved in the local downloads folder after the private session closes.

---

## Related Documentation

* **[General Settings](../settings/general.md)** — Configuring download directories and auto-open lists.
* **[Certificates, Auth & Prompts](../identity-and-security/certificates-and-auth.md)** — Security prompts and download warnings.
* **[MCP Reference: Downloads Tools](../../mcp-reference/tools/downloads/README.md)** — Complete API documentation for download automation.
* **[Workspace Layout & Chrome](tabs-and-windows.md)** — Toolbar layout and quick action buttons.

---

[Back to Browser](README.md) · [All user guides](../README.md)
