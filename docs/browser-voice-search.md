# Browser, voice and search

Capabilities from programs and online services outside Razor include a browser, desktop control, voice and web search. Each works out of the box once its program is installed or its key is set, and each is optional.

## The browser

Agents can drive a real Chrome browser from their shell with [agent-browser](https://github.com/vercel-labs/agent-browser), a command-line browser from Vercel Labs (Apache-2.0) that ships beside the `razor` binary. The server puts it on its agents' `PATH`, so any agent can open a page, read it as a list of the page's elements, each with a short reference it can click or type into, wait for content, run page JavaScript and take screenshots.

The starter pack, the folder of default settings, prompt files and skills that Razor ships, includes a skill (written instructions agents load by name) that tells agents how to load agent-browser's own guide, matched to the shipped version. Each agent gets a browser of its own: Razor sets `AGENT_BROWSER_SESSION` to the session's id in every agent's shell, which names the browser agent-browser opens.

`razor setup` downloads the Chrome that agent-browser drives. To do it yourself, use the copy beside Razor, or the one on your `PATH` if you built from source:

```sh
~/.local/share/razor/current/agent-browser install
```

On minimal Linux systems, Chrome needs system libraries even when its download succeeds. This installs them, and needs `sudo` and permission to install packages. On Debian or Ubuntu without sudo, ask an administrator to run `apt-get install sudo` first. `razor doctor` does not check whether Chrome can launch; `agent-browser doctor --offline` does, with a test launch.

```sh
~/.local/share/razor/current/agent-browser install --with-deps
```

Built from source without the release script, Razor has no copy of its own; install agent-browser from npm, and it is used from your `PATH`:

```sh
npm install --global agent-browser
agent-browser install
```

## Desktop apps

Agents can use [Cua Driver](https://github.com/trycua/cua/tree/main/libs/cua-driver) (MIT), shipped beside Razor, to read and operate desktop apps through the operating system's accessibility interface. Its command line, `cua-driver`, talks to a background program of its own, which the Razor server runs for its agents on a socket in Razor's folder (`~/.razor/cua-driver.sock`), only where it can work: on a Mac once Razor has Accessibility, on Linux when the server has an X display (`DISPLAY`, which XWayland provides under Wayland). The program stops with the server. The starter skill `cua-driver` shows agents how to read Cua Driver's own guide from Razor's running background program. `razor doctor`'s Desktop line says whether the background program answers; a build from source runs it only with a `cua-driver` binary beside `razor` and, on a Mac, the signed launcher from a published release.

On Linux an agent need not share your screen, or need one at all: `razor desktop` gives the agent that runs it a desktop of its own, 1440 by 900, that you do not see. Everything it opens afterwards is there, with a browser profile of its own, and it closes with the session, or when the agent has been idle for `[sessions] park_minutes` with nothing running. Any number of agents can have one at a time. It needs a few programs; on Debian or Ubuntu:

```sh
sudo apt install xvfb openbox dbus-bin dbus-daemon at-spi2-core
```

`razor doctor` says whether they are there. On a Mac an agent opens an app with `razor desktop open "Google Chrome" https://example.com`. The app starts as a copy for that agent alone, on a virtual display of 1440 by 900 that you do not see, and its windows stay there; one can show on your screen for an instant as it opens. Your pointer and the app you are typing in are left alone, and what you open yourself opens in your own app. The copy has settings of its own and is not signed in, though it can reach the passwords that app keeps in your keychain. An app from the App Store, and some others such as 1Password, have your documents and account in both copies, so an agent opens one only when you ask it to work with those. It stays open until the agent quits it or its chat closes. If something in it is unsaved then, the app comes to your screen and asks; what an app does not ask about, such as a half-filled form in a browser, is lost. The copy's own settings, with an editor's unsaved files, a browser's history and logins, and whatever the agent set up there, such as a VS Code snippet, are kept in `~/Library/Caches/razor-desktops` for a week after the chat has closed, readable by your account alone, and then deleted. Up to sixteen agents have such a screen at a time. It needs Razor's Accessibility permission, and a Mac that is not locked. The clipboard is one for you and all agents. The copies are in the Dock while they run, and System Settings lists the displays as `Razor agent 1` and so on. To a presentation app such a display is a second screen. When your slides go there, the agents' displays go away within a second, your slides come to your own, and the agents get theirs back when you are done. Apps that come with macOS, such as Finder, Safari, Notes and TextEdit, are refused, since macOS runs them only once.

A desktop of its own keeps agents out of each other's way and yours. It is not a wall: they still run as you, with your files and network.

Cua Driver tries to work in the background, without bringing windows forward or moving your pointer, but it does not always manage to: on a Mac it has taken over the screen and mouse during a task. Agents are told to say so before a desktop task. On a Mac it keeps the display awake until ten minutes after an agent's last call, since it cannot read or operate apps while the Mac is locked. Razor turns off Cua Driver's usage reporting and its update check ([Security](security.md#contacting-only-your-model-provider)).

On macOS, desktop control and screenshots require permissions for Razor; see [screen and control](security.md#screen-and-control-on-macos). On Linux, it needs the desktop's accessibility bus (AT-SPI). Screenshots, accessibility output and clipboard contents can contain private information.

## Web search, page reading and answers

Agents get three web tools and never choose a provider: `search` (titles, links and excerpts), `fetch` (a page's text, optionally only the lines matching a phrase) and `answer` (a cited answer). Each tries the providers you list in order and moves to the next when one fails or returns no text; the result's first line names the provider that answered.

| Provider | Key | Used for |
| --- | --- | --- |
| [Exa](https://exa.ai) | `EXA_API_KEY` | search, fetch, answer |
| [Parallel](https://parallel.ai) | `PARALLEL_API_KEY` | search, fetch, answer |
| [Firecrawl](https://firecrawl.dev) | `FIRECRAWL_API_KEY` | search, fetch |

`razor keys` saves these keys in `~/.razor/keys.toml`; a running server uses them from then on. The starter pack lists all three providers, and a tool appears only while one of its providers has a key. The order is yours to change:

```toml
# ~/.razor/config.toml
[web]
search = ["parallel", "exa"]
fetch = ["exa"]
answer = ["exa"]
```

Claude and GPT also keep their own web tools, with or without these keys: Claude's web search and fetch, within your Claude subscription, and GPT's hosted search, billed the way your GPT sign-in is. Razor's three tools join them when a key is set. Other models have no web tools of their own, so without a key they have none.

## Voice

Voice has three parts. Each needs its own program, and Razor ships one of them.

### Replies read aloud

Click the ▶ beside the newest reply, or type `/listen`, to hear it. The starter pack's `speech` program, `scripts/speech.py`, sends the text to [ElevenLabs](https://elevenlabs.io). Set `ELEVENLABS_API_KEY` with `razor keys` (a restricted key needs Text to Speech and Voices (read)), or use the ElevenLabs speech upstream on a [paired vault](machines.md#pair-a-worker-with-a-vault). If the worker's vault speech is unavailable or denied, new speech and voice listings are refused instead of using a local key. The program reads code blocks, tables and links as short phrases rather than spelling them out. With `ffmpeg` installed it also sets the volume and measures the waveform the terminal draws.

macOS plays the audio with `afplay`. Linux has no player by default; with `ffmpeg` installed, this one works:

```toml
# ~/.razor/config.toml
play = ["ffplay", "-nodisp", "-autoexit", "-loglevel", "error", "-af", "atempo={rate}"]
```

Audio plays on the machine the terminal app runs on. Over SSH that is the machine you connected to, not the one in front of you, so there the ▶ and `/listen` play nothing and say so, and recording is refused. To hear replies on the machine you sit at, install Razor there, pair it with the other machine ([More machines](machines.md)), and open the session from its own terminal app: the other server still makes the audio, and this one plays it. Agents' spoken notes reach it the same way.

Any program that reads text on standard input and writes MP3 audio to standard output can replace local `speech`. Its last argument names the speaker: a resident's name, or the session's id, so one agent can have its own voice. It gets the chosen voice, gain and expressiveness in `RAZOR_VOICE`, `RAZOR_GAIN_DB` and `RAZOR_EXPRESSIVENESS`, and run with `--voices` it prints its voices as JSON, for the voice list below. A replacement on a vault speech worker must also honor the [vault speech program contract](design/agent-voice.md#the-speech-program).

### Voice notes you record

Ctrl-R (or `/record`) records a voice note: Enter sends it, Escape stops it for review. It needs two programs: one in `capture` that reads the microphone, and one in `transcribe` that turns the recording into words. Razor ships no transcriber, so bring your own speech-to-text program; it must read the recording, a WAV file (16 kHz, mono) from the terminal app, on standard input, write the words to standard output, and on failure make the last line of its standard error the sentence you should see. The microphone, through `ffmpeg`:

```toml
# ~/.razor/config.toml, macOS
capture = ["ffmpeg", "-nostdin", "-f", "avfoundation", "-i", "none:default", "-ac", "1", "-ar", "16000", "-f", "s16le", "pipe:1"]
transcribe = ["/path/to/your/transcriber"]
```

On Linux with PulseAudio or PipeWire, replace `-f avfoundation -i none:default` with `-f pulse -i default`.

### Spoken notes from agents

An agent can send you a spoken note when it finishes or cannot go on, using the same `speech` program. A note appears in your inbox with a ▶, and the terminal app you used last plays a new one by itself if its machine has a player (`play`; macOS has one by default). By default an agent may speak outside quiet hours, with no daily limit. With `when` set to `away`, it speaks only while you are away, unless you asked for a voice note: you count as present for a minute after you type in a terminal app on a machine that can play audio, not over SSH, and on a Mac after any keyboard or mouse use.

These settings are kept by the server, not in a settings file:

| Field | Default | What it does |
| --- | --- | --- |
| `when` | `"always"` | When agents may speak: `always`, `away` or `never`. |
| `voice` | `""` | The voice id to speak with, from `/v1/voice/voices`; empty is the speech program's own. |
| `families` | `{}` | Different voices for different agents: Razor gives each agent one of sixty named families by its id, and this maps a family's name to a voice id; an unknown name is dropped. Empty: every agent uses `voice`. |
| `gain_db` | `9.5` | How much louder to make the audio, in decibels (needs `ffmpeg`). |
| `expressiveness` | `0.5` | From 0 (steady) to 1 (lively). |
| `quiet` | `{"from": "22:00", "to": "07:00"}` | No spoken notes. Non-urgent alerts in the phone and Mac apps for notes, deliveries and questions wait for one summary when quiet hours end. Set both times equal to turn quiet hours off. |
| `daily_characters` | none | The most characters agents may speak in a day; a voice note has no other length limit. Absent or `null`: no limit. |
| `call_voice` | `""` | The voice of live calls in the Razor apps. |
| `call_daily_dollars` | 10 | The most calls may spend in a day, in US dollars. `0` turns off calls. Absent or `null`: the default. To go without a limit, set 1000000: from $100,000 up, the phone shows none. |

[Live calls](design/call.md) need `OPENAI_API_KEY` in the server's environment or [keys file](configuration.md#keys), or a custom GPT-Live endpoint in `[live] url`. Signing in with ChatGPT alone does not enable calls. Muting cuts your microphone without silencing the voice; hold hushes the voice and queues replies until you release it. Neither pauses billing. A phone that supports spoken confirmation reads the action aloud before listening for “yes” or “confirm”. Speaking during the ten-second countdown cancels it, even if your words haven't been transcribed yet.

An agent can mark its note or question `urgent` to send its alert right away. Alerts for finished or failed turns and plan limits do not wait. The `notify` and `ask` programs run as usual.

Change one with `razor config`, naming the field after `voice.`. A value is JSON, or text if it is not; `unset` puts the field back to its default, which is no limit for `daily_characters` and $10 for `call_daily_dollars`. Each command prints the field's value afterward:

```sh
razor config set voice.call_daily_dollars 5      # at most $5 of calls a day
razor config unset voice.call_daily_dollars      # restore the $10 daily limit
razor config set voice.quiet '{"from": "22:00", "to": "07:00"}'
razor config get voice.daily_characters          # null: no limit
```

Or read and change them through the server's API, here with the `razor_api` shell function from [Using Razor from scripts](scripting.md#the-local-api). A change sets the fields it sends; the others keep their value, and `null` puts a daily limit back to its default: none for `daily_characters`, $10 for `call_daily_dollars`. With paired servers, the settings live on the server that `[server] shared` names: the others read that server's settings, and refuse a change with that server's name, so you change them there. Each server uses its own clock to decide when the hours apply:

```sh
razor_api http://localhost/v1/voice                # the current settings
razor_api http://localhost/v1/voice/voices         # the voices the speech program offers
razor_api -X PUT -H 'content-type: application/json' http://localhost/v1/voice -d '{
  "when": "away", "quiet": {"from": "22:00", "to": "07:00"}
}'
```
