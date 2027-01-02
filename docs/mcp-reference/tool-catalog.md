# Nova MCP Tool Catalog

Every tool exposed by **Nova AI Workspace**, grouped by operational domain. Click a tool name for its own page with the full parameter table (types, defaults, allowed values).

**Reading the Parameters column:** a plain name is required; a name ending in `?` is optional and can be left out (for example `url` must be given, `targetId?` may be omitted). Every tool also accepts the optional `_meta` object, which is not listed here.

**Sections**

<!-- generated:catalog-toc (from the section headings below; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
- [1. Browser Navigation & Tab Strip](#1-browser-navigation--tab-strip) (22)
- [2. DOM Perception & Content Extraction](#2-dom-perception--content-extraction) (27)
- [3. Layout Quality & Measuring QA](#3-layout-quality--measuring-qa) (8)
- [4. Input & Interaction](#4-input--interaction) (21)
- [5. Guarded Actions & Blocker Clearance](#5-guarded-actions--blocker-clearance) (8)
- [6. Visual Evidence & Screenshots](#6-visual-evidence--screenshots) (18)
- [7. Local Files, Documents & Archives](#7-local-files-documents--archives) (35)
- [8. Knowledge & Phenomenological Store (PKS)](#8-knowledge--phenomenological-store-pks) (21)
- [9. Credentials & Secure Vault](#9-credentials--secure-vault) (15)
- [10. Terminal Workspaces & Headless CLI](#10-terminal-workspaces--headless-cli) (12)
- [11. Downloads Management & Queue Control](#11-downloads-management--queue-control) (18)
- [12. Desktop Notifications & Alerts](#12-desktop-notifications--alerts) (11)
- [13. Device Emulation & Responsive Testing](#13-device-emulation--responsive-testing) (12)
- [14. External MCP Servers & Site-Provided Automation](#14-external-mcp-servers--site-provided-automation) (14)
- [15. Proxy Routing & Network Interception](#15-proxy-routing--network-interception) (30)
- [16. Site Crawler & URL Discovery Index](#16-site-crawler--url-discovery-index) (13)
- [17. Session Tracing & DOM Event Recording](#17-session-tracing--dom-event-recording) (14)
- [18. Connectors, Mail & File Transfer](#18-connectors-mail--file-transfer) (64)
- [19. Media Intelligence & Whisper Speech-to-Text](#19-media-intelligence--whisper-speech-to-text) (25)
- [20. Site Data, Fingerprinting & Sandboxes](#20-site-data-fingerprinting--sandboxes) (22)
- [21. Episodic Task Memory & Guidance](#21-episodic-task-memory--guidance) (37)
- [22. App Shell, Dialogs & DevTools](#22-app-shell-dialogs--devtools) (69)
- [23. Agent-Authored Plugins](#23-agent-authored-plugins) (22)
- [24. Fastlanes: Events, Conditions & Actions](#24-fastlanes-events-conditions--actions) (17)
<!-- /generated:catalog-toc -->

---

## 1. Browser Navigation & Tab Strip

Manage the browser lifecycle, open tabs, switch profiles, and claim exclusive access leases.

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| **[`nova.tabs`](tools/browser-automation/nova-tabs.md)** | `activeOnly?`, `kind?`, `domain?`, `claimedBy?`, `mine?`, `agentId?`, `targetIds?`, `outputDetail?` | Lists all open tabs, WebViews, and sandbox surfaces across the workspace with filtering, claim status, and ownership details. |
| **[`nova.tab_new`](tools/browser-automation/nova-tab-new.md)** | `url?`, `activate?`, `viewport?`, `timezone?`, `waitForLoad?`, `waitForLoadTimeoutMs?`, `waitUntil?`, `waitForSettlement?`, `settlementTimeoutMs?`, `includeScreenshot?`, `screenshotMaxWidth?`, `screenshotMaxHeight?`, `screenshotFormat?`, `screenshotQuality?`, `outputDetail?`, `pksInclude?`, `sandbox?`, `ephemeralSandbox?`, `openerTargetId?`, `private?`, `isolate?`, `settlementReadiness?`, `claim?` | Creates a new browser tab with optional immediate navigation, private (incognito) browsing isolation, and automatic lease claiming. |
| **[`nova.tab_close`](tools/browser-automation/nova-tab-close.md)** | `targetId?` | Closes an open browser tab or background WebView, releasing its system resources and associated leases. |
| **[`nova.set_active_tab`](tools/browser-automation/nova-set-active-tab.md)** | `targetId` | Switches the active visual presentation and input focus in the Nova application shell to the specified sandbox surface or browser tab. |
| **[`nova.tab_claim`](tools/browser-automation/nova-tab-claim.md)** | `targetId`, `agentId?`, `agentRole?`, `ttlMs?`, `debugLabel?`, `tabName?`, `reclaimReason?` | Claims exclusive write ownership (lease) over a specified browser tab to prevent multi-agent collisions and race conditions. |
| **[`nova.tab_release`](tools/browser-automation/nova-tab-release.md)** | `targetId`, `agentId?`, `finalizationToken?`, `finalizeDecision?`, `finalizeReasonCode?`, `finalizeReasonText?`, `finalizeStats?`, `coverageExhausted?`, `coverageExhaustedReason?`, `finalizeOutboxJobType?`, `finalizeOutboxPayload?`, `outputDetail?` | Releases an active exclusive lease on a browser tab, optionally logging finalization decisions, task outcomes, or coverage status. |
| **[`nova.tab_cleanup_orphans`](tools/browser-automation/nova-tab-cleanup-orphans.md)** | `dryRun?`, `graceMinutes?`, `agentId?` | Scans for and safely closes abandoned MCP-created tabs whose lease has expired, preserving user-opened tabs and preventing memory leaks in autonomous multi-agent environments. |
| **[`nova.navigate`](tools/browser-automation/nova-navigate.md)** | `url`, `targetId?`, `waitForLoad?`, `waitForLoadTimeoutMs?`, `waitUntil?`, `waitForSettlement?`, `settlementTimeoutMs?`, `settlementReadiness?`, `includeScreenshot?`, `screenshotMaxWidth?`, `screenshotMaxHeight?`, `screenshotFormat?`, `screenshotQuality?`, `outputDetail?`, `pksInclude?`, `onUnsavedInput?`, `force?`, `confirmSessionDestruction?`, `forceAuthProbe?` | Navigates an existing browser tab to a specified absolute URL with optional load synchronization, SPA settlement, and screenshot delivery. |
| **[`nova.route`](tools/browser-automation/nova-route.md)** | `targetId?`, `url?`, `selector?`, `waitForRoute?`, `waitForRouteTimeoutMs?`, `includeScreenshot?`, `screenshotMaxWidth?`, `screenshotMaxHeight?`, `screenshotFormat?`, `screenshotQuality?`, `pksInclude?`, `agentId?` | Performs Single Page Application (SPA) client-side routing within the same document, preserving in-memory JavaScript frameworks, Vue/React component states, and ephemeral authentication tokens. |
| **[`nova.back`](tools/browser-automation/nova-back.md)** | `targetId?`, `force?`, `waitForLoad?`, `waitForLoadTimeoutMs?`, `waitUntil?`, `waitForSettlement?`, `settlementTimeoutMs?`, `settlementReadiness?`, `includeScreenshot?`, `screenshotMaxWidth?`, `screenshotMaxHeight?`, `screenshotFormat?`, `screenshotQuality?`, `outputDetail?` | Navigates backward in browser history, with optional load/settlement waiting and a screenshot sidecar. |
| **[`nova.forward`](tools/browser-automation/nova-forward.md)** | `targetId?`, `force?`, `waitForLoad?`, `waitForLoadTimeoutMs?`, `waitUntil?`, `waitForSettlement?`, `settlementTimeoutMs?`, `settlementReadiness?`, `includeScreenshot?`, `screenshotMaxWidth?`, `screenshotMaxHeight?`, `screenshotFormat?`, `screenshotQuality?`, `outputDetail?` | Navigates forward in browser history, with optional load/settlement waiting and a screenshot sidecar. |
| **[`nova.reload`](tools/browser-automation/nova-reload.md)** | `targetId?`, `hard?`, `force?`, `confirmSessionDestruction?`, `waitForLoad?`, `waitForLoadTimeoutMs?`, `waitUntil?`, `waitForSettlement?`, `settlementTimeoutMs?`, `settlementReadiness?`, `includeScreenshot?`, `screenshotMaxWidth?`, `screenshotMaxHeight?`, `screenshotFormat?`, `screenshotQuality?`, `outputDetail?`, `onUnsavedInput?`, `recoverRenderer?`, `agentId?` | Reloads the active tab with configurable cache bypassing, SPA settlement verification, session-destruction protection, and stuck-renderer recovery. |
| **[`nova.wait_for_selector`](tools/browser-automation/nova-wait-for-selector.md)** | `targetId?`, `selector?`, `selectors?`, `texts?`, `visible?`, `timeoutMs?`, `resumable?`, `armOnly?`, `pollMs?`, `absent?`, `stableMs?`, `requireChange?`, `includeText?`, `maxTextChars?`, `frameId?`, `scrollIntoView?`, `autoDismissBlockers?`, `autoDismissMode?`, `includeScreenshot?`, `screenshotMaxWidth?`, `screenshotMaxHeight?`, `screenshotFormat?`, `screenshotQuality?`, `screenshotResponseMode?`, `outputDetail?` | Waits for a DOM element matching a CSS selector to appear, become visible, or disappear, returning its exact bounding rectangle and settlement state. |
| **[`nova.auto_reload_get`](tools/browser-automation/nova-auto-reload-get.md)** | `targetId`, `agentId?` | Reads the native auto-reload configuration and countdown timer for the target tab. |
| **[`nova.auto_reload_set`](tools/browser-automation/nova-auto-reload-set.md)** | `targetId`, `mode`, `expectedRevision`, `clientRequestId`, `intervalSeconds?`, `agentId?` | Configures native periodic reloading for a tab with a specified interval in seconds. |
| **[`nova.history_get`](tools/browser-automation/nova-history-get.md)** | `targetId?` | Retrieves session navigation history entries, active index, and title metadata for a tab. |
| **[`nova.history_go`](tools/browser-automation/nova-history-go.md)** | `targetId?`, `entryId?`, `offset?`, `force?`, `confirmSessionDestruction?`, `waitForLoad?`, `waitForLoadTimeoutMs?`, `waitUntil?`, `waitForSettlement?`, `settlementTimeoutMs?`, `settlementReadiness?`, `includeScreenshot?`, `screenshotMaxWidth?`, `screenshotMaxHeight?`, `screenshotFormat?`, `screenshotQuality?`, `outputDetail?` | Navigates forward or backward in tab history by a relative delta offset. |
| **[`nova.tab_move`](tools/browser-automation/nova-tab-move.md)** | `targetId`, `targetTabId`, `insertAfter?`, `agentId?` | Moves a tab next to another tab in the same sandbox's tab strip. |
| **[`nova.tab_pin`](tools/browser-automation/nova-tab-pin.md)** | `targetId`, `pinned`, `agentId?` | Pins or unpins a tab in the browser tab bar to prevent accidental closure. |
| **[`nova.tab_snapshot`](tools/browser-automation/nova-tab-snapshot.md)** | `targetIds`, `includeText?`, `maxCharsPerTab?`, `includeOkFacts?` | Reads URL, title, load state and optional text from up to 8 tabs in one call. |
| **[`nova.tab_transfer`](tools/browser-automation/nova-tab-transfer.md)** | `sourceTargetId`, `destTargetId`, `sourceSelector`, `destSelector`, `transform?`, `maxChars?`, `agentId?` | Copies text from an element in one tab into an input field in another tab. |
| **[`nova.wait_for_modal`](tools/browser-automation/nova-wait-for-modal.md)** | `targetId?`, `timeoutMs?`, `resumable?`, `pollMs?`, `maxResults?`, `visibleOnly?`, `deep?`, `includeScreenshot?`, `screenshotMaxWidth?`, `screenshotMaxHeight?`, `screenshotFormat?`, `screenshotQuality?`, `screenshotResponseMode?` | Waits until a modal dialog or overlay appears in the document and returns it. |

---

## 2. DOM Perception & Content Extraction

Token-efficient data extraction without requesting raw HTML blobs or full-screen captures.

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| **[`nova.read_text_structured`](tools/dom-and-reading/nova-read-text-structured.md)** | `targetId?`, `selector?`, `maxCharsPerRegion?`, `mode?`, `messageSelector?`, `textSelector?`, `authorSelector?`, `timestampSelector?`, `roleAttribute?`, `maxMessages?`, `maxChars?`, `replyWatchId?`, `waitForNew?` *(upcoming, not published yet)*, `afterIndex?` *(upcoming, not published yet)*, `quietMs?` *(upcoming, not published yet)*, `waitMs?`, `messageIndex?`, `textOffset?` | Extracts visible page text organized by semantic HTML landmark regions (`header`, `nav`, `main`, `aside`, `footer`, and `modals`), eliminating monolithic text dumps and saving LLM context tokens. |
| **[`nova.read_dom`](tools/dom-and-reading/nova-read-dom.md)** | `targetId?`, `maxChars?` | Reads a sanitized snapshot of the document's outer HTML from a tab, bounded by a configurable character cap and mirrored in structured content. |
| **[`nova.dom_extract`](tools/dom-and-reading/nova-dom-extract.md)** | `selector`, `targetId?`, `properties?`, `fields?`, `offset?`, `maxItems?`, `maxChars?` | Extracts a bounded set of fixed, strongly-typed DOM properties and bounding geometry for all elements matching a CSS selector, without executing arbitrary JavaScript. |
| **[`nova.inspect_component`](tools/dom-and-reading/nova-inspect-component.md)** | `selector`, `targetId?`, `componentName?`, `level?`, `include?`, `storeKind?`, `paths?`, `depth?`, `maxEntries?`, `offset?`, `maxItems?`, `maxChars?`, `redact?` | Reads the framework component that rendered an element - React props, state, hooks and context, Vue props and state, Angular inputs in development builds - plus the store the component reads from. |
| **[`nova.extract_table`](tools/dom-and-reading/nova-extract-table.md)** | `targetId?`, `selector?`, `maxTables?`, `maxRows?`, `maxCols?`, `maxCellChars?` | Extracts HTML `<table>` elements into structured JSON objects containing column headers (`headers[]`) and data rows (`rows[][]`), eliminating manual DOM looping and complex JavaScript evaluation. |
| **[`nova.search_text`](tools/dom-and-reading/nova-search-text.md)** | `text`, `targetId?`, `tag?`, `match?`, `maxResults?`, `caseSensitive?`, `visibleOnly?`, `deep?` | Searches the page for visible text occurrences and returns matching DOM elements with actionable CSS selectors, bounding geometry, and Shadow-DOM traversal chains. |
| **[`nova.perceive`](tools/dom-and-reading/nova-perceive.md)** | `targetId?`, `mode?`, `fields?`, `pksInclude?`, `maxWidth?`, `maxHeight?`, `maxDomChars?`, `maxResults?`, `omitCtas?`, `ctaLimit?`, `visibleOnly?`, `ctaColumnDetail?`, `topK?`, `resolveRefs?`, `sinceRev?`, `deep?`, `includeScreenshot?`, `screenshotFormat?`, `screenshotQuality?`, `resetFieldCheck?`, `knownDomainNotesHash?`, `responseDetail?` | Fusion multi-modal perception engine: captures visual screenshot evidence and extracts structured semantic DOM data in a single coordinated atomic operation. |
| **[`nova.page_info`](tools/dom-and-reading/nova-page-info.md)** | `targetId?`, `maxChars?`, `include?` | Retrieves essential page metadata (URL, title, DOM ready state, viewport dimensions, scroll offsets, and active focused element) with minimal token overhead. |
| **[`nova.console_read`](tools/dom-and-reading/nova-console-read.md)** | `targetId?`, `maxEntries?`, `sinceId?`, `clear?`, `engineSinceId?`, `maxChars?` | Reads recent JavaScript console log messages (log, info, warn, error) from the page. |
| **[`nova.eval`](tools/dom-and-reading/nova-eval.md)** | `targetId?`, `expression?`, `scriptPath?`, `scriptArgs?`, `timeoutMs?`, `isolate?`, `functionBody?`, `frameScope?`, `frameId?`, `worldMode?`, `includeShadow?`, `redact?`, `stripInvisible?` *(upcoming, not published yet)*, `maxChars?`, `resultDelivery?`, `savePath?`, `outputDetail?`, `background?`, `backgroundTimeoutMs?`, `ensureFrames?`, `ensureFocus?`, `allowUntrustedActions?` | Evaluates an arbitrary JavaScript expression in the main page world or isolated world. |
| **[`nova.init_script_add`](tools/dom-and-reading/nova-init-script-add.md)** | `targetId`, `source?`, `scriptPath?`, `origins?`, `label?`, `agentId?` | Runs your JavaScript in a tab before the page's own code, in every new document on the origins you name. |
| **[`nova.init_script_list`](tools/dom-and-reading/nova-init-script-list.md)** | `targetId`, `agentId?` | Lists your init scripts on a tab and whether each one is active. |
| **[`nova.init_script_clear`](tools/dom-and-reading/nova-init-script-clear.md)** | `targetId`, `scriptId?`, `agentId?` | Removes your init scripts from a tab, so no new document runs them. |
| **[`nova.fetch_resource`](tools/dom-and-reading/nova-fetch-resource.md)** | `targetId?`, `url?`, `urls?`, `savePath?`, `saveDir?`, `filePrefix?`, `maxBytes?`, `timeoutMs?`, `inline?`, `pageAuth?`, `maxChars?` | Downloads one or more URLs with the tab's session cookies and saves them to files. |
| **[`nova.get_active_element_deep`](tools/dom-and-reading/nova-get-active-element-deep.md)** | `targetId?` | Traverses through nested Shadow DOM boundaries to find the truly focused interactive element. |
| **[`nova.get_element_rect`](tools/dom-and-reading/nova-get-element-rect.md)** | `selector`, `targetId?`, `visible?`, `scrollIntoView?`, `screenshot?`, `includeScreenshot?`, `screenshotFormat?`, `screenshotQuality?`, `screenshotMaxWidth?`, `screenshotMaxHeight?`, `screenshotResponseMode?`, `cropPaddingPx?`, `contextPaddingPx?`, `cropPadding?`, `outputDetail?` | Returns the exact bounding client rectangle (x, y, width, height) of an element. |
| **[`nova.get_layout_metrics`](tools/dom-and-reading/nova-get-layout-metrics.md)** | `targetId?` | Retrieves layout viewport dimensions, visual viewport offset/scale, and the full scrollable content size. |
| **[`nova.messages_read`](tools/dom-and-reading/nova-messages-read.md)** | `targetId?`, `maxEntries?`, `sinceId?`, `clear?`, `includePayloads?`, `maxPayloadChars?`, `maxChars?` | Reads captured window postMessage and cross-frame messaging traffic. |
| **[`nova.network_read`](tools/dom-and-reading/nova-network-read.md)** | `targetId?`, `maxEntries?`, `sinceId?`, `clear?`, `includeBodies?`, `maxBodyChars?`, `urlContains?`, `methods?`, `kinds?`, `excludeWebSocket?`, `sinceMs?`, `onlyFailed?`, `graphqlOnly?`, `graphqlOperation?`, `statusMin?`, `statusMax?`, `includeHeaders?`, `redact?`, `includeValues?`, `redactHeaders?`, `summarize?`, `waitForMatchMs?`, `search?`, `compare?`, `pollIntervalMs?`, `sockets?`, `captureStacks?`, `resolveInitiators?`, `acrossNavigation?`, `groupBy?`, `maxChars?` | Reads captured HTTP network requests and responses matching URL filters or status codes. |
| **[`nova.page_blobs_list`](tools/dom-and-reading/nova-page-blobs-list.md)** | `targetId?`, `watch?`, `keepBytes?`, `probeMetadata?`, `limit?` | Lists in-memory Blob and Object URLs (blob:http://...) created by the page. |
| **[`nova.page_state_search`](tools/dom-and-reading/nova-page-state-search.md)** | `targetId?`, `key?`, `keyMatch?`, `value?`, `valueMatch?`, `roots?`, `maxDepth?`, `maxResults?`, `maxVisited?`, `maxProperties?`, `maxPropertiesPerObject?`, `maxCollectionEntries?`, `maxStringChars?`, `timeoutMs?`, `redact?`, `includeSegments?` | Finds where a key or a value lives in the page's own JavaScript memory and names the path. |
| **[`nova.bundle_modules`](tools/dom-and-reading/nova-bundle-modules.md)** | `action`, `targetId?`, `url?`, `script?`, `line?`, `column?`, `scriptVersionId?`, `frames?`, `errorFamily?`, `fetchSourceMaps?`, `sourceMapCookies?`, `sourceMapUrl?`, `includeSourceContent?`, `runtime?`, `moduleId?`, `offset?`, `limit?`, `days?`, `query?`, `match?`, `maxResults?`, `contextChars?`, `charOffset?`, `maxChars?`, `operation?`, `endpoint?`, `headers?`, `typeName?`, `format?`, `snapshot?`, `savePath?`, `document?`, `variables?`, `refresh?`, `maxCandidates?`, `maxCandidateTotalChars?`, `timeoutMs?` | Reads the modules of the page's webpack bundle, lists the GraphQL operations the page can send and (since 1.0.0-alpha.23) debugs its GraphQL endpoint: schema by introspection, validation, running a query. |
| **[`nova.page_state_diff`](tools/dom-and-reading/nova-page-state-diff.md)** | `action`, `targetId?`, `snapshotId?`, `sources?`, `selector?`, `maxEntries?`, `maxDepth?`, `timeoutMs?`, `maxChanges?`, `redact?` | Compares the page's client state at two moments: stores, localStorage, sessionStorage, cookies, IndexedDB and page globals. |
| **[`nova.perceive_snapshot_query`](tools/dom-and-reading/nova-perceive-snapshot-query.md)** | `snapshotId`, `op?`, `path?`, `node?`, `query?`, `match?`, `caseSensitive?`, `chunkIndex?`, `chunkChars?`, `maxResults?`, `contextChars?` | Queries structured state and elements from a cached perceive snapshot without re-rendering. |
| **[`nova.read_text`](tools/dom-and-reading/nova-read-text.md)** | `targetId?`, `selector?`, `maxChars?`, `offset?`, `continuationToken?`, `frameId?`, `format?` | Extracts clean visible plain text from the document or a specified selector container. |
| **[`nova.stream_url`](tools/dom-and-reading/nova-stream-url.md)** | `kind?`, `targetId?`, `agentId?`, `fps?`, `includeToken?`, `maxWidth?`, `maxHeight?`, `screenshotMaxWidth?`, `screenshotMaxHeight?` | Returns the local address of a live image stream of a tab or of the Nova window. |
| **[`nova.wait_for_eval`](tools/dom-and-reading/nova-wait-for-eval.md)** | `expression`, `targetId?`, `timeoutMs?`, `resumable?`, `pollMs?`, `includeScreenshot?`, `screenshotMaxWidth?`, `screenshotMaxHeight?`, `screenshotFormat?`, `screenshotQuality?`, `screenshotResponseMode?` | Polls the target tab until a JavaScript expression evaluates to a truthy value or times out. |

---

## 3. Layout Quality & Measuring QA

Inspect CSS layouts, find clipped elements, and perform accessibility audits without hand-rolling scripts.

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| **[`nova.measure_elements`](tools/layout-and-qa/nova-measure-elements.md)** | `selectors`, `targetId?`, `properties?`, `matchMode?`, `maxMatchesPerSelector?` | Measures geometric dimensions, client/scroll metrics, overflow flags, and constraining ancestor boundaries across multiple CSS selectors in a single round-trip. |
| **[`nova.detect_overflow`](tools/layout-and-qa/nova-detect-overflow.md)** | `targetId?`, `selector?`, `maxIssues?` | Scans the page or a scoped subtree for layout defects, clipped text, overflowing containers, and elements bleeding past the viewport edge. |
| **[`nova.get_computed_style`](tools/layout-and-qa/nova-get-computed-style.md)** | `selector`, `targetId?`, `properties?` | Reads the fully resolved CSS computed style and box-model geometry of a specific DOM element, providing authoritative styling data without executing arbitrary JavaScript. |
| **[`nova.audit_accessibility`](tools/layout-and-qa/nova-audit-accessibility.md)** | `targetId?`, `selector?`, `maxIssues?`, `minTargetSize?`, `includeContrast?`, `includeTargetSize?`, `includeLabels?` | Runs an automated Accessibility (a11y) and UX compliance audit over the DOM, checking for WCAG color contrast failures, undersized tap targets, and missing accessible labels. |
| **[`nova.measure_web_vitals`](tools/layout-and-qa/nova-measure-web-vitals.md)** | `targetId?`, `durationMs?`, `reset?` | Measures Core Web Vitals (LCP, a simplified CLS, INP, FCP, plus TTFB and load timings) for the active page, rating LCP/CLS/INP/FCP as `good`, `needs-improvement`, or `poor` for automated performance gating. |
| **[`nova.composer_state`](tools/layout-and-qa/nova-composer-state.md)** | `targetId?`, `selector?`, `frameId?` | Reads what is currently sitting in a chat composer: its text, its attachments, and whether the send control looks ready. |
| **[`nova.page_smoke_click`](tools/layout-and-qa/nova-page-smoke-click.md)** | `targetId?`, `runId?`, `selector?`, `includeLinks?`, `skipSelectors?`, `skipTexts?`, `maxClicks?`, `settleMs?`, `budgetMs?`, `listAll?` | Clicks every button of a page once and reports script errors, HTTP errors and buttons without effect. |
| **[`nova.force_pseudo_state`](tools/layout-and-qa/nova-force-pseudo-state.md)** | `selector`, `targetId?`, `all?`, `states?` | Forces CSS pseudo-class states (:hover, :focus, :active, :visited) on an element. |

---

## 4. Input & Interaction

Bot-resilient input execution with natural Bézier physics and Shadow-DOM traversal.

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| **[`nova.click_selector`](tools/browser-automation/nova-click-selector.md)** | `targetId?`, `observe?`, `waitForChange?`, `activateIfNeeded?`, `restoreActiveTarget?`, `selector?`, `frameId?`, `button?`, `clickCount?`, `timeoutMs?`, `autoDismissBlockers?`, `autoDismissMode?`, `pksMode?`, `pksAdviceMode?`, `verify?`, `verifyTimeout?`, `waitForNavigation?`, `navigationStrict?`, `strict?`, `expectText?`, `withinText?`, `expectTextExact?`, `expectTextAny?`, `fieldCheck?`, `expectedFields?`, `waitForNavigationTimeoutMs?`, `includeScreenshot?`, `screenshotPolicy?`, `screenshotMaxWidth?`, `screenshotMaxHeight?`, `screenshotFormat?`, `screenshotQuality?`, `ctaRef?`, `ctaRev?`, `outputDetail?`, `transitionContract?` | Executes a verified click on a DOM element matching a CSS selector or CTA handle, featuring deep Shadow-DOM piercing, backdrop dismissal, and postcondition verification. |
| **[`nova.type_selector`](tools/browser-automation/nova-type-selector.md)** | `selector`, `targetId?`, `observe?`, `waitForChange?`, `withinText?`, `frameId?`, `text?`, `textPath?`, `inputMode?`, `keyboardMaxChars?`, `modelUri?`, `clear?`, `insertAfter?`, `insertBefore?`, `pressEnter?`, `timeoutMs?`, `autoDismissBlockers?`, `autoDismissMode?`, `pksMode?`, `pksAdviceMode?`, `verify?`, `verifyMode?`, `verifyNormalizeWhitespace?`, `checkValidation?`, `waitForNavigation?`, `waitForNavigationTimeoutMs?`, `includeScreenshot?`, `screenshotMaxWidth?`, `screenshotMaxHeight?`, `screenshotFormat?`, `screenshotQuality?`, `forceSafety?`, `outputDetail?`, `transitionContract?` | Focuses an input field or contenteditable element, optionally clears existing text, and enters text through CDP-level text insertion or an editor's own model API. |
| **[`nova.scroll_smart`](tools/browser-automation/nova-scroll-smart.md)** | `deltaY`, `targetId?`, `deltaX?`, `containerSelector?`, `useRouteCache?`, `cachePriority?`, `suggestPksHint?` | Detects the real scroll container on the page (not just the window) and scrolls it by the requested delta, with a real mouse-wheel event as an automatic fallback, reporting whether content kept growing (saturation) across repeated calls. |
| **[`nova.input_key`](tools/browser-automation/nova-input-key.md)** | `key`, `targetId?`, `observe?`, `waitForChange?` | Dispatches a physical keyboard keypress (`keydown` followed by `keyup`) to the currently focused DOM element or active viewport. |
| **[`nova.file_upload`](tools/browser-automation/nova-file-upload.md)** | `targetId?`, `filePaths?`, `filePath?`, `selector?`, `frameId?`, `previewPdf?`, `observe?`, `waitForChange?`, `expect?`, `nextDialog?` | Attaches one or more local files directly to an HTML `<input type="file">` element via Chrome DevTools Protocol (CDP), bypassing native OS file picker dialogs. |
| **[`nova.choose_option`](tools/browser-automation/nova-choose-option.md)** | `selector`, `targetId?`, `observe?`, `waitForChange?`, `value?`, `text?`, `values?`, `texts?`, `inputMode?`, `verify?`, `timeoutMs?`, `autoDismissBlockers?`, `autoDismissMode?`, `includeScreenshot?`, `screenshotMaxWidth?`, `screenshotMaxHeight?`, `screenshotFormat?`, `screenshotQuality?` | Selects an option from a custom UI or standard dropdown by visible text or value. |
| **[`nova.input_click`](tools/browser-automation/nova-input-click.md)** | `x`, `y`, `targetId?`, `observe?`, `waitForChange?`, `activateIfNeeded?`, `restoreActiveTarget?`, `button?`, `clickCount?`, `waitForNavigation?`, `waitForNavigationTimeoutMs?`, `includeScreenshot?`, `screenshotMaxWidth?`, `screenshotMaxHeight?`, `screenshotFormat?`, `screenshotQuality?`, `screenshotResponseMode?` | Dispatches a physical mouse click at exact viewport X/Y coordinates. |
| **[`nova.input_drag`](tools/browser-automation/nova-input-drag.md)** | `targetId?`, `activateIfNeeded?`, `restoreActiveTarget?`, `startSelector?`, `endSelector?`, `startX?`, `startY?`, `endX?`, `endY?`, `fromX?`, `fromY?`, `toX?`, `toY?`, `steps?`, `durationMs?`, `holdMs?`, `via?`, `button?` | Executes a physical mouse drag-and-drop gesture from source coordinates to destination. |
| **[`nova.input_drag_humanized`](tools/browser-automation/nova-input-drag-humanized.md)** | `targetId?`, `startX?`, `startY?`, `endX?`, `endY?`, `fromX?`, `fromY?`, `toX?`, `toY?`, `selector?`, `durationMs?`, `jitterPx?` | Performs a drag-and-drop gesture with an eased motion path, overshoot, correction moves, and jitter — aimed at drag-based bot checks that flag perfectly linear mouse vectors. |
| **[`nova.input_move`](tools/browser-automation/nova-input-move.md)** | `x`, `y`, `targetId?`, `activateIfNeeded?`, `restoreActiveTarget?` | Moves the mouse cursor to specified viewport coordinates with a single mouse-move event. |
| **[`nova.input_shortcut`](tools/browser-automation/nova-input-shortcut.md)** | `combo`, `targetId?` | Dispatches a multi-key keyboard shortcut (e.g. Ctrl+A, Control+C, Shift+Enter) to the active element. |
| **[`nova.input_text`](tools/browser-automation/nova-input-text.md)** | `text`, `targetId?`, `inputMode?`, `keyboardMaxChars?` | Sends a raw text string into the currently focused DOM element. |
| **[`nova.input_wheel`](tools/browser-automation/nova-input-wheel.md)** | `x`, `y`, `deltaY`, `targetId?`, `activateIfNeeded?`, `restoreActiveTarget?`, `deltaX?` | Dispatches a physical mouse wheel scroll event at specific coordinates with deltaX and deltaY. |
| **[`nova.run_rows`](tools/browser-automation/nova-run-rows.md)** | `targetId?`, `agentId?`, `steps?`, `defaults?`, `rows?`, `rowsPath?`, `rowKey?`, `requestKey?`, `startRow?`, `onlyRows?`, `rowDelayMs?`, `rowJitterMs?`, `maxConsecutiveFailures?`, `onOutcomeUnknown?`, `runTimeoutMs?`, `rowTimeoutMs?`, `resumeRunId?`, `takeover?`, `retryRows?`, `wait?` | Runs the same steps once for every row of a list, in the background on one tab, for minutes to days. |
| **[`nova.run_rows_status`](tools/browser-automation/nova-run-rows-status.md)** | `runId?`, `cursor?`, `limit?`, `rowState?`, `wait?` | Reads a nova.run_rows run: state, counts, reasons and one page of row results. |
| **[`nova.run_rows_stop`](tools/browser-automation/nova-run-rows-stop.md)** | `runId` | Stops a nova.run_rows run; an action already under way finishes first. |
| **[`nova.run_sequence`](tools/browser-automation/nova-run-sequence.md)** | `targetId?`, `agentId?`, `totalTimeoutMs?`, `record?`, `sequencePath?`, `params?`, `resumeToken?`, `wait?`, `steps?`, `defaults?`, `options?` | Executes an ordered sequence of tool calls (navigation, click, type, wait, and more) in a single RPC round-trip. |
| **[`nova.scroll_by`](tools/browser-automation/nova-scroll-by.md)** | `deltaY`, `targetId?`, `deltaX?`, `containerSelector?` | Scrolls the page or active container by relative pixel offsets (deltaX, deltaY). |
| **[`nova.scroll_element`](tools/browser-automation/nova-scroll-element.md)** | `selector`, `deltaY`, `targetId?` | Shifts a specific DOM element's internal scroll offset (scrollTop) by a pixel delta. |
| **[`nova.scroll_to`](tools/browser-automation/nova-scroll-to.md)** | `y`, `targetId?`, `x?` | Scrolls the target tab viewport to absolute pixel coordinates (x, y). |
| **[`nova.select_option`](tools/browser-automation/nova-select-option.md)** | `selector`, `targetId?`, `observe?`, `waitForChange?`, `value?`, `values?`, `text?`, `texts?`, `verify?`, `inputMode?`, `timeoutMs?`, `autoDismissBlockers?`, `autoDismissMode?`, `includeScreenshot?`, `screenshotMaxWidth?`, `screenshotMaxHeight?`, `screenshotFormat?`, `screenshotQuality?` | Selects an option in a standard HTML <select> dropdown by its value attribute or visible text. |

---

## 5. Guarded Actions & Blocker Clearance

High-impact macros that run safety pre-checks to prevent destructive loops or session loss.

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| **[`nova.guarded_send_message`](tools/guarded-actions/nova-guarded-send-message.md)** | `targetId?`, `activateIfNeeded?`, `restoreActiveTarget?`, `selector?`, `frameId?`, `ctaRef?`, `ctaRev?`, `button?`, `clickCount?`, `timeoutMs?`, `autoDismissBlockers?`, `autoDismissMode?`, `pksMode?`, `pksAdviceMode?`, `verify?`, `verifyTimeout?`, `waitForNavigation?`, `navigationStrict?`, `waitForNavigationTimeoutMs?`, `includeScreenshot?`, `screenshotPolicy?`, `screenshotMaxWidth?`, `screenshotMaxHeight?`, `screenshotFormat?`, `screenshotQuality?`, `outputDetail?`, `expectText?`, `expectTextAny?`, `expectTextExact?`, `strict?`, `transitionContract?`, `text?`, `message?`, `waitForReplyMs?`, `fastlaneAck?` | High-level guarded macro for chat interfaces (ChatGPT, Claude.ai, Gemini, Slack, Teams): auto-discovers the composer, types text with read-back verification, resolves the send button, clicks it, and verifies delivery in a single atomic operation. |
| **[`nova.account_rule`](tools/guarded-actions/nova-account-rule.md)** | `action`, `targetId?`, `domain?`, `sandboxId?`, `sandboxRef?`, `scope?`, `includeSubdomains?`, `minActionGapMs?`, `minSubmitGapMs?`, `maxSubmitsPerDay?`, `submitHints?`, `inputMode?`, `readOnly?`, `readOnlyNetwork?`, `reason?`, `ruleId?`, `actionId?`, `outcome?`, `kind?`, `maxWaitMs?`, `agentId?` | Sets how fast agents may act on one site in one account, and keeps two agents from posting the same thing twice. |
| **[`nova.guarded_submit_form`](tools/guarded-actions/nova-guarded-submit-form.md)** | `targetId?`, `activateIfNeeded?`, `restoreActiveTarget?`, `selector?`, `frameId?`, `ctaRef?`, `ctaRev?`, `button?`, `clickCount?`, `timeoutMs?`, `autoDismissBlockers?`, `autoDismissMode?`, `pksMode?`, `pksAdviceMode?`, `verify?`, `verifyTimeout?`, `waitForNavigation?`, `navigationStrict?`, `waitForNavigationTimeoutMs?`, `includeScreenshot?`, `screenshotPolicy?`, `screenshotMaxWidth?`, `screenshotMaxHeight?`, `screenshotFormat?`, `screenshotQuality?`, `outputDetail?`, `expectText?`, `expectTextAny?`, `expectTextExact?`, `strict?`, `transitionContract?`, `fieldCheck?`, `expectedFields?`, `observe?`, `waitForChange?` | High-level guarded macro for form submissions, wrapping click dispatch in an automated transition contract to verify validation rules, prevent duplicate submissions, and confirm post-submit transitions. |
| **[`nova.guarded_login`](tools/guarded-actions/nova-guarded-login.md)** | `targetId?`, `activateIfNeeded?`, `restoreActiveTarget?`, `selector?`, `frameId?`, `ctaRef?`, `ctaRev?`, `button?`, `clickCount?`, `timeoutMs?`, `autoDismissBlockers?`, `autoDismissMode?`, `pksMode?`, `pksAdviceMode?`, `verify?`, `verifyTimeout?`, `waitForNavigation?`, `navigationStrict?`, `waitForNavigationTimeoutMs?`, `includeScreenshot?`, `screenshotPolicy?`, `screenshotMaxWidth?`, `screenshotMaxHeight?`, `screenshotFormat?`, `screenshotQuality?`, `outputDetail?`, `expectText?`, `expectTextAny?`, `expectTextExact?`, `strict?`, `transitionContract?`, `observe?`, `waitForChange?` | High-level guarded macro for login form submissions, featuring integrated Auth Surface Detection (ASD) that distinguishes between authentication rejections and multi-factor (2FA/MFA) follow-up states. |
| **[`nova.cmp_apply`](tools/guarded-actions/nova-cmp-apply.md)** | `targetId`, `agentId?`, `intent?`, `mode?` | Applies a typed privacy consent policy directly through recognized Consent Management Platform (CMP) vendor JavaScript APIs (OneTrust, Sourcepoint, Cookiebot, Usercentrics v3), verifying consent vector state before and after execution. |
| **[`nova.guarded_switch_model`](tools/guarded-actions/nova-guarded-switch-model.md)** | `targetId?`, `activateIfNeeded?`, `restoreActiveTarget?`, `selector?`, `frameId?`, `ctaRef?`, `ctaRev?`, `button?`, `clickCount?`, `timeoutMs?`, `autoDismissBlockers?`, `autoDismissMode?`, `pksMode?`, `pksAdviceMode?`, `verify?`, `verifyTimeout?`, `waitForNavigation?`, `navigationStrict?`, `waitForNavigationTimeoutMs?`, `includeScreenshot?`, `screenshotPolicy?`, `screenshotMaxWidth?`, `screenshotMaxHeight?`, `screenshotFormat?`, `screenshotQuality?`, `outputDetail?`, `expectText?`, `expectTextAny?`, `expectTextExact?`, `strict?`, `transitionContract?`, `observe?`, `waitForChange?` | Clicks a model entry in a web app's model menu and verifies that the selected model changed. |
| **[`nova.guarded_switch_sandbox`](tools/guarded-actions/nova-guarded-switch-sandbox.md)** | `targetId?`, `activateIfNeeded?`, `restoreActiveTarget?`, `selector?`, `frameId?`, `ctaRef?`, `ctaRev?`, `button?`, `clickCount?`, `timeoutMs?`, `autoDismissBlockers?`, `autoDismissMode?`, `pksMode?`, `pksAdviceMode?`, `verify?`, `verifyTimeout?`, `waitForNavigation?`, `navigationStrict?`, `waitForNavigationTimeoutMs?`, `includeScreenshot?`, `screenshotPolicy?`, `screenshotMaxWidth?`, `screenshotMaxHeight?`, `screenshotFormat?`, `screenshotQuality?`, `outputDetail?`, `expectText?`, `expectTextAny?`, `expectTextExact?`, `strict?`, `transitionContract?`, `observe?`, `waitForChange?` | Clicks a workspace switcher entry in a web app and verifies that the workspace changed. |
| **[`nova.dismiss_blockers`](tools/guarded-actions/nova-dismiss-blockers.md)** | `targetId?`, `mode?`, `maxPasses?`, `pressEscape?` | Identifies and removes click-blocking overlays, cookie consent banners, notification prompts, and modal backdrops. |

---

## 6. Visual Evidence & Screenshots

Lossless visual captures and regression testing with bounded budgets; screen recordings and the clips Nova's video editor renders from them.

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| **[`nova.capture_screenshot`](tools/visual-evidence/nova-capture-screenshot.md)** | `targetId?`, `maxWidth?`, `maxHeight?`, `screenshotMaxWidth?`, `screenshotMaxHeight?`, `format?`, `screenshotFormat?`, `quality?`, `screenshotQuality?`, `region?`, `responseMode?`, `force?`, `highlightSelector?`, `highlights?`, `scrollToSelector?`, `selector?`, `cropPaddingPx?`, `contextPaddingPx?`, `cropPadding?`, `includeContextImage?`, `highlightColor?`, `highlightStrokePx?`, `highlightStyle?`, `highlightPlacement?`, `highlightLabel?`, `highlightBackdrop?`, `highlightCenterMarker?`, `savePath?`, `outputDetail?`, `fullPage?` | Captures visual screenshot evidence of the active page, a specific DOM element, or a bounded pixel region, with support for cryptographic SHA-256 hashing, visual callout highlights, and token-saving delivery modes. |
| **[`nova.screenshot_diff`](tools/visual-evidence/nova-screenshot-diff.md)** | `beforePath`, `afterPath`, `threshold?`, `minRegionSize?`, `mask?`, `ignoreAntialiasing?`, `maxDiffRatio?` | Performs pixel-by-pixel visual comparison between two screenshot images or resource URIs, returning changed pixel percentages, cluster bounding boxes, and visual diff overlays. |
| **[`nova.screenshot_baseline`](tools/visual-evidence/nova-screenshot-baseline.md)** | `op`, `targetId?`, `name?`, `scope?`, `fullPage?`, `threshold?`, `minRegionSize?`, `mask?`, `ignoreAntialiasing?`, `maxDiffRatio?` | Manages named, persistent visual baselines on disk and automates snapshot comparison, providing the equivalent of Playwright's `toHaveScreenshot()` for autonomous browser testing. |
| **[`nova.save_pdf`](tools/visual-evidence/nova-save-pdf.md)** | `targetId?`, `savePath?`, `timeoutMs?`, `landscape?`, `printBackground?`, `displayHeaderFooter?`, `preferCSSPageSize?`, `generateTaggedPDF?`, `scale?`, `pageRanges?`, `paperWidth?`, `paperHeight?`, `marginTop?`, `marginBottom?`, `marginLeft?`, `marginRight?` | Renders the active web page to a vector PDF document on disk via Chrome DevTools Protocol (`Page.printToPDF`), providing zero-token document archiving and export capabilities. |
| **[`nova.capture_app_screenshot`](tools/visual-evidence/nova-capture-app-screenshot.md)** | `agentId?`, `targetId?`, `maxWidth?`, `maxHeight?`, `screenshotMaxWidth?`, `screenshotMaxHeight?`, `format?`, `quality?`, `responseMode?` | Captures the Nova app window (tabs, topbar, WebView content) — or, if another agent holds the active tab's claim, a read-only redacted shell view with page content masked out. |
| **[`nova.screen_record_start`](tools/visual-evidence/nova-screen-record-start.md)** | `fitTab?`, `targetId?`, `fps?`, `maxDurationSec?`, `maxWidth?`, `maxHeight?`, `quality?`, `includeCursor?`, `includeAudio?`, `area?`, `actionVeil?`, `purpose?`, `selector?`, `follow?`, `region?`, `finalize?`, `saveDir?`, `fileName?`, `privacy?`, `evidence?`, `maskSelectors?`, `allowedOrigins?`, `agentId?` | Starts a video of the Nova window, so your agent can show a feature or a bug as it happens. |
| **[`nova.screen_record_status`](tools/visual-evidence/nova-screen-record-status.md)** | `agentId?` | Shows whether a recording of the Nova window is running, paused or already finished. |
| **[`nova.screen_record_stop`](tools/visual-evidence/nova-screen-record-stop.md)** | `agentId?`, `holdMs?` | Stops the recording of the Nova window and returns the video, checked for correctness. |
| **[`nova.screen_record_assert`](tools/visual-evidence/nova-screen-record-assert.md)** | `kind`, `selector?`, `timeoutMs?`, `stableMs?`, `label?`, `agentId?` | Checks a claim during your running screen recording and marks the answer on its timeline with a picture. |
| **[`nova.video_render`](tools/video-editing/nova-video-render.md)** | `agentId?`, `filePath?`, `images?` *(upcoming, not published yet)*, `videos?` *(upcoming, not published yet)*, `chat?` *(upcoming, not published yet)*, `page?` *(upcoming, not published yet)*, `checkMotion?` *(upcoming, not published yet)*, `format?`, `segments?`, `fps?`, `width?`, `loop?`, `endHoldMs?`, `idle?`, `maxBytes?`, `maxPartMs?` *(upcoming, not published yet)*, `atMs?`, `aspect?`, `includeAudio?`, `lossless?`, `captions?`, `proofFocus?`, `dryRun?`, `fromMarks?`, `proofPace?`, `resultCard?`, `captionsFromMarks?`, `endCard?`, `keys?`, `clicks?`, `callouts?`, `layers?` *(upcoming, not published yet)*, `zoom?`, `camera?` *(upcoming, not published yet)*, `saveDir?`, `fileName?`, `chapters?`, `motion?`, `protect?`, `redact?`, `splitScreen?`, `transition?`, `acceptChecks?` *(upcoming, not published yet)*, `music?` *(upcoming, not published yet)*, `audioTracks?` *(upcoming, not published yet)*, `recordedSound?` *(upcoming, not published yet)*, `fade?` *(upcoming, not published yet)*, `titleCard?`, `proofLine?`, `header?`, `template?`, `style?` | Turns a screen recording into a clip: an animated GIF, a WebM or MP4 video, or a still. |
| **[`nova.beat_create`](tools/video-editing/nova-beat-create.md)** | `durationMs`, `marks?`, `sections?`, `instruments?`, `mood?`, `bpm?`, `seed?`, `saveDir?`, `fileName?`, `agentId?` | Sketches a piece of music as WAV and MIDI, as a template for a music model. |
| **[`nova.video_contact_sheet`](tools/video-editing/nova-video-contact-sheet.md)** | `filePath?`, `targetId?`, `selector?`, `fromMs?`, `toMs?`, `count?`, `everyMs?`, `pick?`, `columns?`, `pictureWidth?` | Shows many moments of a video on one picture, from a file or a tab. |
| **[`nova.video_template_list`](tools/video-editing/nova-video-template-list.md)** | `name?`, `agentId?` | Lists the templates for nova.video_render, or one template's values. |
| **[`nova.video_template_save`](tools/video-editing/nova-video-template-save.md)** | `name`, `values`, `description?`, `notes?`, `agentId?` | Saves a set of render values under a name of your own, for nova.video_render. |
| **[`nova.video_template_delete`](tools/video-editing/nova-video-template-delete.md)** | `name`, `agentId?` | Deletes a saved template for nova.video_render. |
| **[`nova.screen_record_mark`](tools/visual-evidence/nova-screen-record-mark.md)** | `label`, `capture?`, `selector?`, `rect?`, `check?`, `caption?`, `role?`, `headline?`, `kicker?`, `accent?`, `callout?`, `agentId?` | Marks a moment of your running screen recording, with a lossless picture of it. |
| **[`nova.screen_record_inspect`](tools/visual-evidence/nova-screen-record-inspect.md)** | `filePath?`, `view?`, `kinds?`, `fromMs?`, `toMs?`, `limit?`, `image?`, `agentId?` | Reads the evidence of a finished screen recording: summary, timeline, contact sheet and pictures. |
| **[`nova.responsive_screenshots`](tools/visual-evidence/nova-responsive-screenshots.md)** | `widths`, `targetId?`, `height?`, `deviceScaleFactor?`, `mobile?`, `fullPage?`, `format?`, `quality?` | Sweeps multiple viewport widths one at a time, capturing a screenshot at each and restoring the tab's original viewport afterwards. |

---

## 7. Local Files, Documents & Archives

Reading and reshaping files on disk: documents as Markdown, CSV/Excel tables with exact totals, PDF page composition, ZIP/TAR archives.

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| **[`nova.archive_extract`](tools/files-and-documents/nova-archive-extract.md)** | `path`, `destinationDir?`, `entries?`, `maxTotalBytes?`, `wait?` | Unpacks a local ZIP or TAR archive of any size, or chosen entries of it, into a new folder - safely, in the background. |
| **[`nova.archive_extract_status`](tools/files-and-documents/nova-archive-extract-status.md)** | `jobId`, `wait?` | Reports how far a background extraction of nova.archive_extract has come, or its result. |
| **[`nova.archive_extract_stop`](tools/files-and-documents/nova-archive-extract-stop.md)** | `jobId` | Stops a running extraction of nova.archive_extract and removes what it had written. |
| **[`nova.archive_inspect`](tools/files-and-documents/nova-archive-inspect.md)** | `path`, `maxEntries?` | Lists what a local ZIP or TAR archive holds, without unpacking it. |
| **[`nova.barcode_decode`](tools/files-and-documents/nova-barcode-decode.md)** | `path`, `multiple?`, `formats?` | Reads QR codes and barcodes from a photo, screenshot or scan, and never opens what it finds. |
| **[`nova.barcode_generate`](tools/files-and-documents/nova-barcode-generate.md)** | `content?`, `data?`, `fields?` *(upcoming, not published yet)*, `type?`, `moduleMm?` *(upcoming, not published yet)*, `barHeightMm?` *(upcoming, not published yet)*, `dpi?` *(upcoming, not published yet)*, `format?`, `outputPath?`, `width?`, `height?`, `errorCorrection?`, `includeText?`, `style?`, `foreground?`, `background?`, `gradientTo?`, `gradientDirection?`, `finderColor?`, `logoPath?`, `caption?`, `captionFont?`, `captionColor?`, `captionBold?`, `captionPosition?`, `captionCase?`, `captionSize?`, `printWidthMm?` | Creates a QR code or barcode as a PNG or SVG file, crisp and checked by reading it back. |
| **[`nova.chart_create`](tools/files-and-documents/nova-chart-create.md)** | `type`, `data?`, `sourcePath?`, `sheet?`, `xKey?`, `yKey?`, `series?`, `title?`, `xLabel?`, `yLabel?`, `width?`, `height?`, `theme?`, `format?`, `outputPath?` | Draws a column, bar, line, area, scatter, pie or donut chart from rows of data and saves it as a PNG or SVG file. |
| **[`nova.convert_to_markdown`](tools/files-and-documents/nova-convert-to-markdown.md)** | `path`, `pages?`, `outputMode?`, `outputPath?`, `maxChars?`, `renderPages?`, `includeFormValues?`, `ocr?`, `wait?` | Converts a local PDF, Word, Excel, PowerPoint, HTML, CSV, JSON or text file into Markdown for an agent, with an honest account of what was read. |
| **[`nova.data_inspect`](tools/files-and-documents/nova-data-inspect.md)** | `path`, `sheet?`, `sampleRows?`, `previewRows?`, `fullScan?`, `timeoutSeconds?` | Shows the columns, types and value ranges of a local CSV or Excel file, before your agent queries it. |
| **[`nova.data_query`](tools/files-and-documents/nova-data-query.md)** | `path`, `sheet?`, `columns?`, `filters?`, `groupBy?`, `metrics?`, `orderBy?`, `limit?`, `timeoutSeconds?` | Filters, groups and totals a local CSV or Excel file and returns only the result rows. |
| **[`nova.docx_create`](tools/files-and-documents/nova-docx-create.md)** | `markdown?`, `sourcePath?`, `title?`, `pageSize?`, `outputPath?` | Writes a Word document from Markdown, without Microsoft Office. |
| **[`nova.image_contact_sheet`](tools/files-and-documents/nova-image-contact-sheet.md)** | `folder`, `recursive?`, `outputPath?`, `format?`, `columns?`, `thumbSize?`, `labels?`, `title?`, `wait?` | Draws every image of a folder as a thumbnail with its name, in one PNG or JPEG or on A4 PDF pages. |
| **[`nova.image_info`](tools/files-and-documents/nova-image-info.md)** | `path` | Describes a local image file: format, size as shown, animation, transparency and which metadata it carries, with hints for the next step. |
| **[`nova.image_transform`](tools/files-and-documents/nova-image-transform.md)** | `path?`, `folder?`, `recursive?`, `wait?`, `outputPath?`, `format?`, `crop?`, `annotate?`, `caption?`, `rotate?`, `flip?`, `resize?`, `quality?`, `stripMetadata?`, `removeMetadata?` | Writes a changed copy of a local image: crop, rotate, flip, resize, convert or remove metadata. The original stays untouched. |
| **[`nova.image_transform_status`](tools/files-and-documents/nova-image-transform-status.md)** | `jobId`, `wait?` | Follows a folder job of nova.image_transform: progress while it runs, the summary once it is done. |
| **[`nova.image_transform_stop`](tools/files-and-documents/nova-image-transform-stop.md)** | `jobId` | Stops a folder job of nova.image_transform and keeps every copy already written. |
| **[`nova.index_folders`](tools/files-and-documents/nova-index-folders.md)** | `action?`, `add?`, `remove?`, `path?`, `why?`, `maxMbPerSecond?` | Lists the folders in the document index or suggests one to the user. |
| **[`nova.index_read`](tools/files-and-documents/nova-index-read.md)** | `documentId`, `page?`, `cursor?`, `maxChars?` | Reads the text of a document in the index, page by page. |
| **[`nova.index_search`](tools/files-and-documents/nova-index-search.md)** | `query`, `folder?`, `extension?`, `modifiedFrom?`, `modifiedTo?`, `maxEntries?` | Finds the user's documents by words in them, in the folders the user approved. |
| **[`nova.index_status`](tools/files-and-documents/nova-index-status.md)** | `folder?`, `gaps?`, `reason?` | Shows what the document index is doing, the state of each folder and what cannot be searched. |
| **[`nova.index_update`](tools/files-and-documents/nova-index-update.md)** | `documentId?`, `path?`, `folder?`, `why?`, `note?`, `page?`, `removeNote?`, `scansNow?`, `notBefore?`, `maxMbPerSecond?` | Tells the document index that a document or folder is out of date. |
| **[`nova.ocr_read`](tools/files-and-documents/nova-ocr-read.md)** | `path`, `pages?`, `engine?`, `maxChars?`, `timeoutSeconds?`, `wait?`, `region?`, `script?`, `boxes?` | Reads the text of a scanned PDF or an image by text recognition, locally and offline, and says per page how far it can be trusted. |
| **[`nova.ocr_status`](tools/files-and-documents/nova-ocr-status.md)** | `jobId`, `wait?` | Reads an OCR job: its progress while it runs, the finished result once it is done. |
| **[`nova.ocr_stop`](tools/files-and-documents/nova-ocr-stop.md)** | `jobId` | Stops a running OCR job and keeps the pages read so far. |
| **[`nova.pdf_compose`](tools/files-and-documents/nova-pdf-compose.md)** | `sources`, `outputPath?` | Builds one new PDF from pages of local PDFs: merge files, keep or drop pages, change their order. |
| **[`nova.pdf_split`](tools/files-and-documents/nova-pdf-split.md)** | `path`, `ranges`, `outputDir?` | Splits a local PDF into several new PDFs, one per page range. |
| **[`nova.label_create`](tools/files-and-documents/nova-label-create.md)** | `fields?`, `codes?`, `blocks?`, `rows?`, `size?`, `dpi?`, `title?`, `outputPath?` | Creates a standard shipping, pallet, parcel or goods label as a PDF in its real size. |
| **[`nova.print`](tools/files-and-documents/nova-print.md)** | `targetId?`, `path?`, `items?`, `blankSheets?`, `printer?`, `preview?`, `pages?`, `copies?`, `paper?`, `orientation?`, `scaling?`, `minScale?`, `region?`, `regions?`, `rotate?`, `trimBorders?`, `color?`, `duplex?`, `background?`, `maxSheets?`, `expectCodes?`, `previewMaxSide?`, `printAnyway?`, `template?`, `saveTemplate?` | Prints a tab, a PDF or an image on a printer installed in Windows, without a Windows dialog. |
| **[`nova.print_job`](tools/files-and-documents/nova-print-job.md)** | `printId?`, `action?`, `waitSeconds?`, `search?`, `printer?`, `days?`, `limit?` | Tells how a print is doing, waits for its end, withdraws it, or finds earlier prints. |
| **[`nova.print_queue`](tools/files-and-documents/nova-print-queue.md)** | `printer?`, `action?`, `jobs?`, `which?`, `window?` | Shows everything that waits at the printers and what blocks it, and clears it. |
| **[`nova.print_template_delete`](tools/files-and-documents/nova-print-template-delete.md)** | `name` | Deletes a saved print template. |
| **[`nova.printer_note`](tools/files-and-documents/nova-printer-note.md)** | `printer`, `key`, `text?`, `remove?` | Saves what was found out about a printer, for every later agent and the user. |
| **[`nova.printers_list`](tools/files-and-documents/nova-printers-list.md)** | `printer?` | Lists the printers installed in Windows, whether each one answers, and whether it prints for agents without a question. |
| **[`nova.read_pdf`](tools/files-and-documents/nova-read-pdf.md)** | `path`, `pages?`, `maxChars?`, `includePages?` | Extracts the text of a local PDF file, optionally per page and for selected pages only. |
| **[`nova.xlsx_create`](tools/files-and-documents/nova-xlsx-create.md)** | `sheets?`, `sourcePath?`, `sheet?`, `sheetName?`, `autoFormat?`, `currencySymbol?`, `openInTab?`, `fitToData?`, `outputPath?` | Writes an Excel workbook from data or from a CSV file, without Microsoft Office. |

---


## 8. Knowledge & Phenomenological Store (PKS)

Self-learning procedural memory for persistent fast-paths and domain notes.

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| **[`nova.pks_get`](tools/pks-and-learning/nova-pks-get.md)** | `scope`, `phenomenonId?`, `outputDetail?`, `context?` | Retrieves domain-scoped Phenomenological Knowledge Store (PKS) entries, playbooks, interaction fingerprints, and contextual environment markers. |
| **[`nova.pks_upsert`](tools/pks-and-learning/nova-pks-upsert.md)** | `scope`, `phenomenon`, `context?`, `trust?` | Stores or updates a verified phenomenon, behavioral playbook, and detection fingerprint in the Phenomenological Knowledge Store (PKS). |
| **[`nova.pks_match`](tools/pks-and-learning/nova-pks-match.md)** | `scope`, `observation`, `topK?`, `context?` | Matches live page observations against registered Phenomenological Knowledge Store (PKS) fingerprints and global platform templates to identify active UI phenomena. |
| **[`nova.telemetry_report`](tools/pks-and-learning/nova-telemetry-report.md)** | `scope`, `phenomenonId`, `outcome`, `targetId?`, `elapsedMs?`, `elapsed_ms?`, `features?` | Reports empirical execution outcomes (`success`, `failure`, or `not_applicable`) for a PKS phenomenon interaction, updating health scores and driving automatic promotion and deprecation gates. |
| **[`nova.explain`](tools/pks-and-learning/nova-explain.md)** | `scope`, `stableId`, `stable_id?`, `observedSignals?`, `observed_signals?` | Explains why a PKS phenomenon resides at its current learning level, returning a detailed per-gate breakdown of promotion requirements, failure reasons, and remediation hints. |
| **[`nova.learn_feedback`](tools/pks-and-learning/nova-learn-feedback.md)** | `scope?`, `since?`, `limit?` | Lists recent learning-level changes (promotions, demotions, deprecations, revivals, generated candidates) in the PKS. |
| **[`nova.learn_generate`](tools/pks-and-learning/nova-learn-generate.md)** | `scope`, `limit?` | Synthesizes a proposed phenomenon interaction playbook from recorded execution trajectories. |
| **[`nova.learn_onboarding_confirm`](tools/pks-and-learning/nova-learn-onboarding-confirm.md)** | `domain`, `paraphrase` | Confirms the learn-mode onboarding for a domain with a paraphrase of its contract, so the onboarding gate stops blocking. |
| **[`nova.learn_onboarding_recall`](tools/pks-and-learning/nova-learn-onboarding-recall.md)** | `domain?` | Re-reads the PKS learn-mode onboarding briefing for a domain without re-triggering the gate. |
| **[`nova.learn_promote`](tools/pks-and-learning/nova-learn-promote.md)** | `scope`, `stableIds?`, `transition?`, `dryRun?` | Evaluates and applies learning-level transitions (promotion, demotion, deprecation, revival) for the PKS entries of one domain. |
| **[`nova.learn_resolve_opportunity`](tools/pks-and-learning/nova-learn-resolve-opportunity.md)** | `opportunityId`, `verdict`, `reason?` | Closes a semantic learning opportunity that Nova raised in a tool result (`pksSemanticLearning`). |
| **[`nova.learn_suggest`](tools/pks-and-learning/nova-learn-suggest.md)** | `scope?`, `limit?`, `mode?`, `targetId?`, `surfaceType?` | Ranks the learning opportunities Nova has observed: patterns worth storing in the PKS and stored phenomena that are drifting. |
| **[`nova.phenomenon_apply`](tools/pks-and-learning/nova-phenomenon-apply.md)** | `scope`, `phenomenonId`, `targetId?`, `maxSteps?`, `timeoutMs?`, `observation?` | Executes a stored PKS phenomenon fast-path interaction sequence directly on the page. |
| **[`nova.pks_deprecate`](tools/pks-and-learning/nova-pks-deprecate.md)** | `scope`, `phenomenonId?`, `hintId?`, `reason?` | Marks an obsolete or broken PKS phenomenon playbook as deprecated. |
| **[`nova.pks_list`](tools/pks-and-learning/nova-pks-list.md)** | `prefix?`, `type?`, `minHealth?`, `trust?`, `serviceCategory?`, `limit?`, `offset?` | Lists the domains that have PKS knowledge, with counts, health and classification, filtered and paginated. |
| **[`nova.pks_patch`](tools/pks-and-learning/nova-pks-patch.md)** | `scope`, `phenomenonId`, `patch` | Applies partial updates or selector refinements to an existing PKS phenomenon playbook. |
| **[`nova.pks_platform_get`](tools/pks-and-learning/nova-pks-platform-get.md)** | `stableId` | Reads one stored platform entry with its pattern templates and aliases. |
| **[`nova.pks_platform_list`](tools/pks-and-learning/nova-pks-platform-list.md)** | *(none)* | Lists supported platform UI frameworks and common component models. |
| **[`nova.pks_platform_seed`](tools/pks-and-learning/nova-pks-platform-seed.md)** | `stableId`, `displayName`, `description?`, `homepageUrl?`, `patterns?`, `aliases?` | Creates or updates a platform entry (for example a cookie-consent vendor) with pattern templates and lookup aliases. |
| **[`nova.pks_upsert_hint`](tools/pks-and-learning/nova-pks-upsert-hint.md)** | `scope`, `domainHint` | Creates or updates a domain hint: CSS selectors that mark ad containers, noise regions or result items on a site. |
| **[`nova.revalidate`](tools/pks-and-learning/nova-revalidate.md)** | `targetId`, `scope?`, `limit?`, `phenomenonId?` | Checks stale PKS phenomena of a domain against the live page in a tab and records the outcome. |

---

## 9. Credentials & Secure Vault

Form auto-fill without leaking plaintext secrets to the LLM context.

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| **[`nova.vault_list`](tools/vault-and-security/nova-vault-list.md)** | `site?` | Lists stored credential entries (site domain, associated usernames, and creation source) without returning passwords. |
| **[`nova.vault_get`](tools/vault-and-security/nova-vault-get.md)** | `site`, `username?`, `entryId?` | Retrieves metadata and account identifiers for a stored vault entry, resolving username ambiguity without exposing password credentials. |
| **[`nova.vault_card_delete`](tools/vault-and-security/nova-vault-card-delete.md)** | `cardId`, `approvalWaitMinutes?` | Deletes a stored payment card. |
| **[`nova.vault_card_fill`](tools/vault-and-security/nova-vault-card-fill.md)** | `targetId?`, `cardId?`, `fields?`, `submit?`, `orderTotal?` *(upcoming, not published yet)*, `approvalWaitMinutes?`, `agentId?` | Fills a stored payment card into a checkout form, including card fields inside an embedded payment frame of another site. |
| **[`nova.vault_card_list`](tools/vault-and-security/nova-vault-card-list.md)** | *(none)* | Lists the payment cards stored in Nova without their numbers. |
| **[`nova.vault_card_set`](tools/vault-and-security/nova-vault-card-set.md)** | `cardId?`, `label?`, `holder?`, `number?`, `expMonth?`, `expYear?`, `cvc?`, `removeCvc?`, `approvalWaitMinutes?` | Adds a payment card to Nova or changes a stored one. |
| **[`nova.vault_card_submit`](tools/vault-and-security/nova-vault-card-submit.md)** | `targetId?`, `agentId?` | Clicks the pay button that was registered with a card fill and approved by the user. |
| **[`nova.purchase_budget_status`](tools/vault-and-security/nova-purchase-budget-status.md)** | *(none)* | Shows the purchase budget the user set for agents: whether buying on their own is switched on, the currency, and how much is left. |
| **[`nova.vault_prepare_fill`](tools/vault-and-security/nova-vault-prepare-fill.md)** | `site`, `targetId?`, `username?`, `entryId?` | Prepares stored credentials from the secure Vault for automated form-filling, returning an ephemeral, origin-bound, and single-use `SecretRef` token instead of the raw password string. |
| **[`nova.type_selector_secret`](tools/vault-and-security/nova-type-selector-secret.md)** | `selector`, `secretRef`, `targetId?`, `clear?` | Types a vault password into a target form field using an ephemeral `SecretRef` token, setting the value through the field's native value setter and dispatching input/change events, without exposing plaintext secrets to the agent. |
| **[`nova.secret_set`](tools/vault-and-security/nova-secret-set.md)** | `name`, `value`, `scope`, `workspaceId?` | Stores an encrypted secret (such as API keys, tokens, or private credentials) into Nova's user-managed secure store with Windows DPAPI encryption. |
| **[`nova.secret_list`](tools/vault-and-security/nova-secret-list.md)** | `scope?`, `workspaceId?`, `limit?`, `offset?` | Lists registered secret names, scopes, and association identifiers from Nova's user-managed keystore without disclosing secret values. |
| **[`nova.secret_delete`](tools/vault-and-security/nova-secret-delete.md)** | `name`, `scope`, `workspaceId?` | Deletes an encrypted environment variable or API key secret from the DPAPI store. |
| **[`nova.vault_delete`](tools/vault-and-security/nova-vault-delete.md)** | `id` | Deletes a stored website login credential entry from the encrypted vault. |
| **[`nova.vault_set`](tools/vault-and-security/nova-vault-set.md)** | `site`, `username`, `password?`, `passwordFromFile?` *(upcoming, not published yet)*, `passwordFileEntry?` *(upcoming, not published yet)*, `createdBy?` | Stores or updates a username and password login credential in the encrypted vault. |

---

## 10. Terminal Workspaces & Headless CLI

Isolated pseudo-terminals (ConPTY), command execution streams, terminal dock control, and session persistence.

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| **[`nova.terminal_open`](tools/terminal-ops/nova-terminal-open.md)** | `shell?`, `cwd?`, `cols?`, `rows?`, `agentId?` | Opens a new agent-owned PowerShell session in an isolated working directory and returns its unique sessionId. |
| **[`nova.terminal_list`](tools/terminal-ops/nova-terminal-list.md)** | `agentId?` | Lists all open agent-owned terminal sessions with status, shell type, and exit codes. |
| **[`nova.terminal_read`](tools/terminal-ops/nova-terminal-read.md)** | `sessionId`, `maxBytes?`, `agentId?` | Reads the recent raw output tail of a terminal session scrollback buffer. |
| **[`nova.terminal_write`](tools/terminal-ops/nova-terminal-write.md)** | `sessionId`, `data`, `agentId?` | Writes raw characters to the session stdin without appending an implicit newline. |
| **[`nova.terminal_send_key`](tools/terminal-ops/nova-terminal-send-key.md)** | `sessionId`, `key`, `agentId?` | Sends a named control key or key combination to the active terminal session. |
| **[`nova.terminal_close`](tools/terminal-ops/nova-terminal-close.md)** | `sessionId`, `agentId?` | Terminates an agent-owned terminal session and cleans up its process tree and temporary directory. |
| **[`nova.terminal_run_command`](tools/terminal-ops/nova-terminal-run-command.md)** | `sessionId`, `command`, `timeoutSeconds?`, `agentId?` | Executes a single command line in an existing session and waits synchronously for its completion. |
| **[`nova.terminal_get_state`](tools/terminal-ops/nova-terminal-get-state.md)** | `sessionId`, `agentId?` | Queries lifecycle status, working directory, and exit code for a specific session. |
| **[`nova.terminal_dock_get_state`](tools/terminal-ops/nova-terminal-dock-get-state.md)** | *(none)* | Reads the presentation state of the visible terminal dock in the Nova application shell. |
| **[`nova.terminal_dock_set_state`](tools/terminal-ops/nova-terminal-dock-set-state.md)** | `state` | Sets the visual presentation of the Nova terminal dock to expanded, collapsed, or hidden. |
| **[`nova.terminal_settings_get`](tools/terminal-ops/nova-terminal-settings-get.md)** | *(none)* | Reads terminal appearance settings and reports why ANSI colour output is enabled or disabled. |
| **[`nova.terminal_settings_set`](tools/terminal-ops/nova-terminal-settings-set.md)** | `theme?`, `fontSize?`, `programColors?` | Updates terminal appearance settings such as color theme, font size, and program color rules. |

---

## 11. Downloads Management & Queue Control

Download tracking, pause/resume, security prompt resolution, and directory management.

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| **[`nova.downloads_list`](tools/downloads/nova-downloads-list.md)** | `id?`, `status?`, `limit?`, `offset?` | Lists recent downloads tracked by the browser with status, progress, speed, and error categorization. |
| **[`nova.downloads_wait`](tools/downloads/nova-downloads-wait.md)** | `id?`, `sinceMs?`, `timeoutMs?`, `resumable?` | Blocks until downloads reach a terminal state (completed, failed, or cancelled) and returns disk file paths. |
| **[`nova.wait_continue`](tools/downloads/nova-wait-continue.md)** | `watchId`, `timeoutMs?` | Continues a wait that a wait tool started with `resumable=true`, keeping everything the wait already knew. |
| **[`nova.wait_cancel`](tools/downloads/nova-wait-cancel.md)** | `watchId` | Ends a resumable wait that is no longer needed. |
| **[`nova.exports`](tools/downloads/nova-exports.md)** | `action?`, `path?`, `isWorkingFile?`, `query?`, `includeWorkingFiles?`, `limit?` | Lists the finished files Nova and its agents made, or shows the user a file the agent made itself. |
| **[`nova.downloads_cancel`](tools/downloads/nova-downloads-cancel.md)** | `id` | Cancels an active in-progress or queued download by ID. |
| **[`nova.downloads_cancel_all`](tools/downloads/nova-downloads-cancel-all.md)** | *(none)* | Cancels every non-terminal download currently queued, in progress, or paused. |
| **[`nova.downloads_pause`](tools/downloads/nova-downloads-pause.md)** | `id` | Pauses an active WebView2-native download by ID. |
| **[`nova.downloads_pause_all`](tools/downloads/nova-downloads-pause-all.md)** | *(none)* | Pauses all in-progress WebView2-native downloads that support pausing. |
| **[`nova.downloads_resume`](tools/downloads/nova-downloads-resume.md)** | `id` | Resumes a paused live WebView2-native download by ID. |
| **[`nova.downloads_resume_all`](tools/downloads/nova-downloads-resume-all.md)** | *(none)* | Resumes all paused downloads, and interrupted ones that can continue where they stopped, when their underlying WebView2 operation supports resumption. |
| **[`nova.downloads_retry`](tools/downloads/nova-downloads-retry.md)** | `id` | Retries a failed download by re-navigating to its original URL. |
| **[`nova.downloads_open_file`](tools/downloads/nova-downloads-open-file.md)** | `id` | Opens a completed download using the operating system default application. |
| **[`nova.downloads_open_folder`](tools/downloads/nova-downloads-open-folder.md)** | `id` | Reveals the downloaded file in Windows Explorer with the item selected. |
| **[`nova.downloads_preview`](tools/downloads/nova-downloads-preview.md)** | `id?`, `path?`, `fitToData?` | Opens a completed download inline in a new browser tab using a secure file:// URL. |
| **[`nova.downloads_clear`](tools/downloads/nova-downloads-clear.md)** | `filter?` | Clears terminal download history from the UI and persistent storage. |
| **[`nova.downloads_auto_open_get`](tools/downloads/nova-downloads-auto-open-get.md)** | *(none)* | Retrieves the list of file extensions configured to open automatically upon download completion. |
| **[`nova.downloads_auto_open_set`](tools/downloads/nova-downloads-auto-open-set.md)** | `extensions` | Bulk-replaces the list of file extensions that auto-open with the OS default application. |

---

## 12. Desktop Notifications & Alerts

Native OS notification dispatch, unread inbox management, and per-origin notification permissions.

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| **[`nova.notifications_send`](tools/notifications/nova-notifications-send.md)** | `sourceKind`, `title`, `body?`, `tag?`, `targetId?`, `sandboxId?`, `urgent?`, `iconPath?`, `imagePath?`, `actionButtonLabel?`, `reply?`, `wake?`, `checkpoint?`, `context?`, `followUpOf?`, `needsUser?` *(upcoming, not published yet)* | Dispatches a host-authored Windows toast notification and persists it to the Nova notification inbox. |
| **[`nova.notifications_list`](tools/notifications/nova-notifications-list.md)** | `sourceKind?`, `origin?`, `unreadOnly?`, `includeDismissed?`, `limit?`, `offset?`, `tag?`, `targetId?` | Queries the Nova notification inbox with filtering by source, website origin, and read status. |
| **[`nova.notifications_get`](tools/notifications/nova-notifications-get.md)** | `notificationId` | Retrieves complete metadata and payload for a single notification by ID. |
| **[`nova.notifications_unread_count`](tools/notifications/nova-notifications-unread-count.md)** | *(none)* | Returns the count of unread, non-dismissed notifications currently in the inbox. |
| **[`nova.notifications_mark_read`](tools/notifications/nova-notifications-mark-read.md)** | `notificationId` | Marks a notification as read without dismissing it from the inbox. |
| **[`nova.notifications_dismiss`](tools/notifications/nova-notifications-dismiss.md)** | `notificationId` | Dismisses a notification, hiding it from the default inbox view. |
| **[`nova.notifications_clear`](tools/notifications/nova-notifications-clear.md)** | `sourceKind?`, `olderThanDays?` | Bulk-dismisses notifications matching source or age criteria. |
| **[`nova.notifications_open`](tools/notifications/nova-notifications-open.md)** | `notificationId` | Navigates to the originating tab, website, or resource referenced by a notification. |
| **[`nova.notifications_permissions_list`](tools/notifications/nova-notifications-permissions-list.md)** | `mode?`, `origin?`, `limit?`, `offset?` | Lists website origin notification permissions and reports the effective global default. |
| **[`nova.notifications_permission_set`](tools/notifications/nova-notifications-permission-set.md)** | `origin`, `mode` | Configures notification permission (Ask, Allow, or Deny) for a specific website origin. |
| **[`nova.notifications_permission_default_set`](tools/notifications/nova-notifications-permission-default-set.md)** | `mode` | Sets the global website notification permission default (Ask, Allow, or Deny). |

---

## 13. Device Emulation & Responsive Testing

Mobile viewport simulation, touch event emulation, user agent overriding, and dark mode toggles.

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| **[`nova.device_diagnostics`](tools/device-emulation/nova-device-diagnostics.md)** | `targetId?`, `detail?` | Checks whether every layer of a tab - the page, its embedded frames of other sites and its workers - sees the same device, and the device you asked Nova to emulate. |
| **[`nova.emulation_use_device`](tools/device-emulation/nova-emulation-use-device.md)** | `device`, `targetId?`, `identity?` | Applies a named device preset (viewport, DPR, touch capabilities, and user agent) in a single atomic call. |
| **[`nova.emulation_set_device_metrics`](tools/device-emulation/nova-emulation-set-device-metrics.md)** | `width`, `height`, `targetId?`, `deviceScaleFactor?`, `mobile?` | Overrides the viewport dimensions, device scale factor (DPR), and mobile layout behavior for a tab. |
| **[`nova.emulation_clear_device_metrics`](tools/device-emulation/nova-emulation-clear-device-metrics.md)** | `targetId?`, `all?` | Clears viewport device metrics overrides, restoring normal window-sized rendering. |
| **[`nova.emulation_set_user_agent`](tools/device-emulation/nova-emulation-set-user-agent.md)** | `targetId?`, `userAgent?`, `acceptLanguage?`, `platform?`, `identifyAsAgent?` | Overrides the HTTP User-Agent header, navigator.userAgent, and client hints for a tab. |
| **[`nova.emulation_set_touch`](tools/device-emulation/nova-emulation-set-touch.md)** | `enabled`, `targetId?`, `maxTouchPoints?` | Enables or disables touch event simulation and sets the maximum touch points reported by the browser. |
| **[`nova.emulation_set_media`](tools/device-emulation/nova-emulation-set-media.md)** | `targetId?`, `colorScheme?`, `reducedMotion?`, `forcedColors?`, `contrast?`, `media?`, `pageVisibility?` | Emulates CSS media features like dark mode, reduced motion, high contrast, and print media. |
| **[`nova.emulation_clear_media`](tools/device-emulation/nova-emulation-clear-media.md)** | `targetId?` | Clears all emulated CSS media features, reverting to host system theme and display settings. |
| **[`nova.emulation_set_locale`](tools/device-emulation/nova-emulation-set-locale.md)** | `targetId?`, `locale?`, `timezone?`, `latitude?`, `longitude?`, `accuracy?` | Emulates browser locale, timezone, and geolocation coordinates for testing localized content. |
| **[`nova.emulation_set_clock`](tools/device-emulation/nova-emulation-set-clock.md)** | `targetId?`, `time?`, `advanceMs?`, `paused?`, `clear?` | Sets the date and time a page sees, and fast-forwards it with its timers, for testing countdowns, midnight changes and deadlines. |
| **[`nova.emulation_clear_locale`](tools/device-emulation/nova-emulation-clear-locale.md)** | `targetId?` | Clears all locale, timezone, and geolocation overrides, reverting to host system settings. |
| **[`nova.emulation_set_viewport_frame`](tools/device-emulation/nova-emulation-set-viewport-frame.md)** | `enabled?`, `color?` | Configures the visual outline rendered around an emulated device viewport in the host UI. |

---

## 14. External MCP Servers & Site-Provided Automation

Registering, running, and dynamically calling secondary MCP servers through Nova's unified host.

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| **[`nova.external_servers`](tools/external-mcp/nova-external-servers.md)** | *(none)* | Lists all configured external MCP servers with runtime status, health, and tool count. |
| **[`nova.external_server_add`](tools/external-mcp/nova-external-server-add.md)** | `displayName`, `transport`, `command?`, `args?`, `cwd?`, `env?`, `endpointUrl?`, `authMode?`, `bearerToken?`, `headers?`, `enabled?`, `autoConnect?`, `autoStart?`, `restartOnCrash?`, `allowedTools?`, `numericRequestIds?`, `startupTimeoutMs?` | Registers a new external MCP server with stdio, HTTP, or SSE transport. |
| **[`nova.external_server_update`](tools/external-mcp/nova-external-server-update.md)** | `serverKey`, `displayName?`, `command?`, `args?`, `cwd?`, `env?`, `endpointUrl?`, `authMode?`, `bearerToken?`, `headers?`, `enabled?`, `autoConnect?`, `autoStart?`, `restartOnCrash?`, `allowedTools?`, `numericRequestIds?`, `startupTimeoutMs?` | Updates configuration, environment variables, or transport settings of an existing server. |
| **[`nova.external_server_remove`](tools/external-mcp/nova-external-server-remove.md)** | `serverKey` | Deletes an external MCP server registration, stopping it if running. |
| **[`nova.external_server_start`](tools/external-mcp/nova-external-server-start.md)** | `serverKey` | Launches an external MCP server, runs initialize handshake, and discovers available tools. |
| **[`nova.external_server_stop`](tools/external-mcp/nova-external-server-stop.md)** | `serverKey`, `force?` | Stops a running external MCP server gracefully with force-kill fallback. |
| **[`nova.external_server_logs`](tools/external-mcp/nova-external-server-logs.md)** | `serverKey`, `lines?` | Reads recent stderr log lines captured from an external MCP server process, plus the server's connection history (transport events). |
| **[`nova.external_tools`](tools/external-mcp/nova-external-tools.md)** | `serverKey`, `includeSchema?`, `refresh?` | Lists all tools available on an external MCP server, with optional full inputSchema. |
| **[`nova.external_tool_call`](tools/external-mcp/nova-external-tool-call.md)** | `serverKey`, `toolName`, `arguments?`, `timeoutMs?` | Invokes a specific tool on a connected external MCP server and returns the raw response. |
| **[`nova.external_server_import`](tools/external-mcp/nova-external-server-import.md)** | `source`, `filePath?`, `serverName?`, `autoStart?` | Imports MCP server definitions from Claude Desktop, VS Code, Claude Code, or JSON config files. |
| **[`nova.site_mcp_inspect`](tools/external-mcp/nova-site-mcp-inspect.md)** | `domain` | Inspects a discovered MCP server from cached discovery metadata (identity, transport, auth status). |
| **[`nova.site_mcp_connect_request`](tools/external-mcp/nova-site-mcp-connect-request.md)** | `domain` | Requests an authenticated OAuth 2.1 connection to a website's discovered MCP server. |
| **[`nova.site_discovery_get`](tools/external-mcp/nova-site-discovery-get.md)** | `domain` | Retrieves cached MCP and AI discovery probe results for a domain without network traffic. |
| **[`nova.site_discovery_probe`](tools/external-mcp/nova-site-discovery-probe.md)** | `url`, `forceRefresh?` | Probes a website for modern AI and MCP discovery endpoints (llms.txt, /.well-known/mcp.json, A2A). |

---

## 15. Proxy Routing & Network Interception

Proxy profile management, authentication, traffic redirection, and CDP network request/response interception.

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| **[`nova.network_intercept_add`](tools/proxy-and-network/nova-network-intercept-add.md)** | `urlPattern`, `targetId?`, `methods?`, `action?`, `errorReason?`, `status?`, `body?`, `bodyPath?`, `contentType?`, `headers?`, `requestHeaders?`, `removeRequestHeaders?`, `rewriteUrl?`, `setMethod?`, `setBody?`, `responseHeaders?`, `removeResponseHeaders?`, `setResponseStatus?`, `setResponseBody?`, `delayMs?`, `ttlMs?`, `maxHits?`, `note?` | Deposits a CDP network interception rule to mock responses, inject delays, modify headers, or fail requests. |
| **[`nova.network_intercept_clear`](tools/proxy-and-network/nova-network-intercept-clear.md)** | `targetId?`, `ruleId?` | Disarms network interception rules: by rule ID, by tab ID, or globally across the entire browser. |
| **[`nova.network_intercept_list`](tools/proxy-and-network/nova-network-intercept-list.md)** | `targetId?` | Lists currently armed network interception rules with remaining hit budgets and expiration timers. |
| **[`nova.tab_protect`](tools/proxy-and-network/nova-tab-protect.md)** | `mode`, `targetId?`, `blockUrls?`, `maxBlocked?` | Write protection for one tab: click through a live page without changing anything. |
| **[`nova.network_replay`](tools/proxy-and-network/nova-network-replay.md)** | `agentId?`, `action?`, `replayId?`, `url?`, `method?`, `headers?`, `body?`, `bodyBase64?`, `timeoutMs?`, `maxResponseBytes?`, `compareTo?`, `adoptSessionFrom?` | Targeted HTTP request repeater for replaying, editing, and comparing network payloads out-of-band. |
| **[`nova.proxy_create`](tools/proxy-and-network/nova-proxy-create.md)** | `name`, `host`, `port`, `protocol?`, `bypassList?`, `username?`, `enabled?`, `isGlobalDefault?` | Creates a new proxy profile with host, port, protocol, and optional credentials. |
| **[`nova.proxy_disconnect`](tools/proxy-and-network/nova-proxy-disconnect.md)** | `targetId` | Manually disconnects the proxy for a target scope, blocking all HTTP(S) traffic as an emergency kill switch. |
| **[`nova.proxy_list`](tools/proxy-and-network/nova-proxy-list.md)** | *(none)* | Lists all configured proxy profiles with connection settings, protocols, and sandbox bindings. |
| **[`nova.proxy_log`](tools/proxy-and-network/nova-proxy-log.md)** | `maxLines?` | Reads recent redacted proxy routing and diagnostic log entries from disk. |
| **[`nova.proxy_reconnect`](tools/proxy-and-network/nova-proxy-reconnect.md)** | `targetId` | Reconnects a disconnected proxy and verifies connectivity before unblocking network traffic. |
| **[`nova.proxy_remove`](tools/proxy-and-network/nova-proxy-remove.md)** | `profileId` | Deletes a proxy profile and resets any sandbox bindings back to the global default. |
| **[`nova.proxy_set_password`](tools/proxy-and-network/nova-proxy-set-password.md)** | `profileId`, `password?` | Stores or clears encrypted proxy authentication credentials using Windows DPAPI. |
| **[`nova.proxy_status`](tools/proxy-and-network/nova-proxy-status.md)** | `profileId?`, `targetId?` | Queries real-time connectivity status, latency, and external IP for a proxy profile. |
| **[`nova.proxy_switch`](tools/proxy-and-network/nova-proxy-switch.md)** | `profileId?`, `sandboxId?`, `mode?` | Dynamically switches the active proxy for global tabs or a specific sandbox without restarting Nova. |
| **[`nova.proxy_test`](tools/proxy-and-network/nova-proxy-test.md)** | `profileId`, `probeUrl?` | Executes an active network diagnostic probe through a proxy profile to verify connectivity and external IP. |
| **[`nova.proxy_update`](tools/proxy-and-network/nova-proxy-update.md)** | `profileId`, `name?`, `protocol?`, `host?`, `port?`, `bypassList?`, `username?`, `enabled?`, `isGlobalDefault?` | Updates host, port, protocol, or bypass list of an existing proxy profile. |
| **[`nova.net_probe`](tools/proxy-and-network/nova-net-probe.md)** | `host`, `tcpPorts?`, `httpProxyConnect?`, `timeoutMs?` | Checks from this PC which TCP ports of a host are reachable, and whether an HTTP proxy there opens a CONNECT tunnel. |
| **[`nova.net_dns`](tools/proxy-and-network/nova-net-dns.md)** | `name`, `types?`, `resolvers?`, `transport?`, `timeoutMs?`, `checks?`, `dkimSelectors?`, `candidateNameservers?` | Looks up DNS records like `dig` or `nslookup`, compares several resolvers, and says what the answers mean. |
| **[`nova.net_ping`](tools/proxy-and-network/nova-net-ping.md)** | `host`, `method?`, `port?`, `count?`, `intervalMs?`, `route?`, `maxHops?`, `packetSize?`, `dontFragment?`, `mtuDiscovery?`, `timeoutMs?`, `family?`, `includeProbes?` | Ping, traceroute in rounds (like mtr or PingPlotter), TCP ping and a Path-MTU check from this PC, with findings that say what the numbers mean. |
| **[`nova.net_monitor_start`](tools/proxy-and-network/nova-net-monitor-start.md)** | `host?`, `deviceId?`, `method?`, `port?`, `route?`, `intervalMs?`, `timeoutMs?`, `payloadBytes?`, `profile?`, `thresholds?`, `label?`, `monitorId?` | Starts a long-term connection monitor (like PingPlotter or Smokeping) that keeps measuring while Nova runs, or resumes a paused one. |
| **[`nova.net_monitor_stop`](tools/proxy-and-network/nova-net-monitor-stop.md)** | `monitorId` | Pauses a network monitor; its measurements stay. |
| **[`nova.net_monitor_delete`](tools/proxy-and-network/nova-net-monitor-delete.md)** | `monitorId` | Deletes a network monitor with everything it measured. |
| **[`nova.net_monitor_list`](tools/proxy-and-network/nova-net-monitor-list.md)** | `monitorId?` | Lists the network monitors with their state, open events, the last 15 minutes, disk size and the free probe budget. |
| **[`nova.net_monitor_report`](tools/proxy-and-network/nova-net-monitor-report.md)** | `monitorId`, `last?`, `from?`, `to?`, `format?`, `maxPoints?` | What a network monitor measured over a window: probe success, reachability and coverage kept apart, percentiles, RTT variation, gaps with their reason, outages and other events with their probable location and, with a route, every hop. |
| **[`nova.net_scan`](tools/proxy-and-network/nova-net-scan.md)** | `targets`, `portSets?`, `ports?`, `discovery?`, `probes?`, `snmpCredentialRef?`, `timeoutMs?`, `parallel?`, `discoveryWindowMs?`, `timeBudgetSeconds?`, `waitSeconds?` | Scans a network from this PC: finds the devices in a range, checks which TCP ports answer, and names what each device probably is, with the evidence behind it. |
| **[`nova.net_scan_status`](tools/proxy-and-network/nova-net-scan-status.md)** | `scanId?` | Shows the progress or the result of a `nova.net_scan` job, or lists the scans of this Nova session and the latest stored scans. |
| **[`nova.net_scan_stop`](tools/proxy-and-network/nova-net-scan-stop.md)** | `scanId` | Stops a running `nova.net_scan` and returns what it found so far. |
| **[`nova.net_devices`](tools/proxy-and-network/nova-net-devices.md)** | `deviceId?`, `class?`, `port?`, `presence?`, `subnet?`, `newSince?`, `query?`, `limit?`, `fromScanId?`, `toScanId?` | Reads Nova's network inventory: every device `nova.net_scan` has found, with what it is, its addresses and open ports, and whether it was seen lately. Also compares two stored scans. |
| **[`nova.net_devices_update`](tools/proxy-and-network/nova-net-devices-update.md)** | `deviceId`, `label?`, `note?`, `forget?` | Gives a device of the network inventory a name and a note, or forgets it. |
| **[`nova.tls_inspect`](tools/proxy-and-network/nova-tls-inspect.md)** | `url?`, `targetId?`, `checks?`, `checkHosts?`, `ctDomain?`, `maxCtEntries?`, `includePem?` | Inspects the TLS certificate and server configuration of one host in depth: full chain, names, purpose, validation level, protocol and cipher support, HSTS and Certificate Transparency subdomains. |

---

## 16. Site Crawler & URL Discovery Index

Broad-surface website crawling, URL indexing, sitemap verification, and discovery probes.

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| **[`nova.crawl_start`](tools/crawler-and-discovery/nova-crawl-start.md)** | `startUrl`, `agentId?`, `targetId?`, `url?`, `maxDepth?`, `maxPages?`, `sameDomainOnly?`, `sameScopeOnly?`, `urlPattern?`, `excludePattern?`, `extractContent?`, `contentMode?`, `contentSelector?`, `excludeSelectors?`, `extractMetadata?`, `settleTimeMs?`, `pageDelayMs?`, `validateLinks?`, `maxConsecutiveErrors?`, `backoffStrategy?`, `maxBackoffMs?`, `captureScreenshots?`, `screenshotFormat?`, `screenshotQuality?`, `screenshotMaxWidth?`, `screenshotMaxHeight?`, `screenshotHighlight?`, `respectRobotsTxt?`, `useSitemap?`, `parallel?`, `taskInstanceId?`, `customScript?`, `customScriptTimeoutMs?`, `crawlMode?`, `deltaMode?` | Starts a background breadth-first search (BFS) crawl from a root URL using isolated hidden WebViews. |
| **[`nova.crawl_status`](tools/crawler-and-discovery/nova-crawl-status.md)** | `crawlId`, `agentId?`, `outputDetail?` | Checks the live progress, active phase, and error metrics of a background crawl job. |
| **[`nova.crawl_results`](tools/crawler-and-discovery/nova-crawl-results.md)** | `crawlId`, `agentId?`, `offset?`, `limit?`, `filter?`, `sortBy?`, `sortOrder?`, `sinceSequence?`, `screenshotDetail?`, `outputDetail?`, `maxTextChars?`, `minConfidence?`, `summary?` | Retrieves paginated page details, extracted text, metadata, and screenshots from a crawl job. |
| **[`nova.crawl_stop`](tools/crawler-and-discovery/nova-crawl-stop.md)** | `crawlId`, `agentId?` | Requests cancellation of an active crawl job, safely draining in-flight workers. |
| **[`nova.crawl_update`](tools/crawler-and-discovery/nova-crawl-update.md)** | `crawlId`, `agentId?`, `maxPages?`, `maxDepth?`, `pageDelayMs?`, `settleTimeMs?`, `parallel?`, `burstSize?`, `burstDelayMs?`, `urlPattern?`, `excludePattern?`, `paused?`, `maxConsecutiveErrors?`, `backoffStrategy?`, `maxBackoffMs?` | Dynamically modifies parameters (rate limits, filters, depth, pauses) of an active crawl mid-flight. |
| **[`nova.crawl_verify`](tools/crawler-and-discovery/nova-crawl-verify.md)** | `urls`, `agentId?`, `targetId?`, `extractContent?`, `contentMode?`, `contentSelector?`, `excludeSelectors?`, `extractMetadata?`, `settleTimeMs?`, `pageDelayMs?`, `parallel?`, `burstSize?`, `burstDelayMs?`, `maxConsecutiveErrors?`, `backoffStrategy?`, `maxBackoffMs?`, `captureScreenshots?`, `screenshotFormat?`, `screenshotQuality?`, `screenshotMaxWidth?`, `screenshotMaxHeight?`, `screenshotHighlight?`, `taskInstanceId?`, `customScript?`, `customScriptTimeoutMs?`, `waitFor?`, `assert?`, `renderMode?`, `viewportMode?`, `readOnlyPopover?`, `research?` | Performs targeted, non-traversal verification and DOM extraction against a specific list of URLs. |
| **[`nova.crawl_history`](tools/crawler-and-discovery/nova-crawl-history.md)** | `agentId?`, `ownerAgentId?`, `scopeKey?`, `status?`, `taskInstanceId?`, `limit?` | Lists past crawl jobs and high-level summaries from the persistent crawler database. |
| **[`nova.crawl_diff`](tools/crawler-and-discovery/nova-crawl-diff.md)** | `oldCrawlId`, `newCrawlId`, `agentId?`, `includeUnchanged?`, `limit?` | Compares two completed crawls of the same site to detect added, removed, or modified pages. |
| **[`nova.crawl_links`](tools/crawler-and-discovery/nova-crawl-links.md)** | `targetId?`, `urlPattern?`, `sameDomainOnly?`, `sameScopeOnly?`, `includeText?`, `deep?` | Instantly extracts and classifies all hyperlinks from an existing active browser tab. |
| **[`nova.site_urls`](tools/crawler-and-discovery/nova-site-urls.md)** | `agentId?`, `domain?`, `scopeKey?`, `origin?`, `pathPrefix?`, `includeStale?`, `includeDead?`, `limit?` | Queries the persistent Site-URL-Index for known endpoints, utility scores, and route candidates. |
| **[`nova.site_urls_report`](tools/crawler-and-discovery/nova-site-urls-report.md)** | `reports`, `agentId?` | Reports live navigation observations (new pages, 404s, redirects) to the Site-URL-Index. |
| **[`nova.discovery_reset_scope`](tools/crawler-and-discovery/nova-discovery-reset-scope.md)** | `agentId?`, `domain?`, `scopeKey?`, `origin?` | Destructively clears all persisted crawl history, results, and URL indexes for a site scope. |
| **[`nova.explore_surface`](tools/crawler-and-discovery/nova-explore-surface.md)** | `mode`, `targetId`, `executionSurface`, `guardProfile`, `agentId?`, `expectedUrl?`, `routeId?`, `stability?`, `discover?`, `activate?`, `close?`, `hover?` | Discovers interactive UI triggers (buttons, tabs, accordions) and activates them to reveal hidden DOM. |

---

## 17. Session Tracing & DOM Event Recording

Network HAR capture, user interaction timelines, DOM change snapshots, and replay verification.

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| **[`nova.session_record_start`](tools/session-recording/nova-session-record-start.md)** | `tabId`, `ttlMs?`, `continuousDays?`, `purpose?`, `continueFrom?`, `scope?`, `autoResume?`, `storageLimitMb?`, `passiveNetworkOnly?`, `redact?`, `maxBodyBytes?`, `permissionClasses?` | Initiates encrypted background recording of CDP network, DOM mutations, console logs, and user interactions on a tab. |
| **[`nova.session_record_stop`](tools/session-recording/nova-session-record-stop.md)** | `recordingId`, `reason?` | Stops an active session recording, flushes buffered events, and finalizes the encrypted artifact with a per-stream SHA-256 integrity manifest. |
| **[`nova.session_record_status`](tools/session-recording/nova-session-record-status.md)** | `recordingId?`, `verify?` | Returns the live state, start/expiry timestamps, tab/sandbox binding, and granted permission classes of a recording. |
| **[`nova.session_record_extend`](tools/session-recording/nova-session-record-extend.md)** | `recordingId`, `additionalMs?`, `additionalDays?` | Extends an active recording’s time-to-live (TTL) to prevent premature expiration during long workflows. |
| **[`nova.session_record_query`](tools/session-recording/nova-session-record-query.md)** | `recordingId?`, `redact?`, `urlMatch?`, `method?`, `mimeType?`, `statusGte?`, `statusLte?`, `sinceMs?`, `untilMs?`, `hasBody?`, `vaultMatched?`, `limit?`, `outcome?`, `search?`, `groupBy?`, `compareWith?`, `compareSinceMs?`, `compareUntilMs?`, `baseline?`, `includeValues?`, `timeline?`, `site?`, `sandbox?`, `days?`, `format?`, `kind?`, `operationParams?` | Queries the complete CDP network stream of a finalized recording with rich filters (URL regex, status, headers). |
| **[`nova.session_record_get_entry`](tools/session-recording/nova-session-record-get-entry.md)** | `recordingId`, `requestId`, `redact?`, `includeBody?` | Retrieves the complete event timeline, headers, and decoded payload for a single CDP request ID. |
| **[`nova.session_record_events`](tools/session-recording/nova-session-record-events.md)** | `recordingId`, `stream`, `limit?`, `redact?` | Decrypts and streams generic event logs (console, errors, lifecycle, IndexedDB) from a recording. |
| **[`nova.session_record_interactions`](tools/session-recording/nova-session-record-interactions.md)** | `recordingId`, `source?`, `type?`, `targetSelectorMatch?`, `sinceMs?`, `untilMs?`, `limit?`, `includeRequests?`, `windowMs?` | Reads the chronological interaction timeline (clicks, typing, form submits) from a recording. |
| **[`nova.session_record_snapshot_dom`](tools/session-recording/nova-session-record-snapshot-dom.md)** | `recordingId?`, `tabId?`, `selector?`, `fullPage?` | Triggers a fresh encrypted DOM snapshot on an active live recording bound to a tab. |
| **[`nova.session_record_dom_snapshot`](tools/session-recording/nova-session-record-dom-snapshot.md)** | `recordingId`, `snapshotId`, `asText?` | Retrieves and decrypts a previously stored DOM snapshot HTML payload by snapshot ID. |
| **[`nova.session_record_export`](tools/session-recording/nova-session-record-export.md)** | `recordingId`, `redact?`, `format?`, `moreRecordingIds?`, `title?`, `note?`, `sinceMs?`, `untilMs?` | Decodes a finalized encrypted recording to plaintext files on disk for debugging or archival. |
| **[`nova.session_record_purge`](tools/session-recording/nova-session-record-purge.md)** | `target?`, `olderThanDays?`, `sandbox?`, `site?`, `all?` | Destructively deletes finalized session recordings older than a specified day threshold. |
| **[`nova.session_reset_screenshot_budget`](tools/session-recording/nova-session-reset-screenshot-budget.md)** | *(none)* | Resets the session screenshot budget counter to allow fresh visual captures. |
| **[`nova.traces_list`](tools/session-recording/nova-traces-list.md)** | `limit?`, `status?` | Lists recent host operation traces with execution timing, phases, and outcome status for debugging. |

---

## 18. Connectors, Mail & File Transfer

IMAP/SMTP email client automation, EML exports, SFTP/FTP server operations, and credential access grants.

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| **[`nova.connector_create`](tools/connectors-and-mail/nova-connector-create.md)** | `displayName`, `type`, `username?`, `password?`, `passwordFromVault?`, `passwordFromFile?` *(upcoming, not published yet)*, `passwordFileEntry?` *(upcoming, not published yet)*, `authMode?`, `privateKeyPath?`, `keyPassphrase?`, `imapHost?`, `imapPort?`, `imapSecurity?`, `imapAllowInvalidCertificate?`, `webInterfaceUrl?`, `note?`, `signatureText?`, `signatureHtml?`, `smtpHost?`, `smtpPort?`, `smtpSecurity?`, `smtpAllowInvalidCertificate?`, `host?`, `port?`, `targets?`, `snmpVersion?`, `snmpSecurityLevel?`, `snmpAuthProtocol?`, `snmpPrivProtocol?`, `security?`, `allowInsecure?` | Creates an E-Mail account (IMAP/SMTP) or remote server connection (SFTP/FTP). |
| **[`nova.connector_list`](tools/connectors-and-mail/nova-connector-list.md)** | `type?` | Lists configured E-Mail accounts and remote file transfer server connections. |
| **[`nova.connector_history`](tools/connectors-and-mail/nova-connector-history.md)** | `profileId`, `since?`, `until?`, `agentId?`, `limit?` | Shows what agents did on a server through Nova: every writing SSH, SFTP, FTP and database call, newest first. |
| **[`nova.connector_probe`](tools/connectors-and-mail/nova-connector-probe.md)** | `profileId`, `databaseId?`, `depth?`, `includeTranscript?`, `allowInsecure?`, `unattended?` | Diagnoses a configured mail account or SFTP/FTP server: reachability, TLS, server identity, features and limits, read-only. |
| **[`nova.connector_update`](tools/connectors-and-mail/nova-connector-update.md)** | `id`, `displayName?`, `username?`, `password?`, `passwordFromVault?`, `passwordFromFile?` *(upcoming, not published yet)*, `passwordFileEntry?` *(upcoming, not published yet)*, `authMode?`, `privateKeyPath?`, `keyPassphrase?`, `imapHost?`, `imapPort?`, `imapSecurity?`, `imapAllowInvalidCertificate?`, `webInterfaceUrl?`, `note?`, `signatureText?`, `signatureHtml?`, `smtpHost?`, `smtpPort?`, `smtpSecurity?`, `smtpAllowInvalidCertificate?`, `host?`, `port?`, `targets?`, `snmpVersion?`, `snmpSecurityLevel?`, `snmpAuthProtocol?`, `snmpPrivProtocol?`, `security?`, `allowInsecure?` | Updates configuration, endpoints, credentials, or signatures of an existing connection. |
| **[`nova.connector_delete`](tools/connectors-and-mail/nova-connector-delete.md)** | `id` | Deletes a connector profile, associated capability grants, and backing DPAPI secrets. |
| **[`nova.connector_grant_set`](tools/connectors-and-mail/nova-connector-grant-set.md)** | `profileId`, `capability`, `mode`, `scope?`, `allowedMailFolders?`, `allowedMailSenders?` | Sets capability access modes (ask, always, blocked) for a connector. |
| **[`nova.connector_database_set`](tools/connectors-and-mail/nova-connector-database-set.md)** | `profileId`, `databaseId?`, `label?`, `username?`, `passwordFromVault?`, `passwordFromFile?` *(upcoming, not published yet)*, `passwordFileEntry?` *(upcoming, not published yet)*, `defaultDatabase?`, `host?`, `port?`, `socket?`, `tls?`, `tlsCaPath?` | Adds or changes a MySQL/MariaDB database on an SSH/SFTP connection, so `nova.db_query` can reach it. |
| **[`nova.connector_database_delete`](tools/connectors-and-mail/nova-connector-database-delete.md)** | `profileId`, `databaseId` | Removes a database entry from an SSH/SFTP connection together with its stored password. |
| **[`nova.db_query`](tools/connectors-and-mail/nova-db-query.md)** | `profileId`, `databaseId`, `sql?`, `mode?`, `maxRows?`, `maxCellChars?`, `maxResultChars?`, `timeoutMs?`, `connectTimeoutSeconds?`, `allowWholeTable?`, `params?`, `statements?`, `overview?`, `exportId?`, `outputDetail?`, `unattended?` | Runs one SQL statement on a MySQL or MariaDB database that the user set up on an SSH/SFTP connection - without the agent ever seeing the database password. |
| **[`nova.db_export`](tools/connectors-and-mail/nova-db-export.md)** | `profileId`, `databaseId?`, `exportId?`, `action?`, `allDatabases?` *(upcoming, not published yet)*, `tables?`, `format?`, `portable?`, `includeRoutines?`, `includeEvents?`, `waitSeconds?`, `connectTimeoutSeconds?`, `unattended?` | Exports (backs up) a MySQL or MariaDB database that the user set up on an SSH/SFTP connection as an SQL dump file on the server - with the stored database login, without the agent ever seeing its password. |
| **[`nova.db_restore`](tools/connectors-and-mail/nova-db-restore.md)** | `profileId`, `databaseId?`, `exportId?`, `restoreId?`, `sourcePath?`, `dryRun?`, `stripDefiners?`, `waitSeconds?`, `connectTimeoutSeconds?`, `unattended?` | Restores a MySQL or MariaDB database from an export that `nova.db_export` made on the same server, or imports a `.sql`/`.sql.gz` file from elsewhere on that server. Nova backs up the database's current state first and asks the user before every restore; a dry run checks a file without changing anything. |
| **[`nova.connector_recipient_set`](tools/connectors-and-mail/nova-connector-recipient-set.md)** | `profileId`, `recipients` | Configures recipient allow-lists for autonomous email sending without human prompts. |
| **[`nova.mail_folders`](tools/connectors-and-mail/nova-mail-folders.md)** | `profileId`, `unattended?`, `allowInsecure?` | Lists the personal IMAP folder tree with total and unread message counts. |
| **[`nova.mail_list`](tools/connectors-and-mail/nova-mail-list.md)** | `profileId`, `folder`, `query?`, `limit?`, `sinceCursor?`, `olderCursor?`, `unattended?`, `allowInsecure?` | Lists bounded message metadata (headers, dates, senders) from an exact IMAP folder. |
| **[`nova.mail_read`](tools/connectors-and-mail/nova-mail-read.md)** | `messageId`, `bodyMode?`, `unattended?`, `allowInsecure?` | Reads the sanitized body and attachment inventory of a specific email. |
| **[`nova.mail_search`](tools/connectors-and-mail/nova-mail-search.md)** | `profileId`, `query`, `folder?`, `excludeFolders?` *(upcoming, not published yet)*, `limit?`, `cursor?`, `thread?`, `unattended?`, `allowInsecure?` | Searches mail metadata across the IMAP server and local encrypted search archives. |
| **[`nova.mail_send`](tools/connectors-and-mail/nova-mail-send.md)** | `profileId`, `to`, `dryRun?`, `subject?`, `bodyText?`, `cc?`, `bcc?`, `bodyHtml?`, `priority?`, `requestReadReceipt?`, `replyTo?`, `includeSignature?`, `attachments?`, `inReplyToMessageId?`, `unattended?`, `allowInsecure?` | Sends an email with optional HTML body, CC/BCC, priority, and attachments via SMTP. |
| **[`nova.mail_draft_create`](tools/connectors-and-mail/nova-mail-draft-create.md)** | `profileId`, `to`, `subject?`, `bodyText?`, `cc?`, `bcc?`, `bodyHtml?`, `priority?`, `requestReadReceipt?`, `replyTo?`, `includeSignature?`, `inReplyToMessageId?`, `replaceDraftId?`, `unattended?`, `allowInsecure?` | Saves an email draft to the server's Drafts folder without sending. |
| **[`nova.mail_mark`](tools/connectors-and-mail/nova-mail-mark.md)** | `messageIds`, `seen?`, `flagged?`, `unattended?`, `allowInsecure?` | Updates seen and/or flagged status flags for up to 200 messages. |
| **[`nova.mail_move`](tools/connectors-and-mail/nova-mail-move.md)** | `messageIds`, `targetFolder`, `unattended?`, `allowInsecure?` | Moves up to 200 messages from one mail account to an exact IMAP destination folder. |
| **[`nova.mail_delete`](tools/connectors-and-mail/nova-mail-delete.md)** | `messageIds`, `unattended?`, `allowInsecure?` | Moves up to 200 messages into the account's Trash folder (non-permanent delete). |
| **[`nova.mail_folder_create`](tools/connectors-and-mail/nova-mail-folder-create.md)** | `profileId`, `name`, `unattended?`, `allowInsecure?` | Creates a top-level personal IMAP message folder. |
| **[`nova.mail_attachment_save`](tools/connectors-and-mail/nova-mail-attachment-save.md)** | `messageId`, `attachmentIndex`, `localPath?`, `unattended?`, `allowInsecure?` | Saves a specific email attachment to Downloads or the workspace directory. |
| **[`nova.mail_export_eml`](tools/connectors-and-mail/nova-mail-export-eml.md)** | `messageId?`, `messageIds?`, `format?`, `localPath?`, `onExists?`, `unattended?`, `allowInsecure?` | Exports raw RFC 822 EML files preserving complete MIME headers and original parts. |
| **[`nova.mail_backup_start`](tools/connectors-and-mail/nova-mail-backup-start.md)** | `profileId`, `mode?`, `folders?`, `since?`, `localPath?`, `unattended?`, `allowInsecure?` | Launches a background job to back up an entire mail account or specific folders. |
| **[`nova.mail_backup_status`](tools/connectors-and-mail/nova-mail-backup-status.md)** | `jobId?`, `profileId?`, `acknowledge?` | Reports progress, downloaded message counts, and active phase of a mail backup job. |
| **[`nova.mail_backup_stop`](tools/connectors-and-mail/nova-mail-backup-stop.md)** | `jobId` | Gracefully stops an in-flight mail backup job, committing all downloaded messages. |
| **[`nova.sftp_list`](tools/connectors-and-mail/nova-sftp-list.md)** | `profileId`, `remotePath?`, `maxEntries?`, `unattended?` | Lists remote directory entries or inspects file metadata through an SFTP connector. |
| **[`nova.sftp_get`](tools/connectors-and-mail/nova-sftp-get.md)** | `profileId`, `localPath?`, `remotePath?`, `recursive?`, `overwrite?`, `maxFiles?`, `maxBytes?`, `verifySha256?`, `wait?`, `resumeJobId?`, `resumeUnfinished?`, `unattended?` | Downloads a remote file or directory tree of any size over SFTP into Downloads or the workspace, as a resumable background job. |
| **[`nova.sftp_put`](tools/connectors-and-mail/nova-sftp-put.md)** | `profileId`, `localPath?`, `remotePath?`, `recursive?`, `overwrite?`, `maxFiles?`, `maxBytes?`, `verifySha256?`, `wait?`, `resumeJobId?`, `resumeUnfinished?`, `unattended?` | Uploads a local file or directory tree of any size over SFTP, as a resumable background job. |
| **[`nova.sftp_rename`](tools/connectors-and-mail/nova-sftp-rename.md)** | `profileId`, `remotePath`, `destinationRemotePath`, `overwrite?`, `unattended?` | Renames or moves a remote file or directory over SFTP. |
| **[`nova.sftp_mkdir`](tools/connectors-and-mail/nova-sftp-mkdir.md)** | `profileId`, `remotePath`, `recursive?`, `mode?`, `unattended?` | Creates a remote directory over an SFTP connection, optionally with its parent directories and POSIX permissions. |
| **[`nova.sftp_chmod`](tools/connectors-and-mail/nova-sftp-chmod.md)** | `profileId`, `remotePath`, `mode`, `unattended?` | Changes the POSIX permissions of a remote file or directory over an SFTP connection. |
| **[`nova.sftp_chown`](tools/connectors-and-mail/nova-sftp-chown.md)** | `profileId`, `remotePath`, `uid?`, `gid?`, `unattended?` | Changes the owner and/or group of a remote file or directory over an SFTP connection. |
| **[`nova.sftp_symlink`](tools/connectors-and-mail/nova-sftp-symlink.md)** | `profileId`, `remotePath`, `targetPath`, `unattended?` | Creates a symbolic link on the server over an SFTP connection. |
| **[`nova.server_snapshot`](tools/connectors-and-mail/nova-server-snapshot.md)** | `profileId`, `label?` | Records the state of a server over an SSH/SFTP connection - services, listening ports, mounts, fail2ban jails and firewall rules - so it can be compared after a change. |
| **[`nova.server_snapshot_diff`](tools/connectors-and-mail/nova-server-snapshot-diff.md)** | `profileId`, `a`, `b`, `maxItems?` | Compares two stored snapshots of one connection and lists, per part, what was added and what was removed. |
| **[`nova.sftp_edit`](tools/connectors-and-mail/nova-sftp-edit.md)** | `profileId`, `remotePath`, `replacements`, `expectSha256?`, `backup?`, `unattended?` | Changes a text file on the server over an SFTP connection with exact replacements, a backup copy and an atomic swap — the safe replacement for `sed -i`. |
| **[`nova.ssh_run`](tools/connectors-and-mail/nova-ssh-run.md)** | `profileId`, `command?`, `commands?`, `commandTimeoutSeconds?`, `onTimeout?`, `connectTimeoutSeconds?`, `waitForServerSeconds?`, `overallTimeoutSeconds?`, `stopOnError?`, `expectedExitCodes?`, `maxOutputBytes?`, `maxTotalOutputBytes?`, `stdin?`, `stdinFromFile?`, `expectStdoutRegex?`, `operationId?`, `unattended?`, `redactSecrets?`, `outputDetail?` | Runs shell commands on the server of an SSH/SFTP connection and reports exit status, output and timing honestly. |
| **[`nova.server_backup`](tools/connectors-and-mail/nova-server-backup.md)** | `profileId?`, `action?`, `targetFolder?`, `databaseIds?`, `backupId?`, `waitSeconds?`, `unattended?` | Backs up a whole Linux server into a folder on the user's computer, an external disk or a network drive: every file system, all databases as SQL files and their raw files. |
| **[`nova.ssh_job`](tools/connectors-and-mail/nova-ssh-job.md)** | `profileId?`, `action?`, `command?`, `title?`, `load?`, `jobId?`, `waitSeconds?`, `outputBytes?`, `graceSeconds?`, `connectTimeoutSeconds?`, `unattended?` | Starts a long-running command on the server of an SSH/SFTP connection that keeps running by itself: without a connection, after the agent's session ends and while Nova is closed. |
| **[`nova.ssh_run_start`](tools/connectors-and-mail/nova-ssh-run-start.md)** | `profileId`, `command`, `allowStdin?`, `connectTimeoutSeconds?`, `stdin?`, `stdinFromFile?`, `waitForEndSeconds?`, `untilPattern?`, `outputDetail?`, `operationId?`, `unattended?` | Starts a background command session on an SSH/SFTP server and returns an `execId` you poll, feed and stop over time. |
| **[`nova.ssh_run_read`](tools/connectors-and-mail/nova-ssh-run-read.md)** | `execId`, `stdoutFromOffset?`, `stderrFromOffset?`, `maxBytes?`, `redactSecrets?`, `waitForEndSeconds?`, `untilPattern?`, `outputDetail?` | Reads a background SSH session's live output by independent byte offsets, non-consuming, with honest gap reporting. |
| **[`nova.ssh_run_write`](tools/connectors-and-mail/nova-ssh-run-write.md)** | `execId`, `data`, `writeSequence`, `eof?` | Writes to a background SSH session's stdin with ordered, retry-safe sequencing and an honest half-close. |
| **[`nova.ssh_run_stop`](tools/connectors-and-mail/nova-ssh-run-stop.md)** | `execId`, `signal?`, `operationId?` | Requests termination of a background SSH session — honestly, never claiming the remote process died. |
| **[`nova.ssh_run_list`](tools/connectors-and-mail/nova-ssh-run-list.md)** | *(none)* | Lists the background SSH sessions you own, so a lost `execId` never leaves a session running until its timeout. |
| **[`nova.ssh_shell_open`](tools/connectors-and-mail/nova-ssh-shell-open.md)** | `profileId`, `columns?`, `rows?`, `term?`, `operationId?`, `connectTimeoutSeconds?`, `unattended?` | Opens an interactive terminal (a real PTY) on an SSH/SFTP server and returns an `execId` you drive with keystrokes and read back as a reconstructed screen. |
| **[`nova.ssh_shell_send`](tools/connectors-and-mail/nova-ssh-shell-send.md)** | `execId`, `data`, `writeSequence`, `inputKind?`, `waitFor?`, `waitMs?`, `maxOutputBytes?`, `redactSecrets?` | Sends input to an interactive terminal: a named key (encoded mode-aware), literal text, a paste, or raw bytes. |
| **[`nova.ssh_shell_read`](tools/connectors-and-mail/nova-ssh-shell-read.md)** | `execId`, `sinceRevision?`, `waitMs?`, `maxScrollbackLines?`, `redactSecrets?`, `output?`, `waitFor?`, `maxOutputBytes?` | Reads an interactive terminal's reconstructed screen — rows, cursor, revision and hash — with an honest observation envelope. |
| **[`nova.ssh_shell_resize`](tools/connectors-and-mail/nova-ssh-shell-resize.md)** | `execId`, `columns`, `rows` | Resizes an interactive terminal's window and sends an SSH window-change request (requested, not confirmed as redrawn). |
| **[`nova.ssh_shell_close`](tools/connectors-and-mail/nova-ssh-shell-close.md)** | `execId`, `operationId?` | Closes an interactive terminal (closes the channel, typically SIGHUP-ing the remote shell). Requests termination; never a proof the remote died. |
| **[`nova.ssh_shell_list`](tools/connectors-and-mail/nova-ssh-shell-list.md)** | *(none)* | Lists the interactive terminals you own, so a lost `execId` does not leave one running until its idle timeout. |
| **[`nova.ssh_shell_watch`](tools/connectors-and-mail/nova-ssh-shell-watch.md)** | `execId`, `action?`, `width?`, `height?` | Shows the **user** a read-only live view of an interactive terminal you opened, and controls that display window. |
| **[`nova.sftp_transfer_status`](tools/connectors-and-mail/nova-sftp-transfer-status.md)** | `jobId?`, `profileId?`, `state?` | Reports progress and result of background SFTP transfers started by `nova.sftp_get` or `nova.sftp_put`. |
| **[`nova.sftp_transfer_stop`](tools/connectors-and-mail/nova-sftp-transfer-stop.md)** | `jobId`, `discard?` | Stops a running background SFTP transfer softly and keeps everything for a resume. |
| **[`nova.sftp_delete`](tools/connectors-and-mail/nova-sftp-delete.md)** | `profileId`, `remotePath`, `recursive?`, `maxFiles?`, `maxBytes?`, `unattended?` | Deletes a remote file, empty directory, or bounded directory tree over SFTP. |
| **[`nova.ftp_list`](tools/connectors-and-mail/nova-ftp-list.md)** | `profileId`, `remotePath?`, `maxEntries?`, `unattended?`, `allowInsecure?` | Lists remote directory entries or inspects file metadata through an FTP/FTPS connector. |
| **[`nova.ftp_get`](tools/connectors-and-mail/nova-ftp-get.md)** | `profileId`, `localPath?`, `remotePath?`, `overwrite?`, `maxBytes?`, `wait?`, `resumeJobId?`, `resumeUnfinished?`, `unattended?`, `allowInsecure?` | Downloads a remote regular file over FTP/FTPS into Downloads or the workspace. |
| **[`nova.ftp_put`](tools/connectors-and-mail/nova-ftp-put.md)** | `profileId`, `localPath?`, `remotePath?`, `overwrite?`, `maxBytes?`, `wait?`, `resumeJobId?`, `resumeUnfinished?`, `unattended?`, `allowInsecure?` | Uploads a local regular file over FTP/FTPS to a remote server. |
| **[`nova.ftp_rename`](tools/connectors-and-mail/nova-ftp-rename.md)** | `profileId`, `remotePath`, `destinationRemotePath`, `overwrite?`, `unattended?`, `allowInsecure?` | Renames or moves a remote file or directory on an FTP/FTPS server. |
| **[`nova.ftp_transfer_status`](tools/connectors-and-mail/nova-ftp-transfer-status.md)** | `jobId?`, `profileId?`, `state?` | Reports progress and result of background FTP transfers started by `nova.ftp_get` or `nova.ftp_put`. |
| **[`nova.ftp_transfer_stop`](tools/connectors-and-mail/nova-ftp-transfer-stop.md)** | `jobId`, `discard?` | Stops a running background FTP transfer softly and keeps everything for a resume. |
| **[`nova.ftp_delete`](tools/connectors-and-mail/nova-ftp-delete.md)** | `profileId`, `remotePath`, `unattended?`, `allowInsecure?` | Deletes a remote regular file or empty directory on an FTP/FTPS server. |

---

## 19. Media Intelligence & Whisper Speech-to-Text

In-browser audio/video recording, local OpenAI Whisper transcription, model management, and camera/mic permissions.

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| **[`nova.hardware_diagnostics_start`](tools/media-and-transcription/nova-hardware-diagnostics-start.md)** | `kind`, `targetId?` | Initiates in-page hardware diagnostic loop for camera, microphone, or audio speaker output. |
| **[`nova.hardware_diagnostics_state`](tools/media-and-transcription/nova-hardware-diagnostics-state.md)** | `targetId?` | Returns current live hardware diagnostic metrics including microphone audio levels and peak decibels. |
| **[`nova.hardware_diagnostics_stop`](tools/media-and-transcription/nova-hardware-diagnostics-stop.md)** | `targetId?`, `kind?`, `reason?` | Stops in-page hardware diagnostics and releases active camera, microphone, or speaker handles. |
| **[`nova.media_activity_status`](tools/media-and-transcription/nova-media-activity-status.md)** | *(none)* | Returns an O(1) instant snapshot of currently active camera, microphone, and screen-sharing streams. |
| **[`nova.media_activity_audit`](tools/media-and-transcription/nova-media-activity-audit.md)** | `kind?`, `limit?` | Retrieves an audit trail of stored media permissions joined with recent decision records per origin. |
| **[`nova.media_activity_delta`](tools/media-and-transcription/nova-media-activity-delta.md)** | `sinceSequence?`, `limit?` | Performs an incremental read of the in-memory media permission activity ring buffer. |
| **[`nova.media_device_preferences_list`](tools/media-and-transcription/nova-media-device-preferences-list.md)** | `origin?` | Lists stored per-site preferred device IDs (camera, microphone, speaker). |
| **[`nova.media_file_info`](tools/media-and-transcription/nova-media-file-info.md)** | `path` | Identifies a local media file's container and duration from its header, without decoding it. |
| **[`nova.audio_analyze`](tools/media-and-transcription/nova-audio-analyze.md)** | `path`, `compareWith?`, `showTimeline?`, `marks?`, `musicMap?`, `fromMs?`, `toMs?` | Measures a finished recording like a mastering desk and compares it with recordings that sound right. |
| **[`nova.media_permission_activity_list`](tools/media-and-transcription/nova-media-permission-activity-list.md)** | `limit?`, `origin?` | Reads recent entries from the in-memory ring buffer of camera, microphone, speaker, screen-share, and geolocation permission decisions. |
| **[`nova.media_permission_get`](tools/media-and-transcription/nova-media-permission-get.md)** | `origin`, `requestingOrigin?` | Reads the effective and stored media permissions for a specific web origin. |
| **[`nova.media_permission_set`](tools/media-and-transcription/nova-media-permission-set.md)** | `origin`, `requestingOrigin?`, `camera?`, `microphone?`, `speaker?`, `screenCapture?`, `geolocation?`, `automaticDownloads?`, `lifetime?`, `clearAll?` | Sets or clears persistent or session-based camera, mic, speaker, and geolocation permissions. |
| **[`nova.media_permissions_clear_session_grants`](tools/media-and-transcription/nova-media-permissions-clear-session-grants.md)** | *(none)* | Drops all temporary session permissions and halts any live media tracks relying on them. |
| **[`nova.media_permissions_list`](tools/media-and-transcription/nova-media-permissions-list.md)** | `axis?`, `mode?`, `origin?`, `limit?`, `offset?` | Lists all stored per-origin permission overrides along with global default policies. |
| **[`nova.media_status`](tools/media-and-transcription/nova-media-status.md)** | `targetId?` | Inspects the first `<video>` or `<audio>` element on a page: playback state, position, and why it may have stopped. |
| **[`nova.media_stop_all`](tools/media-and-transcription/nova-media-stop-all.md)** | `scope?`, `origin?` | Emergency kill switch terminating all active camera, microphone, and screen-sharing tracks browser-wide. |
| **[`nova.media_capture_start`](tools/media-and-transcription/nova-media-capture-start.md)** | `targetId?`, `saveDir?`, `fileName?`, `maxBytes?`, `reload?`, `mode?`, `incomplete?`, `method?`, `source?` | Starts streaming capture of live audio/video playing in a tab (Media Source Extensions streams and WebAudio playback). |
| **[`nova.media_capture_status`](tools/media-and-transcription/nova-media-capture-status.md)** | `targetId?` | Reports progress, elapsed time, and bytes written for an active in-tab media capture. |
| **[`nova.media_capture_stop`](tools/media-and-transcription/nova-media-capture-stop.md)** | `targetId?`, `assemble?` | Stops in-tab media capture, flushes pending segments, closes the per-track files, and returns their paths. |
| **[`nova.media_transcribe_models`](tools/media-and-transcription/nova-media-transcribe-models.md)** | *(none)* | Lists known Whisper speech models, installation statuses, and machine CPU/AVX2 capabilities. |
| **[`nova.media_transcribe_model_install`](tools/media-and-transcription/nova-media-transcribe-model-install.md)** | `modelId?`, `path?` | Downloads a Whisper speech model or adopts an existing local GGML model file. |
| **[`nova.media_transcribe_model_remove`](tools/media-and-transcription/nova-media-transcribe-model-remove.md)** | `fileName` | Deletes an installed speech model file to reclaim disk space or prepare for re-download. |
| **[`nova.media_transcribe_start`](tools/media-and-transcription/nova-media-transcribe-start.md)** | `path`, `language?`, `words?`, `model?`, `waitMs?` | Transcribes local audio or video files into text entirely on-device using local Whisper.cpp. |
| **[`nova.media_transcribe_status`](tools/media-and-transcription/nova-media-transcribe-status.md)** | `jobId`, `includeText?` | Reports progress, elapsed percentage, and recognized text segments of an active transcription. |
| **[`nova.media_transcribe_stop`](tools/media-and-transcription/nova-media-transcribe-stop.md)** | `jobId` | Stops an in-flight transcription job and returns recognized text segments up to the cancellation point. |

---

## 20. Site Data, Fingerprinting & Sandboxes

Cookie jars, localStorage/sessionStorage, cache purging, browser fingerprint spoofing, and sandbox isolation.

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| **[`nova.cookie_list`](tools/site-data-and-identity/nova-cookie-list.md)** | `targetId?`, `uri?`, `nameFilter?`, `domainFilter?`, `includeValues?`, `maxEntries?`, `cursor?` | Lists cookies for the target tab's profile with metadata (domain, path, flags, expiry). |
| **[`nova.cookie_set`](tools/site-data-and-identity/nova-cookie-set.md)** | `targetId`, `name`, `value`, `domain`, `path?`, `expires?`, `httpOnly?`, `secure?`, `sameSite?`, `dryRun?` | Sets or updates a cookie in the target sandbox profile's cookie jar. |
| **[`nova.cookie_delete`](tools/site-data-and-identity/nova-cookie-delete.md)** | `targetId`, `cookieId?`, `name?`, `domain?`, `path?`, `dryRun?` | Deletes a specific cookie by cookieId or by name, domain, and path tuple. |
| **[`nova.cookie_clear`](tools/site-data-and-identity/nova-cookie-clear.md)** | `targetId`, `domain?` | Clears cookies across the target profile, with optional domain filtering. |
| **[`nova.cookie_keep_login`](tools/site-data-and-identity/nova-cookie-keep-login.md)** | `targetId`, `domain?`, `keep?`, `reason?`, `keepAlive?`, `keepAliveMinutes?`, `keepAlivePath?`, `keepAliveSignedOutText?`, `keepAliveReloadOnCheck?` | Keeps a site's sign-in across restarts of Nova, or checks or drops that. |
| **[`nova.storage_inspect`](tools/site-data-and-identity/nova-storage-inspect.md)** | `targetId`, `storageType`, `keyFilter?`, `includeValues?`, `valueMaxChars?`, `maxEntries?` | Reads localStorage or sessionStorage key-value pairs for the target page. |
| **[`nova.storage_set`](tools/site-data-and-identity/nova-storage-set.md)** | `targetId`, `storageType`, `key`, `value`, `ownKeyPrefix?`, `takeOverExisting?` | Sets a key-value pair in localStorage or sessionStorage for the target page. |
| **[`nova.storage_delete`](tools/site-data-and-identity/nova-storage-delete.md)** | `targetId`, `storageType`, `key?`, `ownKeyPrefix?` | Deletes a key from localStorage or sessionStorage for the target page. |
| **[`nova.cache_clear`](tools/site-data-and-identity/nova-cache-clear.md)** | `targetId`, `dataTypes` | Clears selected browsing data (cache, cookies, storage, service workers, or history) for the target profile. |
| **[`nova.fingerprint_get`](tools/site-data-and-identity/nova-fingerprint-get.md)** | `sandboxId?`, `tabId?` | Reads the active browser fingerprint protection level (global, sandbox, or tab override). |
| **[`nova.fingerprint_set_global`](tools/site-data-and-identity/nova-fingerprint-set-global.md)** | `level` | Sets the global browser fingerprint protection level across all sandboxes. |
| **[`nova.fingerprint_set_sandbox`](tools/site-data-and-identity/nova-fingerprint-set-sandbox.md)** | `sandboxId`, `level` | Sets or clears the per-sandbox fingerprint protection override. |
| **[`nova.fingerprint_set_tab`](tools/site-data-and-identity/nova-fingerprint-set-tab.md)** | `tabId`, `level` | Sets an ephemeral per-tab fingerprint protection override that expires on tab close. |
| **[`nova.identity_get`](tools/site-data-and-identity/nova-identity-get.md)** | *(none)* | Reads the active browser identity profile, spoofed User-Agent, and client hints. |
| **[`nova.identity_presets`](tools/site-data-and-identity/nova-identity-presets.md)** | *(none)* | Lists available browser identity presets and selectable browser engine versions. |
| **[`nova.identity_set`](tools/site-data-and-identity/nova-identity-set.md)** | `preset?`, `version?`, `customUserAgent?` | Configures and persists a new browser identity profile (preset + version/custom UA). |
| **[`nova.resolve_sandbox`](tools/site-data-and-identity/nova-resolve-sandbox.md)** | `intentKey`, `serviceHint?`, `accountHint?` | Resolves the best matching sandbox container for a given workflow intent. |
| **[`nova.sandbox_context`](tools/site-data-and-identity/nova-sandbox-context.md)** | `targetId`, `checkAuth?` | Returns detailed identity, cookie jar bounds, and context metadata for a specific sandbox. |
| **[`nova.sandbox_create`](tools/site-data-and-identity/nova-sandbox-create.md)** | `name?`, `color?`, `startUrl?`, `purpose?`, `accountLabel?`, `aliases?`, `preferredFor?` | Creates a new isolated sandbox profile with dedicated storage, cookies, and cache. |
| **[`nova.sandbox_update`](tools/site-data-and-identity/nova-sandbox-update.md)** | `sandboxId`, `name?`, `color?`, `startUrl?`, `purpose?`, `accountLabel?`, `aliases?`, `preferredFor?`, `isPaused?` | Updates configuration, display name, color tag, or purpose of an existing sandbox. |
| **[`nova.sandbox_delete`](tools/site-data-and-identity/nova-sandbox-delete.md)** | `sandboxId`, `confirm` | Permanently removes a sandbox profile and deletes its storage, cookies, and cache. |
| **[`nova.site_permissions_reset_origin`](tools/site-data-and-identity/nova-site-permissions-reset-origin.md)** | `origin` | One-click reset of all stored permissions (media, notifications, geolocation) for an origin. |

---

## 21. Episodic Task Memory & Guidance

Task instance tracking, guidance logs, coverage scans, surface exploration, and operator domain notes.

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| **[`nova.board_contribute`](tools/task-memory/nova-board-contribute.md)** | `kind`, `text`, `anchor`, `idempotencyKey`, `topicId?`, `openNew?`, `hypothesis?`, `evidenceRefs?` | Opens a new Agent Knowledge Board topic or appends an evidence-bound research contribution. |
| **[`nova.board_get`](tools/task-memory/nova-board-get.md)** | `topicId?`, `anchor?`, `blind?`, `limit?`, `deliveryId?`, `irrelevant?` | Reads an Agent Knowledge Board laboratory topic by ID or exact structured anchor. |
| **[`nova.coverage_scan`](tools/task-memory/nova-coverage-scan.md)** | `scanId`, `targetId?`, `scopeOptions?` | Runs a server-registered scan script on a tab and returns trust-checked coverage evidence for a Task URL Coverage unit. |
| **[`nova.domain_note`](tools/task-memory/nova-domain-note.md)** | `domain`, `key`, `value?`, `stillTrue?`, `enforcement?`, `repeatMinutes?`, `repeatToolCalls?`, `sandboxId?`, `sandboxRef?` | Stores or updates a domain-scoped operational note automatically surfaced during navigation. |
| **[`nova.domain_note_ack`](tools/task-memory/nova-domain-note-ack.md)** | `domain`, `key`, `targetId?` | Explicitly acknowledges a MUST-read domain note block to unblock subsequent tool calls. |
| **[`nova.domain_note_delete`](tools/task-memory/nova-domain-note-delete.md)** | `domain`, `key`, `scope?`, `sandboxId?`, `sandboxRef?` | Deletes a domain note by domain name and key. |
| **[`nova.domain_notes_list`](tools/task-memory/nova-domain-notes-list.md)** | `domain`, `scope?`, `sandboxId?`, `sandboxRef?`, `query?`, `keys?`, `detail?` | Lists all stored procedural notes and operator instructions for a specific domain. |
| **[`nova.goal_register`](tools/task-memory/nova-goal-register.md)** | `op`, `targetId?`, `goalId?`, `summary?`, `mode?`, `preconditions?`, `preconditionsJson?`, `ownerAgentId?`, `ownerAgent?`, `sidecarSessionId?`, `ownerSession?`, `leaseMs?`, `leaseTimeoutMs?`, `steps?`, `includeSteps?`, `includeEvents?`, `eventsLimit?`, `state?`, `content?`, `source?` | Manages closed-loop task goals, verifying step advancement and milestone criteria. |
| **[`nova.memory_add_candidate`](tools/task-memory/nova-memory-add-candidate.md)** | `targetId`, `component`, `claim`, `agentId?`, `status?`, `confidence?` | Proposes a lightweight candidate memory claim for the currently claimed task and tab. |
| **[`nova.memory_forget`](tools/task-memory/nova-memory-forget.md)** | `domain?`, `memoryId?`, `memoryType?`, `all?` | Deletes browsing memories matching domain, memoryType, or text query filters. |
| **[`nova.memory_note`](tools/task-memory/nova-memory-note.md)** | `content`, `memoryType?`, `domain?`, `urlPattern?` | Saves a persistent browsing memory (user preference, workflow hint, domain context). |
| **[`nova.memory_recall`](tools/task-memory/nova-memory-recall.md)** | `domain?`, `query?`, `memoryType?`, `limit?`, `includeExpired?` | Recalls browsing memories and stored preferences for a domain or across all sites. |
| **[`nova.memory_stats`](tools/task-memory/nova-memory-stats.md)** | `windowHours?`, `topComponents?`, `maxSkipReasons?`, `topRoutes?`, `topHosts?`, `topSelectors?`, `componentFilter?` | Reports memory engine metrics, commit rates, verification health, and outbox queues. |
| **[`nova.notes_delete`](tools/task-memory/nova-notes-delete.md)** | `path`, `folder?` | Moves one of the user's notes, or a folder, into the notes trash. |
| **[`nova.notes_read`](tools/task-memory/nova-notes-read.md)** | `path` | Reads one of the user's notes. |
| **[`nova.notes_search`](tools/task-memory/nova-notes-search.md)** | `query?`, `tag?`, `folder?`, `limit?` | Finds the user's notes by title, tag or text. |
| **[`nova.notes_write`](tools/task-memory/nova-notes-write.md)** | `path`, `content`, `tags?` | Creates or replaces one of the user's notes. |
| **[`nova.operator_notes_delete`](tools/task-memory/nova-operator-notes-delete.md)** | `id` | Deletes an operator note by unique ID. |
| **[`nova.operator_notes_list`](tools/task-memory/nova-operator-notes-list.md)** | `offset?`, `limit?`, `scope?`, `sandboxId?`, `sandboxRef?` | Lists all persistent operator notes with tags and sandbox scopes. |
| **[`nova.operator_notes_query`](tools/task-memory/nova-operator-notes-query.md)** | `keywords`, `minScore?`, `limit?`, `scope?`, `sandboxId?`, `sandboxRef?` | Queries operator notes by keywords with tag-intersection and TF-IDF relevance scoring. |
| **[`nova.operator_notes_store`](tools/task-memory/nova-operator-notes-store.md)** | `content`, `tags`, `category?`, `source?`, `id?`, `sandboxId?`, `sandboxRef?` | Stores or updates a persistent operator note with search tags and category. |
| **[`nova.task_guidance_log_add`](tools/task-memory/nova-task-guidance-log-add.md)** | `guidanceKind`, `sourceKind`, `profileId?`, `instanceId?`, `payload?`, `sourceRef?` | Logs a guidance observation or proposal without directly mutating task profiles. |
| **[`nova.task_guidance_logs`](tools/task-memory/nova-task-guidance-logs.md)** | `profileId?`, `instanceId?`, `guidanceKind?`, `status?`, `limit?` | Lists guidance log entries filtered by profile, domain, or guidance kind. |
| **[`nova.task_instance_abort`](tools/task-memory/nova-task-instance-abort.md)** | `instanceId`, `expectedInstanceRev`, `clientEventId`, `reason`, `outcome?` | Ends a task instance without meeting completion conditions (site offline, unsolvable error). |
| **[`nova.task_instance_complete`](tools/task-memory/nova-task-instance-complete.md)** | `instanceId`, `expectedInstanceRev`, `clientEventId`, `note?`, `completionNote?`, `evidenceReport?` | Requests server evaluation and completion for an episodic task instance. |
| **[`nova.task_instance_create`](tools/task-memory/nova-task-instance-create.md)** | `profileId?`, `adHocContext?`, `targetUrl?`, `currentScope?`, `overrides?`, `agentId?`, `declaredTaskKind?`, `unitSource?` | Creates a new episodic task instance from a profile or ad-hoc context with snapshot state. |
| **[`nova.task_instance_get`](tools/task-memory/nova-task-instance-get.md)** | `instanceId`, `includePendingUnits?`, `pendingUnitsLimit?`, `includeDiscoveredUnitsPreview?`, `discoveredUnitsPreviewLimit?`, `includeRecentEvents?`, `recentEventLimit?` | Loads a task instance snapshot for session-crossing resume and progress inspection. |
| **[`nova.task_instance_progress`](tools/task-memory/nova-task-instance-progress.md)** | `instanceId`, `expectedInstanceRev`, `clientEventId`, `discoveredUnits?`, `unitUpdates?`, `findings?`, `mandatoryCheckUpdates?`, `resumeStateDelta?`, `setDiscoveryState?`, `note?` | Commits progress deltas, completed work units, and observations to a task instance. |
| **[`nova.task_instance_reconcile_coverage`](tools/task-memory/nova-task-instance-reconcile-coverage.md)** | `instanceId`, `dryRun?`, `observationCutoff?` | Replays an instance’s observation log against the unit table to propose discovered-to-checked upgrades. |
| **[`nova.task_instance_verify`](tools/task-memory/nova-task-instance-verify.md)** | `instanceId` | Retrieves the completion-gate state and, if the task profile defines one, the verification contract steps required for task completion. |
| **[`nova.task_match`](tools/task-memory/nova-task-match.md)** | `taskDescription`, `taskType?`, `domain?`, `platform?`, `targetUrl?`, `currentScope?` | Finds the best matching task profiles for a task description with score breakdowns. |
| **[`nova.task_profile_get`](tools/task-memory/nova-task-profile-get.md)** | `profileId` | Retrieves full details of a task profile: guidance, mandatory checks, and completion conditions. |
| **[`nova.task_profile_upsert`](tools/task-memory/nova-task-profile-upsert.md)** | `taskType`, `displayName`, `goal`, `profileId?`, `expectedContentRev?`, `domain?`, `platform?`, `stableGuidance?`, `mandatoryChecks?`, `completionCondition?`, `knownExceptions?`, `confidence?`, `sourceInstanceId?` | Creates or updates a task profile with semantic content revision tracking. |
| **[`nova.task_profiles`](tools/task-memory/nova-task-profiles.md)** | `taskType?`, `domain?`, `platform?`, `includeArchived?`, `limit?` | Lists known task profiles, optionally filtered by taskType, domain, or platform. |
| **[`nova.task_promote_guidance`](tools/task-memory/nova-task-promote-guidance.md)** | `guidanceLogId`, `profileId` | Explicitly promotes a guidance log entry into a profile’s stable guidance. |
| **[`nova.task_promotion_candidates`](tools/task-memory/nova-task-promotion-candidates.md)** | `profileId`, `threshold?` | Lists guidance log entries and override patterns that are candidates for profile promotion. |
| **[`nova.task_search`](tools/task-memory/nova-task-search.md)** | `query`, `domain?`, `platform?`, `taskType?`, `limit?` | Searches for matching task profiles by free-text query with keyword ranking. |

---

## 22. App Shell, Dialogs & DevTools

WinUI window controls, native OS dialog handling, DevTools panels, setup wizard, and onboarding injection.

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| **[`nova.agent_activity_summary`](tools/app-shell-and-ui/nova-agent-activity-summary.md)** | `agentId?`, `sinceMinutes?` | Returns a per-agent summary of this session's MCP tool calls: call counts, tab targets, and failure reason codes. |
| **[`nova.agent_messages`](tools/app-shell-and-ui/nova-agent-messages.md)** | `action`, `avatar?` *(upcoming, not published yet)*, `design?` *(upcoming, not published yet)*, `nickname?`, `to?`, `text?`, `options?` *(upcoming, not published yet)*, `choice?` *(upcoming, not published yet)*, `condition?` *(upcoming, not published yet)*, `note?` *(upcoming, not published yet)*, `images?` *(upcoming, not published yet)*, `needsAnswer?`, `task?` *(upcoming, not published yet)*, `userAsked?`, `messageId?`, `taskState?` *(upcoming, not published yet)*, `number?` *(upcoming, not published yet)*, `with?`, `since?`, `until?`, `query?`, `limit?`, `beforeMessageId?` | Lets the user's agents write to each other: ask a question, answer one, read what came. |
| **[`nova.agent_sessions`](tools/app-shell-and-ui/nova-agent-sessions.md)** | `action?`, `sessionId?`, `range?`, `scope?`, `series?` | Lists the agent sessions connected to Nova, what each one is doing and whether it is still connected. |
| **[`nova.app_info`](tools/app-shell-and-ui/nova-app-info.md)** | *(none)* | Returns runtime environment metadata: app version, WebView2/OS runtime info, MCP endpoint, and storage paths. |
| **[`nova.app_quit`](tools/app-shell-and-ui/nova-app-quit.md)** | `force?`, `reason?`, `announceSeconds?`, `backWithinSeconds?`, `cancel?` | Gracefully terminates the Nova host application process and all child WebView2 runtimes. |
| **[`nova.bookmarks_folder_create`](tools/app-shell-and-ui/nova-bookmarks-folder-create.md)** | `name`, `parentId?` | Creates a hierarchical folder in the browser bookmark collection. |
| **[`nova.bookmarks_folder_delete`](tools/app-shell-and-ui/nova-bookmarks-folder-delete.md)** | `id`, `mode?` | Deletes a bookmark folder and either moves its contents to the root or deletes them with it. |
| **[`nova.bookmarks_folder_rename`](tools/app-shell-and-ui/nova-bookmarks-folder-rename.md)** | `id`, `name` | Renames an existing bookmark folder. |
| **[`nova.bookmarks_folders_list`](tools/app-shell-and-ui/nova-bookmarks-folders-list.md)** | *(none)* | Lists all bookmark folders with hierarchical parent-child relationships and depths. |
| **[`nova.cdp`](tools/app-shell-and-ui/nova-cdp.md)** | `method`, `targetId?`, `subtargetId?`, `params?`, `maxChars?` | Executes a raw Chrome DevTools Protocol (CDP) method directly on the target WebView2 instance. |
| **[`nova.clipboard_read`](tools/app-shell-and-ui/nova-clipboard-read.md)** | *(none)* | Reads the current plain text contents from the Windows OS system clipboard. |
| **[`nova.clipboard_write`](tools/app-shell-and-ui/nova-clipboard-write.md)** | `text` | Writes plain text to the Windows OS system clipboard. |
| **[`nova.create_dump`](tools/app-shell-and-ui/nova-create-dump.md)** | `targetId?`, `mode?`, `location?` | Writes a diagnostic dump of a browser tab (screenshot, DOM, page info, and in full mode a picture of the whole page, MHTML, scripts, stylesheets, images and fonts) to a folder on disk. |
| **[`nova.devtools_open`](tools/app-shell-and-ui/nova-devtools-open.md)** | `targetId?`, `mode?` | Opens the Chromium DevTools inspection window for a specified browser tab. |
| **[`nova.devtools_select_panel`](tools/app-shell-and-ui/nova-devtools-select-panel.md)** | `panel`, `targetId?` | Dispatches the keyboard shortcut for a DevTools panel (Console, Elements, Network, Sources, ...) in an already-open DevTools window. |
| **[`nova.favorites_add`](tools/app-shell-and-ui/nova-favorites-add.md)** | `url`, `title?`, `folderId?`, `pinToNewTab?` | Adds a URL to the browser favorites collection with optional title and target folder. |
| **[`nova.favorites_list`](tools/app-shell-and-ui/nova-favorites-list.md)** | `query?`, `folderId?`, `maxResults?` | Lists all saved browser favorites. |
| **[`nova.history_search`](tools/app-shell-and-ui/nova-history-search.md)** | `query?`, `maxResults?`, `cursor?` | Searches the browsing history. |
| **[`nova.favorites_move`](tools/app-shell-and-ui/nova-favorites-move.md)** | `id?`, `url?`, `folderId?` | Moves a bookmark favorite into a different folder or to the root collection. |
| **[`nova.favorites_open`](tools/app-shell-and-ui/nova-favorites-open.md)** | `url`, `openInNewTab?` | Opens a saved favorite in the current or a new browser tab. |
| **[`nova.favorites_remove`](tools/app-shell-and-ui/nova-favorites-remove.md)** | `id?`, `url?` | Removes a saved favorite by its id or URL. |
| **[`nova.get_instructions`](tools/app-shell-and-ui/nova-get-instructions.md)** | `mode?`, `topic?`, `scope?`, `targetId?`, `agentId?`, `domain?`, `scopeDomain?`, `domainScope?`, `taskKeywords?`, `detail?`, `section?` | Retrieves the complete Nova AI operational contract, conventions, and agent guidelines. |
| **[`nova.get_onboarding`](tools/app-shell-and-ui/nova-get-onboarding.md)** | *(none)* | Returns a manual edit plan — reference file contents and marker-block edits — for onboarding an agent to Nova's MCP tools, as an alternative to the one-call `nova.install_onboarding`. |
| **[`nova.browser_api_evidence`](tools/app-shell-and-ui/nova-browser-api-evidence.md)** | `targetId?`, `recordingId?`, `categories?`, `maxItems?`, `maxResourceChars?`, `maxReferencesPerCategory?`, `maxCallsPerCategory?`, `includeStacks?`, `contextChars?`, `redact?` | Shows, per category of fingerprint-relevant browser APIs, where a page's loaded scripts mention them and which calls a recording actually observed — kept apart. |
| **[`nova.grep_resources`](tools/app-shell-and-ui/nova-grep-resources.md)** | `pattern`, `targetId?`, `source?`, `types?`, `caseSensitive?`, `regex?`, `maxItems?`, `maxResourceChars?`, `passiveOnly?`, `maxMatches?`, `contextChars?`, `maxChars?` | Searches the text of a tab's loaded resources (scripts, stylesheets, documents) for literal text or a regex. |
| **[`nova.install_onboarding`](tools/app-shell-and-ui/nova-install-onboarding.md)** | `projectRoot`, `confirmNewLocation?` | Writes Nova's reference files and a Nova block in the project's agent instruction file into a project directory. |
| **[`nova.list_resources`](tools/app-shell-and-ui/nova-list-resources.md)** | `targetId?`, `source?`, `types?`, `maxItems?` | Lists all network resources (scripts, stylesheets, frames, images) loaded by the target tab. |
| **[`nova.mcp_transport_log`](tools/app-shell-and-ui/nova-mcp-transport-log.md)** | `run?`, `startLine?`, `maxLines?`, `contains?`, `caseSensitive?` | Reads recent redacted entries from Nova's internal MCP JSON-RPC transport log. |
| **[`nova.ok_observe`](tools/app-shell-and-ui/nova-ok-observe.md)** | `claims`, `targetId?`, `perceptionId?` | Records structured Operational Knowledge (OK) claims about the service open in a tab, such as login state or active model. |
| **[`nova.ok_signal_schema`](tools/app-shell-and-ui/nova-ok-signal-schema.md)** | `namespace?`, `includeDeprecated?`, `maxEntries?` | Lists the canonical Operational Knowledge signal keys accepted by nova.ok_observe. |
| **[`nova.app_settings_get`](tools/app-shell-and-ui/nova-app-settings-get.md)** | `keys?` | Reads Nova's app preferences and tells the agent which of them it may change. |
| **[`nova.app_settings_set`](tools/app-shell-and-ui/nova-app-settings-set.md)** | `values` | Changes Nova's app preferences the same way as the Settings page. |
| **[`nova.permission_center_get`](tools/app-shell-and-ui/nova-permission-center-get.md)** | *(none)* | Retrieves the global default permission modes for camera, microphone, speaker, and geolocation, plus the detected hardware devices. |
| **[`nova.permission_center_set`](tools/app-shell-and-ui/nova-permission-center-set.md)** | `cameraPermissionMode?`, `microphonePermissionMode?`, `speakerPermissionMode?`, `geolocationPermissionMode?`, `automaticDownloadsPermissionMode?`, `preferredCameraDeviceId?`, `preferredMicrophoneDeviceId?`, `preferredSpeakerDeviceId?`, `clearPreferredDevices?`, `validateDeviceIds?` | Sets the global Permission Center defaults for camera, microphone, speaker and location, and the preferred media devices. |
| **[`nova.permission_prompt`](tools/app-shell-and-ui/nova-permission-prompt.md)** | `tool_name`, `description`, `schemaVersion?`, `risk_level?` | Asks the Nova operator to approve or deny an action that an agent wants to run. |
| **[`nova.read_resource`](tools/app-shell-and-ui/nova-read-resource.md)** | `url`, `targetId?`, `savePath?`, `frameId?`, `passiveOnly?`, `maxChars?`, `maxBytes?`, `charOffset?` | Fetches the raw text content of a loaded web resource by its URL. |
| **[`nova.read_screenshot_resource`](tools/app-shell-and-ui/nova-read-screenshot-resource.md)** | `uri`, `maxBytes?` | Reads a screenshot resource URI (`nova://screenshot/...`) returned by a capture tool and returns its image bytes as base64. |
| **[`nova.reference_doc_read`](tools/app-shell-and-ui/nova-reference-doc-read.md)** | `docId`, `cursor?`, `maxChars?` | Reads the complete text content of an allowlisted internal Nova reference document. |
| **[`nova.reference_docs_list`](tools/app-shell-and-ui/nova-reference-docs-list.md)** | *(none)* | Lists all internal Nova reference documents available for in-session reading. |
| **[`nova.setup_status`](tools/app-shell-and-ui/nova-setup-status.md)** | *(none)* | Reports the connection and configuration health of AI agent runtimes on the host machine. |
| **[`nova.setup_wizard_open`](tools/app-shell-and-ui/nova-setup-wizard-open.md)** | *(none)* | Opens Nova's guided connection setup wizard dialog in the graphical user interface. |
| **[`nova.specialist`](tools/app-shell-and-ui/nova-specialist.md)** | `action?`, `query?`, `name?`, `agent?`, `summary?`, `special?`, `tasks?`, `notTasks?`, `places?`, `playbook?`, `handover?`, `text?`, `words?` | Says which agent of the user is responsible for something, and makes an agent a specialist. |
| **[`nova.tools_bundle`](tools/app-shell-and-ui/nova-tools-bundle.md)** | `bundle?`, `toolName?`, `query?`, `maxResults?`, `includeDescriptions?`, `includeInputSchema?`, `schemaOffset?`, `maxSchemas?`, `includeUnavailable?`, `includeCatalog?` | Discovers, searches, and activates curated MCP tool capability bundles or queries tools by natural language. |
| **[`nova.ui_auth_prompt_resolve`](tools/app-shell-and-ui/nova-ui-auth-prompt-resolve.md)** | `decision`, `username?` | Answers Nova's HTTP sign-in dialog with a stored vault entry, or cancels it. |
| **[`nova.ui_certificate_prompt_resolve`](tools/app-shell-and-ui/nova-ui-certificate-prompt-resolve.md)** | `decision` | Answers Nova's dialog for a server certificate it could not verify: refuse the connection or proceed for this session. |
| **[`nova.ui_client_certificate_prompt_resolve`](tools/app-shell-and-ui/nova-ui-client-certificate-prompt-resolve.md)** | `decision`, `subject?` | Answers Nova's client-certificate dialog: send a named certificate or continue without one. |
| **[`nova.ui_close_downloads`](tools/app-shell-and-ui/nova-ui-close-downloads.md)** | *(none)* | Closes the download manager drawer panel in the Nova host user interface. |
| **[`nova.ui_close_favorites`](tools/app-shell-and-ui/nova-ui-close-favorites.md)** | *(none)* | Closes the favorites panel if one is open. |
| **[`nova.ui_close_settings`](tools/app-shell-and-ui/nova-ui-close-settings.md)** | *(none)* | Closes the settings drawer overlay in the Nova host user interface. |
| **[`nova.ui_confirm_native_dialog`](tools/app-shell-and-ui/nova-ui-confirm-native-dialog.md)** | `button?` | Presses a button in the open dialog: by name in any dialog, including Nova's own, or the affirmative button of a Windows dialog. |
| **[`nova.ui_dismiss_native_dialog`](tools/app-shell-and-ui/nova-ui-dismiss-native-dialog.md)** | *(none)* | Dismisses or cancels the currently active host-owned Win32 native dialog. |
| **[`nova.ui_download_security_prompt_resolve`](tools/app-shell-and-ui/nova-ui-download-security-prompt-resolve.md)** | `decision` | Answers Nova's "Keep this file?" question for a download that Windows can run (for example .exe, .msi, .bat, .ps1). |
| **[`nova.ui_get_state`](tools/app-shell-and-ui/nova-ui-get-state.md)** | *(none)* | Inspects host application UI state: active tab, overlay visibility, responsiveness, and open dialogs. |
| **[`nova.ui_inspect_native_dialog`](tools/app-shell-and-ui/nova-ui-inspect-native-dialog.md)** | *(none)* | Inspects the open dialog — a Windows dialog Nova owns or one of Nova's own dialogs — with its texts and buttons. |
| **[`nova.ui_open_menu`](tools/app-shell-and-ui/nova-ui-open-menu.md)** | `menu`, `targetId?` | Opens one of Nova's own menus and lists its entries, so they can be pressed like a click. |
| **[`nova.ui_open_downloads`](tools/app-shell-and-ui/nova-ui-open-downloads.md)** | *(none)* | Opens the download manager drawer panel in the Nova host user interface. |
| **[`nova.ui_open_favorites`](tools/app-shell-and-ui/nova-ui-open-favorites.md)** | `query?`, `folderId?` | Opens the favorites panel in the Nova user interface, optionally with a search already typed. |
| **[`nova.ui_open_settings`](tools/app-shell-and-ui/nova-ui-open-settings.md)** | `section?`, `find?` | Opens the settings drawer overlay in the Nova host user interface. |
| **[`nova.ui_permission_prompt_resolve`](tools/app-shell-and-ui/nova-ui-permission-prompt-resolve.md)** | `decision?` | Defers or answers the permission dialog that Nova is showing for a site (for example location, notifications, clipboard read or advanced device access). |
| **[`nova.ui_restore_tabs_prompt_resolve`](tools/app-shell-and-ui/nova-ui-restore-tabs-prompt-resolve.md)** | `decision` | Resolves the startup tab restoration prompt modal after an abnormal browser termination. |
| **[`nova.ui_restore_tabs_prompt_state`](tools/app-shell-and-ui/nova-ui-restore-tabs-prompt-state.md)** | *(none)* | Inspects whether a startup tab restoration prompt is active and previews saved session tabs. |
| **[`nova.ui_set_native_dialog_file_name`](tools/app-shell-and-ui/nova-ui-set-native-dialog-file-name.md)** | `text` | Fills the file path or name field of an active Win32 native file picker dialog. |
| **[`nova.webview_get_zoom`](tools/app-shell-and-ui/nova-webview-get-zoom.md)** | `targetId?` | Retrieves the current zoom factor of the target tab's WebView2 control. |
| **[`nova.webview_reset_zoom`](tools/app-shell-and-ui/nova-webview-reset-zoom.md)** | `targetId?` | Resets the target tab's WebView2 zoom factor back to the default 1.0 (100%). |
| **[`nova.webview_set_zoom`](tools/app-shell-and-ui/nova-webview-set-zoom.md)** | `zoomFactor`, `targetId?`, `persistForSite?` | Sets the zoom factor for a target tab's WebView2 instance. |
| **[`nova.window_get_bounds`](tools/app-shell-and-ui/nova-window-get-bounds.md)** | *(none)* | Returns host application window boundaries (position, size) and monitor inventory metadata. |
| **[`nova.window_move`](tools/app-shell-and-ui/nova-window-move.md)** | `monitorIndex`, `position?` | Moves the Nova application window to a monitor, by index. |
| **[`nova.window_set_size`](tools/app-shell-and-ui/nova-window-set-size.md)** | `width`, `height` | Resizes the Nova application window to specified pixel width and height. |
| **[`nova.window_set_state`](tools/app-shell-and-ui/nova-window-set-state.md)** | `state` | Sets host application window state: minimize, maximize, restore, or bring to foreground. |

---

## 23. Agent-Authored Plugins

Write, test, and ship agent-authored browser plugins that change how pages behave.

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| **[`nova.plugin_create`](tools/plugins/nova-plugin-create.md)** | `manifest`, `code?`, `files?`, `deferActivation?`, `agentId?` | Create and install a new agent-authored plugin from a manifest JSON string. |
| **[`nova.plugin_css_reset`](tools/plugins/nova-plugin-css-reset.md)** | `pluginId` | Remove the plugin's host-owned injected stylesheet from active page sessions. |
| **[`nova.plugin_disable`](tools/plugins/nova-plugin-disable.md)** | `pluginId`, `reason?` | Disable a plugin. |
| **[`nova.plugin_enable`](tools/plugins/nova-plugin-enable.md)** | `pluginId` | Activate a plugin that is either disabled or waiting in Testing state. |
| **[`nova.plugin_export`](tools/plugins/nova-plugin-export.md)** | `pluginId`, `includeKvData?` | Export a plugin as a base64-encoded .novaplugin ZIP bundle containing manifest, source code, and optionally persistent KV storage data (including typed storage.local / storage.sync snapshots). |
| **[`nova.plugin_get_code`](tools/plugins/nova-plugin-get-code.md)** | `pluginId` | Read the declared JavaScript source files of an installed plugin. |
| **[`nova.plugin_get_version_code`](tools/plugins/nova-plugin-get-version-code.md)** | `pluginId`, `historyId` | Read a specific historical snapshot of a plugin's code + manifest from plugin_version_history. |
| **[`nova.plugin_grant_active_tab`](tools/plugins/nova-plugin-grant-active-tab.md)** | `pluginId`, `targetId?`, `permissions?` | Start an installed plugin on the current browser tab with temporary activeTab-style access. |
| **[`nova.plugin_icons_list`](tools/plugins/nova-plugin-icons-list.md)** | *(none)* | List all plugin icon names known to the host (used in manifest.ui.icon). |
| **[`nova.plugin_import`](tools/plugins/nova-plugin-import.md)** | `bundleBase64`, `overwrite?` | Import a plugin from a base64-encoded .novaplugin ZIP bundle. |
| **[`nova.plugin_inject_reset`](tools/plugins/nova-plugin-inject-reset.md)** | `pluginId` | Unmount all overlay elements injected by a plugin. |
| **[`nova.plugin_inspect`](tools/plugins/nova-plugin-inspect.md)** | `pluginId` | Detailed inspection of a plugin: full state snapshot, manifest details, granted permissions, contentScriptInventory for static/dynamic scripts vs active/known live frames, plugin storage key counts (persistent KV plus host-managed keys), active mutation count, and recent mutations. |
| **[`nova.plugin_list`](tools/plugins/nova-plugin-list.md)** | `includeUninstalled?` | List all installed agent-authored plugins with their install state, runtime state, permissions, and error/crash counts. |
| **[`nova.plugin_logs`](tools/plugins/nova-plugin-logs.md)** | `pluginId`, `limit?` | Retrieve recent error log entries for a specific plugin. |
| **[`nova.plugin_managed_storage_get`](tools/plugins/nova-plugin-managed-storage-get.md)** | `pluginId`, `key?` | Read host-controlled managed storage for an installed plugin. |
| **[`nova.plugin_managed_storage_update`](tools/plugins/nova-plugin-managed-storage-update.md)** | `pluginId`, `values?`, `deleteKeys?`, `clearExisting?` | Create, update, or delete host-controlled managed storage values for an installed plugin. |
| **[`nova.plugin_request_permission`](tools/plugins/nova-plugin-request-permission.md)** | `pluginId`, `permissions?`, `mcpTools?`, `grantHostPermissions?`, `grantNetworkAccess?` | Grant review-gated permissions or scopes for an installed plugin. |
| **[`nova.plugin_rollback`](tools/plugins/nova-plugin-rollback.md)** | `pluginId`, `historyId`, `changeNote?`, `deferActivation?` | Restore an installed plugin to a specific snapshot from plugin_version_history. |
| **[`nova.plugin_security_log`](tools/plugins/nova-plugin-security-log.md)** | `pluginId`, `limit?` | Read recent security policy violations recorded by the bridge enforcement layer (permission_denied, quota_exceeded, url_blocked, script_blocked, redirect_blocked, oversize_attempt). |
| **[`nova.plugin_test`](tools/plugins/nova-plugin-test.md)** | `pluginId`, `script?`, `mode?`, `applyWrites?`, `activateAfterPass?` | Execute or smoke-test a JS script in a plugin's Jint runtime. |
| **[`nova.plugin_uninstall`](tools/plugins/nova-plugin-uninstall.md)** | `pluginId`, `deleteData?` | Uninstall a plugin. |
| **[`nova.plugin_update`](tools/plugins/nova-plugin-update.md)** | `pluginId`, `code?`, `files?`, `manifest?`, `changeNote?`, `deferActivation?` | Update an installed plugin's source code and/or manifest. |

---

## 24. Fastlanes: Events, Conditions & Actions

Event-driven automation an agent proposes and the user approves: Nova waits for the event and acts without AI (since 1.0.0-alpha.21).

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| **[`nova.fastlane_catalog`](tools/fastlanes/nova-fastlane-catalog.md)** | *(none)* | Lists what a fastlane can react to and do: event sources with their conditions, the instances that exist, actions, defaults and limits. |
| **[`nova.fastlane_preview`](tools/fastlanes/nova-fastlane-preview.md)** | `contract`, `tryDetail?` | Checks a fastlane contract without storing it and shows what the user will be asked to approve. |
| **[`nova.fastlane_create`](tools/fastlanes/nova-fastlane-create.md)** | `name?`, `contract?`, `fastlanes?`, `group?`, `replaces?`, `restore?` | Sets up a fastlane; one that starts a run or calls the internet asks the user first. |
| **[`nova.fastlane_update`](tools/fastlanes/nova-fastlane-update.md)** | `fastlaneId`, `contract?`, `patch?`, `baseRevision?`, `replaces?` | Changes a fastlane by a new revision; one that needs the user's answer waits while the running one goes on. |
| **[`nova.fastlane_list`](tools/fastlanes/nova-fastlane-list.md)** | `query?`, `state?`, `project?` | Lists the fastlanes of this Nova profile with their state. |
| **[`nova.fastlane_get`](tools/fastlanes/nova-fastlane-get.md)** | `fastlaneId?`, `fastlaneIds?`, `outputDetail?`, `logLimit?`, `logSince?`, `diffFrom?`, `diffTo?` | Shows one fastlane: whether it runs, its revisions in plain words and what it did lately. |
| **[`nova.fastlane_set_state`](tools/fastlanes/nova-fastlane-set-state.md)** | `fastlaneId`, `state?`, `action?`, `trouble?`, `sourceId?` | Pauses or resumes an approved fastlane. |
| **[`nova.fastlane_delete`](tools/fastlanes/nova-fastlane-delete.md)** | `fastlaneId` | Deletes a fastlane; it stops reacting at once. |
| **[`nova.fastlane_subscribe`](tools/fastlanes/nova-fastlane-subscribe.md)** | `fastlaneId?`, `fastlaneIds?`, `takeOver?`, `reachable?` | Tells the agent session a fastlane wakes whether events wait for it. |
| **[`nova.fastlane_claim`](tools/fastlanes/nova-fastlane-claim.md)** | `deliveryId?`, `interactionId?`, `include?` | Takes the events of a delivery, with an epoch for the acknowledgement. |
| **[`nova.fastlane_ack`](tools/fastlanes/nova-fastlane-ack.md)** | `epoch`, `result`, `deliveryId?`, `interactionId?`, `summary?` | Closes a claimed delivery with the agent's result. |
| **[`nova.fastlane_memory_get`](tools/fastlanes/nova-fastlane-memory-get.md)** | `epoch`, `deliveryId?`, `keys?`, `prefix?` | Reads the notes earlier wake-ups of a fastlane kept for the next one. |
| **[`nova.fastlane_memory_set`](tools/fastlanes/nova-fastlane-memory-set.md)** | `epoch`, `key`, `expectedVersion`, `deliveryId?`, `text?`, `delete?` | Writes or deletes a note a fastlane's agent keeps for its next wake-up. |
| **[`nova.fastlane_report_miss`](tools/fastlanes/nova-fastlane-report-miss.md)** | `fastlaneId`, `what` | Tells Nova that a fastlane missed an event; Nova counts it and suggests what would have caught it. |
| **[`nova.fastlane_emit`](tools/fastlanes/nova-fastlane-emit.md)** | `channel`, `title?`, `text?`, `data?` | Raises your own event on a channel; every fastlane listening there acts on it. |
| **[`nova.fastlane_run_command`](tools/fastlanes/nova-fastlane-run-command.md)** | `commandId`, `parameters?`, `timeoutSeconds?` | Inside a fastlane run: starts one of the programs the user approved for this fastlane and waits for it. |
| **[`nova.fastlane_recipe`](tools/fastlanes/nova-fastlane-recipe.md)** | `action`, `recipeId?`, `query?`, `domain?`, `name?`, `category?`, `description?`, `code?`, `visibility?`, `note?`, `baseRevision?`, `revision?`, `fromRevision?`, `edits?`, `entry?`, `input?`, `mocks?`, `timeoutSeconds?`, `fastlaneId?`, `sourceId?`, `keepNewest?`, `revisions?`, `items?`, `version?`, `baseVersion?`, `data?` | Fastlane recipes: small JavaScript programs an agent writes once and keeps in Nova, for fastlanes to run without an agent. |

---

## Next Steps

* Review protocol communication in **[Protocol & Transport](protocol-and-transport.md)**.
* Return to the **[MCP Reference Index](README.md)**.
