# Agent voice notes

A root agent can speak a note to its person: `message` with `type: "note"`, `to: "parent"` and `voice: true`. The note is an ordinary delivery that also carries a `Voice` (audio file, duration, waveform levels) and a `sound` of `terminal`, `phone` or `silent`. There is no second inbox. A configured `speech` program turns text into audio. The vault reserves the ElevenLabs route, not a particular voice.

## Who may speak, and when

- Only roots, resident homes and resident threads speak, and only to the person. A child's spoken note is refused; it writes to its parent.
- The text is one line, because a delivery shows its first line and the spoken and shown words must match. It is not empty. There is no length limit beyond the daily character limit.
- `requested` means the person explicitly asked for this voice note. It lifts only the "person is at their computer" refusal.
- Settings, on the owner (below): `when` is `always` (default), `away` or `never`. `away` refuses a note while a terminal reported input within the last 60 seconds, unless `requested`. `never` refuses every note.
- Quiet hours default to 22:00–07:00 local; equal ends mean none. A note during quiet hours is kept with sound `silent`.
- `daily_characters` is unset by default (no limit). Set, a note longer than what remains today is refused. Characters are charged before synthesis, and a failed synthesis is not refunded.
- A reply read aloud on the person's tap is not a note and skips these checks.

Refusals tell the agent to write instead.

## One settings owner

`[server] shared` in machine config names one server id; empty means this server. That server keeps `voice.json` (settings, today's date and usage) under one lock, read on every request, written atomically. Every other server asks it: `POST /v1/voice/reserve` with the note's character count, or `null` to read settings. Per-server settings would multiply spending; replicated ones would conflict. An unknown or unreachable owner refuses the note. A corrupt `voice.json` refuses rather than resetting usage. `GET /v1/voice` reads through to the owner; `PUT` and the local-mode voice list work only on the owner and elsewhere name it. A vault speech worker lists its own vault's voices. `PUT` changes the fields it sends, keeps usage, clamps gain to ±20 dB and expressiveness to 0–1, cuts voice ids to 128 characters, drops unknown families and checks quiet hours as `HH:MM`.

Trap: a `voice.json` written before version 2 treats an exact 3,000-character limit as no limit, and gets the default quiet hours; those were old saved defaults, not choices.

## Where it plays

Each terminal has a run token. It sends `PUT /v1/voice/activity {terminal, active}` when the person types (at most every 15 seconds), and on macOS when CoreGraphics reports input since the last 15-second sample. It reports only when it has a play program and is not over SSH; it sends `active: false` on quit. A server that is not the owner forwards the report once. The owner keeps at most 64 terminals, each active for 60 seconds; the server's receive time is used so machine clocks never matter.

The owner picks the newest active terminal. Sound is `silent` in quiet hours, else `terminal` with that token, else `phone`. Push leaves out the Apple sound for `terminal` and `silent`, and never sends the words through Apple. The named terminal plays a fresh voice delivery once: unread, under ten seconds old, not archived or revised. Speech plays at 1.2 speed, recorded input at 1.0. Only finished playback marks the delivery read. Transcript and inbox show a violet play row with the waveform; one player serves notes, replies and recorded inputs, and Escape stops it.

## The speech program

Text on stdin, MP3 on stdout. The last argument names the speaker: a resident's name for its home and threads, else the session id, so a pack can give one agent its own voice. Environment: `RAZOR_VOICE`, `RAZOR_GAIN_DB`, `RAZOR_EXPRESSIVENESS`, and a fresh `RAZOR_WORDS` path for `{duration_ms, levels, words:[{start_ms,end_ms,text}]}`. Razor reads at most 1 MiB of this metadata and keeps it as `speech/{entry}.json` beside `speech/{entry}.mp3`. Vault speech must supply nonempty audio and coherent timings before Razor publishes either; a local program can omit the metadata. A spoken note uses the duration and up to 64 levels. `--voices` prints the voice list that `GET /v1/voice/voices` returns (at most 1 MiB, not cached).

`RAZOR_VOICE` is the settings' voice for the speaker's family, else the default voice. The family is `protocol::family` of the speaker (FNV-1a over `families.txt`; the file's order is part of the choice, so reordering it changes every agent's voice).

Uncached read-aloud, spoken notes and the voice list use the same [vault speech selection](vault.md). An unavailable or denied selection returns 503 without running a program. Razor sets `RAZOR_SPEECH_MODE` to `local` or `vault`. Vault mode passes `RAZOR_VAULT_URL` and `RAZOR_VAULT_TOKEN` only in the process environment and strips the local ElevenLabs key, base URL and proxy variables. The bundled program, `scripts/speech.py`, uses the loopback capability without proxies, redirects or fallback; in local mode it reads `ELEVENLABS_API_KEY`.

Defaults: `eleven_v4_turbo`, similarity 0.75, stability `1 - expressiveness`. Text over 2,500 characters goes in pieces cut at paragraph, sentence or word ends, two requests at a time, each sent with its neighbours as `previous_text`/`next_text` except on `eleven_v3`, which refuses them. Word timings come from the alignment, offset by the audio before each piece. The program rewrites links, code and paths for the ear and limits delivery tags. ffmpeg applies gain and a limiter and measures levels; without ffmpeg the audio keeps its volume and has no waveform.

A pack's speech program can enforce a credit reserve with a subscription counter check before synthesis. The check compares the remaining credits, after subtracting the input byte count, with the reserve. In vault mode the program gets the counters and generation from the vault, sends that generation with every synthesis piece and never looks up a local key.

## Design choices

- Speech is an API job, not a tool's: the owner may be a paired server, and only the API reaches peers. `Children` asks through the `speak` handle the API sets at start.
- No claim protocol between terminals: two active terminals on one machine may both play; a failed play leaves the note unread with no second push.

Flows: 62 (the daily character budget), 143 (voice notes).
