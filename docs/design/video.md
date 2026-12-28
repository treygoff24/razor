# Video: native Gemini input and watchers

A person can send a video, and a parent can send one to a helper on the same server. Antigravity and Google's OpenAI-compatible chat route can send it directly to the model. Other routes get a watcher, a child that watches and reports, when a watcher can start; otherwise the agent gets the file path.

## Rules

- **A video is an upload the input names**, as a voice note's audio is. `POST /v1/sessions/{id}/files/{name}` stores it; the input carries `video: {file, duration_ms}`; admission does not wait on Gemini. `watcher` on that object is set only by the server (a client's value is replaced) and names the child started to watch it.
- **Two Gemini routes.** On a key, the chat route sends an `image_url` holding the Files API upload's `uri`. On the subscription, the ACP prompt embeds a `resource` with the file URI, the MIME type read from the header, and the base64 video bytes in `blob`. A URI-only `resource_link` makes the path visible but gives Gemini neither the frames nor the audio.
- **A person's video goes with the turn it starts.** On the chat route, when that turn ends done, the video leaves the requests and a line with its path stays ("…was in an earlier turn and is no longer shown; ffmpeg can cut its frames…"); this drops about 95 tokens a second of video from every later request. A stopped or failed turn keeps it for the retry. A subscription session may still see it until the next [page](core.md#pages).
- **A new conversation carries only what is still owed.** One that opens from a page (another model, a handover, a restart that cannot resume) looks in the first eight entries and a tail of up to 400 for videos whose turns are not done and videos a helper was given. It carries those ahead of the page to a model that takes video.
- **A watcher is an ordinary child**, so its status row, the phone's circle, mail, report, continuation, stop and the children cap are a child's.

## Inline media on the subscription

Razor allows 24 MiB of base64-encoded media per ACP prompt, shared by video, images and any original voice recording. One clip with no other media can use all 18 MiB of raw bytes. In probes on `agy 1.6.0`, an exact 18 MiB clip reached Gemini; clips just above that through 20 MiB were silently omitted, and larger clips were rejected at prompt validation with JSON-RPC `-32602`. Two clips totaling exactly 18 MiB raw could still exceed the cap because each clip is padded separately when encoded.

Razor budgets the newest input first, with video before images within an input, then sends blocks and text in their original order. In a new conversation, a follow-up screenshot can displace a large older clip retained from helper mail. An attachment that does not fit leaves room for the next one and appears as a line explaining why it was left out: a clip over 18 MiB (which can never fit alone) asks for a smaller clip, an image over 10 MiB says it is too large to send, and a smaller left-out attachment says newer attachments crowded it out (video) or other attachments used up the budget (image). If agy rejects attachments at validation, Razor [can retry without media](antigravity.md#resume); a rejection of the original voice recording can first be retried without that recording. Native `read_file` overflow opens a new conversation from a page instead.

## Admitting a video

Upload an MP4 or QuickTime file of at most 32 MiB and use the returned session-relative path. The input must be an MP4 or QuickTime file (read from its first bytes) inside the session's folder, opened without following links; otherwise 400, "Send the video as an MP4 or QuickTime file uploaded to this session.", before admission. That holds for every input and helper request, also when it gives the whole path, which an agent may do for a clip in its own session's folder. The one clip that goes on by its whole path is the watcher's, which Razor names itself after this check. A helper start or tell resolves the upload in the parent's session, then copies the validated bytes into the helper's session before admission. Paired helpers cannot use the parent's upload. The normal brief, worktree, role and model selection still apply, and watcher admission runs against the receiving helper's model. Mail videos stay available for the helper's follow-ups.

If the model that will read it (the input's, else the session's) takes video, the input is admitted as it is. If the server has no suitable keyed watcher route, or `provider_only` is on, the agent reads the path and can cut frames itself. Otherwise, under one lock, a repeat of an admitted request id answers its entry and starts nothing; a new one is admitted naming the first `watcher-{n}` not already in the child list. Razor starts the watcher on a separate runtime task so starting a helper with a video doesn't put two helper launches on one stack. The watcher starts:

- on `[children] watcher` (default `hydrogen`; a model that cannot see video, or a Gemini row moved off Google's path, starts none and the config is not refused), at the session's effort, launched at the input's entry, in place in the video's folder;
- its whole first input is `crates/server/src/tools/text/watcher.md` filled with the person's words (up to 16,000 characters), the session's name, project and last recent reply (last 4,000 characters), and the video's path, length and `frames/` folder;
- it keeps its video for follow-ups, subject to the route's media budget.

A failed start reaches the session as Razor's input: "Your helper {name} could not start to watch the video: {sentence}", including a full children cap.

The parent reads "(Video: {path}, {duration} long. Your helper {name} is watching it on Gemini and will report a machine-made description and timeline of key moments, with frames; …)" ahead of the person's words, and gets no video itself.

## The watcher

Its text asks for a report that opens "Machine-made description of {path}; it can miss or misread things.", then a short description and a timeline of the moments that bear on the person's words, one `MM:SS` line each with a still saved by ffmpeg into `files/<hex>/frames/<MM-SS>.png` beside the video. Any client can fetch the stills through the files route.

Its report is its clean turn end, not `agent finish`: a tool call left last would leave nothing for its next turn to resume from. Follow-ups go by `message` while it works and by continuing it after (the person's input to a finished child continues it too); each can use the kept video and reuse a fresh upload on the chat route. Being in place, it has nothing to merge; settling only records the decision. Escape on the parent does not stop it; closing the parent closes it, and a watcher closed before its report reports nothing.

A watcher is a server-started child rather than a single Gemini request because a child already has the row, the shell for ffmpeg and frames, and follow-ups with the video kept; a lighter helper would need each added back. It is started by the server, not by asking the parent model to start one, so no parent turn is spent on whether the model obeys.

## Gemini's chat route: what holds

- Over the OpenAI-compatible chat path, an `image_url` holding the Files API `uri` (or a `data:video/mp4` URL) is taken as video, with sound, through tool round trips. Parts typed `file`, `input_video` or `video_url` are refused.
- **Nothing on this route sets frame rate or resolution.** `video_metadata` is silently ignored and `extra_body.google` refuses it. Gemini sees one frame a second at about 70 tokens a frame, enough to misread small text and to miss a 0.2-second flash. So the watcher's text tells it to look closer with ffmpeg: `freezedetect`, `mpdecimate`, a scene filter, and frames cut at full rate around a moment. A native `generateContent` path would give frame-rate control, but it is a whole second wire (contents, system instruction, tools, thinking, stream reader, signatures); build it only when a measured case needs it.
- **Uploads**: one raw request to `/upload/v1beta/files` with the key as `x-goog-api-key` (or `x-api-key` through a vault), then a read each second until the file is ACTIVE, within five minutes. A chat request naming a file still PROCESSING reports zero prompt tokens. No error carries the key, Google's own FAILED reason included.
- **An unknown or expired file is a 403**, which the chat route would read as a bad key. So expiry is decided from Google's `expirationTime`, never from a failed request: a video is uploaded again only when its upload has an hour or less left.
- **The record holds the upload**, not the bytes: each upload, first or renewed, is a `razor_upload` item `{path, uri, expires}` recorded with the next response, so a watcher's conversation, which closes at each report and reopens per question, and a restart reuse it. The recorded input keeps its file path; after a successful turn the conversation can replace a spent part with text. Inline `data:` URLs were not used because the whole video, a third larger, would ride in every request of the turn.
- Uploads run inside the turn, in the task's select beside the request, so Escape stops them. A failed upload (network, FAILED, the five-minute limit) puts "The video {path} could not be sent to the model: {why}." in its place and is tried again next turn, never twice in one.
- The user message holds images, then the video, then the text: Google asks for text after video.

## What the phone sends

- An `.mp4` through the files route, under the 32 MiB body bound, then `ClientInput.video` with the words in `text`, never the path in `files` too. It sends `video` only where `server.video` is true and falls back to `files` elsewhere.
- It targets 24 MB, trying 1080p HEVC first and 960 × 540 if the first export is cut short or reaches 30 MB. The picker offers clips up to three minutes, with a one-second tolerance for picked files. The app's export limit does not change for Antigravity's smaller media budget.
- "Watching…" shows while the helper row whose `launched` is the video input's entry is working.
- It makes its own poster still. The files route serves `.mp4` as `video/mp4` and `.mov` as `video/quicktime` with byte ranges, so AVPlayer plays them.
