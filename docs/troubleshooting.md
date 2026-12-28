# Troubleshooting

Start with `razor doctor`. It starts no server, Razor writes nothing while it runs, and it prints no key's value; the Claude sign-in check it runs is Claude Code's own, which may create `~/.claude` and `~/.claude.json` if they are missing. Where that check can't tell, as over ssh on a Mac, whose Keychain is closed to it, doctor takes the answer of the running server. It lists the models ready here, those that need setup with what to do, and models on endpoints of your own; then one line for each other thing Razor runs on, found or missing with what to do; then whether your default model can run.

```sh
razor doctor
```

```text
Ready here: Fable, Opus, Sonnet, Haiku, Carbon, Hydrogen, Neon, Helium.
Needs setup: Sol, Terra, Luna, Astra (ChatGPT is not signed in; run razor login, or set OPENAI_API_KEY with razor setup); DeepSeek, GLM (FIREWORKS_API_KEY is not set; save it with razor setup or in keys.toml); Savant (SUBQ_API_KEY is not set; save it with razor setup or in keys.toml); Arlen (ABLITERATION_API_KEY is not set; save it in keys.toml or from an app's model list).
Your own: none; razor setup adds one (choose key, then other).
EXA_API_KEY: found.
FIRECRAWL_API_KEY: missing. For optional web search, run razor keys.
PARALLEL_API_KEY: missing. For optional web search, run razor keys.
ELEVENLABS_API_KEY: missing. For optional voice, run razor keys.
Browser: agent-browser is installed. Whether it works was not tried.
Chrome: Google Chrome 159.0.8154.113 at /usr/bin/google-chrome.
Desktop: cua-driver is running. Whether it works was not tried.
Agents' own desktops: ready. Whether they work was not tried.
Server: running.
Service: installed.
Model: opus, on Claude's sign-in, with a planned context window of 250000 tokens shipped with Razor, handover at 200000 tokens.
Razor can run on opus.
```

It exits 0 when your settings load and your default model can run. A model under `Needs setup` matters only if you want to use it; missing web keys only mean agents use their model's own web tools, and a missing voice key that nothing is read aloud. `Server: not running. Your next razor command starts it.` means no server is running for this home, which is normal before your first `razor` command; if a command then fails to start one, see [the server and settings](#the-server-and-settings) below. On a Mac with the server running, a `Mac permissions` line also says whether agents can see the screen and use the keyboard and mouse; when the service runs the server and either is missing, doctor asks whether to request them from macOS, and yes puts Razor in both lists in System Settings ([Security](security.md#screen-and-control-on-macos)).

Lines beginning `Settings:` also include notices about the old `key` file and avatar pictures that could not load. A notice does not prevent the server or an agent from starting. The terminal's status pane shows these in amber, and the server logs them when they change. The old `key` file is ignored; its notice says what to change.

Two places hold more detail. The server writes its errors to `~/.razor/server.log`; when it runs as the service that `razor install` sets up (the same server, started by systemd or launchd), read them on Linux with `journalctl --user -u razor`. The service is named after its home's folder without the leading dot, so a `RAZOR_HOME` of `~/.razor-work` has `razor-work`. Each session's folder, `~/.razor/chats/<id>/`, holds `startup.md`, which shows exactly what the conversation was sent at its start (`/startup` shows it in the terminal app).

## Restarting the server

Some changes apply only when the server starts, such as a key exported in its environment. Restart this home's server with:

```sh
razor restart
```

It waits for no agent: each working session is cut, and carries on by itself after the start. A live voice call ends. Agents get up to eight seconds to say where they stand, so most carry on in the same conversation. The server then goes on as the selected version, and every command that agents left running still reports how it ended, except at [the move from a version before 2.0](#updating). A service you edited to start Razor through a script of yours is stopped and started instead, so the script runs again; how those commands ended is then not known. If no server is running, it starts the installed background service, or a detached server if you have no service. Before it stops anything, `razor restart` checks the requested home with the program its service starts; it does not follow a service edited by hand to start a different home.

On a Linux server, an administrator may have set Razor up as a system service, in `/etc/systemd/system`. `razor restart` and `razor back` then keep it in that service. If the service starts Razor through a script, `razor restart` does not run the script again, so that your agents' terminals stay open; `sudo systemctl restart` with the service's name does. If your account may not restart the service and systemd does not start it again by itself (`Restart=always`), they stop nothing and name the command to finish with, such as `sudo systemctl restart razor.service`.

To stop without starting again:

```sh
razor stop
```

Stop succeeds if no server is running. A later `razor` command, `razor --print` and the `razor mcp`, `login` and `devices` commands start it again: the installed service if there is one, otherwise a server in the background. A system service with `Restart=always` starts again within seconds of `razor stop`; to keep it stopped, use `sudo systemctl stop` with its name. Set `RAZOR_HOME` on either command to select a different home. Commands the agents started keep running through a stop, so that the next server can take them back.

Sessions that were working when the server stopped go on by themselves if it was away for less than an hour. After a longer time each one's turn ends and says why; send it a message, or type `/continue all` to continue every interrupted top-level session. Work sent with [Persistent](models.md#persistent) goes on either way. After a crash, a call that had started and has no result shows as an unknown outcome and is not run again, and a Claude or Gemini agent whose last request may have been answered waits for your word, because it may have acted.

## Installing

**The clock looks blocky inside tmux.** Razor draws it with half blocks there by default because some tmux width tables cannot handle octant glyphs. If your terminal, font and tmux support them, run `razor config set ui.blocks octant`. Narrow screens still use half blocks. If the glyphs look broken, use `razor config set ui.blocks half` or restore the default with `razor config unset ui.blocks`.

**Pictures in the transcript are coloured blocks, not sharp.** The terminal app draws a picture's own pixels only in a terminal that answers the Kitty graphics protocol, such as Kitty, Ghostty or a recent iTerm2. Other terminals, and every terminal reached through tmux or mosh, get coloured half blocks. A picture stays a one-line chip when it cannot be read, is too large, is in a format the terminal app does not draw (such as an animated or lossless WebP), or has too little room on screen.

**`razor: command not found` after installing.** The installer links `razor` into `~/.local/bin` and, when that folder is not on your `PATH`, prints the command that adds it. For sh, bash and zsh, add this to your shell's profile; for fish, run `fish_add_path "$HOME/.local/bin"`:

```sh
export PATH="$HOME/.local/bin:$PATH"
```

**`Unsupported platform; use Linux x86_64 or aarch64, or macOS arm64.`** Releases and the install script support only those three platforms.

**`The Claude bridge at … has no Claude Code CLI; run npm ci there.`** A build from source is missing the bridge's npm packages or their bundled Claude Code CLI; the bridge is the small Node program Claude sessions run through. Run `npm ci` in the `bridge` folder of your checkout, or install with `scripts/install.sh --link`.

**`Run razor setup in a terminal.`** Setup, and `razor keys`, ask their questions in a terminal. For a script, sign in with `razor login` for ChatGPT, and if you use only ChatGPT put `model = "sol"` in `~/.razor/config.toml`; for Claude, sign in with Claude Code itself if you have it, or put `ANTHROPIC_API_KEY` in `~/.razor/keys.toml`; for any other provider's key, put its variable there and name its model in `model` ([Providers](models.md#providers)). `razor install` sets up the background service without asking, and `~/.local/share/razor/current/agent-browser install` downloads the Chrome the browser drives. Then run `razor doctor`. Optional keys can go straight into `~/.razor/keys.toml` ([its format](configuration.md#keys)).

**`Release checksum mismatch; download again from the release URL.`** or **`Node checksum mismatch; download again from nodejs.org.`** A download was cut short or changed on the way, and the installer stopped before installing anything. Run the one-line installer again; each run downloads afresh. An error starting `curl:` instead, such as `curl: (22) The requested URL returned error: 404`, means the download itself failed: check your connection and the address in the command.

## Signing in

**`Razor cannot run on … yet, the model it starts with. …`** Do what the `Model:` line above it says: on Claude's or ChatGPT's sign-in, what the `Needs setup` line says for it, such as `razor login claude` for Claude (`razor login console` for an Anthropic Console account), `razor login` for ChatGPT, or installing Node; on a provider, save its key, or fix the address, format or model id it names under `[providers]`. Then run `razor doctor` again. To use another model, run `razor setup` or set `model` in your settings.

**`ChatGPT is not signed in; run razor login.`** Run `razor login`, open the link it prints on any device, and enter the code it shows.

**`Claude is not signed in; run razor login claude, or set ANTHROPIC_API_KEY with razor setup.`** Claude's sign-in is missing or expired. `razor login claude` runs it again, or `razor login console` for an Anthropic Console account. On a machine with no browser, open the link it prints on any device and paste the code back.

**`The Claude bridge needs Node 22.18 or later on PATH (…); install Node, then run razor doctor.`** Claude sessions run through a small Node program. The installer downloads a private copy of Node only when it finds no Node 22.18 or later on your `PATH`; when it found yours, Razor keeps using the `node` on the `PATH` of whatever starts the server, and the line shows that `PATH`. Put Node 22.18 or later on it, run `razor install` again if the background service needs the new `PATH`, then `razor restart`.

**`… is not set; save it with razor setup or in keys.toml.`** or **`The AI company refused the key …, or never got a key; …`** A provider's model needs a key variable the server does not have, or the host refused the key it got. The first sentence is the model picker's reason for not offering the model; the second ends a turn on it, such as one from `razor --print --model gemini`. Save the key in `~/.razor/keys.toml` ([Keys](models.md#keys)), which applies at the next request, or export it where the server starts, then run `razor restart`.

**`provider_only is on, so Razor …`** The setting that keeps Razor to your model providers refused something; the sentence says what. Use a model on a provider under `[providers]`, or turn the setting off with `razor config set provider_only false` ([Security](security.md#contacting-only-your-model-provider)).

## The server and settings

**`Settings: invalid. <file> does not parse: …`** from `razor doctor`. A settings file has a mistake, named with the file and the problem; the server will not start until it loads, so doctor exits 1. Fix that file and run `razor doctor` again.

**`… keys.toml holds lines NAME = "key", each name letters, digits and _, each key a nonempty string.`** `keys.toml` holds a line that is not a variable's name and its key, and neither the server nor doctor starts until it is fixed ([Keys](configuration.md#keys)).

**`razor serve exited (exit status: 1) before answering; see …/server.log; last line: "…"`** The server a command started stopped at once, and the quoted line from `~/.razor/server.log` says why. The usual reason is a settings file that does not parse, named with the problem: fix the file and run the command again.

**`No Razor server answered within 10 seconds; … says why.`** No server came up. One that is still starting after ten seconds, on a busy machine for instance, is waited for up to 90, and the command says so meanwhile; it stops waiting when that server goes away, or when a background service has not begun Razor after 30. The message names where its errors are: `~/.razor/server.log`, or, when the background service started it on Linux, `journalctl --user -u razor.service`, whose name for another home is that home's folder without its leading dot. Read the last lines there.

**`Razor cannot listen on …/server.sock: …`**, usually as the last line of a `razor serve exited` message. The server could not make its socket in Razor's home, and the error after the path says why. `Operation not permitted` means something outside Razor forbids a socket there, such as a sandbox that an agent tool or a container runs commands in: run Razor outside it, or set `RAZOR_HOME` to a folder where it may make one. `path must be shorter than SUN_LEN` means the socket's full path is too long, which is over 107 bytes on Linux and 103 on macOS: set `RAZOR_HOME` to a shorter path.

**`A Razor server is already running for …`.** `razor serve` found another server using the same home, often the service and a server the terminal app started in the background, both trying. Run `razor restart` to stop this home's server and start it again. To install the background service, run `razor install`; it stops the old server first.

**`… cannot set …; move these keys to the person's file.`** A project's `.razor/config.toml` holds a setting only your own file may set ([Configuration](configuration.md#what-only-your-own-file-may-set)). Move it to `~/.razor/config.toml`.

**`This session has … working or starting children and children.max is …; raise it live or wait for one to finish.`** A session reached its limit of working helpers. Wait for one to finish, or raise `[children] max`; it applies at once.

**A session works for a long time and shows nothing new.** Open it to see what it last did; Escape stops its turn, and a new message gives it something to do. An agent that goes round, one full conversation after another with nothing changed, is only counted unless you turn on [`[sessions] stop_circles`](configuration.md#models-and-sessions): `razor query "SELECT * FROM circles WHERE seen > 3"` shows which.

**An agent went on in a fresh conversation and does not know something.** A fresh context opens with the [page](concepts.md#when-the-context-fills) the agent wrote and what Razor adds under it. Nothing is lost: tell it what is missing, or have it look with `query`. The `/startup` command shows what the conversation opened with.

**The page was refused.** `handover` refuses a page that names a file, lines or records it cannot fill in, or that is over 40,000 tokens, and says which part and how large; the agent mends it and calls again.

## The disk and the ledger

**`The disk that … is on is full, so no agent begins anything new. Make room and they carry on by themselves.`** With less than 32 MB free nothing new begins, so that what is under way can still be saved; reading goes on. `razor doctor` shows how large each file of the [ledger](design/ledger.md) and each copy of another server is.

**`Part of Razor's saved chats was damaged and could not be put back, so some lines are gone. …`** Razor mends most damage by itself, from its journal and last night's save, and says nothing. Here a saved line is gone for good. It may have been your Stop, so every session that was at work waits: read what it last did and send it a message.

**`Razor's saved chats were put back from an older copy, last written at …`** You put the home or the ledger back from a backup. Razor takes back again everything you made private, withdrew or erased since, and holds every unfinished session until you write to it. If the server's disk is gone and another of your servers keeps a copy, use [`razor restore`](machines.md#put-a-server-back-when-its-disk-is-gone).

**The ledger does not open, and the message names a file, a byte and a build.** A newer Razor wrote it. Run `razor update`, or start that version.

## Git locks

**A task or memory write reports `index.lock`: `File exists`.** Razor clears that store's `.git/index.lock` when a failed Git step finds it more than ten minutes old, logs the store and the lock's age in `server.log`, and retries that step once. A younger lock is left alone. To clear one sooner, run `ps ax -o pid,command` and check each Git process's working folder with `readlink /proc/PID/cwd` on Linux or `lsof -a -p PID -d cwd` on macOS, including Git left by an old server. Once none works in the store, run the exact `rm -- '<store>/.git/index.lock'` command in the refusal and retry the write. No other lock is cleared automatically.

## More machines

**A paired request says `Nothing was sent to <server>: <cause>.`** Razor could not establish the connection, the request timed out before it went, the other server was too busy to take it, or it refused this server's key; the cause says which. Follow it and retry. If the result instead says the request may not have arrived, check the other server's session or result before sending again: the operation may already have run.

**A settings error reports `address` under `[server]` or `address` or `key` under `[remote]`.** These fields are no longer accepted. Remove `address` under `[server]`. Under `[remote]`, remove `address` and `key` and keep the paired server's name as `server`. If the name is missing, confirm or pair the intended server first ([More machines](machines.md#1-pair-two-servers)); do not remove the remote setting and silently switch to the local machine.

**`[people] is not loaded while this server is paired with <name>: …`** A server with people cannot also be paired with another server, so it does not start ([People on one server](configuration.md#people-on-one-server)). `razor devices remove` needs the server running, so take `[people]` out of the settings for now, start the server, remove every pair with another server with `razor devices remove <name>`, then put `[people]` back; or keep the pairs and leave `[people]` out.

**`[people] in config.toml lets several people share this server, and it has a private chat, which none of them may read. …`** A private chat opens on every device of its server, so a server has either people or private chats. Take `[people]` out, erase each private chat from a device you enrolled, those among the deleted chats too, and put `[people]` back; `/save` with a folder keeps a copy of one. An always-on agent that is private can be erased once its `[residents.<name>]` is out of the settings. Or keep the private chats and leave `[people]` out.

**`Pair <name>: unreachable; check that server and its relay.`** (from `razor doctor`). This server could not reach the paired one. Check that its server is running and that `razor doctor` there shows its home relay connected. A server or app paired by an earlier version reaches nothing until it is paired again by code ([More machines](machines.md#servers-and-apps-paired-by-an-earlier-version)). A pair that answers shows which way its requests go: `direct`, or `relayed through` a relay, with the round trip. Relayed can be slower: a public relay limits how much passes, so a long chat of that server can take half a minute to open.

**`Pair <name>: no answer in 2 s; check the server and try again.`** (from `razor doctor`). Reaching the server and hearing back took longer than two seconds. Check that its server is running; if it is, the connection is slow or was only just being made.

**`macOS keeps Razor from the local network, …`** (from `razor doctor`). Somebody pressed Don't Allow when that Mac asked `Allow “razor” to find devices on local networks?`, or the question is still waiting on its screen. macOS then drops much of what Razor sends, also after an update. On that Mac, press Allow on every such question; the newest answer counts. If none is there, open System Settings, Privacy & Security, Local Network, and turn on every `razor` listed. If a switch does not stay on, macOS 27.2 or newer can forget the answer: select that `razor`, click the minus button, and press Allow when macOS asks again.

**`<name> is paired one-way: it reaches this server, and this server does not reach it; only a helper's report goes there, read by its parent's server.`** The server you named joined this one with `razor devices join --one-way`, so nothing here can list, start, mail or notify anything on it; `razor doctor` there lists it as `Pair <name> is one-way: …`. That is the pairing working as chosen ([More machines](machines.md#pair-one-way)). A helper refused this way when mailing its parent puts the words in its report instead. To let this server reach the other, pair the two again without `--one-way`, from the other server's own terminal.

**`Home relay: … (refused this server; …)`** (from `razor doctor`). The relay turned this server away, usually because the password in its address under `[network] relays` is wrong or missing ([Running your own relay](relay.md)). `not reached` instead means the relay did not answer: check its address and that this machine can open a WebSocket to it. `Home relays: … (not yet answered since start)` means no relay has answered since this server started; if it lasts more than a few seconds, treat it as `not reached`.

## Voice, notifications and the browser

**`there is no ElevenLabs key; run razor keys to add one`** Reading aloud and agents' spoken notes need `ELEVENLABS_API_KEY`. Run `razor keys` (Enter keeps the keys you already saved).

**`the speech program failed; check speech in the settings`**. Razor's own speech program needs Python with a working SSL module, and the server's `PATH` may select a version-manager Python whose OpenSSL library was removed. Find a working interpreter with `/path/to/python3 -c 'import ssl'`, then set these absolute paths at the top level of `~/.razor/config.toml`, before any `[section]`:

```toml
speech = ["/path/to/python3", "/absolute/path/to/scripts/speech.py"]
```

For an installed copy, the script is `~/.local/share/razor/current/scripts/speech.py`; expand `~` to your home directory in the setting. The setting is live, so try ▶ again after saving it.

**`the speech service refused the key; check what the key is allowed to do`**. Your ElevenLabs key is wrong, or is restricted and lacks a permission speech uses. In ElevenLabs' API key settings, give it Text to Speech and Voices (read), or make it unrestricted; no restart is needed.

**`Over SSH, audio would play on <machine>, not your machine; pair Razor on yours.`** The terminal app plays audio on its own machine, which over SSH is the remote one, so nothing plays; recording over SSH is refused for the same reason. Install Razor on the machine you sit at and [connect its terminal to the other server](machines.md#start-sessions-on-a-paired-server); audio then uses your own speakers and microphone ([Replies read aloud](browser-voice-search.md#replies-read-aloud)).

**No desktop notifications.** On macOS, allow notifications for Script Editor in System Settings, under Notifications. On Linux, the starter pack (the default settings Razor ships) uses `notify-send`; on a machine with no desktop there is nowhere to show them, so send them to your phone with ntfy ([Configuration](configuration.md#notifications)).

**`Browser: missing or unresponsive. Reinstall agent-browser, then run agent-browser install.`** from `razor doctor`. The agent-browser program beside Razor, `~/.local/share/razor/current/agent-browser`, is missing or does not run. When it is missing, Razor uses the `agent-browser` on your `PATH`, so `npm install --global agent-browser`, then `agent-browser install` to download its Chrome, brings it back ([Browser, voice and search](browser-voice-search.md#the-browser)).

**`Desktop: cua-driver is not running, …`**, or on Linux **`Desktop: agents cannot use your screen. …`**, from `razor doctor`. Agents operate desktop apps through Cua Driver's background program, which the server runs only on a Mac where Razor has Accessibility, or on Linux when the server was started with a display (`DISPLAY` set); on a headless server this line is expected, and agents there open desktops of their own, which doctor's next line is about. On a Mac, let doctor request the permissions, turn Razor on in System Settings, then run `razor restart`. If Razor still shows as on but doctor says the permissions are missing after restart, remove the old Razor entry in both panes, add `~/.local/share/razor/Razor.app`, turn it on in both, and restart. If doctor says a signed launcher is unavailable, install a published Razor release and run `razor install`. If it stopped on its own, `~/.razor/server.log` holds its last words and the line `Desktop control is off: …`; fix what they name, then run `razor restart` ([Browser, voice and search](browser-voice-search.md#desktop-apps)).

**The browser will not start (Linux).** Chrome lacks system libraries. Run `~/.local/share/razor/current/agent-browser install --with-deps`, which uses `sudo`. `~/.local/share/razor/current/agent-browser doctor --offline` says what else is wrong, with a test launch.

## Updating

### From 0.18.1 or earlier to 2.0

On the computer running Razor, read [To update](../CHANGELOG.md#to-update). If someone else runs it, you don't move its history; update your app when they tell you to.

```sh
razor update
razor rehearse
razor restart
```

Keep the old server running until `razor restart` stops it for the switch. If one installation serves several homes, run `razor update` once, then run the rehearsal and restart with the usual `RAZOR_HOME` for each home.

You can skip the rehearsal, but it checks for settings and files 2.0 can't read and estimates how much room the move needs without restarting the server. It uses a temporary folder outside the Razor home, normally in `~/.cache/razor`. If that is on a different drive, give `razor rehearse` a folder on the drive that holds your Razor home. Keep the estimate plus 1 GiB free. Use `razor rehearse --names` to find a chat or file holding it up. If the rehearsal reports a mismatch in working or waiting chats, try it again when they're quiet; `razor restart` makes its own check.

**`Razor 2.0 did not start: … You are still on Razor 0.18.1.`** If the check fails while it reads, your old server keeps running. If 2.0 itself fails to start, Razor tries to start the old server again with its old records. A home with many chats gets up to five minutes to start; if that isn't enough, try again when the machine is quieter. `razor doctor` and the terminal report the failure. Fix what it names, then retry. If 2.0 would leave behind an active or waiting chat, or start a chat that wasn't running, `razor restart` names it and leaves the old server running. Check the affected chats before using `razor restart --force` to move anyway.

**An agent says that a command's exit status is unknown right after the move.** The first restart into 2.0 has to end the old server, which was the only program that could learn how its commands ended. The commands go on and Razor gives their output to the agent once, but can't recover the exit code. Check the output and what the command did before running it again. A program in an open terminal ends at this first restart; let work whose result matters finish first.

**Old sessions are missing right after the move.** The newest are read in first and the rest follow while you work. `razor history` says how far that is, and what could not be read.

**The app still shows your server offline after the update finishes.** Quit and reopen the app once.

**Going back to the version before 2.0.** Use `razor back`; don't reinstall or start the older version yourself. If you set `release_rollout` or `reports.to`, run `razor config unset release_rollout` or `razor config unset reports` first; an empty `[reports]` is refused too. If the old version refuses another 2.0-only setting, the command reports it without stopping 2.0; save a copy of your settings and remove the named setting before retrying. If no suitable 0.18 build is installed, Razor downloads 0.18.1. It shows what comes with you and how many boards the old version may not open, then asks before restarting. Non-private 2.0 chat activity comes along as text in `~/Razor 2.0 chats`. Most working chats come to rest. Private chats, standalone boards and unsent drafts stay in 2.0; messages a model refused aren't exported. The public 0.18.1 doesn't show standalone boards, and a chat or channel canvas with new content may not open there either. Run `razor restart` to move forward and open them again.

**`Server: running. It is still Razor 0.18.1, until you run razor restart.`** from `razor doctor`. The update is installed and the older server works on. Run `razor restart` when you want to move.

**`This home has not been moved to Razor 2.0.`** 2.0 found an older Razor's home and nobody asked for the move. Run `razor restart`.

### Other updates

Run `razor update`, then `razor restart` to use the downloaded version. Background updates leave the running server on its existing version. The terminal's restart notice appears once per launch; closing and reopening the terminal does not restart the server. Old bundles stay available while a process runs from them.

**The new release isn't ready on this server yet.** Starting with the updates that Razor 2.0 takes, servers become eligible for an ordinary release over seven days. Run `razor update` if you want the latest release now, or [choose to get automatic updates early or late](configuration.md#the-server). Check the machine's clock if a rollout never reaches it.

**`Razor needs your action: … Run razor update to install the latest release, then razor restart.`** in the terminal's status pane, from `razor doctor` or in a notification. The newest release asks you to do something, such as pairing again, so background updates did not download it and your server stays on its version. Run `razor update`, then `razor restart`, and do what the sentence asks.

**`Razor V was not selected, because the installer could not confirm it reads every home that runs from this install; …`** Before it selects a version, the installer runs its `razor config get model`, which reads the settings and `keys.toml`, for the homes of loaded user services that start `~/.local/share/razor/current/razor` (systemd on Linux, launchd files on macOS), `~/.razor`, and any absolute folders listed in `RAZOR_HOMES`, separated by `:`. A missing home is skipped; a home that exists but cannot be entered is refused. If the new version rejects a setting, fix the named file and run `razor update` again. Until then the selected version stays.

A line that starts `Cannot tell the Razor home of` names a service with a quoted, relative or repeated `RAZOR_HOME`, or with an `EnvironmentFile`. The file can override even an inline `RAZOR_HOME`, so the installer refuses the service either way. Give it one absolute `RAZOR_HOME` without spaces in `Environment=` and remove its use of `EnvironmentFile`; if the file set the home, check that home by hand before moving it into `Environment=`.

Not checked: user services that are not loaded, a home a launchd file names with XML escapes, or a home whose parent folder cannot be entered, which reads as absent. On Linux, if the user services cannot be listed, the installer warns and checks only `~/.razor` and `RAZOR_HOMES`.

**`Razor's newest release is not signed with a key this Razor knows, so it was not installed, and this version keeps running. …`** Every release is signed by the people who make Razor, and Razor installs no other. Either somebody changed the release or a mistake was made in publishing it. Your Razor works on and looks again every day; the notice goes away with the next good release. If it stays for days, ask the people you have Razor from, and not on the page the release came from.

If an update fails, the installer reports the cause and keeps the selected version. Check your connection and run `razor update` again. Background failures go to the [server log](#restarting-the-server). To stop future automatic checks, run `razor config set release_updates false`; an update already running finishes.

**`This is a source installation`.** Builds run from a checkout, and bundles installed with `scripts/install.sh`, update from that checkout. They never download releases automatically. To switch to a published release, run the install command in the [Quickstart](quickstart.md).
