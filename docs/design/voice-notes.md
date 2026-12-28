# Voice notes

A person speaks an input. The client uploads the recording and sends
an ordinary input naming it: `voice: {file, duration_ms, levels}` on
`POST /v1/sessions/{id}/input`, with whatever else an input carries
(typed words, pictures, files, a quote, a skill, staged model, effort
and speed). The client does not choose how the recording travels.

A model-bound composer checks `GET /v1/models?ready=true`, with
`session` when it has one. The `voice_notes` list names the ready models
that can take an ordinary note, as `{model, kind: "transcript"}`, when the
home has a transcription program. This says the words can go; it
neither promises that the provider will hear the recording nor chooses
the audio route. No route stamp or special send is needed.

**The words always go.** The server runs the configured `transcribe`
program on the recording before it admits anything, and admits one
ordinary input whose `text` is the typed words and then the spoken
ones, with `voice` beside it. From there it is exactly a typed input:
pending, taken, taken back, delivered at the next tool boundary,
retried, moved between sign-ins, carried on a page, searched and read
by recaps and plugins as its text. Nothing about a note waits on, or
is converted after, anything that happens to its recording.

**The recording goes as well, where it can.** On that input's own
turn, a model that hears audio also gets the recording as an audio
part beside the words, on each request of the turn. Whenever the
recording cannot go, the same request goes without it. Which models
hear is in [Models](../models.md#which-models-hear-a-voice-note).

## The recording beside the words

**When the note arrives**, before the transcriber runs, the server
checks the Send, the session and the file, and marks the input a
candidate with `original: {sha256}` when all of this holds; otherwise
the note is words alone and one `server.log` line says why:

- the Send came to this server from the person, not through a paired
  or forwarded hop, a program or for a named person; on a resident's
  thread, from the person's own directly enrolled device;
- it carries no video, no command (words starting `/`), and does not
  change the model, turn cyber on, ask for Persistent or hand over;
- the server has no named people, and the session has no payer,
  channel or helper parent, is not a resident's job thread (a watch,
  schedule, capture, dream or answering) and is not in cyber mode;
- the session's model hears: Gemini on the Google sign-in, or Astra on
  the ChatGPT sign-in with code mode on; and the session is not closed
  or in a call;
- the file passes the checker below, whose bytes the server hashes.

`original` records only that the recording was a candidate when the
note arrived. It does not say the recording went. Nothing reads it to
decide how the input is retried, carried on a page or shown to a later
turn.

**The recording leaves once.** The first send that carries the note's
words carries the recording with it, when the route's
[`hears`](core.md#what-a-route-can-do) is set, and the `Sending` fact
that is saved before anything leaves names the note. So a crash, a
retry, another sign-in or a second try of the words never sends it
again: those carry the words alone. A note that was still waiting has
gone nowhere, and its recording goes with its own turn, after a
restart too.

**In a ChatGPT turn** the engine (`crates/engine/src/responses/`) puts
the audio part in the input's own user item, after its words, and
builds every request of the turn twice: with the part and without it.
A turn has one recording at a time, so of two notes read in one turn
the first has its recording and both have their words; a Persistent
turn has none. Before each request that would carry it, the engine
reads the file again and compares its hash. A request over the size
limit with the recording in it, a changed or missing file, or cyber
mode sends the request without the recording.

**A request carrying the recording is sent once.** If it fails
before the reply starts (any HTTP error but a policy refusal, or no
connection), the same request goes again without the recording as an
ordinary request, with a typed turn's retries from
there. A policy refusal is not sent again. Once the reply has
started, a failure is a typed turn's failure and ends the same way.
After any failure, or any request that went without it, the
recording is off for the rest of the turn. So it is once a reply
names a served model other than the one asked for, or reports the
`daybreak_blue` access program: the turn goes on as a typed turn
does, and its later requests carry the words alone. While the turn's
requests succeed, each later step carries it, whatever joins the turn
meanwhile. While a recording is live in a turn the engine starts no
side reply.

A voice note sent while a schedule, heartbeat or watch runs on a model
that is not the session's own is not shown to that model: at the next
step the turn goes on, on the session's own model, with the note and,
where that model hears, its recording
([how](core.md#his-words-in-the-clocks-turn)).

**On Gemini** the recording is an `audio` block of the prompt, after the
words, and Google's program keeps it in its own conversation, as it does
a picture, so it is not sent again. The engine checks the hash when it
builds the prompt. If the program turns the prompt down for its audio,
the same prompt goes again without the recording, pictures and all. The rules above about
which request carries the recording are ChatGPT's, where every request
of a turn holds the whole turn.

**Audio is never stored with a reply.** A provider's reply is
kept and sent again with every later request, so the engine drops
every `input_audio` and `output_audio` part in a reply, at any depth,
before the reply is stored; its text, reasoning, refusals, tool calls
and a tool's own data stay.

Each of these writes one `server.log` line, never the words:
`voice note <entry> on <session>: recording attached`,
`voice note <entry> on <session>: recording left out: <why>`, or at
admission `voice note on <session>: words only: <why>`. The session
gets no line for any of it.

**Unproven against the provider.** A request with the recording is a
typed turn's request with one more content part, reasoning items,
turn state and all. That shape has run only against the stand-in. If
the provider turns it away, the note goes on as its words.

**No sentence introduces the recording.** The lead on the words
already says a machine wrote them and may have misheard. A sentence
telling the model how to weigh the recording against them was
considered and left out; it is the first thing to try if a live test
shows the model ignoring the recording.

### The checker

The file is checked only for what protects something: at most
32 MiB (the request it rides in); a well-formed M4A, `ftyp` first
and every box inside the file (a cut-off upload); one track (the
model hears one stream); MPEG-4 AAC in an `mp4a` entry (the only
codec the provider was shown to take); and sample tables whose
timing entries give at least one packet and at most 30 minutes, the
longest note the apps record, whose size table lists that many
packets, and whose sizes add up to no more than the file's `mdat`
bytes in all. The checker reads tables only: it does not follow
chunk offsets to where each packet sits, and it does not decode
anything, so it does not show that the bytes are valid AAC. Sample
rate, channels, bit rate, brands, chunking and other boxes are
free, so a change to the recorder or to Apple's writer changes
nothing, and the caps turn away only a file no app made. A refused
file goes as its words alone and writes one `server.log` line with the
reason and the file's structure (size, the number of top-level
boxes and the first eight, track count, codec parameters, packets,
duration), never its bytes; a box's tag is written with anything
but printable ASCII escaped.

### Notes recorded before

An input with `original.route` is a note from when the recording went
in place of the words: its `text` holds only what the person typed.
Every reader gives it the lead "(Voice note. Only the text below is
available after this turn.)" in place of the transcript lead, and
shows it without `voice`. `voice_note` and `voice_caption` lines from
then still parse; nothing writes them.

## The words

- **A voice note is a typed input whose words a program wrote.** They
  are saved as `text`, with
  `voice: {file, duration_ms, levels}` beside it. Whoever reads the
  input gets its text and `voice`, without `original`.
- **Transcription is a configured program**, `transcribe`, as
  `speech` is: audio on standard input, the transcript on standard
  output, a failure's sentence as standard error's last line. That
  line goes to the sender alone: `server.log` gets only the program's
  exit status and how many bytes it wrote to each stream, never what
  it wrote, since either may hold the person's words. Razor knows no
  vendor, model or key. Unset, every note is refused.
- **The audio is an upload, and the input names it.** The client
  uploads raw bytes through `POST /v1/sessions/{id}/files/{name}` and
  sends the path; playback uses the files route with byte ranges, `.m4a`
  served as `audio/mp4` (without which AVPlayer may refuse it).

**The request.** `ClientInput.voice` is `{file, duration_ms, levels}`.
At most 64 levels (0 to 255, loudness from start to end; kept, never
read). Typed words before a transcript stay on their own line.

**What the model sees.** The words, led by "(Voice note, transcribed
by machine; some words may be misheard.)" on every route and on a
page. The saved input never holds the lead.

**Running it.** The route opens the file through `Controller::file`
(inside the session folder, no links) and hands the open file to the
program. A task of its own
owns the claim through admission, so a client that leaves does not
stop it. Limit: five minutes plus the note's length (counted up to
three hours); at most 1 MiB of UTF-8 output, refused rather than cut.
The program runs in its own process group, killed on every way out but
a clean exit.

**Keeping a note single.** The claim keys on the opened file's device
and inode, not its path: `files//…` once ran a second time beside
`files/…`, and case aliases would on macOS. The request id deduplicates
admission for the life of the session, checked before the claim,
under it and at admission. A note with no request id has no
protection once admitted, and a restart during transcription admits
nothing, so the resend transcribes again.

**Refusals**, each admitting nothing:

| Answer | Meaning | The client |
| --- | --- | --- |
| 409 "This voice note is still being transcribed." | that note's program is running | wait; resend later to learn the outcome |
| 429 "Razor is busy with four voice notes and replies already. Send it again in a moment." | nothing started | resend in a moment |
| 503 "This computer has nothing set up to turn speech into text. Name a program for it as `transcribe` in the settings." | no program | show it |
| 500 "Couldn't transcribe it: …" | the program's last line, a timeout, an exit status, no words, not UTF-8, or more than 1 MiB | show it; resend the same file, no new upload |
| `{entry}` | admitted, or the first entry on a resend | a typed input from here |
| a dropped connection, a 502 | unknown | resend with the same request id |

Through a paired server, forwarding gives up after 30 seconds with 502
while transcription runs on; the resend gets 409 or the entry. The
four-program cap is shared with speech, so a burst of read-alouds can
refuse a voice note with 429. `server.transcribe` on every `agents`
line says whether a home transcribes.

**Why upload then reference, not inline base64.** The request that
waits on transcription is about 1 KB, so retrying it over a bad link
costs nothing, and the claim keys on the file itself. Base64 would
resend the whole audio before the repeat check could run, add a third
to the size (about 1 h 40 min of audio in the 32 MiB body instead of
about 2 h 20 min), and hold several copies in memory. The cost is a
second request, the same one the phone already makes to send a file.

## One automatic playback destination

Speech plays on the computer when the person is at a terminal, on the
phone otherwise. The shared voice-settings owner chooses the player
once, before synthesis.

- Local terminals with `play` configured report input through
  `PUT /v1/voice/activity` with their process token; `active: false`
  removes it at close. The owner keeps at most 64 tokens, each expiring
  after sixty seconds, and picks the most recent. A Mac's
  fifteen-second login-input sample covers input outside Razor;
  terminal key, mouse and paste events report at most once per fifteen
  seconds. A report to a server that is not the owner is forwarded
  once.
- A delivery carries the chosen `terminal` token beside its `sound`;
  only that terminal auto-plays, notes from other sessions and paired
  servers included. All terminals share the read receipt after
  playback.
- Quiet hours choose silence. With a phone and a terminal present, the
  terminal wins; with no active terminal, the phone gets it, unread if
  no phone is present. A crashed terminal expires within sixty seconds.
  Routing stays fixed while speech is made, with no retry or queue.
- The default permission is Always; Away permits unrequested speech
  only away from the computer.

Choosing one terminal at the owner adds only bounded presence and one
delivery field. Per-session attachment would miss notes from other
agents and play twice across terminals; a playback claim would add a
request and a queue to every note.
