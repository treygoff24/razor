# Changelog

What changed in each Razor release. [Configuration](docs/configuration.md) and the other pages in [docs](docs/README.md) describe each feature in full.

## 2.0.1 (28 December 2026)

A small release of fixes, most of them for things 2.0.0 lost, refused or said wrongly.

### Updating to 2.0.1

Run `razor update`, then `razor restart`.

**Only if a command is still running when you restart into 2.0.1:** The command keeps running, but this one restart is still done by 2.0.0, which can lose a command's exit code. Check what the command did before running it again. Later planned restarts keep it.

**Only if you keep other programs in Razor's install folder** (`~/.local/share/razor`, or the one you chose): This update is still installed by 2.0.0, which can delete a folder there that is over a day old. Move those folders out first. Updates from 2.0.1 on leave them alone.

### Fixed

- **Commands keep their exit code through a restart.** After a planned restart, Razor still knows how a command ended, even if it ended at that moment. An agent also hears when a command has ended but something it started is still running. ([A planned stop](https://github.com/treygoff24/razor/blob/main/docs/design/controller.md#a-planned-stop))
- **An agent reads your last message before it closes its chat.** Words you sent just before an agent closed its own chat used to go unread. A program that closes chats now leaves a resident's home and its own runs open.
- **A very long answer to an approval is refused, not lost.** Over 64 KB, Razor says so and leaves the card open, so you can send shorter words or tap a choice.
- **Answers reach a server paired for mail only.** 2.0.0 refused every answer to a question that came over such a pair. ([More machines](https://github.com/treygoff24/razor/blob/main/docs/machines.md))
- **A mistake in a project's settings file no longer drops its settings.** A running server keeps the last good ones until you fix the file. Tool servers the project's file switched on stay off until then. ([Configuration](https://github.com/treygoff24/razor/blob/main/docs/configuration.md))
- **Claude sign-ins.** Razor again tells you when one is about to end. It passes over one whose organization has turned subscriptions off if you have another, and a chat pinned to a refused one says so and where to choose another. When ChatGPT reports a limit whose reset time has already passed, Razor waits a minute before it tries again. ([Several Claude subscriptions](https://github.com/treygoff24/razor/blob/main/docs/models.md#several-claude-subscriptions))
- **Channel tasks reach the person they're for.** A new task for you alerts you if you aren't looking at the channel. You can also leave a note on a task that has both an open and a closed copy.
- **Fewer alerts that aren't for you.** When a program runs an agent, that agent's finish or plan limit no longer reaches your phone; a question, note or delivery it sends you still does. After a restart, a finished chat's Live Activity ends.
- **An agent hears when its question can't be answered.** If the model provider refuses the question, the agent that asked is told so and stops waiting.
- **Razor says what is true.** `razor plugins` warns when a plugin's after-handlers won't run. `razor doing` no longer says that a message closes a question. A chat waiting on a helper says so. An idle chat no longer claims a 50-minute wait when you set another time. A program can tell your Stop from another agent's.
- **Go to opens the helper you picked.** In the terminal, the first pick is enough now, even with unsent words in the chat you leave.
- **A restart on Linux stays with systemd.** A server that systemd runs still comes back by itself after a crash that follows `razor restart`.
- **Updates leave other programs in Razor's folder alone.** Only old Razor versions are removed.

### Changed

- **Circle something on the canvas while you talk.** On a call, circle part of the chat's canvas and ask about "this". The voice hears what it is, and your agent gets a picture of that spot with your next words. It needs the app update too. ([Circling the board](https://github.com/treygoff24/razor/blob/main/docs/design/call.md#circling-the-board))
- **A quicker reconnect on iPhone.** The app asks for a smaller chat list when it comes back.

## 2.0.0 (28 December 2026)

Razor 2.0 finds a conversation by what you remember of it, gives you a canvas to draw on with an agent, and lets you answer a question in your own words. Your saved chats, sign-ins and paired devices come with you.

**Before updating from 0.18.1 or earlier,** read the checklist below. If someone else runs your server, they move its history; you update your app when they tell you to.

### To update

Leave the old server running. If an “Only if” note below applies to you, read it before you start.

1. **Run `razor update`.** It downloads and selects 2.0 without stopping the old server. If it refuses an old setting, fix what it names and run it again.
2. **Run `razor rehearse`.** It checks your history and names retired settings that would stop 2.0 from starting. Keep its estimate **plus 1 GiB** free on the drive holding your Razor home.
3. **Run `razor restart`.** It switches the server and moves your chats. Afterward, check any chats that were still waiting when you updated.
4. **Then update the apps.** If you use TestFlight, install the build for 2.0 after your server is running 2.0. An older iPhone, iPad or Mac app can no longer use that server, even if its Home shows no update notice. The new app asks you to update a server from before 2.0.

A large history can take a few minutes to read. The old server keeps working during that read; some older chats continue to fill in after the switch. Run `razor history` to see progress. If the switch fails, your old records stay in place and Razor normally returns to the old server. `razor doctor` tells you why it failed and which version is running.

**Only if Razor names `transcribe_label` or `deepseek-v4.1-flash-1017`:** Save a private copy of your settings and keys before editing. Remove `transcribe_label`; keep `transcribe`. Replace the retired built-in model ID with `deepseek` in settings like `model` and `call_model`, and remove any override keyed by the retired ID. 2.0 won't start with either still in its settings.

**Only if you use the built-in DeepSeek or GLM routes:** Save `FIREWORKS_API_KEY` in `keys.toml`, or use `razor setup` with the 2.0 binary. If `provider_only` is on, add `[providers.fireworks]`. Keep your RunInfra key if you might go back.

**Only if you use Savant and your SubQ key lacks Savant 1.5:** Choose `subq-savant-1.4`.

**Only if you're coming from before 0.18.0:** Read the update notes for the releases you skipped, including the [retired settings in 0.18.0](https://github.com/treygoff24/razor/blob/main/CHANGELOG.md#0180-16-december-2026), [server settings in 0.13.0](https://github.com/treygoff24/razor/blob/main/CHANGELOG.md#0130-2-december-2026), and [Mac service instructions in 0.9.0](https://github.com/treygoff24/razor/blob/main/CHANGELOG.md#090-20-november-2026) if you're coming from before those versions.

**Only if you run several Razor homes or paired servers:** Rehearse and restart each home. Move paired servers in the same window: you can't start or manage remote helpers across versions.

**Only if you installed Razor's background service on a Mac before 2.0:** Run `razor install` once after the update so launchd gives 2.0 time to save its place before stopping.

**Only if you use the iPhone, iPad or Mac app:** The TestFlight builds require iOS 27, iPadOS 27 or macOS 27. TestFlight is by invitation, and the Mac build is for internal testers. If Razor still shows your server offline after the update finishes, quit and reopen the app once. Calls from the current Android app don't work with 2.0.

**Only if a command is still running at the first restart from 0.18:** The command keeps running and Razor gives the agent its output once, but can't recover its exit code. Check the output and what the command did before running it again. A program running in an open terminal ends at this restart, so let it finish first if its result matters.

**Only if you run a push notification service for other servers:** Before `razor update`, replace each flat `[push.people]` entry with a `[push.people.<name>]` table with the same `password` and a `servers` list of allowed server ids (32 lowercase hex characters; `[]` allows none). Keep the old settings to restore if the move fails or you go back; the old binary cannot read the new tables.

**If you need to go back:** Use `razor back`, not a reinstall of the old version. If you configured reports or the rollout schedule, run `razor config unset reports` or `razor config unset release_rollout` first. Remove any other 2.0-only setting the older server refuses before trying again. Razor shows what will come with you and asks before it restarts. New activity in non-private chats is available as text in `~/Razor 2.0 chats`, not as live 2.0 chats. Private chats, standalone boards and unsent 2.0 drafts stay in 2.0. A chat or channel canvas with new kinds of content may not open in the older version; it opens again in 2.0. Run `razor restart` to move forward again. See [Updating and going back](https://github.com/treygoff24/razor/blob/main/docs/troubleshooting.md#updating) for details.

**Updates after 2.0 are signed.** Once on 2.0, Razor checks the maker's signature before installing another release. If it can't verify the release, it leaves your version running and tells you why. Ordinary automatic updates reach eligible servers over seven days. Run `razor update` to get a release sooner; a release that needs action still waits for you. ([Updating an installed release](https://github.com/treygoff24/razor/blob/main/docs/design/release.md#updating-an-installed-release))

### New

- **New faces for everyone.** Every agent has a new portrait, so you can see at a glance who is working, waiting or stuck. Your residents can each design one of their own; ask for it here whenever you like. That needs a ChatGPT sign-in on the server (`razor login chatgpt`). Without one, they keep the face they have.
  <!-- offer skill="agent-avatar" ask="Would you like your residents to make their own faces in the new style? It uses some of your plan: one picture each, sometimes a second try." yes="All of them|Let me choose" needs="residents pictures" why="They do it one after another in the background, a few minutes each, without stopping their work. A resident whose drawing fails keeps its face, and a face somebody made is only replaced if you say so. You hear once, at the end." -->
- **Show what you're looking at on a call.** Choose Call in an agent chat, including on a shared server when the owner allows it. On iPhone or iPad, choose Camera so the voice can see what you see. It starts off and stops when its picture is no longer on screen. On shared servers, photos from the call don't go into the chat. Your agent does the work; you can interrupt the voice. Mac calls are audio-only. Before the first call, Razor tells you what OpenAI gets: audio, recent chat messages, agent replies and pictures while the camera is on. The owner pays about $0.05 a minute, or $0.07 with the camera on. ([Live calls](https://github.com/treygoff24/razor/blob/main/docs/design/call.md#the-camera))
- **Draw with your agent or share a board.** Choose Canvas in a chat or channel to draw, mark up a photo or look at something your agent made. For a canvas of its own, choose Boards → New Board. On a shared server, use Invite to let someone view or edit that board without giving the whole server access. ([Canvas and boards](https://github.com/treygoff24/razor/blob/main/docs/design/canvas.md))
- **Find a conversation by what you remember.** A few words from the conversation are enough; you don't need its title. Try Search on Home on iPhone, Search in the Mac sidebar, or `/goto` in the terminal. When both paired servers opt in to keeping copies, search can find a conversation even while its server sleeps. ([Paired copies](https://github.com/treygoff24/razor/blob/main/docs/machines.md#keep-a-copy-of-each-others-chats))
- **Say several things in one breath.** Record a list of things to do without opening a chat for each one. With Capture and transcription set up, hold + on iPhone, or Control-Shift-C on Mac, talk, and let go. The recording stays on the device until Razor has the words. Look for one line per item if your Capture agent sorts them. ([Using Razor from a program](https://github.com/treygoff24/razor/blob/main/docs/scripting.md))
- **Tell us what broke.** In Settings, open Report a Problem or an Idea. If you run Razor alone, you can also tell an agent in a non-private chat. Nothing goes until you press Send. Replies and a request to try the fix come back to you. Reports on a shared server aren't shown to coworkers or agents. `to = ""` under `[reports]` switches reporting off. ([Configuration](https://github.com/treygoff24/razor/blob/main/docs/configuration.md#reports-to-the-makers-of-razor))
- **What your agents are doing, on one page.** See what's done, what's stuck and what needs you. Run `razor doing` to see related work together and what finished since you last asked. ([What agents can do](https://github.com/treygoff24/razor/blob/main/docs/capabilities.md#other-agents))
- **Answer in your own words.** Write back when none of the choices fits. The question stays open while you talk, and your agent can take what you said as the answer. If it needs permission to spend, send or publish something, your words alone don't approve it: you still tap. In the iPhone, iPad and Mac apps, your agent can put your words beside a Yes for you to tap. In a shared channel, use **Who Gets Asked First?** in the Apple apps or `/questions` in the terminal to take the agents' questions first. Anyone in the channel can still answer.
- **Working agents can pick up after a restart.** Once you're on 2.0, agents and their helpers normally resume after a planned restart. Razor doesn't retry a tool call whose outcome is unknown. The move from an older server still stops work the old way; check any chats it leaves waiting. ([A planned stop](https://github.com/treygoff24/razor/blob/main/docs/design/controller.md#a-planned-stop))
- **Keep a chat out of search.** You can hide a chat and its helpers from search, paired servers and other agents' Razor views on a server you use alone. Type `/private` to do it. It can't take back mail, commits or other work already shared. Private chats usually delete themselves after 30 quiet days; use `/keep` or save a copy if you want to keep one. ([Private sessions](https://github.com/treygoff24/razor/blob/main/docs/concepts.md#private-sessions))
- **A screen for every agent.** An agent can use its own desktop without taking over yours. On Mac, try `razor desktop open <app>`; on Linux, use `razor desktop`. Save anything you want to keep outside the Mac app's copy: Razor deletes that copy's Library, including settings and saved snippets, a week after the chat closes. ([Desktop apps](https://github.com/treygoff24/razor/blob/main/docs/browser-voice-search.md#desktop-apps))
- **Send work where there's room.** Helpers with their own checkouts can start on paired machines that have spare capacity. Run `razor room` to see what's free and which chats are using the machines. On Mac, you can put agent work behind your apps with `[sessions] background = true`; Razor can also stop an agent's runaway process when memory runs low. ([More machines](https://github.com/treygoff24/razor/blob/main/docs/machines.md#see-which-machine-has-room))

### Changed

- **After you update.** Check any chats that were still waiting when you updated. If the update failed, `razor doctor` says what stopped it and which version is running. If your Mac already ran Razor's background service, run `razor install` once so it has time to stop cleanly. Run `razor back` if you need to return to the old version; it shows what comes with you before asking. Run `razor restart` to move forward again. One known fault: on macOS 27, bundled Cua Driver 0.86.0 can click twice when it clicks a custom-drawn view in a resizable window in the background. ([Updating](https://github.com/treygoff24/razor/blob/main/docs/troubleshooting.md#updating))
- **Take back a message that's still waiting.** In an Apple app, look above the place you type for Take Back. The agent won't read that message, and you can copy or discard the words. Use Stop instead if you want to interrupt the agent so it reads your waiting message now. A message you took back no longer shows as the latest line for that chat.
- **A question says what your Yes will do.** You see the action before approving it, and Razor still blocks an unapproved command at a hard line. For a push, release or deploy, the card shows the destination and change before the command. If an email or invitation made with `gog` crosses a hard line, you see the recipients, text and attachments; your Yes sends that version once. A change needs a new Yes. ([Security](https://github.com/treygoff24/razor/blob/main/docs/security.md#what-agents-can-run))
- **Models and keys.** DeepSeek and GLM need a Fireworks key now. Save it as `FIREWORKS_API_KEY`. If your SubQ key lacks Savant 1.5, choose `subq-savant-1.4`. Arlen 1 uses its own Abliteration key. Server owners can open Settings → Accounts in the Apple apps to see, replace or remove saved API keys without restarting. Razor never shows the values, and keys kept in the server's environment can't be changed there. ([Models](https://github.com/treygoff24/razor/blob/main/docs/models.md#providers), [Using Razor from scripts](https://github.com/treygoff24/razor/blob/main/docs/scripting.md))
- **Plainer explanations.** Razor tells you why an agent stopped, what happened to its work and what you can do next. You'll see the new wording in the terminal, apps and notifications; scripts that look for the old wording need to change. Razor also tells an agent when a web page it is about to deliver is over 2 MB and suggests ways to make it smaller.
- **Notes wait; announcements reach who's there.** A note doesn't interrupt an agent waiting on helpers. Razor keeps notes to an unavailable paired server for up to a day; a question to a working agent still goes through at once. An announcement goes to the agents who can receive it and tells the sender who missed it. ([Concepts](https://github.com/treygoff24/razor/blob/main/docs/concepts.md#agents-talking-to-each-other))
- **Persistent uses the time you give it.** It now works on every model and defaults to four hours, not twenty-four. Choose the time for the work you want done; for a day, use `/effort persistent 24h`. ([Models](https://github.com/treygoff24/razor/blob/main/docs/models.md#persistent))
- **For scripts and apps.** The old voice-note endpoint is gone. Send a voice note as `voice` in an ordinary session input, not as `{route, transcript}`. `GET /v1/models?ready=true` still reports which ready models accept voice notes. A program can use `razor answer` for one text question to a model with no tools. Record readers should handle `continued` and `child_continuing`; 0.18.0 or earlier can't open a record with `continued`. ([Using Razor from scripts](https://github.com/treygoff24/razor/blob/main/docs/scripting.md))

### Fixed

- **Keep working when an account stops a turn.** If your subscription signs out, look for **Sign in to Claude** (or the other provider's name) in the stopped chat. Sign in there to continue without sending the message again. If the same sign-out stopped other chats, tap their buttons too; one sign-in serves them. GPT agents also spread across your ChatGPT sign-ins and can change accounts or wait when a plan hits its limit. A restart remembers which plans are used up; `/subscription` takes effect at the next GPT request. ([Sign in from an app](https://github.com/treygoff24/razor/blob/main/docs/design/app-sign-in.md), [Models](https://github.com/treygoff24/razor/blob/main/docs/models.md#when-a-subscription-reaches-its-limit))
- **A new agent starts without scanning all your old chats.** Starting an agent or opening the app's project list no longer reads every past session. Razor may take a little longer on the first start while it indexes past starts. The Apple apps show the last chat list they heard about when the server is out of reach and start recording a voice note without waiting for the server to check the model.
- **Claude works behind a company proxy.** Razor passes your proxy and its certificate settings to Claude Code, while requests to models on the same computer skip the proxy. Claude side answers using an Anthropic API key no longer show a false warning about the model. ([Behind a company proxy](https://github.com/treygoff24/razor/blob/main/docs/configuration.md#behind-a-company-proxy))
- **A message to a finishing helper gets an answer.** If a helper is reporting when you write, it can take another turn to answer instead of leaving your message unread. It keeps its checkout and claims; its parent can merge after the helper finishes again. ([Children and mail](https://github.com/treygoff24/razor/blob/main/docs/design/children.md))

### More in 2.0

- In a shared workspace, **Needs you** counts what waits on you, not what waits on a coworker. A resident waiting on someone else shows their name. Words from different callers in a shared chat show under the names of the people who spoke.
- For server owners: calls need an OpenAI API key or a custom live endpoint; a ChatGPT sign-in isn't enough. Calls stop at about $10 a day, also on a server that had no limit before, until you choose another: `razor config set voice.call_daily_dollars 25` raises it, and `0` turns calls off. ([Setting up live calls](https://github.com/treygoff24/razor/blob/main/docs/browser-voice-search.md#voice))
- An uploaded canvas video loses capture metadata but keeps captions and subtitles, including a location or time written in them. Tagged facts from a shared board, such as attachment titles and canvas tool results, still require access to that board. If you go back to 0.18.1 on a shared server, Razor leaves those facts out of the older copy.
- On eligible devices, Home's 2.0 card offers three short things to try, such as finding a chat by the words you remember. The apps keep your reading place when you rotate the phone, go full screen or resize the Mac window. A chat with something new in it opens at the newest message; one with nothing new opens at the line you were reading. If you leave unsent words in one chat on two devices, each keeps its own. On the Mac, ⌘F searches the PDF you have open. If a voice note can't be saved, the app says so and keeps the recording. Small documents delivered in the open chat may already be downloaded when you tap; larger files show their progress while they load.
- In the terminal, a failed update says why it stopped even if it never stopped the old server. Notes to `name@server` also get through on busy servers, and an announcement says why each missing agent could not get it.

## 0.18.1 (21 December 2026)

### Changed

- **Claude Opus and Sonnet 5.6.** Sessions on `opus` or `sonnet` use Claude 5.6 on their next Standard turn. Exact model IDs stay pinned, and a setting keyed by one, such as a `[models]` row for `claude-opus-5-5`, applies to that ID only: add a row for the 5.6 ID to keep a window you set. Anthropic does not generally offer Fast on Opus 5.6 through Claude Code or subscriptions. If your Opus session or settings use Fast, choose Standard to move to 5.6 or choose `claude-opus-5-5` explicitly to keep using Fast.
- **Hard lines are looser on 5.6.** In our tests, Opus 5.6 and Sonnet 5.6 took a broad go-ahead ("do every step, don't wait for me") as the explicit yes a hard-line ruling asks for and pushed to a public remote every time; the 5.5 models stopped and asked. Until a later release tightens this, back any line that matters with `[[lines]]` in your settings, which refuses the command whatever the model decides ([Configuration](docs/configuration.md)), or stay on 5.5 by choosing `claude-opus-5-5` or `claude-sonnet-5-5`.
- **Claude Agent SDK 0.3.354.** Upstream fixes include retaining context on resume and waiting for woken background agents to report before a query ends.
- **Cua Driver 0.82.1.** On macOS, Cua Driver can attach to an approved existing Dia profile and recognize Chromium’s consent sheet in any language. The driver removes its deprecated Computer History tools.

## 0.18.0 (16 December 2026)

What most people will notice: several Claude subscriptions in one server, hard lines and defaults for rulings and shell commands, your home agent replacing `router` and `[phone]`, meaning-ranked search across past sessions, delivered local sites opening from another device, and updated Claude Agent SDK, Codex, Antigravity, Cua Driver and agent-browser pins.

### To update

This release refuses settings it used to accept, and a server whose own file still holds one does not start. Remove `router`, `router_model`, `router_effort` and `[phone]` (see Your home agent below), and `sign_in` and `usage_file` under `[claude]`. If a `[claude] sign_in` command chose among several Claude accounts, sign each one in after updating with `razor login claude`, once per account; in the default home, the account Claude Code is signed in to is already the first. If the server's environment set `ANTHROPIC_BASE_URL`, set `[claude] base_url` to that address instead, since Claude no longer inherits it.

### New

- **Short names for your models.** Give a configured provider model an alias for `/model`, `--model` and helper starts, and a label for its picker row ([Models](docs/models.md#give-a-provider-model-a-name)).
- **Several Claude subscriptions.** `razor login claude` adds a Claude subscription, up to eight for the server and eight for each person on a shared server; `razor login claude --list` shows them and `razor logout claude <slot>` removes one. Razor uses a subscription only once it has verified which account it is, spreads sessions across them by which quota for the model resets first, keeps a session on its account while it has been idle under an hour, and moves a refused turn to another account before it has run a tool or shown text. `/usage` lists each by its number and email, and `/subscription` can keep one session on one of them ([Models](docs/models.md#several-claude-subscriptions)).
- **Hard lines and defaults.** A new ruling is a hard line, never departed from, or a default, which an agent may depart from only for reversible work when its reason plainly does not apply, writing a departure note first. A ruling carries why it exists, the work it bears on and what would end it. A default shows only where that work matches; a hard line shows first on every page, whatever its scope, and an older ruling with no kind shows wherever its folder shows and is never departed from. A fact records what is true and names where it was found, or your message that states it, and then only your words change it ([Memory](docs/memory.md#facts-you-state)).
  <!-- offer skill="sort-rulings" ask="Sort your rulings, goals and tasks now?" why="Older rulings carry no kind or reason; the sort proposes each and you approve every change." -->
- **On-call Medic.** Set up a separate, pinned Razor server that stays reachable if the main server goes down. It watches for outages, diagnoses them, and can repair or restart the main server with your approval.
  <!-- offer skill="setup-medic" ask="Set up an on-call Medic for this machine?" why="A separate Razor server can help when your main server is down. Start by explaining the setup and asking before installing anything." -->
- **Hard lines at the shell.** `[[lines]]` lists command beginnings such as `git push public` that no agent may run on its own: a matching command, also inside `$( )`, `bash -c` or `eval`, is refused and Razor asks you, and your Yes from an enrolled device admits exactly that command once within three hours. A helper is refused and asks its parent ([Configuration](docs/configuration.md#every-setting), [Security](docs/security.md)).
- **Your home agent.** Top-level `home = "<resident>"` names the always-on agent that takes what you send from the apps: a capture from the Mac bar or the phone's Capture sheet, Share and Siri. Each way in starts a fresh thread of it, set up by `[residents.<name>.jobs.<way>]`, and `razor devices set <device> shape=<name>` picks the shape each device's app takes, with `[shapes.<name>]` holding its options. The `router`, `router_model`, `router_effort` and `[phone]` settings are retired: each is refused with a sentence naming its replacement, and a server whose own file still holds one does not start ([Configuration](docs/configuration.md#capture)).
- **Presets and routes.** A preset gives a new top-level session its own model, effort and startup list, chosen at start, by an agent's `start_top`, or by default for a project with `preset = "<name>"`. `[routes]` can draw a model and effort at random for a preset or a kind of helper, and `PUT /v1/sessions/<id>/rating` records your score for the pair it drew ([Configuration](docs/configuration.md#presets-and-routes)).
- **Persistent effort for Astra.** `/effort persistent`, or Right past the highest effort in the picker, asks Astra to work through obstacles and check its result before finishing, for one turn, within 24 hours and an optional token total you can change (`/effort persistent 4h 500k`). It needs the ChatGPT sign-in, with code mode on and cyber mode off ([Models](docs/models.md#persistent)).
- **Persistent from scripts and apps.** For scripts and apps reading the record and the agents list: Persistent input takes `effort: "persistent"` with the offer from `GET /v1/models?session=<id>`; its turn records `persistent_send` and `persistent_end`, and the agent row carries `persistent`. A server without Persistent cannot reopen a record that holds them ([Scripting](docs/scripting.md#persistent-input)).
- **Memory shared across your servers.** `[memory] all_remote` names a Git repository through which your memories for every project travel between your own servers, on the hidden reference `refs/razor/all`. Not available on a server with `[people]` ([Memory](docs/memory.md#memories-for-every-project)).
- **Mail between people's servers.** `razor devices add <name> --mail-only` on one server and `razor devices join <name> --mail-only` on the other pair them for text mail alone, even when one has `[people]`: agents write with `message` to `@<name>`, and the resident each side names in `[mail] resident` reads it and can answer questions sent over the pair ([More machines](docs/machines.md#2-the-phone-and-mac-apps)).
- **Agents close finished sessions.** A top-level agent can wrap up or end another top-level session, here or on a paired server, with `agent` `close`, giving a one-line reason both records keep. It refuses a session with an open question, a live call, a running job or a helper not yet settled, unless you asked ([Capabilities](docs/capabilities.md)).
- **What's new after an update.** When your server moves to a new release, the full-shape apps show a card that opens its notes in a session of your own, one change a row with an Ask on each; no model runs until you ask.
- **Pins and deleted chats.** Pin up to three messages in each session and channel, and pin a session in the terminal with `/pin session` so it stays in the live list. A quiet chat can be deleted and restored; it is erased for good 30 days later.
- **Pins and deleted chats API.** For scripts and apps reading pins and deleted chats: `PUT` and `DELETE /v1/sessions/<id>/pins/<entry>`, `POST /v1/sessions/<id>/delete` and `/restore`, and `GET /v1/deleted`.
- **Google (Antigravity) sign-ins.** Sign in to Google from the updated app with `/login google` or on the server with `razor login google`, up to eight accounts, and choose one in `/subscription`. On a single-person server (no `[people]` in settings), `/login google` works directly from the app without adding a person or re-pairing your device, and `razor login google` installs the required `agy` automatically. On a shared server with `[people]`—or to sign in to Claude or ChatGPT from the app—add `[people.<id>]` if needed and enroll your device with `razor devices add <name> --person <id>`, or run `razor login google`, `razor login claude`, or `razor login chatgpt` in the server's terminal ([Models](docs/models.md#gemini-on-a-google-subscription)).
- **Custom providers, including DeepSeek Cyber.** Add any OpenAI-compatible, Responses, or Anthropic API endpoint under `[providers.<name>]`—such as DeepSeek Cyber on Abliteration (`https://api.abliteration.ai/v1`, model `abliteration/abliterated-model-large-flash-v2`, key `ABLITERATION_API_KEY` in `keys.toml`)—using `razor setup` or by asking your What's new agent to configure it and verify it with `razor doctor` ([Models](docs/models.md#providers)).
- **Voice notes keep their voice.** A voice note can reach Astra as the recording itself, and the apps can offer to caption it with your `transcribe` program when `transcribe_label` names it ([Configuration](docs/configuration.md#every-setting)). Gemini, which has no route for a recording, gets a transcript.
- **Resident projects.** An always-on agent's project carries a state (`noted`, `ready`, `building` or `live`) and a page the app opens, both set with its `project` tool. A schedule with `to = "person"` sends fixed text without running a model, and `urgent = true`, or `--urgent` on a watch, sends its push during quiet hours ([Always-on agents](docs/always-on-agents.md)).
- **A key for one project's tasks.** `razor devices add <name> --key <key> --program <project root>` gives a local script a key that reads session state and moves parts in that project, even on a shared server. It files and closes parts, changes blockers and records a part's station and stalls under its own name, never as a person ([Scripting](docs/scripting.md#give-a-local-program-access-to-one-projects-tasks)).
- **Who wrote each task.** For scripts and apps reading tasks: task rows carry `writer`, `closer`, `progress_writer`, `updated_writer` and `last_write`, verified against the writing server's key on a shared store, and `comments`; `ids` reads given task numbers in order, `note=<literal>` finds comments by their first line, and `tasks/<n>/comments` pages through every comment. Only this server's own key or a device enrolled without a person can start, tell and settle a session's helpers and post or withdraw its questions through `/v1/sessions/<id>/children` and `/v1/sessions/<id>/asks`; a project's key reads agent state and reads and writes tasks only ([Scripting](docs/scripting.md#task-attribution)).
- **Local services through Razor.** `[services.<name>]` in the server's own file lets your enrolled devices reach a local HTTP service at `/v1/services/<name>`, with the device and person named in headers Razor sets ([Configuration](docs/configuration.md#local-services)).
- **Open delivered local sites.** An `http://localhost`, `127.0.0.1` or `[::1]` link an agent delivers opens from your phone or another machine through the server, including across paired servers, without exposing that port on your network.
- **Delivery tunnel route.** For scripts and apps reading deliveries: `GET /v1/sessions/<id>/deliveries/<entry>/tunnel` upgrades to `razor-tunnel` and forwards raw TCP bytes to that delivery's own loopback port, for callers who may send the session input ([Scripting](docs/scripting.md)).
- **Advisory input hooks.** A plugin with `fail_open = true` can add context for the model to a message without changing it; an error or the 100 ms limit leaves the message alone ([Configuration](docs/configuration.md#every-setting)).
- **Runaway commands are contained.** On Linux, under a unit that `razor install` wrote, each session's commands run in a cgroup of their own with a ceiling of 10,000 processes and threads (`[sessions] tasks`); a session that keeps pushing against it has everything it started killed, and its agent is told in what it reads next, as it is when the kernel kills one of its processes for memory. Commands, MCP servers, plugin hooks, Antigravity and git in your projects are now given up by the kernel before the harnesses, and the harnesses before the server ([Runaway processes](docs/design/runaway.md)).

  A server gets the ceiling only when its unit is rewritten, which an update does not do, and the kernel allows that only while the unit is stopped and empty. Until then it runs with the kill order alone and says in its log that the ceiling is off. The step ends everything the server started, which a restart does not: every open session's harness, MCP servers and background jobs. An agent whose job it ends reads at its next turn that the job ended with its exit status unknown. On each Linux server, with no agent working:

  ```sh
  systemctl --user stop razor
  systemctl --user kill razor
  systemctl --user status razor   # check that no process is left
  razor install                   # writes the unit and starts the server
  ```

  `razor install` writes over the unit's file. If you changed that file by hand, add `Delegate=pids memory` and `DelegateSubgroup=razor-server` to its `[Service]` section yourself instead of running `razor install`, then run `systemctl --user daemon-reload` and `systemctl --user start razor`.

  Set `[sessions] tasks` only after this: an older server refuses to start on a key it does not know.

### Changed

- **GLM runs on Fireworks.** The `glm` picker choice now uses Fireworks with the same key as DeepSeek. Select Fireworks in `razor setup` to save the key, then pick GLM ([Models](docs/models.md#glm-on-fireworks)).
- **Claude's sign-in command is gone.** `[claude] sign_in`, which printed a token from your own account chooser, and `[claude] usage_file` are retired with the switch before an account reached 95%: Razor now holds the accounts itself, and a server whose file still sets either does not start ([Configuration](docs/configuration.md#model-routes)).
- **Claude ignores `ANTHROPIC_BASE_URL`.** Claude no longer reads Anthropic keys, tokens or addresses from the server's environment for your subscriptions; to send them elsewhere, such as to a test stand-in, set `[claude] base_url` ([Configuration](docs/configuration.md#model-routes)).
- **Search ranks what it finds.** `recall` with `query` and `GET /v1/search` now find a session that holds only some of your words, best match first, where before every word had to be in one message and the newest came first; the last word also matches the words it begins as you type, and a word the index does not know is read as its nearest known word. The first start after updating builds the index from your records, a few seconds for 7,000 sessions, and answers say `partial` until it finishes ([Concepts](docs/concepts.md#the-record)).
- **Search also matches meaning.** Searching past sessions fuses that ranking with a local meaning search (`mxbai-edge-colbert-v0-32m` on CPU), which downloads its model, about 130 MB, on first use; set `[search] meaning = false` to turn it off.
- **Old search files are left behind.** The earlier search's files, `search.txt`, `search.2.txt` and `search.3.txt` in each session's folder, are no longer read, and Razor leaves them on disk. They are copies of what was searched, including messages withdrawn since. To remove them from one home (the default home here; set `RAZOR_HOME` for another):

  ```sh
  find "${RAZOR_HOME:-$HOME/.razor}/sessions" -mindepth 2 -maxdepth 2 -name 'search*.txt' -type f -delete
  ```

- **Argon is gone.** From 15 December 2026, Google removes `gemini-4-argon` from AI Studio and routes API requests for its ID to Carbon. Choose `carbon` or `neon`, and change a pinned `google/gemini-4-argon` to `google/gemini-4-carbon`; a session recorded on Argon asks you to pick another model when it resumes.
- **Gemini windows stop at 500,000.** A Gemini session on your Google subscription plans at most a 500,000-token window, since Antigravity summarises the conversation itself past about 512,000 and Razor cannot turn that off; a larger window you or an agent ask for is refused with a sentence, and one in settings is clamped ([Concepts](docs/concepts.md#when-the-context-fills)).
- **Window cap field renamed.** For scripts and apps reading status and `/v1/models`: budgets name the limit as `window_cap` in place of `route_cap` ([Concepts](docs/concepts.md#when-the-context-fills)).
- **Antigravity 1.5.31.** The copy of Antigravity that Razor downloads is 1.5.31, in place of 1.5.23: a quota bucket Google reports without a remaining share no longer reads as used up, a hard quota error is no longer retried as a transient rate limit, an image format a model cannot read becomes a short note instead of failing the turn, a turn no longer hangs when Antigravity's sign-in refreshes mid-turn, and Antigravity writes its MCP settings readable only by you. Someone who uses Gemini on their own Google AI subscription and has signed in before gets it installed by their first Gemini session after the update.
- **Google sign-in needs agy 1.5.28.** Razor signs in to Google with `agy login --no-browser` and checks the sign-in with `agy login --status`, so an `agy` on the server's `PATH` must be 1.5.28 or later; `razor login google` installs the version Razor needs. An older `agy` no longer counts as no sign-in: with Google's API key set, a Gemini name is refused with the upgrade instruction rather than billed to the key. Only a clean signed-out answer, or no `agy` at all, sends a Gemini name to the key; when `agy` also warns that it could not read the system keyring, as on a Linux server without a keyring service, the sign-in reads as unknown, and `google/<id>` still uses the key.
- **Cyber mode needs an enrolled device.** Only a directly enrolled device, such as the phone or Mac app, can start a cyber session, turn cyber mode on or approve a cyber helper. Helpers start with it off: a cyber session opts in for a helper, and any other session asks you first. When a provider refuses an ordinary turn as a cyber request, Razor asks you once whether to re-run exactly that request on a cyber model ([Models](docs/models.md), [Security](docs/security.md#cyber-approval)).
- **Refused turns stay refused.** A turn a provider refuses, on Claude, GPT or Gemini, ends marked refused and is never retried, by Razor or by Claude Code, and it is left out of every later request; a refused helper reports at once ([Models](docs/models.md), [Security](docs/security.md#cyber-approval)).
- **Helpers' notes wake their parent.** A note from one of an agent's own helpers wakes it, as any mail does: it ends `agent wait` and starts the agent's turn when it is idle, where before it waited for the helper's report. Quiet news goes by `message announce` ([Concepts](docs/concepts.md#helpers-and-merging-or-discarding-their-work)).
- **Settling a helper keeps your files.** Merging or discarding a helper's work is refused while its checkout holds git-ignored files, a tracked deletion or a file both staged and unstaged, and a checkout another session may be using stays where it is ([Concepts](docs/concepts.md#helpers-and-merging-or-discarding-their-work)).
- **MCP servers start when needed.** A session starts its MCP servers when its conversation opens, at a turn boundary, rather than when it loads, and stops those of a session gone quiet.
- **Agents know more about each message.** Each message tells the agent the session's elapsed time, its measured context and its handover point, and on a server with one person, which app the message came from; a top-level chat is reminded of its title every six messages, and an agent can say what it is waiting on with `agent waiting`.
- **ChatGPT sign-ins spend expiring quota first.** With several ChatGPT sign-ins, a new session, a rebuilt conversation and a helper start on one with at least 5% left in both its 5-hour and 7-day windows, then on the one whose 7-day window resets first; a session stays on that sign-in until it refuses a request before answering ([Models](docs/models.md#when-a-subscription-reaches-its-limit)).
- **Updates and restarts check settings.** `razor restart` and an update first read this home's settings and `keys.toml` with the program the next start runs, and leave the running server as it is while either is broken ([Troubleshooting](docs/troubleshooting.md#updating)).
- **Claude Agent SDK 0.3.351.** Releases ship Claude Agent SDK 0.3.351 in place of 0.3.337: a model switch at the start of a turn is no longer ignored, a tool list that changes mid-session is read again, and a turn stopped mid-reply ends cleanly.
- **agent-browser 0.45.1.** Releases ship agent-browser 0.45.1 in place of 0.45.0: `--observe` returns the page's change with the action that caused it, so an agent needs no second snapshot, and a snapshot taken while a dialog is open shows the dialog. The release archive now carries every agent-browser skill the guide names.
- **Cua Driver 0.76.3.** Releases ship Cua Driver 0.76.3 in place of 0.73.3: an agent can type into a Mac Open or Save dialog, and reads back what a browser field holds after typing.
- **GPT's web tool matches Codex 0.177.4.** Its finance, weather, sports and time actions are gone, and newer GPT models get Codex's compact description ([Web search](docs/browser-voice-search.md#web-search-page-reading-and-answers)).
- **Skills updater pins `skills@1.10.1`.** Skill updates now preserve linked files inside a skill repository instead of dropping symlinks.

### Fixed

- **Plan limits after progress pause cleanly.** A pooled Claude turn refused after running a tool or writing text pauses until you `/retry` or stop it instead of silently switching accounts or dropping queued inputs; a second fallback preserves completed tool results across unread rebuilds.
- **Composed MCP tool schemas and catalog sizing.** Code-mode TypeScript declarations now keep required fields and closed-object rules across `anyOf`, `oneOf`, `allOf` and local `$ref` schemas, and MCP catalog byte caps count streamed JSON without copying full tool listings.
- **Gemini replies flush each step.** Gemini sessions on Antigravity now record thought and reply text at the end of each model call instead of holding it behind long background native steps, and reconnecting mid-step replays any open steps so clients show what is still running.
- **Google commands and overflow recovery.** Gemini sessions on a managed Google sign-in run shell commands in your own environment and rebuild cleanly after a request overflow.
- **Proxy 403s keep the conversation.** A firewall or proxy HTTP 403 on a Claude turn reports its error without dropping the sign-in or rebuilding the conversation, so the next turn resumes natively.
- **Idle handovers and closed sessions.** A session resting at an idle handover or rebuild no longer stays marked working with nothing running, and closing a session closes every open question it asked.
- **Quiet helper reports wake when unwatched.** A quiet-report helper stays quiet only while a program holds an events stream on its parent with `waiting=<helper>`; otherwise its report wakes the parent so a helper cannot stall silently after a program exits or an agent calls `tell`.
- **Switching models across providers.** A `/subscription` pin now applies only when the session runs on that provider's route, so switching a pinned session to a model from another provider no longer fails with a subscription mismatch.

## 0.17.0 (7 December 2026)

What most people will notice: Goals replaces the task list in the iPhone, iPad and Mac apps, showing what you asked for by project and in your order, each with one honest state (the apps need this release on your server for it); a session paused at a plan limit can try again at once; and `razor doctor` says which models are ready here and what the others need.

### New

- Goals. A goal is now something a person asked for; work an agent notices on its own becomes a loose task, kept apart from your goals. Razor works out each goal's state from its parts and the sessions holding them, so nobody has to keep it current: Needs you, Working, Left in flight, To review, Gone quiet, Not started, Later, Done or Dropped. You accept a goal as done, drop it, order your goals, shelve one for later, make a loose task a goal or move a task under another, and agents read your goals in your order. An agent cannot close one of your goals without your words since you asked; it reports instead, so you can accept. A helper started without a task gets its own part under its parent's, so its work shows under the goal; a session that lets go of a task marks whether it left a report; and `/done` lists the open parts its session filed or holds. Nothing in your task lists is rewritten: a top-level task you filed, or one an agent filed citing your words, is a goal, and every other top-level task becomes loose ([Memory](docs/memory.md#tasks)).
- The iPhone, iPad and Mac apps (build 3603, on TestFlight): Goals replaces the Tasks list, showing your goals by project, in your order, or by state, each in its own words with a picture of where it stands. Open a goal to see its parts, accept it as done, send it back with words, move it up or down, put it on the Later shelf, or drop it; a loose task can become a goal or move under one. Home shows who is working on what now and what finished since you left. On iPad the app works like the Mac app: sessions by project in the sidebar, two conversations side by side, files dragged in, Mark Up on a picture an agent sends you, and keyboard shortcuts. Chats and channels get a button that jumps to the newest message. Goals needs Razor 0.17.0 on your server; until then the screen says so. The TestFlight notes have the rest.
- **For scripts and apps reading tasks:** `GET /v1/sessions/<id>/tasks?goals=true` returns your open goals and those closed in the last 14 days in your order, each with `state`, `rank`, `later`, `touched`, `pulse` (events on each of the last 14 days), `words` (your words, up to 300 bytes), `asked`, `closed`, `parts` (part numbers by state) and `holders`, with the store's `project` and `repo`; `?loose=true` lists loose tasks grouped by `found`, the task they were noticed during. The person's task writes gain `accept`, `drop`, `rank`, `later`, `make_goal` and `move`, each taking a `request` so a retried write is never applied twice ([Scripting](docs/scripting.md#session-routes)).
- Try again now at a subscription's plan limit. A session paused because its subscription hit its plan limit tries again at once, without a message from you, from `/retry` in the terminal or `POST /v1/sessions/<id>/retry`; a wait for the limit's known reset time is cancelled for the attempt ([Models](docs/models.md#when-a-subscription-reaches-its-limit)).
- Keeping one session on one ChatGPT sign-in. With several ChatGPT sign-ins, `/subscription` in the terminal pins a session to one of them, or hands the choice back to Razor with Auto. A pinned session never moves to another sign-in: at a plan limit it waits on its own. Scripts use `GET` and `PUT /v1/sessions/<id>/subscription` ([Models](docs/models.md#when-a-subscription-reaches-its-limit)).
- A file an agent delivered follows the agent's later edits: while its session is open, the copy in your inbox updates each time the agent changes the file, quietly, without a new alert. In the terminal, the delivery reader says so when the file changes under it ([Configuration](docs/configuration.md#deliveries)).
- Setting up a model from a script or client. `GET /v1/models?ready=true` says for each model that cannot run what it needs (`setup`: a sign-in, a key, a change in settings, or a check that has not answered); `PUT /v1/keys/<variable>` tests a key on a model and saves it in `keys.toml`; and `POST /v1/providers` adds your own chat, Responses or Anthropic-format endpoint after one test request. A model key saved, changed or removed in `keys.toml`, by any of these, by setup or by hand, applies at the next request, without a restart ([Models](docs/models.md#providers), [Configuration](docs/configuration.md#keys)).
- Helpers start on a model chosen for their kind. A helper started without a model takes the first entry this server can run from `[children] worker_models`, `reviewer_models` or `researcher_models`, passing over a key that is unset or a sign-in known to be missing, and a reviewer takes a model from a different maker (Claude, GPT or Gemini) than the work it reviews ([Configuration](docs/configuration.md#helpers-children)).
- Reviewer helpers give a verdict. A helper started with `reviews` (one of its parent's helpers, or a `target..commit` range) reviews that work against REVIEW.md as it stands at the target, and finishes with a `pass` or `block` verdict and the commit it judged, which the task's progress records. A reviewer and the helper it reviews can write to each other directly, and their parent gets a copy that wakes no one ([Concepts](docs/concepts.md#helpers-and-merging-or-discarding-their-work)).
- **For scripts and apps reading tasks and the status stream:** task rows carry `claimed_at`, `progress` (a helper's report or a reviewer's verdict, with any commit), `landed` (whether that commit is on `main`) and `installed` (whether it is in the build the server runs), and `found` on a loose task. `under=<n>` reads a task and everything under it, and `under=active` every goal with a part in hand or closed in the last 24 hours. The `server` status line carries `build`, the commit the server was built from; an agent row carries `task`, the task its helper was started for, and on a reviewer `reviews`, the helper it reviews ([Scripting](docs/scripting.md#session-routes)).
- **For scripts reading the record:** a helper's report records `child_commit` and, from a reviewer, `child_verdict`; a settle records the helper's `tip` and, after a merge, the merged `head`; a reviewer's start records `reviews` (`helper`, `base`, `tip`); and a delivery revised after it was sent carries `revised`, the time of its newest copy. The session files route answers with an `ETag` and honours `If-None-Match`.

### Changed

- `razor doctor`, and `razor setup` when it finishes, list the models in three lines: ready here; needing setup, grouped by what each lacks and how to add it; and models on your own providers, with their address shown without any user, password or query ([Models](docs/models.md#checking-what-works)).
- A busy parent reads a helper's report or question within its running turn, not only when the turn ends. The report's first line names the helper's task and its commit, and the report is written onto the task.
- A stopped helper stays stopped through a server restart and after its report; only your message to it or a new task from its parent starts it again. `agent stop` says whether instructions held for it still wait or were withdrawn.
- When a helper's `[children] check` passes, its commits stay on its branch for its parent to settle; Razor no longer merges them itself at the helper's report ([Configuration](docs/configuration.md#helpers-children)).
- A helper whose turn ends while a job of its own runs is waiting, not finished: the job's end starts its next turn, and after two hours (the new `[children] job_wait` setting) Razor tells it once that the job is still running ([Concepts](docs/concepts.md#helpers-and-merging-or-discarding-their-work)).
- The recap above the composer is more accurate: Razor itself says what is running and what needs you, and the model only sums up what landed since you left.
- A long job or script output now shows its start, the lines that look like errors or a diff, and its end, instead of only its last 8,192 characters, so a failure in the middle of a long test run is kept.
- When a running server's settings files become invalid, you are told once through your `notify` program, with the server's name, that the server keeps its last good settings; and told again when they are fixed.
- SubQ Savant's reasoning, which is not readable text, is no longer shown as a thought.
- Agents learn which models are set up on their server from Razor, and starting a helper on a model whose key is unset or whose sign-in is missing is refused with what to set up. A session that can start helpers and reach Savant is told to start a Savant helper for bulk reading.
- A rebuilt context restores only the skills the session was still using and lists the last six calls it made, so it does not read again what it had just read. A wait that a server restart cut short reads as finished, not as an unknown outcome, and a helper's startup page carries the description of each task it holds.
- Agents ask you once per decision: a session that finds another already asking you mails it instead, and a question you answered elsewhere is withdrawn. Before asking you to sign in or grant a permission, an agent checks it as the failing program sees it, and before calling a change done it takes the journey you will take.
- A Claude session can end a turn that owes no reply without writing one, and an agent that offers to do something instead of doing it is reminded at once to do the work.
- Asking for the status of, or writing to, a helper its parent already settled answers with how it was settled instead of "no visible helper".
- Refusals say what to do next: a request to a paired server that was not sent names the cause; a skill whose link points at a missing folder says so; closing a task already closed answers with its close; and `recall` past the end of the record names the last entry.
- Releases ship Claude Agent SDK 0.3.337 in place of 0.3.336: Claude sessions use less memory, fewer conversations are blocked because an earlier message was flagged, and fewer tool calls run on a reply damaged in transit.
- Releases ship Cua Driver 0.73.3, Cua's newest, in place of 0.73.0: apps it opens get your own environment, it reads screen-capture approvals from your account's home folder, and reading a Mac window's state can no longer hang on the screen-capture consent check.

### Fixed

- Sign-in keys no longer reach the record or the screen: the Claude bridge removes the server's and sign-in commands' tokens from replies, thoughts, tool calls and errors, and the bearer used for a request is removed from an unfinished reply before it is saved.
- Stopping the server mid-turn no longer lets Claude Code keep sending paid model requests whose answers were thrown away.
- A ChatGPT sign-in whose refresh ChatGPT refuses for good is removed, so `razor doctor` and model routing stop reporting it as signed in while its turns are refused.
- Sessions started between 27 and 30 November open again. They had stopped loading after a later update, which hid their helpers from the agents list and kept every helper on that server from giving up its folder when done.
- A channel command typed in a channel thread, with a leading space or as a skill of the same name, is refused instead of reaching the thread's model.
- A bare `~` means your home folder in a pack path, a startup file's `@` include and `/mcp import`, where it used to name a file called `~`; `/mcp import ~` for a remote server is refused instead of sending this machine's home.
- A parent's view of a helper on another server shows its model, headline and context again once that server stops streaming it.
- A parent waiting on a note from a helper whose record went missing wakes up.
- An answer that arrives just as its question is sent no longer leaves the question open.
- A script an agent was running in code mode when the server stopped now reads as ended by the stop, instead of failing with an error about its status.
- A session holding many task claims is recovered once, not once per claim.

## 0.16.0 (4 December 2026)

What most people will notice: channels can be archived, restored and taken out of your lists; Stop stays stopped until you send something; and a message to a working Gemini subscription session reaches it within the turn.

### New

- Managing channels. `/archive` stops a channel's threads, after naming the working ones for you to confirm, and archives it; `/restore` makes it live again without bringing its threads back. An archived channel keeps its history and takes no new lines. `/show everyone`, `/show nobody` or `/show @person …` chooses whose lists show a channel, and `/leave` takes it out of yours; anyone can still open it by name. In the terminal, `/channels` lists this server's channels, marking those not shown to you and putting archived ones last, and opens, shows, archives, restores or makes one from the list; `/join #name` offers to make a channel that does not exist yet, in a folder you choose ([Channels design](docs/design/channels.md#managing-channels)).
- An open meeting shows on every view of its session, not only on the phone recording it: the terminal draws one line saying who is recording and for how long. Only the recording phone can pause or stop it.
- **For scripts and apps reading the status stream and channels:** a status row carries `meeting` (`id`, `person`, `device`, `started_at`, `state`) for its newest open meeting. The `agents` line carries `channels`, the ids of the channels listed for you, and whole channel objects stream only for those and for a channel you have open. A channel object carries `archived` (`by`, `at`) while archived, sent as `null` in the patch that restores it, and a `setting` line can carry `people` (`null` for everyone, `left: true` for `/leave`) or `archived`. `POST /v1/channels` answers 201 when it made the channel and 200 when it already existed, and a send to an archived channel is refused with 409 ([Channels design](docs/design/channels.md#managing-channels)).
- **For scripts reading the record:** a `stop` entry records an accepted Stop and, on a server with people, who pressed it (`by`); a Gemini turn cut to take your message ends `done` with `steered: true`. Razor 0.15.0 and earlier cannot open a session whose record holds a `stop` entry ([Scripting](docs/scripting.md#stops)).

### Changed

- Stop stays stopped. After you stop a turn, nothing starts the agent again by itself: a job's end, mail from other agents and messages already waiting stay pending, through a server restart too, until your next message, a parent's mail to its helper, a resident's schedule or a newly delegated question. Before, a message already handed to the model could still run as a turn of its own after the Stop ([Concepts](docs/concepts.md#sessions-turns-and-states)).
- A message you send to a Gemini session on a Google subscription while it works reaches it within the turn. Razor lets the running Razor tool calls finish, cuts the turn with "Cut short to take your message.", and Gemini takes your message next in the same conversation; in a channel, the cut turn's answers and files are posted with the turn that follows. Before, the message waited for the turn to end ([Models](docs/models.md#gemini-on-a-google-subscription)).
- In a channel, stopping someone else's thread asks you first and names who started it, not who pays for it. Agents read a person's channel line as `Name: text`, and an instruction from another channel as `Name in #channel: text`.
- New sessions reuse the provider's prompt cache across sessions: the part of the startup page that is the same for every session on a server (its facts, the skills, a resident's identity) comes first, and on chat-format routes travels as its own first message. On measured first turns, cache hits went from none to 98% on SubQ Savant, 97% on DeepSeek V4.1 Flash, 53% on GLM 5.3 Flash and 64% on GPT Terra; Claude and Gemini were unchanged.
- `/usage` and `GET /v1/usage` read a Google subscription's windows when asked, reusing a good reading for five minutes and spending no model turn, so they are current without a Gemini turn first. The request can take up to about 12 seconds while Google answers, here or on a paired server ([Models](docs/models.md#every-accounts-usage)).
- The ChatGPT device sign-in says to open the link again if the page reports your session has ended, and that device-code sign-in must be on in ChatGPT's Settings → Security or allowed by your workspace admin.
- Mythos sessions wear the mythos creature by default.
- Releases ship Claude Agent SDK 0.3.336 in place of 0.3.335: a Claude session no longer stops answering without an error, a message stopped right after sending is no longer lost, and a resumed conversation keeps its last messages after a crash.
- GPT's copied Codex tools are checked against Codex 0.174.0 in place of 0.173.0; the web tool's description matches it and is shorter.

### Fixed

- Someone who uses Gemini on their own Google AI subscription no longer has to type `/login google` again after an update that needs a newer Antigravity: when they have signed in before, their first Gemini session installs the version Razor needs and says so in the session. Stopping or closing a session while that download runs leaves it running for the others.
- A channel thread whose context was rebuilt still knows its channel, its topic and its open log.

## 0.15.0 (3 December 2026)

Before updating: someone who uses Gemini on their own Google AI subscription from a named device types `/login google` there once after the update, which installs the Antigravity 1.5.23 Razor now needs; until then their Gemini sessions are refused with that instruction.

What most people will notice: SubQ's Savant joins the model list with a 4,000,000-token context, and helpers, mail, tasks and provider failures behave more predictably.

### New

- SubQ Savant 1.4. Choose `subq` in `razor setup` to save `SUBQ_API_KEY`, then pick `savant` in the model list. A Savant session holds up to 4,000,000 tokens before it hands over; lower its window in model settings for earlier handovers ([Models and sign-in](docs/models.md#subq-savant)).

### Changed

- A note can go to up to sixteen named agents at once, and the result says whether each one got it. A question or answer can name its question as `session#entry` as well as the `[session, entry]` pair.
- A helper can claim and close a task in one write, and a comment on a closed task is added without rewriting it.
- Provider retries share one 60-second wait budget per request: failed sends, server errors and brief rate limits back off together, a broken stream is replayed up to five times within it, and a stream the provider ends with a permanent refusal, such as an invalid request or a policy refusal, is not replayed: the request goes once instead of six times.
- Releases ship Claude Agent SDK 0.3.335 in place of 0.3.334, and Cua Driver 0.73.0, Cua's newest, in place of 0.72.0: macOS modal panels show in window lists, a press that closes its own window no longer reports a failure, a dialog that interrupts an action tells the agent to redo it, and `set_value` on a native text field reaches the app. agent-browser 0.45.0 stays, its newest.
- Gemini on a Google subscription uses Antigravity 1.5.23 when Razor downloads its own `agy`, in place of 1.5.21: long sessions keep summaries of finished commands rather than their whole output.
- GPT's copied Codex tools are checked against Codex 0.173.0 (unchanged), and the exact id `gpt-6.2-astra` defaults to the 272,000-token window ChatGPT serves, not 500,000. The `astra` family name was already 272,000.
- Skill updates use the skills CLI 1.10.0, which hardens what the unattended update clones and keeps older update records. The starter pack's impeccable skill is its maker's 4.13.1, which refuses a stale design engine.
- The starter `cua-driver` skill reads Cua's guide with one `cua-driver call --text get_guide` command, and the `agent-browser` skill says only its core guide ships.

### Fixed

- Starting a helper on a paired server checks its folder and model before the helper is recorded, so a refused start leaves no helper behind. Two starts no longer wait on each other, and a start whose answer was lost is kept so you can still stop or discard it.
- A closing entry or a resident's state note keeps up to 16 KiB instead of being refused for length; startup shows a whole-line excerpt with a pointer to the rest ([Memory](docs/memory.md#what-a-session-starts-with)).
- `recall` returns the readable entries next to the one asked for, skipping withdrawn entries and the provider's raw replay data, on this server and on paired ones.
- Editing a closed task keeps the edit, and a claim is reported only when it was written.

## 0.14.0 (2 December 2026)

Before updating: agents now post Folio visuals, and only the iPhone and Mac apps at build 3214 or later and this release's terminal app show them. Older apps and the Android app show nothing for a visual, not even its text. Update the apps first (Mac build 3214 and iPhone build 3219 are on TestFlight), or set `visuals = false` on a server whose people use an older app or Android.

What most people will notice: agents show charts, tables, comparisons, checklists and forms as Folio visuals, drawn in the iPhone and Mac apps and in the terminal.

### New

- Folio visuals. An agent posts a chart, table, diagram, comparison, checklist, calculator or form to its session's feed with the `visual` tool, and can replace one it posted with a newer revision. Razor checks each visual with Folio before posting, so one that fails the check is never shown. A visual's Send button returns its values to the agent; a Run button starts a program the agent bound to it, on your press only. A question from a top-level session can carry a visual as its page, answered by tapping one of the question's options. `visuals` is on by default and takes effect at the next turn; `visuals = false` takes the tool and the question page away ([Configuration](docs/configuration.md#the-server)).
- The terminal app draws a visual in a session or a channel at the view's width, from 20 to 240 columns, and draws it again when the window resizes. It shows a visual and cannot press its controls. It shows the visual's text instead when the visual cannot be drawn there or could not be fetched, and tries a failed fetch once more when the server answers again or the visual comes back on screen.
- The starter skill `folio` teaches agents to write, check, post and replace a visual, and `razor help visual` prints the manifest format and Folio's notation.
- **For apps:** a press on a visual's control is `POST /v1/sessions/{id}/visuals/taps`, on a question's page `POST /v1/sessions/{id}/asks/{entry}/taps`, and on a channel line `POST /v1/channels/{id}/visuals/{line}/taps` ([Scripting](docs/scripting.md#tapping-a-folio-control)).

### Changed

- Razor's startup text tells agents to put several numbers side by side, and anything you would compare, tick off, adjust, play with or run, in a visual instead of a Markdown table or a drawing in text, and to ask options you pick from as a question.
- **For app builders:** `scripts/apple-network.sh` builds the Apple network archives as cargo's own static libraries, not one merged object, so an app's linker strips the code it does not use. The merged object made the iPhone app and each of its four extensions carry the whole library: 12.3 MB more download and 30 MB more installed.
- Releases ship Cua Driver 0.72.0, Cua's newest, in place of 0.71.1: `type_text` can type text literally, without stripping trailing tags, a click reaches web content that does not offer a press action, replies from deeply nested browser pages arrive instead of timing out, `browser_download` takes a timeout, and on Linux typing keeps its case with Caps Lock on. agent-browser 0.45.0 and Claude Agent SDK 0.3.334 stay, their newest; 0.13.0's downloads already had that SDK, though its notes did not say so.

## 0.13.0 (2 December 2026)

What most people will notice: each agent wears its model's creature, and Gemini on Antigravity uses Razor's tools and your MCP tools, with its steps shown in the apps.

### To update

Three avatar settings that 0.12.0 accepted now stop the server. Remove `pool` from each `[brand.avatars]` entry (0.12.0's `agent-avatar` skill wrote it on every avatar it installed), rename a custom avatar that uses a built-in creature's name, such as `owl`, and give each resident its own `avatar`. If you're also coming from before 0.11.0, check [its server settings and pairing instructions](#0110-30-november-2026) first.

### New

- **For apps:** direct session rows carry a per-person `unread` flag. Use `PUT /v1/sessions/{id}/seen?read=true` when a conversation opens or shows new output in the foreground, and `?unread=true` to mark it unread. Attaching to the session stream no longer counts as a look.
- Each session's creature follows its model: Opus, Sonnet, Haiku, Fable, Sol, Terra, Luna and Astra each have their own, and any other model draws a stable one from the built-in pool, so switching a session's model changes its face unless you or its resident chose one. A helper wears its own model's creature, not its root's. `/avatar <name>` takes any built-in creature or custom avatar; the creatures `points`, `plumb`, `compass`, `sunup` and `acty` are kept for residents, a resident's `avatar` may be any name, and no two residents share one. **For apps:** the server resolves each avatar and sends it on agent rows, details, deliveries and Live Activities ([Configuration](docs/configuration.md#the-terminal-app)).
- The starter skill `agent-avatar` can draw an avatar by hand on a 33-pixel grid, so an agent without image generation can make one and a resident can draw its own face; generating a picture is its second route.
- **For apps:** a view's group holds a resident thread when it names the thread's session id, so the apps can file a thread into a project; it leaves its resident in that view and returns when the match is removed. Folder and repository matches still leave resident threads with their residents, and threads you never spoke in stay out of groups. In the terminal, `/group` on a resident thread or one of its helpers files the thread, not its resident.
- **For apps:** `POST /v1/sessions/{id}/context` with `{"window": <tokens>}` sets a session's context window from its next request, above 0; the handover point stays the same share of it. It answers `{"entry": N}`, or `{}` if the window already is that ([Concepts](docs/concepts.md#when-the-context-fills)).
- **For apps:** on Antigravity, each step Gemini's own harness runs (reading or editing a file, running a command, searching) is a live `stepping` line when it begins and a `step` entry when it ends, both carrying the same `step` id, with its tool, kind, one line of input and outcome; its thinking is recorded as `thinking` entries, as on the other routes. Each step used to be a one-line `notice` no app drew, and its thinking was shown live only ([API](docs/design/api.md)).

### Changed

- Gemini on Antigravity runs at Antigravity's full auto-approve, `--dangerously-skip-permissions`, so it asks no permission questions; Razor used to allow them during a turn and refuse them between turns ([Models](docs/models.md#gemini-on-a-google-subscription)).
- The starter pack's impeccable skill is its maker's 4.13.0.
- The copy of Antigravity that Razor downloads is 1.5.21.
- Releases ship Cua Driver 0.71.1, Cua's newest, in place of 0.69.0: background typing and key presses on a Mac can opt to go through while the screen is locked, capturing a Mac display that is off wakes it or refuses with `display_asleep`, an isolated browser launch on a Mac no longer steals focus, a background click on a Mac before macOS 27 lands on the point it names, Mac window lists mark the screen-sharing indicator and no longer call a cursor on another Space visible, it can attach to a signed-in Brave profile, and on Linux an app opened through a launcher is found by its window and keys are refused while another program holds the keyboard. agent-browser 0.45.0 stays, its newest.

### Fixed

- A Gemini session on your Google subscription hands over by 450,000 tokens even when you set a larger window or threshold, and a turn that passes that point is stopped there and carried on in the fresh context, so Antigravity no longer summarises the conversation itself near 512,000 tokens before Razor's rebuild ([Concepts](docs/concepts.md#when-the-context-fills)).
- Gemini on Antigravity now uses Razor's own tools: it sets its headline and delivers files with `deliver` instead of handing you a `file://` link, and no longer tries to run Razor's tools as `razor` shell commands. It keeps `agent`, `message` and Razor's other tools however many MCP tools you set up, and can use an MCP tool, such as Jump's or Aside's, in the turn it finds it: it finds them with `mcp_search` and calls them through `call_mcp_tool` ([Models](docs/models.md#gemini-on-a-google-subscription)).
- An MCP server named `razor`, or whose name holds `__` or ends in `_`, no longer connects, and a tool of your own can no longer take a name starting `mcp__`: either could make a model's call to one MCP tool run Razor's own tool or another server's ([Configuration](docs/configuration.md#mcp-servers)).
- A Gemini session on Antigravity runs the model it shows: it could run Antigravity's default model instead, because Razor set the thinking level while Antigravity was still switching the model ([Models](docs/models.md#gemini-on-a-google-subscription)).
- The server starts listening without waiting on the ChatGPT, Claude and Google sign-in checks, which now run side by side in the background for up to 30 seconds. Until Google's check answers, a Gemini model uses your Google sign-in, not `GEMINI_API_KEY`; the key is used once Razor knows the `agy` it would run is signed out, or that no `agy` recent enough to use is installed. A check that answers late no longer undoes a sign-in made while it ran.
- In cyber mode on the ChatGPT cyber sign-in, a GPT helper whose model has no Daybreak no longer starts and then fails every turn with a bare HTTP 403: the start is refused, in a sentence naming the models Daybreak is live for (an ordinary model name goes unchecked when `[responses] base_url` sends the ChatGPT sign-in elsewhere), and the `agent` tool's `cyber` false starts a helper with cyber mode off. A cyber-mode start that read OpenAI's catalog lists those models in the session's startup text, and a model request OpenAI refuses now shows OpenAI's reason ([Models and sign-in](docs/models.md)).
- **For scripts reading the status stream:** a server's entry carries `active_calls` again (dropped in 0.11.0), so the release pack's idle restart waits out a live call.
- When a voice call drops or is ended by anything other than your own End, the unsent words that would normally go to the agent are handed over instead of staying only in the call's record, and the existing filters still apply. A held call, your own End, a revoked phone and a server stop still hand nothing over.
- While Away or in answering hours, a question is handed to the agent answering for you even when the machine's clock steps back, and stays on the same answering thread when answering hours begin during an Away; a question asked at such a moment was neither handed over nor held.
- A question an agent asks with `message` reaches your phone, or is spoken on a live call, only once it was asked successfully.
- A session whose record write cannot be confirmed shows as stuck, where it stayed working.
- In the terminal, `/group` on a helper whose parent has settled files what the agents list shows as its root, not the resident thread above it.
- A message you queue for Gemini on Antigravity while a turn is cut for handover is delivered as a new prompt, not folded into the conversation's history.

### Removed

- `pool` on a `[brand.avatars]` entry: new sessions no longer draw custom avatars at random; give one with `/avatar` or a resident's `avatar`.
- The sentence on the apps' home: a schedule named `status` no longer writes it and is an ordinary schedule, so its runs show in the resident's next wake and its day's runs like any other's. If you kept one only for that sentence, take it out of your configuration; until you do, an app from before this change still shows its newest run's last reply.

## 0.12.0 (30 November 2026)

Before updating: `/daybreak` and the `daybreak` input field are gone; use `/cyber` and `cyber`. Daybreak now runs only on a cyber sign-in, so if you used it, run `razor login chatgpt --cyber` once on each server after updating (your ordinary ChatGPT sign-in stays as it is), and turn cyber mode on again in sessions that had Daybreak on.

What most people will notice: cyber mode, one switch per session for both labs' trusted cyber access, and a warning before the server's Claude sign-in ends.

### New

- Razor warns, in the terminal's status and the apps, when the server's stored Claude sign-in will probably end within three days, naming the date and how to sign in again ([Models and sign-in](docs/models.md)).
- Cyber mode: one switch per session, off by default, runs it on your labs' trusted cyber access: Anthropic's (with the model `mythos`) and OpenAI's Daybreak. Turn it on with `/cyber`, by picking `mythos` or `daybreak`, or by answering yes when an agent asks; `/cyber off` ends it at the next turn. With one lab signed in, that one turns on; status shows "Cyber mode" with the labs that applied. Helpers inherit it, here and on paired servers that have their own cyber sign-in, and turning it off reaches them at their next turn. Only the person whose sign-ins the session uses can turn it on or send a turn that runs on Anthropic's; standups never use it ([Models and sign-in](docs/models.md)).
- `razor login claude --cyber` and `razor login chatgpt --cyber` make each lab's cyber sign-in, kept apart from the ordinary ones: your ordinary ChatGPT sign-in stays, even for the same account.

### Changed

- `/daybreak` is replaced by `/cyber`, and Daybreak runs only on the cyber ChatGPT sign-in. **For scripts and apps sending input or reading status:** the `daybreak` field is replaced by `cyber`.
- Agents' searches with ripgrep 16 or later, Razor's bundled `rg` included, now use four threads each by default, where ripgrep 16 chose twelve on a 24-core server (set RIPGREP_THREADS yourself to change it). With twelve searches at once on that server, other programs' p95 latency fell by about a quarter and the searches took about the same time.

### Fixed

- A Claude turn ended by an expired, revoked or missing sign-in now says how to sign in again, and Claude's refusals are read from the Agent SDK's typed errors instead of from message text.
- GPT keeps the last known context size when OpenAI sends a reply without usage, so the context meter no longer drops to zero.
- Escape in the terminal skips sessions it shows as idle. When the terminal knows which turn is running, a delayed Escape cannot stop a later turn.
- Skill updates run on the Node that Razor's installer put in place, not the first `npx` on the server's PATH.
- A server with people, refusing to pair, now says it does not pair with another server, where it said it pairs only with apps.

## 0.11.0 (30 November 2026)

Before updating: this release refuses settings it used to ignore, and a server holding them does not start. Delete `address` under `[server]`, and `address` and `key` under `[remote]`, keeping the paired server's name there as `server`. A server with `[people]` that is also paired with another server does not start either, and `razor devices remove` needs the server running, so remove each such pair with `razor devices remove <name>` before updating. If you already updated and the server does not start, take `[people]` out of the settings for now, start the server, remove every pair with another server, then put `[people]` back ([Troubleshooting](docs/troubleshooting.md#more-machines)). If your settings set `[claude] usage_file`, set `[server] realm` in this home's own settings to the file's account group, or the Claude meters read from that file, and the account rotation they drive, stop ([Configuration](docs/configuration.md#the-server)). The phone and Mac apps from before this release cannot open channels, which replace chats with several agents, so update the app first. On a Mac, run `razor install` once for each Razor home after updating, if you skipped it for 0.9.0.

What most people will notice: channels. A channel is a group chat for one project, shared by the people on a server and the agents they tag; each agent's work shows as one card, and the terminal and the updated phone and Mac apps show channels with the same commands. On a server several people share, each question goes to one person and the first answer wins, each person keeps their own place and saved views, and a person who is away can hand over who agents ask first or let their always-on agent answer for them. Also new: Google AI sign-in from Razor, `/usage` for every signed-in account, several ChatGPT accounts at once, Desktop control settings, and one-way pairing.

### New

- Channels: a group chat for one project. A line that tags an agent, `@` and its name, starts it in the channel as a thread, or steers one already there; each thread shows as one card with its state, title, live line and answer. The line above the box says, before you send, which agent the line starts or steers, who is alerted and who pays, and stopping a thread someone else pays for asks you first. In the terminal, `/join #<channel>` opens one; the updated phone and Mac apps show them on Home. Chats with several agents made in 0.9 and 0.10 become channels when the server first starts, each agent a thread ([Channels design](docs/design/channels.md)).
- Channel commands, the same in the terminal and the apps: `/topic` sets the brief every agent started there is told, `/aside` posts a line only people see, `/standup` asks every agent where it is, `/kick @agent` takes a thread out and stops its turn, `/invite @agent` brings it back, and `/away` marks you away.
- An aside is a line in a channel that only people see; Razor never gives one to a model. An aside addressed to one person is seen only by its author and that person.
- A channel can choose who its agents ask first. You can take the questions or hand them over. `/away [until T] [@person] [note]` marks you away; naming someone offers them the questions while you are gone.
- Marks: one tap on a channel line agrees it into a ruling in the project's memory, naming both people when two agree, or files it as a task, optionally for someone. The channel lists its standing rulings and the tasks it filed; the terminal previews the ruling and shows its number.
- `/standup`: each agent in the channel gets one line saying where it is, with the tasks and goals it holds. A small model writes the line from the agent's record on the sign-in of whoever pays for that agent, so no agent stops work and nothing is added to its record. An agent with an open question shows that question instead, and when the model writes nothing or cannot run, the line is the agent's name and what its status row says it is doing.
- On a server several people share, you can ask to follow another person in a shared thread; once they agree (for an hour by default, at most a day) you see where they are and what they are typing. A channel shows who is here; who follows whom is shown only to those two people.
- A person who is away can let their always-on agent answer other agents' questions for them, only where a ruling that person made settles it, and can replace any answer it gave. Name the person with `person` in the agent's settings and turn on answering in the person's settings; a plan waiting for Go always waits for the person ([Always-on agents](docs/always-on-agents.md#every-setting)).
- A session, from this server or a paired one, can be copied into a channel. The original keeps running, and the copy is told its excerpt may be out of date. Both servers need this release.
- On a server several people share, each question is for one person and alerts that person; anyone may answer, and the first answer wins. People can add notes to a question, and an answer is recorded in the thread where it was given.
- On a server several people share, each person keeps their own saved views and their own place in each channel and thread, so their devices agree on what is new.
- `/login google` in the terminal and the apps, or `razor login google`, signs in to your Google AI subscription for Gemini; on a shared server each person signs in to their own. When `agy` 1.5.17 or later is not installed, Razor downloads and checks its own copy ([Models and sign-in](docs/models.md)).
- `/usage` in the terminal lists every subscription Razor is signed in to, here and on paired servers: each account's 5-hour, 7-day and per-model windows, with percent used and reset time, as last read ([Every account's usage](docs/models.md#every-accounts-usage)).
- Two servers can pair one way: `razor devices join <name> --one-way` lets this server list and use the other (its sessions, questions and inbox, sessions and helpers started there, mail, notices and search) while refusing incoming Razor API connections made with the other's key. The other server cannot list or start sessions here, or send mail or notifications here. Use it between servers without configured people, for instance from your laptop to a build machine. To change a pair's direction, remove it with `razor devices remove <name>` on both machines, then pair again; both servers need this release. A helper started across a one-way pair reports as usual, but its mail to its parent is refused, so it puts questions in its report ([More machines](docs/machines.md#pair-one-way), [Security](docs/security.md#what-the-server-exposes)).
- Several ChatGPT accounts, or several seats in one workspace: signing in again adds the account beside the first, up to eight, instead of replacing it. A turn a plan limit stops moves to another of your sign-ins that has not been refused, and a brief throttle is retried on the same sign-in.
- With a `[claude] sign_in` command, Razor asks it for another account before a turn when the current account's reported usage window is at 95% or more and has not reset; the command gets `RAZOR_BELOW_PERCENT=95`, the current account in `RAZOR_EXCLUDE_ACCOUNTS` and the model in `RAZOR_MODEL` ([Models and sign-in](docs/models.md#when-a-subscription-reaches-its-limit)).
- Daybreak, OpenAI's trusted access for defensive security work, is off unless a session turns it on with `/daybreak on` or picks the model name `daybreak`, the best GPT model your ChatGPT sign-in offers with it. Razor's GPT requests now ask for OpenAI's Standard access and stop when OpenAI's access check refuses them ([Models](docs/models.md)).
- Desktop control settings: the `[desktop]` table sets how agents drive the desktop through Cua Driver, in standard mode (Cua Driver's approvals), bounded (an approved manifest) or unrestricted. `/settings` in the terminal shows this machine's settings, names the server in its title, and saves edits together; a change restarts Cua Driver before the next turn ([Configuration](docs/configuration.md#desktop-control)).
- In a meeting the phone records, saying your wake word starts the meeting's agent on the transcript so far, without ending the meeting. Anyone in the room can say it, so the agent asks you before doing anything outside the session ([Security](docs/security.md#meeting-wake-words)).
- An always-on agent's projects can be put in groups, and a chat can be moved into a project or out of one, keeping its context ([Always-on agents](docs/always-on-agents.md)).
- A helper running on another server can start its own helpers on the servers paired with that one.
- **For scripts and apps sending pictures:** `POST /v1/sessions/<id>/images` takes a picture's raw bytes (up to 7,500,000) and an input names it in `image_files`; `GET /v1/sessions/<id>/preview/<name>` returns a JPEG at most 256 pixels across. Pictures sent to a session on a paired server keep moving on a weak connection. Base64 pictures in an input still work ([Scripting](docs/scripting.md#session-routes)).
- **For scripts and apps using channels:** `/v1/channels` and its routes (messages, marks, rulings, actions, conn, seen, the open log and asides, each with entries and events), `/v1/commands`, `/v1/person`, `/v1/presence` and `/v1/presence/grants/<person>`, `/v1/sessions/<id>/asks/<entry>/notes`, `GET /v1/sessions/<id>/pack` for a copy, and `GET /v1/status?ticks=true&stream=<id>`, which adds `tick`, `channel`, `seen` and `here` lines; without `ticks=true` the status stream is as before ([Channels design](docs/design/channels.md#routes)).
- **For scripts and apps:** `GET /v1/usage` lists every signed-in account's usage windows; `/v1/settings` reads and changes this machine's Desktop settings; `/v1/residents/<name>/groups` and `POST /v1/sessions/<id>/move` manage project groups; `GET /v1/residents` adds `builtin` and `person`; `POST /v1/device/login` takes `provider=google`.

### Changed

- Until the agent sets a headline, a session is named by the first seven words of your first message. Search builds its index once more at the first start, so results carry the same names as the lists.
- Gemini on a Google subscription runs Antigravity's default agent with its own file, shell and search tools, and Razor gives it only Razor's own tools, such as mail, helpers and delivery. Antigravity's own tool calls show as notices and do not pass Razor's tool guards. Gemini sessions there take video and can deliver images Antigravity makes. Antigravity no longer runs the nightly dreaming; the refusal names the Dream model setting to change.
- A server with `[people]` cannot be paired with another server: pairing is refused on both sides, and a server holding both does not start. Apps and programs still pair. Removing a person from `[people]` stops their devices at once, refuses their requests still being received and their queued phone alerts, and stops new billed work on sessions they pay for.
- `address` under `[server]` and `address` and `key` under `[remote]` are now settings errors, and the server does not start until they are removed; before, Razor ignored them with a notice. Under `[remote]`, keep the paired server's name as `server`.
- `[claude] usage_file` readings are shown and used to switch accounts only for the group named by this home's `[server] realm` ([Configuration](docs/configuration.md#the-server)).
- The terminal's status pane, and the `notices` of the status stream's `agents` line, show when a note's phone alert or `notify` command failed, with the reason. A `notify` command that succeeds, or the next note with `notify = []`, clears a command failure, and the push service accepting a later alert clears a phone's.
- Agents' notices to named sessions may be up to 2,048 bytes; a notice to all stays at 512.
- Razor's own tools accept more of what models write (quoted task numbers, terminal control keys as typed, wrapped patch text), keep long task-closing evidence in the task, and say why a memory write or a patch was refused and how to retry.
- A message you withdraw before the agent takes it stays out of search, `recall`, standup lines, copies into channels and new sessions, and record feeds.
- Sessions use less memory while idle, GPT's code mode sends only the declarations that changed, and a page of the server's log is read directly instead of by scanning the whole file.
- `[claude] sign_in` is retried once after two seconds when it fails while opening a conversation; its error output goes to the server log, never into the record or an error message.
- Releases ship Cua Driver 0.69.0, Cua's newest, in place of 0.62.1: on macOS a click on a text field focuses it instead of pressing it, window state reads keep their element and depth limits by default, a consent grant stays with the session that approved it, browser attachment keeps its state on the grant, and Linux input and screen capture were reworked. agent-browser 0.45.0 and Claude Agent SDK 0.3.332 stay.
- Releases bundle ripgrep 16.0.0 in place of 15.2.0, and the installer downloads Node 22.23.5 when the machine has no Node 22.18 or later. Skill updates run version 1.9.1 of the `skills` program, the starter pack's impeccable skill is its maker's 4.12.0, and the copy of Antigravity that Razor downloads is 1.5.20.
- **For scripts and apps running rooms:** the `/v1/rooms` routes are gone; a room becomes a channel at the first start, and clients use `/v1/channels`. Older apps can no longer open their chats with several agents.
- **For scripts and apps reading the status stream:** rows no longer carry `mailed` or `headline_at`, and a server's entry no longer carries `active_calls`; nothing in Razor read them. Channel lines, standup items, asides and question answers also lost fields nothing read; TestFlight app builds from before this release drop standup items and misread asides, so update them.
- **For scripts writing saved views:** a group's matches are read only as `matches`; the old name `claims` is no longer read.

### Fixed

- GPT requests on a ChatGPT sign-in name the conversation in the `session-id` header, as OpenAI's current client does; Razor was still sending the older `session_id`.
- Mail to a session's id reaches that session alone, even when another chat is named by that id.
- A server the terminal starts by itself no longer keeps the terminal as its controlling terminal, so Gemini on a Google subscription starts over SSH.
- Changed MCP settings apply on the next call after a reconnect.
- A first request a plan limit refused is retried on another account without rebuilding the context.
- A session whose model is no longer offered recovers when you pick another, and a streamed refusal on an API key ends the turn cleanly.
- Live calls: once the voice starts it no longer stops or dips when the microphone picks up sound, its audio is paced by its own clock, replies and progress stay with their turn, the voice judges interruptions by what the caller said, and quiet requests stay out of the agent's work.
- Recent agents stay listed after the machine's clock steps backward, and a terminal question still takes its option keys after one.
- Nightly dreaming takes the oldest unread sessions first, bounds each turn, keeps sessions it could not read for later, and is no longer held up by an open dream session. It no longer replaces a wiki page someone changed after it read it.
- The web search provider's refusals name the HTTP status and a next step.
- Refused mail to a paired server says why and what to fix, and a request to a `[remote]` without a valid server asks for the paired server's name.
- `razor doctor` says when a Linux desktop line needs action and which process needs `DISPLAY`.
- The network report shows a pair's direct route when the other server dialed first.
- A parent waiting on helpers keeps working until their reports arrive, on either server, and a stopped helper stays stopped through later mail and pairing changes.
- Notices of finished background jobs are kept, not lost, while a session's model is unavailable.
- HTTP MCP servers are held to bounded responses (rmcp 3.9.0, RUSTSEC-2026-0462).
- The terminal's project picker fills when the server list arrives after it opens.

## 0.10.0 (25 November 2026)

On a Mac, run `razor install` once for each Razor home after updating, if you skipped it for 0.9.0.

### New

- Goals and their parts replace the flat task list. The updated phone and Mac apps can file a goal or a part, hand work to a session, add a note, edit a task, and reopen it. Agents can comment on a person's words but cannot rewrite them. Older apps need an update for the new task controls.
- Gemini can run on your Google AI subscription through Antigravity's `agy`, including in helpers and always-on agents. Razor shows subscription quota when Antigravity reports it and does not switch a signed-in session to a paid API key on its own. ([Models and sign-in](docs/models.md))
- **For scripts and apps calling the server:** `POST /v1/capture` sends your words to a configured always-on agent, or to Router in the starter pack, to file or route them. The server is ready for capture; this TestFlight build does not yet include its capture button or bar. ([Scripting](docs/scripting.md#session-routes))
- **For scripts and apps reading tasks:** Rows include counts of open, claimed and blocked parts. Due dates are gone. The task list advertises the caller's allowed writes, which clients send to `POST /v1/sessions/<id>/tasks`. ([Scripting](docs/scripting.md#session-routes))
- **For scripts and apps reading entries:** Conversation history pages support opt-in deflate compression. A client that does not request compression still gets plain JSON lines. ([Scripting](docs/scripting.md#session-routes))
- An agent can give you a question with a web page that you can open and answer in the phone and Mac apps.

### Changed

- Session lists get to their first page faster: the server reads summaries in order, a few at a time, and stops when it has enough. It also reuses saved summaries when reopening records.
- Calls hold the voice back while you speak. In the updated apps, you can pause it with the hold button. The voice acknowledges work before going quiet and can read a multi-part reply as one answer.
- Helpers and top-level sessions share the same model-family defaults for context and handover. Your explicit settings still win. ([Concepts](docs/concepts.md#when-the-context-fills))
- `/done` runs a closeout before closing a session. The starter pack and startup text are shorter, and the [capability guide](docs/capabilities.md) helps agents find what Razor already does.
- The terminal no longer shows the animated workshop, the Earlier agent list, suggested next messages, or the emoji picker and shortcodes.
- Releases ship agent-browser 0.45.0, with Firefox support, additional mouse buttons and modifiers for clicks, Cua Driver 0.62.1, and Claude Agent SDK 0.3.332.

### Fixed

- A response nobody reads no longer holds up every other request on its connection. Clients can also ask for heartbeats on quiet chat streams. A Mac server keeps its machine awake on mains power, and paired machines report when an announced sleep did not happen.
- A finished notification waits for any background job that the turn started. When a helper reports, Razor keeps its checkout if another session might still be using it.
- An explicit install refreshes the Mac launcher without dropping its signing identity. Updating alone does not replace it.
- An MCP sign-in can be completed only by answering its own question.

## 0.9.1 (21 November 2026)

On a Mac, run `razor install` once for each Razor home after updating, if you skipped it for 0.9.0.

### Fixed

- On a Mac, `razor install` run from a background job or any program with a bare PATH wrote that PATH into the service, so Claude sessions failed with "Node is not on PATH", and it could leave the server stopped. It now takes PATH from your login shell, keeping the tools of the program that ran it, checks that Claude's Node is found, then starts the service and waits for it to answer.

## 0.9.0 (20 November 2026)

What most people will notice: sessions hand over to a fresh context, rebuilt from the session's record, much sooner than before, at a size set for each model and role from November 2026 research on how much context agents work well with; you or an agent can change it. Always-on agents can watch for a time or a change and wake only when there is news. A turn stopped by a Claude or ChatGPT plan limit carries on by itself at the reset, and an always-on agent can move to a fallback model instead of waiting. Helpers interrupt their parents less, and `/broadcast` and agents' notices reach other sessions without starting a turn. Overnight, the phone holds notes and questions and sends one summary when quiet hours end. New models: GPT-6.2 Sol and Astra, and Google's Gemini 4 models Carbon, Argon, Hydrogen and Neon.

### To update

On a Mac, run `razor install` once for each Razor home after updating, so macOS stops slowing the server (see Changed).

### New

- Always-on agents can watch: for a date and time, a command whose output changed, a program that keeps printing lines, or text another program posts. The news goes to you as a note, to a fresh or lasting thread, or to the agent's home session. `razor watch add`, `try`, `list` and `remove` manage watches; one that repeats ends after 30 days unless you give it another end ([Always-on agents](docs/always-on-agents.md#watches-waking-on-a-time-or-a-change)).
- A turn stopped by a Claude or ChatGPT plan limit continues by itself after the reset the provider reported; until then its agent shows as working, with the time it will try again, and Stop cancels the wait. With no known reset, it waits for your next message. Before waiting, Razor can ask a configured `[claude] sign_in` command for another account, passing the refused account labels in `RAZOR_EXCLUDE_ACCOUNTS`. A named person's own sign-in never borrows another account.
- An always-on agent whose model a plan limit refuses on every account can move to a fallback model and carry on: set `fallback = ["opus", "sol"]` in your settings or the agent's. It says so in its conversation and stays on the fallback until you switch back with `/model`. Off unless you set it ([Always-on agents](docs/always-on-agents.md#hearing-from-it)).
- `/broadcast <text>` sends a dated notice to every open agent on the terminal's server and on directly paired servers, without starting a turn; each reads it at its next step or message. Agents use `message` with `announce` to reach up to sixteen named sessions the same way, and a top-level agent can reach all ([Using Razor from scripts](docs/scripting.md#session-routes)).
- Several people can share one server. Name them under `[people]` and pair each person's phone or Mac with `razor devices add <name> --person <id>`. Their messages and answers carry their names, each keeps their own draft, and a session started from their device runs on their own Claude or ChatGPT subscription once they sign in with `/login` there. `razor --key-file <path>` opens the terminal with a person's own key ([Configuration](docs/configuration.md#people-on-one-server), [More machines](docs/machines.md)).
- An agent's question to you can carry a web page, which the iPhone and Mac apps open; a tap in the page answers the question, and its text and options still answer it anywhere else. The new starter skill `web-page` teaches agents to make such a page, on a question or as a delivered file.
- An agent can take back a question it asked you once it no longer needs the answer; the transcript keeps both ([Using Razor from scripts](docs/scripting.md#what-a-headless-session-is)).
- `/new from here`, then a first message, starts a separate session holding a copy of the conversation so far, on the source's model unless you pick another; the original keeps its work. An agent can do the same with `source` on `agent start` (a helper) or `start_top` (a session for you), copying itself or a direct helper on this server.
- Quiet hours are on by default, 22:00 to 07:00 by the server's clock. Non-urgent alerts for notes, deliveries and questions wait for one summary when the hours end, and spoken notes stay silent. Agents can mark a note or question urgent; alerts for finished or stuck turns and plan limits are never held. `razor config set voice.quiet '{"from": "23:00", "to": "06:00"}'` changes the hours; equal times turn them off.
- In the terminal, each message waiting behind a running step shows how long it has waited, and the first says what it waits for, such as the command still running.
- Each reply's name line in the terminal ends with when it was sent, such as `16 Nov 2026 · 7:41pm`.
- `[memory] remote = false` or `[tasks] remote = false` in your own settings keeps every project's memory or tasks on this machine, whatever a project's settings name: for a demo or throwaway server ([Memory](docs/memory.md#several-machines)).
- A fresh schedule can name its own `startup` list, so a small job opens with only what it needs. A schedule named `status` writes the line the phone and Mac apps show under the agent's home ([Always-on agents](docs/always-on-agents.md#what-it-is-made-of)).
- [Windows](docs/windows.md): running Razor inside WSL 2, keeping it running after a restart, and letting agents run Windows programs.
- Gemini API key users can choose Carbon, Argon, Hydrogen or Neon in every model picker, with `--model` or in settings. All take images and video and offer Fast; Hydrogen and Neon also offer xhigh effort ([Models](docs/models.md#family-names)).
- The startup page names the running Razor version, its release notes when they ship beside it, and the servers paired with it.
- An agent waiting on a background job hears once when the job's command has exited but processes it started keep running, instead of waiting as long as they run.
- **For scripts and apps managing watches:** routes under `/v1/residents/<name>/watches`, `POST /v1/residents/<name>/try`, and each resident's `watches` in `GET /v1/residents` ([Using Razor from scripts](docs/scripting.md#watch-routes)).
- **For scripts and apps running rooms:** a room is a chat on one server whose member sessions hear each other, with an open log and a private log for named people, under `/v1/rooms`. The updated iPhone and Mac apps open a room as a chat with several agent sessions (that design is now replaced by the [Channels design](docs/design/channels.md)).
- **For apps signing in a named person:** `POST /v1/device/login?provider=claude` or `chatgpt` streams that person's own sign-in on a shared server. Older apps keep telling the person to sign in on the computer ([API design](docs/design/api.md#routes-under-v1)).
- **For scripts and apps reading the inbox and questions:** `deliver` may carry `result`, the agent's account of finished work (`in_short`, `checked`, `not_checked`), and a delivery names its `root` session; `GET /v1/sessions/<id>/deliveries/<entry>` reads one delivery. A question to the person may carry `why`, `recommended`, `meanwhile`, `if_unanswered`, `page` and `urgent`, and `message_question` marks one your next message settles. Older apps show these deliveries and questions as before, without the new parts.
- **For scripts and apps reading the status stream:** each row adds `reason` (such as `asking`, `idle`, `limited`, `helper` or `job`) and, for a turn waiting at a limit, `retry_at`; a helper's row adds `helper_kind`, and a session's row adds `mailed`, the last session it mailed and when. A server's entry adds `active_calls`, and `GET /v1/sessions/<id>/agent` adds `copyable`, whether `/new from here` can copy it. Older apps ignore them ([Using Razor from scripts](docs/scripting.md#session-routes)).
- **For scripts and apps reading the server's own events:** `GET /v1/server/entries` and `/v1/server/events` list what the server observed (a stuck session, an account's usage, a paired server's reach, an MCP sign-in, its own starts and stops), and `GET /v1/records` pages through the session records it holds.

### Changed

- Sessions hand over to a fresh context much sooner. A session that talks with you or runs helpers hands over at 150,000 tokens on Opus, Fable and Astra, 128,000 on Sonnet, Terra and Gemini, 96,000 on Sol, Luna, DeepSeek and GLM, and 80,000 on Haiku; a helper that has started none, at 64,000 on Opus, Fable and Astra and 48,000 on the rest. Before, most handed over at 80% of their window, or at 450,000 tokens on the largest ([Concepts](docs/concepts.md#when-the-context-fills)).
- `window`, `threshold`, `helper_window` and `helper_threshold` under `[models.<name>]` change those sizes. An agent can change its own session's with `agent`'s `context` action from its next request, so you can ask it to ([Configuration](docs/configuration.md#models)).
- `sol` and `astra` now mean GPT-6.2 Sol and GPT-6.2 Astra; the GPT-6.1 ids still work when typed.
- The old name `gemini` now means `hydrogen`, and the helper that describes a video for a model that cannot watch it now runs on Hydrogen. Set `watcher = "gemini-3.8-flash"` under `[children]` to keep Flash there. For Gemini API key users, at Google's standard prices read on 16 November 2026, Hydrogen costs $1.50/$7.50 per million input/output tokens against Flash's $0.75/$3.75 until 31 December 2026; from 1 January 2027 they match. Neon costs twice Hydrogen ([Google pricing](https://aistudio.google.com/docs/pricing)).
- Claude and GPT family names use a configured sign-in first, otherwise their maker's API key; Razor never moves from a subscription to a key by itself ([Models and sign-in](docs/models.md#with-an-openai-api-key)).
- On macOS the background service runs as an interactive program, so macOS no longer slows the server and the commands agents run under it; a one-line Claude message took a minute or more before. To update on a Mac: after `razor update`, run `razor install` once for each Razor home; it rewrites the service file and starts the server again from it.
- A helper that reports with nothing to merge (no checkout or an empty one), nothing left to answer and no helpers of its own completes by itself and frees its claims. Discarding a working helper stops it first; merging one is refused until it reports or is stopped ([Concepts](docs/concepts.md#helpers-and-merging-or-discarding-their-work)).
- A note from a helper still at work no longer starts its parent's turn; the parent reads it at its next one. Parents use `agent tell`, in place of `agent`'s `continue`, to give a helper more work or a note in any state. A wait has no default time limit, and a rebuilt context lists only helpers not yet settled.
- Sessions waiting on helpers stay working between turns, including helpers on another machine, and notify you after the reports are handled.
- Helpers may save new facts and notes in their project's memory. Dreaming turns a real contradiction between your rulings into a task for you instead of a question ([Memory](docs/memory.md)).
- The `task` tool pages long lists with `offset`, and closing a task names its parts still open ([Memory](docs/memory.md#tasks)).
- On Claude, a note an agent writes to you before a step is shown as a reply marked "summary" instead of sitting among its Thoughts; its reasoning stays visible as Thoughts.
- Claude's code mode, still off unless you set `[profiles.claude] code_mode`, now takes the shape of Claude Code's own and shows Razor's tools to Claude whole; with it on, Claude cannot look at a PDF, only read its text through a command ([Configuration](docs/configuration.md#model-routes)).
- Output over 30,000 characters that goes to a file keeps a preview of 8,192 characters beside the path: the end of a command's output, or the start of a web page or an MCP tool's text. A skill over 30,000 characters shows its start and the path to the whole file.
- A session's opening is lighter: a helper's leaves out the project's state note and the tasks it does not hold, and a skill whose text is already in the system prompt is not listed again ([Memory](docs/memory.md#what-a-session-starts-with)).
- Agents' `status` and `message list` say why an agent needs you (`asking`, `limited`, `idle`) instead of `needs_you`, and a helper sees its current headline when its parent mails it, so it can change one that no longer fits.
- When Razor's own tools refuse a call, such as an unknown recipient, a bad memory id or a task field out of range, the refusal says what was wrong and what to do next.
- Live calls from the phone run on GPT-Live 1.1. The voice stays quiet while you talk and through a pause while you are still thinking, says in one line what you asked for when it hands a request on, holds the agent's replies until you pause, and says where the work stands after 25 quiet seconds; the phone shows each call's own cost ([Live voice design](docs/design/live-voice.md)).
- The installer shows its progress and repeats the `PATH` command at the end. Setup stops when a sign-in fails or is cancelled, and prints the command to try again ([Quickstart](docs/quickstart.md#1-install)).
- Most settings saved with `razor config set` take effect on the next turn ([Configuration](docs/configuration.md#when-a-change-applies)).
- The notice about the old `~/.razor/key` file says to change any `transcribe` or `speech` program that reads it before deleting the file ([Configuration](docs/configuration.md#when-a-change-applies)).
- Releases ship Cua Driver 0.55.0, Cua's newest, in place of 0.49.5: it handles overlapping Mac windows, Chrome pages and menus in background apps better, targets windows better on Linux GNOME and Wayland, and asks before attaching to an existing Chrome profile. agent-browser stays at 0.43.0, its newest, and now ships with its own instructions for agents, matched to that version; the starter skills `agent-browser` and `cua-driver` keep only what Razor sets up and send agents to those instructions ([Browser and desktop control](docs/browser-voice-search.md#desktop-apps)).
- **For scripts calling `razor --print` from an agent's shell:** the message is recorded as that session's, from `RAZOR_SESSION`, not as yours. Unset it to speak as the person ([Using Razor from scripts](docs/scripting.md#one-answer-with-razor---print)).
- **For scripts and apps reading the record:** new entry kinds `limits` (an agent's own context size), `watch_fresh`, `watch_note` and `watch_end`, `heard` (a notice or room line), `question_withdrawn`, `checkout` and `limited`; a turn's end may carry `{"limited":"sentence"}` and adds `account` and `usage_complete`; a reply may carry `summary`; inputs may carry `person`, `room` and a watch origin. A server on 0.8.1 or earlier cannot open a session holding them; older terminals skip the line and show their newer-server warning ([Using Razor from scripts](docs/scripting.md#the-local-api)).

### Fixed

- The token count of a GPT turn that a server restart cut into includes the requests made before the restart.
- A session no longer stalls when its model sends many lines at once, a GPT command polling a job no longer holds the session's other calls for up to five minutes, and a GPT command run without a terminal reads an empty input instead of waiting for one.
- A restarted session recovers its unanswered messages before taking new work, so none are left unanswered in the record.
- A question an agent asked you, and which entries you have seen, survive a server restart.
- A settled helper on another machine stays settled when its server restarts, instead of running again on later mail.
- A finished helper's own helpers stay listed under it while its report waits.
- Claude no longer stops when a message holds the characters U+2028 or U+2029.
- Interrupting `razor devices add` with Ctrl-C while its code shows withdraws the code.
- On a Mac, `razor install` keeps Razor.app in the service however you start it, and a slow restart of the old service no longer stalls it.
- Scrolling a long transcript with the mouse wheel or page keys no longer falls behind.
- Opening a delivered file that is gone says why.
- A `/broadcast` or notice that timed out before it was sent to a paired server is counted as missed, since it never left this server.
- A ChatGPT sign-in whose renewal is refused now says the sign-in ended and how to sign in again (`razor login`, or `/login` for a named person), instead of advice about device codes.
- One MCP server that never answers no longer blocks every other MCP sign-in and sign-out: its sign-in gives up after 15 seconds with a sentence saying to retry.
- Choosing Fast on a Gemini model named by its family name no longer sends a conflicting service tier.
- A session written by a newer Razor and read after a downgrade is reported as needing an update, not as damaged.
- A resident's first message sent while its record was being created no longer fails with "record is damaged".
- `razor --continue` picks the newer of two sessions started in the same second.
- The terminal reaps a server it started and that later stopped, instead of keeping it as a defunct process.
- In the terminal: an arrow, Home, End, Delete, Page or Shift-Tab key whose bytes arrive split is no longer dropped; the mouse wheel scrolls the status pane while it has the keys; a long paragraph full of links renders quickly; a reply cut and retried shows only the retried words; the new-agent picker names a project by its repository, not its newest folder; and recording without a microphone program says it needs Razor open on the machine with the microphone.
- On Claude, an empty piece of text before a tool call no longer makes the terminal and apps treat the reply as cut.
- A phone's Live Activity no longer keeps an older Working over a newer question sent in the same second, and a meeting's lock screen shows the agent's latest reply since the meeting started, not one from before it.
- In a room, a quoted line (one starting with `>`) holds someone else's words, so the names and tags in it address no one.

### Removed

- The shared channel of a session and its helpers: helpers use direct mail, and `message` no longer posts to or reads a channel. Existing channel files stay on disk untouched; old recorded mentions read as ordinary mail.
- The separate list of ready tasks: task lists default to all open work, including claimed, blocked and parent tasks ([Memory](docs/memory.md#tasks)).
- A tell to a busy helper on a paired server no longer turns into mail when that server refuses it; the refusal reaches the parent, which can send mail. Until both servers run this release, a tell to a busy helper on a server running 0.8 fails with that server's refusal.
- **For scripts listing tasks:** `GET /v1/sessions/<id>/tasks` refuses `filter=ready`; use `open`, the default. A page now holds up to 1,000.

## 0.8.1 (18 November 2026)

### Fixed

- A question asking you to sign in to an MCP server is no longer offered once that sign-in can no longer be finished: a newer sign-in for the same server replaced it, you signed out, the provider declined, or the server restarted. Its card leaves the phone, the Mac and the terminal, and a conversation that was waiting only on it no longer reads as needing you ([MCP servers](docs/design/mcp.md)).

## 0.8.0 (13 November 2026)

### New

- **For scripts and apps starting a sign-in:** `POST /v1/login` accepts `provider=claude`, `console` or `chatgpt`; `PUT /v1/login` sends a pasted code to the calling device's Claude sign-in. Omitting the provider keeps ChatGPT sign-in; older apps keep that behavior ([API design](docs/design/api.md#routes-under-v1)).
- `/login` offers Claude, ChatGPT and Anthropic Console. Claude sign-in stays in the terminal app, with a browser link and a field for its code; `razor login claude` or `razor login console` signs in from a shell without running setup again ([Models and sign-in](docs/models.md#claude)).

### Changed

- When an agent continues without answering your mid-work message, Razor holds one step of calls and asks it to reply first; the held attempts stay in the record without appearing as failed calls. Scripts already running finish their work, and a direct handover can proceed ([Concepts](docs/concepts.md#sessions-turns-and-states)).
- Sol's default context window now matches the 500,000 tokens advertised by its ChatGPT sign-in; Razor hands over at 90%. A manual `window = 500000` or `threshold = 0.9` for Sol now matches the defaults and can be removed ([Models and sign-in](docs/models.md#gpt)).
- Releases ship Cua Driver 0.49.5, Cua's newest, in place of 0.49.1: Mac screenshots release their memory, typing works in a minimized Screen Sharing window, Linux browser preparation works across languages, and a failed policy load exposes no tools ([Browser and desktop control](docs/browser-voice-search.md#desktop-apps)).
- **For scripts and apps reading the record:** `not_run` records an attempt withheld by the unanswered-message rule, with `call`, `name` and `input`, without counting it as a call or failure. A session holding one cannot be opened by a server on 0.7.0 or earlier; older terminals skip the entry and show their newer-server warning ([Using Razor from scripts](docs/scripting.md#withheld-calls)).
- **For scripts and apps reading the status stream:** the custom-avatar contract now documents image cells, owning-server names, helper inheritance, reloads and missing pictures. Older apps continue to draw their usual creatures ([Using Razor from scripts](docs/scripting.md#avatars-on-the-status-stream)).
- **For apps using the Apple network package:** `NetworkClient.networkChanged()` looks for new paths after an app observes a network change; request timeouts log the phase and client activity in the system log ([Network design](docs/design/network.md#in-a-swift-app)).

### Fixed

- MCP resource links, embedded text and binary resource addresses now reach every model in the result's order; audio blocks report their type instead of disappearing ([MCP servers](docs/configuration.md#mcp-servers)).
- Answers to an agent's question still reach it after the question clears, and reopen a closed session ([Concepts](docs/concepts.md#questions-notes-and-deliveries)).
- Terminal retries deliver each answer once, even if the connection drops after the server accepted it ([Using Razor from scripts](docs/scripting.md#the-local-api)).
- An automatic close waits for all inputs to be answered, so a message or answer arriving as a turn ends is kept ([Concepts](docs/concepts.md#closing-a-session)).
- A fresh scheduled run someone wrote to stays open after answering them ([Always-on agents](docs/always-on-agents.md#what-it-is-made-of)).
- A repeated Stop within five seconds leaves the first stop to finish and keeps the reply's words. If the turn still has not stopped after five seconds, another Stop forces it to end and may lose words not yet recorded ([Concepts](docs/concepts.md#sessions-turns-and-states)).
- `razor devices add` waits up to five seconds for the relay to answer and warns alongside the code when this server is not connected, so you know another device may not reach it ([More machines](docs/machines.md#1-pair-two-servers)).
- A paired request whose connection must be re-established has five seconds to connect, so a dead relay path no longer holds it for thirty seconds ([More machines](docs/machines.md#what-pairing-gives-you)).
- A paired request that could not reach its server says nothing was sent; an uncertain result asks you to check before sending again ([Troubleshooting](docs/troubleshooting.md#more-machines)).
- A task or memory store clears its own Git index lock when a failed step finds it more than ten minutes old, then retries that step once; a younger lock's refusal gives the exact command to clear it after checking no Git process is using the store ([Git locks](docs/troubleshooting.md#git-locks)).
- Each task store has its own write lock, so a slow write to one project's tasks no longer blocks writes to another's ([Memory](docs/memory.md#tasks)).
- A home whose memory or tasks already have a different history keeps them local and gives a startup warning with migration steps, instead of failing to join a shared store ([Memory](docs/memory.md#several-machines)).
- Shared memory refuses folders outside its defined structure before refreshing or pushing, so a nested project's directory cannot be swept into the parent's next shared write. Nested projects under `state`, `wiki` or `residents` remain a limit; anything already pushed stays on the remote ([Memory](docs/memory.md#sharing-with-other-people)).
- A ruling written from your answer keeps both your words and the question you answered, so its source can be read later ([Memory](docs/memory.md#how-your-decisions-become-rulings)).
- Helper rows follow a continuation, stop or report on their owning server, including after a restart, instead of keeping an old state ([Concepts](docs/concepts.md#helpers-and-merging-or-discarding-their-work)).
- Discarding a helper refuses to remove detached commits that no branch keeps and tells the agent how to recover them; a clean worktree on another branch can be discarded ([Concepts](docs/concepts.md#helpers-and-merging-or-discarding-their-work)).
- Retrying a helper's merge still merges its branch if its worktree is already gone ([Concepts](docs/concepts.md#helpers-and-merging-or-discarding-their-work)).
- Discarding a paired helper whose record is gone clears the parent's remaining row ([Concepts](docs/concepts.md#helpers-and-merging-or-discarding-their-work)).
- An avatar install for a resident name that does not exist, including one containing a dot, refuses before writing a picture or settings ([Configuration](docs/configuration.md#the-terminal-app)).
- A failed helper Git command with no error text now says how it failed and asks you to inspect its folder before retrying ([Concepts](docs/concepts.md#helpers-and-merging-or-discarding-their-work)).
- Background release checks keep a held release's action notice through failed checks and clear it once that release is already installed ([Update Razor](docs/quickstart.md#update-razor)).

## 0.7.0 (13 November 2026)

### New

- In the terminal, `/search <words>` finds words anywhere in the conversation you are addressing, its tool calls and their results included, and Enter opens that place in the transcript ([Concepts](docs/concepts.md#the-record)).
- The terminal reads what agents deliver: in the status pane's inbox, Enter opens a delivered file in the conversation, Markdown formatted and other text as written, up to 256 KiB, and `y` copies its path or link. HTML, PDF and other files still open in the phone or Mac app ([Deliveries](docs/configuration.md#deliveries)).
- In the terminal, the prefix and `h`/`l` or Tab/Shift-Tab move the keys among the agents list, the conversation and the status pane, as plain Tab and Shift-Tab do from the list or an open panel; a cyan edge marks the part that has them ([Moving between agents](docs/configuration.md#moving-between-agents)).
- **For notify and ask programs:** they get the sender's session id, name and project in `RAZOR_SESSION`, `RAZOR_NAME` and `RAZOR_PROJECT`, and a question's entry number in `RAZOR_ASK`, so a script can say who wrote and answer the question later ([Configuration](docs/configuration.md#notifications)).
- **For scripts and apps reading a session:** `GET /v1/sessions/<id>/search?q=<words>` searches that session's whole transcript, newest match first, at most 50 rows ([Using Razor from scripts](docs/scripting.md#the-local-api)).

### Changed

- Background updates keep your current version when a release needs your action; the terminal, `razor doctor` and a notification explain what to do before you run `razor update` and `razor restart`. Servers on 0.6.0 and earlier, or any server sharing their install folder, still select the next release automatically ([Update Razor](docs/quickstart.md#update-razor)).
- The guard that refused deleting files a session did not create is now off unless you turn it on with `razor config set guards.delete true`; installs that never set it take the new default. When on, it accepts `~/` paths and its refusals say what you can do ([Security](docs/security.md#what-agents-can-run)).
- `/status` is gone: Ctrl-T or the status chip opens the status pane and gives it the keys at the inbox, Escape gives them back, and `-` or a click on STATUS sets whether the pane stays open after the keys leave. Clicking a delivery opens it instead of copying its path.
- Releases ship agent-browser 0.43.0, its latest, in place of 0.42.0: a snapshot gives a hint (an icon, a test id, the row's text) for a control with no name or one it shares, large pages snapshot faster, and a command on a tab that closed fails at once instead of waiting out its timeout.
- Releases ship Cua Driver 0.49.1, Cua's newest, in place of 0.47.18: a refusal's text ends with what to try instead, reading a hidden Chrome or Electron window on a Mac shows the page as it is now, and on Linux it starts on Ubuntu 20.04 and captures a rootless Xwayland desktop. Its experimental picture-in-picture preview and the `escalate_session` and `get_session_state` tools are gone.
- **For scripts and apps reading the status stream:** the `agents` line adds `notices`, settings notices that stop nothing, so its `config` holds only errors that keep agents from starting; a `server` line may add `release_action`, saying what to do for a release that needs you ([Using Razor from scripts](docs/scripting.md#the-local-api)).
- **For scripts answering questions:** a question that cleared because you wrote to its session or closed it leaves its row's `asks`, and answering it is refused.
- **For scripts listing sessions:** `GET /v1/sessions` takes `skip_dreams=true` to leave out the nightly dream sessions, as `razor --continue` does; older servers ignore it.

### Fixed

- Failed shared task and memory writes are undone locally, so retrying a refused commit no longer duplicates comments or carries in a failed claim.
- Slow task and memory writes give git time to release its locks, so a timeout no longer blocks every later write ([Git locks](docs/troubleshooting.md#git-locks)).
- Retired settings and avatar pictures that could not load show as notices in the terminal's status pane, the server log and `razor doctor`, apart from errors that keep agents from starting. The phone and Mac apps, which do not show notices yet, no longer report them as such errors ([Configuration](docs/configuration.md#when-a-change-applies)).
- A question an agent asked you clears when you write to its session or close the session yourself; a session that closes on its own keeps its question, and MCP and sign-in questions still wait for an answer. Words handed over from a voice call clear it too and show as your message, without the iPhone's "You answered" row ([Concepts](docs/concepts.md#questions-notes-and-deliveries)).
- Stopping a GPT reply, or one from a model on a provider you configured, keeps the words it had written: they stay in the transcript and the record, and the agent sees them on its next turn.
- `razor --continue` no longer reopens the nightly dream session.
- A change to a resident's schedule or heartbeat, or adding a resident, takes effect within about a second instead of taking up to a minute.
- A finished helper whose report waited for its parent, or whose server restarted before the parent read it, keeps its branch, model and last activity in the agents list instead of showing them blank.
- Claude now receives an MCP tool's text alongside its structured data, so instructions in the text are no longer lost.

## 0.6.0 (12 November 2026)

### New

- Custom avatars. The starter skill `agent-avatar` helps an agent make one from a picture generated on your ChatGPT sign-in, check it and install it; `[brand.avatars]` names each picture, `/avatar <name>` gives one to a session, and an always-on agent's `avatar` setting gives one to it and its threads. The terminal's workshop scene draws them; the phone and Mac apps will in a later build and draw the usual creature until then ([Configuration](docs/configuration.md#the-terminal-app)).
- An always-on agent keeps its own memory beside its project's: its own state note, rulings, facts and pages, which only its sessions read ([Memory](docs/memory.md#an-always-on-agents-own-memory)).
- Shared memory works between people. Each change is committed as you, a ruling belongs to the person who added it, and only they retire or replace it; when people disagree, each one's agents follow their own person, and a new ruling citing you can settle the others' rulings, which their next session asks them about. When a repository you cloned already shares memory or tasks, a startup page asks once whether to join ([Memory](docs/memory.md#sharing-with-other-people)).
- A project whose memory is shared gets one nightly pass among your paired servers that can reach each other, which reads your sessions from all of them, instead of one pass on each; a server none of them reaches runs its own ([Memory](docs/memory.md#several-machines)).
- In a shared task list, a task can be addressed to one person with `for`: it shows as a question on their startup page alone, with the agent's reading of any term it was unsure of ([Memory](docs/memory.md#questions-for-another-person)).
- Every session starts with the project's glossary, the wiki page `glossary`, so agents use the project's terms as defined; dreaming keeps it ([Memory](docs/memory.md#the-glossary)).
- An agent can start a helper on a task. The helper claims it in its own project, on whichever server it runs; its report becomes a comment on the task when its parent settles it, and merging a helper that reported finished closes the task ([Memory](docs/memory.md#tasks)).
- Android notifications: a server given Firebase credentials sends the Android app's alerts and followed sessions through Firebase Cloud Messaging, ready for the app's update that reaches this release ([Configuration](docs/configuration.md#android-push-notifications)).
- `razor doctor` shows this server's network key, its relay connection and, for each paired server, whether it is reached directly or through a relay, with the round trip ([Troubleshooting](docs/troubleshooting.md#more-machines)).
- The starter pack ends every conversation's opening with `code-quality.md`, seven lines on writing simple, deep code.

### Changed

- Razor's machines and apps reach each other only by key, over connections encrypted end to end, and Razor no longer needs Tailscale or any VPN. The server no longer listens for plain HTTP at `[server] address`, and pairing by address, `razor devices find` and setup's question about other machines are gone ([More machines](docs/machines.md)).
- To update: run `razor update` and `razor restart` on every machine. If you were given a relay address, set it on each with `razor config set network.relays '["…"]'` before pairing anything ([Running your own relay](docs/relay.md)). Then pair every server and app again once by code, under the name `razor devices` already lists for it, so a phone keeps its notification settings: `razor devices add <name>` shows a code, then run `razor devices join <name>` on the other server and paste it, or scan it in the app's Settings ([More machines](docs/machines.md#servers-and-apps-paired-by-an-earlier-version)).
- A phone or Mac app from before this release cannot reach a server on this release and shows itself signed out until you update it and pair it again by code.
- A relay that admits only its own people takes one password per person, written into the relay address in that person's `[network] relays`; `razor doctor` and pairing's refusals show the address without it ([Running your own relay](docs/relay.md)).
- `[server] address` is no longer used: a config that sets it still loads, and `razor doctor` asks you to remove it. A `[remote]` that holds `address` and `key` no longer stops the server; starting a session says to name the paired server instead, as `server = "<name>"`.
- A settings error names the key and never repeats the value you gave, so a password or key typed in the wrong place stays out of `razor config`, `razor doctor`, the server log and the terminal's notices.
- The Android app does not reach a server on this release until its next update.
- Model names are families: when an update to Razor moves a family to a newer release, a session on `fable`, `opus` or `sol` uses it on its next turn, and a full id with a version stays where it is. Gemini, DeepSeek and GLM are families too (`gemini`, `deepseek`, `glm`), the picker lists families first, then the provider models you configured, and a session's status shows the model that actually answered beside its choice, when the provider reported one ([Models and sign-in](docs/models.md#family-names)).
- `fable` runs Fable 5.2, through Claude Agent SDK 0.3.321. Fast works on its full id, `claude-fable-5-2`, too, and the speed picker shows Fable 5.2's Fast price.
- A ruling is now one short plain rule, written by the agent, citing your message; Razor copies your exact words in beneath it. Dreaming may merge, refine or retire your rulings from those words, and asks you only when two of them truly contradict ([Memory](docs/memory.md#how-your-decisions-become-rulings)).
- Memory refuses text that looks like an API key or a private key, without repeating it, and dreaming retires an older memory holding one so you can rotate the key ([Memory](docs/memory.md#keys-and-secrets)).
- Dreaming skips folders that no longer exist and temporary or cache folders, and a dreaming session closes at the end of every turn, one you opened by answering it included ([Memory](docs/memory.md#dreaming)).
- When a session closes for good, Razor stops and discards the helpers it never settled, keeping each one's uncommitted work on its branch; a helper it cannot reach or preserve stays unsettled. Closing for being idle keeps them.
- A message you send while an agent works reaches it with a line asking for an answer before its next step, and an agent that was only waiting for a helper or a command is told to answer you and end its turn rather than wait again, so its answer reaches you instead of staying in its thinking.
- A session closing with `/done` while it works stays under Working in the agents list until it closes, instead of moving among the idle ones.
- A repository is named by its main checkout's folder, not by its origin's address, so its worktrees and a clone whose origin has another name keep the name you see on disk.
- `[sessions] handover_minutes` and `close_minutes` take fractions of a minute: `0.1` is six seconds ([Configuration](docs/configuration.md#models-and-sessions)).
- A stopping server tells the devices connected to it why their connection ended.
- Releases ship agent-browser 0.42.0, its latest, in place of 0.41.2: it keeps literal text exact when it fills or types, keeps fractional coordinates, reuses or relaunches a browser session more reliably, and tells agents to prefer snapshots to screenshots.
- Releases ship Cua Driver 0.47.18, Cua's newest, in place of 0.44.0: it refuses input to macOS security and consent prompts, waits for a control to become enabled after bringing its app forward, sends a middle click to the right window on macOS, and works with more Linux desktops (Hyprland, GNOME and KWin after an update).
- **For programs reaching the API from another machine:** the plain HTTP address and its device key are gone, so a dashboard or script that used `http://<address>` stops reaching Razor. A program on the same machine uses the local socket ([Scripting](docs/scripting.md#other-devices-and-programs)); one elsewhere needs Razor's network library.
- **For scripts and apps reading devices and settings:** a device has no `address`; a paired server or app has `keys`, its network keys, and a server also its `server_id`, and no listing shows a device's relays. `/v1/pair` and `/v1/discover` are gone; `POST /v1/devices` takes `name` and an optional `key`, for a program on the local socket, and answers with the device alone, without `pairing`, `own`, `requested` or `answered`. The terminal offers a pairing code with `POST /v1/pairing`, joins with one through `POST /v1/pairing/join` and reads `GET /v1/network` for doctor; all three take only the local key on the socket. `server.json` holds only `pid`, and a session's settings answer leaves out `[network]`.
- **For scripts and apps reading the record:** `model` keeps the chosen family (`sol`, not `gpt-6.1-sol`) in a session's start, its inputs and each turn's end, and a turn's end adds `served_model` when the provider reported its id. A session's first entry may carry `project_root`, and a new `avatar` entry records a session's avatar.
- **For scripts and apps reading the agents feed:** a row has `closing_working`, true while a session asked to close as it worked, and may have `served_model` and `avatar`. The `agents` line's `brand` carries `resident_avatars`, and the pictures themselves with `?avatars=true` ([Scripting](docs/scripting.md#the-local-api)). `GET /v1/models` adds `labels`, each family's display name.
- **For scripts and apps reading the status stream and a session's events:** a `delta` carries `start` on the first words of each reply block, so a reader that joins mid-reply knows where the next reply begins.
- **For apps registering for notifications:** a registration names its `service`, `apns` unless it says `fcm`, and an FCM token has no `environment`.

### Fixed

- A resident lost its shell and the other tools a dream may not use after its first night of dreaming, and stayed that way through restarts and `razor --resume`: its own conversation was mistaken for the dream it had started. It keeps its tools now, and a resident already stuck gets them back on its next message after you update and restart Razor, with nothing to repair by hand.
- A phone paired again under a new name, with the same notification token, got each notification twice. A token now belongs to the last device that registered it.
- A session could stay working with nothing running, and never answer your next message, after a rebuild (at a handover, the context threshold, the night or a restart) while a call had details the agent had not yet been sent.
- A phone that opened a session while the agent was replying could drop that whole reply, and so could one watching when a Claude reply was cut off after its first words and tried again.
- Stopping the server could leave behind a Claude Code process that did not answer its close; the Claude bridge now waits for the SDK to end it. `razor stop`, `razor restart` and `razor install` still wait only a bounded time, now including up to three seconds to tell connected devices.
- With shared memory, two machines writing at the same moment could get "the remote did not answer" when the second should simply have tried again; it now does.

## 0.5.0 (8 November 2026)

### New

- After a rebuild or `/handover`, an agent gets back the skills it had loaded, read again from their files; a skill you handed it comes back from its recorded text if its file is gone. Any that do not fit are named so the agent can load them again, and the terminal's skill lamps mark the ones that wore off ([Concepts](docs/concepts.md#when-the-context-fills)).
- **For scripts and apps reading the agents feed and the record:** each agent on the agents feed has `skills`, the skills in its context (`name`, `entry`, `at`, `how`, and `worn` once it wore off), and a rebuild entry has `skills` (`name`, `how`, `outcome`) and `held`, the inputs waiting to be sent that it left out. Older apps ignore the new fields.

### Fixed

- On a busy night, dreaming could leave older sessions out of its input and never read them. It now lists every session since the last pass and includes each one's digest within its input limit, so it also recalls less.

## 0.4.0 (8 November 2026)

### New

- Dreaming: each night at 03:00 Razor checks a project's memory against its recent sessions and sources, one project at a time, in a fresh session. It corrects or retires what no longer holds, files lasting knowledge into wiki pages, merges the sessions' state notes, and looks for repeated failures and questions. It can read, recall, load skills, read status, use memory and send messages, but has no shell or file-writing tools, and it asks you at most one question per project per night. `razor dream [folder]` runs it now; `[memory] night` sets the time or, with `false`, turns it off, and `[memory] model` picks its model ([Memory](docs/memory.md#dreaming)).
- Wiki pages: dreaming keeps a project's lasting knowledge in `wiki/` under its memory folder (`all/wiki/` for every project), each page with a name, a line saying when to read it and the date it was last checked. The startup page lists them, and search and `get` read them as `wiki/<name>`. A `wiki/_instructions.md` you write tells dreaming what matters and is never changed by it ([Memory](docs/memory.md#wiki-pages)).
- Each session keeps its own state note, so sessions working in parallel no longer overwrite each other's handoff; the startup page shows the merged note and then newer sessions' notes, and a session's note expires after 14 days unless it says otherwise.
- Facts and notes can cite their sources with `cites`: session entries, files at a commit, cached references, fetched pages and tasks. Dreaming checks cited code against main and live branches ([Memory](docs/memory.md#sources)).
- A project can share its memory across machines through `[memory] remote` in `.razor/config.local.toml`, carried on its own git reference the way tasks are ([Memory](docs/memory.md#several-machines)).
- `recall` with only a session gives that session's digest, and `GET /v1/sessions/<id>/digest` gives it to programs: at most 24 KiB of its inputs, replies, failed calls, memory and task calls and changed files, newest failures first ([Scripting](docs/scripting.md#the-local-api)).

### Changed

- An always-on agent's night asks it only to close finished tasks, turn promises into tasks with due dates and write its state note; dreaming does the memory tidying.
- **For scripts and apps reading the record:** a skill handed with a message is now its own field, `skill: {name, text}`, on the input, and the input's `text` holds only your words. Older records keep the skill inside `text`. The phone and Mac app read the new field from their next update; until then they show a skill handed back with no words as an empty message.
- Handing a skill back to an agent no longer touches that agent's saved draft. Only a message carrying your words, pictures or files clears it.
- `/done` and `/quit` clear the command from the composer as soon as they are sent. If you type more before the session closes, the terminal stays on the closed session with your words, and sending them reopens it.
- Changing the key setting of a Claude-format provider takes effect on the next turn of an open conversation, instead of only once the conversation is reopened.

### Fixed

- A patch that moved a file to its own path deleted it.
- Opening the terminal with `--agents` could switch to your most recent conversation after you had started typing a new one.
- Taking a queued message back into the composer while the terminal's writes were backed up copied its words without withdrawing it, so it could still be sent.
- Clicking a place in a conversation's history while an earlier page was loading could lose the jump.
- A picture pasted into a new agent's draft could attach to another draft if you switched destinations while it loaded; switching now waits for the picture.
- A slow Earlier page could overwrite a newer one after folding and reopening Earlier.
- A helper that reported and was then continued kept reading "ended" in the stage strip; and a failed call could be marked fixed by a matching call in a later turn.
- A phone's Live Activity could miss an update or its end when many were waiting to go out; they now wait their turn instead.
- An always-on agent's run that waited more than a day showed Waiting while it ran.
- A helper waiting out its grace after sending mail lost the grace, and the reminder that follows it, if the server restarted.
- A closed session's task claims stay owed until releasing them succeeds, instead of being given up after one failed read; a task file that cannot be read is a refusal rather than an empty list.
- Replacing a memory writes the new one before retiring the old, so a failed write no longer leaves neither active.
- A code cell whose final status could not be saved no longer reports itself running forever.
- The server writes `server.json` whole, so a reader never sees half of it.

## 0.3.1 (8 November 2026)

### Changed

- A paired device that sends a scaled picture may leave its origin's `device` empty, and the server fills in the name the device was paired under, so the record says which device keeps the original ("IMG_1234.HEIC in Photos on phone"). An origin that names a device keeps it. The `image_origins` field is otherwise unchanged.
- Releases ship Cua Driver 0.44.0, Cua's newest, in place of 0.43.2: it types exact text on the active keyboard layout or refuses it, names the dialog that blocks keys, and reports which window an action opened on macOS.

## 0.3.0 (8 November 2026)

### New

- Tasks in the terminal app. The status pane's TASKS section shows the project of the session on screen: the tasks that session holds, then overdue ones, then the rest, with `▸ N more · ✓ k done this session` opening every open task fifteen to a page and then the ones this session closed. `/tasks` groups the project's tasks under held by this session, ready, in progress, blocked, with open parts, and done this session; a click on a task or `/tasks <number>` opens its card, with its blockers, parts, description and newest comments, and Esc goes back. Both follow changes from any session or paired server as they land ([Memory](docs/memory.md#tasks)).
- Programs read tasks as a session sees them ([Scripting](docs/scripting.md#the-local-api)). `GET /v1/sessions/<id>/tasks` lists the tasks that session holds first, marks each `held`, names the claiming session as `claimant` and the closer as `closed_by`, gives the project's folder as `project` and, with `filter=open`, `counts` by state, and takes `q` for words, `limit` up to 200 and, with `filter=closed`, `mine=true` for the session's own closes. `GET /v1/sessions/<id>/tasks/<n>` gives one task whole, and the status stream sends `{"kind":"tasks","project":"<folder>"}` when a project's tasks change, here or in what a fetch of its shared list brought, and not for a read that changed nothing.
- A Mac's server says it is going to sleep, holding sleep back a second for the line to go out, and its paired servers list it as not answering at once, instead of when their reads time out about 25 seconds later; when the Mac wakes they list it answering again. The Mac's server and its peers all need this release. The status stream's `server` line carries it as `silent` ([More machines](docs/machines.md#what-pairing-gives-you)).

### Changed

- The server no longer keeps a row in memory for every agent it has seen. It keeps the live agents list (agents at work, asking or stuck, idle ones with an unread delivery, your message in the last twelve hours, a terminal open on them or a reply you have not looked at, their helpers and the always-on agents) and the sessions it has loaded, and reads the rest from disk when they are asked for, so its memory no longer grows with your history. In a test, a restart that found 1,000 recent closed conversations used to keep a row for each; it now keeps none.
- Earlier, in the agents list, opens without a total and reads up to 50 top-level agents at a time from each server, showing each server's as it answers, so a slow one holds up only its own; More reads older ones, a failed read says which server and offers Retry, and folding Earlier lets them go. Its count is of the rows it has read. A helper of an agent under Earlier is seen in that agent's conversation instead of beneath it in the list.
- A helper whose parent is not in the agents list stands in the list by its own state, and moves back under its parent when the parent is shown.
- **For scripts and apps reading the status stream:** its `agents` line holds the live list only, an `agent` line changes a row or adds one that joins it, and a whole new `agents` line replaces the list when one leaves. Older agents are read a page at a time from the new `GET /v1/agents?after=<session>`. Rows carry `changed_file_count` and `changed_file_first` instead of the full `changed_files` list, which `GET /v1/sessions/<id>/agent` gives with the session's row and `children`, a row for every direct helper, settled ones included; `GET /v1/sessions/<id>/children` is gone ([Scripting](docs/scripting.md#the-local-api)).
- Mail by name reaches an agent in the live list, an always-on agent or one in the sender's own tree; an agent under Earlier is reached by its session id, which also wakes it if it has not ended. `message list` lists the same agents.
- An agent's `status` of its tree gives a helper on a paired server the files it changed as that server records them, or `null` when that server does not answer, as one older than this release does not. A helper's card reads its model and effort from the server it runs on when the list does not carry them, and leaves them out while they are unknown.
- `/` no longer searches `/tasks`; it still searches `/keys` and `/help`.
- Releases ship Cua Driver 0.43.2, Cua's newest, in place of 0.41.3: it types text faster by sending key events in batches, retries reading the screen when its extension's lock is busy, and cleans up extension files a refused install left behind.

### Fixed

- A session started for you without a first message, such as one made with `POST /v1/sessions`, stays in the live agents list for twelve hours, as one you had written in does, instead of going under Earlier while idle.
- A message the server took but whose answer never reached the terminal, because the connection dropped or a paired server failed partway, is no longer sent twice. The terminal keeps it out of the box and says what failed; Enter or the Send button sends the same message again, and the server, which recognises it, keeps one.
- A draft save the server answers slowly can no longer land after a newer one and put your older words back, nor lose the newer words when you move to another agent: the terminal waits for each save's answer instead of giving up after 15 seconds, and saves after it only once it has. While eight saves wait on a slow server, the terminal no longer keeps a processor core busy.
- A draft save the server was still writing when its connection dropped can no longer finish after a newer save and put the older words back: the server writes drafts, and clears them when it takes a message, one at a time in the order they reached it.
- Quitting while a message waits unanswered now says where its words go, and keeps them: they are saved as the draft ahead of anything typed since, even when you sent before the terminal had read that session's draft. If the server got them, the transcript shows them, so send them again only if it doesn't.

## 0.2.2 (7 November 2026)

### New

- Keys for moving between agents and typing to each one from the keyboard alone, with the agents list staying open. They are new actions, unbound by default, so the default keys are unchanged: `choose` at the start of a composer line and `switch` anywhere in the draft give the list the keys with your current agent selected; in the list, `previous_agent` and `next_agent` step through the top-level agents, passing over helpers unless one needs you, `beside` opens the selected agent beside the list, ready to type, and `overview` opens the overview. [Moving between agents](docs/configuration.md#moving-between-agents) gives the settings that bind them to Left, Shift-Tab, the arrows and Enter.
- The `razor` starter skill tells agents how to bring your MCP servers, skills, plugins and tools over from Claude Code, Codex, OpenCode, pi, Code Puppy or any other agent: what `razor mcp import` reads and what it leaves for you, where each agent keeps its setup, and what to do with a plugin, hook or tool that runs only inside the other agent.
- `razor config get`, `set` and `unset` reach the voice settings the server keeps, by their names after `voice.`, such as `razor config set voice.quiet '{"from": "22:00", "to": "07:00"}'` ([Browser, voice and search](docs/browser-voice-search.md#spoken-notes-from-agents)).
- A session's event stream sends `{"kind":"heartbeat"}` after every 15 seconds without a line when asked with `heartbeat=true`, so an app can tell a quiet session from a dropped connection ([Scripting](docs/scripting.md)).
- The status stream's `server` object says `"follow":true`, so an app can tell that this server honours `follow=true` on a session's events, which follows the session without marking it looked at. An older server ignores that query, marks the session, and leaves `follow` out.

### Changed

- Models that hold 500,000 tokens or more, Claude Code's Opus, Sonnet and Fable at 1,000,000 among them, now fill at most 500,000 and hand over at 450,000 (a threshold of 0.9); smaller models keep their own window and 0.8. A `window` or `threshold` you set for a model under `[models]`, or a `[rebuild] threshold`, still wins ([Configuration](docs/configuration.md#models)).
- Voice notes and phone calls have no daily limit unless you set one. The old defaults, 3,000 spoken characters and $10 of calls a day, are gone, including from settings that saved them: an exact 3,000 or $10 saved before this release is cleared as the old default, and any other limit stays. With paired servers, every server must update before calls have no limit, since an older one still applies its own $10 to the calls it makes.
- Agents' voice notes have no length limit, and the `memos` voice setting is gone; a note still fits on one line, and counts against `daily_characters` if you set one. The bundled speech program speaks a long reply or voice note whole, instead of stopping at 5,000 characters with "The rest is in the app."
- A working helper's mark in the agents list and the overview is the green of a working agent, instead of its group's muted colour, so helpers at work stand out.
- When an agent sets its own session's title or name, the transcript labels that call `title` or `rename` in the ordinary colour, instead of the violet `agent` used for starting a helper.
- A server reached over the network lets go of a phone or other device that vanished without closing its connection: on Linux about two minutes after the device last answered, instead of hours later; on macOS an idle connection closes the same way, and a streaming one once macOS gives up retransmitting.
- Releases ship Cua Driver 0.41.3, Cua's newest, in place of 0.40.6: its fixes keep a macOS sheet's own focus, restore the previous foreground after typing on Linux and Windows, and decide every macOS activation undo in one place.

### Fixed

- Unsent words are no longer lost when you move between agents. Leaving an agent before its saved draft has loaded keeps that draft, and words and images you type before it loads go after it when it arrives; until then you stay on that agent. Moving away waits until the server has saved your words, and if it cannot, because eight saves are already waiting or the save fails, you stay with your words and the reason. Sending before the draft loads keeps the draft too, so `razor --resume <id> "words"` no longer discards it.
- Words typed in the half second before Right closes the agents list are no longer lost.
- When a refused message comes back to the box, the words and images you typed meanwhile stay with it, even past 1 MiB together, until you shorten them, instead of the new words going to the clipboard. If you had pasted images meanwhile, the returned message's own images are dropped, and the terminal says so; it also says so when you leave a conversation with images in the box, since a draft keeps words only.
- Words typed for a new agent or thread are no longer lost when you look at another session: they wait, for up to eight new agents at once, and come back when you return to start that same one. Leaving words for a ninth, or words past 1 MiB, is refused with a sentence until you send, stash, clear or shorten them. The first Ctrl-C of a quit names the new agents and threads whose words would be lost, and `/new` or `/thread` back to one keeps them; closing the terminal window still loses them.
- The terminal no longer moves you to another session when one you closed with `/done` or `/quit` finishes closing, if you had gone on to another session or started typing for a new agent or thread meanwhile.
- A view grouped by state, the default one included, lists an agent that asks or is stuck once, under NEEDS YOU with its helpers beneath it, instead of again in an Asking or Stuck group below; the overview shows those agents as its first panel.
- Ctrl-N and Ctrl-P select the helpers of an agent opened beside the agents list, instead of saying there is no other child.
- The agents list's last line no longer says Left opens the overview, since Left there moves to the parent row; it names F3, and the keys of whichever list actions are bound.
- The status stream always opens with its `agents` line, as [Scripting](docs/scripting.md) says; a line about a paired server's agent or a delivery could come first, so a script reading only the first line sometimes found no agents in it.
- A question from an agent with a blank line in it no longer crashes the terminal app.
- The context gauge, folded to eight columns, shows a rebuild threshold such as 0.57 as 57 instead of "56.".
- `razor --agents` opens beside the conversation you last wrote in, instead of whichever agent last did any work, which could be someone else's busy agent.
- When a session you closed with `/done` or `/quit` beside the agents list finishes closing, a helper goes back to its parent and any other session to the next top-level agent in the list, never to another agent's helper; with none, the closed session stays on screen. This also works when the list has already moved the closed session to Earlier, which used to send you to the top of the list.
- Quitting the terminal beside the agents list names the session on screen in its last line, instead of one you had opened earlier.
- The second and later lines of a quit warning, such as the one naming a new agent's unsent words, start under its first line instead of a column to the left.
- Opening a session from Go to unfolds what hides it in the agents list, Earlier included for a closed one, and selects its row, instead of leaving no row selected.
- `razor config get voice.<field>` on a server whose `[server] shared` names another reads that server's value, and `set` and `unset` there say which server keeps the voice settings, instead of "Use the voice settings owner shown in status."
- A panel's last line, such as `/help`'s or `/keys`'s, and the Go to and `/mcp` panels' leave out the hint of a key your settings unbind, instead of saying "unbound".
- The agents list's servers line names whose usage window it shows, as in `work 7-day 97%`, since it is the fullest window on any paired server and may not be the account your conversation uses.
- Each reply's name line in the transcript says the model that wrote it. Switching models no longer relabels every earlier reply with the new model, and words sent with a model change that join a running turn no longer relabel that turn's replies; replies from before this release still show the session's current model.
- Claude agents no longer take the line Claude Code adds after reading a large image, `[Image: original …, displayed at …]`, for a message from you: their prompt says it is the tool's scale note.
- A helper whose turn failed or was interrupted reads `▲ error` under its parent in the agents list and wears the red `▲` in its parent's overview tile, as its own row does, instead of `idle`. An agent that has finished or closed no longer shows as an error because its last turn failed.
- With motion off, or the terminal in the background, an age under a minute in the agents list, the overview and the status pane's inbox reads `<1m` and changes at the minute, instead of counting seconds and redrawing the screen every second.

## 0.2.1 (6 November 2026)

### New

- Models behind any API key. A `[providers.<name>]` table says where a provider's models are reached (`format`, `base_url`, `key`, `models`), and its models are named `<name>/<id>`. Keys go in `~/.razor/keys.toml`, which only you can read, and agents' shells never see them. `razor setup` offers an API key beside the Claude and ChatGPT sign-ins, so a fresh install no longer needs a subscription, and `razor doctor` sends your default model one short test request ([Providers](docs/configuration.md#providers)).
- `provider_only = true` keeps Razor itself to the providers you named: no sign-ins, pairing, automatic updates, Razor's own web and voice services, or MCP servers a project's files bring. MCP servers you add yourself stay, and so does `razor update` when you type it ([Security](docs/security.md#contacting-only-your-model-provider)).
- A top-level agent can start a new top-level session for you, on this machine or on a paired server, with the model and effort it chooses.
- Image generation is on by default with a ChatGPT sign-in, and agents on other models are told to hand image work to a GPT helper. `[profiles.codex] image_gen = false` turns it off.
- The `razor` starter skill, replacing `razor-settings`: agents use it to change Razor's settings for you, add API keys and providers, add MCP servers, tools and skills, pair machines and phones, and diagnose and fix Razor itself.
- A new agents overview: agents that need you come first, each working agent gets a tile showing what it is doing now, and helpers sit under their parent. The agents list beside the transcript is redrawn to match.
- Scripts and apps can follow a session's events with `follow=true` without counting as you looking at it, so a dashboard watching every agent does not silence finished-turn notifications ([Scripting](docs/scripting.md)).

### Changed

- **Moving from 0.2.0 with your own model rows or an OpenAI key file.** A `[models."…"]` row no longer holds `base_url`, `key` or `id`: put them in a `[providers.<name>]` table as `base_url`, `key` and `models`, and name the model `<name>/<id>`. `~/.razor/key` is no longer read: put that key in `~/.razor/keys.toml` as `OPENAI_API_KEY = "…"` (`chmod 600` the file) and use the model `openai/<id>`. A settings file with an old row is refused and the server will not start until you move it; the refusal and `razor doctor` say what to change. Run `razor doctor` after updating.
- Background commands and `monitor` jobs no longer stop after 30 minutes or two hours: they run until they finish or are stopped, unless the agent sets a timeout. A foreground command that outlives its wait keeps running in the background.
- Catch-up summaries are written by the session's own model, through its own sign-in or provider, instead of always through Claude.
- Live calls are quieter. The voice speaks at a relaxed pace and passes on news that matters rather than every step. When the line goes quiet it says the agent is still working after a minute, not after 7 seconds, and an idle call ends after 15 minutes instead of 3.
- In the agents list, Space folds and unfolds a parent's helpers; the clickable fold mark is gone.
- Agents operate desktop apps with Cua Driver instead of agent-desktop. Razor ships Cua Driver 0.40.6 and runs its background program for agents on a Mac where Razor has Accessibility, or on Linux when the server has a display; it stops with the server. Razor turns off Cua Driver's usage reporting and update check. Cua Driver tries to work without taking over your screen but does not always manage it, so agents are told to say so before a desktop task. On a Mac, Cua Driver keeps the display awake until ten minutes after an agent's last desktop call, because it cannot work while the Mac is locked. The starter skill `cua-driver` replaces `agent-desktop`, and `razor doctor`'s Desktop line says whether the background program answers ([Browser, voice and search](docs/browser-voice-search.md#desktop-apps)).
- Every release ships the latest stable agent-browser and the newest Cua Driver release published before it, though every Cua Driver release is marked a prerelease; this one has agent-browser 0.41.2 and Cua Driver 0.40.6.
- A server waiting for the answer to its own question no longer counts as you looking at the session.

### Fixed

- A session with a long call or meeting recording no longer shows a blank transcript with only "earlier items" until you scroll up, and a followed transcript keeps drawing new replies past the meeting's lines.
- Dragging the agents list's edge works again where a row used to cover it.
- Attached images no longer show their file path in brackets in your view of the conversation.
- The new-agent chooser finds every project and names it by its folder.

## 0.2.0 (6 November 2026)

### New

- `razor update` installs the latest release. A release install also checks when its server starts and once a day, installs a new release in the background without interrupting running sessions, and shows a one-line notice to run `razor restart`; `release_updates = false` turns the background check off. An install of 0.1.0 updates once with the install one-liner first.
- Large images you attach are resized to fit the model's limit instead of being refused; your original stays on your machine.
- Agents can operate desktop apps. agent-desktop now ships with Razor beside agent-browser and reads and operates apps through the system's accessibility interface, and Razor's prompt now tells agents about both programs. On a Mac, `razor doctor` offers to ask macOS for the Accessibility and Screen Recording permissions; nothing is on until you turn Razor on in System Settings ([Browser, voice and search](docs/browser-voice-search.md#desktop-apps)).
- Pictures in the transcript: the ones you attach, and the ones Razor's own tools return to an agent, such as an image file a GPT agent reads, a generated image or an MCP server's screenshot. They are sharp in terminals that speak the Kitty graphics protocol, such as Kitty, Ghostty and recent iTerm2, and drawn in coloured blocks elsewhere.
- A full-screen overview of every agent: what each is for, what it is doing now, any question it is waiting on, and its helpers. Press Left twice at the empty composer, or F3.
- Go to (`/goto`): find any agent on any connected machine, or search your past conversations, and open it.
- Keys in the style of tmux: with an empty draft, press backtick or Ctrl-B, then a key, to switch projects and agents, open a helper's split, rename or close a session, or step through replies to quote, copy or read one in your own editor. The prefix and `?` list every key. Left and Right move between a session, the agents list and the overview; panels scroll with Vim keys, and `/` searches `/keys`, `/help` and `/tasks` ([Terminal keys](docs/configuration.md#terminal-keys)).
- With words in the draft, Ctrl-C empties it and undo brings them back; Ctrl-S sets the draft aside and brings it back later.
- Suggested next messages, off by default: with `[ui] suggestions = true`, a reply may end with a suggestion for your next message, which Tab puts in your draft. It uses a few extra tokens and no extra request.
- `razor config get`, `set`, `unset` and `path` read and change settings from the shell ([Change a setting](docs/configuration.md#change-a-setting)).
- Simpler pairing over Tailscale: `razor setup` fills in this server's name and Tailscale address, `razor devices find` lists the other Razor servers on your tailnet with the command that pairs each, and the other machine confirms with one command ([More machines](docs/machines.md)).
- A terminal without a local server: a `[remote]` section lets `razor` on one machine open sessions that live on another ([Configuration](docs/configuration.md)).
- The new-agent chooser lists your projects, including the folders you have worked in on paired servers.
- Your own skills in `~/.agents/skills`, `~/.claude/skills` and `~/.codex/skills`, where Codex and Claude Code keep them, are available to every agent.
- Installed skills update daily: clean Git checkouts move forward, skills from the `skills` command-line installer are reinstalled, and starter skills that follow an upstream project get its newer copies. `skill_updates = false` turns this off ([The system prompt and skills](docs/configuration.md#the-system-prompt-and-skills)).
- Sixteen more starter skills: for designing, changing, repairing and reviewing code, questioning a design, honest reporting, writing documents for agents, questioning a plan, improving a measured number, review by another model family, prompting GPT, writing an agent's persona, Claude Code goals, frontend design (impeccable), desktop apps, and setting up always-on agents.
- Agents are reminded to bring tasks, decisions and the project's state note up to date before an idle handover and after two helpers report back.
- `/background` and `/exit` leave the terminal app as `/detach` does, with the session still running, to resume later; `/end` still ends it. `[ui] quit = "end"` makes Ctrl-C twice end the session instead of leaving it running.

### Changed

- Every release ships the latest stable agent-browser and agent-desktop; this one has agent-browser 0.41.2 and agent-desktop 1.2.0.
- Each agent gets a browser of its own without naming one: Razor sets `AGENT_BROWSER_SESSION` to the session's id in every agent's shell.
- The agents list shows each agent's goal and the command or tool it is running, indents helpers under their parents, and has a ‹ at its top right that closes it.
- A settings file that names an unknown setting, such as a misspelled key, is now refused whole, like one that does not parse. A running server keeps that file's last good settings and names the problem in the status pane and `server.log`; a server whose own file is refused does not start. Run `razor doctor` after updating to check that your settings load.
- `[ui] blocks` defaults to `"auto"`, so the workshop scene and the clock use half blocks inside tmux, whose width tables can garble octants.
- The terminal key action `line_start.list` is now `line_start.outward`; a setting with the old name is refused.
- A `[claude] sign_in` command now runs with the conversation's session id in `RAZOR_SESSION`, so it can choose an account per session.
- `razor keys` and the docs name the permissions a restricted ElevenLabs key needs: Text to Speech and Voices (read).

### Fixed

- A GPT conversation that grows past the request size limit rebuilds its context from the record instead of stopping, and long conversations with many pictures send only the newest pictures, leaving older ones on disk for the agent to read again.
- When Claude refuses an account because its organization turned off subscription access, that conversation's sign-in is dropped and the next turn signs in again, without a server restart.
- Over SSH, read-aloud says the audio would play on the other machine instead of playing nothing silently.
- The speech program explains a Python without working SSL support and gives the setting that fixes it.
- After a read-aloud failure, Ctrl-Shift-C copies the error, and a message typed afterwards sends normally.
- `razor setup` reads your answer correctly when an SSH terminal sends stray escape sequences or backspaces.
- Typing `/` in a brand-new session lists its skills before the first message.
- `razor --print` no longer misses the first words of a fast reply.
- Installing an update moves the link to the current version in one step, so a `razor` command run during the install never finds the link missing.
- A terminal app whose settings fail to load starts the local server, which writes the reason to `server.log`.

## 0.1.0 (5 November 2026)

The first public release, for Linux (x86_64 and arm64) and Macs with Apple silicon.

### New

- An agent harness that runs Claude through your Claude subscription or an Anthropic Console account, GPT through your ChatGPT sign-in or an OpenAI API key, and any model behind an OpenAI-compatible chat endpoint.
- Conversations run on a server, so they keep going after you close the terminal, can be watched and steered from another terminal or machine, and reopen with `razor --continue` or `razor --resume`.
- When a conversation's context fills, the agent writes a short note and continues in a fresh context with your latest requests word for word; everything earlier stays in the record for it to look up.
- Helpers that work on their own git branches and report back, then are merged or discarded.
- Always-on agents that wake on a schedule in their own folders, with their own memory.
- Memory for each project: a note on where the work stands, your decisions in your own words, facts and tasks.
- Voice: replies read aloud, voice notes you record, and short spoken notes from agents.
- A real browser through agent-browser, which ships with Razor, and web search through Exa, Parallel or Firecrawl.
- Pairing the Razor servers on several machines over Tailscale, with one list of every agent.
- MCP servers, your own scripts as tools, plugins that can change or refuse what agents do, and `razor --print` and a local API for scripts.
