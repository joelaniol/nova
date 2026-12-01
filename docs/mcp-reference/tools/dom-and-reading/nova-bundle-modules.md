# `nova.bundle_modules`

> **Reads the modules of the page's webpack bundle and lists the GraphQL operations the page can send.**

> **Upcoming in v1.0.0-alpha.21 - not in a published release yet.** The current setup does not have this tool.

* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

`nova.bundle_modules` answers "which module holds this code" and "which GraphQL operations can this page send" without grepping minified bundles for module ids or operation names that change with every deploy.

| Action | What it returns |
| :--- | :--- |
| `list` | Module ids with their chunk ids, size and a content hash, page by page (`offset`, `limit`). |
| `search` | Matches of a text or a regular expression in the module sources, each with module id and surrounding code - module boundaries that [`nova.grep_resources`](../app-shell-and-ui/nova-grep-resources.md) does not have. |
| `source` | The source of one module, paged with `charOffset` and `maxChars`. |
| `graphql` | Each operation (query, mutation, subscription) with its variables and their types and its top-level fields. |

What to know before you rely on an answer:

* **Passive.** Nova reads the chunk arrays the page already holds; no module is executed and nothing is loaded. A chunk array is recognized by its structure, not by its name.
* **Module ids change with every deploy.** Find a module with `search`; the `hash` recognizes the same module content again.
* **Not every module is listed.** Modules compiled into the webpack runtime or entry file are not in a chunk array; search that file with [`nova.grep_resources`](../app-shell-and-ui/nova-grep-resources.md).
* **No webpack, `bundler: "unknown"`.** Vite/ESM and other bundlers load their code as separate script files: list them with [`nova.list_resources`](../app-shell-and-ui/nova-list-resources.md) and search them with `nova.grep_resources`. `graphql` still reads inline scripts and observed requests.
* **Evidence per operation.** `parsed_document` means its text was found and parsed (variables and fields come from there); `network_observed` means Nova's network capture saw the page send it; `source_candidate` means only a keyword or a document literal was found, without variables.
* **Persisted queries** send only a hash. They appear only when [`nova.network_read`](nova-network-read.md) was armed before the request was sent. Observed requests contribute name, type, hash and endpoint, never their variables.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `targetId` | `string` | No | `"active"` | — | Target ID from nova.tabs (sandbox or browser tab ID), or 'active'. Reads the top document. |
| `action` | `string` | Yes | — | `list`, `search`, `source`, `graphql` | list \| search \| source \| graphql. |
| `runtime` | `string` | No | — | — | source: the chunk array's global name when the same module id exists in several runtimes (answer status 'ambiguous'). |
| `moduleId` | `string` | No | — | — | source: the module id from action='list' or 'search'. |
| `offset` | `integer` | No | `0` | 0–1000000 | list: first module to return (nextOffset of the previous page). |
| `limit` | `integer` | No | `100` | 1–1000 | list: modules per page. |
| `query` | `string` | No | — | 1–500 characters | search: the text or regex to find in module sources. |
| `match` | `string` | No | `"contains"` | `contains`, `regex` | search: contains = substring, case-insensitive; regex = JavaScript regular expression, case-sensitive, at most 200 characters. |
| `maxResults` | `integer` | No | `50` | 1–500 | search: stop after this many matches (at most 3 per module). |
| `contextChars` | `integer` | No | `80` | 0–500 | search: characters of source shown before and after each match. |
| `charOffset` | `integer` | No | `0` | ≥ 0 | source: first character to return (nextCharOffset of the previous read). |
| `maxChars` | `integer` | No | `20000` | 100–200000 | source: characters to return. |
| `operation` | `string` | No | — | — | graphql: keep only operations whose name contains this text (case-insensitive). |
| `timeoutMs` | `integer` | No | `5000` | 500–20000 | Time budget inside the page; a read that runs out says timedOut. |

Capability bundle: `page_read_debug` (load it with `nova.tools_bundle(bundle='page_read_debug')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova.bundle_modules",
  "arguments": {
    "targetId": "tab-1",
    "action": "graphql",
    "operation": "Cart"
  }
}
```

### JSON-RPC Response (shortened)
```json
{
  "content": [
    {
      "type": "text",
      "text": "1 GraphQL operation(s): query GetCart"
    }
  ],
  "structuredContent": {
    "ok": true,
    "bundler": "webpack",
    "document": { "url": "https://shop.example.com/cart", "timeOrigin": 1764400000123.4 },
    "runtimes": [{ "name": "webpackChunkshop", "chunks": 14, "modules": 812 }],
    "moduleCount": 812,
    "status": "graphql",
    "operationCount": 1,
    "operations": [
      {
        "type": "query",
        "name": "GetCart",
        "evidence": ["network_observed", "parsed_document"],
        "variables": [{ "name": "id", "type": "ID!" }],
        "topFields": ["cart"],
        "sources": [{ "kind": "module", "runtime": "webpackChunkshop", "moduleId": "48213", "hash": "9f3a61c2" }],
        "observedCount": 2,
        "endpoints": ["https://shop.example.com/graphql"]
      }
    ],
    "coverage": {
      "modulesScanned": 812,
      "inlineScripts": 3,
      "externalScriptCount": 6,
      "candidatesCut": 0,
      "networkTap": "read"
    },
    "timedOut": false,
    "browserGlobalsBaseline": "isolated_world",
    "hint": "Modules compiled into the webpack runtime/entry file are not in a chunk array and are not listed; nova.grep_resources searches that file. Persisted queries send only a hash: they appear here only after nova.network_read was armed before the action that sent them."
  }
}
```

---

## 4. Related Tools

* [`nova.grep_resources`](../app-shell-and-ui/nova-grep-resources.md)
* [`nova.network_read`](nova-network-read.md)
* [`nova.page_state_search`](nova-page-state-search.md)
