# `nova.eval`

> **Evaluates an arbitrary JavaScript expression in the main page world or isolated world.**

* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

`nova.eval` executes custom JavaScript inside the target tab context, returning serialized return values. Supports both main world and isolated script execution.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `targetId` | `string` | No | `"active"` | — | Target ID from nova.tabs (sandbox or browser tab ID), or 'active' / 'activeBrowserTab'. |
| `expression` | `string` | No | — | — | JS to run; result is JSON-serialized. Several statements are fine and the last expression's value comes back. Top-level 'return' or 'await' work too: the code then runs as an async function body and must end with 'return \<value\>' (otherwise null and a missing-return warning). |
| `scriptPath` | `string` | No | — | — | Instead of expression: absolute path to a local .js file (UTF-8, at most 256 KB) whose code runs exactly like expression. Saves sending a long script on every call. Needs local file access on; there is no extra approval for the file, its code meets the same checks as the same code sent as expression. The result names scriptPath and scriptSha256 of the code that ran. To read a list of pages with one script, use nova.crawl\_verify (urls + customScript, targetId for a signed-in tab) instead of navigate + eval per page. Works in nova.run\_sequence and nova.run\_rows steps too: Nova reads every file when the call arrives, and the result lists them in scriptFiles; a run\_rows step may take the path from the row, {"$row": "script"}; a top-level eval step's trace entry carries its scriptSha256 too (resultFile.sha256 is the hash of the output, not of the script). |
| `scriptArgs` | `object` | No | — | — | Only with scriptPath: JSON values the script reads as \`args\` (frozen object, at most 16 KB), so one script file serves many calls; without it args is an empty object; in a nova.run\_rows step a value may be {"$row": "path"}. The result echoes them as scriptArgs. Not with worldMode='main' plus isolate=false. |
| `timeoutMs` | `integer` | No | `10000` | 1000–30000 | Max ms for the evaluation (default 10000 - set it when the script waits, e.g. with setTimeout or a slow fetch); keep a margin above any wait inside it. After a timeout the outcome is unknown - do not retry blindly. A run that used most of it carries warning eval\_near\_timeout. A script that itself needs longer: background=true with backgroundTimeoutMs. To wait minutes for a page event, do not repeat evals: set a flag from a hook with worldMode='main', then nova.wait\_for\_eval(expression='window.\<flag\>', timeoutMs up to 1800000) waits in one call and returns its value. |
| `isolate` | `boolean` | No | `true` | — | Main world only: wrap in a function scope. Ignored in the isolated world. |
| `functionBody` | `boolean` | No | — | — | A switch, not the code: the code always goes in expression (or scriptPath). true: treat expression as an async function body - then you must end with 'return', or the result is null (warning result\_undefined\_missing\_return). Omit otherwise. |
| `frameScope` | `string` | No | `"top"` | `top`, `active`, `allVisible` | Without frameId: 'top' (default), 'allVisible' = top plus same-origin child frames, 'active' = the focused iframe (worldMode='main' only; the isolated world runs it in top). Prefer frameId for one iframe. With worldMode='main' a child frame whose CSP forbids eval (no 'unsafe-eval') comes back as eval.frame\_csp\_blocks\_eval: repeat with worldMode='isolated', which that CSP does not bind. |
| `frameId` | `string` | No | — | — | Frame from nova.perceive(deep=true): frames\[\].frameId (same origin) or opaqueFrames\[\].frameId (other site; a script there can read and change the frame). Same-origin frameId needs worldMode='isolated'. Gone frame: eval.frame\_not\_found - get fresh ids. |
| `worldMode` | `string` | No | `"isolated"` | `isolated`, `main` | 'isolated' (default): CSP-safe DOM access, no page JS globals. 'main': page globals (window.monaco, app stores), may hit CSP. Worlds share the DOM but not JS state: a property you set in one world reads undefined in the other. If a global read comes back empty, the response says page\_global\_main\_world\_only - repeat with 'main'. |
| `includeShadow` | `boolean` | No | `false` | — | Main-world traversal only: also run in open shadow roots (variable \`root\`). |
| `redact` | `array` of `string` | No | — | ≤ 20 items | Property names whose values return as \[redacted\] (case-insensitive substring match on names). Masked in the page, never logged. Off unless set. Works only in worldMode='isolated' (default) or with isolate=true. |
| `stripInvisible` | `boolean` | No | `false` | — | **Upcoming release, not published yet.** true: take characters without a shape (variation selectors, zero-width spaces, direction marks) out of the result's strings; invisibleRemoved counts them. Some chats weave hundreds into their text. Without it, warning invisible\_characters says when there are many. |
| `maxChars` | `integer` | No | `50000` | 1000–5000000 | Max characters of the returned result (default 50000; lower under context pressure). A longer result comes back shortened but still valid JSON (long strings, arrays and objects cut evenly, each cut marked) and flagged truncated; resultTruncation says how. |
| `resultDelivery` | `string` | No | `"inline"` | `inline`, `file` | 'inline' (default): result in the response, shortened to fit maxChars. 'file': whole result to a file; response has only resultFile (path, bytes, sha256, preview), result=null. Use for large data. The file lands in Nova's Exports folder unless savePath names one. |
| `savePath` | `string` | No | — | — | Optional absolute file path for the result (e.g. C:\\Users\\me\\project\\capture.json), instead of copying it out of Nova's Exports folder yourself. Implies resultDelivery='file'; not with resultDelivery='inline'. Requires the user's 'Allow local files' setting (else -32035, checked before the script runs); an existing file is overwritten. If the write fails after the script ran, the result goes to the Exports folder and warning save\_path\_write\_failed says why. |
| `outputDetail` | `string` | No | `"compact"` | `full`, `compact` | 'compact' (default) leaves out echoes of your own arguments and 'chars'; result, truncated and all warnings stay. 'full' adds them. A compact answer carries outputDetail='compact': a missing field was not sent, not absent. |
| `background` | `boolean` | No | `false` | — | *Since 1.0.0-alpha.23.* true: run the script in the background for up to backgroundTimeoutMs and answer at once with status 'running' and a watchId; the tab stays free for other calls meanwhile. nova.wait\_continue(watchId, timeoutMs) returns this tool's own answer (result, warnings, resultFile) once the script is done - read it at least every 15 min. Top document only (not with frameScope, frameId or includeShadow); timeoutMs does not apply. The script is sent once: do not repeat the call. A navigation ends it with status 'error'; nova.wait\_cancel drops the watch but cannot stop a script already running in the page. |
| `backgroundTimeoutMs` | `integer` | No | `600000` | 1000–1800000 | *Since 1.0.0-alpha.23.* Only with background=true: the longest the script may run, in ms (default 600000 = 10 min, at most 1800000 = 30 min). Past it the answer is status 'error' and the outcome is unknown. |
| `ensureFrames` | `boolean` | No | `false` | — | *Since 1.0.0-alpha.23.* true: before the script runs, check that the tab draws animation frames and try to restart them. frames in the answer is 'running', 'stopped' or 'unknown'. Use it when the script or the page relies on requestAnimationFrame, ResizeObserver or transitions: a tab can report visible and focused and still draw nothing (window covered or minimized), and everything the page updates per frame then stays old. Without it Nova checks by itself after a script that measures, and warns with frames\_not\_running. |
| `ensureFocus` | `boolean` | No | `false` | — | *Since 1.0.0-alpha.23.* true: lend the page focus for this call, and take it back afterwards. A tab in the background has none: element.focus() moves document.activeElement there, but :focus and :focus-visible do not match and focus events do not fire, so a focus ring reads as absent. focus in the answer is 'page' (it had focus), 'emulated' (lent), 'missing' or 'unknown'. Without it a script that calls focus() in such a tab gets warning page\_not\_focused. Not with background=true. |
| `allowUntrustedActions` | `boolean` | No | `false` | — | On a site with an account rule (nova.account\_rule) whose page runs bot detection (Akamai, DataDome, ...), a script that clicks, sets values, submits or navigates is refused before it runs (antibot.untrusted\_action\_refused): the page sees such events as synthetic and may flag the account. Use nova.click\_selector / nova.type\_selector / nova.select\_option there. true runs the script anyway - only when you deliberately act by script on that page. Reading scripts and other sites are never refused. |

Capability bundles: `browser_automation`, `visual_evidence`.
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova.eval",
  "arguments": {
    "targetId": "tab-1",
    "expression": "document.querySelectorAll(\".card\").length",
    "worldMode": "main"
  }
}
```

### JSON-RPC Response
```json
{
  "content": [
    {
      "type": "text",
      "text": "Evaluated expression: returned 12."
    }
  ],
  "structuredContent": {
    "ok": true,
    "targetId": "tab-1",
    "result": 12
  }
}
```

---

## 4. Operational Best Practices

* **Prefer Native Extractors:** Use `nova.dom_extract` or `nova.read_text_structured` whenever possible for lower token footprint.
* **World Mode:** Use `worldMode: "main"` when interacting with page globals or window objects.

---

## 5. Related Tools

* [`nova.wait_for_eval`](nova-wait-for-eval.md)
* [`nova.dom_extract`](nova-dom-extract.md)
