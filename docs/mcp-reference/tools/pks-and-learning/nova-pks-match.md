# `nova.pks_match`

Matches live page observations against registered Phenomenological Knowledge Store (PKS) fingerprints and global platform templates to identify active UI phenomena.

---

## 1. Overview

When an agent lands on a complex web page and detects an unfamiliar modal, login gate, or consent banner, it uses `nova.pks_match` to check whether this pattern has been previously solved and cataloged. Nova scores the observed signals against domain-specific phenomena first, and falls back to universal platform templates (e.g. standard OneTrust or Didomi cookie templates) if needed.

* **Typed Signal Matching:** Compares DOM selectors, visible text fragments, vendor API markers, and layout metrics.
* **Ranked Results (`topK`):** Returns the top candidate along with confidence scores and evidence breakdowns.
* **Near-Miss Diagnostics:** When confidence falls just below the threshold, near-miss diagnostics help the agent determine whether a slight site redesign has occurred.

---

## 2. Signal Types

The `observation.signals` array accepts structured evidence items:

| Signal Kind | Matching Strategy | Example |
| :--- | :--- | :--- |
| **`dom`** | Presence of specific CSS selectors or DOM attributes. | `{ "kind": "dom", "match": "#user-consent-dialog" }` |
| **`text`** | Presence of literal UI text or button strings. | `{ "kind": "text", "match": "Accept All Cookies" }` |
| **`vendor`** | Presence of JavaScript vendor window objects or APIs. | `{ "kind": "vendor", "match": "__tcfapi" }` |
| **`layout`** | Geometry indicators (e.g. full-screen backdrop overlay). | `{ "kind": "layout", "match": "fixed_full_screen_backdrop" }` |
| **`interaction`** | Behavioral indicators (e.g. scroll wheel locked). | `{ "kind": "interaction", "match": "body_scroll_locked" }` |

---

## 3. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `scope` | `string` | Yes | — | — | Domain scope. |
| `observation` | `object` | Yes | — | — | What was observed: signals present on the page. |
| `observation.signals` | `array` of `object` | No | — | — | Observed signals used for matching. Each signal provides kind, match, and optional locale. |
| `observation.type` | `string` | No | — | `consent_cmp`, `modal`, `paywall`, `login_wall`, `layout_shift`, `native_dialog`, `popover_open`, `custom` | Optional type filter for candidate ranking. Phenomenon type. 'consent\_cmp' = cookie/consent manager surface, 'modal' = generic blocking overlay or dialog, 'paywall' = subscription/payment gate, 'login\_wall' = sign-in gate, 'layout\_shift' = disruptive UI shift without a classic overlay, 'native\_dialog' = browser/native prompt such as permission or file picker, 'popover\_open' = anchored popover/dropdown surface, 'custom' = uncategorized site-specific phenomenon. |
| `topK` | `integer` | No | `1` | 1–10 | Optional number of ranked matches to return (1-10). Default 1. |
| `context` | `object` | No | — | — | Optional context filter. Mismatch against each phenomenon's effective context (phenomenon override with domain fallback) excludes that candidate. |
| `context.device` | `any` | No | — | — | Device type filter for phenomenon matching. Use null or omit to leave the device filter unset. |
| `context.locale` | `string or null` | No | — | ≥ 1 characters | Optional locale filter such as 'de-DE'. Use null or omit to leave the locale filter unset. |
| `context.auth` | `any` | No | — | — | Authentication state. 'anonymous' = not signed in, 'logged\_in' = signed in, 'unknown' = not enough evidence to classify. Use null or omit to leave the auth filter unset. |
| `context.route` | `string or null` | No | — | ≥ 1 characters | Optional route segment filter. Examples: '\_root', 'feed', '/jobs/list'. Use null or omit to leave the route filter unset. |

Capability bundle: `pks_learning` (load it with `nova.tools_bundle(bundle='pks_learning')`).
Tool category: `safe` (lowest risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 4. Example Call

```json
{
  "scope": "spiegel.de",
  "observation": {
    "type": "consent_cmp",
    "signals": [
      { "kind": "dom", "match": "#sp-consent-container" },
      { "kind": "text", "match": "Zustimmen und weiterlesen" },
      { "kind": "vendor", "match": "sourcepoint" }
    ]
  },
  "topK": 3
}
```

---

## 5. Return Value Structure

The response is flat (no nested `bestMatch`/`matches` wrapper): the top-level fields already describe the best match, and `topMatches` carries the ranked list (bounded by `topK`). `source` is `"domain"` for a domain-scoped phenomenon or `"platform"` for a global vendor-pattern fallback (see below); platform matches never carry `context` (`contextMatch` stays `null`).

```json
{
  "matched": true,
  "scope": "spiegel.de",
  "source": "domain",
  "contextMatch": null,
  "mismatches": [],
  "platformStableId": null,
  "applicabilityScore": null,
  "phenomenonId": "spiegel-cmp-reject",
  "phenomenonType": "consent_cmp",
  "confidence": 0.98,
  "score": 0.95,
  "minConfidence": 0.9,
  "context": {
    "device": null,
    "locale": null,
    "auth": null,
    "authScope": null,
    "routes": [],
    "source": "domain"
  },
  "playbook": {
    "policy": "reject_preferred",
    "actions": [
      { "type": "click", "selector": "button#btn-reject-all" }
    ]
  },
  "health": { "totalAttempts": 420, "successRate30d": 0.993 },
  "topMatches": [
    {
      "phenomenonId": "spiegel-cmp-reject",
      "phenomenonType": "consent_cmp",
      "confidence": 0.98,
      "score": 0.95,
      "minConfidence": 0.9,
      "context": { "device": null, "locale": null, "auth": null, "authScope": null, "routes": [], "source": "domain" },
      "source": "domain",
      "platformStableId": null,
      "applicabilityScore": null,
      "playbook": "(abbreviated, same shape as above)",
      "health": "(abbreviated, same shape as above)"
    }
  ],
  "domainHints": [],
  "ranking": {
    "model": "weighted_v1",
    "weights": { "confidence": 0.65, "health": 0.20, "trust": 0.10, "contextSpecificity": 0.05 }
  }
}
```

`health` and `playbook` are abbreviated here; both return the full stored objects. No match found returns `matched: false` with `topMatches` holding any near-misses below `minConfidence` (bounded by `topK`).

---

## 6. Operational Best Practices

* **Live DOM Signal Matching:** Pass exact DOM signals gathered from [`nova.read_dom`](../dom-and-reading/nova-read-dom.md) or [`nova.perceive`](../dom-and-reading/nova-perceive.md) in `signals`. Ensure the list contains unique, high-signal tokens (such as vendor IDs, distinct modal classes, or button text) rather than generic `div` selectors.
* **Threshold Gating (`minConfidence`):** The default `minConfidence` is 0.85 (or 0.90 for high-trust operations). If `matched: false` is returned, inspect `topMatches` for near-misses. If the top match has high confidence (e.g. 0.80) and consistent health, consider adjusting `minConfidence` or re-verifying DOM signals before executing manual actions.
* **Domain vs. Platform Hierarchy (`source`):** Nova checks domain-specific playbooks first (`source: "domain"`). If none match and the site uses a recognized third-party vendor (such as OneTrust or Cookiebot), Nova falls back to global platform heuristics (`source: "platform"`). Note that platform matches do not support contextual route filters (`contextMatch: null`).
* **Telemetry Loop Closure:** Always follow an executed `pks_match` action with [`nova.telemetry_report`](nova-telemetry-report.md). Without telemetry reports, positive executions will not reinforce playbook health scores, and failures will not register drift warnings.

---

## 7. Related Tools & Documentation

* [`nova.pks_get`](nova-pks-get.md) — Retrieve all phenomena registered for a domain.
* [`nova.pks_upsert`](nova-pks-upsert.md) — Save new phenomenon fingerprints after successful resolution.
* [`nova.telemetry_report`](nova-telemetry-report.md) — Report whether executing the playbook succeeded.
