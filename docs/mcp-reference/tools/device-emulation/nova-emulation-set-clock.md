# `nova.emulation_set_clock`

Sets the date and time a page sees, and fast-forwards it with its timers, for testing countdowns, midnight changes and deadlines.

---

## 1. Overview

> [!NOTE]
> **Upcoming.** This tool is part of the next release and not in the published version yet.

`nova.emulation_set_clock` gives one tab its own clock, much like Playwright's `page.clock`. `time` sets the moment the page sees, `advanceMs` skips ahead and fires every `setTimeout` and `setInterval` that falls due, and `paused` lets the date stand still. The clock is in place before the page's first script runs and stays across navigation until you clear it.

It covers `Date`, `Intl` date formatting, `Temporal.Now`, `performance.now`, `requestAnimationFrame` and timers. Servers, cookies and their expiry, web workers and CSS animations keep the real time.

* **Core Architecture Guide:** [Device Emulation & Responsive Testing](../../../core-features/device-emulation/README.md)

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `targetId` | `string` | No | `"active"` | — | Target ID from nova.tabs (sandbox or browser tab ID), or 'active' / 'activeBrowserTab'. |
| `time` | `string` | No | — | — | ISO date and time the page shall see, e.g. '2026-12-31T23:59:50' or '2026-12-31'. Without an offset it is the page's local time (the time zone from nova.emulation\_set\_locale when set). Setting it fires no timers; use advanceMs for that. |
| `advanceMs` | `number` | No | — | 0–315576000000 | Fast-forward by this many milliseconds, after time when both are given. Each timer that falls due fires once; timersFired says how many did. |
| `paused` | `boolean` | No | — | — | true: the date stands still until paused=false or a new time. false: it runs on. Omitted: stays as it is (running at first). |
| `clear` | `boolean` | No | `false` | — | true gives the tab the real date and time back. Not together with the other fields. |

Capability bundle: `device_emulation` (load it with `nova.tools_bundle(bundle='device_emulation')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Examples

### JSON-RPC Request
```json
{
  "name": "nova.emulation_set_clock",
  "arguments": {
    "time": "2026-12-31T23:59:50",
    "advanceMs": 20000
  }
}
```

### JSON-RPC Response
```json
{
  "content": [
    {
      "type": "text",
      "text": "The page's clock shows 2027-01-01 00:00:10 +01:00 and runs on."
    }
  ],
  "structuredContent": {
    "targetId": "tab-1",
    "time": "2027-01-01T00:00:10.000+01:00",
    "paused": false,
    "advancedMs": 20000,
    "timersFired": 2,
    "timersPending": 1,
    "reloadRecommended": false,
    "clearWith": "nova.emulation_set_clock(clear=true)"
  }
}
```

---

## 4. Operational Best Practices

* **Reload Once:** A page that was open before keeps the dates it has read and the timers it has set. Set the time, reload, then skip ahead; `reloadRecommended` tells you when this is needed.
* **Skip in Steps:** Each due timer fires once per skip, as after waking a sleeping computer. To see several ticks of an interval, skip in smaller steps.
* **Local Time:** A `time` without an offset is the page's local time, in the time zone set with `nova.emulation_set_locale` if there is one.
* **Real Servers:** Compare with care when the server sends dates: it still lives in the present.

---

## Related Tools

* [`nova.emulation_set_locale`](nova-emulation-set-locale.md) - Set the time zone the page's clock is read in.
* [`nova.emulation_clear_device_metrics`](nova-emulation-clear-device-metrics.md) - With `all=true`, ends every emulation of the tab, the clock included.
* [Device Emulation Category](README.md)
* [MCP Tool Catalog](../../tool-catalog.md)
