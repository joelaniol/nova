# `nova.beat_create`

> **Makes music for a clip from the moments of its picture, as WAV and MIDI.**

* **Core Feature Guide:** [Video Composition & Rendering](../../../core-features/media-intelligence/video-editing/README.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Upcoming in v1.0.0-alpha.26 - not in a published release yet.** The current setup does not have this tool.

`nova.beat_create` plays a beat that belongs to one clip. Your agent says how long the clip is and what happens when: a message pops up, a word hits, the camera sweeps over, the sound is cut. Nova picks a tempo whose beats fit the parts, puts a sound exactly on every mark and lets the music step back around it, so the sound is heard with its picture.

Every sound is calculated on your computer. No samples and no online service are used, so nothing in the result belongs to somebody else. The same request gives the same piece; another `seed` varies the noises.

The result is a WAV file for [`nova.video_render`](nova-video-render.md) (`music`) and a MIDI file with the same notes, for example as a starting point in a music program. The answer carries a picture of the piece with your marks in it.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `durationMs` | `integer` | Yes | — | 1000–300000 | Length of the piece: the clip's durationMs. |
| `marks` | `array` of `object` | No | — | ≤ 200 items | The moments of the picture that get a sound of their own. |
| `sections` | `array` of `object` | No | — | ≤ 60 items | The parts of the music, each up to the next one; before the first there is only what marks play. Default: a light start, the full beat, an ending. Change the part where the story turns. |
| `mood` | `string` | No | `"sneaky"` | `sneaky`, `bright`, `tense` | sneaky: minor, a walk on tiptoe (funny, curious). bright: major (a product, a success). tense: slower and dark (a problem, a warning). |
| `bpm` | `integer` | No | — | 60–180 | Beats per minute; leave it out and the best fit is chosen. Each section is stretched a little so it holds whole beats. |
| `seed` | `integer` | No | `7` | 0–1000000 | Another number varies the noises; the same number gives the same piece. |
| `saveDir` | `string` | No | — | — | Absolute folder for the files (needs 'Allow local files'); default Nova's recordings folder. |
| `fileName` | `string` | No | — | — | Name without ending; default 'beat'. Nothing is overwritten: a taken name gets a number. |
| `agentId` | `string` | No | — | — | Your agent identity. |

Capability bundle: `visual_evidence` (load it with `nova.tools_bundle(bundle='visual_evidence')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Examples

### JSON-RPC Request
```json
{
  "name": "nova.beat_create",
  "arguments": {
    "durationMs": 20000,
    "mood": "sneaky",
    "marks": [
      { "atMs": 1200, "kind": "pop" },
      { "atMs": 3400, "kind": "pop" },
      { "atMs": 6000, "kind": "hit" },
      { "atMs": 11000, "kind": "silence", "endMs": 12500 }
    ],
    "sections": [
      { "atMs": 0, "kind": "light" },
      { "atMs": 6000, "kind": "full" },
      { "atMs": 17200, "kind": "end" }
    ]
  }
}
```

### JSON-RPC Response (shortened)
```json
{
  "structuredContent": {
    "ok": true,
    "filePath": "C:\\Users\\you\\AppData\\Local\\nova-cognitive\\Nova\\Exports\\ScreenRecordings\\beat.wav",
    "midiPath": "C:\\Users\\you\\AppData\\Local\\nova-cognitive\\Nova\\Exports\\ScreenRecordings\\beat.mid",
    "durationMs": 20000,
    "bpm": 120.15,
    "drownedMarks": 0
  }
}
```

---

## 4. Errors

| Answer | Meaning |
| :--- | :--- |
| `Invalid params` | A mark or section lies outside the piece or has an unknown kind; the message names the allowed values. |
| `beat.write_failed` | The files could not be written, for example because the disk is full. |

---

## 5. Related Tools

* [`nova.video_render`](nova-video-render.md) — Lays the beat under the clip with `music`
* [`nova.audio_analyze`](../media-and-transcription/nova-audio-analyze.md) — Shows picture and sound of the finished clip on one time line
