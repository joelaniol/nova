# `nova.beat_create`

> **Sketches a piece of music as WAV and MIDI, as a template for a music model.**

* **Core Feature Guide:** [Video Composition & Rendering](../../../core-features/media-intelligence/video-editing/README.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Upcoming in v1.0.0-alpha.26 - not in a published release yet.** The current setup does not have this tool.

`nova.beat_create` shows a music model such as Suno how a piece could sound. It is a sketch, not a finished song: the music model makes the real piece from it.

Your agent says who plays (piano, strings, pad, guitar, pizzicato, music box, brass, choir, bass, drums), which mood it has and what happens when. The first instrument that can carries the tune, the others accompany it, and each section may have its own instruments. For a clip, marks put accents on its cuts and impacts. Nova picks a tempo whose beats fit the parts.

The answer also has `musicPrompt`: the same idea in words, with mood, key, tempo, instruments and structure, ready for the style field of the music model. Upload the WAV file there as the audio idea. Before you publish the finished piece, check what the plan you use with that service allows.

Every sound is calculated on your computer. No samples and no online service are used, so nothing in the result belongs to somebody else. The same request gives the same piece; another `seed` gives another tune.

Beside the WAV file lies a MIDI file with the same notes, for a music program. The answer carries a picture of the piece with your marks in it. The finished piece goes under your clip with [`nova.video_render`](nova-video-render.md) (`music`).

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `durationMs` | `integer` | Yes | — | 1000–300000 | Length of the piece; for a clip its durationMs. |
| `marks` | `array` of `object` | No | — | ≤ 200 items | Moments that get a sound of their own. beatMarks in the result of nova.video\_render (also with dryRun) lists a clip's cuts, camera moves, clicks and messages in this form. |
| `sections` | `array` of `object` | No | — | ≤ 60 items | The parts of the music, each up to the next one; before the first there is only what marks play. Default: a light start, the full part, an ending. Change the part where the story turns. |
| `instruments` | `array` of `string` | No | — | 1–10 items | Who plays, e.g. \['piano','strings'\] or \['strings','brass','choir','bass','drums'\]. The first of piano, strings, guitar, pluck, music\_box, brass carries the tune. pad and choir hold chords, pluck is pizzicato. Default: pluck, bass and drums. |
| `mood` | `string` | No | `"sneaky"` | `sneaky`, `bright`, `tense`, `calm`, `sad`, `epic` | sneaky: minor, a walk on tiptoe (funny, curious). bright: major (a product, a success). tense: slower and dark (a problem, a warning). calm: slow major (a story, background). sad: slow minor. epic: big minor (a trailer). |
| `bpm` | `integer` | No | — | 60–180 | Beats per minute; leave it out and the best fit is chosen. Each section is stretched a little so it holds whole beats. |
| `seed` | `integer` | No | `7` | 0–1000000 | Another number gives another tune (with instruments) and varies the noises; the same number gives the same piece. |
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
    "mood": "calm",
    "instruments": ["piano", "strings"],
    "marks": [
      { "atMs": 6000, "kind": "hit" }
    ],
    "sections": [
      { "atMs": 0, "kind": "light", "instruments": ["piano"] },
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

* [`nova.video_render`](nova-video-render.md) — Lays the finished piece under the clip with `music`
* [`nova.audio_analyze`](../media-and-transcription/nova-audio-analyze.md) — Shows picture and sound of the finished clip on one time line
