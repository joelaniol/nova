# `nova.tab_new`

Creates a new browser tab with optional immediate navigation, private (incognito) browsing isolation, and automatic lease claiming.

---

## 1. Overview

`nova.tab_new` instantiates a fresh browser tab inside Nova AI Workspace. It supports opening URLs immediately, selecting the host sandbox, spawning ephemeral private sessions that leave zero disk footprints, and claiming the tab in a single atomic operation.

* **Target Scope:** Creates a new target and returns its `targetId`.
* **Atomicity:** Combines creation, sandbox routing, navigation, and claiming into one call.

---

## 2. Key Capabilities & Features

### A. Ephemeral Private Tabs (`private: true`)
When researching paywalled sites, public landing pages, or testing unauthenticated flows:
* Passing `private: true` opens an in-memory incognito tab with a completely empty cookie jar.
* All cookies, cache, and session tokens are permanently discarded the moment the tab is closed.
* **Never log out of existing tabs:** Destroying the user's live session to inspect a logged-out view is forbidden; use `private: true` instead.

### B. Sandbox Placement (`sandbox`)
Specify which sandbox profile the tab should run in (e.g. `sandbox: "B"`).
* If omitted, the new tab inherits the currently active sandbox context.
* Cookies and storage are partitioned according to the designated sandbox.

### C. Atomic Claiming (`claim: true`)
By passing `claim: true`, Nova assigns the new tab's write lease directly to your `agentId` upon creation, eliminating race conditions with other agents.

---

## 3. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `url` | `string` | No | — | — | Optional absolute initial URL. Empty/omitted =\> New Tab page. Browser targets support allowed schemes such as https:// and trusted local file:// review pages. |
| `activate` | `boolean` | No | `true` | — | If true (default), switch to the new tab immediately. |
| `viewport` | `object` | No | — | — | **Upcoming release, not published yet.** Give the tab this viewport from the start, e.g. {width: 390, height: 844, mobile: true} for a phone layout; saves a nova.emulation\_set\_device\_metrics call. It is set while the page starts to load, so waits and the screenshot of this call already show it. Viewport only: touch and user agent stay (nova.emulation\_use\_device sets all). structuredContent.viewport says whether it was applied. A script that measures the window in the page's very first moment may still see the old size: then open the tab without url, set the metrics and navigate. |
| `viewport.width` | `integer` | Yes | — | 100–10000 | **Upcoming release, not published yet.** Width in CSS pixels. |
| `viewport.height` | `integer` | Yes | — | 100–10000 | **Upcoming release, not published yet.** Height in CSS pixels. |
| `viewport.deviceScaleFactor` | `number` | No | `1` | — | **Upcoming release, not published yet.** Device pixel ratio. |
| `viewport.mobile` | `boolean` | No | `false` | — | **Upcoming release, not published yet.** Lay the page out like a mobile browser (viewport meta tag). |
| `timezone` | `string` | No | — | — | **Upcoming release, not published yet.** IANA time zone the tab has before its first page loads, e.g. 'America/New\_York'; saves nova.emulation\_set\_locale and a reload. structuredContent.timezone says whether it was applied. Not with openerTargetId. For a different date use nova.emulation\_set\_clock. |
| `waitForLoad` | `boolean` | No | `false` | — | If true and url is provided, wait for page load before returning. |
| `waitForLoadTimeoutMs` | `integer` | No | `10000` | 0–30000 | Max ms to wait for load (0-30000; outside is refused). Passing it implies waitForLoad=true. Default 10000 fits typical static pages; SPA-heavy domains (LinkedIn, X, Reddit, large dashboards) often need 15000-20000 — bump explicitly on retry after navigation.wait\_for\_load\_timeout if structuredContent.pageUrl matches the request (URL committed, DOM still settling). |
| `waitUntil` | `string` | No | `"load"` | `load`, `domcontentloaded` | What the load wait waits for: 'load' (readyState 'complete', default) or 'domcontentloaded' (readyState 'interactive': the DOM is parsed and usable, late resources such as a tracker or images may still load). For a page that never reaches 'complete'. Passing it implies waitForLoad=true. |
| `waitForSettlement` | `boolean` | No | `false` | — | If true, wait for SPA DOM settlement after readyState=complete. Implies waitForLoad=true. |
| `settlementTimeoutMs` | `integer` | No | `5000` | 1000–15000 | Max ms to wait for settlement (1000-15000; outside is refused). Passing it implies waitForSettlement=true. An unsettled result carries settlement.diagnosis when waiting again will not help. |
| `includeScreenshot` | `boolean` | No | `false` | — | If true and load completes, include a screenshot in the response. Screenshot delivery is an optional sidecar: if capture fails, this result stays authoritative and structuredContent.screenshotStatus/screenshotReasonCode/screenshotRetryable/screenshotError describe the capture-only failure - do not repeat the action to get the image. |
| `screenshotMaxWidth` | `integer` | No | — | — | Max screenshot width px. Above 512 (or screenshotMaxHeight above 320) the screenshot comes inline at that size instead of as a 512 px preview plus resource link. |
| `screenshotMaxHeight` | `integer` | No | — | — | Max screenshot height in pixels. |
| `screenshotFormat` | `string` | No | `"png"` | `png`, `jpeg`, `auto` | Screenshot format. Use 'auto' to fall back to the tool-intent default. |
| `screenshotQuality` | `integer` | No | `80` | 1–100 | JPEG quality (1-100). Only used when screenshotFormat is 'jpeg'. |
| `outputDetail` | `string` | No | `"compact"` | `full`, `compact`, `minimal` | Response verbosity. 'compact' (default) leaves out the advisory blocks you did not ask for (pks/pksMeta unless pksInclude is 'summary' or 'full' or auto delivered them on your first visit to the domain, discoverySignals, routingHint, taskDiscoveryWarning, byte accounting, coordinateMeta, empty fields) and keeps everything you did - state, screenshot, settlement. 'full' adds those blocks back. 'minimal' is the lean envelope: core contract (ok/status/reasonCode/stage/retryable), the navigation proof (url/requestedUrl/loadCompleted/navigationFailed/webErrorStatus/settlement), target and page info, claim/private state, screenshot sidecar status, and the never-suppressible safety warnings. No setting can hide a warning. A reduced answer carries outputDetail='compact' (or 'minimal'): a field missing there was not sent, it is not absent - repeat with outputDetail='full' to see it. |
| `pksInclude` | `string` | No | `"auto"` | `auto`, `off`, `summary`, `full` | PKS payload detail level in structuredContent.pks. Default is server setting (initial: auto). |
| `sandbox` | `string` | No | — | — | Open the tab inside this sandbox (its letter id, e.g. 'A'), so it shares that sandbox's cookies and session — the way a link that opens a new window behaves inside a sandbox. Use it to continue a flow that belongs to a logged-in sandbox (verification, sign-in, checkout, account settings) instead of landing in the shared browser-tab profile where that session does not exist. Omit for an ordinary browser tab. Mutually exclusive with private. The tab reports isSandboxTab=true and its sandboxId in nova.tabs. |
| `ephemeralSandbox` | `boolean` | No | `false` | — | Open the tab in a fresh throwaway sandbox Nova creates for it: logged out with empty storage like a private tab, but an ordinary profile, so nova.session\_record\_start and history work there. Nova deletes the sandbox and its data when its last tab closes (also nova.tab\_close and the idle-tab cleanup), or at the next start if Nova ended first. Its tabs are not restored after a restart. structuredContent.ephemeralSandboxId names it; pages it opens as pop-ups stay in it. Mutually exclusive with private, sandbox and openerTargetId. |
| `openerTargetId` | `string` | No | — | — | Open the url as a pop-up of this tab or sandbox (its targetId): the new tab continues the opener's sandbox session, its private session and its emulated device, exactly like a link that opens a new window there. Use it to open a pop-up Nova's pop-up blocker stopped: action and read results of the opener carry structuredContent.popupBlocked with the url and a ready nextAction. Requires url. Mutually exclusive with sandbox and private, which the opener decides. |
| `private` | `boolean` | No | `false` | — | Open an ephemeral private (incognito) tab: starts logged out with an empty cookie jar, and keeps nothing after the tab closes — no browsing history, no download history, no saved password prompt, no new page-knowledge or notes. Reading existing knowledge still works. All private tabs share one session by default, like a single incognito window; pass isolate=true for a separate one. Local diagnostic logs still record tool calls. |
| `isolate` | `boolean` | No | `false` | — | Only valid with private=true (otherwise -32602). Gives this tab its own private session instead of the shared one, so two agents can hold two independent logged-out contexts at the same time. The session and its data are discarded when the last tab using it closes. |
| `settlementReadiness` | `object` | No | — | — | Optional app-specific postcondition for delayed SPA hydration, as in nova.navigate. Implies waitForSettlement=true (and so waitForLoad=true). settled=true is withheld until selector reaches minMatches continuously for stableForMs and the page is network-idle. A timeout or invalid selector returns a non-success status with an explicit reasonCode; the tab exists either way. |
| `settlementReadiness.selector` | `string` | Yes | — | 1–2048 characters | CSS selector for the expected ready surface in the top document. |
| `settlementReadiness.minMatches` | `integer` | No | `1` | 1–10000 | Minimum matching elements required for readiness. |
| `settlementReadiness.stableForMs` | `integer` | No | `750` | 0–5000 | Milliseconds the required match count must remain satisfied before readiness is accepted. |
| `settlementReadiness.notSelector` | `string` | No | — | 1–2048 characters | Optional CSS selector of what must be gone first (a spinner or skeleton, e.g. '.spinner, .skeleton'): readiness waits while it matches a visible element. A hidden element does not count. |
| `settlementReadiness.textContains` | `string` | No | — | 1–2048 characters | Optional text a selector match must contain (case-insensitive) to count, for a container that exists while it still says 'Loading'. |
| `claim` | `object` | No | — | — | Optional auto-claim. When present, the server claims the new tab immediately after creation (equivalent to a separate nova.tab\_claim call). Result appears in structuredContent.claim with tri-state: claimed/failed/unknown. Success responses stay canonical on leaseMs/leaseRemainingMs and also mirror ttlMs/ttlRemainingMs for round-trip claim helpers. Claim failure is non-fatal — the tab is still created. |
| `claim.agentId` | `string` | No | `"default"` | — | Agent identifier for the claim. Optional — if omitted, nova.tab\_new reuses the top-level agentId when present and otherwise falls back to 'default'. Recommended: pass explicitly for non-default ownership. |
| `claim.ttlMs` | `integer` | No | `120000` | 5000–1800000 | Lease duration in ms. Defaults to 120s. Must be between 5s and 30min; out-of-range values fail with -32602 before the tab is created. |
| `claim.debugLabel` | `string` | No | — | — | A readable name for this tab, e.g. 'checkout' or 'old-account'. While the claim lives, every tool takes it as targetId, so parallel tabs need no hex ids. A label several tabs carry is refused with both ids. |
| `claim.tabName` | `string` | No | — | — | **Upcoming release, not published yet.** A fixed name for the new tab, e.g. 'vinted': it works as targetId and stays after Nova restarts, updates and when the claim ends (see nova.tab\_claim tabName). A name already in use opens no tab. |

**`_meta.intent` is required for certain arguments.** Passing a short reason in `_meta.intent` is always safe; a rejected call names the argument that made it required.

Capability bundle: `browser_automation` (load it with `nova.tools_bundle(bundle='browser_automation')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 4. Example Calls

### Creating an Ephemeral Private Tab for Scraping
```json
{
  "name": "nova.tab_new",
  "arguments": {
    "url": "https://example.com/pricing",
    "private": true,
    "claim": {},
    "waitForLoad": true
  }
}
```

`claim` is an object, not a boolean — pass `{}` to auto-claim with default settings, or `{"agentId": "...", "ttlMs": ...}` to be explicit.

### Sample Response (abbreviated)
```json
{
  "structuredContent": {
    "ok": true,
    "status": "ok",
    "targetId": "tab-5",
    "tabId": "tab-5",
    "isPrivate": true,
    "privateSessionId": "default",
    "activated": true,
    "created": true,
    "url": "https://example.com/pricing",
    "pageUrl": "https://example.com/pricing",
    "claim": {
      "requested": true,
      "state": "claimed",
      "resolvedAgentId": "research-agent-1",
      "leaseMs": 120000,
      "leaseRemainingMs": 120000
    }
  }
}
```
The full payload also carries navigation, settlement, PKS and screenshot-sidecar fields; this is a trimmed excerpt.

---

## 5. Best Practices & Common Traps

* **One Call Instead of Two:** Always pass `url` directly to `nova.tab_new` instead of calling `tab_new` followed by `navigate`.
* **Close Private Tabs Promptly:** Since private tabs live in memory, close them via `nova.tab_close` as soon as your extraction or audit is complete to release system memory.

---

## Related Tools

* [`nova.tab_close`](nova-tab-close.md) — Close a tab.
* [`nova.tab_claim`](nova-tab-claim.md) — Manage tab leases.
* [`nova.navigate`](nova-navigate.md) — Navigate an existing tab.
* [Core Feature: Multi-Sandbox Isolation](../../../core-features/sandbox-isolation/README.md)
