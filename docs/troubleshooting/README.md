# Troubleshooting

Choose the problem you can see. You do not need to know whether it belongs to the browser, the bridge or the agent.

## Start here

| What is happening? | Go to |
|---|---|
| Setup will not run, or Nova asks for activation | [Installation](#installation) |
| Your AI program cannot find or connect to Nova | [Connection](#connection) |
| It connects, but does not use Nova or cannot read its results | [Agent behavior](#agent-behavior) |
| A tab, login, sandbox or running agent needs attention | [Browser and sessions](#browser-and-sessions) |
| You need logs or details of a failure | [Diagnostics](#diagnostics) |
| Nova crashed, GPU driver crashed or high RAM | [Performance, crashes & GPU recovery](performance-and-crashes.md) |
| Proxy drops, DNS fails, port probe blocked, or scan approval needed | [Network, proxy & protocol issues](network-and-proxies.md) |
| Terminal command hangs, exit code missing, or runner pipe fails | [Terminal & console execution](terminal-and-consoles.md) |
| Microphone, camera blocked, 0% audio, or barcode/video render errors | [Media, barcodes & video editing](media-and-permissions.md) |
| Word, Excel generation fails, formula as text, or conversion locked | [Documents, Word & Excel generation](documents-and-office.md) |
| Cookie banner blocks click, -32035 error, or dark pattern hijack | [Consent & blocker clearance](agent-behavior.md#cookie-banners-consent--blocker-clearance) |
| Crawler paused on challengeHold, reset blocked, or explorer lease lost | [Crawling & exploration](agent-behavior.md#deep-web-exploration-crawling--scope-reset) |
| The problem happens with one particular AI program | [Client-specific quirks](#client-specific-quirks) |

## Installation

Check the [installation requirements and setup notes](../getting-started/installation.md), including WebView2 and SmartScreen. For the public alpha activation details and the beta end date, use [Alpha Trial License](../getting-started/trial-license.md).

**"Nova - runtime missing" (German: "Nova - Runtime fehlt", up to 1.0.0-alpha.23).** This message can appear instead of Nova for a Windows account without administrator rights, and for a further account on the same PC. Click **Yes**, run the Microsoft installer your browser downloads (it does not need administrator rights), then start Nova again. Once per account is enough; later versions of Nova do this themselves.

If Nova does not start after setup, follow [Diagnostics](diagnostics.md). Do not reinstall or delete your browser profile as the first troubleshooting step.

## Connection

First, keep Nova open, use its connection wizard to check your AI program, and restart that program after connecting. Claude Desktop must be fully quit, including its tray icon.

If that does not help, follow [Agent connection issues](agent-connection-issues.md) for the local server, bridge and client entry checks. Manual configuration belongs in your [client's integration guide](../integration/README.md).

## Agent behavior

For a connected agent that avoids Nova, reports missing tools, sees only summary text or gets stuck on a page, follow [Agent behavior](agent-behavior.md).

## Network, proxies, port probes & protocol diagnostics

For proxy connection drops, 502/504 gateway timeouts, DNS `SERVFAIL`, lame delegations, `connector_approval_required` on `nova.net_probe`, proxy CONNECT tunnel errors, public scan approval gates, SNMP engine mismatches, NTP clock drift ($\ge 5\text{ min}$ Kerberos errors), or Path MTU packet loss, see [Network, proxy & protocol issues](network-and-proxies.md).

## Terminal and console execution

For commands rejected due to concurrency locks, hanging background commands, missing exit codes, slow consumer view-drops, or named pipe disconnects, follow [Terminal & console execution](terminal-and-consoles.md).

## Media, barcodes and video editing

For microphone levels showing 0%, `diagnostics.user_gesture_required` errors during automated tests, device busy conflicts (`NotReadableError`), Windows OS privacy blocks, barcode/QR check-digit errors, or video render failures (proof clipping, premature claims, missing evidence), follow [Media, barcodes & video editing](media-and-permissions.md).

## Documents and Office generation

For Word (`.docx`) generation, Excel (`.xlsx`) formulas, spreadsheet auto-formatting, image embedding warnings, file lock conflicts, or Markdown conversion errors, follow [Documents, Word & Excel generation](documents-and-office.md).

## Cookie banners, consent & blocker clearance

For cookie banners blocking clicks, JSON-RPC `-32035` (`accept_all_blocked`) errors, `no_adapter` fallback to heuristic clearance, `DENY_LABEL_MISMATCH` dark pattern detection, or cross-origin iframe CMPs, follow [Cookie banners, consent & blocker clearance](agent-behavior.md#cookie-banners-consent--blocker-clearance).

## Crawling, site discovery & surface exploration

For background crawls paused on bot challenges (`challengeHold`), database write issues (`crawl.persistence_unavailable`), scope reset blocked by active runs (`discovery_reset.active_jobs`), or surface explorer lease loss (`CLAIM_LOST`, `TAB_BECAME_HIDDEN`), follow [Deep web-exploration, crawling & scope reset](agent-behavior.md#deep-web-exploration-crawling--scope-reset).

## Browser and sessions

For login loops, stale site data or cookies/storage that return after deletion, use [Site Data Troubleshooting](../core-features/site-data-management/troubleshooting/README.md).

- To interrupt work or take over a tab, use [Staying in control](../user-guide/agents/taking-over-and-emergency-stop.md).
- For abandoned tabs, held claims, media streams or missing sandboxes, use [Sandbox and session recovery](sandbox-and-session-recovery.md).
- For everyday tabs, profiles, downloads and prompts, use the [User guide](../user-guide/README.md).

## Diagnostics

[Diagnostics and logs](diagnostics.md) explains where to find startup, browser and connection evidence. Note what you were doing and the visible error. Review logs and screenshots for personal data and secrets before sharing them; follow the [alpha reporting policy](../../ALPHA.md#what-to-report).

## Client-specific quirks

| Client | Setup and help |
|---|---|
| Claude Code | [Troubleshooting guide](claude-code.md) · [Client guide](../integration/claude-code.md) |
| Claude Desktop | [Troubleshooting guide](claude-desktop.md) · [Client guide](../integration/claude-desktop.md) |
| OpenAI Codex CLI | [Troubleshooting guide](openai-codex.md) · [Client guide](../integration/openai-codex.md) |
| Cursor, Windsurf & VS Code | [Troubleshooting guide](vscode-and-cursor.md) · [Client guide](../integration/vscode-and-cursor.md) |
| Antigravity | [Compatibility help](antigravity.md) · [Client guide](../integration/google-antigravity.md) |
| Another MCP client | [Custom agents](../integration/custom-agents.md) · [Missing result data](agent-behavior.md#the-agent-sees-only-summaries) |
