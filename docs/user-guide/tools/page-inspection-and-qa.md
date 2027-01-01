# Page Inspection, Framework State & QA

> [!NOTE]
> Nova AI Workspace includes built-in inspection and quality-assurance tools for web applications. Agents and developers can inspect React, Vue, and Angular component state, search client memory, audit fingerprinting API usage, and measure Core Web Vitals, layout overflow, and WCAG accessibility directly from the live tab.

---

## 1. Framework Component & Store Inspection (`nova.inspect_component`)

When a page renders stale data or unexpected UI state, [`nova.inspect_component`](../../mcp-reference/tools/dom-and-reading/nova-inspect-component.md) maps a CSS selector directly to the component that rendered it and reads its internal state:

* **React:** Reads `props`, `state` (class state or `useState` / `useReducer` / `useSyncExternalStore` values), `hooks` with their kind, consumed `contexts`, `providers` above the element, and connected stores.
* **Vue 2 & Vue 3:** Reads `props` and setup/data `state` (with refs unwrapped), plus Pinia or Vuex stores. Production Vue 3 builds are supported.
* **Angular:** Reads inputs and fields via Angular's debug API (development builds only).
* **Svelte & Production Angular:** Keep no component reference on the page and are reported explicitly as `state_not_reachable`.
* **Connected Stores (`storeKind`):** Supports `redux` / `store` (`getState()`), `apollo` (`cache.extract(true)`), `tanstack-query`, `relay`, `pinia`, and `vuex` (`urql` is identified by name, as its cache lives in closures).
* **Read-Only & Redaction:** Reads stored values without invoking arbitrary page getters (`{ "$type": "getter" }`), and masks secret-looking keys (`token`, `password`, `secret`, `credential`, `api_key`, `cookie`, `authorization`) when `redact=true` (default).

---

## 2. Client State Search & Diffing

* **State Search ([`nova.page_state_search`](../../mcp-reference/tools/dom-and-reading/nova-page-state-search.md)):** Performs a breadth-first search by key or value across `globals`, recognized `stores`, `localStorage`, `sessionStorage`, and `embedded` server data (`RSC` flight data, Nuxt devalue, JSON and `ld+json` script blocks), reporting exact paths and search coverage.
* **State & Style Diffing ([`nova.page_state_diff`](../../mcp-reference/tools/dom-and-reading/nova-page-state-diff.md)):** Captures a `snapshot` and computes a `diff` across `stores`, `localStorage`, `sessionStorage`, `cookies` (attributes and `valueChanged` without exposing values), `indexedDB` metadata, and `globals` — or compares computed styles and layout (`selector`) across interactions, reloads, or tabs.

---

## 3. Fingerprinting & Browser API Evidence (`nova.browser_api_evidence`)

[`nova.browser_api_evidence`](../../mcp-reference/tools/app-shell-and-ui/nova-browser-api-evidence.md) inspects which browser APIs a page references or calls across nine categories (`webrtc`, `canvas`, `webgl`, `audio`, `hardware`, `screen`, `language`, `timezone`, `fonts`), keeping two kinds of proof strictly separate:

* **Static Evidence:** Passively scans already-loaded scripts and documents for API references without executing page code or making requests.
* **Observed Evidence:** Reports actual runtime calls captured by a finished session recording started with `permissionClasses: ["api_calls"]`.

---

## 4. Layout, Core Web Vitals & Accessibility QA

* **Core Web Vitals ([`nova.measure_web_vitals`](../../mcp-reference/tools/layout-and-qa/nova-measure-web-vitals.md)):** Measures LCP, simplified CLS, INP, and FCP (rated `good`, `needs-improvement`, or `poor`), plus TTFB over a configurable settlement window (`durationMs`).
* **Accessibility Audit ([`nova.audit_accessibility`](../../mcp-reference/tools/layout-and-qa/nova-audit-accessibility.md)):** Audits the live DOM for WCAG 2.2 AA text contrast (`< 4.5:1` normal, `< 3.0:1` large), interactive tap-target sizes (`minTargetSize`, default `24` px, `44` px for mobile/AAA), and missing `alt` attributes, form labels, or ARIA names.
* **Overflow & Layout Defects ([`nova.detect_overflow`](../../mcp-reference/tools/layout-and-qa/nova-detect-overflow.md)):** Detects `clipped-text`, horizontal `overflow`, `viewport-bleed`, and document-level `pageHorizontalScroll`.
* **Lightweight Page Info ([`nova.page_info`](../../mcp-reference/tools/dom-and-reading/nova-page-info.md)):** Returns canonical URL, title, `readyState`, viewport/scroll coordinates, and active focused element without DOM or vision overhead.

---

## 5. Summary Tool Matrix

| Tool | Focus | Primary Use Case |
| :--- | :--- | :--- |
| [`nova.inspect_component`](../../mcp-reference/tools/dom-and-reading/nova-inspect-component.md) | React, Vue, Angular & Stores | Inspect component props, state, hooks, contexts, and Redux/Apollo/TanStack/Pinia stores. |
| [`nova.page_state_search`](../../mcp-reference/tools/dom-and-reading/nova-page-state-search.md) | Client Memory & Embedded Data | Find keys or values in `globals`, stores, web storage, and `RSC`/Nuxt/JSON blocks. |
| [`nova.page_state_diff`](../../mcp-reference/tools/dom-and-reading/nova-page-state-diff.md) | State & Style Diffs | Compare client state or computed styles before and after an action. |
| [`nova.browser_api_evidence`](../../mcp-reference/tools/app-shell-and-ui/nova-browser-api-evidence.md) | Fingerprinting APIs | Separate static script references from observed runtime API calls. |
| [`nova.measure_web_vitals`](../../mcp-reference/tools/layout-and-qa/nova-measure-web-vitals.md) | Core Web Vitals | Measure and rate LCP, CLS, INP, FCP, and report TTFB. |
| [`nova.audit_accessibility`](../../mcp-reference/tools/layout-and-qa/nova-audit-accessibility.md) | WCAG Accessibility | Check text contrast, tap target sizes, and missing labels/alt text. |
| [`nova.detect_overflow`](../../mcp-reference/tools/layout-and-qa/nova-detect-overflow.md) | Layout QA | Find clipped text, horizontal overflow, and viewport bleed. |
| [`nova.page_info`](../../mcp-reference/tools/dom-and-reading/nova-page-info.md) | Page Metadata | Read URL, title, `readyState`, viewport geometry, and active element. |

---

## 6. Related Documentation

* **[Network Diagnostics & Probing](network-and-diagnostics.md)** — Live HTTP/GraphQL inspection, bundle API mapping, and traffic replay.
* **[Layout & Web Vitals Architecture](../../core-features/layout-and-web-vitals/README.md)** — Technical internals of Core Web Vitals, accessibility, and overflow checks.
* **[Element Inspection Architecture](../../core-features/dom-perception/element-inspection/README.md)** — Deep dive into DOM and component inspection.
* **[Tools Overview](README.md)** — Master hub for all built-in workspace tools.
