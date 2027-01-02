# Session Recordings

> [!NOTE]
> A session recording keeps what a tab did: requests, console output, errors, clicks and copies of the page. You or your agent can look into it afterwards, without repeating the action that failed.

---

## 1. What It Is For

* A form was sent and nothing happened. What did the server answer?
* A page shows an error only now and then. What was different that time?
* A website changed. Which of its requests look different today?

An agent makes the recording and reads it. You ask in plain words:

* "Record this tab, then repeat the search and tell me why it fails."
* "Record this website for two weeks and tell me which errors keep coming back."

---

## 2. While a Recording Runs

* A recording dot appears in Nova's toolbar. Click it to see **Active recordings** and what is recorded, and to **Stop** one.
* Long recordings are also listed in the [agents panel](../agents/agents-panel.md) under **Continuous recordings**, with the time left and the space used.

---

## 3. Record for Days or Weeks

> **Available since 1.0.0-alpha.23.**

A recording can run for up to 30 days, for one tab or for every tab of one website, within a storage limit. Nova tells you when it starts, is extended, nears its end and ends. If the agent set it up that way, it continues after a restart of Nova.

Over such a time an agent can keep an overview instead of the raw traffic: the shape of a site's API, its errors grouped by kind, or which logins and tokens the site uses, never their values.

> [!IMPORTANT]
> A recording can contain anything the page showed or sent, including personal data. Record only your own accounts, or with permission. See the [Acceptable Use Policy](../../../ACCEPTABLE-USE.md).

---

## 4. Settings and Privacy

Open **Settings → Developer options → Debug & recording → Session recording**:

| Setting | What it does |
|---|---|
| **Allow session recording** | Switches session recordings on or off, for agents too |
| **Show recording indicator in toolbar** | Shows the recording dot |
| **Auto-delete after (days)** | Nova deletes older recordings by itself; 7 days at first |
| **Storage limit (MB)** | Space all recordings may use together |
| **Maximum concurrent recordings** | How many may run at once |
| **Default capture scope** | What is captured without further prompts whenever a recording starts |
| **Timestamp recordings by an outside authority** *(since 1.0.0-alpha.23)* | See below; off at first |

Recordings are stored only on this PC, and every entry is encrypted for your Windows account.

---

## 5. Pass a Recording On

Ask your agent to export it:

* "Export this recording as a HAR file." The developer tools of other browsers can open it.
* "Export it as a package someone else can check." *(since 1.0.0-alpha.23)* The other person can check without Nova that nothing was changed.
* "Put these three recordings into one case file." *(since 1.0.0-alpha.23)* It comes with a report and a common timeline.

With the **timestamp** switched on, an outside authority confirms that a finished recording existed at that time. Nova sends it only a checksum, nothing of the content.

An export is readable, unlike the recording itself. Look through it before you pass it on.

---

## 6. Screen Video Recording & Timeline Visual Assertions

In addition to tab-scoped event streams, Nova includes a hardware-accelerated **Screen Video Recording** engine designed for capturing live visual evidence, creating demo videos, and validating visual UI assertions:

* **Starting & Stopping Screen Videos:**
  * Agents initiate window video capture using [`nova.screen_record_start`](../../mcp-reference/tools/visual-evidence/nova-screen-record-start.md).
  * *(since 1.0.0-alpha.25)* A tab can be recorded in the background while you keep working in another one, also larger than your screen. Nova asks you separately for that. A red light marks the tab, and the recording waits while you look at it.
  * Video is encoded directly to an MP4 container in Nova's isolated helper process with zero impact on browser responsiveness.
  * Check live recording state with [`nova.screen_record_status`](../../mcp-reference/tools/visual-evidence/nova-screen-record-status.md) and finalize the video with [`nova.screen_record_stop`](../../mcp-reference/tools/visual-evidence/nova-screen-record-stop.md).
* **Marking Timeline Checkpoints (`nova.screen_record_mark`):**
  * When a key event occurs during automation (e.g. navigation starts, a modal opens, or an error banner renders), the agent can mark the moment on the video timeline.
  * Each mark saves a lossless keyframe image and timestamps the timeline for easy post-mortem navigation.
* **Automated Visual Assertions (`nova.screen_record_assert`):**
  * Agents frequently need to verify time-sensitive visual claims, such as *"the confirmation banner appears within two seconds"* or *"the checkout spinner disappears after clicking submit"*.
  * [`nova.screen_record_assert`](../../mcp-reference/tools/visual-evidence/nova-screen-record-assert.md) continuously checks the visual claim against running video frames.
  * It records whether the assertion passed or failed, measures the exact elapsed time, and places the result on the video's timeline accompanied by a keyframe image.
* **Timeline Inspection & Contact Sheets (`nova.screen_record_inspect`):**
  * Once a screen recording is complete, agents inspect the visual evidence without re-watching the video.
  * Returns an executive summary, duration, marked timestamps, visual assertion results, and an assembled multi-frame contact sheet.

---

## 7. Video Composition, Editing & Template Rendering (`nova.video_render`)

Raw screen recordings frequently capture idle delays, pauses, or off-target window areas that distract human reviewers. Nova includes an on-device video editing engine that transforms raw recordings into concise, branded presentation clips:

```mermaid
flowchart LR
    RawRecord["Raw MP4 Recording<br>+ timeline.json"] --> DryRun["1. Pre-Flight Check<br>dryRun: true (Plan in ~1 s)"]
    DryRun --> RenderPass["2. Outrider Render Pass<br>(MP4, WebM, GIF, Lossless Cut)"]
    RenderPass --> FormattedClip["3. Styled Presentation Clip<br>(4:5 Scene Grid, Proof Callouts)"]
```

*(since 1.0.0-alpha.26)* A clip does not need a recording: your agent can also make it from pictures, for example screenshots of Nova, with fades, captions, and a ring where it clicked.

*(since 1.0.0-alpha.26)* Your agent can also put several videos together into one clip, for example two recordings and a video from your phone. Size, speed and sound may differ. Each one follows with a hard cut or a fade, and captions and music run across all of them.

*(since 1.0.0-alpha.26)* To know what is in a video, your agent does not have to play it: it gets many moments on one picture, each with its time. This works with a video file and with a video in a tab, which then stands where it stood before. In a file it also finds the cuts.

*(since 1.0.0-alpha.26)* A clip can also move like a film: your agent sends a camera through the picture, with calm rides, fast pans, hard hits onto a single word, a sweep to the side, leaning pictures, and cuts. Between two parts, the next one can swipe in. Just say what you like, for example "make it livelier and zoom in on the button".

*(since 1.0.0-alpha.26)* A conversation becomes a clip without any recording: give your agent the lines and who says them, for example "make a video of this dialogue". Nova draws the chat, types the messages at reading speed, and films it calmly or, for fast banter, with a lively camera from line to line. Pictures and emojis work too.

*(since 1.0.0-alpha.26)* Your agent can lay your own pictures and texts over a clip: a sticker, a figure, a logo or a speech bubble from a PNG with a transparent background. Each one comes in, moves and leaves as you like, or sticks to a place in the recording and follows the camera. Just say what you want to see, for example "put my logo in the top right corner and let a coffee cup pop up at second three".

Videos work as well, including ones filmed in front of a green or blue screen: Nova removes the background, even around hair, and shows the person over your clip. Say for example "put me in the bottom right corner and take out the green screen".

*(since 1.0.0-alpha.26)* Some ideas no recording can show: numbers that count up, a logo that flies in, a small product scene. Your agent writes them as a web page and films it picture by picture, so the movement is perfectly smooth, at up to 60 pictures a second. You can minimize Nova meanwhile. An animated page from the web works the same way. Say for example "make a ten-second clip where our three numbers count up one after the other". Nova films in a hidden private tab, so you can keep working and nothing of your own accounts is in the picture. It also notices when a movement jolts and tells your agent where.

*(since 1.0.0-alpha.26)* You can put music, a voice, and effects under a clip, up to eight files: give them to your agent and say what belongs where. Music goes down by itself while somebody speaks, one song changes smoothly into the next, and a finished song is made as long as your clip, with its last hit on the picture you name. The clip can also open and close in black or white. A song goes under a finished MP4 within seconds, and its picture stays exactly as it was. Your agent can also sketch an idea for the music, for example with piano and strings, and write the description that goes with it. Give both to a music service such as Suno, which makes the real piece from them. Your agent cannot hear music, but Nova shows it picture and sound side by side and measures whether a beat lands on its picture. Nova also points out places that may flicker, so your agent can fix them before you share the clip.

### 1. Automated Storytelling from Timeline Marks (`fromMarks: true`)
Rather than calculating manual millisecond cuts, agents instruct Nova to construct the narrative directly from chronological timeline markers dropped during execution:
```json
{
  "name": "nova.video_render",
  "arguments": {
    "template": "nova-linkedin",
    "fromMarks": true,
    "resultCard": {
      "title": "Quarterly Reconciled",
      "sourceLabel": "Source ERP",
      "targetLabel": "Live Portal"
    },
    "endCard": {
      "text": "Audit Complete.\nZero Discrepancies.",
      "cta": "Explore Report"
    }
  }
}
```
* **Opening Hook:** Markers with `role: "task"` automatically establish the opening chapter, playing for exactly 1.8 seconds.
* **Mutation Synchronization:** Markers with `role: "step"` bind backwards up to 5,000 ms to the preceding visual DOM mutation ($\ge 25\%$ area), revealing the step text as the page settles.
* **Semantic Verification:** Concluding chapters (`role: "result"`) are highlighted in semantic green (`#55D6A4`) only if every UI check in the run passed.

### 2. Visual Proof Effects (`proofFocus`) & Automatic Pacing (`proofPace`)
* **Focus Highlighting:** Verified UI assertions dim the surrounding screen with a dark veil (`#0A0D14` at 50% opacity), spotlighting the exact DOM element box.
* **Dynamic Morphing:** Consecutive checks within 2.5 seconds morph smoothly between elements in 200 ms, followed by an authoritative green checkmark ($\checkmark$) 133 ms after settlement.
* **Human-Readable Pacing:** `proofPace: true` ensures that rapid automated checks are held for ~650 ms per item and 1,200 ms on the final check, making high-speed agent interactions easy to follow on video.

### 3. Pre-Flight Dry Runs (`dryRun: true`)
Before committing to full video rendering, agents test timing, font sizes, contrast, and layout constraints using `dryRun: true`:
* Compiles the editorial plan and verifies all material and render checks in approximately 1 second.
* Returns `{ ok, plan, durationMs, checks, segments }` without decoding frames or writing output files.

### 4. Lossless Stream Cuts (`lossless: true`)
When preparing bug reports or minimal reproduction attachments:
* Setting `lossless: true` with `format: "mp4"` triggers an instantaneous keyframe stream copy via `Mp4Remux`.
* Retains original H.264 video bytes and synchronized AAC audio with zero re-encoding loss.

### 5. Audio, Music Sketches & Sync (`nova.beat_create`, `nova.audio_analyze`)

*Upcoming in 1.0.0-alpha.26, not published yet.*

* **Music & multi-track sound (`audioTracks`, `music`, `recordedSound`):** Lay up to eight audio tracks under an MP4 or WebM clip with `crossfadeMs`, automatic ducking while speech plays (`duckDb`), `volumePoints`, `fit` (matching clip length by whole bars), and `anchor` (aligning a hit to a frame). With `lossless=true` on an existing MP4, Nova replaces or adds sound in seconds without re-encoding the video frames.
* **Music sketches (`nova.beat_create`):** Generates a local WAV and MIDI sketch from `instruments`, `sections`, and `marks` (such as `beatMarks` from `nova.video_render`), plus a matching `musicPrompt` for music models like Suno.
* **Audio measurement & sync (`nova.audio_analyze`):** Measures loudness, true peaks, frequency balance, and stereo width of an audio or video file, compares it against up to three references (`compareWith`), and with `showTimeline=true` and `marks` shows picture and sound on one timeline with the measured offset (`sync`).

---

## 8. AI Agent Integration

AI coding agents leverage session, screen recording, and video rendering tools for self-verification, visual assertions, and automated reporting:

* **Session Event Tools:**
  * [`nova.session_record_start`](../../mcp-reference/tools/session-recording/nova-session-record-start.md): Begins recording a target tab with custom permission classes.
  * [`nova.session_record_query`](../../mcp-reference/tools/session-recording/nova-session-record-query.md): Queries captured events with filtering by timestamp, event type, and status code.
  * [`nova.session_record_interactions`](../../mcp-reference/tools/session-recording/nova-session-record-interactions.md): Lists user and agent clicks, inputs, and element targets.
  * [`nova.session_record_dom_snapshot`](../../mcp-reference/tools/session-recording/nova-session-record-dom-snapshot.md): Retrieves complete serialized DOM keyframes.
  * [`nova.session_record_stop`](../../mcp-reference/tools/session-recording/nova-session-record-stop.md): Finalizes the recording session.
* **Visual Evidence & Screen Video Tools:**
  * [`nova.screen_record_start`](../../mcp-reference/tools/visual-evidence/nova-screen-record-start.md): Launches a video capture of the Nova window.
  * [`nova.screen_record_mark`](../../mcp-reference/tools/visual-evidence/nova-screen-record-mark.md): Places a timestamped marker with a lossless frame snapshot.
  * [`nova.screen_record_assert`](../../mcp-reference/tools/visual-evidence/nova-screen-record-assert.md): Evaluates visual UI assertions against running frames.
  * [`nova.screen_record_inspect`](../../mcp-reference/tools/visual-evidence/nova-screen-record-inspect.md): Retrieves the timeline, assertion logs, and contact sheet.
  * [`nova.screen_record_stop`](../../mcp-reference/tools/visual-evidence/nova-screen-record-stop.md): Finalizes the screen recording.
* **Video Composition & Rendering Tools:**
  * [`nova.video_render`](../../mcp-reference/tools/video-editing/nova-video-render.md): Compiles screen recordings into styled MP4, WebM, or GIF presentation clips, contact sheets, or lossless cuts.
  * [`nova.video_template_list`](../../mcp-reference/tools/video-editing/nova-video-template-list.md): Lists all built-in and user-saved video rendering presets.
  * [`nova.beat_create`](../../mcp-reference/tools/video-editing/nova-beat-create.md): Sketches music for a clip, as a template for a music model.
  * [`nova.video_template_save`](../../mcp-reference/tools/video-editing/nova-video-template-save.md): Saves reusable aspect ratio, speed, and styling templates.
  * [`nova.video_template_delete`](../../mcp-reference/tools/video-editing/nova-video-template-delete.md): Deletes custom video templates.

---

## 9. Related Documentation

* **[Programmatic Video Editing Architecture](../../core-features/media-intelligence/video-editing/README.md)** — In-depth architectural details of Outrider video rendering, scene grids, and camera pacing.
* **[Core Features: Session Recording](../../core-features/session-recording/README.md)** — Architectural details, encryption mechanics, and event stream formats.
* **[Video Editing Tools Reference](../../mcp-reference/tools/video-editing/README.md)** — Parameter specifications and template catalog.
* **[Visual Evidence Tools Reference](../../mcp-reference/tools/visual-evidence/README.md)** — Screenshots, visual diffs, and screen video tools.
* **[Tools Overview](README.md)** — Master hub for all built-in workspace utilities.
* **[Agent Awareness Gates](../../core-features/agent-awareness-gates-aag/README.md)** — Safety boundaries for agent-initiated operations.
