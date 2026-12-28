# `nova.screen_record_mark`

> **Marks a moment of your running screen recording, with a lossless picture of it.**

* **Core Feature Guide:** [Visual Evidence & Auditing](../../../research/evidence-verification-mode-evm/README.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Available since 1.0.0-alpha.21.**

A recording started with [`nova.screen_record_start`](nova-screen-record-start.md) keeps a timeline next to the video: every MCP tool call and every change Nova observed in the picture. `nova.screen_record_mark` adds the moments that matter for your claim - "clicked Save", "error banner visible" - so you and anyone checking your work can find them without watching the whole video.

The mark lands on the first video frame that can show what happened at that moment; pauses are taken into account. With `capture` (on by default) Nova also saves that frame as a PNG - sharper than any frame decoded from the video, and blacked out in the same places as the video.

Only the agent that started the recording can mark it. Read the result with [`nova.screen_record_inspect`](nova-screen-record-inspect.md).

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `label` | `string` | Yes | — | 1–200 characters | What this moment shows. |
| `capture` | `boolean` | No | `true` | — | Also save a PNG of the frame. |
| `selector` | `string` | No | — | — | Where this moment's proof is on the shown page (e.g. the table row you checked): Nova measures the element now and keeps its place on the timeline in video pixels (box), for effects that point at it. Not found = the mark is refused (video.element\_not\_found); nothing is guessed. |
| `rect` | `object` | No | — | — | Instead of selector: the place in CSS pixels of the shown page. |
| `rect.x` | `number` | Yes | — | — | Left coordinate of the rectangle in CSS pixels. |
| `rect.y` | `number` | Yes | — | — | Top coordinate of the rectangle in CSS pixels. |
| `rect.width` | `number` | Yes | — | — | Width of the rectangle in CSS pixels. |
| `rect.height` | `number` | Yes | — | — | Height of the rectangle in CSS pixels. |
| `check` | `object` | No | — | — | A check this moment shows - Nova compares the two values itself and returns its verdict (ok, reason); in a clip ok=true becomes a green tick and reason='different' a red cross, any other reason neither. Numbers compare as numbers: spaces and thousands separators ignored, decimal comma or point; a single separator followed by exactly three digits ('17,098', '9.984') is ambiguous without a locale and fails with reason number\_ambiguous. Your own ok can only take the tick away (checkMismatch when Nova disagrees). |
| `check.item` | `string` | Yes | — | ≤ 120 characters | What is checked, e.g. 'Russia'. |
| `check.expected` | `string` | Yes | — | ≤ 120 characters | The source value exactly as shown, e.g. '17,098,246'. |
| `check.actual` | `string` | Yes | — | ≤ 120 characters | The value under test exactly as shown, e.g. '17.098.246'. |
| `check.unit` | `string` | No | — | ≤ 20 characters | A unit to strip from both ends, e.g. 'km²'. Not needed when both values carry the same currency or short unit ('40 €' and '40,00 €' are equal). |
| `check.tolerance` | `number` | No | `0` | 0–0.1 | Relative tolerance: 0.001 = ±0.1 %. 0 = equal. |
| `check.expectedLocale` | `string` | No | — | `de`, `en` | How expected is formatted: 'de' (1.234,5) or 'en' (1,234.5). |
| `check.actualLocale` | `string` | No | — | `de`, `en` | How actual is formatted. |
| `check.ok` | `boolean` | No | — | — | Your own verdict (optional); it never overrides Nova's. |
| `caption` | `string` | No | — | ≤ 80 characters | The clip's text for this moment, two to five words ('Source: Wikipedia'); nova.video\_render(captionsFromMarks=true or fromMarks=true) shows it. Without caption a short label (up to 40 characters) serves for captionsFromMarks, not for fromMarks. |
| `role` | `string` | No | — | `task`, `step`, `check`, `result` | The mark's part in the clip (nova.video\_render fromMarks=true): 'task' opens the clip with the task (set it first), 'step' starts a chapter - mark it once its result is on screen; the chapter then begins where that picture appeared (a change of at least a quarter of the picture up to 5 s before the mark, otherwise at the mark) - 'check' is a compared value (needs check and best selector or rect: focus, tick, result card), 'result' starts the closing chapter over the checks before it, green only when Nova found all of them equal. |
| `headline` | `string` | No | — | ≤ 80 characters | For role task, step or result: the chapter's headline, about 22 characters ('Excel created.'). Without it a label of up to 40 characters serves. |
| `kicker` | `string` | No | — | ≤ 32 characters | For role task, step or result: the small line above the headline, one word ('Export'). |
| `accent` | `string` | No | — | ≤ 80 characters | For role task, step or result: one word of the headline in the accent colour ('Excel'). |
| `callout` | `string` | No | — | ≤ 60 characters | **Upcoming release, not published yet.** A label the clip points at this place with - a frame, an arrow and two to five words ('New export button'). Needs selector or rect. nova.video\_render shows it with fromMarks=true or callouts='fromMarks'. |
| `agentId` | `string` | No | — | — | The agentId you started the recording with. |

Capability bundle: `visual_evidence` (load it with `nova.tools_bundle(bundle='visual_evidence')`).
Tool category: `safe` (lowest risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova.screen_record_mark",
  "arguments": {
    "label": "verified tax calculation",
    "role": "check",
    "headline": "Total amount verified",
    "kicker": "Audit",
    "accent": "verified",
    "selector": "#invoice-total",
    "check": {
      "item": "Total tax",
      "expected": "19.00 EUR",
      "actual": "19.00 EUR"
    }
  }
}
```

### JSON-RPC Response
```json
{
  "content": [
    {
      "type": "text",
      "text": "Mark 'verified tax calculation' recorded at frame 142 (time: 4733 ms)."
    }
  ],
  "structuredContent": {
    "ok": true,
    "status": "marked",
    "label": "verified tax calculation",
    "frameIndex": 142,
    "timestampMs": 4733,
    "snapshotSaved": true,
    "check": {
      "item": "Total tax",
      "ok": true,
      "verdict": "match"
    }
  }
}
```

---

## 4. Operational Best Practices

* **Assign Semantic Roles (`role`):** Use `role: "task"` for the initial hook, `role: "step"` when new UI sections load, `role: "check"` for verified data points, and `role: "result"` for the final outcome. This allows [`nova.video_render`](../video-editing/nova-video-render.md) with `fromMarks: true` to generate structured chapters and pacing automatically.
* **Anchor with Selectors:** When marking verified values, always provide `selector` or `rect`. Nova records the bounding box in video coordinates, allowing the renderer to apply spotlight focus, dimming, and checkmark ticks directly over the relevant UI element.
* **Keep Headlines Concise:** Keep `headline` strings under 25 characters and `kicker` to a single descriptive word. These strings render directly into video overlays and need to fit within mobile vertical feed viewports.

---

## 5. Related Tools

* [`nova.screen_record_assert`](nova-screen-record-assert.md) — Asserts visual properties against timeline checkpoints.
* [`nova.screen_record_start`](nova-screen-record-start.md) — Starts a screen recording session.
* [`nova.screen_record_stop`](nova-screen-record-stop.md) — Finalizes recording and produces video evidence.
* [`nova.screen_record_inspect`](nova-screen-record-inspect.md) — Inspects recording timeline marks and manifests.
