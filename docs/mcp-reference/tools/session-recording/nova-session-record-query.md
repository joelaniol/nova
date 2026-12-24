# `nova.session_record_query`

Queries the complete CDP network stream of a finalized recording with rich filters (URL regex, status, headers).

---

## 1. Overview

`nova.session_record_query` inspects the decrypted network timeline of a finalized recording. It reads the CDP Network domain stream captured for the recorded tab's root frame — every asset, API call, and redirect on that frame. Cross-origin iframes (OOPIFs) are a known capture gap: Nova attaches to the root target only, so requests from cross-origin subframes are not captured.

* **Core Architecture Guide:** [Session Recording & Time-Travel Debugging](../../../core-features/session-recording/README.md)

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `recordingId` | `string` | No | — | — | Recording ID. Omit to list existing recording manifests only, without decrypting recording contents. |
| `redact` | `boolean` | No | `false` | — | true returns sanitized metadata; false preserves full recorded debug values. Never recovers data redacted during capture. |
| `urlMatch` | `string` | No | — | — | Regex applied case-insensitively to entry URL. Invalid regex disables the filter. |
| `method` | `string` | No | — | — | Exact HTTP method match (GET/POST/...). |
| `mimeType` | `string` | No | — | — | MIME-type prefix match (e.g. 'application/json' matches 'application/json; charset=utf-8'). |
| `statusGte` | `integer` | No | — | 0–999 | Filter status \>= value. |
| `statusLte` | `integer` | No | — | 0–999 | Filter status \<= value. |
| `sinceMs` | `integer` | No | — | — | Filter timestamp \>= Unix-ms (ISO-8601 string also accepted). |
| `untilMs` | `integer` | No | — | — | Filter timestamp \<= Unix-ms (ISO-8601 string also accepted). |
| `hasBody` | `boolean` | No | — | — | Filter entries with/without a captured body (request or response). |
| `vaultMatched` | `boolean` | No | — | — | Filter entries where the redaction pipeline matched a vault fingerprint in the body. |
| `limit` | `integer` | No | `50` | 1–1000 | Max entries returned (totalMatchCount reports the full match count). |
| `outcome` | `string` | No | — | `finished`, `failed`, `canceled`, `blocked`, `in_flight_at_stop`, `started_before_recording`, `not_finished` | **Upcoming release, not published yet.** Only requests that ended this way; not\_finished = everything except finished. |
| `search` | `string` | No | — | 2–200 characters | **Upcoming release, not published yet.** Analysis: follow this value through the recording (URLs, decoded parameters, headers, bodies with their JSON path, WebSocket frames when websocket\_payloads was recorded): first and last sighting, endpoints, and whether it was sent on after it was received. |
| `groupBy` | `string` | No | — | `site`, `operation` | **Upcoming release, not published yet.** Analysis: 'site' = every contacted site with what reached it (transmitted / only attempted); 'operation' = one profile per endpoint or GraphQL operation. |
| `compareWith` | `string` | No | — | — | **Upcoming release, not published yet.** Analysis: recordingId of a second recording; the answer lists what differs between the two (filters apply to both). |
| `compareSinceMs` | `integer` | No | — | — | **Upcoming release, not published yet.** Window start (Unix ms or ISO-8601) for the compareWith recording; sinceMs/untilMs set this recording's window. |
| `compareUntilMs` | `integer` | No | — | — | **Upcoming release, not published yet.** Window end (Unix ms or ISO-8601) for the compareWith recording. |
| `baseline` | `array` of `string` | No | — | 1–10 items | **Upcoming release, not published yet.** Analysis: recordingIds of 1-10 earlier recordings of the same flow; this recording is held against their range (rate, error share, median duration, missing and new operations). |
| `includeValues` | `boolean` | No | `false` | — | **Upcoming release, not published yet.** With groupBy='site': each of sharedIdentifiers also carries its value, not only the fingerprint - to debug which id a page or a tracker handed on. Needs \_meta.intent (the values are ids, e-mail addresses and tokens of the person recorded). |
| `timeline` | `string` | No | — | `errors`, `credentials`, `unified` | **Upcoming release, not published yet.** 'errors' / 'credentials' read a store kept over days instead of one recording (the error / credential timeline of site; take site, sandbox, days, format, kind, limit; no recordingId). 'unified' merges every stream of recordingId into one time order with each row's clock (takes recordingId, limit, sinceMs, untilMs, redact). |
| `site` | `string` | No | — | — | **Upcoming release, not published yet.** timeline: the website ('example.com', or any http(s) address on it). |
| `sandbox` | `string` | No | — | — | **Upcoming release, not published yet.** timeline: the sandbox id as nova.tabs names it; omitted or 'browser' = the normal tabs. |
| `days` | `integer` | No | `7` | 1–182 | **Upcoming release, not published yet.** timeline: length of the period read (diff: of each of the two periods). |
| `format` | `string` | No | `"summary"` | `summary`, `series`, `diff`, `events` | **Upcoming release, not published yet.** timeline: errors summary \| series \| diff; credentials summary \| events. |
| `kind` | `string` | No | — | `runtime_exception`, `unhandled_rejection`, `console_error`, `browser_message`, `http_error_response`, `transport_failure`, `cancelled`, `policy_blocked`, `graphql_error`, `cookie`, `authorization`, `header`, `query`, `json` | **Upcoming release, not published yet.** timeline: only this error kind (errors) or credential kind (credentials). |
| `operationParams` | `array` of `string` | No | — | ≤ 10 items | **Upcoming release, not published yet.** Query parameter names whose values split an operation (e.g. \['action'\] for /api?action=list vs ?action=save); used by groupBy='operation', compareWith and baseline. |

Capability bundle: `session_recording` (load it with `nova.tools_bundle(bundle='session_recording')`).
Tool category: `safe` (lowest risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Examples

### JSON-RPC Request
```json
{
  "name": "nova.session_record_query",
  "arguments": {
    "recordingId": "rec-9b21f04a",
    "urlMatch": ".*\\/api\\/v1\\/checkout.*",
    "statusGte": 400
  }
}
```

### JSON-RPC Response
```json
{
  "content": [
    {
      "type": "text",
      "text": "Recording rec-9b21f04a: query returned 1 of 1 matching request row(s)."
    }
  ],
  "structuredContent": {
    "ok": true,
    "recordingId": "rec-9b21f04a",
    "totalMatchCount": 1,
    "entries": [
      {
        "requestId": "req-44810a",
        "timestamp": "2026-10-02T20:18:22Z",
        "method": "POST",
        "url": "https://example.com/api/v1/checkout/pay",
        "status": 402,
        "mimeType": "application/json",
        "sizeBytes": 128,
        "hasBody": true,
        "bodyPolicy": "Captured",
        "vaultFingerprintMatched": false,
        "errorText": null
      }
    ]
  }
}
```

---

## 4. Operational Best Practices

* **Pinpoint API Errors:** Use `statusGte: 400` to instantly locate broken endpoints, authentication failures, and rate limit responses without manual inspection.
* **Follow-Up Detail Inspection:** Pass the discovered `requestId` to [`nova.session_record_get_entry`](nova-session-record-get-entry.md) to inspect the raw network event lines and captured body metadata.
* **Vault Verification:** Check `vaultFingerprintMatched: true` on an entry (or pass `vaultMatched: true` as a filter) to verify that autofilled credentials were sent and recognized by the redaction pipeline.

---

## 5. Related Tools

* [`nova.session_record_get_entry`](nova-session-record-get-entry.md) — Inspect single request details.
* [`nova.session_record_stop`](nova-session-record-stop.md) — Finalize recording before querying.
