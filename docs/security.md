# Security

Razor's agents run commands as you, with your files, your network and your credentials. Razor does not sandbox them. It keeps its own keys out of what agents see by accident, refuses two kinds of dangerous command, and on the network answers only the devices you paired. Decide what you let an agent do the way you would for a person you give a shell to.

## What the server exposes

The server listens on a Unix socket in its home, `~/.razor/server.sock`, and every request there must carry a key: the local key in `~/.razor/device.key`, readable only by you, or the key of a program you enrolled with `razor devices add <name> --key`. `GET /v1/mcp/callback` is exempt, where the browser returns from an MCP server's sign-in and cannot carry a key; it finishes only a sign-in the server is waiting on, matched by that sign-in's secret `state` value. Every other operation requires a key. Machine-settings mutations, `POST /v1/mcp` (including `list`) and `POST /v1/residents/{name}/try` follow the machine-settings operator gate: paired servers are always refused, and on a server with `[people]` only the local administration key is allowed.

Paired servers and the phone and Mac apps reach it through its network endpoint, over connections encrypted end to end and authenticated by each device's own key ([More machines](machines.md)). A connection from a key that is not enrolled is closed before it reaches Razor's API, though a stranger the admission hook rejects has already been sent this server's direct addresses, and no key or password crosses the network after pairing. Pairing answers a stranger only while a code from `razor devices add` is outstanding, and only with that code's secret; the code works once and expires after ten minutes. A server you made a shared push service also takes alerts, and nothing else, from whoever has a password you gave under `[push.people]`. Nothing on the network speaks plain HTTP to Razor. The endpoint also asks the router to forward a UDP port and keeps a connection to a relay, iroh's public ones unless you name your own ([Running your own relay](relay.md)); a relay sees which keys connect, from where, how much they send and the protocol name, never the contents of what they send. With `provider_only` the server opens no network endpoint at all.

A paired server can start and steer work here, so pair only machines you trust as you trust this one. What a server passes along for you is narrower, each forwarded once and never relayed onward: session operations on the other server (including files, previews, images, speech, recap, project, marks, deliveries, local-site tunnels and Folio taps), plus `?server=<name>` requests for listing or starting sessions, listing agents, models, repositories, the projects a goal can go in, deleted sessions and skills, ledger queries, notifications, search, capture, routes, `POST /v1/mcp`, `PUT /v1/voice/activity` and terminal broadcasts. The receiving server still applies its own checks to a paired caller, refusing `POST /v1/mcp`, reading or saving a route, copying a chat into a channel, and deleting, restoring, erasing or rating a session. `GET /v1/search`, `GET /v1/deliveries` and `GET /v1/status` answer a paired server or a caller carrying the hop header with this server's own data only (`/v1/status` omits other pairs' server lines, task lines and layout rows, and `/v1/search` refuses an addressed `session`), and `/v1/views` and `PUT /v1/voice/activity` refuse to relay onward for such a caller. Agents read a paired server's terminal broadcast as the person's word, attributed to that server's terminal. `razor devices remove <name>` removes a device at once and closes its connections.

A one-way pair, `razor devices join <name> --one-way` ([More machines](machines.md#pair-one-way)), is for two servers without configured people. The joined server must trust the joining server with the authority of an ordinary paired server; it gets no reciprocal authority. The server that joins keeps the other's key only to call it. Its device entry says so, and admission enforces it: an incoming Razor API connection made with that key is closed before it reaches the API, as an unknown key's is, and a request arriving with that key finds no enrollment. The other server admits the joining server as a server, not as a named person. Remove the pair on both machines before changing direction. Removal clears the device's push registration and session follows; a push already handed to a provider cannot be recalled.

| | The server that joined one-way | The server it joined |
| --- | --- | --- |
| Its key on the other server | The same authority as an ordinary pair | Refused at admission |
| The other's sessions, questions and deliveries | Listed, opened, steered, answered and stopped | Not listed; a request is refused |
| Sessions and helpers on the other | Started, continued, stopped and settled, by you and by agents | Refused |
| The other's top-level sessions | Closed by your top-level agents with `agent` `close`, under the other's guard | Refused |
| Mail, notices and `/broadcast` to the other | Sent | Refused, or the other is left out |
| Search of the other's conversations | Yes | No |
| The other's sessions in the nightly pass | Read, for your own sessions of a shared project | Never read |
| `[server] shared` naming the other | Works | Does not; `razor doctor` says so |

What the joined server can still put on the joining one is what the joining one asks it for: the rows, questions, deliveries and conversation text its terminal app shows, search results, and the reports of helpers it started there, which their parent agents read as reports. Treat that text as written on the other server, by its people and agents. The other server also knows the joining one's network key and relays, and a relay sees that the two connect. The refusal lives in the joining server's `devices.json`: anyone who can edit that file, or run `razor devices` commands on that machine, can pair the two ordinarily again, and a release older than one-way pairing ignores the mark, so remove the pair before going back to one.

On a server with configured people, a direct device's enrollment may name one of them. Its inputs and answers keep that id and the display name at the time of recording; a request body cannot choose a different person. A server pair has no person authority, even if an old enrollment names one. A server with configured people therefore has no pair with another server: pairing is refused while `[people]` is set, and `[people]` is not loaded while a pair exists, so a person named on a shared server cannot read or steer another server's sessions through it ([More machines](machines.md#2-the-phone-and-mac-apps)). A person's enrollment needs a separate key; the local administration key is refused when a person is supplied. A device enrolled for a person is refused while that person is not in `[people]`, and its open streams end. Only a named direct device may read or write a channel's aside log. [Enrollment authority follows the authenticated device](design/people.md#names-and-shared-authority); creating a pairing code still requires the local administration key.

A shared chat's agent can use a board only while everyone who can read the chat can also read the board, and what the agent says stays readable to whoever can read the chat later. Tagged [board facts](design/canvas.md#standalone-boards), such as attachment titles, crops, and canvas tool results, still require current board access when read back. Going back to the Razor before 2.0, which has no such check, leaves them out of what 2.0 writes in the older chat's record and saved transcript when more than one person is configured, and says the Razor 2.0 copy still has them.

## Where keys live

| What | Where |
| --- | --- |
| API keys you save with Razor: providers' from setup, web and voice from `razor keys` | `~/.razor/keys.toml`, mode 0600 |
| ChatGPT sign-in | `~/.razor/auth.json` for the server or `~/.razor/people/<id>/auth.json` for a named person, mode 0600 |
| Claude sign-in | Claude Code's own store: its default directory for the server, or `~/.razor/people/<id>/claude/` for a named person; on macOS the login Keychain holds the credential for each directory |
| MCP servers' sign-in tokens | `~/.razor/mcp-auth.json`, mode 0600 |
| The local key, enrolled devices and paired servers | `~/.razor/device.key` and `~/.razor/devices.json`, mode 0600 |
| Cyber sign-ins for the server | `~/.razor/cyber/` |
| The terminal app's own key, once `/enroll` has joined it to a server | `~/.config/razor/terminals/` (under `XDG_CONFIG_HOME` if you set it), mode 0600; the server keeps only its SHA-256 |
| This server's network key | `~/.razor/node.key`, mode 0600 |
| Keys you export instead | The server's environment, under the names their providers give |

A request still being received when a person is removed is refused; one already fully received may still complete. Removing a person from `[people]` keeps their sign-in files so that adding them back restores access. To delete the files, run `rm -r ~/.razor/people/<id>`, replacing `<id>` with their id. On macOS this leaves their Claude credential in the login Keychain; removing that item is not covered here.

No setting needs a key's value: a provider names the variable that holds its key, and an MCP server's headers and client secret are `{ env = … }` or `{ file = … }`. The one exception is an MCP program's `env` table, which is passed to the program as written, so a value put there sits in the file. `razor doctor` says which sign-ins and web keys are present and never prints one.

## A key for one project's tasks

Enroll a script with `razor devices add <name> --key <key> --program <project root>` rather than giving it a device or administration key. Its own bearer key opens only task reads and limited writes, and a small session-state read, in that project, and it can record what the program checked there. It cannot speak or approve anything as a person. Pairing does not carry the grant; remove a program with the local administration key to revoke it. See [Scripting](scripting.md#give-a-local-program-access-to-one-projects-tasks).

This is an API boundary, not a boundary against the server's OS user. A private task list trusts local files. On a shared list, Razor signs task edits and comments with the writing server's network key. The API reports a writer only when it can verify that server's signature for this store and task. Programs are local to their server. A paired server can identify the person, agent or channel it recorded, but it cannot approve anything on this server. A bound answer still requires the live local record.

Razor checks the current pairing keys even when the other machine is asleep. Only a unique server id on a pair admitted here counts. A mail-only pair or one that only lets this server reach out does not count. Removing a pair or changing its key stops verification of its old signatures. With invalid settings, Razor does not trust peer signatures. With `provider_only` on, shared writes are unsigned and shared reads report no writers.

Anyone who can push to the Git remote can still delete a record or restore a whole older version. A valid signature on the latest task edit says that server wrote the resulting task, not that it checked every earlier change. A later signed edit can carry forward changes made by hand. Filing, progress and closing have separate signatures. A paired server can replay another server's earlier task stamp for the same task in a later signed edit. If the latest edit cannot be verified, Razor withholds even those earlier task writers. Comments verify independently. Treat display names, claims and timestamps as data, not permission.

## What agents can run

An agent's shell is bash, as your user, in the session's folder. It starts from the server's environment minus the web and voice keys, every name `keys.toml` lists, `FIREWORKS_API_KEY` and Claude's sign-in variables (`EXA_API_KEY`, `PARALLEL_API_KEY`, `FIRECRAWL_API_KEY`, `ELEVENLABS_API_KEY`, `FIREWORKS_API_KEY`, `CLAUDE_CODE_OAUTH_TOKEN`, `ANTHROPIC_API_KEY` and `ANTHROPIC_AUTH_TOKEN`), so a command that prints its environment does not put them in the record. MCP servers, script tools, and the git and checks that Razor runs in a project start the same way. That is protection against accidents, not against an agent that sets out to read a file: anything your user can read, an agent can read, `keys.toml` included. Keys you export for other models and do not list in `keys.toml`, such as `GEMINI_API_KEY`, stay in agents' environments except on Antigravity sessions, whose tool environment also drops the shipped provider keys, Google's OAuth-bypass variables (`GEMINI_API_KEY`, `GOOGLE_API_KEY`, `GOOGLE_APPLICATION_CREDENTIALS`, `AGY_ADC_AUTH`) and, on managed sign-ins, `AGY_*`, `GEMINI_HOME`, `GEMINI_DIR` and `GOOGLE_CLOUD_PROJECT`, matching `agy`. When a session's tool environment changes, any stdio MCP server whose effective environment (the session environment with the server's own config `env` overrides applied) differs from its launch environment restarts at once with the new environment, including servers in `failed` or `needs_sign_in`; calls already running finish on the old process before it exits, and new calls wait for the replacement. HTTP servers, unaffected stdio servers, and already-running bash jobs keep running. The server also sets `RIPGREP_THREADS=4` unless its own environment sets it, so each search by ripgrep 16 or later, Razor's bundled `rg`, uses four threads by default in place of ripgrep's own choice, which was twelve on a 24-core server.

Razor checks command text before it runs. The deletion guard is off unless you turn it on with `razor config set guards.delete true`:

| Refused | What counts | Setting |
| --- | --- | --- |
| A kill by pattern | `pkill`, `killall`, `kill -1`, or `kill` fed by `pgrep` or `pidof`. A plain `pkill` whose pattern matches the session's own running jobs stops those jobs instead. | Always on |
| Deleting what the session did not create | `rm`, `rmdir`, `unlink`, `shred`, `find -delete`, `find -exec rm`, `git clean` without `-n`, or a patch's Delete File, aimed at a file that existed before the session started or whose creation time the filesystem does not record, or at a path written with a wildcard, a variable or a command substitution | Off by default; `[guards] delete = true` in your own file or a pack (a folder of default settings, such as the starter pack Razor ships) |
| A command that crosses one of your hard lines | A command, or text typed into a terminal, that begins with one of the line's spellings, also inside `$( )`, `bash -c` or `eval`. Razor asks you; your Yes from an enrolled device admits exactly that call once within three hours. A helper is refused and must ask its parent. | `[[lines]]` in your own file or a pack |

An unquoted `~` or `~/` resolves to the server user's home; `~user` is refused, as is an unquoted tilde when the command text contains `HOME=`. For an unresolved path, a refusal tells the agent only to write the path in full. For a file older than the session or of unknown age, it tells the agent to tell you that you can delete it, or turn this guard off with `razor config set guards.delete false`.

Both checks are best effort, not a sandbox. The check sees through `sudo`, `env`, `nohup`, `timeout` and similar wrappers, but a program an agent runs can still kill or delete whatever you could, a command can be written in ways the check does not see, and script tools' commands are not checked. Plugins can refuse more under their own rules ([Configuration](configuration.md#plugins)).

## Updates

Razor installs an update, by itself or when you type `razor update`, only if it carries a signature of Razor's maker. The key for it is kept apart from GitHub and from the machines Razor is built on, so somebody who gets into either cannot send you a program of their own as an update. Releases since 2.0 are checked this way, starting with the first update after it. The first install, like the step from 0.18.1 or older to 2.0, trusts GitHub and the encrypted connection to it. The npm packages Razor needs are fixed by checksum in the signed archive ([how it works](design/release.md#signed-releases)).

## Contacting only your model provider

`provider_only = true` in your own file ([Configuration](configuration.md#providers)), which setup's "Contact nothing but your model provider?" sets, is for a work machine whose only model access is, say, a company's AI gateway: Razor itself then reaches only the providers named under `[providers]` in your settings, and refuses the rest with a sentence naming the setting.

- A session runs only on a model of a provider with a `[providers]` table; Claude's and ChatGPT's own sign-ins never count. A default model on no such provider is a settings error, which `razor doctor` and the server's start report.
- Razor opens no network endpoint, so it neither pairs with other Razor servers or apps nor connects to those it is already paired with.
- No release or skill updates are downloaded unless you run `razor update` yourself, nor the model for search by meaning, and setup does not download the browser.
- Razor's own web tools (`search`, `fetch`, `answer`), Claude Code's WebFetch, which fetches pages from this machine, the speech and transcription programs, the phone's live calls and the video watcher are off. A model's own web search, which runs inside its provider, stays.
- MCP servers you add yourself, in your own file or a project's private `.razor/config.local.toml`, still start. Those a project's shared settings bring do not: its `.razor/config.toml`, and a `.razor/config.local.toml` that git tracks. `razor mcp list` says how to add one yourself.
- Claude Code, on a provider's Anthropic-format endpoint, is asked to send nothing to Anthropic beyond that endpoint.

It covers what Razor does by itself. What you configured yourself stays on, and where it reaches is yours to judge: MCP servers you added, the `notify` and `ask` programs, `[push]` to Apple's push service, a project's `[tasks] remote`, the Post watch when Post is installed, plugins and script tools, and the commands agents run, since a shell command can reach anything this machine can and only a firewall governs that. Razor's Cua Driver program for desktop apps stays on too, contacting nothing on its own: Razor runs it, and doctor's check of it, with `CUA_DRIVER_RS_TELEMETRY_ENABLED=false` and `CUA_DRIVER_RS_UPDATE_CHECK=false`, which turn off its usage reporting and its update check, and agents' shells get the same two settings.

## Screen and control on macOS

The shipped Cua Driver program (`cua-driver`) can read and operate desktop apps through accessibility and take screenshots; the server runs its background program as its own child, so it acts with Razor's permissions, and only once Razor has Accessibility. Turning on Razor under Accessibility (Device Control and Data Access on macOS 27.0–27.2) and Screen & System Audio Recording lets every agent on that Mac, in every Razor home, see the screen and control the computer: read any window, type, click and answer dialogs as you. macOS gives the permission to the Developer ID signed Razor.app that the background service starts first. Updates keep its path and signing identity, and source previews reuse it when available. A source build alone cannot request these permissions. Leave both off unless you want agents to do that. `razor doctor` says whether the running server has them and, in a terminal, offers to ask macOS for them, which only puts Razor in both lists; nothing is on until you turn it on, and turning Razor off in System Settings takes them back.

## Opening an untrusted repository

Opening a session in a repository starts the MCP servers its settings name, without asking (with `provider_only` on, none that git tracks), so only open sessions in repositories you trust, as you would only run their build scripts if you trusted them. A repository's Razor settings are `.razor/config.toml` and `.razor/config.local.toml` at its root. The second is meant to be your own, so one that git tracks counts as shared and may set no more than the first. Razor can tell only by git: in a folder that came another way, such as an unpacked archive, it takes that file for yours.

What a repository can do when you open a session in it:

- start MCP servers: programs, named in its settings, that run as you as soon as the session opens;
- add script tools, commands an agent can choose to call;
- steer the agent through its `AGENTS.md` and `CLAUDE.md` files, at the root and in each folder down to the session's, which go into every conversation's opening;
- add skills, in its `.agents/skills` and `.claude/skills` folders, which every conversation's opening lists;
- change project-level settings such as the model, the web providers and the helper limits.

What it cannot do: set anything about you or the machine, such as the server, plugins, guards or the notification programs ([the full list](configuration.md#what-only-your-own-file-may-set)), or say where the project's tasks and memory are kept.

To look before you open one, read its settings and instructions, and list its skills:

```sh
cat .razor/config.toml .razor/config.local.toml 2>/dev/null
find . -name AGENTS.md -o -name CLAUDE.md
ls .agents/skills .claude/skills 2>/dev/null
```

## What agents read and what they show you

Agents read web pages, mail and other people's files, and they show you pages, visuals and sites that may hold some of it.

Razor tells the agent who wrote each message: you, a program, a mail's sender, a watch or another agent. That helps it judge what it reads. It is no wall: an agent that is misled by something it read can do whatever an agent can do.

In Razor's apps:

- A page or visual from an agent has no network and none of the app's functions. A page on a question can propose an answer; you see its words and send them yourself. A press on a visual's button sends that button's words to the agent as yours.
- A site on `localhost` that an agent delivers reaches that one port of the machine it runs on and none of the others.
- A link opens only when you press it. From a page or a delivered site, the app names the host and asks first. A link in a message or a visual opens at once, and its words need not say where it goes.

## Meeting wake words

A meeting wake word can come from any speaker. Transcript speaker labels are untrusted, not verified identities; the wake prompt tells the agent to ask the person before acting outside the session.

## Cyber approval

Only a directly enrolled device can start a top-level cyber session, turn it on, or approve a helper. This is a tripwire, not a lock: agents running as your OS user can read enrolled keys in `devices.json` and cyber sign-ins, or enroll keys with the operator credential, and agent rules forbid using those privileges to impersonate a person. A paired server is trusted like the operator credential when it starts a remote helper: the receiving server trusts its cyber and approval flags.

Razor never re-runs a refusal by itself, and it turns off Claude Code's own retry of a refused turn, on the same model or a fallback one, for every category, in conversations and in one-shot answers such as recaps and standups. Claude Code applies the `env` of some of its own files over Razor's, so when a conversation opens, an answer starts or Razor checks Claude Code's sign-in, Razor reads the files that Claude Code would use, at the paths it would find them: its local managed settings, and the `.claude.json`, `.config.json` and cached `remote-settings.json` its `CLAUDE_CONFIG_DIR` or home folder points to. If one cannot be read, or its `env` sets either switch to anything but JSON `true` or `1`, `true`, `yes` or `on`, Razor opens no conversation and starts no answer, and says which file and what to change. It does not see Mac configuration profiles, Windows registry policy, server-managed settings Claude Code has not cached, an organization sign-in's cached settings, or a change made after a conversation opened. Only an eligible cyber refusal offers a re-run; a refusal in any other category stays refused. For a cyber refusal Razor asks, naming the project and the models on offer; only a directly enrolled device's option answer starts the one re-run, and a newer turn closes an older question. Razor leaves a refused turn out of the conversation the agent carries on in, and off every [page](concepts.md#when-the-context-fills) a fresh conversation opens with. Razor's own readers of the session leave out the turn and the messages it read too: recaps, standups, nightly memory passes, copies of a session, the opening context of a voice call, a video watcher's brief, and what `query`, search, citations and channel marks return. The transcript still shows you the whole turn, and an agent with a shell can still read the ledger's file itself. It does not undo what the turn already did before the refusal: files it wrote, which `git status` then lists; helpers it briefed, whose names and status stay in later context; jobs still running; mail it sent; memory and tasks it wrote; and a fork taken during the turn. Messages and news the refused turn already read stay read: Razor does not send them to the agent again, and only an approved cyber re-run replays them.

## Voice calls

A live call's sound, and its camera's pictures while the camera is on, go straight from the device to OpenAI, which sees the device's address. Razor sends OpenAI the chat's newest words when the call begins and then the agent's replies, from a private chat too, and asks it to store nothing. The words of the call are kept in the chat's record, its sound is not. Everyone let in on the server calls on the server's key, within `voice.call_daily_dollars`, which only whoever runs the server can change. Razor can count only a call whose app stays joined to it, so a monthly budget on the key at OpenAI is the hard stop.

## Push notifications

Alerts sent through Apple (APNs), Google (FCM), or a shared push service carry only validated ids (server id, session and top-level session ids or channel id, entry number, and up to 50 open question ids), kind, sound, interruption level and a fixed generic fallback line (such as `"An agent has a question"` or `"Someone mentioned you"`, plus quiet-hours counts). They never carry a session display name, server label, channel author, channel message text or agent words; resident and channel ids can themselves be names. When the phone can reach your server over its encrypted connection, the app replaces the fallback with the live name and words; offline alerts stay generic, and channel mentions stay `"Someone mentioned you"` until the app fetches channel text over the encrypted pairing. The shared push service forwards an alert only when its `server` id is listed under the authenticated caller's `[push.people.<name>].servers`, stopping one password holder from attributing notifications to a machine outside that password's `servers` list.

Followed-session updates (Apple Live Activities and Android follow updates) are sent directly only, never through a shared push service, and carry state, reason, `headline` (up to 200 characters), `waiting_on` (up to 120 characters), avatar and children's states.

## Reports to the makers of Razor

A report about Razor leaves this server only when a person sends it. What an agent writes with `razor report` waits until someone presses Send on an enrolled device, on a question that shows every word that will go; the server's own key, which agents use, cannot press it. What a person writes in an app goes when they press Send there. Along go Razor's version, the operating system, the processor type and, from an app, that app's name and version. A picture goes only if the person added it, with its place and camera data removed. No name, address, chat, file or log is added.

It goes to the address in `[reports] to` and nowhere else; unless you change it, that is `https://reports.treygoff.com`, which the makers of Razor run. With it empty, or with `provider_only` on, nothing goes, and a server that never sent a report never calls it. The makers of Razor read reports with the help of a language model, and a backup may keep a deleted one for up to 30 days, so leave out what must not be read. While a report is open Razor asks that address what became of it, once an hour at first and later once a day, and shows the answer as text from outside, never to an agent as an order. An agent in a private chat cannot write one, nor can one on a server that several people share, where everyone can read every chat; what you write there in an app is shown to you alone ([Reports](design/reports.md)).

## What is kept on disk

On a server that several people share, every agent runs as the same user, whoever it works for. Any agent there can read every channel's log, asides included, and every session's lines in the ledger in the server's home. What Razor keeps from an agent is what it hands the agent itself (its context, tool results and channel reads); that is not a wall against an agent reading files. Share a server only with people whose agents you would trust with all of it, and keep private work on a server of your own.

Razor's journal and ledger, `~/.razor/journal/` and `~/.razor/ledger-<n>.db`, hold every conversation unencrypted: your messages, the agents' replies, every command and its output. Private sessions are under `~/.razor/private/`, unencrypted too, and command output and attached files are in `~/.razor/chats/<id>/`. The ledger and memory files are written with your account's default file permissions, which on many systems let other users read them, so Razor makes its home readable only by you (mode 0700) when it creates it. A home that already existed keeps its mode; on a machine other people can log in to, check it with `ls -ld ~/.razor` and make it private with:

```sh
chmod 700 ~/.razor
```

Razor's server, whose memory holds keys and conversations, asks the system at its start to keep nothing of it after a crash, so `coredumpctl` lists no such crash. What agents and you run through Razor is kept as your system has it. Where Linux's hard limit for core dumps is 0, a program such as systemd-coredump is still told of the crash. It gets none of the server's memory, only what the processor's registers held at that moment and the environment the server was started with.

When an agent types a password into an interactive program, it can send it from a file so that the password never enters the ledger; what the program prints back is kept as usual.

A server that keeps a [copy of another's chats](machines.md#keep-a-copy-of-each-others-chats) holds them unencrypted too, under `~/.razor/copies/`; private chats, erased ones and withdrawn messages are never in it. A paired server without that switch reads your sessions only through this one. `razor why` and `razor receipt` answer from this server's own sessions, whoever asks. Erasing a session takes its words out of the ledger, its journal, the nightly saves and the labs' own transcripts here; backups of the disk, what the model's company keeps and the small files that Google's program writes without a name in them are out of Razor's reach. A line in `server.log` about something that failed may name a session by its id, a private one too.

Razor's apps also keep on your device what they need to open at once and work without a connection: the chats and deliveries they last showed, drafts and messages still to go, recordings and meetings. An iPhone or iPad encrypts that until you first unlock it after a start. On a Mac or a Windows computer it is plain files, which any program running as you can read, so turn on the disk's own encryption (FileVault or BitLocker) for a computer that could be lost. The device's own key is always in the system's safe: the Keychain, or on Windows a file that only your account can decrypt. On an iPhone, iPad, Mac or Windows computer, an app keeps of a private chat only what you wrote or recorded there and has not been sent; one that was offline when you made the chat private still holds what it showed last until it next reaches the server. The Android app keeps the last page of a private chat it opened, like any other. The apps' own lock, behind Face ID, Touch ID or Windows Hello, hides Razor from somebody at the screen and encrypts nothing.

Signing out of a server in an app, or unpairing it, removes what the app kept from it, except meetings recorded on that device. The server still lets the device in until you remove it there with `razor devices remove <name>`; do that for a device you lost or gave away.

Making a session private takes back nothing that had left it. Razor names the memories, tasks, commits, messages and copies it knows of. It cannot know everything that was read, and it cannot make another agent forget. The git history of a shared memory still has what an always-on agent kept there before.
