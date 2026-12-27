# Device Emulation & Responsive Testing

Mobile viewport simulation, touch event emulation, user agent overriding, and dark mode toggles.

* **Core Architecture Guide:** [Device Emulation & Responsive Testing](../../../core-features/device-emulation/README.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

<!-- generated:tool-list (from the tool pages in this folder; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
## Tool Inventory (12 Tools)

Capability bundles of these tools: `device_emulation`, `page_read_debug`.

| Tool | What it does |
| :--- | :--- |
| **[`nova.device_diagnostics`](nova-device-diagnostics.md)** | Checks whether every layer of a tab - the page, its embedded frames of other sites and its workers - sees the same device, and the device you asked Nova to emulate. |
| **[`nova.emulation_clear_device_metrics`](nova-emulation-clear-device-metrics.md)** | Clears viewport device metrics overrides, restoring normal window-sized rendering. |
| **[`nova.emulation_clear_locale`](nova-emulation-clear-locale.md)** | Clears all locale, timezone, and geolocation overrides, reverting to host system settings. |
| **[`nova.emulation_clear_media`](nova-emulation-clear-media.md)** | Clears all emulated CSS media features, reverting to host system theme and display settings. |
| **[`nova.emulation_set_clock`](nova-emulation-set-clock.md)** | Sets the date and time a page sees, and fast-forwards it with its timers, for testing countdowns, midnight changes and deadlines. |
| **[`nova.emulation_set_device_metrics`](nova-emulation-set-device-metrics.md)** | Overrides the viewport dimensions, device scale factor (DPR), and mobile layout behavior for a tab. |
| **[`nova.emulation_set_locale`](nova-emulation-set-locale.md)** | Emulates browser locale, timezone, and geolocation coordinates for testing localized content. |
| **[`nova.emulation_set_media`](nova-emulation-set-media.md)** | Emulates CSS media features like dark mode, reduced motion, high contrast, and print media. |
| **[`nova.emulation_set_touch`](nova-emulation-set-touch.md)** | Enables or disables touch event simulation and sets the maximum touch points reported by the browser. |
| **[`nova.emulation_set_user_agent`](nova-emulation-set-user-agent.md)** | Overrides the HTTP User-Agent header, navigator.userAgent, and client hints for a tab. |
| **[`nova.emulation_set_viewport_frame`](nova-emulation-set-viewport-frame.md)** | Configures the visual outline rendered around an emulated device viewport in the host UI. |
| **[`nova.emulation_use_device`](nova-emulation-use-device.md)** | Applies a named device preset (viewport, DPR, touch capabilities, and user agent) in a single atomic call. |
<!-- /generated:tool-list -->

---

## Related Documentation

* [MCP Protocol & Transport Specifications](../../protocol-and-transport.md)
* [Agent Integration Hub](../../../integration/README.md)
* [Core Features Hub](../../../core-features/README.md)
