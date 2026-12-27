# `nova.fastlane_recipe`

> **Fastlane recipes: small JavaScript programs an agent writes once and keeps in Nova, for fastlanes to run without an agent.**

* **Area:** [Fastlanes](README.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Upcoming in v1.0.0-alpha.23 - not in a published release yet.** The current setup does not have this tool.

A recipe holds logic a fastlane condition cannot express: parse a price and compare it with a limit, look at the page before waking anyone, decide whether an event is worth the agent's time. It is real JavaScript with `async`/`await`, and it defines top-level functions: `onEvent(event, ctx)` returns `{verdict: 'wake' | 'quiet' | 'later' | 'drop', summary, fields}` (`later`: wakes nobody, the agent's next claim brings the event along), `run(input, ctx)` does a job, `onTrouble(trouble, ctx)` repairs a trouble. `ctx.call(toolName, args)` calls a Nova tool and returns its result, or throws an Error with `.code` that the script can catch; `ctx.log(...)` and `ctx.now()` complete it.

Agents look before they write: `list` shows the recipes of the agent's project, global ones and Nova's examples; `search` finds them by words of name and description; `get` reads one with its code. `save` keeps a new recipe or the next revision of one - a revision never changes afterwards, and `delete` only hides a recipe, its revisions stay readable. A recipe is seen only by sessions of the same repository unless it is saved with `visibility: 'global'`. Nova's examples are read-only; an agent copies one with `save` under its own name. Every recipe names the fastlanes that use it in `usedBy`: as what (`run`, `onEvent`, `onTrouble`), which revision each pins, and whether that fastlane revision is approved or still waits for the user. A new revision changes nothing for a fastlane until the user approves a fastlane revision that pins it.

`test` runs a draft (`code`) or a saved recipe against example `input`. Nothing reaches a page or a tool: each `ctx.call` is checked like a real one, recorded, and answered from `mocks`. The answer carries `status` (`completed`, `script_error`, `syntax_error`, `timeout`, `memory_limit`, `missing_entry`, `result_too_large`), the `result`, the `error` with its line, the `logs` and every call the script made.

Every run is bounded: a fresh engine without access to .NET, files or the shell, one deadline for the whole run (20 s by default, at most 60) that also ends a call the script waits for, 256 MB of allocations, 50 tool calls, 50 log lines, a result of at most 16 KB. A recipe can never change fastlanes, recipes, plugins, settings or permissions, and never starts local programs. A call the user did not approve for it, one outside its sites or one the user's site rules block stops the recipe and pauses its fastlane; the user gets a notification and only the user resumes it. Pausing, changing or deleting a fastlane stops a recipe that is running for it at once.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `action` | `string` | Yes | — | `list`, `search`, `get`, `diff`, `save`, `delete`, `test`, `prune`, `data_get`, `data_set`, `data_delete` | list: what this project sees plus Nova's examples and the categories there are. search: by query, category, domain and/or fastlaneId. get: one recipe with its code (recipeId, optional revision). diff: two revisions compared (recipeId, revision default the newest, fromRevision default the one before). save: create (name, description, category, code) or revise (recipeId plus what changes: code or edits, a new name or category). delete: hide (recipeId). test: run code or recipeId against input with mocks, or with fastlaneId against that fastlane's recorded events. prune: remove old revisions (recipeId with keepNewest or revisions). data\_get: the data lists this project sees, or one by name with its items and kept versions. data\_set: keep a data list (name, items; baseVersion) that every filter of the project reads with ctx.data(name) - no new recipe or fastlane revision, no approval. data\_delete: remove one (name). |
| `recipeId` | `string` | No | — | ≤ 64 characters | Id from list/search: 'rcp\_...' for an agent's recipe, 'example....' for one of Nova's examples (read-only). |
| `query` | `string` | No | — | ≤ 200 characters | search: words of the name, category, description or code, e.g. 'price below limit' or 'OWN\_PURCHASE'; any one word is a hit, more words rank higher, matchedIn says where; a word of the same meaning (message/Nachricht, purchase/Kauf) is a weaker hit, named in similarWords. Can be left out when category, domain or fastlaneId narrows the search. |
| `domain` | `string` | No | — | ≤ 253 characters | search: only recipes for this site, e.g. 'ebay.de': those that name it, or that a fastlane watching it uses. |
| `name` | `string` | No | — | ≤ 80 characters | save: short name in words that a person and other agents understand, e.g. 'Wake only below a price'; unique among the recipes this project sees. A name that reads like an id (rcp\_..., a hash, a random suffix) is refused. |
| `category` | `string` | No | — | ≤ 40 characters | save: the topic the recipe belongs to, e.g. 'Prices' or 'Messages'; required for a new recipe. Take one of list's categories when one fits (case does not matter); a new name creates it. With recipeId it moves the recipe. search: only recipes of this category. |
| `description` | `string` | No | — | ≤ 600 characters | save: what it does, for which event or site, which function it defines. |
| `code` | `string` | No | — | ≤ 65536 characters | save/test: JavaScript defining top-level functions: async function onEvent(event, ctx) returning {verdict: 'wake'\|'quiet'\|'later'\|'drop', summary, fields} (no tools; fields, an object up to 4 KB, goes on with the event as recipe.fields); run(input, ctx); onTrouble(trouble, ctx). In run/onTrouble ctx.call(toolName, args) returns the tool's result or throws an Error with .code; onTrouble also has ctx.submitCredentials({targetId, passwordSelector, submitSelector, usernameSelector}). |
| `visibility` | `string` | No | — | `project`, `global` | save, new recipe only: 'project' (default when Nova knows this session's project folder: seen only by sessions of that repository) or 'global' (seen in every project). |
| `note` | `string` | No | — | ≤ 300 characters | save: what changed in this revision. |
| `baseRevision` | `integer` | No | — | ≥ 1 | save: the revision your change starts from; refused with revision\_conflict when the recipe changed since. |
| `revision` | `integer` | No | — | ≥ 1 | get/test: an older revision instead of the newest. diff: the newer side (default the newest). |
| `fromRevision` | `integer` | No | — | ≥ 1 | diff: the older side (default the revision before 'revision'). |
| `edits` | `array` of `object` | No | — | ≤ 50 items | save with recipeId, instead of code: changes to the code of baseRevision (else the newest), applied in order. An oldText that matches nowhere or more than once saves nothing and names the edit. |
| `entry` | `string` | No | — | `onEvent`, `run`, `onTrouble` | test: which function runs (default onEvent). |
| `input` | `any` | No | — | — | test: the first argument of the function. For onEvent the event as the fastlane's source writes it, e.g. a page watcher's new\_items: {url, newItems, items: \[{key, item}\]} with item the picked fields as JSON text. |
| `mocks` | `object` | No | — | — | test, run/onTrouble only: a result per tool name, e.g. {"nova.read\_text": {"text": "..."}}. Each ctx.call of that tool gets the result; a list answers the calls in order, the last one repeats (wrap a list result: \[\[...\]\]). A call without a mock throws an Error with code 'not\_mocked'. |
| `timeoutSeconds` | `integer` | No | — | 1–60 | test: deadline of the whole run, default 20. |
| `fastlaneId` | `string` | No | — | ≤ 64 characters | test, onEvent only: run the saved recipe (recipeId, optional revision) against the events this fastlane's filter got in the last two days (at most 25), each with what was decided then; a fastlane whose filter saw none (or that has none yet) gives the events it triggered on. Takes no code, input or mocks. search: only the recipes this fastlane uses. |
| `sourceId` | `string` | No | — | ≤ 40 characters | test with fastlaneId: replay that fastlane's events as if they came from this source of a fastlane with sources - each event gets sourceId and sourceName (= sourceId), as Nova sets them. To check one filter for several sources against the events of the single fastlanes it replaces. |
| `keepNewest` | `integer` | No | — | ≥ 1 | prune: how many of the newest revisions stay; older ones go unless a fastlane runs or waits to run them. |
| `revisions` | `array` of `integer` | No | — | — | prune: the revision numbers to remove instead of keepNewest; protected ones stay and are listed in kept. |
| `items` | `array` | No | — | ≤ 1000 items | data\_set: the whole data list (texts or small objects, at most 1000 entries and 64 KB), e.g. the titles of your own purchases a filter should keep quiet; it replaces the content as a new version. 'name' is the list's name (letters, digits, '-', '\_', '.'). |
| `version` | `integer` | No | — | ≥ 1 | data\_get: an earlier kept version of the list (the last 20 stay). |
| `baseVersion` | `integer` | No | — | ≥ 0 | data\_set: the version you read (0 for a new list); refused with version\_conflict when the list changed since. |
| `data` | `object` | No | — | — | test, onEvent only: lists by name that stand in for the project's data lists in this test, e.g. {"eigene-kaeufe": \["Karte A"\]}; other names read the stored lists. |

The tool also accepts the optional `_meta` object for call metadata, such as `_meta.intent` (a short reason for the call).

Capability bundle: `fastlanes` (load it with `nova.tools_bundle(bundle='fastlanes')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova.fastlane_recipe",
  "arguments": {
    "action": "test",
    "code": "async function onEvent(event, ctx) { const price = parseFloat(event.item.price); return price < 50 ? { verdict: 'wake', summary: 'price ' + price } : { verdict: 'drop' }; }",
    "input": { "item": { "price": "42.00" } }
  }
}
```

---

## 4. Related Tools

* [`nova.fastlane_preview`](nova-fastlane-preview.md) - checks a fastlane contract before it is proposed.
* [`nova.fastlane_claim`](nova-fastlane-claim.md) - shows the events a fastlane delivers, the input a recipe's `onEvent` gets.
