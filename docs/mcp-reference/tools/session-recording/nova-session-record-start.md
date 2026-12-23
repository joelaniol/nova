# `nova.session_record_start`

Initiates encrypted background recording of CDP network, DOM mutations, console logs, and user interactions on a tab.

---

## 1. Overview

`nova.session_record_start` attaches Nova's asynchronous recording pipeline to an active browser tab. It streams CDP network events, console messages, JavaScript runtime errors, DOM mutations, IndexedDB operations, and user/agent inputs into local encrypted JSONL chunks.

All sensitive data (passwords, auth tokens, session cookies, DPAPI vault secrets) is automatically redacted at ingestion time prior to disk serialization. Recordings are protected with an ephemeral AES-GCM Data Encryption Key (DEK).

* **Core Architecture Guide:** [Session Recording & Time-Travel Debugging](../../../core-features/session-recording/README.md)

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `tabId` | `string` | Yes | — | — | Browser tab ID from nova.tabs, or the tab's name (tab\_claim tabName) or claim debugLabel. The tab must be bound to a WebView. |
| `ttlMs` | `integer` | No | — | 5000–259200000 | Recording TTL in milliseconds. Defaults to SessionRecordingDefaultTtlMs (5 min). Hard cap 72 h (259200000), e.g. 86400000 for a day. A Nova restart or update ends a running recording early. Not with continuousDays. |
| `continuousDays` | `integer` | No | — | 1–30 | **Upcoming release, not published yet.** Continuous recording: ends after this many days (1-30; move it with session\_record\_extend additionalDays, at most 30 days from the start). Needs purpose. The user is notified at setup, on each extension, a day before the end and at the end. |
| `purpose` | `string` | No | — | 3–300 characters | **Upcoming release, not published yet.** Required with continuousDays: what the recording is for, in one sentence the user reads in the notifications (e.g. 'Keep evidence of failed checkouts on the shop'). |
| `continueFrom` | `string` | No | — | — | **Upcoming release, not published yet.** chainId (or any recordingId) of an open continuous recording that waits for a tab (session\_record\_status without recordingId lists them): records again on tabId as part of the same job, keeping its purpose, scope, limit and end. Only with tabId. |
| `scope` | `string` | No | `"tab"` | `tab`, `site` | **Upcoming release, not published yet.** Continuous recordings only. tab: this tab. site: every tab of this tab's website (registrable domain) in its sandbox, also tabs opened later; recording pauses while a tab shows another site, with a gap marker that names no foreign address. |
| `autoResume` | `boolean` | No | `false` | — | **Upcoming release, not published yet.** Continuous recordings only: continue by itself after a Nova restart on the restored tabs, with the permissions of the start that are still enabled. The user is told when it continues. |
| `storageLimitMb` | `integer` | No | `2048` | 256–20480 | **Upcoming release, not published yet.** Continuous recordings only: disk budget of all its segments. Near the limit the oldest segment is rotated out; when nothing is left to rotate the recording ends with a gap marker. |
| `passiveNetworkOnly` | `boolean` | No | `false` | — | Use only native Network capture. No page scripts, observers, storage access, console capture, replay or additional requests. (While any recording runs, Nova's automatic website-discovery probes pause, so they do not appear in the capture as site traffic.) Explicit request\_bodies/response\_bodies permissions allow CDP reads of existing buffered bodies. Defaults to metadata only, independently of global recorder defaults. |
| `redact` | `boolean` | No | — | — | Per-recording capture-time redaction; omit to inherit the global redaction setting. false preserves full permitted debug data; true applies redaction, with metadata-only network events in passive mode. Reading with redact=false cannot recover data removed during capture. |
| `maxBodyBytes` | `integer` | No | — | 4096–26214400 | Largest request or response body kept, in bytes (after Chromium decoded it). Omit for the recording settings' value (256 KB unless changed). Up to 26214400 (25 MB) for large scripts; a larger body keeps only size and SHA-256 (bodyPolicy SkippedSize). |
| `permissionClasses` | `array` of `string` | No | — | — | Permission classes to grant for this recording. Defaults to \['metadata', 'interactions\_mcp', 'dom\_snapshots'\]. Available classes: metadata, network\_timing\_detail, headers\_sensitive, request\_bodies, response\_bodies, storage\_values, api\_shapes \[keys and types of JSON requests and answers, never values; kept per sandbox and site (90 days, 200 MB; nova.app\_settings\_set apiShapesKeepDays / apiShapesStorageLimitMb) and read with nova.bundle\_modules action='rest\_schema'\], error\_timeline \[errors as message templates (never the page's free text), fingerprints, top frames and counts with the recorded time; kept per sandbox and site (90 days, 200 MB; errorTimelineKeepDays / errorTimelineStorageLimitMb) and read with nova.session\_record\_query timeline='errors'; with passiveNetworkOnly only request errors\], credential\_timeline \[which cookies, tokens and credential headers the site sets, sends and replaces, as names, keyed fingerprints and expiry - never a value -, and what requests answered 401/403/419/440 carried; kept per sandbox and site (30 days, 50 MB; credentialTimelineKeepDays / credentialTimelineStorageLimitMb) and read with nova.session\_record\_query timeline='credentials'; meant for the user's own accounts, others' only with the account holder's permission\], performance\_marks, worker\_messages, interactions\_mcp, interactions\_native, dom\_snapshots, websocket\_payloads, indexeddb\_values \[secret-bearing\], dom\_mutations, api\_calls \[active: wraps fingerprint-relevant browser APIs page-side, detectable by the page; read with nova.browser\_api\_evidence\], streaming\_bodies \[Wave R4 conditional\], fetch\_interception \[reserved non-grantable — returns permission\_request\_denied\_reserved\_active\_mode\]. |

The tool also accepts the optional `_meta` object for call metadata, such as `_meta.intent` (a short reason for the call).

Capability bundle: `session_recording` (load it with `nova.tools_bundle(bundle='session_recording')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Examples

### JSON-RPC Request
```json
{
  "name": "nova.session_record_start",
  "arguments": {
    "tabId": "tab-1",
    "ttlMs": 600000,
    "permissionClasses": [
      "metadata",
      "interactions_mcp",
      "dom_snapshots",
      "dom_mutations"
    ]
  }
}
```

### JSON-RPC Response
```json
{
  "content": [
    {
      "type": "text",
      "text": "Recording started — recordingId: rec-9b21f04a\n  tab=tab-1  ttl=600000ms  classes=[metadata, interactions_mcp, dom_snapshots, dom_mutations]"
    }
  ],
  "structuredContent": {
    "ok": true,
    "recordingId": "rec-9b21f04a",
    "tabId": "tab-1",
    "ttlMs": 600000,
    "state": "running",
    "permissionClasses": [
      "metadata",
      "interactions_mcp",
      "dom_snapshots",
      "dom_mutations"
    ],
    "captureWaves": ["R1", "R2", "R3"]
  }
}
```

---

## 4. Operational Best Practices

* **Pre-Flight Tab Attachment:** Ensure the tab is fully initialized and not in an unattached detached state before starting.
* **Permission Class Minimization:** Only request `request_bodies`/`response_bodies` when inspecting raw HTTP payloads to reduce disk footprint and avoid payload buffer overhead.
* **Lifecycle Pairing:** Always call [`nova.session_record_stop`](nova-session-record-stop.md) when testing or workflow completes to finalize artifacts cleanly.

---

## 5. Related Tools

* [`nova.session_record_stop`](nova-session-record-stop.md) — Finalize and seal the recording.
* [`nova.session_record_status`](nova-session-record-status.md) — Check live recording health and remaining TTL.
