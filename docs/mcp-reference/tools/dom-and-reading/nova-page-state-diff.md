# `nova.page_state_diff`

> **Compares the page's client state at two moments: stores, localStorage, sessionStorage, cookies, IndexedDB and page globals.**

* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Available since 1.0.0-alpha.21.**

`nova.page_state_diff` answers "what changed in the client" between two moments: which store field flipped, which localStorage key appeared, whether a cookie was rewritten.

| Action | What it does |
| :--- | :--- |
| `snapshot` | Captures the page's client state and returns a `snapshotId`. |
| `diff` | Captures again with the same sources and lists each change with `source`, `path`, `from` and `to`. Returns `nextSnapshotId` for the next comparison. |

Sources (`sources`, all by default):

* **`stores`** - data stores the page holds (Redux-style stores, the Apollo cache, TanStack Query, Relay), recognized by their methods and read through their own read API.
* **`localStorage`, `sessionStorage`** - JSON values are compared field by field.
* **`cookies`** - from the browser's cookie store for the page's URL, HttpOnly cookies included. Attributes are shown; a value never is, a diff only says `valueChanged`.
* **`indexedDB`** - metadata only: databases, their version and the entry count per object store.
* **`globals`** - names of the window properties the page added.

For a change caused by a Nova action, pass `observe={state:{}}` on that action (for example [`nova.click_selector`](../browser-automation/nova-click-selector.md)) instead: the same diff arrives as `observed.stateDiff` in the same call. Use `nova.page_state_diff` for changes Nova does not cause: you click yourself, a timer runs, a socket event arrives.

What to know before you rely on an answer:

* **Net change.** The diff knows only the two captures. A value that changed and changed back in between does not appear.
* **`unknown` is not `added` or `removed`.** When a source hit a budget (`maxEntries`, `maxDepth`, the time budget), an entry seen on one side only is listed as unknown.
* **Page loads.** Globals and stores are not compared across a page load (`document_changed`), storage and cookies not across an origin change (`origin_changed`).
* **Masking.** Values under secret-looking keys (token, password, secret, api key, credential, session id, cookie, authorization) are compared first and masked afterwards: the change is listed with `redacted: true`.
* **Snapshots stay in memory** for 30 minutes and belong to the session that took them.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `action` | `string` | Yes | — | `snapshot`, `diff` | snapshot \| diff. |
| `targetId` | `string` | No | `"active"` | — | snapshot: target ID from nova.tabs, or 'active'. diff: optional, the snapshot's target; for a snapshot of styles and layout alone also another tab to compare with. |
| `snapshotId` | `string` | No | — | — | diff: the id from action='snapshot' or the nextSnapshotId of an earlier diff. |
| `sources` | `array` of `string` | No | — | — | snapshot: what to capture; default all client state, or styles and layout when selector is given. A diff uses the snapshot's sources. |
| `selector` | `string` | No | — | — | **Upcoming release, not published yet.** snapshot: CSS selector of the part whose look is compared (sources styles and layout), e.g. 'main'; its matches and everything inside them. Hover and focus styles: nova.force\_pseudo\_state(all=true) before the snapshot and before the diff. |
| `maxEntries` | `integer` | No | `10000` | 100–200000 | snapshot: entries captured over all sources; a source that hits it is incomplete. With selector: elements. |
| `maxDepth` | `integer` | No | `12` | 1–30 | snapshot: nesting levels followed inside a store or a JSON value. |
| `timeoutMs` | `integer` | No | `3000` | 500–20000 | snapshot: time budget of one capture inside the page; the diff's capture uses it too. Default 10000 with selector. |
| `maxChanges` | `integer` | No | `100` | 1–1000 | diff: most changes listed; changesOmitted counts the rest. |
| `redact` | `boolean` | No | `true` | — | diff: mask values under secret-looking keys (token, password, secret, api key, credential, session id, cookie, authorization). Cookie values are never shown. |

Capability bundle: `page_read_debug` (load it with `nova.tools_bundle(bundle='page_read_debug')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova.page_state_diff",
  "arguments": {
    "action": "diff",
    "snapshotId": "ps-3-a81f0c"
  }
}
```

### JSON-RPC Response (shortened)
```json
{
  "content": [
    {
      "type": "text",
      "text": "1 added, 0 removed, 2 changed, 0 unknown since ps-3-a81f0c."
    }
  ],
  "structuredContent": {
    "ok": true,
    "status": "compared",
    "targetId": "tab-1",
    "snapshotId": "ps-3-a81f0c",
    "nextSnapshotId": "ps-4-0c22d9",
    "interval": { "from": "2026-11-29T16:02:11.402Z", "to": "2026-11-29T16:02:19.977Z", "elapsedMs": 8575 },
    "sameDocument": true,
    "counts": { "added": 1, "removed": 0, "changed": 2, "unknown": 0 },
    "changes": [
      { "source": "stores", "path": "window.app.store -> redux state.user.following", "change": "changed", "type": "boolean", "from": false, "to": true },
      { "source": "localStorage", "path": "localStorage[\"recent\"] -> JSON[0]", "change": "added", "type": "string", "to": "user-7" },
      { "source": "cookies", "path": "cookie \"sid\" (.example.com /)", "change": "changed", "type": "cookie", "from": "session, httpOnly, secure, sameSite Lax", "to": "session, httpOnly, secure, sameSite Lax", "valueChanged": true }
    ],
    "changesOmitted": 0,
    "unknown": [],
    "sources": {
      "stores": { "status": "compared", "added": 0, "removed": 0, "changed": 1, "unknown": 0, "entries": { "before": 412, "after": 412 } },
      "localStorage": { "status": "compared", "added": 1, "removed": 0, "changed": 0, "unknown": 0, "entries": { "before": 9, "after": 10 } }
    },
    "redacted": true,
    "note": "Observed net change between the two captures: a value that changed and changed back in between does not appear. Unknown entries were seen on one side only while the other side's source was cut, so they may be unchanged."
  }
}
```

---

## 4. Related Tools

* [`nova.page_state_search`](nova-page-state-search.md)
* [`nova.inspect_component`](nova-inspect-component.md)
* [`nova.network_read`](nova-network-read.md)
