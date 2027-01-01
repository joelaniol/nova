# `nova.audio_analyze`

Measures a finished recording like a mastering desk and compares it with recordings that sound right.

---

## 1. Overview

> [!NOTE]
> **Upcoming in v1.0.0-alpha.26 - not in a published release yet.** The current setup does not have this tool.

`nova.audio_analyze` reads an audio or video file on your computer and answers with figures: how loud it is, how much it varies, where its peaks lie, and how level, stereo width and phase are spread over ten frequency bands. With `compareWith` it sets the recording next to one to three references, for example a song whose sound you like, and names the difference per band.

An agent cannot hear, but it can look: with `showTimeline=true` the answer also carries a picture with thumbnails of the video, how strongly it changes, the waveform and every onset on one time line. `sync.soundAfterPictureMs` says how much later than the picture the sound comes as a whole, and `marks` compares moments of your own, such as cuts or messages. It also names marks whose sound is in time but drowned by a louder one right after (`louderSoundAfterMs`), which makes a clip feel late. Without a clear answer it says `null` instead of guessing.

It measures only. It does not listen, judge or change the file, and nothing leaves your computer. No other program such as ffmpeg is needed.

* **Core Architecture Guide:** [Media Intelligence](../../../core-features/media-intelligence/README.md)

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `path` | `string` | Yes | — | — | Absolute path of the audio or video file to measure. |
| `compareWith` | `array` of `string` | No | — | 1–3 items | Absolute paths of 1 to 3 reference recordings; the file is compared with their mean. An earlier version of the same song works too. |
| `showTimeline` | `boolean` | No | `false` | — | Adds a picture of the sound over time, for a video with what it shows at the same moment, and the figures in sync. About 10 seconds more for a minute of video. |
| `marks` | `array` of `object` | No | — | 1–200 items | Moments a sound should land on (a cut, a message, an impact); drawn across the picture and compared with the onsets. Implies showTimeline. At least four are needed for sync.soundAfterMarksMs. |
| `musicMap` | `boolean` | No | `false` | — | Adds how a piece of music is built: tempo, bars, quiet and full parts, stops, last hit, end, key, and where to listen first for a possibly wrong note. About 1 second more for a song. |
| `fromMs` | `integer` | No | — | ≥ 0 | The picture starts here, to look closely: 5 seconds show single frames. Implies showTimeline; the figures always cover the whole file. |
| `toMs` | `integer` | No | — | ≥ 1 | The picture ends here; default the end of the file. |

The tool also accepts the optional `_meta` object for call metadata, such as `_meta.intent` (a short reason for the call).

Capability bundle: `page_read_debug` (load it with `nova.tools_bundle(bundle='page_read_debug')`).
Tool category: `safe` (lowest risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Examples

### JSON-RPC Request
```json
{
  "name": "nova.audio_analyze",
  "arguments": {
    "path": "C:\\Music\\my-mix.mp3",
    "compareWith": ["C:\\Music\\reference.mp3"]
  }
}
```

### JSON-RPC Response (shortened)
```json
{
  "structuredContent": {
    "ok": true,
    "path": "C:\\Music\\my-mix.mp3",
    "codec": "MP3",
    "sourceSampleRate": 48000,
    "channels": 2,
    "durationSeconds": 301.26,
    "complete": true,
    "loudnessLufs": -13.5,
    "loudnessRangeLu": 9.6,
    "maxShortTermLufs": -10.1,
    "truePeakDbtp": 0,
    "truePeakIsMinimum": true,
    "fullScaleSamples": 3,
    "crestDb": 15.5,
    "correlation": 0.85,
    "highestFrequencyHz": 19877,
    "timelineStepSeconds": 10,
    "timelineDb": [-24.1, -17.9, -18.2],
    "bands": [
      {
        "band": "low_mids", "fromHz": 250, "toHz": 500,
        "levelDb": -10.7, "sidePercent": 10.2, "antiphasePercent": 5,
        "referenceLevelDb": -5, "levelDifferenceDb": -5.7,
        "referenceSidePercent": 3, "sideDifferencePoints": 7.2
      }
    ],
    "references": [{ "path": "C:\\Music\\reference.mp3", "loudnessLufs": -15.4 }]
  }
}
```

| Field | Meaning |
| :--- | :--- |
| `loudnessLufs`, `loudnessRangeLu`, `maxShortTermLufs` | Loudness of the whole recording, its range and its loudest three seconds, after EBU R128 / ITU-R BS.1770. |
| `truePeakDbtp` | Highest peak, also between the samples. `truePeakIsMinimum: true` means the decoder cut the peaks of a lossy file at 0 dB, so the real peak is higher. |
| `crestDb` | Distance from the average to the peak. A low value means the recording is strongly compressed. |
| `correlation` | Left against right: 1 is mono, 0 is unrelated, below 0 they cancel each other. `null` for a mono file. |
| `highestFrequencyHz` | Up to where there is sound. A low end can betray a poor source. |
| `timelineDb` | Average level per `timelineStepSeconds`. |
| `bands[].levelDb` | Level per octave, relative to the whole recording, so loud and quiet versions compare directly. |
| `bands[].sidePercent` | Width: how much of the band lies at the sides. |
| `bands[].antiphasePercent` | Share of moments in which left and right work against each other. High values tend to sound hollow and disappear on a mono speaker. |

`null` means there was nothing to measure, for example in silence. When a file cannot be measured, `ok` is `false` and `reasonCode` says why: `unsupported_container`, `decode_failed`, `corrupt_file`, `too_long` or `timeout`.

---

## 4. Operational Best Practices

* **Use a reference:** One recording the user likes says more than any target figure. An earlier version of the same song shows what a change really did.
* **Draw it:** The rows in `bands` go straight into [`nova.chart_create`](../files-and-documents/nova-chart-create.md) with `type: "line"`, `xKey: "band"` and `series: ["levelDb", "referenceLevelDb"]`.
* **Measure the file you hand out:** An MP3 can have higher peaks than the WAV it was made from.
* **Formats:** What Windows plays (MP3, M4A/AAC, WAV, FLAC, WMA, the sound of MP4 and MOV) and Opus in Ogg or WebM, up to 20 minutes per file. Requires the setting that lets agents read local files.
* **Sound from a page:** Record it first with [`nova.media_capture_start`](nova-media-capture-start.md).

---

## 5. Related Tools

* [`nova.media_file_info`](nova-media-file-info.md)
* [`nova.media_capture_start`](nova-media-capture-start.md)
* [`nova.chart_create`](../files-and-documents/nova-chart-create.md)
