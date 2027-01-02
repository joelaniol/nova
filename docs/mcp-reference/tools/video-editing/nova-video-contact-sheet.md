# `nova.video_contact_sheet`

> **Shows many moments of a video on one picture, from a file or a tab.**

* **Core Feature Guide:** [Video Composition & Rendering](../../../core-features/media-intelligence/video-editing/README.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Upcoming in v1.0.0-alpha.26 - not in a published release yet.** The current setup does not have this tool.

An agent cannot watch a video. `nova.video_contact_sheet` puts many moments of it on one picture, each with its time. Start with the whole video, then look closer at a part with `fromMs` and `toMs`.

The video is a file (`filePath`) or the one in a tab (`targetId`), for example on a video website. In a tab Nova holds the video for a few seconds and then puts it back: same place, same volume, running or paused as before. While an advertisement runs, Nova does not jump and says so. A copy-protected video gives no pictures.

For a file, the answer also names the hard cuts, the parts with movement and the parts where nothing changes. With `pick='scenes'` the sheet shows one picture for each shot.

The sheet is a JPEG in Nova's Exports folder.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `filePath` | `string` | No | — | — | Absolute path of a video file (mp4, mov, webm and what else Windows plays). Without it: the video in the tab. |
| `targetId` | `string` | No | — | — | The tab whose video to look at, from nova.tabs; default the active one. Not with filePath. |
| `selector` | `string` | No | — | — | With several videos in the page: the one meant (or an element around it). Default: the largest. |
| `fromMs` | `integer` | No | `0` | ≥ 0 | Start of the stretch, in the video's own time. |
| `toMs` | `integer` | No | — | ≥ 1 | Its end; default the end of the video. |
| `count` | `integer` | No | — | 1–60 | How many moments, evenly spread. Default 20; with everyMs or pick='scenes' at most this many. |
| `everyMs` | `integer` | No | — | ≥ 1 | Instead of count: one moment every so many ms from fromMs on. |
| `pick` | `string` | No | `"even"` | `even`, `scenes` | scenes: the middle of every shot between two cuts (files only, up to 20 minutes). |
| `columns` | `integer` | No | — | 1–10 | Pictures per row; default so that the sheet is about as wide as high. |
| `pictureWidth` | `integer` | No | — | 80–960 | Width of each picture in pixels; default so that the sheet is about 1560 wide. More to read small text. |

Capability bundle: `visual_evidence` (load it with `nova.tools_bundle(bundle='visual_evidence')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Examples

### JSON-RPC Request
```json
{
  "name": "nova.video_contact_sheet",
  "arguments": {
    "filePath": "C:\\Videos\\clip.mp4",
    "fromMs": 5000,
    "toMs": 7000,
    "everyMs": 100
  }
}
```

### JSON-RPC Response (shortened)
```json
{
  "structuredContent": {
    "ok": true,
    "filePath": "C:\\Users\\you\\AppData\\Local\\nova-cognitive\\Nova\\Exports\\Images\\video-contact-sheet-20270102-181500-3f2a.jpg",
    "momentsMs": [5000, 5100, 5200],
    "cutsMs": [6033]
  }
}
```

---

## 4. Errors

| Answer | Meaning |
| :--- | :--- |
| `video_contact_sheet.ad_playing` | An advertisement runs in the tab. Wait or skip it, then call again. |
| `video_contact_sheet.protected_video` | The video is copy-protected; its pictures are black. |
| `video_contact_sheet.no_video` | There is no video in the tab, or none at `selector`. |
| `video_contact_sheet.too_many_pictures` | More than 60 moments; the message names a step that fits. |
| `video_contact_sheet.video_unreadable` | Windows cannot read the file as a video. |

---

## 5. Related Tools

* [`nova.video_render`](nova-video-render.md) — Makes a clip from recordings, pictures or several videos
* [`nova.media_transcribe_start`](../media-and-transcription/nova-media-transcribe-start.md) — Writes down what is said in a video
