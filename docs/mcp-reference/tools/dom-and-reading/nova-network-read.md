# `nova.network_read`

> **Reads captured HTTP network requests and responses matching URL filters or status codes.**

* **Core Feature Guide:** [DOM Perception & Semantic Extraction](../../../core-features/tool-observation-bus-tob/README.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

`nova.network_read` returns network events recorded in the target tab: `fetch` and `xhr` requests with method, status and duration, plus `websocket`, `eventsource`, `beacon` and `performance` entries. Filters such as `urlContains`, `methods`, `kinds`, `statusMin`/`statusMax` and `onlyFailed` run in the page before the list is returned; `summarize` returns grouped counts instead of single entries. Request and response bodies are only recorded after `includeBodies: true`, and headers only for names listed in `includeHeaders`. Continue with `sinceId`.

Recording starts with the first read on a page; `tapInstalledNow: true` means earlier requests were not captured. `waitForMatchMs` waits for a matching entry instead of polling yourself; if none arrives, the call still succeeds and reports `reasonCode: "network_read.wait_timeout"`. The text block carries the same JSON as `structuredContent.result`; the response example below is shortened (`frames`, `serviceWorker`, `outputBudget` and further fields omitted).

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `targetId` | `string` | No | `"active"` | — | Target ID from nova.tabs (sandbox or browser tab ID), or 'active' / 'activeBrowserTab'. |
| `maxEntries` | `integer` | No | `500` | 1–2000 | Maximum number of entries to return. |
| `sinceId` | `integer` | No | `0` | ≥ 0 | If \> 0, only entries with id \> sinceId are returned. |
| `clear` | `boolean` | No | `false` | — | If true, clears the internal buffer after reading. |
| `includeBodies` | `boolean` | No | — | — | Arm (true) or disarm (false) body capture for future fetch/XHR/WebSocket/eventsource events when text-like. Omit it to leave the current state alone - arming once and then reading is the normal order, and a plain read never disarms it. Off until first armed. |
| `maxBodyChars` | `integer` | No | `1000` | 0–100000 | Maximum characters per captured body preview while body capture is armed. Use 0 to capture metadata only. Omit to keep the current cap. |
| `urlContains` | `string` | No | — | — | Keep only entries whose URL contains this substring (case-insensitive). Applied in the page before serialization. |
| `methods` | `array` of `string` | No | — | — | Keep only entries with one of these HTTP methods, e.g. \['POST'\]. Entries without a method (performance, websocket) drop out. |
| `kinds` | `array` of `string` | No | — | — | Keep only these entry kinds. An unknown value is rejected instead of silently matching nothing. |
| `excludeWebSocket` | `boolean` | No | `false` | — | Drop websocket entries, the usual noise source on live pages. Shorthand for a kinds filter without 'websocket'. |
| `sinceMs` | `integer` | No | `0` | 0–86400000 | Keep only entries captured within the last N milliseconds. 0 disables the time filter. |
| `onlyFailed` | `boolean` | No | `false` | — | Keep only failures: HTTP status \>= 400, a request that threw, a websocket/eventsource error, a GraphQL response with errors, a graphql-ws error, a Phoenix reply with status 'error', a Socket.IO connect\_error, or a server action, tRPC or JSON-RPC call whose protocol says failed. Entries that carry no status (performance) drop out. |
| `graphqlOnly` | `boolean` | No | `false` | — | Keep only GraphQL calls over fetch/XHR, graphql-ws frames and GraphQL stream parts (SSE, @defer). |
| `graphqlOperation` | `string` | No | — | ≤ 200 characters | Keep only GraphQL calls, graphql-ws frames and GraphQL stream parts whose operationName contains this text (case-insensitive), e.g. 'UpdateCart'. Works without includeBodies for the request itself; variables and the response need includeBodies armed before the call. |
| `statusMin` | `integer` | No | `0` | 0–599 | Lowest HTTP status to keep, e.g. 400 for errors. Entries without a status drop out. 0 disables. |
| `statusMax` | `integer` | No | `0` | 0–599 | Highest HTTP status to keep, e.g. 299 together with statusMin=200. Entries without a status drop out. 0 disables. |
| `includeHeaders` | `array` of `string` | No | — | ≤ 12 items | Header names to record on future events, e.g. \['x-request-id','cache-control'\]. Only the named ones are stored - recording every header would cost buffer and budget on every entry. Like includeBodies this works forward only; omit to keep the current set, pass an empty array to stop capturing. Credential headers (authorization, cookie, x-api-key and similar) come back in full; redactHeaders=true masks them. |
| `redact` | `array` of `string` | No | — | ≤ 20 items | Names whose values are masked in the returned entries: URL query parameters, same-named headers and same-named keys in GraphQL variables and decoded WebSocket frames, e.g. \['accessHash','token','password'\]. Credentials travel in URLs at least as often as in headers - a live page carried its account access hash as a query parameter on every presence call. The parameter name and the rest of the URL stay readable, so the entry still shows WHICH call was made. Applied on output, on a copy, so a later read without it still sees the real values. |
| `includeValues` | `boolean` | No | `false` | — | **Upcoming release, not published yet.** With summarize=true and groupBy='site': each of sharedIdentifiers also carries its value, not only the fingerprint - to debug which id a page or a tracker hands on. Needs \_meta.intent (the values are ids, e-mail addresses and tokens of the person using the page); fields named in redact stay \[redacted\]. |
| `redactHeaders` | `boolean` | No | `false` | — | Mask credential headers (authorization, cookie, x-api-key and similar) as \[redacted\] instead of returning their value. Off by default: a header you named in includeHeaders is one you meant to see, and a masked Authorization is what an auth problem cannot be debugged with. Turn it on when the value should not travel into the response and Nova's action log on disk. |
| `summarize` | `boolean` | No | `false` | — | Return aggregated groups INSTEAD of single entries: count, status histogram, failures, min/median/max duration, firstId/lastId per group, and for fetch/XHR the credential kinds (auth) and the JSON response shape (responseShape) - an API map of the page. Resources of browser extensions (chrome-extension://) are left out of the groups and counted in extensionEntriesHidden; urlContains='chrome-extension' keeps them. On a polling page this turns hundreds of near-identical calls into a few lines. maxEntries then caps the number of groups. |
| `waitForMatchMs` | `integer` | No | `0` | 0–120000 | Wait up to this long for an entry that passes the filters, instead of polling yourself. Use it after a click to see whether the request goes out: the wait starts at the current tap position unless you pass sinceId, so only NEW events count. On timeout the call still succeeds with an empty list plus wait.timedOut=true and reasonCode 'network\_read.wait\_timeout' - that is not the same as a quiet page. 0 disables waiting. |
| `search` | `string` | No | — | 2–200 characters | **Upcoming release, not published yet.** Keep only entries that carry this text (case-insensitive) anywhere Nova recorded: URL (also URL-decoded), recorded headers, request and response body previews, WebSocket/EventSource frames, GraphQL variables and errors. Each entry gets searchHits \[{field, at, snippet}\] and the answer a search block: firstSeen/lastSeen (id, ts, url, fields), byField counts, the endpoints that carried it, and coverage (entriesSearched, entriesWithBodies, entriesWithCutBodies). Use it to follow one value through a flow - an order id, a product id, a value that went missing - and to see where it appeared first. Bodies are searched only as far as they were recorded: arm includeBodies before the flow and raise maxBodyChars when coverage says bodies were cut; no hit with entriesWithBodies=0 proves nothing about bodies. Works with the other filters and with summarize (groups of the matching entries). |
| `compare` | `array` of `integer` | No | — | 2–2 items | **Upcoming release, not published yet.** Two entry ids from an earlier read: answers comparison {a, b, sameDocument, changes\[{path, before, after}\], notCompared} instead of entries - what differs between a call that worked and one that failed (URL, status, headers, GraphQL variables and errors, request and response JSON when both were recorded whole). Filters do not apply; redact does. Not with summarize or clear. |
| `pollIntervalMs` | `integer` | No | `250` | 50–5000 | How often the filtered read is repeated while waiting. Only used with waitForMatchMs. |
| `sockets` | `boolean` | No | `false` | — | Also return tap.sockets: which WebSockets are open, connecting or closed and their live channels, as an inventory instead of single frames. Per socket url (masked by redact), readyState, protocol, connectionEpoch (counts reconnects to the same address), open/close times and close code, frame counts, lastEvidenceAt, dialect; with includeBodies armed also Phoenix topics with state joining/joined/errored/leaving/left/closed, or unknown\_before\_tap when the join came before decoding was armed (channelsDecodedSince). Only sockets created after the tap was installed (tapInstalledAt) are listed; nothing is guessed. |
| `captureStacks` | `boolean` | No | — | — | **Upcoming release, not published yet.** Arm (true) or disarm (false) caller stacks for future fetch, XHR, WebSocket (connect and send), EventSource and sendBeacon calls: each entry then carries stack, up to 16 frames {url, fn, line, col} (1-based) of the page code that made the call, Nova's own frames removed (a page's own fetch wrappers stay on top) - which code sent this request. Costs one Error object per call while armed. Omit to leave it as it is; works forward only, like includeBodies. Kept across navigations with acrossNavigation. |
| `resolveInitiators` | `boolean` | No | `false` | — | **Upcoming release, not published yet.** Resolve the initiator frame of each listed entry's stack to a place in the code - the first frame below wrappers the page put around fetch (frames in most stacks of the read, listed in sharedWrapperFrames) - (answer initiatorLocations: per distinct frame the original file, line, column and name from the script's source map, else the webpack moduleId and the enclosing function, with entryIds). Passive: uses the scripts the browser holds and source maps that are inline or already loaded by nova.bundle\_modules(action='locate', fetchSourceMaps=true); at most 20 frames and 4 s per read (budgetExhausted). Needs entries taken with captureStacks armed. Not with summarize or compare. |
| `acrossNavigation` | `boolean` | No | — | — | **Upcoming release, not published yet.** true: keep the tap in every new document of this tab on the origin open now (after each navigation and reload), installed before the page's first script with this call's includeBodies, maxBodyChars, includeHeaders, redactHeaders and captureStacks - so requests made while a page loads are read too. false: remove it (the document open now keeps its tap until it is left). Omit to leave it as it is. It is an init script of your agent session (nova.init\_script\_list shows it, it ends with your session); while it is set nova.vault\_card\_fill refuses the tab. The answer says the state in acrossNavigation. |
| `groupBy` | `string` | No | `"endpoint"` | `endpoint`, `url`, `status`, `kind`, `operation`, `site` | Grouping key when summarize=true. 'endpoint' (default) groups by method plus path with numeric, uuid and long opaque segments collapsed, so calls that differ only by id land in one group; 'url' keeps the exact URL; 'operation' groups GraphQL calls by type and operationName, server actions, RSC routes, tRPC procedures and JSON-RPC methods by protocol.operation, WebSocket frames by subscription, Phoenix topic+event or Socket.IO event, everything else by endpoint; 'site' groups every entry (Performance rows too, so tracking pixels count) by the site it went to - the page's own site (pageSite) first, then thirdParty=true sites - each with kinds and sent {paramNames, bodyKeys, dataKinds, auth}: the query parameter and body names the page sent there and the kinds of data found in them ('email', 'token' for a signed JWT, 'page\_address' when the page's own host travelled to another host), never the values; bodyKeys need includeBodies armed. sharedIdentifiers lists values that went unchanged to two or more sites, at least one a third party (an id, an e-mail, a token handed on - cookie sync): fingerprint (first 12 hex of its SHA-256, the same in every read and recording; the value itself only with includeValues=true, which needs \_meta.intent), length, kind, thirdPartySites and per site the fields that carried it, firstSeen and count (from query parameters, recorded request bodies and the page's readable cookies, named cookie:\<name\>). With 'endpoint', 'url' or 'operation', a group with at least two recorded JSON answers also has responseFields {answers, fields, optional \[{path, seen, of}\], typeVaries \[{path, types}\]}: fields not in every answer and fields whose type changed (e.g. \['null','string'\] = nullable), paths like 'items\[\].price'; a field under an empty array or a level the shape cut does not count as missing. |
| `maxChars` | `integer` | No | `50000` | 1000–5000000 | Maximum serialized response characters before truncation. Defaults shrink automatically under context pressure unless explicitly provided. |

Capability bundle: `page_read_debug` (load it with `nova.tools_bundle(bundle='page_read_debug')`).
Tool category: `safe` (lowest risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova_network_read",
  "arguments": {
    "targetId": "tab-1",
    "urlContains": "/api/",
    "maxEntries": 25
  }
}
```

### JSON-RPC Response
```json
{
  "content": [
    {
      "type": "text",
      "text": "{\"ok\":true,\"requestedMax\":25,\"sinceId\":0,\"clearAfterRead\":false,\"lastId\":31,\"tapInstalledNow\":false,\"entriesConsidered\":31,\"entriesMatched\":1,\"entriesFilteredOut\":30,\"entries\":[{\"id\":12,\"ts\":1791025200789,\"kind\":\"fetch\",\"url\":\"https://example.com/api/products\",\"method\":\"GET\",\"status\":200,\"ok\":true,\"durationMs\":140,\"contentType\":\"application/json\"}]}"
    }
  ],
  "structuredContent": {
    "targetId": "tab-1",
    "ok": true,
    "maxEntries": 25,
    "sinceId": 0,
    "clear": false,
    "entriesCount": 1,
    "entriesTotal": 1,
    "entriesOmitted": 0,
    "truncated": false,
    "result": {
      "ok": true,
      "requestedMax": 25,
      "sinceId": 0,
      "clearAfterRead": false,
      "lastId": 31,
      "tapInstalledNow": false,
      "entriesConsidered": 31,
      "entriesMatched": 1,
      "entriesFilteredOut": 30,
      "entries": [
        {
          "id": 12,
          "ts": 1791025200789,
          "kind": "fetch",
          "url": "https://example.com/api/products",
          "method": "GET",
          "status": 200,
          "ok": true,
          "durationMs": 140,
          "contentType": "application/json"
        }
      ]
    },
    "tap": {
      "filterActive": true,
      "urlContains": "/api/",
      "excludeWebSocket": false,
      "sinceMs": 0,
      "statusMin": 0,
      "statusMax": 0,
      "onlyFailed": false,
      "summarize": false,
      "entriesConsidered": 31,
      "entriesFilteredOut": 30,
      "tapInstalledNow": false
    }
  }
}
```

---

## 4. Operational Best Practices

* **XHR / Fetch Auditing:** Verify background AJAX requests completed successfully after form submissions.

---

## 5. Related Tools

* [`nova.console_read`](nova-console-read.md)
* [`nova.fetch_resource`](nova-fetch-resource.md)
