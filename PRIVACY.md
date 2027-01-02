# Privacy Policy / Datenschutzerklärung

*Last updated: January 2, 2027*

---

## English

### Controller and Contact

**Joel Aniol** is the controller for reports you submit to Nova and support correspondence. There is no separate data-protection contact: direct requests to Joel Aniol.

Postal address:

![Controller postal contact details](assets/legal/contact-identity.png)

Email contact:

![Email contact for privacy and support](assets/legal/contact-email.png)

The contact images reduce simple automated harvesting; they do not guarantee protection against scraping or OCR. An accessible text version of the contact details can be requested via the contact routes in the [legal notice](docs/legal-notice.md).

### Purposes and Legal Bases

Where the GDPR applies, the following bases are used for the specified purposes; sending a request is not consent to unrelated processing.

| Processing | Purpose and legal basis |
| --- | --- |
| Optional crash reports (versions up to 1.0.0-alpha.24) | Your specific, voluntary consent to send the displayed report: Article 6(1)(a) GDPR. Declining does not prevent normal use of Nova. You may withdraw consent for further processing by contacting us; withdrawal does not invalidate earlier lawful processing. |
| Requests, objections, and privacy correspondence | Responding to a contract-related request: Article 6(1)(b); handling applicable legal duties or data-subject rights: Article 6(1)(c); other necessary correspondence: Article 6(1)(f), subject to balancing your rights. |

When Nova contacts `nova-cognitive.com`, the web server receives connection data. Necessary hosting or service providers may process it on our behalf; disclosure to other recipients requires an applicable legal basis. Your websites and AI providers receive data directly under their own practices, as described below.

### Storage and Erasure Criteria

- **Local Nova data:** stays in the local profile until you delete it, a feature's configured retention removes it, or you choose removal during uninstall. Individual features may retain local history after an item disappears from the visible list; notification history is explained below.
- **Submitted crash reports:** retained for investigating the reported defect and related support; once that purpose ends, continued identifiable storage requires a separate applicable basis. Withdrawal or an erasure request is assessed accordingly.
- **Support and privacy correspondence:** retained while the request is handled and where necessary for related legal obligations or claims.

These are purpose-based criteria, not a promise of an implemented fixed-day purge. No fixed automatic deletion interval is currently specified here for crash reports. Contact us to request erasure or information about the retention applicable to your records. Any statutory retention prevents deletion only to the extent it actually applies; it is not a blanket reason to keep all data indefinitely.

### Your Rights

Where applicable and subject to the statutory conditions, you may request access, rectification, erasure, restriction, and data portability. You may object to processing based on legitimate interests and withdraw consent at any time for consent-based processing. You may complain to a competent supervisory authority, including the [Bavarian State Office for Data Protection Supervision](https://www.lda.bayern.de/en/index.html). Contact [email contact](#controller-and-contact); proportionate identity verification may be needed to prevent disclosure to another person.

The license check is a technical check on your computer against the license file. It does not authorize behavioral profiling or automated evaluation of your suitability as a person. No sale of personal data or advertising use of license and crash-report data is permitted by this policy.

### Overview

Nova AI Workspace is designed to keep your data local. It does not collect usage analytics, does not track your browsing behavior, and does not build a behavioral profile of you. From version 1.0.0-alpha.25 Nova sends no crash reports and does not contact its own server (`nova-cognitive.com`) for them; versions up to 1.0.0-alpha.24 offer an **optional, user-consented crash report** after an unclean shutdown. From version 1.0.0-alpha.21 it checks its license offline against a signed license file and sends no license data; the license server that versions up to 1.0.0-alpha.20 used has been shut down (see "License" below). A few features also connect directly to other services; they are listed under "Connections to Other Services". Nova keeps its browser profiles and stored workspace data locally. Data you send to websites, connected agents, or (up to 1.0.0-alpha.24) an optional crash report can leave your machine as described below.

### What Nova Does NOT Collect

- Nova does not upload your browsing-history database to its own server
- No usage analytics or telemetry during normal operation
- No behavioral tracking, browser/canvas fingerprinting, or usage profiling
- No automatic collection of your files, content, or activity
- No advertising identifiers

### License

**From version 1.0.0-alpha.21: license file, no transmission.** Nova checks its license on your computer against a license file signed by Joel Aniol. For this check Nova sends nothing and needs no internet connection; there is no email address, license key, device identifier or device name to transmit. Every setup brings a beta license file for exactly that version (it contains the license type, a certificate ID, the version's build ID, issue and expiry dates, and no personal data). A purchased license file, once purchases are offered, additionally contains the licensee name you gave at purchase, a license ID, the number of seats and the end of the update period; it contains no email address. Nova stores it in your local profile (`license\license.novalicense`), shows the licensee and license type under **Settings → About Nova**, and includes it in Nova backups so a restore brings the license back. Nova's log records only the outcome of the check, never the licensee.

Older license-activation files of earlier versions stay in the profile unread, so a return to an earlier version keeps working; uninstalling with "delete personal data" removes them.

**Versions up to 1.0.0-alpha.20: the license server has been shut down.** These versions activated the license online at `nova-cognitive.com`. That service no longer exists, and the activation records stored there have been deleted. A version this old may still try to reach it: such a request carries the email address and license key entered there, the Nova installation ID, a hashed device identifier, the device name, basic Windows details and the Nova version, and it is not processed as an activation. Install the current version to end these requests.

### Optional Address-Bar Diagnostics

If you enable developer options and host performance timings, Nova records technical address-bar measurements in its local application log to investigate delays and flicker. These include elapsed times, suggestion counts, text lengths, cursor and selection positions, popup changes and navigation events. This diagnostic trace does not record the addresses or search phrases you type. It is off by default and stops collecting when host performance timings are disabled.

These measurements are not automatically transmitted. If you choose to send a crash report (versions up to 1.0.0-alpha.24), its application-log excerpt may include them, as described below.

### Crash Reports (Versions up to 1.0.0-alpha.24, Opt-In Only)

From version 1.0.0-alpha.25 Nova neither offers nor sends crash reports. Its logs stay on your computer; they leave it only if you, or an agent with your approval, put parts of them into a report. The rest of this section applies to versions up to 1.0.0-alpha.24.

If Nova did not shut down cleanly (crash, forced termination, system failure), it will show a dialog on the next launch offering to send a crash report.

**This is entirely opt-in:**
- You see the full report content as a JSON preview before deciding
- You choose "Send" or "Don't send"
- If you choose "Don't send", nothing is transmitted
- No data is sent automatically or in the background

**What a crash report contains:**
- Nova version and display version
- Operating system version, edition, and build number
- Pseudonymous installation ID (randomly generated to correlate reports from an installation)
- Application log tail (last 200 lines of the previous run's log)
- Crash exception type and stack trace
- Application uptime at the time of crash
- Open tab URLs, active tab index and tab count, and active sandbox names/identifiers
- Report timestamp, crashed-run identifier, and the crashed run's start time when available

**What a crash report does NOT contain:**
- The builder does not separately request real names, email addresses, or account details for the report
- No passwords, API keys, or authentication tokens
- No browsing history beyond the tabs open at crash time
- No file contents, downloads, or local documents
- No cookies or session data

Report excerpts and URLs can nevertheless contain personal or confidential context. Review the displayed report before sending it; automatic redaction is not a guarantee that every sensitive detail has been removed.

**Automatic PII redaction:**
Before the report is shown to you and before it could be sent, Nova automatically redacts:
- Local file paths → `<redacted-path>`
- Email addresses → `<redacted-email>`
- Bearer tokens → `Bearer <redacted>`
- Authorization headers → `<redacted>`
- Cookie values → `<redacted>`
- URL query parameters are stripped (only scheme, host, and path are kept)

**Where crash reports are sent:**
- Endpoint: `nova-cognitive.com`
- Protocol: HTTPS (encrypted in transit)
- No third-party analytics services are involved
- Reports are used solely to diagnose and fix bugs

### Connections to Other Services

Apart from the requests of older versions described above, Nova itself contacts these services. Each receives your IP address and the request data described for that feature:

- **Update check — GitHub** (`api.github.com`). Nova asks GitHub for its newest release, at most about once a day and when you click **Check for updates**. If you install an update, the setup file is downloaded from GitHub. On by default; turn it off in Settings → About with **Check for new versions automatically**.
- **Search suggestions — your search engine.** While you type in the address bar, Nova sends the typed text to your default search engine (Google unless you changed it; Bing or DuckDuckGo otherwise) to show search suggestions. If that engine returns none, Nova asks DuckDuckGo. On by default; turn it off in Settings with **Show search suggestions from the internet**.
- **Speech models — Hugging Face** (`huggingface.co`). Only when you or an agent installs an additional transcription model is it downloaded from there. The basic model ships with Nova.
- **Proxy check — ipify** (`api.ipify.org`). Only if you use a proxy: while it is active, Nova asks this service about every 30 seconds, and whenever you or an agent tests a proxy, which public IP address the proxy shows. The request goes through the proxy, so ipify sees the proxy's address.
- **WebView2 runtime — Microsoft.** Only if the browser engine is missing or damaged does Nova download it from Microsoft.
- **Favorite icons — the sites of your favorites.** For a favorite without an icon, Nova asks that favorite's own site for its icon (its start page and `/favicon.ico`): after you import bookmarks, at most once a day for favorites still without an icon, and when you choose **Refresh favicons** in the favorites panel. The request goes through your proxy, without cookies; the icon is stored on your computer. When you import from Chrome or Edge, Nova first takes the icons that browser already stored on your computer, without any request. Turn the automatic loading off with the gear in the favorites panel (**Load missing favicons**).
- **Recording timestamps — a timestamp authority** (from version 1.0.0-alpha.23). Only if you switch it on (an agent can ask for it; Nova shows you the request to approve): when a session recording ends, Nova sends the recording's fingerprint (a 32-byte hash, nothing of its content) to a public RFC 3161 timestamp authority — DigiCert (`timestamp.digicert.com`) unless you or an agent chose Sectigo (`timestamp.sectigo.com`) or FreeTSA (`freetsa.org`) — and stores its signed answer next to the recording, so third parties can check when the recording existed. The request goes through your proxy, without cookies. Off by default.

The websites you open in Nova are contacted by the browser engine as in any browser; that traffic is not covered by this list.

**Agent identification** (from version 1.0.0-alpha.21). On sites you list under Settings → Privacy & Security → **Agent identification** (Amazon is listed from the start), an agent can ask Nova to mark its tab as an agent. That tab's requests then carry `Agent/NovaAIWorkspace` in the browser identification (user agent), also requests the page makes to other sites, until the agent ends it, the tab closes or it moves to a site not on the list. Nothing else is added, and no tab is marked unless an agent asks for it.

### Third-Party AI Providers

When you use AI features in Nova (Claude, Codex, Gemini), your prompts and interactions are sent to the respective AI provider's API. Nova does not control how these providers handle your data. Please refer to their individual privacy policies:

- Claude: https://www.anthropic.com/privacy
- Codex/ChatGPT: https://openai.com/policies/privacy-policy
- Gemini: https://ai.google.dev/gemini-api/terms

Nova does not send your AI conversations to nova-cognitive.com or any other Nova server.

### MCP Server

Nova's local MCP server runs on localhost only by default. When enabled, it allows MCP-compatible tools on your machine to interact with Nova. This is a local communication channel — no data is sent to external servers through the MCP server unless you explicitly configure remote access.

On an agent's request, `read_text_structured` can return rendered page text as structured
messages, including declared roles, author labels and timestamps where available. The result
goes to the connected agent. If that agent uses a cloud service, it can transmit these contents
to its provider even when the MCP connection itself is local. This reading mode does not create
a separate conversation archive or load older messages automatically.

### Recorded Network Traffic

Nova can record the requests a page makes, including headers and bodies, and an agent can replay or
intercept them. This is off until you ask for it, and it changes nothing about where your data goes:

- **Nova does not store recorded traffic.** The recording lives in the page while the tab is open. No
  request, header or body is written to disk by this feature, and none of it is sent to
  `nova-cognitive.com`
- **The action log keeps metadata only** — which tool ran, on which host, whether it succeeded, how
  long it took and, if you switch that on, how many bytes the answer had. Never headers or bodies
- **What an agent receives, leaves your machine if that agent is a cloud service.** A recorded body
  handed to Claude, Codex or Gemini reaches that provider like any other part of the conversation —
  see "Third-Party AI Providers" above
- **`redact` masks credentials before an agent sees them** — tokens, cookies and credentials in URLs.
  Use it when the traffic is not yours to share
- **An interception rule is visible and temporary** — the toolbar shows it while it is armed, it is
  bound to one tab and a URL scope, and it expires on its own

### Screen Recordings

An agent can ask Nova to record a video of Nova's window (`nova.screen_record_start`), for example to
show a bug as it happens. This runs only when an agent starts it, and you see and control it:

- **What is recorded:** Nova's own window - tabs, address bar, the page in view and Nova's dialogs -
  and, unless the agent switches it off, the sound of Nova's pages. Other programs' windows and sound
  are never recorded. If you leave the mouse pointer over Nova, it is in the picture
- **A tab in the background** (since version 1.0.0-alpha.25): an agent can also record a tab you are not
  looking at. Nova asks you separately for this and names the website. Only that page is recorded,
  without sound, and the recording waits while you look at the tab
- **Calls are not recorded with sound:** while a page in Nova uses your microphone, the sound of the
  recording is silenced; the picture continues
- **You see it and can stop it:** a red light pulses on the recorded tab, in the toolbar and on Nova's
  taskbar button, and the toolbar button stops the recording. Minimizing Nova pauses it and, if Nova
  stays minimized, ends it
- **It stays on your machine:** the video is written to Nova's Exports folder
  (`ScreenRecordings`), or to a folder the agent names if you allowed local file access. Nova sends
  nothing of it to `nova-cognitive.com` and does not delete it automatically; delete it when you no
  longer need it
- **The agent receives the file's location and a quality check, not the video.** If the agent then
  opens or uploads the file, it reaches that agent's provider like any other part of the
  conversation - see "Third-Party AI Providers" above

### Saving Streamed Videos

Many sites stream a video in small parts, so the browser's own "Save video" cannot save it. Nova can
(Settings > General > Downloads, on by default):

- **What Nova notes while you browse:** for each tab, the addresses and sizes of the stream parts and
  playlists the page loads, and how much of the video the page has handed to the player. Nothing
  else of the page, and not the video itself
- **This stays in memory:** it is not written to disk, it is cleared when the tab goes to another
  page, it ends with the tab, and none of it is sent to `nova-cognitive.com` or anyone else
- **Only when you choose "Save video":** Nova loads the parts again from the site that serves them,
  with the cookies your tab would send to that site and through the same proxy as your other
  downloads, joins them on your computer and saves one file to your download folder
- **Protected videos are never saved:** encrypted and copy-protected streams are refused before
  anything is downloaded
- **Recording while it plays, only after you agree:** when the parts cannot be loaded again (some
  sites sign each part for a single request), Nova can offer to record the video while it plays.
  Only after you confirm does Nova reload the page and play the video from the start; the parts the
  page hands to its player are written to a temporary folder on your computer, joined into one file
  in your download folder, and the temporary files are deleted. Nothing is sent anywhere. Cancelling
  discards what was recorded; an incomplete recording is kept only if you choose to save it

### TLS Inspection

An agent can ask Nova to check a server's TLS certificate and configuration (`nova.tls_inspect`). This
runs only when an agent calls it:

- **Nova connects to the server the agent named**, over the same proxy route your browser uses, and
  reads what the server presents to every client. The result goes to that agent and is not stored
- **The optional subdomain lookup sends the domain name to crt.sh**, a public Certificate
  Transparency search operated by Sectigo. Only the domain is sent, nothing about you or your
  browsing. Nova asks crt.sh only when the agent requests this lookup explicitly
- **The action log keeps metadata only**, as for every other tool

### DNS Lookups

From version 1.0.0-alpha.21, an agent can ask Nova to look up the DNS records of a
name or address (`nova.net_dns`). This runs only when an agent calls it:

- **The name goes to the DNS servers the agent chose.** By default these are the DNS servers your
  computer already uses. Only when the agent asks for them does Nova also send the name to public
  resolvers: Cloudflare (1.1.1.1, USA), Google (8.8.8.8, USA) or Quad9 (9.9.9.9, Switzerland), or to
  a DNS server address the agent names. DNS queries are not encrypted, and they go directly from your
  computer, not through a proxy set in Nova; those servers see your IP address and the name asked
- **DNS over HTTPS only when the agent asks for it.** Then the question is encrypted on the way and
  goes to the HTTPS address of the chosen resolver (`cloudflare-dns.com`, `dns.google`,
  `dns.quad9.net`) or of a DoH server the agent names, through the same proxy as the browser. That
  server sees the name and your IP address, or the proxy's. The encryption hides the name from the
  network in between, not from the resolver
- **Delegation check only when the agent asks for it.** Then Nova follows the name from the DNS root
  servers down to the name servers of its zone and asks each of them directly, unencrypted and not
  through a proxy: the root servers, the servers of the top-level domain (for example Verisign for
  `.com`, DENIC for `.de`) and the zone's own name servers, plus any name server the agent names.
  Each of them sees your IP address and the name asked. Addresses from DNS that are not public are
  never contacted
- **Names of your own network are never sent to public resolvers** — single-label names, names
  such as `.local`, `.lan` or `.internal`, and private IP addresses
- **Nothing is stored.** The result goes to that agent; the action log keeps metadata only, as for
  every other tool

### Local Data Storage

All application data is stored locally on your machine:

```
%LOCALAPPDATA%\nova-cognitive\Nova\
```

Installations up to version 1.0.0-alpha.17 used `%LOCALAPPDATA%\NovaBrowser\`. The setups of versions 1.0.0-alpha.18 to 1.0.0-alpha.20 move that folder to the new location. From version 1.0.0-alpha.21 Nova uses only the new location and no longer moves the old folder: data still in `%LOCALAPPDATA%\NovaBrowser\` is no longer read, stays on your computer, and is removed together with the new folder when you choose to delete your personal data in the uninstaller.

This includes settings, browser profiles, history, favorites, vault entries, knowledge stores, conversation archives, logs, and task workspaces. You can delete this folder at any time to remove all Nova data. The uninstaller offers this option as well.

**Crash dumps:** If Nova or its terminal helper crashes, Windows stores a small memory snapshot of the crashed program (a minidump, at most five per program) in `%LOCALAPPDATA%\nova-cognitive\CrashDumps`. It can contain fragments of what the program held in memory at that moment, such as page addresses or text. The setup configures this so that a crash can be investigated at all. Nova never sends these files; they leave your computer only if you choose to share one with support. From version 1.0.0-alpha.21, if you do not want to keep them, turn off **Keep crash dumps** under Settings → Privacy & Security → Privacy; Nova then deletes them. You can also delete the folder at any time; the uninstaller's option to remove personal data deletes it as well.

**Server actions by agents:** When an agent changes something on one of your server connections through Nova (runs a command, sends input to a running command or terminal, uploads, deletes, renames or changes files, writes to or exports a database), Nova records it in a local journal: time and duration, the tool used, the command, database statement and file paths as the agent entered them, the exit code and outcome, the agent session and client, and the server's address and user name. Common forms of passwords, tokens and keys in that text are masked before it is stored; a password written in an unusual form can remain visible. What was sent as input to a command or typed into a terminal is never recorded, only its size. The journal lies in the `connector-journal` folder of the data folder above, is encrypted for your Windows user. Entries older than 90 days are deleted the next time Nova writes to or reads the journal. Nova never uploads it and writes nothing about it to your server. Agents connected to Nova can read it with the `nova.connector_history` tool.

**Server snapshots:** When an agent takes a server snapshot (`nova.server_snapshot`), Nova stores what a fixed set of read-only commands showed on that server: the names of running, enabled and failed services, listening network addresses and ports, mounted file systems with their device, fail2ban jail names and the firewall rules, together with the connection, the server's address and the time. Each snapshot lies in the `server-snapshots` folder of the data folder above, encrypted for your Windows user, and is deleted after 90 days. Nova never uploads snapshots and writes nothing to your server. Agents connected to Nova can compare them with `nova.server_snapshot_diff`.

**Document index** (from version 1.0.0-alpha.26)**:** If you approve a folder for the index, Nova reads the documents in it, recognises the text in scans and pictures on your computer, and stores their text, names, paths and dates in `docindex.db` in this folder, unencrypted. Nothing is read without your approval, and Nova sends none of it. AI agents connected to Nova can search and read this text, except in folders you keep to yourself; what an agent reads goes to the provider of its AI model. Agents can leave notes on documents, which are kept in `docindex-notes.db` beside it, are part of a backup, and are deleted along with the document's text; you can remove them too. If you enter a password for protected documents, Nova keeps it in `docindex-passwords.dat` beside it, encrypted for your Windows account (DPAPI), until you make Nova forget it; one that opens no document is not kept. Agents cannot read it, and the file is in no Nova backup. The text of the documents it opens is stored like that of the others. Files with typical password or key names are left out; a password in an ordinary document is stored along with its text. When a file disappears, its text is deleted after 30 days. When you remove a folder or leave out a subfolder, its text is deleted.

**Network scans** (from version 1.0.0-alpha.21)**:** When an agent scans a network with your approval (`nova.net_scan`), Nova contacts the addresses in that range from your computer: ping, short TCP connections to the listed ports, one time request to the devices (NTP, UDP port 123), with an SNMP access you set up under Settings > Connectors one read request to the devices in its targets and to no other address (SNMP, UDP port 161: the device's description, name and uptime; nothing on the device is changed) - with SNMPv2c it carries the access's community, with SNMPv3 it is preceded by a request without any login that asks the device for its SNMP identity, and it is signed with keys derived from your passphrases and, unless you chose signing only, encrypted; the passphrases themselves never leave your computer, and in your local network the usual device announcements (mDNS, SSDP/UPnP, WS-Discovery, NetBIOS). Reverse name lookups go to the DNS server your computer uses. Nova keeps what the devices answered in a device list: their addresses, hardware (MAC) addresses, names, manufacturer and model, open ports, when they were first and last seen, the name or note you or an agent gave a device, and for an SNMPv3 access the SNMP identity (engine ID) of each device that answered it, so that Nova notices when another device answers in its place. Device names can contain personal names (for example a phone named after its owner). The list is the file `netmonitor.db` in the data folder above; it is not encrypted. Scan records are deleted after 90 days, devices stay until you or an agent remove them (`nova.net_devices_update` with `forget`) or you delete the file. Nova never uploads the list. Agents connected to Nova can read it with `nova.net_devices`.

**Network monitors** (from version 1.0.0-alpha.21)**:** When you or an agent start a network monitor (toolbar button or `nova.net_monitor_start`), Nova keeps sending small test packets from your computer to that one target - an ICMP echo (ping) or a TCP connection attempt to the chosen port, by default once every one or two seconds - and, if the route is monitored, echoes to the routers on the way; it looks up the target's name again every 5 minutes through the DNS server your computer uses. This runs while Nova is open, also after a restart, until the monitor is paused or deleted; the toolbar shows a button while any monitor exists. Nova stores the measurements in the file `netmonitor-series.db` in the data folder above: the target's name and address, the addresses of the routers that answered, when each test was sent, whether it was answered and how long it took, and who started the monitor (an agent's name or "user"). The file is not encrypted. Single measurements are deleted after 14 days, per-minute and per-hour summaries after 90 days. From the measurements Nova also notes events - outages, packet loss, high latency, a changed route or address - with when they started and ended and, where it can tell, the addresses of the routers on the stretch where the problem probably was; events are deleted after one year, and at most 5,000 are kept per monitor. Deleting a monitor deletes all of its data at once, except a short log of when its events began and ended (the monitor's id, the kind of event and the two times, no address), which fastlanes read and which is deleted after 30 days. Nova never uploads the file. Agents connected to Nova can read the results with `nova.net_monitor_list` and `nova.net_monitor_report`.

**Fastlanes** (from version 1.0.0-alpha.21)**:** An agent can set up a fastlane - for example "notify me when this server has been down for 30 seconds". One that only notifies you, wakes the agent itself or calls an address on your computer or local network starts at once and Nova tells you; one that starts a run on your Claude account or calls an address on the internet asks you first (you can switch either question off in the settings), and you can pause or delete any fastlane in the agents panel. Nova stores the fastlanes in the file `agents-delivery.db` in the data folder above: their name, what they react to and do, which agent session proposed them, when they were approved (by you, or by Nova without asking), when you paused or rejected them, the network monitor events they took over (the monitor's id, the kind of event, its times and probable location) and the notifications they triggered. The file is not encrypted. Events are deleted after 7 days, the record of what a fastlane did after 2 days, a proposal you did not answer or rejected after 7 days, and a fastlane with everything it holds when it is deleted. If a fastlane is to wake the agent session that proposed it (you approve that session with the rest), Nova also keeps the events for that session in the same file: which session, a copy of up to 20 events, when the session was woken and took them, and the result and short summary (at most 500 characters) the agent reports back. Such a delivery expires after 24 hours if nobody takes it and is deleted 2 days after it ended; when the session ends, nothing is passed to another session. For waiting, the session gets a ticket; Nova stores only a fingerprint (SHA-256 hash) of it, deletes it after 7 days without use, and the waiting program talks only to Nova on your own computer. If you approve a fastlane with a web call, Nova sends a short message to exactly the address you approved each time the fastlane acts: the fastlane's id, name and version, the monitor's id and name, the kind of event, whether it began or ended, its time and a key that stays the same when Nova repeats the message - nothing an agent wrote, no cookies, no other measurements. The address belongs to whoever runs it (for example your status page, chat service or home server), and what happens to the message there is up to them; you see only the host before you approve, the full address is in the fastlane. Of each attempt Nova keeps in the same file only the result and the HTTP status, deleted with the record of what the fastlane did. If you approve a fastlane that starts a run, Nova starts the Claude program installed on your computer (Claude Code) without a window each time the fastlane delivers, signed in as you. The run gets the task you approved and, when it asks for them, the events and the results of the Nova tools you allowed for it; like any use of Claude Code, the program sends this to Anthropic under your account and Anthropic's terms. For each run Nova keeps a record in the same file: the fastlane and the delivery it served, when it started and ended, the process id, the exit code, the cost and number of turns the program reported and a short message (at most 500 characters). Each run also gets a folder in `nova-fastlanes` in the data folder above with the task, the settings the program uses to reach Nova on your computer (including Nova's access key and a key that is valid only for this run and for at most 12 hours), the program's output and its result. The folder is not encrypted. A run and its folder are deleted 7 days after it ended, and with the fastlane. From version 1.0.0-alpha.23 such a fastlane can also list programs on your computer the run may start - for example a project's scripts or git - with the folder they start in and the names (never the values) of your environment variables they get; Nova asks you about every such list, also when it changes, and stores the programs' full paths with the fastlane. They run with the rights of your Windows user: Nova limits which programs start, not what they read, change or send. What a program prints (the last 64 KB of its output and of its error output) goes to the run as the tool's result, and with it to Anthropic like any other tool result. Of each start Nova keeps only the command's name, how it ended, the exit code and the duration in the fastlane's log in the same file, deleted after 14 days or with the fastlane; never the values the run passed to it and never its output. A fastlane that wakes an agent can carry a briefing - instructions for that agent which you approve word for word; it is stored with the fastlane like the rest of the contract. The agent a fastlane wakes can also keep notes for its next wake-up (`nova.fastlane_memory_set`): short texts under a key it chooses, for example what it offered a buyer and what the buyer answered, so they can contain names and messages of other people from the pages it worked on. Nova stores these notes in the same file, the text encrypted for your Windows account (DPAPI), with the time and the run or session that wrote them. Nova does not delete them by age: they stay until you delete them in the agents panel or delete the fastlane. Only the session or run the fastlane wakes can read the text, and only while it works on a delivery; other agents see the keys and the number of notes. Nova never uploads the file. Agents connected to Nova can read it with `nova.fastlane_list` and `nova.fastlane_get`; the events themselves only reach the session or run the fastlane wakes.

**Agents overview and history** (from version 1.0.0-alpha.21)**:** While coding agents (for example Claude Code or Codex) are connected to Nova, the toolbar shows which ones are running, what they are doing in Nova and how many tokens they used. For the token count, Nova reads the agent's own conversation files on your computer (Claude Code: `.claude\projects` in your user folder, Codex: `.codex\sessions`) and takes only the token numbers from them; it does not keep or send their text. From version 1.0.0-alpha.23 the overview also shows each session's name and whether the agent is working, waiting for you, resting, was interrupted by you or has reached its usage limit, and until when. For that Nova reads what the agent keeps about itself on your computer: for Claude Code its session files (`.claude\sessions`) and the last message of the conversation file, only to see whether you interrupted it or a usage limit stopped it; for Codex the turn marks and usage limits in the conversation file and the name in its thread list (`state_*.sqlite`; a thread without a name appears with the first line of its first message); for Antigravity its conversation list and the last step of the conversation (`.gemini\antigravity-cli`). Nova keeps this only in memory while it runs and never uploads it; agents connected to Nova can ask for the names and states. Also from version 1.0.0-alpha.23 you can set an agent to always reachable, or tell the agent to do it itself. Nova then opens its closed session again when an event, an answer of yours or a message waits for it. When Nova opens a Claude Code session, it reads in the conversation file whether Claude ran a command or changed a file in it, so that it keeps this access. For always reachable agents Nova keeps in the file `agents-delivery.db`, not encrypted, for each of them: the agent program, the conversation id, the session's name and working folder, the Nova session and process it last ran in, who set it and when, when the session was closed, when and how often in a row Nova opened it, and when Nova told you about it. The entry goes when you set the agent back to Normal; **Clear history** does not remove it. A session Nova opens is the agent program on your computer, signed in as you: like any use of it, it sends the conversation to its provider under your account. Its first message is a fixed text of Nova's that says how many events, answers and messages wait. Nova stores a history of the agent sessions in the file `agents-history.db` in the data folder above: the agent program and its version, the working folder, the conversation id, the process of Nova's connector it ran in (so that a session that still runs shows up again after Nova restarts), when the session was first and last seen, how and when it ended (including the exit code), whether Nova started it, how many Nova tools it called and its latest token count. For an activity graph it also keeps, per session and per 5 minutes, how many Nova tools were called and how many tokens were added, plus for each conversation the token count already taken into account, so that nothing is counted twice after a restart. For the usage statistics it also keeps hourly and daily totals per project and agent program (Claude, Codex, Antigravity, other): how many Nova tools were called, how many of those calls came from sessions without a token count, and how many tokens were added. A project is the working folder, or the Git repository it belongs to; these totals contain the project's folder path but no session or conversation id. The file is not encrypted. A session is deleted 30 days after it ended or was last seen, the 5-minute activity after 8 days, the hourly totals after 35 days and the daily totals after 13 calendar months (the current month and the twelve before it); **Clear history** at the bottom of the agents panel deletes all of it at once. Nova never uploads the file. So that the emergency stop and a blocked agent session still hold after Nova is restarted, Nova keeps them in the file `agent-safety.json` in the same folder: when the emergency stop was switched on and why, and for each session you blocked its session id and when you blocked it. The stop leaves the file when you release it, a block when you lift it or after 7 days.

**Messages between agents** (from version 1.0.0-alpha.23)**:** When you switch this on (Settings → AI & agents → Features → Agent messages; it is off by default), your agents can write to each other through Nova (`nova.agent_messages`), and you can write to them in the agents panel. Nova stores the messages in the file `agents-delivery.db` in the data folder above. The text is encrypted for your Windows account (DPAPI). Not encrypted are: who wrote it and whom it went to (session id, conversation id, agent program, session name and working folder), whether it was a question or at your request, when it was sent, read and answered, why it did not get there or was not answered, up to which message you have read, and when Nova stopped agents that wrote to each other too often in a row or you let them go on. Nova deletes a message after the time you set (30 days by default; you can also keep messages until you delete them) or when you choose **Delete all messages**, which leaves out a question whose answer an agent still waits for. From version 1.0.0-alpha.24 a message that was answered is deleted together with its last answer, and you can enter a name for yourself: Nova keeps it unencrypted in its settings file and tells it to every agent that uses the messages. An agent gets only the messages that went to it and the answers of others to what you wrote to several agents. Nova sends none of this to its own server. An agent that reads a message sends it to its provider with the rest of its conversation, under your account, like everything else it works with. From version 1.0.0-alpha.26 agents can send pictures along, for example a screenshot: Nova keeps a copy, at most 2000 pixels on its longest side, in the same file. The picture and its file name are encrypted like the text; its size in pixels and its format are not. It is deleted together with its message, and an agent that looks at it sends it to its provider in the same way. From version 1.0.0-alpha.24, while this is on and Google Antigravity is installed, Nova also creates its own folder `.gemini\config\plugins\nova-messages` in your user folder. Through it Antigravity asks Nova on your computer before each step whether you wrote to that agent; Nova uses only the conversation id for this and keeps nothing of the rest. You can switch this off under Hooks in the same settings, which removes the folder's files.

**Specialists** (from version 1.0.0-alpha.26)**:** You can make an agent responsible for one thing for good. Nova stores this in the file `agents-delivery.db` in the data folder above, not encrypted: the name, the description you or the agent wrote (what it is there for, what one can give it, what it does not do, its websites and folders, search words), which conversation holds the role, when it was created, changed or paused, which sessions held it before (deleted after 30 days) what you agreed with it, and what agents asked you about it (deleted after 14 days). What a specialist knows, its playbook and its handover, are text files in the folder `specialists` of the data folder, not encrypted; who changed them and their earlier versions are in `specialists-meta`. You and the specialist write them, and Nova gives them only to the agent that is this specialist. Every agent connected to Nova can read these descriptions with `nova.specialist`, and what an agent reads goes to the provider of its AI model. Tasks that are still open with a specialist are kept until they are done, also beyond the time you chose for messages. You can change or end a specialist at any time in Nova's explorer; ending it deletes its description and what you agreed with it, and its playbook and handover become a note of yours, which your agents can read. Earlier versions of them stay in the data folder until you delete them there. Nova sends none of it to a server of ours.

**Account rules** (from version 1.0.0-alpha.21)**:** You or an agent can set a rule for a site and one of your accounts there (`nova.account_rule`): how long agents wait between actions and between sending something, and how much they may send per day. Nova stores the rules in the file `account-rules.db` in the data folder above: the site, whether its subdomains count too, which account it means (a sandbox, your normal tabs or private tabs), who set it (you, or an agent's session), the limits, button texts that mean "send" on that site and the reason given. While a site has a rule, Nova notes each agent action there in the same file: the site, the account, whether it was a send or another action, the Nova tool, the agent session, when it started and ended and whether it went through - never what was typed or what the page showed. This also applies to private tabs when the rule is for private tabs, although private tabs otherwise keep nothing. These entries are deleted after 2 days; a send whose outcome stayed unclear is kept until you or an agent record whether it went through, so that nobody sends it a second time. When a site says an account is blocked, an agent can lock it, and Nova locks it by itself when a site with a rule answers with a block page (HTTP 403, 429 or 503): Nova then stores the site, the account, who reported it, what the page said (or the HTTP status) and the page's address (up to 512 characters), and refuses every agent send there until you lift the lock. The file is not encrypted. Rules stay until they are deleted, locks until you lift them. Nova never uploads the file. Agents connected to Nova can read it with `nova.account_rule`.

**Row runs** (from version 1.0.0-alpha.21)**:** An agent can have Nova repeat the same steps for every row of a list in the background (`nova.run_rows`), for example to update the prices of many listings. So that such a run survives a restart and nothing is done twice, Nova stores it in the file `sequence-runs.db` in the data folder above: the steps, the rows as the agent passed them (they can contain anything the agent put there, such as addresses, prices, names or texts), which agent started it and on which tab, and for each row its state, the reason it ended, how long it took, up to 4 KB of what its read steps returned from the page and, for a row that did not end well, up to 2 KB of its last steps without their results. Before each action Nova notes the row, the step and the tool. The file is not encrypted. A run is deleted with its rows and notes 7 days after it ended. The file does not go into a Nova backup. Nova never uploads it. Agents connected to Nova can read the state and the row results with `nova.run_rows_status`; the rows' own values are not returned.

**Session recordings:** An agent can record what a tab does for later analysis (`nova.session_record_start`): the requests with their addresses, status and timing and, depending on what the agent asks for, headers, request and response bodies, WebSocket messages, console output, page errors, the agent's own actions and copies of the page. A recording can therefore contain anything the page showed or sent, including personal data and sign-in tokens. Nova writes it to the `Recordings` folder of the data folder above, every entry encrypted with a key that is protected for your Windows user. A normal recording ends after at most 72 hours; from version 1.0.0-alpha.23 an agent can set up a continuous recording for up to 30 days, of one tab or of every tab of one website in a sandbox (including tabs opened later; while such a tab shows another website, nothing of it is recorded). Nova tells you when it is set up, when its end moves, a day before it ends and when it ends, and shows it in the agents panel, where you can stop it. If the agent asked for it when setting it up, it continues by itself after Nova restarts, and Nova tells you; otherwise it waits until an agent continues it. It is stored in parts of a few hours and has a storage limit (2 GB unless the agent chooses between 256 MB and 20 GB); near the limit Nova deletes its oldest part. Recordings are deleted automatically a number of days after they ended, a continuous recording counted from its end (7 unless you change it in the session-recording settings; up to version 1.0.0-alpha.22 counted from their start). An agent can export a recording as plain files into a `decoded` folder inside the recording, with tokens masked unless it asks otherwise. Recordings do not go into a Nova backup. Nova never uploads them; what an agent reads from them reaches its provider if that agent is a cloud service. If the agent asks for the class `api_shapes` (from version 1.0.0-alpha.23), Nova also keeps what the JSON interfaces of the visited website looked like: per call the method, the address without ids and values, the names of the parameters, the status and the field names with their types, never the values; keys that are values themselves (numbers, dates, e-mail addresses) are replaced by a placeholder. This lives in the `ApiShapes` folder of the data folder, one file per day for each sandbox and website, encrypted for your Windows user, with folder names that name no website and no sandbox. It stays for 90 days (at most 200 MB in total; an agent can change both, to 1 to 365 days and 10 MB to 10 GB), also after the recording is deleted, and is deleted with the sandbox or when its history is cleared, for the normal tabs when their history is cleared. An agent can see what is stored there (website, sandbox, size, days) and delete all or part of it. It does not go into a Nova backup and is never uploaded. If the agent asks for the class `error_timeline` (from version 1.0.0-alpha.23), Nova also keeps the errors of the visited website over days: per error its kind (for example a script error, an error answer, a failed or blocked request), its message as a template in which numbers, ids, e-mail addresses, web addresses, tokens and quoted text other than a programming name are replaced by placeholders (never the page's text as it stood), the script path and function where it happened, the address of a failed request without ids and values, how often it happened per quarter hour, and references to the recording it came from; alongside it the minutes recorded, the number of pages and requests, and fingerprints of the loaded scripts' contents (not the scripts). This lives in the `ErrorTimeline` folder of the data folder under the same rules as `ApiShapes`: encrypted for your Windows user, folder names that name no website and no sandbox, 90 days and at most 200 MB unless an agent changes it (1 to 365 days, 10 MB to 10 GB), deleted with the sandbox or its history, visible to an agent and deletable by it, not in a Nova backup, never uploaded. With the class `credential_timeline` (from version 1.0.0-alpha.23), Nova also keeps over days which logins and tokens the visited website uses - never their values: per cookie, Authorization header, header, address parameter or token in a JSON answer whose name marks it as a login its name (a name that carries its own id only as a short code), for a cookie its domain, path and attributes, a fingerprint of the value made with a secret key of your installation that differs per sandbox (it recognizes the same value again but does not reveal it), when it expires, for a JSON Web Token the times it states and its algorithm (issuer, audience and key id only as short codes; the user id and every other content not), when it was set, sent, replaced, refused by the browser or deleted and by which address, and for a request answered "not signed in" or "not allowed" which of these it carried; alongside it the minutes recorded and the number of requests. This lives in the `CredentialTimeline` folder of the data folder under the same rules as `ErrorTimeline`, but for 30 days and at most 50 MB unless an agent changes it (1 to 365 days, 10 MB to 10 GB). When an agent asks where in a website's code a request or an error comes from (`nova.bundle_modules`, action `locate`, from version 1.0.0-alpha.23), Nova reads the scripts the tab has already loaded; only if the agent asks for it, Nova requests the website's source map file, which maps the delivered code back to its original source, from that website through the tab, without your cookies unless the agent asks for them. Nova keeps such a file only in memory while it runs, never on disk, and never uploads it.

**Payment cards** (from version 1.0.0-alpha.21)**:** You can store payment cards in Nova (Settings → Passwords → Payment cards) so that an agent can fill them into a checkout. Nova keeps them in `vault-cards.dat`, encrypted for your Windows account (DPAPI); a security code you choose to store is encrypted a second time. Stored per card: a name, the name on the card, the number, expiry month and year, optionally the security code, whether you or an agent added it, and when. The same file lists the shop addresses where a card was filled, so the approval dialog can point out a shop seen for the first time; the list is deleted with your last card, or with the file. Your Nova PIN is kept only as a salted hash (`vault-cards-pin.dat`, PBKDF2-SHA256). Neither file goes into a Nova backup. An agent never receives the card number or the security code: it sees a card's name, brand, last four digits and expiry, and while the approval dialog is open it can see the shop, the card name and the last four digits shown there. Nova types the values into the fields you approved, for the shop and payment provider the dialog names; from then on the tab gives agents nothing until you close it or lift the lock. An approval you let last (at most 24 hours) is kept only in memory and ends when Nova closes. Nova sends none of this to its own server.

**Purchase budget** (from version 1.0.0-alpha.21)**:** You can set a budget in one currency within which agents may buy for you without asking (Settings → Passwords → Purchase budget). Nova keeps it in `purchase-budget.dat`, encrypted for your Windows account (DPAPI): the amount, the currency, when you set it, whether it starts anew every month, the most one purchase may cost, whether buying on their own is switched on and, from version 1.0.0-alpha.24, which stored card you released for it (an internal ID, never the number) and whether payment methods stored at shops are allowed. For each purchase an agent starts within it, the same file stores the shop address, the address of the payment provider if there is one, which stored card was used (an internal ID, never the number), the amount and currency, the agent's name and session, the tab, where the purchase stands (reserved, card entered, started, outcome unclear, released) and an amount you booked back, with times. The purchases of your current budget stay in the file; of earlier budgets Nova keeps the last 200 settled ones, and purchases whose outcome stayed unclear until you settle them. If the file cannot be read, Nova moves it aside next to it instead of deleting it when you set a new budget. The file does not go into a Nova backup. Agents connected to Nova can read the figures (currency, total, left, reserved, spent, unclear) and, from version 1.0.0-alpha.24, the name, card network and last four digits of the released card with `nova.purchase_budget_status`, not the list of purchases. Nova sends none of this to its own server.

**Printing by agents** (from version 1.0.0-alpha.26)**:** An agent can print a tab, a PDF or an image on a printer you have set up in Windows (`nova.print`). Nova hands the pages to Windows, which sends them to that printer; what a network printer or its maker's driver does with them is up to that maker. To do so Nova writes the page of a tab as a PDF, and the preview an agent asks for as a picture, into the `Print` folder of its temporary files. The PDF is deleted when it has been printed; previews, which can show names and addresses, are deleted at the first print or preview after they are a day old. The settings keep the names of the printers you released or closed for agents and your number of sheets per hour. What agents printed Nova keeps in the file `print-history.db` in the data folder above, so that they can see whether something was already printed: the title and the file name, a checksum of the file, the printer and the paper, the number of sheets, the time and how it ended, the agent and its session. What stands on the pages is not kept. The file is not encrypted. An entry is deleted with the first print after 90 days, or after the number of days you choose in the settings. To see whether a printer answers, Nova asks a USB printer for its status and opens a connection to a network printer without sending it anything. The connected agent can read the names, states, locations and papers of your printers, this history, and how many other jobs wait at a printer, their size, state and time, but not their titles. Before an agent deletes, pauses or restarts jobs that no agent started, Nova asks you and shows you their titles. Nothing of this goes to a server of ours.

**List of exports** (from version 1.0.0-alpha.26)**:** So that you find again what Nova and your agents made for you, Nova keeps a list of these files in `finished-files.db` in the data folder above: where the file lies, its size, which tool and which agent made it, in which session, when, and when an agent last printed it. What is in the files is not kept in the list, and the list is not encrypted. It holds the newest 1,000 results and 300 working files; older entries are deleted. Files made from an InPrivate tab are never written to it. You empty it with **Clear** in the panel; the files themselves stay where they are. Connected agents can read the list. Nothing of this goes to a server of ours.

**Staying signed in across restarts** (from version 1.0.0-alpha.21)**:** Many sites keep your login in session cookies, which every browser deletes when it closes. For a site you or an agent choose (an agent asks you first; Settings → AI & agents → Confirmations & audit → "Stay signed in across restarts on these sites"), Nova saves these session cookies of that site when it closes normally and sets them again at the next start. It keeps them in `kept-logins.dat`, encrypted for your Windows account (DPAPI): name, value, domain, path and the cookie's flags, for each profile (browser tabs or a sandbox). Nova deletes the file as soon as it reads it at the next start; after a crash or if the file is older than 7 days it restores nothing, and at a normal close without any such site it deletes the file. Private tabs and throwaway sandboxes are never kept. The list of sites (site, profile, who set it, an optional reason, when) is stored in `settings.json`; the cookie file does not go into a Nova backup. Agents connected to Nova can read which sites are kept with `nova.cookie_keep_login`, not the cookie values. Nova sends none of this to its own server. If you or an agent also switch on keeping the session awake for such a site (from the version after 1.0.0-alpha.22), Nova asks that site for one of its pages every few minutes while Nova runs (by default every 15 minutes, its start page), from an open tab on that site and with that site's cookies, so the site does not sign you out for being idle; the site sees these requests as it sees your own visits. Nova only notes when it last asked and the answer's status code, in memory, until Nova closes.

**Notifications:** Nova keeps a local notification history containing message text, source website,
time, pictures when supplied, and the originating tab, sandbox, or browsing profile needed to open
the right source. This can include notifications received in private tabs: ending a private session
does not itself delete the notification history. Read or cleared notifications may remain in the
local history database until the configured retention period removes them. Windows also receives
the content of notifications shown through its notification system; Windows notification settings
control that separate copy. Nova does not upload notification history to its own server.

### Children

Nova AI Workspace is not directed at children under 13. We do not knowingly collect data from children.

### Contact

For privacy-related questions: [email contact](#controller-and-contact). See Controller and Contact above for postal details.

---

## Deutsch

### Verantwortlicher und Kontakt

**Joel Aniol** ist Verantwortlicher für an Nova übermittelte Berichte und Supportkorrespondenz. Es gibt keinen gesonderten Datenschutzkontakt; richte Anfragen direkt an Joel Aniol.

Postanschrift:

![Postalische Kontaktdaten des Verantwortlichen](assets/legal/contact-identity.png)

E-Mail-Kontakt:

![E-Mail-Kontakt für Datenschutz und Support](assets/legal/contact-email.png)

Die Kontaktbilder erschweren einfaches automatisiertes Auslesen; sie garantieren keinen Schutz vor Scraping oder OCR. Eine zugängliche Textfassung der Kontaktdaten kann über die Kontaktwege in den [rechtlichen Hinweisen](docs/legal-notice.md) angefragt werden.

### Zwecke und Rechtsgrundlagen

Soweit die DSGVO gilt, werden für die angegebenen Zwecke folgende Grundlagen verwendet. Eine Anfrage ist keine Einwilligung in sachfremde Verarbeitung.

| Verarbeitung | Zweck und Rechtsgrundlage |
| --- | --- |
| Optionale Crashberichte (Versionen bis 1.0.0-alpha.24) | Deine konkrete, freiwillige Einwilligung in die Übermittlung des angezeigten Berichts: Art. 6 Abs. 1 lit. a DSGVO. Ablehnung verhindert nicht die normale Nutzung. Du kannst die Einwilligung für weitere Verarbeitung durch Kontaktaufnahme widerrufen; die Rechtmäßigkeit vorheriger Verarbeitung bleibt unberührt. |
| Anfragen, Einwände und Datenschutzkorrespondenz | Vertragsbezogene Anfragen: Art. 6 Abs. 1 lit. b; geltende Rechtspflichten oder Betroffenenrechte: Art. 6 Abs. 1 lit. c; sonstige erforderliche Korrespondenz: Art. 6 Abs. 1 lit. f jeweils unter Abwägung deiner Rechte. |

Wenn Nova `nova-cognitive.com` kontaktiert, erhält der Webserver Verbindungsdaten. Erforderliche Hosting- oder Dienstleister können diese in unserem Auftrag verarbeiten; weitere Empfänger benötigen eine anwendbare Rechtsgrundlage. Websites und KI-Anbieter erhalten Daten direkt nach ihren eigenen Regeln, wie unten beschrieben.

### Aufbewahrungs- und Löschkriterien

- **Lokale Nova-Daten:** verbleiben im lokalen Profil, bis du sie löschst, eine eingestellte Aufbewahrungsdauer sie entfernt oder du beim Deinstallieren ihre Entfernung wählst. Einzelne Funktionen können lokale Historie nach dem Verschwinden eines sichtbaren Eintrags behalten; der Benachrichtigungsverlauf ist unten erläutert.
- **Übermittelte Crashberichte:** werden zur Untersuchung des gemeldeten Fehlers und für zugehörigen Support aufbewahrt. Nach Wegfall dieses Zwecks benötigt weitere personenbezogene Speicherung eine gesonderte anwendbare Grundlage. Widerrufs- und Löschanfragen werden entsprechend geprüft.
- **Support- und Datenschutzkorrespondenz:** wird während der Bearbeitung und soweit für zugehörige Pflichten oder Rechtsansprüche erforderlich gespeichert.

Dies sind zweckbezogene Kriterien, keine Zusage eines implementierten festen Löschintervalls. Für Crashberichte ist hier derzeit keine feste automatische Tagesfrist angegeben. Kontaktiere uns für Löschung oder Auskunft über die Aufbewahrung deiner Daten. Gesetzliche Aufbewahrung verhindert Löschung nur in ihrem tatsächlichen Anwendungsbereich; sie rechtfertigt keine pauschale unbegrenzte Speicherung sämtlicher Daten.

### Deine Rechte

Soweit anwendbar und unter den gesetzlichen Voraussetzungen kannst du Auskunft, Berichtigung, Löschung, Einschränkung und Datenübertragbarkeit verlangen. Du kannst Verarbeitung auf Grundlage berechtigter Interessen widersprechen und Einwilligungen jederzeit für weitere Verarbeitung widerrufen. Du kannst dich bei einer zuständigen Aufsichtsbehörde beschweren, darunter dem [Bayerischen Landesamt für Datenschutzaufsicht](https://www.lda.bayern.de/de/index.html). Kontakt: [E-Mail-Kontakt](#verantwortlicher-und-kontakt). Eine verhältnismäßige Identitätsprüfung kann nötig sein, um Daten nicht an eine andere Person herauszugeben.

Die Lizenzprüfung ist eine technische Prüfung der Lizenzdatei auf deinem Rechner. Sie erlaubt keine Verhaltensprofile oder automatisierte Bewertung deiner Eignung als Person. Ein Verkauf personenbezogener Daten oder Werbenutzung von Lizenz- und Crashberichtsdaten ist durch diese Erklärung nicht gestattet.

### Überblick

Nova AI Workspace ist darauf ausgelegt, deine Daten lokal zu halten. Es werden keine Nutzungsanalysen gesammelt, dein Browserverhalten wird nicht getrackt und es wird kein Verhaltensprofil von dir erstellt. Nova kontaktiert seinen eigenen Server (`nova-cognitive.com`) für Absturzberichte nur in Versionen bis 1.0.0-alpha.24, und dort nur für **optionale, von dir bestätigte Absturzberichte** nach einem unsauberen Beenden; ab Version 1.0.0-alpha.25 sendet Nova keine. Ab Version 1.0.0-alpha.21 prüft Nova seine Lizenz offline an einer signierten Lizenzdatei und sendet dafür keine Daten; der Lizenzserver, den Versionen bis 1.0.0-alpha.20 nutzten, ist abgeschaltet (siehe „Lizenz“ unten). Einige Funktionen verbinden sich außerdem direkt mit anderen Diensten; sie stehen unter „Verbindungen zu anderen Diensten“. Nova hält Browserprofile und gespeicherte Workspace-Daten lokal. Daten, die du an Websites, verbundene Agenten oder (bis 1.0.0-alpha.24) über einen optionalen Absturzbericht sendest, können deinen Rechner wie unten beschrieben verlassen.

### Was Nova NICHT sammelt

- Nova lädt die Browserverlauf-Datenbank nicht auf seinen eigenen Server hoch
- Keine Nutzungsanalysen oder Telemetrie im Normalbetrieb
- Kein Verhaltens-Tracking, kein Browser-/Canvas-Fingerprinting, kein Nutzungsprofiling
- Keine automatische Erfassung deiner Dateien, Inhalte oder Aktivitäten
- Keine Werbe-Identifikatoren

### Lizenz

**Ab Version 1.0.0-alpha.21: Lizenzdatei, keine Übertragung.** Nova prüft seine Lizenz auf deinem Rechner an einer von Joel Aniol signierten Lizenzdatei. Für diese Prüfung sendet Nova nichts und braucht keine Internetverbindung; es gibt keine E-Mail-Adresse, keinen Lizenzschlüssel, keine Gerätekennung und keinen Gerätenamen zu übertragen. Jedes Setup bringt eine Beta-Lizenzdatei für genau diese Version mit (sie enthält Lizenzart, eine Zertifikats-ID, die Build-ID der Version, Ausstellungs- und Ablaufdatum und keine personenbezogenen Daten). Eine gekaufte Lizenzdatei enthält, sobald Käufe angeboten werden, zusätzlich den beim Kauf angegebenen Namen des Lizenznehmers, eine Lizenz-ID, die Zahl der Plätze und das Ende des Updatezeitraums; eine E-Mail-Adresse enthält sie nicht. Nova speichert sie im lokalen Profil (`license\license.novalicense`), zeigt Lizenznehmer und Lizenzart unter **Einstellungen → Über Nova** an und nimmt sie in die Nova-Sicherung auf, damit eine Wiederherstellung die Lizenz zurückbringt. Novas Log hält nur das Ergebnis der Prüfung fest, nie den Lizenznehmer.

Ältere Aktivierungsdateien früherer Versionen bleiben ungelesen im Profil liegen, damit eine Rückkehr zu einer früheren Version weiter funktioniert; die Deinstallation mit „persönliche Daten löschen“ entfernt sie.

**Versionen bis 1.0.0-alpha.20: Der Lizenzserver ist abgeschaltet.** Diese Versionen aktivierten die Lizenz online unter `nova-cognitive.com`. Diesen Dienst gibt es nicht mehr, und die dort gespeicherten Aktivierungsdaten sind gelöscht. Eine so alte Version kann noch versuchen, ihn zu erreichen: Eine solche Anfrage enthält die dort eingegebene E-Mail-Adresse und den Lizenzschlüssel, die Nova-Installations-ID, eine gehashte Gerätekennung, den Gerätenamen, grundlegende Windows-Angaben und die Nova-Version und wird nicht als Aktivierung verarbeitet. Installiere die aktuelle Version, dann enden diese Anfragen.

### Optionale Adresszeilen-Diagnose

Wenn du Entwickleroptionen und Host-Performance-Zeiten aktivierst, protokolliert Nova technische Messwerte der Adresszeile im lokalen Anwendungslog, um Verzögerungen und Flackern zu untersuchen. Dazu gehören verstrichene Zeiten, Vorschlagszahlen, Textlängen, Cursor- und Auswahlpositionen, Popup-Wechsel und Navigationsereignisse. Diese Diagnose zeichnet die eingegebenen Adressen oder Suchphrasen nicht auf. Sie ist standardmäßig aus und erfasst keine weiteren Messwerte, sobald Host-Performance-Zeiten deaktiviert sind.

Diese Messwerte werden nicht automatisch übertragen. Wenn du einen Absturzbericht sendest (Versionen bis 1.0.0-alpha.24), kann dessen Anwendungslog-Auszug sie enthalten, wie unten beschrieben.

### Absturzberichte (Versionen bis 1.0.0-alpha.24, nur auf Zustimmung)

Ab Version 1.0.0-alpha.25 bietet Nova keine Absturzberichte mehr an und sendet keine. Die Logs bleiben auf deinem Computer; sie verlassen ihn nur, wenn du oder ein Agent mit deiner Zustimmung Teile davon in einen Bericht übernimmt. Der Rest dieses Abschnitts gilt für Versionen bis 1.0.0-alpha.24.

Wenn Nova nicht sauber beendet wurde (Absturz, erzwungenes Beenden, Systemfehler), wird beim nächsten Start ein Dialog angezeigt, der das Senden eines Absturzberichts anbietet.

**Dies geschieht ausschließlich auf Zustimmung (Opt-in):**
- Du siehst den vollständigen Berichtsinhalt als JSON-Vorschau vor der Entscheidung
- Du wählst "Senden" oder "Nicht senden"
- Bei "Nicht senden" wird nichts übertragen
- Es werden keine Daten automatisch oder im Hintergrund gesendet

**Was ein Absturzbericht enthält:**
- Nova-Version und Anzeige-Version
- Betriebssystem-Version, Edition und Build-Nummer
- Pseudonyme Installations-ID (zufällig generiert, um Berichte einer Installation zuzuordnen)
- Anwendungs-Log-Ende (letzte 200 Zeilen des vorherigen Programmlaufs)
- Absturz-Ausnahmetyp und Stack-Trace
- Anwendungslaufzeit zum Zeitpunkt des Absturzes
- Geöffnete Tab-URLs, aktiver Tabindex und Tabanzahl sowie Namen/Kennungen aktiver Sandboxes
- Berichtszeitpunkt, Kennung des abgestürzten Laufs und dessen Startzeit, soweit verfügbar

**Was ein Absturzbericht NICHT enthält:**
- Der Builder fragt für den Bericht keine echten Namen, E-Mail-Adressen oder Kontodetails gesondert ab
- Keine Passwörter, API-Schlüssel oder Authentifizierungs-Tokens
- Keinen Browserverlauf über die zum Absturzzeitpunkt offenen Tabs hinaus
- Keine Dateiinhalte, Downloads oder lokale Dokumente
- Keine Cookies oder Sitzungsdaten

Berichtsauszüge und URLs können dennoch personenbezogenen oder vertraulichen Kontext enthalten. Prüfe den angezeigten Bericht vor dem Senden; automatische Maskierung garantiert nicht, dass jedes sensible Detail entfernt wurde.

**Automatische PII-Schwärzung:**
Bevor der Bericht dir angezeigt wird und bevor er gesendet werden könnte, schwärzt Nova automatisch:
- Lokale Dateipfade → `<redacted-path>`
- E-Mail-Adressen → `<redacted-email>`
- Bearer-Tokens → `Bearer <redacted>`
- Autorisierungs-Header → `<redacted>`
- Cookie-Werte → `<redacted>`
- URL-Query-Parameter werden entfernt (nur Schema, Host und Pfad bleiben erhalten)

**Wohin Absturzberichte gesendet werden:**
- Endpunkt: `nova-cognitive.com`
- Protokoll: HTTPS (verschlüsselt bei der Übertragung)
- Keine Drittanbieter-Analysedienste sind beteiligt
- Berichte werden ausschließlich zur Diagnose und Behebung von Fehlern verwendet

### Verbindungen zu anderen Diensten

Neben den oben beschriebenen Anfragen älterer Versionen kontaktiert Nova selbst diese Dienste. Jeder erhält deine IP-Adresse und die bei der jeweiligen Funktion beschriebenen Anfragedaten:

- **Update-Prüfung — GitHub** (`api.github.com`). Nova fragt bei GitHub nach der neuesten Version, höchstens etwa einmal am Tag und wenn du auf **Nach Updates suchen** klickst. Installierst du ein Update, wird die Setup-Datei von GitHub geladen. Standardmäßig an; abschalten unter Einstellungen → Info mit **Automatisch nach neuen Versionen suchen**.
- **Suchvorschläge — deine Suchmaschine.** Während du in die Adressleiste tippst, sendet Nova den getippten Text an deine Standardsuchmaschine (Google, sofern du nichts anderes gewählt hast, sonst Bing oder DuckDuckGo), um Suchvorschläge anzuzeigen. Liefert diese keine, fragt Nova bei DuckDuckGo. Standardmäßig an; abschalten in den Einstellungen mit **Suchvorschläge aus dem Internet**.
- **Sprachmodelle — Hugging Face** (`huggingface.co`). Nur wenn du oder ein Agent ein zusätzliches Transkriptionsmodell installiert, wird es von dort geladen. Das Basismodell liefert Nova mit.
- **Proxy-Prüfung — ipify** (`api.ipify.org`). Nur wenn du einen Proxy nutzt: Solange er aktiv ist, fragt Nova diesen Dienst etwa alle 30 Sekunden, und bei jedem Test durch dich oder einen Agenten, welche öffentliche IP-Adresse der Proxy zeigt. Die Anfrage läuft über den Proxy, ipify sieht also dessen Adresse.
- **WebView2-Laufzeit — Microsoft.** Nur wenn die Browser-Engine fehlt oder beschädigt ist, lädt Nova sie von Microsoft.
- **Favoriten-Symbole — die Websites deiner Favoriten.** Für einen Favoriten ohne Symbol fragt Nova die Website dieses Favoriten nach ihrem Symbol (Startseite und `/favicon.ico`): nach einem Lesezeichen-Import, höchstens einmal am Tag für Favoriten, die noch keins haben, und wenn du im Favoriten-Panel **Favicons erneuern** wählst. Die Anfrage läuft über deinen Proxy, ohne Cookies; das Symbol wird auf deinem Computer gespeichert. Beim Import aus Chrome oder Edge übernimmt Nova zuerst die Symbole, die dieser Browser schon auf deinem Computer gespeichert hat, ohne jede Anfrage. Das automatische Laden schaltest du über das Zahnrad im Favoriten-Panel ab (**Fehlende Favicons laden**).
- **Zeitstempel für Aufnahmen — ein Zeitstempeldienst** (ab Version 1.0.0-alpha.23). Nur wenn du es einschaltest (ein Agent kann darum bitten; Nova zeigt dir die Anfrage zur Freigabe): Endet eine Sitzungsaufzeichnung, sendet Nova deren Fingerabdruck (einen 32-Byte-Hash, nichts von ihrem Inhalt) an einen öffentlichen Zeitstempeldienst nach RFC 3161 — DigiCert (`timestamp.digicert.com`), sofern du oder ein Agent nicht Sectigo (`timestamp.sectigo.com`) oder FreeTSA (`freetsa.org`) gewählt hat — und legt dessen signierte Antwort neben die Aufnahme, damit Dritte prüfen können, wann es die Aufnahme gab. Die Anfrage läuft über deinen Proxy, ohne Cookies. Standardmäßig aus.

Die Websites, die du in Nova öffnest, kontaktiert die Browser-Engine wie in jedem Browser; dieser Verkehr ist von dieser Liste nicht erfasst.

**Kennung für Agenten** (ab Version 1.0.0-alpha.21). Auf Seiten, die du unter Einstellungen → Datenschutz & Sicherheit → **Kennung für Agenten** einträgst (Amazon steht von Anfang an drin), kann ein Agent Nova bitten, seinen Tab als Agent zu kennzeichnen. Die Anfragen dieses Tabs tragen dann `Agent/NovaAIWorkspace` in der Browser-Kennung (User-Agent), auch Anfragen der Seite an andere Websites, bis der Agent es beendet, der Tab geschlossen wird oder auf eine nicht eingetragene Seite wechselt. Sonst wird nichts hinzugefügt, und kein Tab wird gekennzeichnet, ohne dass ein Agent darum bittet.

### Drittanbieter-KI-Provider

Bei Nutzung der KI-Funktionen in Nova (Claude, Codex, Gemini) werden deine Eingaben und Interaktionen an die API des jeweiligen KI-Anbieters gesendet. Nova hat keinen Einfluss darauf, wie diese Anbieter deine Daten verarbeiten. Bitte beachte deren individuelle Datenschutzerklärungen:

- Claude: https://www.anthropic.com/privacy
- Codex/ChatGPT: https://openai.com/policies/privacy-policy
- Gemini: https://ai.google.dev/gemini-api/terms

Nova sendet deine KI-Konversationen nicht an nova-cognitive.com oder andere Nova-Server.

### MCP-Server

Novas lokaler MCP-Server läuft standardmäßig nur auf localhost. Wenn aktiviert, ermöglicht er MCP-kompatiblen Werkzeugen auf deinem Rechner die Interaktion mit Nova. Dies ist ein lokaler Kommunikationskanal — es werden keine Daten über den MCP-Server an externe Server gesendet, es sei denn, du konfigurierst ausdrücklich den Remote-Zugriff.

Auf Anforderung eines Agenten kann `read_text_structured` gerenderten Seitentext als strukturierte
Nachrichten zurückgeben, einschließlich deklarierter Rollen, Autorenbezeichnungen und vorhandener
Zeitstempel. Das Ergebnis geht an den verbundenen Agenten. Nutzt dieser einen Cloud-Dienst, kann
er diese Inhalte an seinen Anbieter übertragen, auch wenn die MCP-Verbindung selbst lokal ist.
Dieser Lesemodus legt kein eigenes Gesprächsarchiv an und lädt ältere Nachrichten nicht automatisch.

### Aufgezeichneter Netzwerkverkehr

Nova kann die Anfragen einer Seite aufzeichnen, inklusive Header und Inhalte, und ein Agent kann sie
erneut senden oder abfangen. Das ist aus, bis du es verlangst, und es ändert nichts daran, wohin
deine Daten gehen:

- **Nova speichert aufgezeichneten Verkehr nicht.** Die Aufzeichnung lebt in der Seite, solange der
  Tab offen ist. Diese Funktion schreibt keine Anfrage, keinen Header und keinen Inhalt auf die
  Platte, und nichts davon geht an `nova-cognitive.com`
- **Das Aktionsprotokoll führt nur Metadaten** — welches Werkzeug lief, auf welchem Host, ob es
  erfolgreich war, wie lange es dauerte und, wenn du das einschaltest, wie viele Bytes die Antwort
  hatte. Niemals Header oder Inhalte
- **Was ein Agent bekommt, verlässt deinen Rechner, wenn dieser Agent ein Cloud-Dienst ist.** Ein
  aufgezeichneter Inhalt, den du Claude, Codex oder Gemini übergibst, erreicht diesen Anbieter wie
  jeder andere Teil des Gesprächs — siehe „Drittanbieter-KI-Provider" weiter oben
- **`redact` schwärzt Zugangsdaten, bevor ein Agent sie sieht** — Tokens, Cookies und Zugangsdaten in
  URLs. Nutze es, wenn der Verkehr nicht dir gehört
- **Eine Abfang-Regel ist sichtbar und vorübergehend** — die Symbolleiste zeigt sie, solange sie
  scharf ist, sie ist an einen Tab und einen URL-Bereich gebunden, und sie läuft von selbst ab

### Bildschirmaufnahmen

Ein Agent kann Nova bitten, ein Video von Novas Fenster aufzunehmen (`nova.screen_record_start`),
etwa um einen Fehler im Ablauf zu zeigen. Das läuft nur, wenn ein Agent es startet, und du siehst
und steuerst es:

- **Was aufgenommen wird:** Novas eigenes Fenster - Tabs, Adressleiste, die sichtbare Seite und Novas
  Dialoge - und, sofern der Agent es nicht abschaltet, der Ton von Novas Seiten. Fenster und Ton
  anderer Programme werden nie aufgenommen. Steht dein Mauszeiger über Nova, ist er im Bild
- **Ein Tab im Hintergrund** (ab Version 1.0.0-alpha.25): Ein Agent kann auch einen Tab aufnehmen, den
  du gerade nicht ansiehst. Nova fragt dich dafür eigens und nennt die Website. Aufgenommen wird nur
  diese Seite, ohne Ton, und die Aufnahme wartet, solange du den Tab ansiehst
- **Gespräche werden nicht mit Ton aufgenommen:** Solange eine Seite in Nova dein Mikrofon nutzt,
  ist der Ton der Aufnahme stumm; das Bild läuft weiter
- **Du siehst es und kannst es beenden:** Ein rotes Licht pulsiert am aufgenommenen Tab, in der
  Symbolleiste und auf Novas Taskleistensymbol, und der Symbolleisten-Knopf beendet die Aufnahme.
  Minimierst du Nova, pausiert sie, und bleibt Nova minimiert, endet sie
- **Sie bleibt auf deinem Rechner:** Das Video landet in Novas Exportordner (`ScreenRecordings`)
  oder in einem Ordner, den der Agent nennt, wenn du lokalen Dateizugriff erlaubt hast. Nova sendet
  nichts davon an `nova-cognitive.com` und löscht es nicht automatisch; lösche es, wenn du es nicht
  mehr brauchst
- **Der Agent bekommt den Speicherort und eine Qualitätsprüfung, nicht das Video.** Öffnet oder lädt
  der Agent die Datei danach, erreicht sie seinen Anbieter wie jeder andere Teil des Gesprächs -
  siehe „Drittanbieter-KI-Provider" weiter oben

### Gestreamte Videos speichern

Viele Seiten streamen ein Video in kleinen Teilen, die das eingebaute „Video speichern" des Browsers
nicht speichern kann. Nova kann es (Einstellungen > Allgemein > Downloads, standardmäßig an):

- **Was Nova beim Surfen notiert:** je Tab die Adressen und Größen der Videoteile und Playlists, die
  die Seite lädt, und wie viel vom Video die Seite an den Player übergeben hat. Sonst nichts von der
  Seite, und nicht das Video selbst
- **Das bleibt im Arbeitsspeicher:** Es wird nicht auf die Festplatte geschrieben, beim Wechsel des
  Tabs auf eine andere Seite geleert, endet mit dem Tab und geht weder an `nova-cognitive.com` noch
  an sonst jemanden
- **Erst wenn du „Video speichern" wählst:** Nova lädt die Teile erneut von der Seite, die sie
  ausliefert, mit den Cookies, die dein Tab dieser Seite senden würde, und über denselben Proxy wie
  deine anderen Downloads, setzt sie auf deinem Rechner zusammen und speichert eine Datei in deinen
  Download-Ordner
- **Geschützte Videos werden nie gespeichert:** Verschlüsselte und kopiergeschützte Streams lehnt
  Nova ab, bevor etwas heruntergeladen wird
- **Mitschneiden während der Wiedergabe, nur nach deiner Zustimmung:** Lassen sich die Teile nicht
  erneut laden (manche Seiten signieren jeden Teil für einen einzigen Abruf), kann Nova anbieten, das
  Video während der Wiedergabe mitzuschneiden. Erst wenn du zustimmst, lädt Nova die Seite neu und
  spielt das Video von vorn; die Teile, die die Seite ihrem Player übergibt, landen in einem
  temporären Ordner auf deinem Rechner, werden zu einer Datei in deinem Download-Ordner
  zusammengesetzt, und die temporären Dateien werden gelöscht. Nichts wird irgendwohin gesendet.
  Abbrechen verwirft das Aufgenommene; einen unvollständigen Mitschnitt behält Nova nur, wenn du ihn
  speichern willst

### TLS-Prüfung

Ein Agent kann Nova das TLS-Zertifikat und die TLS-Konfiguration eines Servers prüfen lassen
(`nova.tls_inspect`). Das läuft nur, wenn ein Agent es aufruft:

- **Nova verbindet sich mit dem Server, den der Agent nennt**, über denselben Proxy-Weg wie dein
  Browser, und liest, was der Server jedem Client zeigt. Das Ergebnis geht an diesen Agenten und
  wird nicht gespeichert
- **Die optionale Subdomain-Suche schickt den Domainnamen an crt.sh**, eine öffentliche Suche in den
  Certificate-Transparency-Logs, betrieben von Sectigo. Gesendet wird nur die Domain, nichts über
  dich oder dein Surfen. Nova fragt crt.sh nur, wenn der Agent diese Suche ausdrücklich anfordert
- **Das Aktionsprotokoll führt nur Metadaten**, wie bei jedem anderen Werkzeug

### DNS-Abfragen

Ab Version 1.0.0-alpha.21 kann ein Agent Nova die DNS-Einträge eines
Namens oder einer Adresse nachschlagen lassen (`nova.net_dns`). Das läuft nur, wenn ein Agent es aufruft:

- **Der Name geht an die DNS-Server, die der Agent wählt.** Standardmäßig sind das die DNS-Server,
  die dein Computer ohnehin nutzt. Nur wenn der Agent sie anfordert, schickt Nova den Namen auch an
  öffentliche Resolver: Cloudflare (1.1.1.1, USA), Google (8.8.8.8, USA) oder Quad9 (9.9.9.9,
  Schweiz), oder an die Adresse eines DNS-Servers, die der Agent nennt. DNS-Abfragen sind nicht
  verschlüsselt und gehen direkt von deinem Computer aus, nicht über einen in Nova eingestellten
  Proxy; diese Server sehen deine IP-Adresse und den abgefragten Namen
- **DNS über HTTPS nur, wenn der Agent es anfordert.** Dann ist die Frage unterwegs verschlüsselt
  und geht an die HTTPS-Adresse des gewählten Resolvers (`cloudflare-dns.com`, `dns.google`,
  `dns.quad9.net`) oder eines DoH-Servers, den der Agent nennt, über denselben Proxy wie der Browser.
  Dieser Server sieht den Namen und deine IP-Adresse oder die des Proxys. Die Verschlüsselung
  verbirgt den Namen vor dem Netz dazwischen, nicht vor dem Resolver
- **Delegationsprüfung nur, wenn der Agent sie anfordert.** Dann verfolgt Nova den Namen von den
  DNS-Root-Servern bis zu den Nameservern seiner Zone und fragt jeden davon direkt, unverschlüsselt
  und nicht über einen Proxy: die Root-Server, die Server der Top-Level-Domain (zum Beispiel Verisign
  für `.com`, DENIC für `.de`) und die Nameserver der Zone selbst, dazu Nameserver, die der Agent
  nennt. Jeder davon sieht deine IP-Adresse und den abgefragten Namen. Adressen aus dem DNS, die
  nicht öffentlich sind, werden nie angesprochen
- **Namen deines eigenen Netzes gehen nie an öffentliche Resolver** — einteilige Namen, Namen wie
  `.local`, `.lan` oder `.internal` und private IP-Adressen
- **Gespeichert wird nichts.** Das Ergebnis geht an diesen Agenten; das Aktionsprotokoll führt nur
  Metadaten, wie bei jedem anderen Werkzeug

### Lokale Datenspeicherung

Alle Anwendungsdaten werden lokal auf deinem Rechner gespeichert:

```
%LOCALAPPDATA%\nova-cognitive\Nova\
```

Installationen bis Version 1.0.0-alpha.17 nutzten `%LOCALAPPDATA%\NovaBrowser\`. Die Setups der Versionen 1.0.0-alpha.18 bis 1.0.0-alpha.20 verschieben diesen Ordner an den neuen Ort. Ab Version 1.0.0-alpha.21 nutzt Nova nur noch den neuen Ort und verschiebt den alten Ordner nicht mehr: Daten, die noch in `%LOCALAPPDATA%\NovaBrowser\` liegen, werden nicht mehr gelesen, bleiben auf deinem Computer und werden zusammen mit dem neuen Ordner entfernt, wenn du im Deinstaller das Löschen deiner persönlichen Daten wählst.

Dies umfasst Einstellungen, Browser-Profile, Verlauf, Favoriten, Vault-Einträge, Wissensspeicher, Gesprächsarchive, Logs und Task-Workspaces. Du kannst diesen Ordner jederzeit löschen, um alle Nova-Daten zu entfernen. Der Deinstaller bietet diese Option ebenfalls an.

**Absturzabbilder:** Stürzt Nova oder sein Terminal-Hilfsprogramm ab, legt Windows ein kleines Speicherabbild des abgestürzten Programms (Minidump, höchstens fünf je Programm) in `%LOCALAPPDATA%\nova-cognitive\CrashDumps` ab. Es kann Bruchstücke dessen enthalten, was das Programm in diesem Moment im Speicher hatte, etwa Seitenadressen oder Text. Das Setup richtet das ein, damit sich ein Absturz überhaupt untersuchen lässt. Nova sendet diese Dateien nie; sie verlassen deinen Rechner nur, wenn du eine davon selbst an den Support gibst. Ab Version 1.0.0-alpha.21 gilt: Willst du sie nicht behalten, schalte **Absturzabbilder behalten** unter Einstellungen → Datenschutz & Sicherheit → Datenschutz aus; Nova löscht sie dann. Du kannst den Ordner auch jederzeit löschen; die Deinstallations-Option zum Entfernen persönlicher Daten löscht ihn ebenfalls.

**Server-Aktionen von Agenten:** Ändert ein Agent über Nova etwas auf einer deiner Serververbindungen (führt einen Befehl aus, schickt Eingaben an einen laufenden Befehl oder ein Terminal, lädt Dateien hoch, löscht, benennt um oder ändert sie, schreibt in eine Datenbank oder exportiert sie), hält Nova das in einem lokalen Journal fest: Zeitpunkt und Dauer, das verwendete Werkzeug, den Befehl, die Datenbankanweisung und Dateipfade so, wie der Agent sie eingegeben hat, Exitcode und Ergebnis, die Agenten-Sitzung und den Client sowie Adresse und Benutzernamen des Servers. Übliche Formen von Passwörtern, Tokens und Schlüsseln in diesem Text werden vor dem Speichern geschwärzt; ein ungewöhnlich geschriebenes Passwort kann sichtbar bleiben. Was als Eingabe an einen Befehl ging oder in ein Terminal getippt wurde, wird nie gespeichert, nur seine Größe. Das Journal liegt im Ordner `connector-journal` des oben genannten Datenordners, ist für deinen Windows-Benutzer verschlüsselt. Einträge, die älter als 90 Tage sind, löscht Nova beim nächsten Schreiben oder Lesen des Journals. Nova lädt es nie hoch und schreibt nichts davon auf deinen Server. Mit Nova verbundene Agenten können es über das Werkzeug `nova.connector_history` lesen.

**Server-Schnappschüsse:** Nimmt ein Agent einen Server-Schnappschuss auf (`nova.server_snapshot`), speichert Nova, was eine feste Reihe nur lesender Befehle auf diesem Server gezeigt hat: die Namen laufender, aktivierter und fehlgeschlagener Dienste, lauschende Netzwerkadressen und Ports, eingehängte Dateisysteme mit ihrem Gerät, die Namen der fail2ban-Jails und die Firewall-Regeln, dazu die Verbindung, die Adresse des Servers und den Zeitpunkt. Jeder Schnappschuss liegt im Ordner `server-snapshots` des oben genannten Datenordners, ist für deinen Windows-Benutzer verschlüsselt und wird nach 90 Tagen gelöscht. Nova lädt Schnappschüsse nie hoch und schreibt nichts auf deinen Server. Mit Nova verbundene Agenten können sie über `nova.server_snapshot_diff` vergleichen.

**Dokumentenindex** (ab Version 1.0.0-alpha.26)**:** Gibst du einen Ordner für den Index frei, liest Nova die Dokumente darin, erkennt den Text in Scans und Bildern auf deinem Rechner und speichert Text, Namen, Ort und Datum unverschlüsselt in `docindex.db` in diesem Ordner. Ohne deine Freigabe wird nichts gelesen, und Nova versendet nichts davon. Mit Nova verbundene KI-Agenten können diesen Text durchsuchen und lesen, außer in Ordnern, die du für dich behältst; was ein Agent liest, geht an den Anbieter seines KI-Modells. Agenten können Vermerke zu Dokumenten hinterlegen. Sie liegen daneben in `docindex-notes.db`, gehören zum Backup und werden mit dem Text des Dokuments gelöscht; auch du kannst sie entfernen. Gibst du ein Passwort für geschützte Dokumente ein, bewahrt Nova es daneben in `docindex-passwords.dat` auf, verschlüsselt für dein Windows-Konto (DPAPI), bis du es vergessen lässt; eines, das kein Dokument öffnet, wird nicht behalten. Agenten können es nicht lesen, und die Datei kommt in keine Nova-Sicherung. Der Text der damit geöffneten Dokumente wird wie der der anderen gespeichert. Dateien mit typischen Namen für Passwörter oder Schlüssel lässt Nova aus; ein Passwort in einem normalen Dokument wird mit dessen Text gespeichert. Verschwindet eine Datei, wird ihr Text nach 30 Tagen gelöscht. Entfernst du einen Ordner oder nimmst einen Unterordner aus, wird dessen Text gelöscht.

**Netzwerk-Scans** (ab Version 1.0.0-alpha.21)**:** Scannt ein Agent mit deiner Freigabe ein Netzwerk (`nova.net_scan`), spricht Nova die Adressen dieses Bereichs von deinem Computer aus an: Ping, kurze TCP-Verbindungen zu den genannten Ports, eine Zeitabfrage an die Geräte (NTP, UDP-Port 123), mit einem SNMP-Zugang, den du unter Einstellungen > Connectoren eingerichtet hast, eine Leseabfrage an die Geräte in seinen Zielen und an keine andere Adresse (SNMP, UDP-Port 161: Beschreibung, Name und Betriebszeit des Geräts; am Gerät wird nichts geändert) - bei SNMPv2c trägt sie die Community des Zugangs, bei SNMPv3 geht ihr eine Anfrage ohne Anmeldung voraus, die das Gerät nach seiner SNMP-Kennung fragt, und sie ist mit Schlüsseln signiert, die aus deinen Passphrasen abgeleitet sind, und verschlüsselt, sofern du nicht „nur signiert“ gewählt hast; die Passphrasen selbst verlassen deinen Computer nie, und im eigenen Netz die üblichen Geräteansagen (mDNS, SSDP/UPnP, WS-Discovery, NetBIOS). Namensabfragen zu Adressen gehen an den DNS-Server, den dein Computer nutzt. Was die Geräte antworten, hält Nova in einer Geräteliste fest: ihre Adressen, Hardware-Adressen (MAC), Namen, Hersteller und Modell, offene Ports, wann sie zuerst und zuletzt gesehen wurden, den Namen oder die Notiz, die du oder ein Agent einem Gerät gegeben habt, und bei einem SNMPv3-Zugang die SNMP-Kennung (Engine-ID) jedes Geräts, das ihm geantwortet hat, damit Nova merkt, wenn an seiner Stelle ein anderes Gerät antwortet. Gerätenamen können Personennamen enthalten (etwa ein Handy, das nach seinem Besitzer benannt ist). Die Liste ist die Datei `netmonitor.db` im oben genannten Datenordner; sie ist nicht verschlüsselt. Scan-Einträge werden nach 90 Tagen gelöscht, Geräte bleiben, bis du oder ein Agent sie entfernt (`nova.net_devices_update` mit `forget`) oder du die Datei löschst. Nova lädt die Liste nie hoch. Mit Nova verbundene Agenten können sie über `nova.net_devices` lesen.

**Netzwerk-Monitore** (ab Version 1.0.0-alpha.21)**:** Startest du oder ein Agent einen Netzwerk-Monitor (Symbolleisten-Knopf oder `nova.net_monitor_start`), schickt Nova von deinem Computer aus fortlaufend kleine Testpakete an genau dieses eine Ziel - ein ICMP-Echo (Ping) oder einen TCP-Verbindungsversuch zum gewählten Port, standardmäßig alle ein bis zwei Sekunden - und bei überwachter Route Echos an die Router auf dem Weg; den Namen des Ziels fragt es alle 5 Minuten erneut beim DNS-Server ab, den dein Computer nutzt. Das läuft, solange Nova geöffnet ist, auch nach einem Neustart, bis der Monitor angehalten oder gelöscht wird; solange ein Monitor existiert, zeigt die Symbolleiste einen Knopf. Die Messungen speichert Nova in der Datei `netmonitor-series.db` im oben genannten Datenordner: Name und Adresse des Ziels, die Adressen der Router, die geantwortet haben, wann jeder Test gesendet wurde, ob er beantwortet wurde und wie lange es dauerte, sowie wer den Monitor gestartet hat (der Name eines Agenten oder „user“). Die Datei ist nicht verschlüsselt. Einzelmessungen werden nach 14 Tagen gelöscht, Minuten- und Stundenzusammenfassungen nach 90 Tagen. Aus den Messungen hält Nova außerdem Ereignisse fest - Ausfälle, Paketverlust, hohe Verzögerung, eine geänderte Route oder Adresse - mit Beginn und Ende und, wo es sich bestimmen lässt, den Adressen der Router auf dem Abschnitt, in dem das Problem vermutlich lag; Ereignisse werden nach einem Jahr gelöscht, und je Monitor bleiben höchstens 5.000. Wer einen Monitor löscht, löscht alle seine Daten auf einmal, bis auf ein kurzes Protokoll, wann seine Ereignisse begannen und endeten (die Kennung des Monitors, die Art des Ereignisses und die beiden Zeitpunkte, keine Adresse); das lesen die Fastlanes, und es wird nach 30 Tagen gelöscht. Nova lädt die Datei nie hoch. Mit Nova verbundene Agenten können die Ergebnisse über `nova.net_monitor_list` und `nova.net_monitor_report` lesen.

**Fastlanes** (ab Version 1.0.0-alpha.21)**:** Ein Agent kann eine Fastlane einrichten - etwa „melde mir, wenn dieser Server 30 Sekunden lang nicht erreichbar ist“. Eine, die dich nur benachrichtigt, den Agenten selbst weckt oder eine Adresse auf deinem Computer oder im lokalen Netz aufruft, startet sofort und Nova sagt es dir; eine, die einen Lauf auf deinem Claude-Konto startet oder eine Adresse im Internet aufruft, fragt dich vorher (beide Rückfragen lassen sich in den Einstellungen abschalten), und in der Agenten-Leiste kannst du jede Fastlane pausieren oder löschen. Nova speichert die Fastlanes in der Datei `agents-delivery.db` im oben genannten Datenordner: ihren Namen, worauf sie reagieren und was sie tun, welche Agenten-Sitzung sie vorgeschlagen hat, wann sie bestätigt wurde (von dir oder, ohne Rückfrage, von Nova), wann du sie pausiert oder abgelehnt hast, die übernommenen Ereignisse der Netzwerk-Monitore (Kennung des Monitors, Art des Ereignisses, seine Zeitpunkte und vermutliche Stelle) und die Benachrichtigungen, die sie ausgelöst haben. Die Datei ist nicht verschlüsselt. Ereignisse werden nach 7 Tagen gelöscht, der Verlauf dessen, was eine Fastlane getan hat, nach 2 Tagen, ein unbeantworteter oder abgelehnter Vorschlag nach 7 Tagen und eine Fastlane samt allem, was sie hält, wenn sie gelöscht wird. Soll eine Fastlane die Agenten-Sitzung wecken, die sie vorgeschlagen hat (diese Sitzung bestätigst du mit), hält Nova die Ereignisse in derselben Datei zusätzlich für diese Sitzung bereit: welche Sitzung, eine Kopie von bis zu 20 Ereignissen, wann die Sitzung geweckt wurde und sie abgeholt hat, sowie das Ergebnis und die kurze Zusammenfassung (höchstens 500 Zeichen), die der Agent zurückmeldet. Eine solche Zustellung verfällt nach 24 Stunden, wenn niemand sie abholt, und wird 2 Tage nach ihrem Ende gelöscht; endet die Sitzung, geht nichts an eine andere Sitzung. Zum Warten bekommt die Sitzung ein Ticket; Nova speichert davon nur einen Fingerabdruck (SHA-256-Hash), löscht ihn nach 7 Tagen ohne Nutzung, und das wartende Programm spricht nur mit Nova auf deinem eigenen Computer. Bestätigst du eine Fastlane mit Web-Aufruf, schickt Nova jedes Mal, wenn sie auslöst, eine kurze Nachricht an genau die Adresse, die du bestätigt hast: Kennung, Name und Fassung der Fastlane, Kennung und Name des Monitors, die Art des Ereignisses, ob es begann oder endete, seinen Zeitpunkt und einen Schlüssel, der gleich bleibt, wenn Nova die Nachricht wiederholt - nichts, was ein Agent geschrieben hat, keine Cookies, keine weiteren Messwerte. Die Adresse gehört dem, der sie betreibt (etwa deiner Statusseite, deinem Chat-Dienst oder Heimserver), und was dort mit der Nachricht geschieht, liegt bei ihm; vor dem Bestätigen siehst du nur den Host, die volle Adresse steht in der Fastlane. Von jedem Versuch behält Nova in derselben Datei nur das Ergebnis und den HTTP-Status, gelöscht mit dem Verlauf dessen, was die Fastlane getan hat. Bestätigst du eine Fastlane, die einen Lauf startet, startet Nova bei jeder Zustellung das auf deinem Computer installierte Claude-Programm (Claude Code) ohne Fenster, angemeldet als du. Der Lauf bekommt den Auftrag, den du bestätigt hast, und, wenn er danach fragt, die Ereignisse und die Ergebnisse der Nova-Werkzeuge, die du ihm erlaubt hast; wie bei jeder Nutzung von Claude Code schickt das Programm das unter deinem Konto und den Bedingungen von Anthropic an Anthropic. Zu jedem Lauf hält Nova in derselben Datei einen Eintrag: die Fastlane und die Zustellung, für die er lief, wann er begann und endete, die Prozesskennung, den Exit-Code, die vom Programm gemeldeten Kosten und Züge sowie eine kurze Meldung (höchstens 500 Zeichen). Jeder Lauf bekommt außerdem einen Ordner in `nova-fastlanes` im oben genannten Datenordner mit dem Auftrag, den Einstellungen, mit denen das Programm Nova auf deinem Computer erreicht (darunter Novas Zugangsschlüssel und ein Schlüssel, der nur für diesen Lauf und höchstens 12 Stunden gilt), der Ausgabe des Programms und seinem Ergebnis. Der Ordner ist nicht verschlüsselt. Ein Lauf und sein Ordner werden 7 Tage nach seinem Ende gelöscht, und mit der Fastlane. Ab Version 1.0.0-alpha.23 kann eine solche Fastlane außerdem Programme auf deinem Computer nennen, die der Lauf starten darf - etwa die Skripte eines Projekts oder git -, mit dem Ordner, in dem sie starten, und den Namen (nie den Werten) deiner Umgebungsvariablen, die sie bekommen; Nova fragt dich zu jeder solchen Liste, auch wenn sie sich ändert, und speichert die vollen Pfade der Programme bei der Fastlane. Sie laufen mit den Rechten deines Windows-Benutzers: Nova begrenzt, welche Programme starten, nicht, was sie lesen, ändern oder senden. Was ein Programm ausgibt (die letzten 64 KB seiner Ausgabe und seiner Fehlerausgabe), geht als Ergebnis des Werkzeugs an den Lauf und damit wie jedes andere Werkzeug-Ergebnis an Anthropic. Von jedem Start behält Nova nur den Namen des Befehls, wie er endete, den Exit-Code und die Dauer im Protokoll der Fastlane in derselben Datei, gelöscht nach 14 Tagen oder mit der Fastlane; nie die Werte, die der Lauf ihm übergeben hat, und nie seine Ausgabe. Eine Fastlane, die einen Agenten weckt, kann ein Briefing tragen - Anweisungen für diesen Agenten, die du Wort für Wort bestätigst; es wird wie der übrige Vertrag bei der Fastlane gespeichert. Der Agent, den eine Fastlane weckt, kann sich außerdem Notizen für sein nächstes Wecken machen (`nova.fastlane_memory_set`): kurze Texte unter einem Schlüssel, den er wählt, etwa was er einem Käufer angeboten und was dieser geantwortet hat; sie können also Namen und Nachrichten anderer Personen von den Seiten enthalten, auf denen er gearbeitet hat. Nova legt diese Notizen in derselben Datei ab, den Text verschlüsselt für dein Windows-Konto (DPAPI), mit der Zeit und dem Lauf oder der Sitzung, die sie geschrieben hat. Nova löscht sie nicht nach Alter: Sie bleiben, bis du sie im Agenten-Panel löschst oder die Fastlane löschst. Den Text lesen kann nur die Sitzung oder der Lauf, den die Fastlane weckt, und nur während der Arbeit an einer Zustellung; andere Agenten sehen die Schlüssel und die Zahl der Notizen. Nova lädt die Datei nie hoch. Mit Nova verbundene Agenten können sie über `nova.fastlane_list` und `nova.fastlane_get` lesen; die Ereignisse selbst erreichen nur die Sitzung oder den Lauf, den die Fastlane weckt.

**Agenten-Übersicht und Verlauf** (ab Version 1.0.0-alpha.21)**:** Solange Coding-Agenten (etwa Claude Code oder Codex) mit Nova verbunden sind, zeigt die Symbolleiste, welche laufen, was sie in Nova tun und wie viele Tokens sie verbraucht haben. Für die Tokenzahl liest Nova die eigenen Gesprächsdateien des Agenten auf deinem Computer (Claude Code: `.claude\projects` in deinem Benutzerordner, Codex: `.codex\sessions`) und entnimmt ihnen nur die Tokenzahlen; deren Text behält und sendet es nicht. Ab Version 1.0.0-alpha.23 zeigt die Übersicht auch den Namen jeder Sitzung und ob der Agent arbeitet, auf dich wartet, ruht, von dir unterbrochen wurde oder sein Nutzungslimit erreicht hat, und bis wann. Dafür liest Nova, was der Agent auf deinem Computer über sich selbst festhält: bei Claude Code seine Sitzungsdateien (`.claude\sessions`) und die letzte Nachricht der Gesprächsdatei, nur um zu sehen, ob du ihn unterbrochen hast oder ein Nutzungslimit ihn angehalten hat; bei Codex die Zugmarken und Nutzungslimits in der Gesprächsdatei und den Namen in seiner Gesprächsliste (`state_*.sqlite`; ein Gespräch ohne Namen erscheint mit der ersten Zeile seiner ersten Nachricht); bei Antigravity seine Gesprächsliste und den letzten Schritt des Gesprächs (`.gemini\antigravity-cli`). Nova hält das nur im Arbeitsspeicher, solange es läuft, und lädt es nie hoch; mit Nova verbundene Agenten können Namen und Zustände abfragen. Ebenfalls ab Version 1.0.0-alpha.23 kannst du einen Agenten auf „immer erreichbar“ stellen oder dem Agenten sagen, dass er es selbst tun soll. Nova öffnet seine geschlossene Sitzung dann wieder, wenn ein Ereignis, eine Antwort von dir oder eine Nachricht auf ihn wartet. Öffnet Nova eine Sitzung von Claude Code, liest es in der Gesprächsdatei, ob Claude darin einen Befehl ausgeführt oder eine Datei geändert hat, damit es diesen Zugriff behält. Für immer erreichbare Agenten hält Nova je Agent in der Datei `agents-delivery.db` unverschlüsselt fest: das Agenten-Programm, die Konversations-ID, Name und Arbeitsordner der Sitzung, die Nova-Sitzung und den Prozess, in denen er zuletzt lief, wer es wann eingestellt hat, wann die Sitzung geschlossen wurde, wann und wie oft hintereinander Nova sie geöffnet hat und wann Nova dir davon berichtet hat. Der Eintrag verschwindet, wenn du den Agenten wieder auf „Normal“ stellst; **Verlauf löschen** entfernt ihn nicht. Eine Sitzung, die Nova öffnet, ist das Agenten-Programm auf deinem Computer, mit deiner Anmeldung: Wie bei jeder Nutzung schickt es die Unterhaltung über dein Konto an seinen Anbieter. Die erste Nachricht ist ein fester Text von Nova, der sagt, wie viele Ereignisse, Antworten und Nachrichten warten. Einen Verlauf der Agenten-Sitzungen speichert Nova in der Datei `agents-history.db` im oben genannten Datenordner: das Agenten-Programm und seine Version, den Arbeitsordner, die Konversations-ID, den Prozess von Novas Verbindungsprogramm, in dem sie lief (damit eine Sitzung, die noch läuft, nach einem Neustart von Nova wieder erscheint), wann die Sitzung zuerst und zuletzt gesehen wurde, wie und wann sie endete (samt Exitcode), ob Nova sie gestartet hat, wie viele Nova-Werkzeuge sie aufgerufen hat und ihren letzten Tokenstand. Für einen Aktivitätsverlauf hält Nova außerdem je Sitzung und je 5 Minuten fest, wie viele Nova-Werkzeuge aufgerufen wurden und wie viele Tokens hinzukamen, dazu je Konversation den schon berücksichtigten Tokenstand, damit nach einem Neustart nichts doppelt zählt. Für die Nutzungsstatistik hält Nova außerdem Summen je Stunde und je Tag fest, getrennt nach Projekt und Agenten-Programm (Claude, Codex, Antigravity, andere): wie viele Nova-Werkzeuge aufgerufen wurden, wie viele dieser Aufrufe aus Sitzungen ohne Tokenzahl kamen und wie viele Tokens hinzukamen. Ein Projekt ist der Arbeitsordner oder das Git-Repository, zu dem er gehört; diese Summen enthalten den Ordnerpfad des Projekts, aber keine Sitzungs- oder Konversations-ID. Die Datei ist nicht verschlüsselt. Eine Sitzung wird 30 Tage nach ihrem Ende oder letzten Lebenszeichen gelöscht, die 5-Minuten-Aktivität nach 8 Tagen, die Stundensummen nach 35 Tagen und die Tagessummen nach 13 Kalendermonaten (der laufende Monat und die zwölf davor); **Verlauf löschen** unten in der Agenten-Leiste löscht alles auf einmal. Nova lädt die Datei nie hoch. Damit der Notstop und eine gesperrte Agenten-Sitzung auch nach einem Neustart von Nova gelten, hält Nova sie in der Datei `agent-safety.json` im selben Ordner fest: wann der Notstop eingeschaltet wurde und warum, und je Sitzung, die du gesperrt hast, ihre Sitzungs-ID und wann du sie gesperrt hast. Der Notstop verschwindet aus der Datei, wenn du ihn aufhebst, eine Sperre, wenn du sie aufhebst, oder nach 7 Tagen.

**Nachrichten zwischen Agenten** (ab Version 1.0.0-alpha.23)**:** Schaltest du das ein (Einstellungen → KI & Agenten → Funktionen → Agenten-Nachrichten; ab Werk ist es aus), können deine Agenten einander über Nova schreiben (`nova.agent_messages`), und du kannst ihnen im Agenten-Bereich schreiben. Nova speichert die Nachrichten in der Datei `agents-delivery.db` im oben genannten Datenordner. Der Text ist für dein Windows-Konto verschlüsselt (DPAPI). Nicht verschlüsselt sind: wer geschrieben hat und an wen es ging (Sitzungs-ID, Konversations-ID, Agenten-Programm, Name und Arbeitsordner der Sitzung), ob es eine Frage war oder dein Wunsch, wann sie gesendet, gelesen und beantwortet wurde, warum sie nicht ankam oder ohne Antwort blieb, bis zu welcher Nachricht du gelesen hast, und wann Nova Agenten angehalten hat, die einander zu oft in Folge schrieben, oder du sie hast weiterschreiben lassen. Nova löscht eine Nachricht nach der Zeit, die du einstellst (ab Werk 30 Tage; du kannst Nachrichten auch behalten, bis du sie löschst), oder mit **Alle Nachrichten löschen**; davon ausgenommen ist eine Frage, auf deren Antwort noch ein Agent wartet. Ab Version 1.0.0-alpha.24 wird eine beantwortete Nachricht zusammen mit ihrer letzten Antwort gelöscht, und du kannst einen Namen für dich eintragen: Nova speichert ihn unverschlüsselt in seiner Einstellungsdatei und nennt ihn jedem Agenten, der die Nachrichten nutzt. Ein Agent bekommt nur die Nachrichten, die an ihn gingen, und die Antworten der anderen auf das, was du mehreren Agenten geschrieben hast. Nova sendet nichts davon an einen eigenen Server. Ein Agent, der eine Nachricht liest, schickt sie mit dem Rest seiner Unterhaltung über dein Konto an seinen Anbieter, wie alles andere, womit er arbeitet. Ab Version 1.0.0-alpha.26 können Agenten Bilder mitschicken, etwa einen Screenshot: Nova bewahrt eine Kopie mit höchstens 2000 Pixeln an der längsten Seite in derselben Datei auf. Das Bild und sein Dateiname sind verschlüsselt wie der Text, seine Größe in Pixeln und sein Format nicht. Es wird zusammen mit seiner Nachricht gelöscht, und ein Agent, der es ansieht, schickt es auf demselben Weg an seinen Anbieter. Ab Version 1.0.0-alpha.24 legt Nova, solange das eingeschaltet und Google Antigravity installiert ist, außerdem einen eigenen Ordner `.gemini\config\plugins\nova-messages` in deinem Benutzerordner an. Darüber fragt Antigravity vor jedem Schritt bei Nova auf deinem Computer nach, ob du diesem Agenten geschrieben hast; Nova nutzt dafür nur die Konversations-ID und behält vom Rest nichts. Abschalten kannst du das in denselben Einstellungen unter Hooks; damit verschwinden die Dateien des Ordners.

**Spezialisten** (ab Version 1.0.0-alpha.26)**:** Du kannst einen Agenten dauerhaft für eine Sache zuständig machen. Nova speichert das in der Datei `agents-delivery.db` im oben genannten Datenordner, nicht verschlüsselt: den Namen, die Beschreibung, die du oder der Agent geschrieben hat (wofür er da ist, was man ihm geben kann, was er nicht macht, seine Webseiten und Ordner, Suchwörter), welche Unterhaltung die Rolle hat, wann sie angelegt, geändert oder pausiert wurde, welche Sitzungen sie vorher hatten (nach 30 Tagen gelöscht) was du mit ihm abgesprochen hast und was Agenten dich dazu gefragt haben (nach 14 Tagen gelöscht). Was ein Spezialist weiß, sein Playbook und seine Übergabe, sind Textdateien im Ordner `specialists` des Datenordners, nicht verschlüsselt; wer sie geändert hat und ihre früheren Fassungen liegen in `specialists-meta`. Du und der Spezialist schreiben sie, und Nova gibt sie nur dem Agenten, der dieser Spezialist ist. Jeder mit Nova verbundene Agent kann diese Beschreibungen mit `nova.specialist` lesen, und was ein Agent liest, geht an den Anbieter seines KI-Modells. Aufträge, die bei einem Spezialisten noch offen sind, bleiben erhalten, bis sie erledigt sind, auch über die Zeit hinaus, die du für Nachrichten gewählt hast. Du kannst einen Spezialisten jederzeit im Explorer von Nova ändern oder beenden; beim Beenden werden seine Beschreibung und eure Absprachen gelöscht, und Playbook und Übergabe werden zu einer Notiz von dir, die deine Agenten lesen können. Frühere Fassungen davon bleiben im Datenordner, bis du sie dort löschst. Nova schickt nichts davon an einen Server von uns.

**Kontoregeln** (ab Version 1.0.0-alpha.21)**:** Du oder ein Agent kann für eine Seite und eines deiner Konten dort eine Regel setzen (`nova.account_rule`): wie lange Agenten zwischen Aktionen und zwischen zwei Absendungen warten und wie viel sie pro Tag absenden dürfen. Nova speichert die Regeln in der Datei `account-rules.db` im oben genannten Datenordner: die Seite, ob ihre Subdomains mitzählen, welches Konto gemeint ist (eine Sandbox, deine normalen Tabs oder private Tabs), wer sie gesetzt hat (du oder die Sitzung eines Agenten), die Grenzen, Knopftexte, die auf dieser Seite „absenden“ bedeuten, und den angegebenen Grund. Solange eine Seite eine Regel hat, vermerkt Nova jede Agenten-Aktion dort in derselben Datei: die Seite, das Konto, ob es eine Absendung oder eine andere Aktion war, das Nova-Werkzeug, die Agenten-Sitzung, wann sie begann und endete und ob sie durchging - nie, was getippt wurde oder was die Seite zeigte. Das gilt auch für private Tabs, wenn die Regel für private Tabs gilt, obwohl private Tabs sonst nichts behalten. Diese Einträge werden nach 2 Tagen gelöscht; eine Absendung mit unklarem Ausgang bleibt, bis du oder ein Agent festhält, ob sie durchging, damit niemand sie ein zweites Mal absendet. Meldet eine Seite, dass ein Konto gesperrt ist, kann ein Agent es sperren, und Nova sperrt es selbst, wenn eine Seite mit Regel mit einer Sperrseite antwortet (HTTP 403, 429 oder 503): Nova speichert dann die Seite, das Konto, wer es gemeldet hat, was die Seite sagte (oder den HTTP-Status) und die Adresse der Seite (bis 512 Zeichen) und lehnt dort jede Agenten-Absendung ab, bis du die Sperre aufhebst. Die Datei ist nicht verschlüsselt. Regeln bleiben, bis sie gelöscht werden, Sperren, bis du sie aufhebst. Nova lädt die Datei nie hoch. Mit Nova verbundene Agenten können sie mit `nova.account_rule` lesen.

**Zeilen-Läufe** (ab Version 1.0.0-alpha.21)**:** Ein Agent kann Nova dieselben Schritte für jede Zeile einer Liste im Hintergrund wiederholen lassen (`nova.run_rows`), etwa um die Preise vieler Angebote zu ändern. Damit so ein Lauf einen Neustart übersteht und nichts doppelt geschieht, speichert Nova ihn in der Datei `sequence-runs.db` im oben genannten Datenordner: die Schritte, die Zeilen so, wie der Agent sie übergeben hat (sie können alles enthalten, was der Agent hineingeschrieben hat, etwa Adressen, Preise, Namen oder Texte), welcher Agent ihn auf welchem Tab gestartet hat, und je Zeile ihren Zustand, den Grund, aus dem sie endete, ihre Dauer, bis zu 4 KB dessen, was ihre Leseschritte von der Seite zurückgaben, und bei einer Zeile, die nicht gut endete, bis zu 2 KB ihrer letzten Schritte ohne deren Ergebnisse. Vor jeder Aktion vermerkt Nova Zeile, Schritt und Werkzeug. Die Datei ist nicht verschlüsselt. Ein Lauf wird samt Zeilen und Vermerken 7 Tage nach seinem Ende gelöscht. Die Datei kommt nicht in eine Nova-Sicherung. Nova lädt sie nie hoch. Mit Nova verbundene Agenten können Zustand und Zeilenergebnisse mit `nova.run_rows_status` lesen; die Werte der Zeilen selbst kommen dabei nicht zurück.

**Sitzungsaufzeichnungen:** Ein Agent kann aufzeichnen, was ein Tab tut, um es später auszuwerten (`nova.session_record_start`): die Anfragen mit Adressen, Status und Zeiten und, je nachdem, was der Agent anfordert, Header, Inhalte von Anfragen und Antworten, WebSocket-Nachrichten, Konsolenausgaben, Seitenfehler, die eigenen Aktionen des Agenten und Kopien der Seite. Eine Aufzeichnung kann deshalb alles enthalten, was die Seite gezeigt oder gesendet hat, auch personenbezogene Daten und Anmelde-Token. Nova schreibt sie in den Ordner `Recordings` im oben genannten Datenordner, jeden Eintrag verschlüsselt mit einem Schlüssel, der für deinen Windows-Benutzer geschützt ist. Eine normale Aufzeichnung endet nach höchstens 72 Stunden; ab Version 1.0.0-alpha.23 kann ein Agent eine Daueraufzeichnung für bis zu 30 Tage einrichten, für einen Tab oder für alle Tabs einer Website in einer Sandbox (auch später geöffnete; solange ein solcher Tab eine andere Website zeigt, wird von ihm nichts aufgezeichnet). Nova sagt dir, wenn sie eingerichtet wird, wenn sich ihr Ende verschiebt, einen Tag vor dem Ende und wenn sie endet, und zeigt sie im Agenten-Panel, wo du sie beenden kannst. Hat der Agent es beim Einrichten verlangt, läuft sie nach einem Neustart von Nova von selbst weiter, und Nova sagt dir das; sonst wartet sie, bis ein Agent sie fortsetzt. Sie wird in Abschnitten von einigen Stunden gespeichert und hat ein Speicherlimit (2 GB, wenn der Agent nicht zwischen 256 MB und 20 GB wählt); nahe am Limit löscht Nova ihren ältesten Abschnitt. Aufzeichnungen werden einige Tage nach ihrem Ende automatisch gelöscht, eine Daueraufzeichnung ab ihrem Ende (7, solange du es in den Einstellungen der Sitzungsaufzeichnung nicht änderst; bis Version 1.0.0-alpha.22 ab ihrem Beginn gezählt). Ein Agent kann eine Aufzeichnung als einfache Dateien in einen Ordner `decoded` innerhalb der Aufzeichnung exportieren, mit maskierten Token, wenn er nichts anderes verlangt. Aufzeichnungen kommen nicht in eine Nova-Sicherung. Nova lädt sie nie hoch; was ein Agent daraus liest, erreicht dessen Anbieter, wenn der Agent ein Cloud-Dienst ist. Verlangt der Agent die Klasse `api_shapes` (ab Version 1.0.0-alpha.23), hält Nova außerdem fest, wie die JSON-Schnittstellen der besuchten Website aussahen: je Aufruf Methode, Adresse ohne IDs und Werte, die Namen der Parameter, Status und die Feldnamen mit ihren Typen, nie die Werte; Schlüssel, die selbst Werte sind (Zahlen, Daten, E-Mail-Adressen), ersetzt Nova durch einen Platzhalter. Das liegt im Ordner `ApiShapes` des Datenordners, je Sandbox und Website eine Datei je Tag, verschlüsselt für deinen Windows-Benutzer, mit Ordnernamen, die keine Website und keine Sandbox nennen. Es bleibt 90 Tage (zusammen höchstens 200 MB; ein Agent kann beides ändern, auf 1 bis 365 Tage und 10 MB bis 10 GB), auch nachdem die Aufzeichnung gelöscht ist, und wird mit der Sandbox oder beim Löschen ihres Verlaufs gelöscht, bei den normalen Tabs beim Löschen ihres Verlaufs. Ein Agent kann sehen, was dort liegt (Website, Sandbox, Größe, Tage), und es ganz oder teilweise löschen. Es kommt nicht in eine Nova-Sicherung und wird nie hochgeladen. Verlangt der Agent die Klasse `error_timeline` (ab Version 1.0.0-alpha.23), hält Nova außerdem die Fehler der besuchten Website über Tage fest: je Fehler seine Art (etwa ein Skriptfehler, eine Fehlerantwort, eine fehlgeschlagene oder blockierte Anfrage), seine Meldung als Vorlage, in der Zahlen, IDs, E-Mail-Adressen, Webadressen, Token und Text in Anführungszeichen außer Programmnamen durch Platzhalter ersetzt sind (nie der Text der Seite, wie er dastand), Skriptpfad und Funktion, wo er auftrat, die Adresse einer fehlgeschlagenen Anfrage ohne IDs und Werte, wie oft er je Viertelstunde auftrat, und Verweise auf die Aufzeichnung, aus der er stammt; daneben die aufgezeichneten Minuten, die Zahl der Seiten und Anfragen und Fingerabdrücke der Inhalte geladener Skripte (nicht die Skripte). Das liegt im Ordner `ErrorTimeline` des Datenordners nach denselben Regeln wie `ApiShapes`: verschlüsselt für deinen Windows-Benutzer, Ordnernamen ohne Website und Sandbox, 90 Tage und höchstens 200 MB, wenn ein Agent es nicht ändert (1 bis 365 Tage, 10 MB bis 10 GB), gelöscht mit der Sandbox oder ihrem Verlauf, für einen Agenten sichtbar und von ihm löschbar, nicht in einer Nova-Sicherung, nie hochgeladen. Mit der Klasse `credential_timeline` (ab Version 1.0.0-alpha.23) hält Nova außerdem über Tage fest, welche Anmeldedaten und Token die besuchte Website verwendet - nie deren Werte: je Cookie, Authorization-Kopfzeile, Kopfzeile, Adressparameter oder Token in einer JSON-Antwort, deren Name sie als Anmeldung kennzeichnet, ihren Namen (ein Name mit eigener Kennung nur als Kurzcode), bei einem Cookie Domain, Pfad und Attribute, einen Fingerabdruck des Werts, gebildet mit einem geheimen Schlüssel deiner Installation, der je Sandbox verschieden ist (er erkennt denselben Wert wieder, verrät ihn aber nicht), wann er abläuft, bei einem JSON Web Token die darin genannten Zeiten und sein Verfahren (Aussteller, Empfänger und Schlüsselkennung nur als Kurzcode; die Benutzerkennung und alle übrigen Inhalte nicht), wann er gesetzt, gesendet, ersetzt, vom Browser abgelehnt oder gelöscht wurde und von welcher Adresse, und bei einer Anfrage mit der Antwort „nicht angemeldet“ oder „nicht erlaubt“, welche davon sie trug; daneben die aufgezeichneten Minuten und die Zahl der Anfragen. Das liegt im Ordner `CredentialTimeline` des Datenordners nach denselben Regeln wie `ErrorTimeline`, aber 30 Tage und höchstens 50 MB, wenn ein Agent es nicht ändert (1 bis 365 Tage, 10 MB bis 10 GB). Fragt ein Agent, an welcher Stelle im Code einer Website eine Anfrage oder ein Fehler entsteht (`nova.bundle_modules`, Aktion `locate`, ab Version 1.0.0-alpha.23), liest Nova die Skripte, die der Tab schon geladen hat; nur wenn der Agent es verlangt, fordert Nova bei dieser Website über den Tab ihre Source-Map-Datei an, die den ausgelieferten Code auf den ursprünglichen Quelltext zurückführt, ohne deine Cookies, wenn der Agent sie nicht verlangt. Nova hält eine solche Datei nur im Arbeitsspeicher, solange es läuft, nie auf der Platte, und lädt sie nie hoch.

**Zahlungskarten** (ab Version 1.0.0-alpha.21)**:** Du kannst Zahlungskarten in Nova speichern (Einstellungen → Passwörter → Zahlungskarten), damit ein Agent sie in einen Checkout einsetzen kann. Nova legt sie in `vault-cards.dat` ab, verschlüsselt für dein Windows-Konto (DPAPI); eine Prüfnummer, die du speicherst, ist ein zweites Mal verschlüsselt. Gespeichert werden je Karte: ein Name, der Name auf der Karte, die Nummer, Ablaufmonat und -jahr, wahlweise die Prüfnummer, ob du oder ein Agent sie angelegt hat, und wann. Dieselbe Datei führt die Shop-Adressen, in die schon eine Karte eingesetzt wurde, damit der Freigabedialog einen neuen Shop kennzeichnen kann; die Liste wird mit deiner letzten Karte gelöscht, oder mit der Datei. Deine Nova-PIN wird nur als gesalzener Hash gespeichert (`vault-cards-pin.dat`, PBKDF2-SHA256). Keine der beiden Dateien kommt in eine Nova-Sicherung. Ein Agent erhält nie die Kartennummer oder die Prüfnummer: Er sieht Name, Marke, die letzten vier Ziffern und das Ablaufdatum einer Karte, und solange der Freigabedialog offen ist, den dort angezeigten Shop, den Kartennamen und die letzten vier Ziffern. Nova tippt die Werte in die Felder, die du freigegeben hast, für den Shop und den Zahlungsanbieter, die der Dialog nennt; ab dann gibt der Tab Agenten nichts mehr heraus, bis du ihn schließt oder die Sperre aufhebst. Eine Freigabe, die du länger gelten lässt (höchstens 24 Stunden), liegt nur im Arbeitsspeicher und endet, wenn Nova schließt. Nova schickt nichts davon an den eigenen Server.

**Drucken durch Agenten** (ab Version 1.0.0-alpha.26)**:** Ein Agent kann einen Tab, ein PDF oder ein Bild auf einem Drucker drucken, den du in Windows eingerichtet hast (`nova.print`). Nova übergibt die Seiten an Windows, das sie an diesen Drucker schickt; was ein Netzwerkdrucker oder der Treiber seines Herstellers damit macht, liegt bei diesem Hersteller. Dafür schreibt Nova die Seite eines Tabs als PDF und die Vorschau, die ein Agent anfordert, als Bild in den Ordner `Print` seiner temporären Dateien. Das PDF wird gelöscht, sobald es gedruckt ist; Vorschauen, auf denen Namen und Adressen stehen können, werden beim ersten Druck oder der ersten Vorschau gelöscht, nachdem sie einen Tag alt sind. In den Einstellungen stehen die Namen der Drucker, die du für Agenten freigegeben oder gesperrt hast, und deine Blattzahl je Stunde. Was Agenten gedruckt haben, bewahrt Nova in der Datei `print-history.db` im oben genannten Datenordner auf, damit sie nachsehen können, ob etwas schon gedruckt wurde: den Titel und den Dateinamen, eine Prüfsumme der Datei, den Drucker und das Papier, die Zahl der Blätter, die Zeit und wie es ausging, den Agenten und seine Sitzung. Was auf den Seiten steht, wird nicht aufbewahrt. Die Datei ist nicht verschlüsselt. Ein Eintrag wird beim ersten Druck nach 90 Tagen gelöscht oder nach der Zahl der Tage, die du in den Einstellungen wählst. Um zu sehen, ob ein Drucker antwortet, fragt Nova einen USB-Drucker nach seinem Status und baut zu einem Netzwerkdrucker eine Verbindung auf, ohne ihm etwas zu senden. Der verbundene Agent kann Namen, Zustand, Standort und Papiere deiner Drucker lesen, außerdem diesen Verlauf und wie viele andere Aufträge an einem Drucker warten, ihre Größe, ihren Zustand und ihre Zeit, nicht aber ihre Titel. Bevor ein Agent Aufträge löscht, anhält oder neu startet, die kein Agent gestartet hat, fragt Nova dich und zeigt dir ihre Titel. Nichts davon geht an einen Server von uns.

**Liste der Exporte** (ab Version 1.0.0-alpha.26)**:** Damit du wiederfindest, was Nova und deine Agenten für dich erstellt haben, führt Nova eine Liste dieser Dateien in `finished-files.db` im oben genannten Datenordner: wo die Datei liegt, ihre Größe, welches Werkzeug und welcher Agent sie gemacht hat, in welcher Sitzung, wann, und wann ein Agent sie zuletzt gedruckt hat. Der Inhalt der Dateien steht nicht in der Liste, und die Liste ist nicht verschlüsselt. Sie hält die neuesten 1.000 Ergebnisse und 300 Zwischendateien; ältere Einträge werden gelöscht. Dateien aus einem InPrivate-Tab werden nie hineingeschrieben. Du leerst sie mit **Leeren** im Panel; die Dateien selbst bleiben, wo sie sind. Verbundene Agenten können die Liste lesen. Nichts davon geht an einen Server von uns.

**Einkaufsbudget** (ab Version 1.0.0-alpha.21)**:** Du kannst ein Budget in einer Währung festlegen, in dem Agenten ohne Rückfrage für dich einkaufen dürfen (Einstellungen → Passwörter → Einkaufsbudget). Nova legt es in `purchase-budget.dat` ab, verschlüsselt für dein Windows-Konto (DPAPI): den Betrag, die Währung, wann du es festgelegt hast, ob es jeden Monat neu beginnt, wie viel ein Kauf höchstens kosten darf, ob selbstständiges Einkaufen eingeschaltet ist und, ab Version 1.0.0-alpha.24, welche gespeicherte Karte du dafür freigegeben hast (eine interne Kennung, nie die Nummer) und ob beim Shop hinterlegte Zahlungsarten erlaubt sind. Zu jedem Kauf, den ein Agent darin auslöst, speichert dieselbe Datei die Shop-Adresse, die Adresse des Zahlungsanbieters, falls es einen gibt, welche gespeicherte Karte benutzt wurde (eine interne Kennung, nie die Nummer), Betrag und Währung, Name und Sitzung des Agenten, den Tab, den Stand des Kaufs (reserviert, Karte eingetragen, ausgelöst, Ausgang unklar, freigegeben) und einen Betrag, den du zurückgebucht hast, jeweils mit Zeit. Die Käufe deines aktuellen Budgets bleiben in der Datei; aus früheren Budgets behält Nova die letzten 200 abgeschlossenen und Käufe mit unklarem Ausgang, bis du sie klärst. Lässt sich die Datei nicht lesen, legt Nova sie beim Festlegen eines neuen Budgets daneben beiseite, statt sie zu löschen. Die Datei kommt in keine Nova-Sicherung. Mit Nova verbundene Agenten können die Zahlen (Währung, Gesamtbetrag, frei, reserviert, ausgegeben, unklar) und, ab Version 1.0.0-alpha.24, Name, Kartennetz und letzte vier Ziffern der freigegebenen Karte mit `nova.purchase_budget_status` lesen, nicht die Liste der Käufe. Nova schickt nichts davon an den eigenen Server.

**Über Neustarts angemeldet bleiben** (ab Version 1.0.0-alpha.21)**:** Viele Seiten halten deine Anmeldung in Sitzungs-Cookies, die jeder Browser beim Beenden löscht. Für eine Seite, die du oder ein Agent wählt (ein Agent fragt dich vorher; Einstellungen → KI & Agenten → Bestätigungen & Protokoll → „Auf diesen Seiten über Neustarts angemeldet bleiben“), sichert Nova diese Sitzungs-Cookies der Seite beim normalen Beenden und setzt sie beim nächsten Start wieder. Nova legt sie in `kept-logins.dat` ab, verschlüsselt für dein Windows-Konto (DPAPI): Name, Wert, Domain, Pfad und die Merkmale des Cookies, je Profil (Browser-Tabs oder eine Sandbox). Nova löscht die Datei, sobald es sie beim nächsten Start gelesen hat; nach einem Absturz oder wenn die Datei älter als 7 Tage ist, stellt es nichts wieder her, und beim normalen Beenden ohne eine solche Seite löscht es die Datei. Private Tabs und Wegwerf-Sandboxen werden nie gehalten. Die Liste der Seiten (Seite, Profil, wer sie gesetzt hat, ein optionaler Grund, wann) steht in `settings.json`; die Cookie-Datei kommt in keine Nova-Sicherung. Mit Nova verbundene Agenten können mit `nova.cookie_keep_login` lesen, welche Seiten gehalten werden, nicht die Cookie-Werte. Nova schickt nichts davon an den eigenen Server. Schaltest du oder ein Agent für eine solche Seite zusätzlich das Wachhalten der Sitzung ein (ab der Version nach 1.0.0-alpha.22), ruft Nova, solange es läuft, alle paar Minuten eine Seite dieser Website ab (standardmäßig alle 15 Minuten ihre Startseite), aus einem offenen Tab auf dieser Website und mit deren Cookies, damit die Website dich nicht wegen Untätigkeit abmeldet; die Website sieht diese Abrufe wie deine eigenen Besuche. Nova merkt sich nur, wann es zuletzt gefragt hat und den Statuscode der Antwort, im Arbeitsspeicher, bis Nova beendet wird.

**Benachrichtigungen:** Nova führt einen lokalen Benachrichtigungsverlauf mit Meldungstext,
Website, Zeitpunkt, mitgelieferten Bildern sowie der Zuordnung zum ursprünglichen Tab, zur Sandbox
oder zum Browserprofil, damit die richtige Quelle geöffnet werden kann. Dazu können auch Meldungen
aus privaten Tabs gehören: Das Beenden einer privaten Sitzung löscht den Benachrichtigungsverlauf
nicht automatisch. Gelesene oder aus der Liste entfernte Meldungen können bis zum Ablauf der
eingestellten Aufbewahrungsdauer in der lokalen Datenbank verbleiben. Windows erhält außerdem die
Inhalte der über sein Benachrichtigungssystem angezeigten Meldungen; für diese separate Kopie gelten
die Windows-Benachrichtigungseinstellungen. Nova lädt den Verlauf nicht auf seinen eigenen Server hoch.

### Kinder

Nova AI Workspace richtet sich nicht an Kinder unter 13 Jahren. Es werden wissentlich keine Daten von Kindern erhoben.

### Kontakt

Für Datenschutzanfragen: [E-Mail-Kontakt](#verantwortlicher-und-kontakt). Postalische Angaben stehen oben unter Verantwortlicher und Kontakt.
