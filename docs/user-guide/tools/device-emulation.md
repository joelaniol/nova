# Device, Clock & Environment Emulation

> [!NOTE]
> Nova AI Workspace lets both humans and AI agents simulate mobile devices, custom viewports, touch input, CSS media features (dark mode, reduced motion, print), locales, timezones, geolocation, user agents, and virtual clocks per tab — without changing your Windows settings.

---

## 1. Using Device Emulation in the Toolbar

Click the **Device emulation** indicator in Nova's toolbar to pick a phone or tablet preset or enter a custom size. While a preset is active, a summary shows what is simulated, and **End emulation** restores the browser's native identity. For iPhone and iPad presets, **Identify as Android** keeps the same screen size, pixel ratio, and touch behavior while identifying as the underlying browser engine.

---

## 2. Programmatic Emulation (`nova.emulation_*`)

* **Device & Viewport:** [`nova.emulation_use_device`](../../mcp-reference/tools/device-emulation/nova-emulation-use-device.md) applies a named device preset (viewport, DPR, touch, and user agent) in one call. [`nova.emulation_set_device_metrics`](../../mcp-reference/tools/device-emulation/nova-emulation-set-device-metrics.md) and [`nova.emulation_clear_device_metrics`](../../mcp-reference/tools/device-emulation/nova-emulation-clear-device-metrics.md) control custom dimensions; [`nova.emulation_set_viewport_frame`](../../mcp-reference/tools/device-emulation/nova-emulation-set-viewport-frame.md) configures the host frame outline.
* **Touch & User Agent:** [`nova.emulation_set_touch`](../../mcp-reference/tools/device-emulation/nova-emulation-set-touch.md) enables touch simulation and max touch points; [`nova.emulation_set_user_agent`](../../mcp-reference/tools/device-emulation/nova-emulation-set-user-agent.md) overrides the HTTP `User-Agent`, `navigator.userAgent`, and client hints.
* **Media Features:** [`nova.emulation_set_media`](../../mcp-reference/tools/device-emulation/nova-emulation-set-media.md) and [`nova.emulation_clear_media`](../../mcp-reference/tools/device-emulation/nova-emulation-clear-media.md) emulate dark/light mode, `prefers-reduced-motion`, high contrast, print media, and `pageVisibility: 'hidden'`.
* **Locale, Timezone & Geolocation:** [`nova.emulation_set_locale`](../../mcp-reference/tools/device-emulation/nova-emulation-set-locale.md) and [`nova.emulation_clear_locale`](../../mcp-reference/tools/device-emulation/nova-emulation-clear-locale.md) override browser locale, timezone, and coordinates.
* **Virtual Clock *(since 1.0.0-alpha.23)*:** [`nova.emulation_set_clock`](../../mcp-reference/tools/device-emulation/nova-emulation-set-clock.md) sets the date and time a page sees and fast-forwards timers to test countdowns, midnight transitions, and deadlines.
* **Consistency Check:** [`nova.device_diagnostics`](../../mcp-reference/tools/device-emulation/nova-device-diagnostics.md) verifies whether the page, cross-origin iframes, and workers all see the same emulated device.

---

## 3. Related Documentation

* **[Device Emulation Architecture](../../core-features/device-emulation/README.md)** — Technical internals of CDP overrides and responsive testing.
* **[Device Emulation Tool Reference](../../mcp-reference/tools/device-emulation/README.md)** — Full parameter schemas for all 12 tools.
* **[Tools Overview](README.md)** — Master hub for all built-in workspace tools.
