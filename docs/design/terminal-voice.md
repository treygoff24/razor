# Voice in the terminal

The terminal records and sends voice notes, plays saved notes, and reads replies aloud. The code is `crates/terminal/src/audio.rs`; see [voice notes](voice-notes.md) for the server.

## Controls

- **Record.** Ctrl-R, `/record` or the composer's Voice chip starts capture. Ctrl-R never stops it; while a note is held or sending, recording again is refused until it is sent or discarded. Recording stops any playback, and a Persistent effort refuses voice notes.
- **Recording.** Enter stops and sends. Esc stops into review. At ten minutes capture stops into review.
- **Held for review, or failed.** Enter sends, or tries again; Esc discards. A capture that failed before it had audio starts a new recording on Enter.
- **Sending.** Esc discards the local note and says "The voice note may still arrive.", since an unconfirmed admission can still land. It never stops the agent.
- **Playing.** A saved note's waveform is a click and Tab/Enter target. The newest completed reply has ▶ at the right end of its cap; `/listen` reads the same reply. Starting another item replaces the current one; opening the same one again stops it. Esc stops playback before any other back-out layer. A failed playback keeps its target: Enter (with an empty composer) retries, Esc dismisses. Only [voice deliveries addressed to this terminal](voice-notes.md#one-automatic-playback-destination) play automatically.
- **Quitting** with an unsent note: the first Ctrl-C warns "QUITTING WILL DISCARD AUDIO. Esc stays."; the second discards it.

Keys come from the `voice` context (`voice.accept`, `voice.cancel`) and `global.record`, so the hints print whatever the person bound.

The note lives in the band, leaving the draft, images, undo and answer address alone. It is an ordinary input, never an answer to an ask. While a note is unsent, the terminal refuses to switch sessions and the model picker does not offer Persistent.

**When Voice shows.** Only when the addressed server advertises `transcribe`, this machine's `capture` is set, and `SSH_CONNECTION` is absent; `/record` says which is missing. Playback is refused over SSH too, since the sound would come out of the far machine. `capture`, `play` and the machine's name are re-read off the loop at each use from the terminal machine's own config, never a project's or the server's.

## What it looks like

```text
 ❯ Message the agent · Voice Ctrl-R          hint when Voice is available
 YOU · Opening microphone…
 YOU · Recording on mac            0:12
 ▁▂▄▇█▅▂▁▃▆▇▄▂▅▃▁▁▂▅▇▄▂▁▂
 Enter sends · Esc stops it
 YOU · voice note                  0:17      held: Enter sends · Esc discards
 ◐ Sending voice note…                       then ◐ Transcribing…
 ✗ Couldn't transcribe it: no words.
 Enter tries again · Esc discards
   YOU  voice note · 0:17                    saved note, then its transcript
        ▶ ▁▂▄▇█▅▂▁▃▆▇▄▂▅▃▁
  ▌ ▶ ▁▂▄▇█▅▂▁▃▆▇▄▂▅▃▁ 0:09                  an agent's voice note (violet)
 ↳ queued · ▶ voice note · Could you…        queued note
 Getting it ready to read aloud · Esc stops it
 Reading aloud · Esc stops it
```

The reply cap shows ▶, then ◐ while preparing and ■ while playing; the band says what is happening once. The playing item keeps ■ until it stops, even if a newer reply arrives. A failure shows the server's or program's sentence unchanged, prefixed ✗. The waveform is the recent-speech trace, at most 48 bars: a filling meter made steady speech look static. A saved note's trace describes the recording and does not move while playing.

**Levels.** Each 100 ms window's RMS maps linearly from −55…−15 dBFS to 0…255, clamped, the same rule as the phone's `Dictation.swift`; a saved note keeps 48 equal-time averages, and an empty list draws flat. One drawer maps the value to `▁▂▃▄▅▆▇█`. No movement is invented.

## Capture

`capture` and `play` are machine keys holding argv. `capture` is empty by default and must write 16 kHz mono s16le PCM to stdout, with no appended arguments. On a Mac use `ffmpeg -nostdin -f avfoundation -i none:default -ac 1 -ar 16000 -f s16le pipe:1`; on Linux use `rec` or `arecord` with the same output. `play` gets the file path appended and `{rate}` replaced, 1.0 for a person's note and 1.2 for a reply or an agent's voice note. The Mac's default is `afplay -r {rate}`; elsewhere it is empty. External programs keep audio libraries and device policy out of Razor; native capture would add device and sample-format handling, decoding and Linux ALSA build dependencies.

- Both programs run without a shell, with stdin and stderr closed, killed on drop, **in the terminal's own process group**, so a terminal hangup reaches them. `shell::Group` cannot be used here: it makes a new group. A wrapper script must `exec` its audio program.
- The terminal writes a WAV in the system temporary directory under `razor-audio-<pid>-<time>` (folder mode 0700, files 0600). A normal quit removes it; a crash can leave it behind.
- **No sound.** No bytes for two seconds, or two seconds of exact zeros, fails with "The microphone gave no sound. Check that it is the right one and that Razor may use it." Low room noise is valid silence. Success needs counted samples, never exit 0 alone; a program that exits mid-capture fails with its own sentence. Stopping keeps the partial last window.
- Ten minutes of 16 kHz PCM is about 19.2 MB, under the 32 MiB upload bound.

## Sending

Sending has up to three steps: create the session if needed, upload the WAV to `POST /v1/sessions/{id}/files/voice.wav`, then admit it with `POST /v1/sessions/{id}/input`. The input carries `voice: {file, duration_ms, levels}`, any staged model and effort, and a request id (`voice-<run>-<note>`). Enter retries a failed step without repeating an earlier one that answered.

**Admission retry.** After HTTP 409, HTTP 502 or a lost connection, the terminal waits one second and tries again, until `min(duration, 3 h) + 330 s` from the first admission attempt. The same request id returns the existing entry if the server already admitted it. Session creation and upload do not retry automatically. Any other refusal, or running out of retries, shows the sentence and "Enter tries again". Esc cannot cancel server transcription.

**Drafts.** Voice admission leaves the server's draft alone. The note leaves the band when admission answers with its entry and reaches the transcript through the stream.

## Playing

A note plays from `GET /v1/sessions/{id}/files/<file>`; the last completed reply plays its adjacent main text entries in order from `GET /v1/sessions/{id}/speech/<entry>`, skipping thoughts and side replies. Each download uses the admission retry rule with a 330 s retry window and streams up to 32 MiB into a private file removed after playback. A voice delivery is marked read once it has played.

**Open.** Which app macOS asks microphone permission for when Razor runs inside a terminal host such as cmux has not been verified with a real microphone.
