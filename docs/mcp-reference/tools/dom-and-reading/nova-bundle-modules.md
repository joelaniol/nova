# `nova.bundle_modules`

> **Reads the modules of the page's webpack bundle, lists the GraphQL operations the page can send and (upcoming release) debugs its GraphQL endpoint: schema by introspection, validation, running a query.**

* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Available since 1.0.0-alpha.21.**

`nova.bundle_modules` answers "which module holds this code" and "which GraphQL operations can this page send" without grepping minified bundles for module ids or operation names that change with every deploy. The GraphQL actions go further and ask the page's GraphQL endpoint itself: which operations and types exist, whether a query matches them, and what the server answers.

| Action | What it returns |
| :--- | :--- |
| `list` | Module ids with their chunk ids, size and a content hash, page by page (`offset`, `limit`). |
| `search` | Matches of a text or a regular expression in the module sources, each with module id and surrounding code - module boundaries that [`nova.grep_resources`](../app-shell-and-ui/nova-grep-resources.md) does not have. |
| `source` | The source of one module, paged with `charOffset` and `maxChars`. |
| `graphql` | Each operation (query, mutation, subscription) with its variables and their types and its top-level fields. *Upcoming release, not published yet:* the endpoints the page uses or names (`endpointCandidates`), and per operation a `schemaCheck` once a schema of that endpoint was read; persisted-query hashes the page sent, matched to its operations, and which operations use each fragment. |
| `graphql_document` | *Upcoming release, not published yet.* Sends nothing. Prints a GraphQL `document` (or one of the page's operations, by `operation`) in standard formatting with the fragments it uses, measures its depth and size, and lists the persisted-query hashes it may be sent under. |
| `graphql_schema` | *Upcoming release, not published yet.* The server's schema by introspection: root queries, mutations and subscriptions as signatures, type counts, custom scalars and directives, and `pageCheck` - which of the page's own operations fail against the schema. `typeName` shows one type with every place that uses it, `query` searches names and descriptions, `format: "sdl"` returns the schema as SDL text. Each changed reading is kept: `format: "diff"` shows what changed since the reading before and which changes break clients, `format: "history"` lists the readings, `format: "introspection"` exports the schema as JSON; `savePath` writes a view to a file of your choice. |
| `graphql_validate` | *Upcoming release, not published yet.* Checks a GraphQL `document` against the schema without sending it: unknown fields and types with suggestions, arguments, variables, fragments, deprecated use. |
| `graphql_query` | *Upcoming release, not published yet.* Runs one query from the tab and returns `data`, `errors` with `path` and `code`, the HTTP status and timing. Mutations and subscriptions are refused. |

What to know before you rely on an answer:

* **Passive: `list`, `search`, `source`, `graphql`.** Nova reads the chunk arrays the page already holds; no module is executed and nothing is loaded. A chunk array is recognized by its structure, not by its name.
* **The GraphQL endpoint actions send real requests** from the tab, with its cookies and under its origin, like the page's own GraphQL client. If the API wants a token the page keeps outside its cookies, pass it in `headers` (values are sent, never returned). The endpoint is taken from `endpoint`, otherwise from the one endpoint the page was seen calling or naming; with several or none, the answer lists `endpointCandidates` and sends nothing.
* **A server can hide its schema.** `introspection_disabled` and `persisted_queries_only` say so; the operations the page sends (`graphql`) and running a query (`graphql_query`) still work. A server behind a query depth limit (common with a CDN in front of the API) is read type by type instead of in one query. The schema is kept for 15 minutes per tab, endpoint and headers; `refresh: true` reads it again.
* **Writes are not sent from here.** `graphql_query` refuses a document with a mutation or subscription; send such a request deliberately with [`nova.network_replay`](../proxy-and-network/nova-network-replay.md).
* **Module ids change with every deploy.** Find a module with `search`; the `hash` recognizes the same module content again.
* **Not every module is listed.** Modules compiled into the webpack runtime or entry file are not in a chunk array; search that file with [`nova.grep_resources`](../app-shell-and-ui/nova-grep-resources.md).
* **No webpack, `bundler: "unknown"`.** Vite/ESM and other bundlers load their code as separate script files: list them with [`nova.list_resources`](../app-shell-and-ui/nova-list-resources.md) and search them with `nova.grep_resources`. `graphql` still reads inline scripts and observed requests.
* **Evidence per operation.** `parsed_document` means its text was found and parsed (variables and fields come from there); `network_observed` means Nova's network capture saw the page send it; `source_candidate` means only a name was found, without variables. Precompiled documents (the `{kind: "Document", ...}` objects that graphql-tag build plugins and code generators put into bundles) are read as data, never run, and printed back to GraphQL text, so they count as `parsed_document`.
* **Candidate budget.** `coverage.candidatesCut` above 0 means documents were left out; raise `maxCandidates` or `maxCandidateTotalChars` and read again before concluding an operation is missing.
* **Persisted queries** send only a hash. They appear only when [`nova.network_read`](nova-network-read.md) was armed before the request was sent. Observed requests contribute name, type, hash and endpoint, never their variables.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `targetId` | `string` | No | `"active"` | — | Target ID from nova.tabs (sandbox or browser tab ID), or 'active'. Reads the top document; the GraphQL actions send from it with its cookies. |
| `action` | `string` | Yes | — | `list`, `search`, `source`, `api`, `graphql`, `graphql_document`, `graphql_schema`, `graphql_validate`, `graphql_query`, `rest_schema`, `locate` | list \| search \| source \| api \| graphql \| graphql\_document (passive reads) \| graphql\_schema (introspection and its views) \| graphql\_validate (check document against the schema) \| graphql\_query (run one query) \| rest\_schema (the site's REST API shapes over days, from api\_shapes recordings) \| locate (a generated position, frames or an error family -\> the place in the code). |
| `url` | `string` | No | — | — | **Upcoming release, not published yet.** locate: the script address of the place (with line and column). |
| `script` | `string` | No | — | — | **Upcoming release, not published yet.** locate: instead of url, a logical script path as the error timeline shows it (topFrame.script, hash parts as '\*'); several loaded scripts with that path answer ambiguous\_script unless scriptVersionId picks one. |
| `line` | `integer` | No | — | ≥ 1 | **Upcoming release, not published yet.** locate: 1-based line in the generated script, as DevTools and stack traces show it. |
| `column` | `integer` | No | — | ≥ 1 | **Upcoming release, not published yet.** locate: 1-based column in that line (UTF-16 code units, as V8 counts). |
| `scriptVersionId` | `string` | No | — | — | **Upcoming release, not published yet.** locate: the script version the place was recorded against (from the error timeline); a loaded script of another version answers historical\_artifact\_unavailable instead of today's code. |
| `frames` | `array` of `object` | No | — | ≤ 20 items | **Upcoming release, not published yet.** locate: several places at once, each {url or script, line, column, scriptVersionId?, function?} (1-based). A tap stack's frames {url, fn, line, col} and a recorded initiator's CDP call frames {url, functionName, lineNumber, columnNumber} (0-based) go in unchanged. |
| `errorFamily` | `string` | No | — | — | **Upcoming release, not published yet.** locate: a family id from nova.session\_record\_query timeline='errors' on this tab's site (days, default 30, is the period searched). |
| `fetchSourceMaps` | `boolean` | No | `false` | — | **Upcoming release, not published yet.** locate: load a source map named by its address (a request to the site, made by the browser outside the page, without cookies). Off: only inline maps and maps loaded earlier are used. |
| `sourceMapCookies` | `boolean` | No | `false` | — | **Upcoming release, not published yet.** locate with fetchSourceMaps: send the tab's cookies with the source map request (a map behind a login). Needs \_meta.intent. |
| `sourceMapUrl` | `string` | No | — | — | **Upcoming release, not published yet.** locate: the source map to use for the script(s) of this call, when the script names none (a map announced in a SourceMap response header, or kept elsewhere). http(s) or data: only. |
| `includeSourceContent` | `boolean` | No | `false` | — | **Upcoming release, not published yet.** locate: add the original lines around each place (2 before, 2 after) from the map's sourcesContent. |
| `runtime` | `string` | No | — | — | source: the chunk array's global name when the same module id exists in several runtimes (answer status 'ambiguous'). |
| `moduleId` | `string` | No | — | — | source: the module id from action='list' or 'search'. |
| `offset` | `integer` | No | `0` | 0–1000000 | list: first module to return (nextOffset of the previous page). graphql\_schema: first entry of the type list (typesNextOffset of the previous page). rest\_schema summary: first group (nextOffset). |
| `limit` | `integer` | No | `100` | 1–1000 | list: modules per page. graphql\_schema: types per page of the type list. rest\_schema summary: groups per page (default 20). |
| `days` | `integer` | No | `7` | 1–182 | **Upcoming release, not published yet.** rest\_schema: the period in days up to today; format='diff' compares it with the same number of days before it. locate with errorFamily: the days searched for the family (default 30). |
| `query` | `string` | No | — | 1–500 characters | search: the text or regex to find in module sources. api: keep only targets whose path, origin, action name or observed operation contains it. graphql\_schema: search the schema's type, field, argument, input field and enum value names and descriptions (name hits first). rest\_schema summary and diff: keep only groups whose method, origin or path contains it. Not the GraphQL text - that goes in document. |
| `match` | `string` | No | `"contains"` | `contains`, `regex` | search and graphql\_schema query: contains = substring, case-insensitive; regex = regular expression, case-sensitive, at most 200 characters. |
| `maxResults` | `integer` | No | `50` | 1–500 | search: stop after this many matches (at most 3 per module). api: most targets listed in endpoints and in observedOnly each. graphql\_schema query: at most this many schema hits. |
| `contextChars` | `integer` | No | `80` | 0–500 | search: characters of source shown before and after each match. |
| `charOffset` | `integer` | No | `0` | ≥ 0 | source: first character to return (nextCharOffset of the previous read). graphql\_schema format='sdl': first character of the SDL text. |
| `maxChars` | `integer` | No | `20000` | 100–200000 | source and graphql\_schema format='sdl': characters to return. graphql\_query: largest data answer returned as JSON; a larger one comes back as dataPreview with dataTruncated=true. |
| `operation` | `string` | No | — | — | graphql: keep only operations whose name contains this text (case-insensitive). graphql\_document without document: the page operation to print (exact name, or the one name containing it). graphql\_document / graphql\_validate / graphql\_query: the exact name of the operation to check or run when document holds several. |
| `endpoint` | `string` | No | — | — | **Upcoming release, not published yet.** graphql\_schema / graphql\_validate / graphql\_query: the GraphQL endpoint, an absolute http(s) URL or a path on the page's origin such as '/graphql'. Omitted: the one endpoint the page was seen calling (network\_observed), else the one its code names (source\_literal); several or none answer endpoint\_ambiguous / endpoint\_unknown with endpointCandidates. rest\_schema: an absolute http(s) address naming the site instead of the tab's page; for format='openapi' its origin is the server described. |
| `headers` | `object` | No | — | — | **Upcoming release, not published yet.** graphql\_schema / graphql\_validate / graphql\_query: extra request headers, e.g. {"authorization": "Bearer ..."} when the API wants a token the page keeps outside its cookies. The tab's cookies are always sent; cookie, host, origin and referer cannot be set. At most 20. Values are sent, never returned; the schema cache keys on their hash. |
| `typeName` | `string` | No | — | — | **Upcoming release, not published yet.** graphql\_schema: show this one type in full - fields with argument and return types, input fields, enum values, interfaces, members or implementations - and referencedBy, every place in the schema that uses it. Case-sensitive; an unknown name answers type\_not\_found with didYouMean. |
| `format` | `string` | No | `"summary"` | `summary`, `sdl`, `introspection`, `history`, `diff`, `observed`, `openapi` | **Upcoming release, not published yet.** graphql\_schema: summary = root operations, type counts, type list and pageCheck; sdl = the whole schema as SDL text (built-in scalars, introspection types and spec directives left out), paged with charOffset/maxChars; introspection = the stored introspection answer as {data:{\_\_schema}} JSON, written to Nova's Exports folder or savePath; history = the stored readings of this endpoint (no request); diff = what changed since the reading before (or snapshot), breaking/dangerous/safe; observed = the schema as far as the page's own traffic shows it, from query texts and answers the network tap kept (no request; works with introspection off; arm network\_read includeBodies first). rest\_schema: summary, openapi or diff (see the action). |
| `snapshot` | `string` | No | — | — | **Upcoming release, not published yet.** graphql\_schema format='diff': the stored reading to compare the current schema with, an id from format='history'. Omitted: the reading before the newest. |
| `savePath` | `string` | No | — | — | **Upcoming release, not published yet.** graphql\_schema format='sdl' \| 'introspection' \| 'diff', rest\_schema format='openapi' \| 'diff': write the whole view to this absolute file path instead of answering it (needs the user's 'Allow local files' setting). Files written there are never pruned by Nova. |
| `document` | `string` | No | — | ≤ 100000 characters | **Upcoming release, not published yet.** graphql\_document / graphql\_validate / graphql\_query: the GraphQL document text (operations and fragments). graphql\_query refuses a document that holds a mutation or subscription. |
| `variables` | `object` | No | — | — | **Upcoming release, not published yet.** graphql\_query: the variables of the operation, as a JSON object. |
| `refresh` | `boolean` | No | `false` | — | **Upcoming release, not published yet.** graphql\_schema / graphql\_validate: read the schema again instead of the copy Nova kept (15 min per tab, endpoint and headers). |
| `maxCandidates` | `integer` | No | `500` | 1–5000 | **Upcoming release, not published yet.** graphql / graphql\_document / graphql\_schema: how many GraphQL documents (operations and fragments, each) the page read collects. When coverage.candidatesCut is above 0, raise it. |
| `maxCandidateTotalChars` | `integer` | No | `2000000` | 10000–20000000 | **Upcoming release, not published yet.** graphql / graphql\_document / graphql\_schema: total characters of GraphQL text the page read collects. When coverage.candidatesCut is above 0, raise it. |
| `timeoutMs` | `integer` | No | `5000` | 500–20000 | Time budget inside the page; a read that runs out says timedOut. The default is 5000 for list/search/source/graphql and 15000 for api (where it also bounds reading the scripts), locate (reading scripts and loading maps; frames past it answer budget\_exhausted) and graphql\_schema/graphql\_validate/graphql\_query, where it also bounds each request. |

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

### Schema of the page's endpoint (upcoming release, not published yet)

```json
{
  "name": "nova.bundle_modules",
  "arguments": { "targetId": "tab-1", "action": "graphql_schema" }
}
```

```json
{
  "structuredContent": {
    "ok": true,
    "endpoint": "https://shop.example.com/graphql",
    "endpointFrom": "network_observed",
    "schema": { "from": "fetched", "introspectionVariant": "modern", "types": 214 },
    "rootTypes": { "query": "Query", "mutation": "Mutation", "subscription": null },
    "operations": {
      "query": ["cart(id: ID!): Cart", "viewer: User", "search(term: String!, first: Int = 20): SearchConnection!"],
      "mutation": ["addItem(cartId: ID!, item: ItemInput!): Cart"]
    },
    "typeCounts": { "ENUM": 31, "INPUT_OBJECT": 40, "INTERFACE": 6, "OBJECT": 120, "SCALAR": 12, "UNION": 5 },
    "customScalars": ["DateTime", "Money"],
    "pageCheck": {
      "operationsFound": 18,
      "operationsChecked": 15,
      "notCheckable": 3,
      "operationsWithErrors": 1,
      "withErrors": [
        {
          "type": "query",
          "name": "OldCart",
          "errors": 1,
          "issues": [
            { "severity": "error", "code": "unknown_field", "message": "Field 'itemz' does not exist on type 'Cart'.", "path": "query OldCart > cart > itemz", "didYouMean": ["items"] }
          ]
        }
      ],
      "rootFieldsUsedByPage": ["query.cart", "query.viewer", "mutation.addItem"]
    }
  }
}
```

### Running a query (upcoming release, not published yet)

```json
{
  "name": "nova.bundle_modules",
  "arguments": {
    "targetId": "tab-1",
    "action": "graphql_query",
    "document": "query Cart($id: ID!) { cart(id: $id) { id items { sku } } }",
    "variables": { "id": "c-1" }
  }
}
```

The answer carries `status` (`data`, `partial` or `errors`), `data`, `errors[]` with `message`, `code`, `path` and `locations`, and `request` with the HTTP status, timing and debugging response headers.

---

## 4. Related Tools

* [`nova.grep_resources`](../app-shell-and-ui/nova-grep-resources.md)
* [`nova.network_read`](nova-network-read.md)
* [`nova.network_replay`](../proxy-and-network/nova-network-replay.md)
* [`nova.page_state_search`](nova-page-state-search.md)
