# `nova.input_drag`

> **Executes a physical mouse drag-and-drop gesture from source coordinates to destination.**

* **Core Feature Guide:** [Drag & Drop](../../../core-features/browser-interaction/drag-and-drop/README.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

`nova.input_drag` presses a mouse button at the start coordinates, dispatches an evenly spaced number of mouse-move events (`steps`, default 10) toward the end coordinates, and releases — all through the browser's DevTools input pipeline, so the events are real input (`isTrusted: true`). The movement is linear between the steps: no jitter, no overshoot, no acceleration curve. Nova also hands the gesture to an in-page drag polyfill, so it drives HTML5 `draggable="true"` surfaces (sortable lists, Kanban boards) that plain mouse events cannot start on their own — the start point must sit on a draggable element, and the drop only lands where the page accepts it.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `targetId` | `string` | No | `"active"` | — | Target ID from nova.tabs (sandbox or browser tab ID), or 'active' / 'activeBrowserTab'. |
| `activateIfNeeded` | `boolean` | No | `true` | — | For an explicit concrete inactive targetId, temporarily activate that Nova target before physical pointer dispatch (the person sees that tab for that moment). Defaults true. Omitted/'active' targets are never auto-retargeted, and Nova never foregrounds the app window. |
| `restoreActiveTarget` | `boolean` | No | `true` | — | After automatic activation, restore the previously active Nova target whatever the outcome (navigation, popup, failure) if no user or competing target switch occurred. Ignored when no automatic activation happened. |
| `startSelector` | `string` | No | — | — | **Upcoming release, not published yet.** CSS selector of the element to drag, taken at its centre, instead of startX/startY. Safer than coordinates read earlier: the page may have scrolled since. It must be visible in the window. |
| `endSelector` | `string` | No | — | — | **Upcoming release, not published yet.** CSS selector of the element to drag to, taken at its centre, instead of endX/endY. It must be visible in the window. |
| `startX` | `number` | No | — | — | Preferred start X coordinate (CSS px, viewport-relative). Legacy alias: fromX. If both are provided, values must match. |
| `startY` | `number` | No | — | — | Preferred start Y coordinate (CSS px, viewport-relative). Legacy alias: fromY. If both are provided, values must match. |
| `endX` | `number` | No | — | — | Preferred end X coordinate (CSS px, viewport-relative). Legacy alias: toX. If both are provided, values must match. |
| `endY` | `number` | No | — | — | Preferred end Y coordinate (CSS px, viewport-relative). Legacy alias: toY. If both are provided, values must match. |
| `fromX` | `number` | No | — | — | Legacy alias for startX. Prefer startX. If both are provided, values must match. |
| `fromY` | `number` | No | — | — | Legacy alias for startY. Prefer startY. If both are provided, values must match. |
| `toX` | `number` | No | — | — | Legacy alias for endX. Prefer endX. If both are provided, values must match. |
| `toY` | `number` | No | — | — | Legacy alias for endY. Prefer endY. If both are provided, values must match. |
| `steps` | `integer` | No | `10` | 1–100 | Number of mouse moves on the way (more = smoother drag). With durationMs and no steps: about one per 16 ms. |
| `durationMs` | `integer` | No | — | 0–10000 | *Since 1.0.0-alpha.23.* How long the way from start to end takes. Left out: as fast as the page takes the moves. No other agent can click meanwhile, so no longer than needed. |
| `holdMs` | `integer` | No | `200` | 0–5000 | *Since 1.0.0-alpha.23.* How long the pointer stays on the end point, still pressed, before it lets go (it trembles by a pixel, so a sorting list looks at its target again). Raise it for lists with a longer animation or a zone that opens on hover; 0 lets go at once - on a touch device that flings. |
| `via` | `array` of `object` | No | — | ≤ 20 items | *Since 1.0.0-alpha.23.* Optional points to pass on the way, in order, e.g. to leave a column sideways first or to open a folder. |
| `button` | `string` | No | `"left"` | `left`, `middle`, `right` | Mouse button held during drag. |

Capability bundle: `browser_automation` (load it with `nova.tools_bundle(bundle='browser_automation')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova_input_drag",
  "arguments": {
    "targetId": "tab-1",
    "startX": 100,
    "startY": 200,
    "endX": 400,
    "endY": 200,
    "steps": 10
  }
}
```

### JSON-RPC Response
```json
{
  "content": [
    {
      "type": "text",
      "text": "Dragged (left) from (100,200) to (400,200)."
    }
  ],
  "structuredContent": {
    "targetId": "tab-1",
    "startX": 100,
    "startY": 200,
    "endX": 400,
    "endY": 200,
    "steps": 10,
    "button": "left",
    "actionDispatched": true
  }
}
```

There is no top-level `ok` field and no `distance`; `actionDispatched: true` only confirms the gesture was sent, not that the page accepted a drop.

---

## 4. Operational Best Practices

* **Slider Interaction:** Ideal for dragging volume sliders, range inputs, or Kanban cards.
* **Steps Interpolation:** Increase `steps` for more intermediate move events, useful for UIs that render a live preview based on the pointer position during the drag (e.g. sortable-list reorder previews). It does not change the motion into a curve and is not intended to evade drag-based bot detection — use `nova.input_drag_humanized` for that.

---

## 5. Related Tools

* [`nova.input_drag_humanized`](nova-input-drag-humanized.md)
* [`nova.input_move`](nova-input-move.md)
