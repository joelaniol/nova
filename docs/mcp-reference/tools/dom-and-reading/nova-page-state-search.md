# `nova.page_state_search`

> **Finds where a key or a value lives in the page's own JavaScript memory and names the path.**

* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Available since 1.0.0-alpha.21.**

`nova.page_state_search` answers questions like "where does the page keep `isShadowbanned`" or "which object holds `64186773`" without a hand-written walk through objects in [`nova.eval`](nova-eval.md).

It searches breadth-first, so shallow hits come first:

| Root | What is searched |
| :--- | :--- |
| `globals` | The `window` globals the page added (the browser's own globals are left out) and everything below them. |
| `stores` | Data stores found below those globals - Redux-style `getState()`, an Apollo client cache, TanStack Query, Relay - read through their own read API, then searched. |
| `localStorage`, `sessionStorage` | Keys and values; values that are JSON are parsed and searched inside. |

Each hit names a readable `path` (for example `window.store -> redux state.cart.cartId`), the `type`, a short `value` preview and the `store` it lies in. With `includeSegments=true` it also carries the path as structured `segments`.

What to know before you rely on an answer:

* **Numbers and text are compared separately.** `value: 42` finds the number 42; `value: "42"` finds text containing 42.
* **Not passive.** Page getters are counted and never run, but listing the keys of a Proxy runs its trap, and a store is read through its own read API.
* **Coverage is reported.** Every budget (depth, objects, properties, collection entries, string length, time) is checked during the walk. `stopReason` and `complete` say how much was searched; an empty result with `complete: false` does not prove the value is absent.
* **Out of reach:** values held only in closures, module variables or private class fields. Component state and stores that sit only in a component context are read by [`nova.inspect_component`](nova-inspect-component.md).
* **Masking:** with `redact` (default `true`), a value is masked when a key on its path looks like a secret (token, password, secret, credential, api key, session id, cookie, authorization). A secret under a neutral name stays readable.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `targetId` | `string` | No | `"active"` | — | Target ID from nova.tabs (sandbox or browser tab ID), or 'active'. Searches the top document. |
| `key` | `string` | No | — | 1–500 characters | Property or storage key to find, e.g. 'isShadowbanned'. With value, a hit needs both on the same property. |
| `keyMatch` | `string` | No | `"contains"` | `contains`, `exact`, `regex` | contains = substring, case-insensitive; exact = the whole key, case-sensitive; regex = JavaScript regular expression, case-sensitive, at most 200 characters. |
| `value` | `string or number or boolean` | No | — | — | Value to find. A string matches text values (see valueMatch); a number matches numbers only and a boolean booleans only, exactly. With key, a hit needs both. |
| `valueMatch` | `string` | No | `"contains"` | `contains`, `exact`, `regex` | For a text value: contains = substring, case-insensitive; exact = whole text, case-sensitive; regex = JavaScript regular expression, at most 200 characters. |
| `roots` | `array` of `string` | No | — | — | Where to search. globals = window globals the page added and everything below them; stores = read recognized stores found below those globals and search their state (with only stores, nothing outside a store is reported); localStorage, sessionStorage = keys and values, JSON values searched inside; embedded = server data in the page's HTML (RSC flight, Nuxt devalue, JSON and ld+json script blocks), decoded first - coverage.embedded says what was read and cut. Default: all five. |
| `maxDepth` | `integer` | No | `8` | 1–20 | Maximum property steps from a root; reading a store's state is not a step. Objects deeper down are counted in coverage.depthLimited. Embedded server data is searched to its full decoded depth instead: it is plain data, already bounded while decoding. |
| `maxResults` | `integer` | No | `50` | 1–500 | Stop after this many hits (stopReason maxResults); shallow hits come first. |
| `maxVisited` | `integer` | No | `20000` | 100–200000 | Maximum objects whose properties are read. |
| `maxProperties` | `integer` | No | `200000` | 1000–2000000 | Maximum properties tested in total. |
| `maxPropertiesPerObject` | `integer` | No | `2000` | 10–20000 | Maximum keys read per object; the rest is counted in coverage.perObjectCut. |
| `maxCollectionEntries` | `integer` | No | `1000` | 10–20000 | Maximum entries read per array, Map, Set and storage area. |
| `maxStringChars` | `integer` | No | `10000` | 100–100000 | Longer texts are matched on their first maxStringChars characters only (coverage.stringsCut). |
| `timeoutMs` | `integer` | No | `3000` | 500–20000 | Time budget of the walk inside the page; it stops itself with stopReason timeout. |
| `redact` | `boolean` | No | `true` | — | true masks values whose path contains a secret-looking key name. false returns the values as the page holds them. |
| `includeSegments` | `boolean` | No | `false` | — | **Upcoming release, not published yet.** Also return each hit's path as structured segments (kind global, prop, symbol, index, mapEntry, setItem, store, storage, json, embedded), for a key the readable path cannot spell unambiguously. Off by default: they repeat the path and grow with its depth. |

Capability bundle: `page_read_debug` (load it with `nova.tools_bundle(bundle='page_read_debug')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova.page_state_search",
  "arguments": {
    "targetId": "tab-1",
    "key": "cartId",
    "keyMatch": "exact"
  }
}
```

### JSON-RPC Response (shortened)
```json
{
  "content": [
    {
      "type": "text",
      "text": "1 match(es); first: window.store -> redux state.cart.cartId"
    }
  ],
  "structuredContent": {
    "targetId": "tab-1",
    "ok": true,
    "status": "searched",
    "query": { "key": "cartId", "keyMatch": "exact", "roots": ["globals", "stores", "localStorage", "sessionStorage"] },
    "document": { "url": "https://shop.example.com/cart", "timeOrigin": 1764400000123.4 },
    "hitCount": 1,
    "hits": [
      {
        "path": "window.store -> redux state.cart.cartId",
        "type": "string",
        "value": "C-9",
        "depth": 3,
        "store": "redux"
      }
    ],
    "stopReason": null,
    "complete": true,
    "truncated": false,
    "stores": [{ "path": "window.store", "kind": "redux", "read": true }],
    "coverage": {
      "pageGlobals": 12,
      "objectsVisited": 418,
      "propertiesRead": 3120,
      "gettersSkipped": 4,
      "depthLimited": 0,
      "browserGlobalsBaseline": "isolated_world"
    },
    "redacted": true,
    "notReachable": "Values held only in closures, module variables or class private fields are not reachable from window; component state and context stores are read by nova.inspect_component.",
    "hint": null
  }
}
```

---

## 4. Related Tools

* [`nova.inspect_component`](nova-inspect-component.md)
* [`nova.eval`](nova-eval.md)
* [`nova.network_read`](nova-network-read.md)
