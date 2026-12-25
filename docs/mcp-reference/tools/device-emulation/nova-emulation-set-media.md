# `nova.emulation_set_media`

Emulates CSS media features like dark mode, reduced motion, high contrast, and print media.

---

## 1. Overview

`nova.emulation_set_media` overrides CSS media queries via CDP `Emulation.setEmulatedMedia`. It allows testing dark themes (`colorScheme: "dark"`), accessibility features, and print stylesheets. Features accumulate across calls: setting `colorScheme` then later `reducedMotion` leaves both active, merged over the tab's previously applied features; call `nova.emulation_clear_media` to revert everything at once.

* **Core Architecture Guide:** [Fingerprint & Identity Systems](../../../core-features/privacy/fingerprint-and-identity/README.md)

---

`pageVisibility: "hidden"` (upcoming in v1.0.0-alpha.23, see the table below) hides a background tab from its page for real, as when the user switches to another tab: `visibilitychange` fires, `document.visibilityState` is `hidden`, animation frames stop and timers slow down to about one per second. The answer's `pageVisibility` is read from the page. It does not work on the tab that is on screen. While the page is hidden, work in it with `nova.eval`; a click or a screenshot shows it for a moment. End it with `pageVisibility: "visible"` or `nova.emulation_clear_media`.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `targetId` | `string` | No | `"active"` | — | Target ID from nova.tabs (sandbox or browser tab ID), or 'active' / 'activeBrowserTab'. |
| `colorScheme` | `string` | No | — | `light`, `dark`, `no-preference` | Emulate prefers-color-scheme — use 'dark' to test dark mode. |
| `reducedMotion` | `string` | No | — | `reduce`, `no-preference` | Emulate prefers-reduced-motion — use 'reduce' to test motion-reduced layouts/animations. |
| `forcedColors` | `string` | No | — | `active`, `none` | Emulate forced-colors — use 'active' to test Windows High Contrast / forced-colors mode. |
| `contrast` | `string` | No | — | `more`, `less`, `custom`, `no-preference` | Emulate prefers-contrast. |
| `media` | `string` | No | — | `screen`, `print` | Emulate the CSS media type — use 'print' to preview print stylesheets. |
| `pageVisibility` | `string` | No | — | `hidden`, `visible` | **Upcoming release, not published yet.** 'hidden' really hides the tab from its page, as when the user switches to another tab: visibilitychange fires, document.visibilityState is 'hidden', requestAnimationFrame stops, timers run about once a second. Only for a background tab, not the one on screen; the answer's pageVisibility is read from the page. Nova otherwise keeps a claimed background tab visible for its page. While hidden, work with nova.eval; a click or a screenshot shows the page for a moment. 'visible' ends it. |

Capability bundle: `device_emulation` (load it with `nova.tools_bundle(bundle='device_emulation')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Examples

### JSON-RPC Request
```json
{
  "name": "nova.emulation_set_media",
  "arguments": {
    "colorScheme": "dark",
    "reducedMotion": "reduce"
  }
}
```

### JSON-RPC Response
```json
{
  "content": [
    {
      "type": "text",
      "text": "Emulated media features applied."
    }
  ],
  "structuredContent": {
    "targetId": "tab-1",
    "colorScheme": "dark",
    "reducedMotion": "reduce",
    "forcedColors": null,
    "contrast": null,
    "media": null,
    "devToolsOpen": false
  }
}
```

---

## 4. Operational Best Practices

* **Dark Mode QA:** Set `colorScheme: "dark"` before taking screenshots to audit high contrast legibility and dark theme styling.
* **Print Stylesheets:** Set `media: "print"` before calling `nova.save_pdf` to ensure clean print layout rendering.

---

## Related Tools

* [Media Features & Visual Themes](../../../core-features/device-emulation/media-features-and-themes/README.md) — Additive media state merge, dark mode, reduced motion, and print emulation.
* [`nova.emulation_clear_media`](nova-emulation-clear-media.md) - Clear emulated media features.
* [`nova.save_pdf`](../visual-evidence/nova-save-pdf.md) - Render PDF page.
* [Device Emulation Category](README.md)
* [MCP Tool Catalog](../../tool-catalog.md)
