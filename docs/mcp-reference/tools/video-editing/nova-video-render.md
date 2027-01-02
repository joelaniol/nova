# `nova.video_render`

> **Turns a screen recording into a clip: an animated GIF, a WebM or MP4 video, or a still.**

* **Core Feature Guide:** [Video Composition & Rendering](../../../core-features/media-intelligence/video-editing/README.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Available since 1.0.0-alpha.21.**

Nova's video editor. A video recorded with [`nova.screen_record_start`](../visual-evidence/nova-screen-record-start.md) is the evidence; a short clip is what people actually watch in a README, an issue, a chat or a feed. `nova.video_render` makes one from your most recent recording, or from the recording `filePath` names. The recording itself stays unchanged.

**Cut and tighten, never stage.** `segments` picks parts of the recording and plays them one after the other, each at its own `speed`: a waiting phase at `speed: 4` takes a quarter of the time, a detail at `speed: 0.5` runs at half speed. `idle='auto'` does that by itself from the recording's evidence timeline. Every frame in the clip is a frame that was recorded; captions and the end card are the only pictures added.

**The format for the place it goes.** `gif` plays everywhere, also inline on GitHub; it uses one palette of 255 colours and stores only what changed from frame to frame, so interface text stays sharp (8 to 12 frames per second at 800 to 1000 pixels wide is the usual range). `webm` is full-colour VP8 video at a fraction of the size, for chats and websites. `mp4` is H.264 video for LinkedIn, Reddit and YouTube. `png` is one still frame for a thumbnail. `mp4` with `lossless=true` cuts the recording itself without re-encoding, for unchanged evidence in a bug report.

**Feeds and phones.** `aspect='4:5'` or `'9:16'` reframes the clip and pans to where things change; `croppedShare` in the result says how much of each recorded frame was left out. `captions` tell the story in two to five words per step, `endCard` closes the clip, `keys=true` shows the shortcuts that were pressed (never typed text), `zoom` enlarges details.

**A finished look.** `template='nova-linkedin'` applies a complete set of values (4:5, 1080x1350, H.264, the styled look: the recording as a framed window on a dark canvas, captions beside it, an animated end card). `style` sets the look's values one by one; templates are listed and saved with [`nova.video_template_list`](nova-video-template-list.md) and [`nova.video_template_save`](nova-video-template-save.md).

The clip goes to Nova's Exports folder (`ScreenRecordings`) next to the recordings unless `saveDir` names another folder, which needs the user's "Allow local files" setting. Nothing is ever overwritten. Only the agent that made a recording can render it.

### Example

```text
nova.screen_record_start(area="tab", evidence=true, fileName="draft-review")
... the flow ...
nova.screen_record_stop()
nova.video_render(fps=10, width=900, endHoldMs=1500, segments=[
  {"startMs": 0, "endMs": 6000},
  {"startMs": 6000, "endMs": 14000, "speed": 4},
  {"startMs": 14000}
])
nova.video_render(template="nova-linkedin", captions=[{"startMs": 800, "endMs": 3500, "text": "Table from Wikipedia."}], endCard={"text": "Done in 14 s."})
```

Common refusals: `export.no_recording`, `export.still_recording` (stop the recording first), `export.too_large`, `export.too_many_frames` (shorten the segments or lower `fps`), `export.no_timeline` (`idle`, `keys` or `zoom='auto'` on a recording made without `evidence`).

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `agentId` | `string` | No | — | — | The agentId you recorded with. |
| `filePath` | `string` | No | — | — | Recording to export (absolute path). Omit for your most recent recording. |
| `images` | `array` of `object` | No | — | ≤ 300 items | **Upcoming release, not published yet.** Instead of a recording: pictures (e.g. of nova.capture\_app\_screenshot) shown one after the other. Everything else works as on a recording; times count from the first picture (pictures in the result names each one's startMs and endMs, also with dryRun), places are pixels of the first picture. The first picture sets the size, one of another shape is fitted whole. source in the result is the video made of them: pass it as filePath to render it again. No sound. Reading them needs local file access unless they lie in Nova's ScreenRecordings folder. |
| `videos` | `array` of `object` | No | — | ≤ 50 items | **Upcoming release, not published yet.** Instead of one recording: several videos joined one after the other (concatenate clips, put an intro before or an outro after) - recordings, clips of this tool, any mp4 Windows can play. Each keeps its own sound. Everything else works across all of them: captions, chapters, music, maxPartMs. Without format the result is an mp4, without fps and width in the videos' own. The first video sets the shape, one of another shape is fitted whole on black. Where two meet: a hard cut, or fadeMs for a soft one, or transition for all hard cuts. Times count from the start of the joined video and places in its pixels: videos in the result names startMs, endMs, x, y and scale of each, also with dryRun (which joins them too; the render after it does not do it again). source is the joined video: pass it as filePath for another clip of it. At most 10 minutes together. Files outside Nova's ScreenRecordings folder need local file access. |
| `chat` | `object` | No | — | — | **Upcoming release, not published yet.** Instead of a recording: a conversation, drawn as a chat - for a joke, a story, a dialogue between agents or a support example. Give only who says what; Nova times it by reading speed, types it out, and films it (cameraStyle: calm, or lively for a joke). Best with template='nova-chat' (4:5, mp4). Everything else works as on a recording: titleCard, endCard, audioTracks, fade. The result's chat names when and where each message stands and the camera Nova chose (change a shot and pass the list as camera); beatMarks fits nova.beat\_create. An invented dialogue of real people or products needs a word that it is satire or an example (endCard.subtext). |
| `chat.title` | `string` | No | — | ≤ 40 characters | **Upcoming release, not published yet.** Header of the chat, e.g. the group's name; omit for none. |
| `chat.subtitle` | `string` | No | — | ≤ 40 characters | **Upcoming release, not published yet.** The small line under it, e.g. '3 members'. |
| `chat.me` | `string` | No | — | ≤ 40 characters | **Upcoming release, not published yet.** The from whose messages stand on the right, as in one's own chat. |
| `chat.theme` | `string` | No | `"dark"` | `dark`, `light` | **Upcoming release, not published yet.** Colour theme of the drawn chat ('dark' or 'light'). |
| `chat.cameraStyle` | `string` | No | `"calm"` | `calm`, `lively` | **Upcoming release, not published yet.** calm: the whole chat stands still and the camera only comes softly closer to a message with hit - for a dry joke, a story, a support example. lively: it jumps from message to message, leans and slams - for fast banter with many short messages; it tires in a quiet dialogue. |
| `chat.messages` | `array` of `object` | Yes | — | 1–50 items | **Upcoming release, not published yet.** In their order. The first stands there from the first frame. One to two seconds each: about 12 to 25 make a clip of 20 to 45 s. |
| `page` | `object` | No | — | — | **Upcoming release, not published yet.** Instead of a recording: an animated web page as a clip, exact to the frame - your own HTML scene (CSS, canvas, SVG, WebGL; the most freedom for a clip) or a public page. Nova opens it privately where nobody sees it (nobody is signed in there; it also works while Nova is minimized), turns its clock frame by frame - CSS and Web animations, requestAnimationFrame, timers, Date, SVG, videos - and closes it. Nothing jerks, however long a frame takes. A long film is shared by several such pages to be quicker; each goes through every moment, and if the page does not look the same in all of them, one page films it alone (page.tabs in the result). Time 0 is the loaded page. First look at it with dryRun=true: one picture with many moments side by side (or your own moments), and how long filming takes; format='png' with atMs shows one moment in full size. Then film. Default mp4 at 30 fps; fps up to 60. source in the result is the film itself: pass it as filePath to try music, captions or a cut without filming again. No sound of the page: add audioTracks. Keep movements soft at both ends: checkMotion is on and names jolts. Not in step: workers, animated GIFs, embedded pages of other sites (page.framesOutOfReach). |
| `page.url` | `string` | Yes | — | — | **Upcoming release, not published yet.** https://, http:// (also localhost) or a file:/// address; a file needs the user's 'Allow local files' setting. |
| `page.root` | `string` | No | — | — | **Upcoming release, not published yet.** For a page from disk that loads files of its own (fetch, modules, pictures whose pixels it reads, which the browser refuses to a plain file): the absolute path of the project's folder. Nova serves it to this page only, like a website; no web server needed. url stays the file:/// address inside it. |
| `page.durationMs` | `integer` | Yes | — | 100–120000 | **Upcoming release, not published yet.** How long to film. |
| `page.width` | `integer` | No | `1280` | 100–3840 | **Upcoming release, not published yet.** Size of the page in CSS pixels, e.g. 1080 x 1350 for a feed. Without width and height: 1280 x 720, or the shape of aspect (9:16 is 720 x 1280). A page that can lay itself out for both shapes saves a second scene: cut from landscape to portrait, it loses its sides. |
| `page.height` | `integer` | No | `720` | 100–3840 | **Upcoming release, not published yet.** Height of the page in CSS pixels. |
| `page.scale` | `number` | No | `1` | 0.5–3 | **Upcoming release, not published yet.** Pixels of the film per CSS pixel: 2 keeps text sharp when the camera or a zoom comes closer. |
| `page.setup` | `string` | No | — | — | **Upcoming release, not published yet.** JavaScript run once after loading, await allowed: hide what disturbs, set texts, start the animation. |
| `page.frame` | `string` | No | — | — | **Upcoming release, not published yet.** JavaScript run for every frame, with t = milliseconds since the start: draw the scene for that moment yourself (scene.style.transform = ...). Not needed when the page moves by itself. |
| `page.moments` | `array` of `number` | No | — | 1–36 items | **Upcoming release, not published yet.** Times in milliseconds to look at before filming: they come back side by side on one picture (contactSheet), and no film is made. Without it dryRun=true shows twelve evenly spread ones. |
| `checkMotion` | `boolean` | No | — | — | **Upcoming release, not published yet.** mp4 and webm: follow how the whole picture moves and name in checks where it jolts (render.motion\_jolt) or turns round at once (render.motion\_turn). movement.curve: rows \[ms, sideways, up/down, zoom\], each a speed in thousandths of the picture's width per second; null = not readable there (a cut, an empty picture). For camera rides and animations. On by default with page, otherwise off. |
| `format` | `string` | No | `"gif"` | `gif`, `webm`, `mp4`, `png` | With videos the default is mp4. gif: an animated clip that plays everywhere, 255 colours (segments, speed, idle, zoom, keys, captions, endCard, maxBytes). webm: the same options as VP8 video in full colour and usually a fraction of the GIF's size - for a chat or a website. mp4: the same options as H.264 video, the safe upload for LinkedIn, Reddit and YouTube (lossless=true: a cut of the recording itself instead). png: one still frame (atMs) for a thumbnail or a README image. |
| `segments` | `array` of `object` | No | — | ≤ 20 items | Parts of the recording to use, in this order. Omit for the whole recording at normal speed. |
| `fps` | `integer` | No | `10` | 1–60 | Frames per second of the clip (gif up to 30, webm and mp4 up to 60). A video of an interface in motion looks smooth at 30, fast camera rides at 60; a GIF gets large with every frame. |
| `width` | `integer` | No | `0` | 0–1920 | Width in pixels (64..1920); 0 keeps the recording's width up to 960. Up to twice the recording's width enlarges it. |
| `loop` | `boolean` | No | `true` | — | Play the GIF in an endless loop. |
| `endHoldMs` | `integer` | No | `0` | 0–10000 | Keep the last frame on screen this long at the end. |
| `idle` | `string` | No | — | `auto` | GIF, WebM and MP4, instead of segments: play what happens at normal speed and speed through the stretches where the picture stood still (from the evidence timeline: observed changes and pressed keys; a still stretch of 1.5 s or more plays in about 0.6 s, speed 2..16). Needs a recording made with evidence=true; idleSegments in the result lists what was chosen. |
| `maxBytes` | `integer` | No | — | 102400–52428800 | GIF, WebM and MP4: a size target in bytes (e.g. 4194304 for a 4 MB README image). GIF: Nova exports, measures and exports again with fewer frames per second (down to 6) and then a narrower picture (down to 320 px), at most 4 tries. WebM and MP4: the bit rate is set from the clip's length and sound so the file lands under the target, and once more if it is missed. render.quality\_low in checks says when the picture gets too little for it, and from which size it looks good. Common limits: WhatsApp Web 10 MB, a video on GitHub 10 MB (100 MB with a paid plan). sizeTarget in the result lists the tries and whether it was met. |
| `maxPartMs` | `integer` | No | — | 5000–600000 | **Upcoming release, not published yet.** mp4 and webm: the longest a file may play, for a place that takes only short videos (a WhatsApp status: 90000, in template='nova-status'). A longer clip comes back as parts\[\] instead of filePath - each with its own file, times, sizeTarget and cutBecause - cut near even lengths where a scene changes, the sound is low or a bar begins, and faded softly there; music runs on through them. maxBytes counts for each part. whole is the uncut clip. Takes about twice as long. |
| `atMs` | `integer` | No | — | ≥ 0 | format='png': the moment in the recording to show; omit for the last frame. The still has the recording's own size unless width is given. |
| `aspect` | `string` | No | — | `16:9`, `4:5`, `1:1`, `9:16` | Output aspect ratio for phones and feeds: '4:5' (LinkedIn, Instagram), '9:16' (Shorts, Reels), '1:1', '16:9'. The largest area of that ratio is cut from the recording and pans smoothly to where things change (from the evidence timeline, or to your zoom areas); without a timeline it stays in the middle. Portrait clips default to 720 px wide. croppedShare in the result is the share of each recorded frame left out. Tip: size the window so the tab is about the target shape (nova.window\_set\_size, e.g. 900x1250 for 4:5), so nothing is cut away. |
| `includeAudio` | `boolean` | No | `true` | — | webm and mp4: carry the recorded sound (Opus in WebM, AAC in MP4). Parts played at normal speed keep their sound; parts at any other speed (faster or slower, also idle='auto'), the end hold and the end card are silent. Where parts from different places meet, the sound fades over 5 ms instead of clicking. audio in the result says whether the clip has sound; a recording without sound gives a silent clip and audioNote. |
| `lossless` | `boolean` | No | `false` | — | format='mp4' only: cut the recording itself without re-encoding instead - one segment at speed 1, every byte of the picture a recorded byte, starting at the keyframe at or before startMs. For unchanged evidence in a bug report, and to lay sound under any finished mp4 (filePath) without touching its picture: music, audioTracks and recordedSound work, includeAudio=false takes the sound out; fade does not (it would change the picture). |
| `captions` | `array` of `object` | No | — | ≤ 20 items | GIF, WebM and MP4: short texts shown while that part of the recording plays (recording time, so they work with idle and segments), at the top or bottom - by default on the half where nothing happens meanwhile. Two to five words read best on a phone: 'Save clicked.', 'Nothing saved.' A longer text wraps onto two lines and gets smaller rather than being cut. |
| `proofFocus` | `boolean` | No | `true` | — | Styled look: marks that measured a place (nova.screen\_record\_mark selector/rect) dim the recording outside that place - consecutive ones walk from place to place - and a mark whose check Nova found equal gets a green tick at the end of its place, one it found different a red cross. Only measured places and Nova's own verdicts are drawn, never a guessed spot. false switches it off. |
| `dryRun` | `boolean` | No | `false` | — | Plan only, in about a second: returns what the clip would show when (plan.chapters, plan.captions, plan.proofMarks with clip and recording times), its length, the segments and every check - without decoding or writing a file. Try texts and timing with dryRun, then call again without it. With page: a picture of many moments side by side (contactSheet) and estimatedFilmSeconds. |
| `fromMarks` | `boolean` | No | `false` | — | The easy way: build the clip from the recording's marks (nova.screen\_record\_mark role and headline) - chapters from task, step and result marks, captions from marks with a caption, the proof focus and result card from check marks, and without segments the pace of idle='auto' with the opening task fitted to 1.8 s - so the call needs no times at all. Use with a template (template='nova-linkedin') and add resultCard and endCard; chapters, captions and captionsFromMarks are left out. Reported in fromMarks {chapters, captions, skipped}. |
| `proofPace` | `boolean` | No | `true` | — | With proofFocus: every place of a run of proof marks (marks less than 15 s apart) gets about 650 ms of clip time - the still recording between them plays faster - and the last holds 1.2 s at normal speed, so checks show evenly without hand-made segments. Works over your segments or idle; parts you cut stay cut. Reported as render.proof\_paced and proofPaced. false keeps your own pace. |
| `resultCard` | `object` | No | — | — | The grid (aspect with chapters) after the checks: the recording shrinks to a picture-in-picture and a card lists every check of the recording's marks - item, both values exactly as the recording shows them, = with a tick where Nova found them equal, ≠ with a red cross where it found them different, ? where it could not tell - row by row with a counter, before the end card (about 2.4 s). Its rows come only from the marks' checks the clip shows; more than fit are summed up in its last line. |
| `resultCard.title` | `string` | Yes | — | ≤ 40 characters | The card's title, e.g. 'Check result'. |
| `resultCard.sourceLabel` | `string` | No | — | ≤ 40 characters | Name of the expected side, e.g. 'Wikipedia'. |
| `resultCard.targetLabel` | `string` | No | — | ≤ 40 characters | Name of the actual side, e.g. 'Excel'. |
| `resultCard.subtitle` | `string` | No | — | ≤ 40 characters | One line under the title on what the numbers are, e.g. 'Area in km2'. Without it the card shows the unit all checks named (screen\_record\_mark check.unit). |
| `captionsFromMarks` | `boolean` | No | `false` | — | Instead of captions: one caption per mark of the recording (nova.screen\_record\_mark) - its caption, or its label when that is up to 40 characters - from the mark until the next one (at most 4 s). Mark the moments once with a short caption and the clip writes them. Needs evidence=true. |
| `endCard` | `object` | No | — | — | GIF, WebM and MP4: a closing card after the last frame - the last frame dimmed, text large in the middle, subtext smaller below, shown for holdMs. |
| `endCard.text` | `string` | Yes | — | ≤ 80 characters | The closing line; on the grid's card up to three lines, each started with a line break (\\n) where you want it. |
| `endCard.subtext` | `string` | No | — | ≤ 80 characters | Supporting line or URL below the main text on the end card. |
| `endCard.accent` | `string` | No | — | ≤ 80 characters | The grid's card: one word or phrase of text in the accent colour, green with tone='verified' (e.g. text='Research in.\\nExcel out.\\nChecked.', accent='Checked.'). |
| `endCard.holdMs` | `integer` | No | `2500` | 500–10000 | Duration in milliseconds to hold the end card on screen (default 2500). |
| `endCard.tone` | `string` | No | — | `verified` | Styled look: 'verified' turns the card's accent line green. Only when the clip shows a check that really ran (e.g. the agent read the result back), never as decoration. |
| `endCard.logo` | `string` | No | — | — | The grid's card: a logo left of the wordmark (header) - 'nova' for Nova's own symbol, or the absolute path of your PNG (transparent margins are trimmed; outside Nova's recordings folder it needs 'Allow local files'). |
| `endCard.cta` | `string` | No | — | ≤ 40 characters | The grid's end card (styled, aspect with chapters): what to do next, drawn as a button, e.g. 'Try the free alpha →'. |
| `endCard.url` | `string` | No | — | ≤ 80 characters | The grid's end card: the address written out under the button (a video has no link), e.g. 'example.com/try'. |
| `keys` | `boolean` | No | `false` | — | GIF, WebM and MP4: show the keys you pressed as a badge at the bottom (named keys and Ctrl/Alt/Win shortcuts only, never typed text). Needs a recording made with evidence=true. |
| `clicks` | `string` | No | — | `highlight`, `zoom` | *Since 1.0.0-alpha.24.* GIF, WebM and MP4: show the clicks of the recording. 'highlight': a ring opens where and when each click landed. 'zoom': the ring and a zoom onto the click (about 2.2x), in place before it lands and until its effect shows; clicks close together share one zoom, and while something is dragged (nova.input\_drag) the picture goes along with the pointer until it is dropped. Nova notes every click an agent sends while a recording with evidence=true runs, so nothing is guessed; a recording without one says so (material.no\_clicks). Works in every template. |
| `callouts` | `any` | No | — | — | *Since 1.0.0-alpha.24.* GIF, WebM and MP4: point at a place - a frame around it, an arrow and a short label. 'fromMarks': the marks with a callout text (nova.screen\_record\_mark(selector, callout='New export button')), each for 3 s, at most until the next one or the next chapter; fromMarks=true shows them by itself. Or a list with places in recording pixels (as the timeline's boxes) and recording time; \[\] for none. The callout follows zooms and camera; one in a part the clip cuts away is in droppedCallouts, one on a place the picture leaves out in checks (render.callout\_cut). |
| `layers` | `array` of `object` | No | — | ≤ 20 items | **Upcoming release, not published yet.** Your own pictures, videos and texts over the clip, in every format but the lossless cut: a PNG or WebP keeps its transparency (a sticker, a figure, a logo, a speech bubble, an arrow). Easy: {image, startMs, endMs, place:'bottom\_right', enter:'right'}. Somebody filmed before a green or blue screen: {video, chroma:{}}. Free: x, y, size, rotate, opacity, moveTo. on sticks a layer to a place of the recording, and it follows every camera move and zoom. Later entries lie above earlier ones; the clip's captions, headlines, callouts and keys lie above all of them; title and end card stand without. layers in the result says when and where each one stands (clip pixels), also with dryRun; checks say when one reaches outside, covers a message or is too short (render.layer\_\*), or its chroma key does not fit (render.chroma\_\*). |
| `zoom` | `any` | No | — | — | Zoom effects in the exported GIF, WebM or MP4 only (the recording stays unchanged). 'auto': from the recording's evidence timeline - every observed change that covered a part of the picture (a menu, a toast, a field) gets a smooth zoom onto that area from shortly before it started until shortly after it settled. Or a list of {startMs, endMs, x, y, width, height} in recording pixels (as the timeline's change boxes). The view keeps the GIF's aspect ratio, enlarges at most 3x and eases in and out over 0.4 s. For a camera that goes from part to part without zooming out in between, pass camera instead. |
| `camera` | `array` of `object` | No | — | 1–60 items | **Upcoming release, not published yet.** GIF, WebM and MP4: a free camera over the recording, for a lively clip (a chat, a story, kinetic text). Each shot says when the camera sets off, which part it goes to and how it gets there; it goes straight from part to part and stands there until the next shot. Fast moves blur like a real camera's. Before the first shot the whole picture is shown; start the clip close with a shot at the clip's first moment. Vary the moves: a whip along a line of text, a punch onto one word, a sweep to another part, a cut, and upright shots that stand while something is typed; the same leaning move again and again tires (render.camera\_monotonous in checks). Record large (nova.screen\_record\_start fitTab with twice the clip's size or more) so close shots stay sharp. It is the only thing that moves the picture: not with zoom, clicks='zoom', splitScreen or chapters\[\].camera. |
| `saveDir` | `string` | No | — | — | Absolute folder for the clip. Omit to use Nova's Exports folder; any other folder needs 'Allow local files'. |
| `fileName` | `string` | No | — | ≤ 80 characters | File name without extension; default: the recording's name. A taken name gets -2, -3 ... |
| `chapters` | `array` of `object` | No | — | ≤ 12 items | Styled look only (style or a template with one): the clip's chapters, each a small kicker above a headline in the zone above the window, with at most one accent word that the accent colour wipes across. Times are recording time like captions; a chapter stands until endMs or until the next one begins. Keep headlines to three to seven words ('Data found.', 'Excel created.'). A chapter in a part the clip cuts away, or one the next chapter replaces before its first frame (same startMs), is not shown (droppedChapters in the result). With an aspect, chapters switch on that format's fixed grid (4:5 and 1:1: stacked; 16:9: texts left of the recording; 9:16: clear of the apps' controls): header (header text, chapter counter '01 / 03', a progress line that grows at each chapter), a one-line headline, the recording at 90 % of the width in a 1.4:1 place (record a tab of that shape: nova.get\_instructions(topic='demo\_clip')), the caption as a neutral pill below and the bottom 200 px free for the feed's controls; a text too long for its line is drawn smaller and named in checks. |
| `motion` | `string` | No | — | `standard`, `short`, `reduced` | Styled look only: how texts move. standard: rise and fade, the accent wipes across its word; short: the moves about a quarter faster for 15-20 s clips (reading time stays); reduced: plain fades, no rise, no wipe. Default: reduced for a GIF (its 255 colours band soft moves), standard otherwise. The result repeats the profile used. |
| `protect` | `array` of `object` | No | — | ≤ 10 items | The proof in the picture that must never be cut: areas in recording pixels (as the timeline's boxes), optionally only from startMs to endMs (recording time). If a zoom or the reframing of aspect would cut one on any frame, the render is refused with render.proof\_covered and says where; nothing else changes the picture. |
| `redact` | `array` of `object` | No | — | ≤ 20 items | *Since 1.0.0-alpha.24.* Private content the clip must not show (a name, an address, an account number): areas in recording pixels (as the timeline's boxes; read them off a picture of nova.screen\_record\_inspect), optionally only from startMs to endMs (recording time). Each is painted over with solid black in every recorded frame before zoom, camera and layout, so no later step brings it back; never blurred, because blurred text can partly be calculated back. Works in every format but the lossless cut. An area beside the recording refuses the render (render.redact\_outside), one whose time the clip never plays is named in checks (render.redact\_unused). The recording, its evidence pictures and its sound stay as they are: share the clip, not the recording, and pass includeAudio=false when it is spoken. If the content scrolls or moves, cover its whole way. Better still, mask it while recording (nova.screen\_record\_start maskSelectors). |
| `splitScreen` | `object` | No | — | — | *Since 1.0.0-alpha.24.* Before and after in one picture: two moments of the recording beside or above each other, each whole and with its name over it - or, with layout='wipe', in one place with a line that moves from before to after. The clip runs on the after part's time (captions, chapters, callouts, clicks and sound belong to it) and lasts as long as it; the before part runs along, holds its last picture when it is over first, and stands still when it has no endMs. For a still comparison (README, issue) use format='png': both parts at their startMs. Takes the place of segments, idle, zoom, atMs, protect, resultCard and fromMarks; works with style, chapters, captions, callouts, redact and endCard. |
| `splitScreen.before` | `object` | Yes | — | — | *Since 1.0.0-alpha.24.* The earlier or other state, shown left or on top. |
| `splitScreen.after` | `object` | Yes | — | — | *Since 1.0.0-alpha.24.* The state to compare it with, shown right or below; its time is the clip's time. |
| `splitScreen.speed` | `number` | No | `1` | 0.25–16 | *Since 1.0.0-alpha.24.* Playback speed of both parts. |
| `splitScreen.layout` | `string` | No | — | `side`, `stack`, `wipe` | *Since 1.0.0-alpha.24.* side: beside each other; stack: above each other; omit for the one of these that fills the clip's shape better. wipe: both in one place at full size - before stands 1.2 s, a line crosses the picture in 1.2 s, after stands for the rest (a short clip shares its time out; below 2.5 s checks say so, render.wipe\_short). Until the line is through, the after part's clicks, callouts and keys are not shown. A still shows the line in the middle. |
| `splitScreen.area` | `object` | No | — | — | *Since 1.0.0-alpha.24.* Show only this part of the page in both (recording pixels), e.g. the table that changed; omit for the whole recording. |
| `transition` | `string` | No | — | `crossfade`, `swipe`, `black`, `white` | *Since 1.0.0-alpha.25.* GIF, WebM and MP4: where the clip jumps in the recording (segments that leave something out or change the order, and where two of videos meet with a hard cut) the next part does not simply cut in. crossfade: it fades in over 0.4 s. swipe: it pushes the old picture out to the left in 0.33 s, blurred like a fast pan. black, white: the old picture sinks into the colour and the new one comes out of it, 0.6 s together, the recorded sound with it - for a new chapter or a jump in time. Only the picture moves, texts stay sharp; the clip gets no longer. Parts that only change the speed (idle='auto') have no jump. transitions in the result counts them; none is said in checks (render.transition\_unused). |
| `acceptChecks` | `array` of `object` | No | — | ≤ 20 items | **Upcoming release, not published yet.** Warnings of checks you have looked at and stand by. checks only names what may be wrong (e.g. render.flicker: an area that may flicker); first fix what is, then accept the rest here. An accepted item stays in the list with your reason (accepted) and no longer counts against checks.ok; acceptedNotFound names entries nothing matched any more. |
| `music` | `object` | No | — | — | **Upcoming release, not published yet.** WebM and MP4: one piece of music under the clip, beside the recorded sound (includeAudio=false leaves that out); the same as a single entry of audioTracks. Its time is the clip's own, from the first frame on, title card included. Check it afterwards with nova.audio\_analyze(path=\<clip\>, showTimeline=true): it shows whether the sounds land on the picture. |
| `music.filePath` | `string` | Yes | — | — | **Upcoming release, not published yet.** Absolute path of a WAV, MP3, M4A or FLAC file, e.g. the filePath of nova.beat\_create; outside Nova's recordings folder it needs 'Allow local files'. |
| `music.volumeDb` | `number` | No | `0` | -40–12 | **Upcoming release, not published yet.** Louder above 0, softer below. When the sum gets too loud Nova turns the whole down (soundLoweredDb). |
| `music.atMs` | `integer` | No | `0` | ≥ 0 | **Upcoming release, not published yet.** Where in the clip it begins. |
| `music.untilMs` | `integer` | No | `0` | ≥ 0 | **Upcoming release, not published yet.** Where in the clip it stops at the latest; 0 = the clip's end. |
| `music.startMs` | `integer` | No | `0` | ≥ 0 | **Upcoming release, not published yet.** Where in the file it begins, e.g. at the chorus. |
| `music.endMs` | `integer` | No | `0` | ≥ 0 | **Upcoming release, not published yet.** Where in the file it ends; 0 = its end. |
| `music.anchor` | `object` | No | — | — | **Upcoming release, not published yet.** Pins a hit of the music onto a picture: the hit at musicMs of the file sounds exactly at clipMs of the clip (final chord on the logo). About right is enough, Nova takes the hit within 150 ms of it (strikeMovedMs). Instead of atMs. |
| `music.fit` | `boolean` | No | `false` | — | **Upcoming release, not published yet.** Makes a finished song as long as the clip: Nova finds places that sound alike, repeats or leaves out whole bars there, and keeps beginning and close. With anchor it changes only what lies before the pinned hit. fit.joins in the result says where; under 80 % alike a check asks to listen there. |
| `music.loop` | `boolean` | No | `false` | — | **Upcoming release, not published yet.** Plays from startMs to endMs again and again, for a loop that was made as one. For a song take fit. |
| `music.fadeInMs` | `integer` | No | `0` | 0–10000 | **Upcoming release, not published yet.** Fades in from the start in the clip. |
| `music.fadeOutMs` | `integer` | No | `0` | 0–10000 | **Upcoming release, not published yet.** Fades out towards its end in the clip. |
| `music.duckDb` | `number` | No | `0` | 0–40 | **Upcoming release, not published yet.** Music under a voice: quieter by this much, about 12, whenever the recorded sound or a track without duckDb can be heard, and back up in the pauses. |
| `music.volumePoints` | `array` of `object` | No | — | 1–40 items | **Upcoming release, not published yet.** The volume over time, added to volumeDb: straight lines between the points, clip time in order. |
| `audioTracks` | `array` of `object` | No | — | 1–8 items | **Upcoming release, not published yet.** WebM and MP4: up to eight sound files, each in its own place - music, a voice, effects, an ending (music counts as one). audioTracks in the result says where each one lies, which hit was moved and where a fitted piece was joined; dryRun=true says it without rendering. Calling again with only the sound changed takes over the finished picture of the MP4 and needs seconds (pictureReused). |
| `recordedSound` | `object` | No | — | — | **Upcoming release, not published yet.** WebM and MP4: the sound of the recording itself. |
| `recordedSound.volumeDb` | `number` | No | `0` | -40–12 | **Upcoming release, not published yet.** Volume adjustment in dB for the recording's own sound (louder above 0, softer below). |
| `recordedSound.fadeInMs` | `integer` | No | `0` | 0–10000 | **Upcoming release, not published yet.** Fade-in duration in milliseconds for the recording's own sound. |
| `recordedSound.fadeOutMs` | `integer` | No | `0` | 0–10000 | **Upcoming release, not published yet.** Fade-out duration in milliseconds for the recording's own sound. |
| `fade` | `object` | No | — | — | **Upcoming release, not published yet.** WebM and MP4: the clip opens out of black or white and closes into it, the sound with it. The clip gets no longer. For a feed leave inMs out: the first frame, its preview, would be plain (render.fade\_preview). |
| `fade.inMs` | `integer` | No | `0` | 0–5000 | **Upcoming release, not published yet.** About 500. |
| `fade.outMs` | `integer` | No | `0` | 0–5000 | **Upcoming release, not published yet.** About 1000. |
| `fade.color` | `string` | No | `"black"` | `black`, `white` | **Upcoming release, not published yet.** Colour to fade in from and out into ('black' or 'white'). |
| `fade.sound` | `boolean` | No | `true` | — | **Upcoming release, not published yet.** false: only the picture fades. |
| `titleCard` | `object` | No | — | — | *Since 1.0.0-alpha.25.* GIF, WebM and MP4: a card before the clip - text large, subtext below, in the look of the end card - that then fades into the first picture. It is complete from the very first frame, which feeds and chats show as the preview. It makes the clip longer by holdMs plus 0.4 s (titleCardMs). For tutorials, results and a series; a feed clip does better without, with a kind='task' chapter as its hook. |
| `titleCard.text` | `string` | Yes | — | ≤ 80 characters | *Since 1.0.0-alpha.25.* The title, two to six words. |
| `titleCard.subtext` | `string` | No | — | ≤ 80 characters | *Since 1.0.0-alpha.25.* One smaller line below, e.g. the product and its version. |
| `titleCard.holdMs` | `integer` | No | `2000` | 1000–6000 | *Since 1.0.0-alpha.25.* How long the card stands before it fades. |
| `titleCard.accent` | `string` | No | — | ≤ 80 characters | *Since 1.0.0-alpha.25.* The grid (styled, aspect with chapters): one word or phrase of text in the accent colour. |
| `proofLine` | `string` | No | — | ≤ 100 characters | Styled look only: one line of small monospace text at the bottom that says what the clip is, e.g. 'Real run · Claude Code + Nova'. When parts are sped up, Nova adds the speed itself (' · 3×' or ' · 1–16×'), so the clip never claims real time; the result repeats the line as shown. In the 4:5 grid it stands right on the kicker's row: keep it short there ('TIME-LAPSE'). |
| `header` | `string` | No | — | ≤ 40 characters | The fixed grid only (styled, with chapters and an aspect): the brand text top left on every frame in monospace capitals - your product's name - and the end card's wordmark. Omit for no brand. |
| `template` | `string` | No | — | — | An export template's name (nova.video\_template\_list), e.g. 'nova-linkedin'. Its values stand in for the arguments you leave out; your own arguments win. The result names the template and its version, so the export can be repeated. |
| `style` | `object` | No | — | — | The styled look ('Nova Cinematic'): the recording as a rounded window with shadows on a dark canvas, captions beside the window (never over the picture) in the shipped Inter, an end card that turns into the canvas. Any style value given here - even {} - switches it on; values you leave out come from the template, then from Nova's defaults (nova.video\_template\_list(name=...) shows them as defaultStyle). Sizes are shares of the output: padding and radius of its width, text sizes of its height. The result repeats the style it used. |
| `style.background` | `array` of `string` | No | — | 2–2 items | Canvas gradient from top left to bottom right. |
| `style.accent` | `string` | No | — | — | Accent colour: the chapter headline's accent word, the end card's line (default Nova's violet #9270F5). |
| `style.accentLight` | `string` | No | — | — | Light accent for small text: kickers and caption accents (default #B39DFF, readable on the dark canvas). |
| `style.verified` | `string` | No | — | — | Colour of a tone='verified' chapter or end card (default #55D6A4). |
| `style.failed` | `string` | No | — | — | *Since 1.0.0-alpha.24.* Colour of the cross at a check Nova found different (default #FF6B6B). |
| `style.glow` | `number` | No | — | 0–0.5 | Strength of an accent glow behind the window (default 0: none). |
| `style.padding` | `number` | No | — | 0–0.2 | Space between window and the canvas edge, share of the width. |
| `style.radius` | `number` | No | — | 0–0.06 | Window corner radius, share of the width. |
| `style.border` | `number` | No | — | 0–1 | Opacity of the window's thin white outline. |
| `style.shadow` | `number` | No | — | 0–2 | Strength of the two window shadows (1 = default). |
| `style.textSize` | `number` | No | — | 0.02–0.07 | Caption size, share of the height. |
| `style.textColor` | `string` | No | — | — | Captions and the end card's headline. |
| `style.secondaryColor` | `string` | No | — | — | The end card's second line. |
| `style.textAlign` | `string` | No | — | `left`, `center` | Captions and end card: aligned with the window's left edge, or centred. |
| `style.textEnterMs` | `integer` | No | — | 0–1000 | Caption fade-in (it rises a little longer). |
| `style.textExitMs` | `integer` | No | — | 0–1000 | Caption fade-out. |
| `style.headlineSize` | `number` | No | — | 0.025–0.09 | End card headline size, share of the height. |
| `style.brandSize` | `number` | No | — | 0.015–0.05 | End card second line size, share of the height. |
| `style.cardTransitionMs` | `integer` | No | — | 0–1500 | How long the last picture takes to turn into the canvas for the end card. |
| `style.font` | `string` | No | — | ≤ 260 characters | *Since 1.0.0-alpha.24.* Your own font for every text: the name of a font installed in Windows (e.g. 'Georgia', every weight it has is used) or the absolute path of a .ttf, .otf or .ttc file (one face, used for every weight; outside Nova's recordings folder it needs 'Allow local files'). Default: Inter, which Nova ships. A font that is not there refuses the render (export.font\_missing) instead of showing another one. Characters a font does not have - Chinese, Arabic, emoji - come from Windows' own fonts. |
| `style.headlineFont` | `string` | No | — | ≤ 260 characters | *Since 1.0.0-alpha.24.* As font, only for headlines and the end card's closing line, e.g. the path of your brand's bold file; default: font. |
| `style.monoFont` | `string` | No | — | ≤ 260 characters | *Since 1.0.0-alpha.24.* As font, only for the header, chapter counter, proof line and address; default: JetBrains Mono, which Nova ships. |

Capability bundle: `visual_evidence` (load it with `nova.tools_bundle(bundle='visual_evidence')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Examples

### JSON-RPC Request
```json
{
  "name": "nova.video_render",
  "arguments": {
    "template": "nova-linkedin",
    "segments": [
      { "startMs": 0, "endMs": 6000 },
      { "startMs": 6000, "endMs": 14000, "speed": 4 }
    ],
    "captions": [
      { "startMs": 800, "endMs": 3500, "text": "Navigating to settings." }
    ],
    "endCard": {
      "text": "Done in 14 s."
    }
  }
}
```

---

## 4. Operational Best Practices

* **Inspect source timeline:** Verify video timestamps before cutting. Lossless cuts snap to keyframe boundaries, while re-encoded cuts apply exact millisecond cuts.
* **Review contact sheet:** `nova.video_render` generates an inline contact sheet (`.sheet.png`) summarizing chapters and result cards without requiring a local media player.
* **Keep captions concise:** Avoid lengthy text captions that overflow or obscure key interface elements.

---

## 5. Related Tools

* [`nova.video_template_list`](nova-video-template-list.md) — Lists available render templates and presets
* [`nova.video_template_save`](nova-video-template-save.md) — Saves custom rendering presets
* [`nova.video_template_delete`](nova-video-template-delete.md) — Deletes custom render presets
* [`nova.screen_record_stop`](../visual-evidence/nova-screen-record-stop.md) — Finalizes screen recordings for video rendering
