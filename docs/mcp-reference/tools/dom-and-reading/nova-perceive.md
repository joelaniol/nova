# `nova.perceive`

Fusion multi-modal perception engine: captures visual screenshot evidence and extracts structured semantic DOM data in a single coordinated atomic operation.

---

## 1. Overview

`nova.perceive` is Nova's flagship inspection and perception tool. Instead of requiring separate round-trips for screenshots, accessibility trees, and DOM text dumps, `nova.perceive` coordinates visual pixels and semantic structure simultaneously. It provides specialized perception modes tailored to the agent's immediate operational goal.

* **Multi-Modal Fusion:** Returns a lightweight visual thumbnail (JPEG 1280px by default) together with structured JSON page semantics.
* **Six Specialized Modes:** `summary`, `state`, `form_analysis`, `cta_detection_v3`, `modals`, and `full`.
* **Fold Completeness Accounting:** Discloses both `belowFoldPx` and `aboveFoldPx` so agents know if lazy feeds, reverse-scroll chat histories, or hidden content exist.
* **Skew Detection:** Monitors the time gap between screenshot capture and DOM extraction (`skewStatus`) to prevent operating on stale state during high-frequency page mutations.

---

## 2. Perception Modes

| Mode | Target Use Case | Returned Content |
| :--- | :--- | :--- |
| **`summary`** *(default)* | General orientation after navigation. | Viewport, title, primary headings, landmarks, text sample, top Call-to-Actions (CTAs). |
| **`state`** | Fast bounded polling / status checks. | Selected status families (`url`, `title`, `activeElement`, `dialogs`, `frames`, `completeness`, `trustedState`). No large text dumps. |
| **`form_analysis`** | Preparing form entry or checkout. | All `<input>`, `<select>`, `<textarea>`, ARIA textboxes, comboboxes, and contenteditable fields with interaction hints. |
| **`cta_detection_v3`** | Interactive decision-making. | Scored and ranked clickable elements with stable handle references (`ctaRef`) and delta sync (`sinceRev`). |
| **`modals`** | Inspecting popups & dialogs. | All active dialogs, cookie banners, modal backdrops, and drawer overlays with their action buttons. |
| **`full`** | Deep diagnostic audits. | Truncated outerHTML, active element, scroll position, and full document structure. |

---

## 3. Key Capabilities & Features

### A. Completeness & Virtualization Awareness
Traditional scrapers measure only distance from the page bottom. `nova.perceive` returns bidirectional fold metrics in `structuredContent.completeness`:
* `belowFoldPx`: Unrendered content beneath the visible window.
* `aboveFoldPx`: Virtualized content above the viewport (critical for reverse-scroll chat windows like ChatGPT, Claude, or Slack).
* `mechanismHint`: Identifies whether more content requires `"scrollable"`, `"loadMoreControl"`, `"pagination"`, or `"bidirectional"` (content loads both above and below the current view, e.g. a reverse-scroll chat).

### B. Form Analysis with Semantic Interaction Hints
In `mode: "form_analysis"`, Nova analyzes interactive controls beyond basic HTML attributes:
* Returns `controlKind` (e.g. `masked_pin`, `combobox_autocomplete`, `currency_input`).
* Recommends `preferredInteraction` (e.g. `type_selector`, `select_option`, `paste`).
* Detects hidden browser autofill overlays (`autofillWarning`).

### C. CTA Detection v3 with Stable Handles & Delta Sync
In `mode: "cta_detection_v3"`:
* Clickable elements are scored by prominence, visibility, and semantic intent.
* Assigns short numeric handle IDs (`ctaRef`).
* **Delta Mode (`sinceRev`):** When monitoring a live page across steps, pass `sinceRev: <lastRev>` to receive only added, removed, or changed CTAs, saving up to 80% of tokens.

### D. Skew & Capture Synchronization (`perceiveTiming`)
When rendering dynamic SPAs, DOM changes may occur between visual pixel capture and DOM tree extraction:
* `perceiveTiming` reports the millisecond delta between pixels and DOM.
* `skewStatus` flags `'within_threshold'` or `'possible_skew'`, notifying the agent if the screenshot and DOM describe differing mutation phases.

---

## 4. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `targetId` | `string` | No | `"active"` | — | Target ID from nova.tabs (sandbox or browser tab ID), or 'active' / 'activeBrowserTab'. |
| `mode` | `string` | No | `"summary"` | `summary`, `state`, `full`, `form_analysis`, `cta_detection_v3`, `modals` | Perception mode. 'summary': headings/landmarks/CTAs/text. 'state': bounded caller-selected state fields with no general page-text inventory (requested dialogs may include a \<=120-character label; trustedState evaluates configured PKS positive/negative/exclusion evidence); requires responseDetail='essential' and does not clear perceive-first. 'full': truncated outerHTML + scroll + active element. 'form\_analysis': form elements + contenteditable + ARIA input/choice roles (textbox/searchbox/combobox/listbox/radiogroup/radio) plus semantic interaction hints. 'cta\_detection\_v3': scored CTAs with handles. 'modals': open dialogs/overlays. |
| `fields` | `array` of `string` | No | — | 1–9 items | mode='state' only: exact state families to return. Default: url, title, activeElement, dialogs, frames. trustedState is opt-in and returns compact PKS detector values, confidence, exclusion state, and matched evidence. Selecting frames makes deep=true the runtime default unless deep is explicitly supplied. |
| `pksInclude` | `string` | No | `"auto"` | `auto`, `off`, `summary`, `full` | PKS payload detail level in structuredContent.pks. Default is server setting (initial: auto). |
| `maxWidth` | `integer` | No | — | 1–10000 | Max screenshot width (px). JPEG default: 1280. Set higher for detail analysis. Omit or 0 for source resolution (PNG). |
| `maxHeight` | `integer` | No | — | 1–10000 | Max screenshot height (px). JPEG default: 1280. Set higher for detail analysis. Omit or 0 for source resolution (PNG). |
| `maxDomChars` | `integer` | No | `200000` | 1000–5000000 | Maximum DOM characters to extract (full mode outerHTML). Larger values = more detail but slower and more tokens. |
| `maxResults` | `integer` | No | `25` | 1–200 | Maximum headings in summary, elements in form\_analysis/cta\_detection\_v3, or returned dialog entries in state/modals. State dialog entries are additionally capped at 10. Default 25. |
| `omitCtas` | `boolean` | No | `false` | — | summary mode only: if true, drops the CTA list (buttons/links with rect/selector/href) from the response. Use when you only need the screenshot + page state and not the nav/CTA dump. |
| `ctaLimit` | `integer` | No | — | 0–40 | summary mode only: explicit cap on the number of CTAs returned. May go below the default floor of 8 (down to 0). Omit for the maxResults-derived default. omitCtas=true overrides this to 0. |
| `visibleOnly` | `boolean` | No | `true` | — | Only return visible elements in form\_analysis/cta\_detection\_v3 modes. Default true. |
| `ctaColumnDetail` | `string` | No | `"compact"` | `full`, `compact`, `minimal` | CTA v3 column detail: 'minimal' (ref+label+score+rect+src), 'compact' (+href+sel), 'full' (+tag+role+labelSource+sid for cross-rev remap). |
| `topK` | `integer` | No | `20` | 1–100 | CTA v3 only: How many top-scored elements get detailed columns. Rest gets minimal columns. |
| `resolveRefs` | `array` of `integer` | No | — | ≤ 20 items | CTA v3 only: Resolve specific ctaRef handles without full DOM scan. Returns per-ref details (label, rect, tag, selector, connected). Requires existing CTA map from prior perceive. |
| `sinceRev` | `integer` | No | — | ≥ 1 | CTA v3 only: Delta mode. Only returns added/changed items since the given rev. Removed refs listed separately. Same-fingerprint items omitted (\~80% token savings on stable pages). |
| `deep` | `boolean` | No | — | — | If true, includes same-origin iframe and open shadow-root traversal in summary/form\_analysis/full/modals modes. Runtime default is false except mode='state' with fields containing frames, where it is true. cta\_detection\_v3 keeps its top-document CTA scan and additionally populates structuredContent.frames: actionable same-origin frames carry CDP frameId plus bounded interactive elements; opaque owners are metadata-only with classification/supportStatus and sanitized URL (perceive never scans inside them); opaqueFrames\[\] also lists frames nested inside frames of another site (parentFrameId names the frame that contains them; rect is mapped onto the page); a cross-origin opaqueFrames\[\].frameId can be read with nova.eval/read\_text/wait\_for\_selector(frameId=...), which run in that frame's own session; supportStatus is cross\_origin\_operable (click\_selector, type\_selector and file\_upload accept that frameId; the default), or cross\_origin\_read\_only when the user turned off agents clicking and typing in embedded content from other websites. |
| `includeScreenshot` | `boolean` | No | — | — | If false, skip screenshot capture/artifact creation and return DOM/extraction-only perceive output with screenshotStatus='skipped'. Runtime default is false for mode='state' and true for other modes. |
| `screenshotFormat` | `string` | No | `"jpeg"` | `png`, `jpeg`, `auto` | Image format. Default 'jpeg' for lightweight thumbnails; use 'png' for detail or 'auto' for the tool-intent default. |
| `screenshotQuality` | `integer` | No | `55` | 1–100 | JPEG quality (1-100). Only used when screenshotFormat is 'jpeg'. |
| `resetFieldCheck` | `boolean` | No | `false` | — | mode='form\_analysis' only. Every form\_analysis answer carries fieldCheck: the fields Nova tracks on this page across calls and which of them the page emptied or changed since they were set. true forgets what was tracked first - for a new item in the same page (the next listing, another order), where the old values no longer apply. |
| `knownDomainNotesHash` | `string` | No | — | — | The domainNotes hash you already hold, from the 'hash' field of an earlier perceive response on this domain. When it matches the current notes you get the compact stub instead of the full text (the largest single item in a perceive response), no matter how long ago you last received it. Any edit to a note changes the hash, so a stale value simply returns the full text - this can never leave you without a note you have not seen. |
| `responseDetail` | `string` | No | — | `full`, `essential` | Overall response metadata level. 'full' (default outside state): all metadata (PKS, OK hints, goals, framework, autofill, trusted state). 'essential': reduced metadata. mode='state' requires essential and returns only its requested status families plus the standard tool envelope. Oversized mode='full' responses may still emit overflow safety fields (\`responseSizeWarning\`, \`overflowFallbackHint\`, \`snapshot\`) so the bounded follow-up path stays available. |

Capability bundles: `browser_automation`, `form_submission`, `vault_auth`.
Tool category: `safe` (lowest risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 5. Example Calls

### General Orientation after Page Navigation
```json
{
  "mode": "summary",
  "deep": true
}
```

### Lightweight State Check (No Vision Tokens)
```json
{
  "mode": "state",
  "fields": ["url", "title", "dialogs", "completeness"],
  "includeScreenshot": false
}
```

### Deep Form Audit Before Submission
```json
{
  "mode": "form_analysis",
  "deep": true,
  "maxResults": 50
}
```

### Incremental CTA Monitoring with Delta Sync
```json
{
  "mode": "cta_detection_v3",
  "sinceRev": 14
}
```

---

## 6. Return Value Structure (Summary Mode)

```json
{
  "targetId": "tab-101",
  "mode": "summary",
  "screenshot": {
    "bytes": 84213,
    "pixelWidth": 1280,
    "pixelHeight": 800,
    "scaled": true,
    "mimeType": "image/jpeg",
    "filePath": "C:\\Users\\you\\AppData\\Local\\nova-cognitive\\Nova\\screenshots\\...jpg"
  },
  "screenshotOk": true,
  "screenshotStatus": "ok",
  "screenshotSkipped": false,
  "perceiveTiming": {
    "captureOrder": "screenshot_first",
    "startedAtUtc": "2026-10-03T20:45:10.0000000Z",
    "screenshotCapturedAtUtc": "2026-10-03T20:45:10.1200000Z",
    "extractionStartedAtUtc": "2026-10-03T20:45:10.1300000Z",
    "extractionCompletedAtUtc": "2026-10-03T20:45:10.1450000Z",
    "completedAtUtc": "2026-10-03T20:45:10.1460000Z",
    "screenshotToExtractionStartMs": 10,
    "screenshotToExtractionEndMs": 25,
    "extractionMs": 15,
    "totalMs": 146,
    "skewStatus": "within_threshold",
    "screenshotMayLagDom": false,
    "warning": null
  },
  "extraction": {
    "url": "https://example.com/checkout",
    "title": "Nova Checkout",
    "viewport": { "w": 1280, "h": 800, "dpr": 1 },
    "completeness": {
      "belowFoldPx": 450,
      "aboveFoldPx": 0,
      "continuationRisk": "low",
      "mechanismHint": "scrollable"
    },
    "headings": [
      { "level": "h1", "text": "Shipping & Payment Details", "selector": "h1" },
      { "level": "h2", "text": "Order Summary", "selector": "h2.order-summary" }
    ],
    "landmarks": [
      { "tag": "header", "label": null, "selector": "header" },
      { "tag": "main", "label": null, "selector": "main" }
    ],
    "ctas": [
      { "tag": "button", "text": "Place Order", "selector": "button#submit-order", "href": null, "rect": { "x": 540, "y": 620, "w": 200, "h": 48 } },
      { "tag": "button", "text": "Apply Coupon", "selector": "button.apply-promo", "href": null, "rect": { "x": 540, "y": 680, "w": 160, "h": 36 } }
    ]
  },
  "deep": false,
  "frames": null
}
```

The mode-specific page data (`url`, `title`, `viewport`, `headings`, `landmarks`, `ctas`,
`completeness`, ...) lives under `extraction`, not at the top level — the top level is the shared
envelope (`screenshot`, `screenshotStatus`, `perceiveTiming`, `pks`, `trustedState`, `snapshot`, ...)
common to every mode. `viewport` uses `w`/`h`/`dpr`, not `width`/`height`. Heading `level` is the tag
name (`"h1"`, `"h2"`, ...), not a number. `landmarks` is an array of `{tag, label, selector}`
objects, not a flat list of strings. Summary-mode CTAs carry `tag`/`text`/`selector`/`href`/`rect`
only — `ctaRef` and `score` are `cta_detection_v3`-only fields, not part of `summary`.

---

## 7. Common Errors & Troubleshooting

| Error Code / Message | Cause | Corrective Action |
| :--- | :--- | :--- |
| `screenshotStatus: "failed"` | Tab is minimized or covered by native OS window. | Call `nova.set_active_tab` followed by `nova.window_set_state` to restore focus, then retry. |
| `possible_skew detected` | Heavy animations or layout re-renders occurred during capture. | Settle page with a brief pause or verify elements with [`nova.wait_for_selector`](../browser-automation/nova-wait-for-selector.md). |
| `mechanismHint: "bidirectional"` | Content above the viewport has not been rendered into DOM yet. | Scroll upward using [`nova.scroll_smart`](../browser-automation/nova-scroll-smart.md) with negative `deltaY`. |

---

## 8. Operational Best Practices

* **Mode Selection Precision:** Avoid calling `mode: "full"` in repetitive agent loops. Use `mode: "summary"` for initial orientation and landmark identification, `mode: "state"` for quick status checks, and `mode: "form_analysis"` before filling complex multi-step forms.
* **Conserving Vision Tokens (`includeScreenshot: false`):** Screenshots consume significant context and vision tokens. Set `includeScreenshot: false` during iterative structural tasks unless visual verification, OCR fallback, or diagram analysis is explicitly required.
* **Incremental Delta Sync with `sinceRev`:** When tracking changing dynamic web applications (such as live feeds or auction bidding), supply the previous snapshot revision (`sinceRev`) to receive concise incremental delta patches instead of full page rebuilds.
* **Frames and Shadow DOM with `deep: true`:** By default, `perceive` reads the top-level DOM. `deep: true` also walks same-origin iframes and open shadow roots. Frames from another site are never scanned inside; they are listed as `opaqueFrames[]` with a `frameId` you can pass to `nova.read_text`, `nova.eval` or `nova.click_selector`.
* **Domain Notes Caching (`knownDomainNotesHash`):** Pass `knownDomainNotesHash` when making repeated perception calls on the same domain. If the domain knowledge base has not changed, Nova omits redundant domain notes from the payload to conserve token context.

---

## 9. Related Tools & Documentation

* [`nova.read_text_structured`](nova-read-text-structured.md) — Extract text grouped by semantic landmarks.
* [`nova.perceive_snapshot_query`](nova-perceive-snapshot-query.md) — Query cached perception snapshots offline without re-rendering.
* [`nova.click_selector`](../browser-automation/nova-click-selector.md) — Click CTAs discovered by `perceive`.
* [`nova.capture_screenshot`](../visual-evidence/nova-capture-screenshot.md) — Standalone full-resolution or cropped screenshot captures.
* [DOM Perception & Structured Reading Overview](../../../core-features/dom-perception/README.md) — Core architecture overview of Nova's 3-layer perception stack.
* [Multimodal Fusion Perception Architecture](../../../core-features/dom-perception/multimodal-perception/README.md) — Deep dive into the 6 perception modes, bidirectional fold accounting, CTA delta-sync, and skew synchronization.
* [Agent Awareness Gates (AAG)](../../../core-features/agent-awareness-gates-aag/README.md) — Preemptive safety gates and perception preconditions.
