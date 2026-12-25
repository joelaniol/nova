# `nova.page_smoke_click`

> **Clicks every button of a page once and reports script errors, HTTP errors and buttons without effect.**

* **Core Feature Guide:** [Visual Evidence & Layout QA](../../../research/evidence-verification-mode-evm/README.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Upcoming in v1.0.0-alpha.23 - not in a published release yet.** The current setup does not have this tool.

`nova.page_smoke_click` is a smoke test for a page after a change. It clicks every visible button, tab, menu item, switch and checkbox once with real mouse clicks, including those in dialogs and menus that open on the way, and reports one outcome per element: `script_error`, `http_error`, `no_effect`, `not_clicked`, `write_blocked`, `navigated` or `ok`.

The tab must be protected with [`nova.tab_protect`](../proxy-and-network/nova-tab-protect.md) first, so that nothing is saved, bought or deleted; otherwise the tool refuses. The page is reloaded between states, so unsaved input in the tab is lost.

A long page takes several calls: `status: "running"` comes with a `runId` to continue with. Buttons in open shadow roots and in iframes of the same site are included; `frame` in a result names the iframe. Iframes of other sites are listed in `framesNotTested`: to test one of your own, open its address in its own tab. A button that starts a download counts as `ok`, and the download is stopped at its start.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `targetId` | `string` | No | `"active"` | — | Target ID from nova.tabs, or 'active'. The page that is open there is tested. |
| `runId` | `string` | No | — | — | Continue a run that answered status='running'. The other settings stay those of its first call; only budgetMs and listAll may be passed again. |
| `selector` | `string` | No | — | — | CSS selector for the elements to click instead of the built-in list (buttons, role=button/tab/menuitem/switch/checkbox/radio, input buttons, checkboxes, radios, summary, \[onclick\]). Use it to test one area, e.g. 'main button'. It is applied inside each iframe and shadow root separately. |
| `includeLinks` | `boolean` | No | `false` | — | Also click links (a\[href\]). Each one leaves the page and costs a reload. |
| `skipSelectors` | `array` of `string` | No | — | ≤ 50 items | Do not click elements that match one of these CSS selectors or lie inside such an element, also across an iframe or shadow root: \['iframe'\] leaves all iframes out. |
| `skipTexts` | `array` of `string` | No | — | ≤ 50 items | Do not click elements whose label contains one of these texts (case-insensitive), e.g. \['Log out', 'Abmelden'\]. |
| `maxClicks` | `integer` | No | `200` | 1–1000 | Stop after this many clicks over the whole run (status 'max\_clicks'). |
| `settleMs` | `integer` | No | `1500` | 300–10000 | How long to watch each click at most, in ms, for requests, errors and changes. Raise it for a slow server. |
| `budgetMs` | `integer` | No | `45000` | 5000–110000 | How long this one call may work, in ms, before it answers status='running'. |
| `listAll` | `boolean` | No | `false` | — | true lists every element, also the ones with outcome ok. Default lists only the others; counts always covers all. |

Capability bundle: `page_read_debug` (load it with `nova.tools_bundle(bundle='page_read_debug')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova_page_smoke_click",
  "arguments": {
    "targetId": "tab-1",
    "skipTexts": ["Log out"]
  }
}
```

### JSON-RPC Response
```json
{
  "structuredContent": {
    "ok": true,
    "status": "done",
    "targetId": "tab-1",
    "elements": 24,
    "clicks": 26,
    "remaining": 0,
    "framesTested": 1,
    "framesNotTested": [{ "selector": "#pay", "url": "https://pay.example/widget", "reason": "other_site" }],
    "counts": { "ok": 21, "no_effect": 1, "script_error": 1, "write_blocked": 1 },
    "results": [
      {
        "label": "Export",
        "selector": "#export",
        "outcome": "script_error",
        "detail": { "scriptErrors": ["TypeError: rows is undefined"] }
      }
    ],
    "resultsOmitted": 0
  }
}
```
