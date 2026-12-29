# Configuration

Razor's settings are TOML files that it rereads when you save them; a change applies at the next turn, with the few exceptions below. Most people keep their settings in one file, `~/.razor/config.toml`, and can change them with `razor config`. API keys go in a separate file, `keys.toml`, that only you can read, and sign-ins are kept by each provider's own login.

## Change a setting

Use `razor config` from your project's folder:

```sh
razor config get ui.blocks
razor config set ui.blocks half
razor config set ui.motion false
razor config set ui.keys.global.status '["Ctrl-Y"]'
razor config unset ui.blocks
razor config path
```

`get` prints the effective value as JSON, followed by its source file or `built-in default`. File paths in values are absolute. An optional setting with no value prints `null`; a named entry that has no override reports that no value is configured. For keyboard actions without an override, `/keys` in the terminal shows the inherited keys.

`set` saves to your own file, creating it when needed. Values are TOML: booleans, numbers, quoted strings, arrays or inline tables. If a value does not parse as TOML, it becomes a string, so `half`, `high` and `15m` work without extra quotes. Shell quotes keep arrays and values with spaces together. A dotted key follows TOML syntax; quote a segment inside it if the name itself contains dots.

`unset` removes an override from the selected file, allowing the value beneath it to apply; it does not hide entries inherited from a pack. `path` prints the selected file. Add `--project` to `set`, `unset` or `path` for the shared project file, or `--local` for the private project file:

```sh
razor config set children.max 8 --project
razor config set tasks.remote origin --local
```

The same restrictions below apply to these commands. Unknown keys and invalid values are refused before saving. Comments and unrelated settings stay in the file. When changing a field inside an inherited named entry, the command may copy the entry from a lower file, preserving its written values. It never copies personal or pack settings into a shared project file, or project settings into your file. In those cases it writes only the requested field, which the loader may refuse if the entry needs other fields. These commands start no server; a running server rereads the saved file as usual. A key starting `voice.`, such as `voice.daily_characters`, is instead one of the voice settings the server keeps, outside any file, and the command asks the server ([Browser, voice and search](browser-voice-search.md#spoken-notes-from-agents) lists them).

## Where settings live

Razor reads up to four files. Each later one wins over the ones before it:

| File | What it is for |
| --- | --- |
| The pack's `config.toml` | A pack is a folder of default settings, prompt files and skills. Razor ships one, the starter pack, which a new install uses. Its file, `packs/starter/config.toml` in Razor's install folder, holds worked examples of the common optional settings as commented lines. Don't edit it: an upgrade replaces it. |
| `~/.razor/config.toml` | Your settings. With `RAZOR_HOME` set, it is `$RAZOR_HOME/config.toml`. |
| `<project>/.razor/config.toml` | A project's shared settings, at the root of its git repository (or the folder the session started in, outside git). |
| `<project>/.razor/config.local.toml` | The same project's private settings for this machine. It sits in the checkout, and an MCP server's `env` values are stored in it as written. When Razor creates it in a git checkout, as `razor mcp add` does, it adds the file once to the main checkout's `.git/info/exclude`, so it stays out of git without a change to any tracked file; Razor never edits `.gitignore`. If you create the file yourself, add it to `.git/info/exclude` or `.gitignore`: one that git tracks comes with the repository, so it counts as shared and may set only what `config.toml` beside it may. `git rm --cached .razor/config.local.toml` takes it out of git and leaves it on your disk; name it in one of those two as well, or the next `git add -A` brings it back. |

A helper working in its own worktree reads the project files of the main checkout. A folder whose `.razor` is Razor's home, such as your home folder, has no project files: its `.razor/config.toml` is your own file, read once.

## How the files combine

1. A plain value replaces the one beneath it: `model = "sonnet"` in your file wins over the pack's.
2. A table merges one level deep: `[children] max` in your file keeps the pack's `[children] job_wait`.
3. An entry with a name of its own, such as `[mcp.files]` or `[residents.scout]`, comes whole from the last file that has it. So does any table two levels down, such as `[profiles.codex]` or `[brand.avatars]`: yours replaces the pack's whole.
4. A list replaces the list beneath it and is never joined to it.

## Paths in settings

A setting that names a file or folder (`pack`, `skills`, `startup` entries, a variant, key or secret file, a resident's `cwd`) counts a relative path from the folder of the file that names it, and `~/` from your home folder. So to change the starter pack's `startup` list, copy the whole list into your file and copy the files it names (`persona.md`, `rules.md`, `code-quality.md`) beside your file. Two exceptions: a program in `ask`, `notify`, `speech`, `transcribe`, `capture` or `play` named without a `/` is looked up on `PATH`, and a plugin's relative `file` counts from Razor's home.

Commands are not rebased. An MCP server's `command` starts in the project's folder, so give it an absolute path or a program on `PATH`; a scripted tool's `command` is run by bash in the session's folder.

## What only your own file may set

Settings about you or the machine may be set only in your own file, `~/.razor/config.toml`, or in a pack, never in a project's files. A project file that sets one is ignored whole, with a message naming the file and the keys, such as `/home/you/code/app/.razor/config.toml cannot set ui; move these keys to the person's file.` `razor config`, `razor mcp` and `/mcp` refuse to change such a file and show that message; an ordinary session there says nothing. These are the settings:

- the server and models: `people`, `mail`, `server`, `release_updates`, `release_rollout`, `remote`, `network`, `providers`, `provider_only`, `visuals`, `models`, `claude`, `responses.base_url`, the whole `[sessions]` table, `call_model`, `call_effort`, [`reports`](#reports-to-the-makers-of-razor), and `home`, [`services`](#local-services), [`factory`](#a-software-factory), [`vault`, `vault_limits` and `upstreams`](#a-vault) (these last six are also refused in packs);
- what conversations start with: `presets`, `routes`, `startup`, `children.startup`, `skills`, `skill_updates`, `pack`;
- programs Razor runs for you: `ask`, `notify`, `speech`, `transcribe`, `capture`, `play`, `plugins`;
- safety: `guards`, `lines` and `desktop`;
- always-on agents and dreaming: `residents`, `memory.night`, `memory.model`, `memory.all_remote`;
- display: `brand`, `ui`;
- `shapes`, `push` and `live`, which serve a separately distributed phone client (`live` sets where its voice calls go: OpenAI by default, or `url`, and `names`, the names its voice will hear).

`[tasks]` is the other way round: only a project's `.razor/config.local.toml` may name its remote ([Tasks](#tasks)); your own file or a pack may only say `remote = false`.

## When a change applies

- Most changes apply at the next turn. While Razor decides who may act on a capture or an answer, a save that changes people, residents or the home agent waits as a whole. Razor reads the files again after the decision; if you edit them again in the meantime, only the later save remains.
- A plugin you add or change is loaded, a network setting takes hold and the notice about a broken file appears within about a second of the save, or later while a plugin is slow to load; a message sent before then is answered without the new plugin.
- A key saved, changed or removed in `keys.toml` applies at the next model request, live call or web search, and to a program that Razor starts from then on ([Keys](#keys)).
- A file that does not parse, names an unknown key, or holds a wrong value, is ignored, and Razor keeps that file's last good settings, so a mistake in one of a project's two files leaves the other as it is. The MCP servers that a project's file switches on are the exception: they stay off until the file is mended, because the edit with the mistake may have been the one that switched a server off. After a restart there is no earlier reading, and a project's file that is wrong then has no effect until it is mended. For your file and the pack's, the terminal app's status pane and `server.log` name the file and the problem and say that the invalid settings were not applied and the server would not start again until they are fixed. Your `notify` program hears the status's error text (these settings errors, a network key or plugin error) once each time it appears, changes or clears ("The settings error is fixed."), starting with the server's name; an unchanged re-read sends nothing.
- A server whose own file or pack is broken does not start, and `server.log` says why. So `razor restart` first runs `razor config get model` for this home with the program its next start runs: the one its service runs, as systemd reports it or as the launchd file names it, otherwise the selected build. That reads the settings and `keys.toml`; while either is broken, or that program cannot be found or run, it prints why and leaves the running server as it was. An update likewise selects no version that cannot read your settings and `keys.toml` ([Troubleshooting](troubleshooting.md#updating)).
- A settings file is at most 1 MiB.

A retired setting, such as `address` under `[server]`, is refused like an unknown key, with a sentence that names it and says what to do, so the server does not start until you remove it ([Troubleshooting](troubleshooting.md#more-machines)). Notices, such as the one about the old key file below, show in `razor doctor`, `server.log` and the terminal's status pane, in amber, and do not stop agents from starting. The agents feed carries them separately from errors; the phone and Mac apps do not show notices yet. The old `~/.razor/key` file is no longer read. Save its key as `OPENAI_API_KEY` in `keys.toml` and name the model `openai/<id>`. If a program you configured as `transcribe` or `speech` reads the old file, change it to read `OPENAI_API_KEY` from its environment before deleting the file. Razor tells you what to change and never rewrites your settings during an update.

## Keys

API keys are read from the server's environment, and `~/.razor/keys.toml`, readable only by you, holds the ones you save with Razor: one line each, the variable's name and its key. A variable exported where the server starts wins over the file, and agents' shells and MCP servers get none of the names the file lists or listed when the server started, except the names that steer programs below. The file is read again whenever it changes, so a key saved by `razor keys`, setup, by hand or through the API applies at the next request, and one removed from it stops being used. What is already under way finishes with the key it began with: a request, a live call, an MCP server's open connection. The `speech`, `transcribe`, `notify` and `ask` programs, hooks and the meeting recorder get the server's environment with the file's keys as they are when each starts. Nothing else Razor starts gets them. A name that steers programs is never given to one from the file: `PATH`, `HOME`, `SHELL`, `IFS`, `ENV`, `BASH_ENV`, `NODE_OPTIONS`, `SSL_CERT_FILE`, `SSL_CERT_DIR`, any name ending in `_PROXY` and any starting with `LD_`, `DYLD_` or `RAZOR_`. Setup's API key choice and an endpoint added through `POST /v1/providers` write a provider's key there (optional for a chat or Responses endpoint, required for an Anthropic Messages one; a name already in the file is never replaced), and `razor keys` asks for the optional ones:

| Variable | Used for |
| --- | --- |
| A provider's `key`, such as `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY`, `FIREWORKS_API_KEY` or your gateway's | That provider's models ([Models and sign-in](models.md#providers)); `OPENAI_API_KEY` also carries the phone client's voice calls |
| `EXA_API_KEY`, `PARALLEL_API_KEY`, `FIRECRAWL_API_KEY` | The web tools `search`, `fetch` and `answer` ([Browser, voice and search](browser-voice-search.md)) |
| `ELEVENLABS_API_KEY` | The bundled speech program; a restricted key needs Text to Speech and Voices (read), plus User (read) for the optional [credit check](#a-vault) |

A name is letters, digits and `_`, not starting with a digit, and each key a nonempty string; anything else stops the server and `razor doctor` from starting, fails `razor config get`, and so holds `razor restart` and updates, with a sentence saying so; `razor config set` and `unset` still work. If you write the file yourself, make it private with `chmod 600 ~/.razor/keys.toml`:

```toml
# ~/.razor/keys.toml
EXA_API_KEY = "your-exa-key"
GATEWAY_API_KEY = "your-gateway-key"
```

Model sign-ins are kept by each provider's own login ([Models and sign-in](models.md)). With an unnamed payer, Claude and GPT family names use a configured sign-in first, otherwise their maker's API key. Named payers use only their own native sign-in for these names; `anthropic/<id>` and `openai/<id>` explicitly choose the key even while signed in. A limit, expiry or refusal never switches a subscription to a key; a plan limit may move a session to another of the same payer's ChatGPT sign-ins ([When a subscription reaches its limit](models.md#when-a-subscription-reaches-its-limit)). Restart after changing a sign-in outside Razor.

## Behind a company proxy

Where the internet is reached only through a proxy, give the server the usual variables: `HTTPS_PROXY`, `HTTP_PROXY`, `ALL_PROXY` and `NO_PROXY`, in capitals or small letters. Claude, the other models, the web tools and updates then go through it. A proxy that wants a name and password takes them in its address, with special characters percent-encoded (`http://ann:p%40ss@proxy.example.com:8080`). Claude Code does not support SOCKS proxies, nor ones that ask for NTLM or Kerberos.

Requests to this computer itself (`localhost`, `127.0.0.1` and `::1`) never go to the proxy; Razor adds the three to `NO_PROXY` when a proxy is set. Add your company's own hosts there, such as a model gateway inside the network. `NO_PROXY=*` turns the proxy off for everything.

A proxy that opens encrypted traffic to inspect it signs everything with your company's own root certificate. If your IT department has installed that certificate on the computer, there is nothing to do. Otherwise set one of these for the server: `NODE_EXTRA_CA_CERTS` to a file with your company's certificate (this one is for Claude only), `SSL_CERT_FILE` to a file with every certificate to trust, the public ones included, or `SSL_CERT_DIR` to a folder of them. On a Mac those two also reach Claude only; for the other models, add the certificate to the keychain. A certificate named in `keys.toml` does not count for Claude.

A server you start in a terminal takes these from your shell. The background service does not read your shell's settings, so name them in `~/.razor/config.toml` and run `razor install` again:

```toml
[server]
wrapper = ["/usr/bin/env", "HTTPS_PROXY=http://proxy.example.com:8080", "NODE_EXTRA_CA_CERTS=/etc/ssl/company-root.pem"]
```

Do not put them in the `env` of Claude's own `~/.claude/settings.json`: that file may not change where Razor's Claude connects, so Claude will not start until they are gone from it, and `razor doctor` names the file.

## Terminal keys

Every terminal keyboard action can be changed in your own `config.toml`. Tables name the context, and each action has a list of keys:

```toml
[ui.keys.global]
prefix = ["Ctrl-A"]
status = ["Ctrl-Y"]

[ui.keys.prefix]
detach = ["q", "d", "D"]
```

Missing actions keep their defaults; `[]` unbinds an action. `overview` in `global` (F3 by default) opens the agents overview and leaves it again; the overview takes the `list` keys, with `up` and `down` moving between agents and folded groups, `right` opening the selected agent or unfolding the selected group, `fold` folding the selected agent's group, `left` doing nothing, and `group_1` to `group_9` (the keys 1 to 9) selecting a numbered top-level group, as they do in the list. `outward` in `line_start` (Left at the start of a composer line) goes from a helper to its parent, and from any other session opens the agents list beside it, then the overview; `inward` in `draft_end` (Right at the end of the draft while the list is open) closes the list. While more than one question waits, Left and Right at an empty draft are the `question` context's `previous` and `next` instead, stepping between the questions.

### Moving between agents

Left at an empty composer opens the agents list beside the conversation, as F2 and `/agents` do, and `razor --agents` starts with it open. Left again opens the overview, every agent on the whole screen with what it's for and what it's doing now, as F3 does. In a helper's conversation, Left goes back to its parent. In the overview, Up and Down choose an agent, Right or Enter opens it beside the list, and F3 or Escape goes back. `/goto` jumps to any agent on any paired machine: press `/` and type part of a name, a topic or a state such as `working`. A word from a closed conversation finds it under HISTORY.

By default the arrows in the agents list move its highlight row by row: Up and Down (or `k` and `j`) step through every row, helpers included; Left (or `h`) moves to the parent agent or heading; Right (or `l`) unfolds a heading or an agent's helpers and moves into them; Enter opens the selected agent and closes the list. F2 opens the list with the keys in it, and closes it again. The prefix and `h`/`l` or Tab/Shift-Tab move them round the list, conversation and status pane. Plain Tab and Shift-Tab move between parts from either side or an open panel; in the conversation with an empty draft they keep stepping through click targets. Ctrl-T gives the status pane the keys at the inbox; Escape returns to typing. Clicking STATUS, or pressing `-` while it has the keys (`status.toggle`), toggles whether the pane stays open after the keys leave.

Unbound by default, these actions instead give a loop for moving between agents and typing to each one from the keyboard alone, the list staying open:

```toml
[ui.keys.list]
up = []
down = []
left = []
right = []
accept = []
previous_agent = ["Up", "k"]
next_agent = ["Down", "j"]
overview = ["Left", "h"]
beside = ["Enter", "Right", "l"]

[ui.keys.line_start]
outward = []
choose = ["Left"]

[ui.keys.composer]
switch = ["Shift-Tab"]
```

- **To the list.** `choose` in `line_start` (Left at the start of a composer line) and `switch` in `composer` (Shift-Tab anywhere in the draft) give the list the keys, opening it if it is closed, with the agent you are talking to selected. Your draft stays in its composer. In a helper's conversation, `choose` goes to its parent first; `switch` goes straight to the list. While you browse the click targets, Shift-Tab still steps back through them.
- **In the list.** `previous_agent` and `next_agent` step through the top-level agents, resident threads and headings, passing over helpers except one that needs you. `beside` opens the selected agent beside the list, its composer taking the keys, ready to type, or folds or unfolds the selected heading. `overview` opens the overview. `switch` gives the keys back to the conversation you were in.

With either set, Right at the end of the draft while the list is open (`inward` in `draft_end`) closes the list, leaving the conversation on the whole screen, as F2 does, and your draft stays where you typed it. Ctrl-N and Ctrl-P in a parent's conversation select its helpers' cards, beside the list too, and Enter opens the selected one. The list's last line names the keys of whichever of these actions are bound.

### The prefix

Many actions sit behind a prefix, as in tmux: press backtick (`` ` ``) or Ctrl-B, then the action's key. The prefix works only while the draft is empty, so a backtick among your words is typed and Ctrl-B there moves the cursor left. Pressed twice, the prefix sends itself: two backticks type one. Esc cancels the prefix, and a key with no prefix action is refused with a line saying so.

| After the prefix | Action in `[ui.keys.prefix]` | What it does |
| --- | --- | --- |
| `j` / `k` | `next_project` / `previous_project` | Opens the next or previous project's first top-level agent |
| `!` `@` `#` … `(` (Shift-1 to Shift-9) | `project_1` … `project_9` | Opens the first top-level agent of project 1 to 9 |
| `n` / `p` | `next_agent` / `previous_agent` | Opens the next or previous top-level agent in this project |
| `1` to `9` | `agent_1` … `agent_9` | Opens top-level agent 1 to 9 in this project |
| `c` | `global.new` | Starts a new agent |
| `T` or `,` | `rename` | Types `/name ` to rename this session |
| `X` | `done` | Types `/done`; Enter closes this session after its last turn |
| `v` or `-` | `split` | Opens the selected child card, or the first child, in a split |
| `x` | `close_split` | Closes the child's split |
| `h` / `l` | `left` / `right` | Gives the previous / next part the keys |
| `Tab` / Shift-Tab | `switch` / `left` | Moves the keys to the next / previous part |
| `H` / `L` | `narrower` / `wider` | Narrows / widens the agents list |
| `w`, `b` or `s` | `list.open` | Opens or closes the agents list |
| `g` | `goto` | Opens Go to, as `/goto` does: find any agent or past conversation and open it. `/goto <words>` starts with those words |
| `o` | `waiting` | Opens the oldest question waiting for you, else what the status chip opens |
| `[` | `browse` | Browses the click targets from the first, as Tab does: `j`/`k` or the arrows move, Enter opens, Esc leaves |
| Up / Down | `previous_reply` / `next_reply` | Selects the agent's reply above or below on screen |
| `?` | `keys` | Lists every key |
| `q` or `d` | `detach` | Leaves the terminal; sessions keep running |

A reply is selected at its first row, or at the copy line under a long one. While browsing, `"` quotes the selected reply into the draft, `y` copies it (or the selected link), and Enter opens it read-only in your own editor rather than pinning it, which a click on its first row still does. The editor is `$VISUAL`, else `$EDITOR`, else `vi`, its words quoted as in a shell but run without one (no `$` expansion), with `-R` for vi, vim and nvim, so your own configuration and motions apply. Razor waits until you leave the editor, then removes the reply's temporary file.

An entry in `[ui.keys.prefix]` may also name any other action in full, which then runs after the prefix as its own key does: the shipped `c` is `"global.new"` and `w`, `b` and `s` are `"list.open"`. To open the status pane with the prefix and `t` and free Ctrl-T:

```toml
[ui.keys.prefix]
"global.status" = ["t"]

[ui.keys.global]
status = []
```

Projects follow the agents list: its top-level agents in the list's order, whatever heading holds them, grouped by the folder each runs in, leaving out each NEEDS YOU row that another heading lists. Opening an agent this way opens the list beside it, and at either end `j`/`k` and `n`/`p` stop.

Inside tmux or another program whose own prefix is the same key, that program takes the key first. Press its prefix twice to send it on to Razor (tmux's `send-prefix`), or give Razor another prefix in `[ui.keys.global]`.

### Deliveries

In the status pane, Up and Down select an item and Enter opens it. A delivered file opens in the conversation card, with the inbox beside it where room allows. Markdown is formatted and other UTF-8 text is drawn verbatim. HTML, PDF and non-text files show a hint to open them in the phone or Mac app. Escape returns from the reader to the inbox, where `y` copies the file path or link. Space pages the reader, as it does every panel. All these keys are configurable.

The reader fetches up to 256 KiB in bounded ranges and draws each arrival. A larger file names the omitted byte count and names Escape, then `y` in the inbox, to copy its path for opening the whole file in the phone or Mac app. Closing the card drops its source; a pending range finishes and is discarded. A delivered file follows its agent's edits while the delivering session is open: Razor copies it again after each of the session's steps that changed it, without a new alert. If the copy changes while the reader is fetching it, the reader says "The file changed; open it again."

### The draft

With words or images in the draft, Ctrl-C empties it (`composer.clear`), and the undo key brings them back; with nothing to send, Ctrl-C starts quitting as before. Ctrl-S (`composer.stash`) sets the draft aside, words and images, and empties the box; Ctrl-S with an empty draft brings it back, into whichever conversation is open then. One draft is held at a time, until the terminal app quits, and stashing another while one is held is refused.

Each conversation keeps your unsent words, up to 1 MiB, as its draft on the server, so they are there when you come back to it, from this terminal app or another. Words left on two devices are kept apart: each device opens its own, and sending one leaves the other. A draft holds words only: images in the box are dropped when you leave the conversation, and the terminal says so. Moving to another agent waits until the server has saved your words; if it cannot, you stay where you are, with your words and a sentence saying why. Words typed for a new agent or thread wait in the terminal app instead, for up to eight new agents at once, and come back when you return to start that same one. Only the terminal app holds them, so quitting it loses them; the first Ctrl-C of a quit names them.

### Vim keys

Panels such as `/keys`, `/help`, `/tasks` and the delivery reader scroll with `j`/`k`, by a page with Space or PageDown, by half a page with Ctrl-D/Ctrl-U, and to the top and end with `g`/`G`. In `/keys` and `/help`, `/` starts a search: type words and only the rows holding all of them stay; Esc ends the search, and Esc again closes the panel. The model chooser also moves with `h`/`j`/`k`/`l`. With an empty draft, Ctrl-D and Ctrl-U scroll the transcript half a page; with words in the draft they keep their editing meaning. A letter typed into an empty draft is always typed, so `j` and `k` move only while browsing.

### Contexts

Each table is a context, the place its keys apply: `global`, `transcript`, `list` (the agents list), `prefix`, `goto` (the Go to panel), `composer`, `line_start` (the start of a composer line), `draft_end` (the end of the draft while the agents list is open), `panes` (moving keyboard focus), `status` (the status pane), `targets` (selecting click targets), `children`, `input_history` (earlier inputs), `queued_input` (withdrawing queued input), `attached_images` (entering the image selection), `question`, `voice`, `picker`, `panel`, `settings` (the panel `/settings` opens), `mcp`, `start`, `channel` (a channel's conversation), `manage` (managing channels), `completion`, `attachments` (while selecting an image), `editor` and `skill`.

Run `/keys`, or the prefix and `?`, for every action, its context and effective keys. Keys accept `Ctrl-`, `Alt-`, `Shift-` and `Super-`, named keys such as `Enter`, `Esc`, `Space`, `Left`, `PageUp` and `F2`, or a single character. Each action accepts up to eight keys. Changes apply while the terminal is open, and hints update with them. An invalid name, key or duplicate within a context shows an error and keeps that terminal's last valid bindings.

## People on one server

Only your own settings and a pack can name the people sharing a server:

```toml
[people]
ann = "Ann"
sam = "Sam"
```

An id starts with a lowercase letter and holds at most 32 lowercase letters, digits or hyphens. A display name is trimmed and has 1 to 64 characters on one line, the same as a session's name. Changes apply to new inputs and answers; recorded names stay as they were. `razor config get people.sam` reads one name and `razor config set people.sam "Sam"` changes it.

A server with people has no pair with another server: a server holding both `[people]` and a pair with another server does not start, and pairing with another server is refused while `[people]` is set ([More machines](machines.md)). Apps and programs still pair. A device enrolled for a person works only while that person is listed. Nor does a server with people have private chats: `[people]` is not applied, and the server does not start with it, until every private chat there is erased. Every other chat, from before you added people too, is then open to everyone listed, so erase first what they should not read. A report to the makers of Razor that still waits for your Send is withdrawn, and its draft erased.

Add `--person sam` when enrolling a device with `razor devices add`. The authenticated device supplies the person on its inputs and answers. Existing devices and the local administration key remain unnamed. A removed id must be configured again before that device sends another input. Rulings keep the cited person's recorded name, and either person may retire or replace them. Conflicting instructions or rulings are put to both people before the disputed action.

Start a session from your named device to use your own Claude, ChatGPT or Google AI subscription. Sign in on that device with `/login claude`, `/login chatgpt` or `/login google`, in the terminal or in the phone and Mac apps. The sign-in applies to the person named on the device's enrollment, so it cannot change another person's sign-in. A device enrolled with no person cannot sign in at all on a server with people; sign the server's own account in with `razor login` on the server itself. The session keeps that payer, even if someone else sends it an input. Its local helpers and sessions it starts on the same server inherit the payer. The local administration key, agent starts on a paired server, and resident homes, threads and fresh scheduled work use the server's sign-ins. An explicitly named provider still uses the server's API key. Anthropic Console sign-in is only for the server.

## Local services

To let your devices use a local HTTP service through Razor, put an entry in this server's own `config.toml`. Set either `socket` to a Unix socket path or `port` to a TCP port on `127.0.0.1`. Razor does not start the service.

```toml
[services.calendar]
socket = "calendar.sock"
principal = "owner"
```

The name (up to 32 characters) and required `principal` (up to 64) start with a lowercase letter or digit and may continue with those, `-` or `_`. Changes apply to the next request.

An enrolled device can use GET, HEAD, POST, PUT, PATCH, DELETE and WebSocket at `/v1/services/calendar`; for example, `/v1/services/calendar/events?today=1` reaches `/events?today=1`. A paired server cannot use it. Requests using the local administration key itself or a device named `local` are limited to GET and HEAD, without upgrading. The service must treat these as reads.

Razor sends the service name, device name and direct access flag in `X-Razor-Service`, `X-Razor-Device` and `X-Razor-Direct`. The administration key reads as `local` with direct access `false`. Without named people, `X-Razor-Principal` identifies the configured owner. With named people, only a device enrolled for one gets an identity header, `X-Razor-Person`, with that person's id. Razor does not pass through credentials or cookies. Only trust these headers on a connection you know comes from Razor: use a private socket and check its peer where other programs can connect.

The administration key can enroll devices. The read limit prevents direct writes with that key; neither a device name nor `X-Razor-Direct` proves that a particular phone made the request. For that, pin the approved iroh public key in the service and require a matching `X-Razor-Device-Key` on requests and `device_key` on redeemed call confirmations. Each app extension can have its own key. Local socket requests, including enrolled Mac apps, carry no device key. To isolate the service from programs running as the server user, run it as a separate OS user with independent access controls.

## A software factory

`[factory]` names a program that says what is being built for you, so the iPhone, iPad and Mac apps can show it on Home:

```toml
[factory]
program = "/home/you/.local/bin/factory"
```

A relative path counts from the folder of the file and `~/` from your home folder; there is no lookup on `PATH`. Set it only in your own file. Without it the routes below answer 404 and no app shows the page.

| Route | The program is run as | What comes back |
| --- | --- | --- |
| `GET /v1/factory` | `status --json` | what it printed, unread by Razor and kept for one second |
| `GET /v1/factory/pictures/<name>` | `picture <name>` | a JPEG |
| `POST /v1/factory/install`, `{"sets"}`, the `install` of the status that was on the screen; an app from before that sends nothing, and no `--set` goes along | `go --set <set> … --pressed <device>` | `{}` |
| `POST /v1/factory/tried`, `{"id", "works"}` | `tried <id> works --pressed <device>`, or `off` | `{}` |

Razor runs it one at a time, for at most a minute, and passes on the last line it wrote when it fails (502). Only the devices of the person who owns the server get an answer: on a server without named people, devices enrolled for nobody. Everyone else, and a paired server, gets the 404, and so does every device on a server with `[people]`. The two `POST` routes also refuse the local administration key and enrolled programs, so a press is always one on the person's own device.

## Reports to the makers of Razor

You or your agent can [tell the makers of Razor](design/reports.md) what broke or what you wish for. `[reports]` says where that goes, by default to them:

```toml
[reports]
to = "https://reports.treygoff.com"
```

It is an `https://` address, or `http://` on this computer, and it is read live. To switch it off, on a server you run for others for instance, set `to = ""` in its own file or a pack: nothing can be sent, `razor report` says so, and the apps show no place for it. `provider_only = true` switches it off too.

## A vault

`vault = true` in a server's own `config.toml` makes it a vault: it holds credentials and runs no agents or models. Starting a session, sending one an input, a resident's wake, heartbeat, schedules and night, dreaming, a standup, a live call, a recap summary and a provider's test request are each refused, or skipped, with `This server has vault = true, so it runs no agents or models; start this work on a server paired with it.` People, their devices, `[shapes]` and [local services](#local-services) work as on any server, except that a vault holds nobody's home: `home` beside `vault = true` is refused, and a vault tells a device a shape only when one was set for it ([capture](#capture)). `razor doctor` on a vault checks no models or sign-ins. Make a vault from a new home: it warns when a vault's home holds session records, or when it cannot read the sessions folder, since agents that ran as its user could have left settings or plugins behind. `vault = true` is not loaded while the server has a full or one-way pair with another server: a server holding both refuses to start, and a reload that adds it keeps the last good settings.

An upstream is a named destination on the vault for the servers paired with it:

```toml
vault = true

[upstreams.anthropic]
url = "https://api.anthropic.com"
header = "x-api-key"
key = "ANTHROPIC_API_KEY"
workers = ["vps-01", "vps-02"]
rate_per_hour = 2000

[upstreams.github]
url = "https://api.github.com"
header = "authorization"
prefix = "Bearer "
key = "GITHUB_TOKEN"
allow = ["GET /repos/", "POST /repos/acme/site/pulls"]

[upstreams.desk]
socket = "desk-agents.sock"

[upstreams.elevenlabs]
url = "https://api.elevenlabs.io"
header = "xi-api-key"
key = "ELEVENLABS_API_KEY"
workers = ["vps-01"]
allow = ["GET /v2/voices", "POST /v1/text-to-speech/", "GET /v1/user/subscription"]
```

| Field | What it holds |
| --- | --- |
| `url`, `socket`, `port` | Exactly one. `url` requires HTTPS except on loopback and has a host and no user name, password, query or fragment. `socket` is a Unix socket path, relative to the file that names it; `port` a TCP port on `127.0.0.1`. |
| `header`, `prefix`, `key` | With `url`, `header` (an HTTP header name) and `key` are required: the vault sets `header` to `prefix` followed by the value of `key`, a name in `keys.toml`, never the value itself. A `socket` or `port` upstream takes none of the three. |
| `workers` | The paired servers that may use it, by enrollment name. Unset: every one. |
| `allow` | Each entry matches the exact method and path, ignoring the query. Only a trailing `/` makes the path a prefix: `"GET /repos/"` includes paths below it, while `"POST /repos/acme/site/pulls"` allows only that path. Unset: every method and path. |
| `rate_per_hour` | At least 1. |

The shipped chat models need one entry in `allow` each:

| Upstream | `url` | `allow` |
| --- | --- | --- |
| `fireworks` | `https://api.fireworks.ai` | `POST /inference/v1/chat/completions` |
| `google` | `https://generativelanguage.googleapis.com` | `POST /v1beta/openai/chat/completions` |
| `subq` | `https://api.subq.ai` | `POST /v1/chat/completions` |
| `abliteration` | `https://api.abliteration.ai` | `POST /v1/chat/completions` |

An upstream's name follows the rules for a service's name. `[upstreams]` is read only with `vault = true`. A valid reload withdraws access from open streams as well as new requests. Keep keys in the vault’s own `keys.toml`; use the narrowest permissions the destination supports. A destination that echoes headers or issues fresh credentials could disclose a key.

The name `elevenlabs` requires the exact URL and header shown above, no prefix and an explicit worker list. Even without `allow`, it serves only voice listing and timestamped synthesis. The credit check requires that exact extra `GET /v1/user/subscription` entry, not a prefix or `GET /v1/user`. Omit it unless the speech program checks credit. It returns only the character limit and count. The key needs Text to Speech and Voices (read), plus User (read) for credit.

These active stream limits are read **at startup**. Restart the vault after changing them. Each per-worker value must be positive and below the corresponding global value.

```toml
[vault_limits]
global = 36
per_worker = 10
control = 4
control_per_worker = 1
```

Discovery uses the control limits. A full pool returns 503 without waiting for a slot. Workers retry discovery 503s on the same control connection, but stop using a result 30 seconds after its request started if they have not received a fresh one. A depleted hourly allowance returns 429 instead. Workers never replay data exchanges.

## The file about you

`~/.razor/about.md` is plain Markdown that every conversation starts with, through the `about` part of the `startup` list. Razor does not make one: write it yourself, or ask an agent to, with a first line `# About <your name>`, then a few lines about you.

```markdown
# About Sam

I build web apps, mostly in TypeScript, and I prefer small pull requests.
```

## Every setting

Durations are a number and a unit: `90s`, `3m`, `2h`, `1d`. Times of day are `HH:MM` in local time.

### Models and sessions

| Setting | Default | What it does |
| --- | --- | --- |
| `model` | `"opus"` | The model new sessions start on ([Models and sign-in](models.md)). `deepseek-v4.1-flash-1017`, which setup wrote for a RunInfra key before 2.0.0, is refused here and wherever else a model is named: write `deepseek`. |
| `fallback` | `[]` | The models a resident's sessions move to, the first not yet moved off that runs on a subscription, when a plan limit refuses theirs on every account; a resident's own `fallback` replaces it. Empty, they wait for the reset; `["opus", "sol"]` moves a Fable limit to Opus and a whole Claude limit to Sol ([Always-on agents](always-on-agents.md#hearing-from-it)). |
| `speed` | `"standard"` | New root sessions use `standard`, `fast` or `ultrafast`; `razor --speed` overrides it. Children start at Standard unless explicitly given a speed. `/fast` opens the speed row; `/fast on`, `/fast off` and `/fast ultrafast` stage the next input. The picker shows prices and unavailable reasons. |
| `effort` | `"high"` | How much work the model puts into each step in new sessions: `low`, `medium`, `high`, `xhigh` or `max`. |
| `call_model` | `"terra"` | The model a session started for a voice call runs on, such as the phone app's Talk; any model Razor can run. A call to a resident, or to a conversation already under way, keeps its own model. |
| `call_effort` | `"low"` | The effort of a session started for a voice call. The phone app can choose its own model and effort for calls, which win over these two. |
| `[live] url` | `https://api.openai.com/v1/live` | Where live calls are opened and joined. An override lets the server use a local stand-in without a provider key. |
| `[live] names` | `[]` | Names to give the voice for the call. |
| `[live] speech_eagerness` | `"low"` | How readily GPT-Live takes its turn: `"low"`, `"medium"` or `"high"`. `low` waits through a caller's mid-thought pauses. Read when each call opens; changing it does not require a restart. Remove it before moving the server to a build that cannot read it. |
| `[live] log` | `true` | Log the [fate of each call reply](design/call.md#data-flow) and each call's model, speech eagerness, peak context use and delegation counts, what the voice was given (kind and size), and what the phone says it played and where, without any words. Read when each call opens; changing it does not require a restart. |
| `[rebuild] threshold` | the model's shipped threshold ([Models](#models)), else `0.9` on a window of 500,000 tokens or more, else `0.8` | How full a context may get, as a fraction of its size, before Razor asks the agent for its page and it goes on in a fresh one ([Concepts](concepts.md#when-the-context-fills)). Set, it applies to every model without its own threshold; `razor config get rebuild.threshold` reads `null` while it is unset. |
| `[sessions] handover_minutes` | `50` | Idle minutes before Razor asks an agent for its page and starts a fresh context, residents included. Running turns and jobs hold it off; working children do not. `0` disables it. Minutes here and in `close_minutes` may be fractional: `0.1` is six seconds. |
| `[sessions] handover_tokens` | `50000` | Minimum context size for an idle handover, and for asking whether a model switch keeps the conversation; `0` removes the floor. |
| `[sessions] close_minutes` | `0` | Idle minutes before a top-level conversation closes without a model turn. Residents' home sessions, children, sessions with pending work and one whose browser you took over stay open. The next person input resumes the same conversation. |
| `[sessions] park_minutes` | `10` | Idle minutes before releasing the model conversation, idle MCP servers and the agent's own desktop without closing the session. Applies to every idle session, including chats with no MCP servers and chats paused for Live Browser. Reloads live, accepts fractions, and `0` disables timed parking without changing the `idle` limit. |
| `[sessions] stop_circles` | `false` | An agent that goes round is told, then paused. A round is one full conversation after another in which nobody said anything to it, the commit and the changes beside it look the same and its handover note was blank or the same. After four it reads that at the top of the next; after eight it is paused with its work kept, and any message lets it go on. Off, the counts are only written down: `SELECT * FROM circles WHERE seen > 3` with `razor query`. Razor compares files by content up to 4 MiB in all. For files over that budget even a change of timestamp counts as work. A folder outside Git or one Razor cannot check in two seconds is not counted. |
| `[sessions] idle` | `4` | How many idle sessions keep their model conversation open. On Claude each one holds a Claude Code process; the longest idle closes first and reopens at its next input. |
| `[sessions] tool_wait_ms` | `60000` | Milliseconds before a running Razor MCP, web or image-generation call becomes a background job. A yielding cell hands it over sooner. Plugin calls become jobs only on a cell yield or when this setting is below their ten-second deadline. |
| `[sessions] tasks` | `10000` | Linux, with a unit `razor install` wrote: how many processes and threads one session's commands may hold at once. At the ceiling the kernel refuses new ones in that session alone; a session that keeps pushing against it has everything it started killed, and its agent is told in what it reads next. An edit reaches a session with the next command Razor starts for it after the server has re-read its settings; `0` removes the ceiling ([Runaway processes](design/runaway.md)). |
| `[sessions] background` | `false` | For a Mac that somebody sits at. `true` runs what agents start there in macOS's background class, so that it gives way to your apps and to Razor, on the processor and the disk, and starts a helper that [may go elsewhere](machines.md#where-a-helper-starts) on another machine whenever one that nobody is using takes it, however full both are. Work that needs the processor then takes about three times as long there. With `memory_guard` on, one process of an agent that holds a tenth of the memory is ended, and its chat is told. An edit reaches what starts after the server has re-read its settings, and leaves work that is under way alone, also what that starts later. |
| `[sessions] memory_guard` | `true` | On a Mac, whether the server ends the agent's process that is about to use up the memory, and tells its chat ([the Mac](design/runaway.md#the-mac)). An edit applies as soon as the server re-reads its settings. |

### Model routes

These change how Razor reaches Claude and GPT; most people never set them. `[profiles.claude]` covers the Claude models and `[profiles.codex]` the GPT models, named after Codex, whose tools GPT is shown.

| Setting | Default | What it does |
| --- | --- | --- |
| `[profiles.claude] code_mode` | `false` | Code mode: instead of separate tools, the model gets one `exec` tool and writes JavaScript that calls Razor's tools, which lets it batch many reads in one step. This turns it on for Claude with the JavaScript helpers from Claude Code's REPL; Claude then cannot look at a PDF, only read its text through a command. |
| `[profiles.codex] code_mode` | `true` on the ChatGPT sign-in, `false` on a provider | The same for GPT models. It cannot be turned on for a provider's model, such as `openai/gpt-6.2-sol`. |
| `[profiles.codex] image_gen` | `true` | Lets GPT on the ChatGPT sign-in make and edit images, directly or as a `sol` helper. Set `false` to remove GPT's tool and its mention in the opening. It takes effect at the next turn; a project may set it. This does not affect Gemini's built-in image tool on the Google sign-in, which agents can use directly or through a `neon` helper. Neither subscription route is offered with `provider_only` on. |
| `[responses] base_url` | `"https://chatgpt.com/backend-api/codex"` | Where requests on Razor's ChatGPT sign-in go. GPT with an unnamed payer and no configured ChatGPT sign-in uses the OpenAI provider when its key is set; to select that provider explicitly, use `openai/gpt-6.2-sol` ([Models and sign-in](models.md#with-an-openai-api-key)). |
| `[claude] base_url` | none | Another address for the Claude subscriptions in your slots, such as a test stand-in; Claude Code sends their requests to `<base_url>/v1/messages`. This is the only way to move them: Razor does not pass on an `ANTHROPIC_BASE_URL` from its own environment. `[claude] sign_in` and `usage_file` are gone, and a file that still sets either stops the server from starting ([Several Claude subscriptions](models.md#several-claude-subscriptions)). |

### Providers

`[providers.<name>]` is one provider: where its models are reached, with the variable holding its key. Its models are named `<name>/<id>`. A table named after a shipped provider (`anthropic`, `openai`, `google`, `fireworks`, `subq`, `abliteration`) changes only the fields it sets ([Models and sign-in](models.md#providers)).

| Setting | Default | What it does |
| --- | --- | --- |
| `format` | the shipped provider's, else `"chat"` | The API it speaks: `"chat"` (OpenAI-compatible chat), `"responses"` (OpenAI's Responses API) or `"anthropic"` (Anthropic's Messages API, through Claude Code). |
| `base_url` | the shipped provider's, else required | Its address; Razor posts to `<base_url>/chat/completions` or `<base_url>/responses`, and Claude Code to `<base_url>/v1/messages`. |
| `key` | the shipped provider's, else none | The name of the variable holding its key, saved in `keys.toml` or exported ([Keys](#keys)). Never the key itself. With none, Razor sends no key. |
| `models` | `[]` | The model ids `/model` lists for it. |

`provider_only = true` makes Razor itself reach only the providers named under `[providers]` ([Security](security.md#contacting-only-your-model-provider)). It is `false` by default, and only your own file or a pack may set it.

### Models

`[models."<name>"]` changes how Razor treats one model, a shipped one or a provider's. The four context settings work on every model; `alias` and `label` are for provider-qualified rows, and `speed_ids`, `replay`, `request` and `variant` are for chat routes. An agent's own choice for its session, made with the `agent` tool's `context` action, wins over the four context settings from its next request and lasts until it changes it again. A family row such as `[models.fable]` applies to every natural spelling of that family and takes precedence over its current exact-ID row as a whole; without a family row, the exact-ID row applies. Two spellings of the same family row are refused.

| Setting | Default | What it does |
| --- | --- | --- |
| `alias` | none | A short name for selecting a `<provider>/<id>` model. Starts with a lowercase letter, up to 32 lowercase letters, digits or hyphens. It must not already name another configured model's alias, or a built-in model unless the row is that same model on a provider of yours. Use the qualified key, not the alias, in a `[models]` row. |
| `label` | none | A display name for a `<provider>/<id>` model, up to 64 characters on one line. It does not change the model's ID. |
| `speed_ids` | empty | Chat model variants, for example `speed_ids = { fast = "accounts/fireworks/routers/kimi-k3-fast" }`. The provider, credentials, profile, effort and context limits stay the same. Missing variants are unavailable. Gemini Fast uses its priority tier directly; a conflicting `request.service_tier` is refused. |
| `window` | the [family's window](concepts.md#when-the-context-fills); for other models, the known or reported size, capped at 500,000 | The context size in tokens for all sessions. Claude Code reports 1,000,000 for Opus, Sonnet and Fable; set `window = 1000000` to use it all. Set a window for a model whose size Razor does not know. |
| `threshold` | `[rebuild] threshold`, else the [model's threshold](concepts.md#when-the-context-fills) | This model's handover threshold for all sessions. |
| `helper_window` | inherits `window` | An optional window override for a helper that has started no helpers of its own. |
| `helper_threshold` | inherits `threshold` | An optional threshold override for such a helper. |
| `replay` | `"streamed"` | How the model's earlier reasoning is sent back with the next request: `streamed` as it arrived, `reasoning` or `reasoning_content` in the field of that name, which some hosts require, or `none`. |
| `request` | none | Extra fields sent with every request, such as an option only that host has. |
| `variant` | the shipped row's, else four plain tools | A JSON file describing the tools this model is shown, in place of the default. |

### The system prompt and skills

These decide what every conversation is told before your first message, and which skills, folders of written instructions, its agent can load.

| Setting | Default | What it does |
| --- | --- | --- |
| `startup` | `["razor", "project"]`; the starter pack's is `["persona.md", "razor", "about", "project", "rules.md", "code-quality.md"]` | The parts of a top-level conversation's system prompt, in order. Three words are not files: `razor` is Razor's own text about its tools, `project` is the `AGENTS.md` and `CLAUDE.md` files from the repository root down to the session's folder, and `about` is `~/.razor/about.md`. Anything else is a file, or a folder whose first 64 `.md` files are read. |
| `skills` | `[]` | More folders of skills: written instructions an agent loads by name, one folder per skill with a `SKILL.md`. These are searched last, after the folders below. |
| `skill_updates` | `true` | Update eligible machine skills on the first server wake and then daily. Set `false` to stop future runs and restore shipped pack skills in lookup; an update already running finishes. With `provider_only` on, none runs. |
| `pack` | the starter pack | The pack folder. Naming one replaces the starter pack; removing the name brings it back. |

Razor looks for skills in this order, and when two folders hold a skill of the same name, the first one wins:

1. Machine-owned skill overrides in `<Razor home>/skills`.
2. The pack's `skills` folder.
3. The project's `.agents/skills` and `.claude/skills`.
4. Your own `~/.agents/skills`, `~/.claude/skills` and `~/.codex/skills`, where Codex and Claude Code keep your personal skills, so the skills you already use there come with you.
5. The folders the `skills` setting names.

A new conversation's opening lists the skills of the first four with their descriptions, up to 100, filled in that order. A skill whose `SKILL.md` the startup list already puts in the system prompt is left out of that list, unless a plugin rewrote the prompt, and a scheduled run with its own startup list gets no list at all. The `skills` setting's folders stay available by name and through slash-command search. A skill of yours that shares a name with the pack's or the project's is not used; rename it to use both.

Automatic updates cover your three home skill folders and folders named by `skills`; project skills stay with their repositories. Git checkouts advance only when clean, including ignored files, on a branch tracking a remote, and only by fast-forward. This advances the whole checkout, including files outside its skills folder.

For installations named in the skills CLI's global lock, Razor runs `npx --yes skills@1.10.1 update --global --yes <names>`. It uses the Node that Razor's installer put beside it, or else the one on the server's `PATH`, which should be 22.20 or later. The vendor may overwrite local edits and refresh installations for other detected agents. Keep tailored instructions under another name outside the vendor lock or in the project, or disable updates.

Pack skills with a branch in their `UPSTREAM` file receive an override in this Razor home. The pack remains untouched; pinned tags and commits move with Razor releases. Overrides use a stable symlink, retaining the current and previous version. Failures and skipped updates appear in `server.log`, with no agent turn or notification.

### Presets and routes

A preset gives a fresh top-level session its own model, effort and startup list. Define it in a pack or your own settings. A project can choose a defined name with the top-level key `preset = "researcher"`. With no default, a session starts as before.

```toml
[presets.researcher]
model = "opus"
effort = "high"
startup = ["about", "research.md"]
fallback = ["sol"]

[routes]
"presets.researcher" = [{model = "opus", effort = "high"}, {model = "astra", effort = "medium"}]
"children.worker" = [{model = "astra", effort = "medium"}]
```

An explicit `preset` on a session start or an agent's `start_top` wins; an empty string chooses no preset. Copies, calls, residents and helpers don't take the project default. A preset's startup replaces the ordinary list and is read when a fresh conversation opens.

A route sets one model and effort, or draws once at random from two or three distinct pairs. Naming a model or effort skips the draw and overrides that field on the first pair. Routes also accept `children.reviewer` and `children.researcher`. A preset's ordered fallback list and a helper's ordered model list are never shuffled. A preset with no fallback list makes no automatic move at a plan limit.

`GET /v1/routes` lists roles and their arms; add `?cwd=` with an encoded project path to see its default. `PUT /v1/routes` saves one row (`role` and `arms`) to your settings for future starts. The start record keeps the original assignment. A rating after a model or effort change or fallback no longer counts toward that arm.

`PUT /v1/sessions/{id}/rating` appends a score from 1 to 5 and an optional note of at most 4096 bytes without sending a message, even after close. Earlier ratings remain in the ledger.

### Helpers (`[children]`)

An agent can start a helper as a reviewer or a researcher, which gives it Razor's instructions for that role.

| Setting | Default | What it does |
| --- | --- | --- |
| `[children] startup` | `["project"]` | The system prompt for every helper, including a resident's helper, using the same entries as `startup`. Independent of the parent's list; `[]` sends only the model route's mandatory text. Only the pack and your own file may set it. A remote helper uses its destination server's list and files. Read again when a fresh conversation opens; a resumed one keeps its prompt. |
| `[children] max` | `20` | How many working helpers one session may have at once. Instructions a helper accepted while it worked resume after its report without counting against it, and a start can race a helper being reopened, so the count can exceed it until a helper finishes. |
| `[children] job_wait` | `"2h"` | How long a helper or a fresh run may wait with its turn ended on a job of its own still running before Razor tells it the job is still running, once per wait, so it can stop the job or end its turn to keep waiting. Read live. |
| `[children] place` | `true` | Whether a helper with a checkout of its own whose parent names no server may start on a paired one with more room ([Where a helper starts](machines.md#where-a-helper-starts)). `false` keeps this server's helpers here and takes none that another server would place here; one that is sent here by name still starts. With `[sessions] background` on, `false` only takes none: this server's own helpers still go elsewhere, so a Mac can be left alone for as long as you are in a call. |
| `[children] one_way` | every repository | The only repositories whose helpers may start by themselves on a server paired one way, which may not call this one: each the path of its `origin` without the host, such as `["you/app"]`. `[]` is none. A helper sent there by name starts whatever the list says. Only the pack and your own file may set it. |
| `[children] check` | none | A shell command (`sh -c`) Razor runs in a helper's folder when the helper finishes as `finished` with commits of its own and nothing uncommitted, for at most ten minutes. If it fails, the helper is told what it printed and has not reported: it fixes that and finishes again, or reports as partial or blocked. If it exits 0, the helper reports and its commits stay on its branch for its parent to settle; nothing is merged. Set it in your own file or a project's `.razor/config.local.toml`, not in a project's shared `.razor/config.toml`. |
| `[children] worker_models` | `[]` | The model a worker starts on when its parent names none: a list of `"<model> <effort>"` entries, such as `["opus high", "sol high"]`, tried in order. The helper takes the first one this server can run, skipping a model whose key variable is unset or whose sign-in is known to be absent; with none, it gets its parent's model and effort. A named model with no effort takes the effort of the first runnable entry. An entry that is not a model and an effort is refused at load. The starter pack sets all three lists. A helper started on a paired server takes the first entry of the starting server's list, unchecked; if that server cannot run it, the start is refused, so name a model. |
| `[children] reviewer_models` | `[]` | The same for a reviewer, which takes the first runnable entry of another lab than the helper it reviews (Claude, GPT, Gemini; a model Razor does not know is of no other lab), or than its parent for a commit range, else the first runnable entry. |
| `[children] researcher_models` | `[]` | The same for a researcher. |
| `[children] reviewer` | none | A file whose text replaces Razor's instructions for a helper started as a reviewer. |
| `[children] researcher` | none | The same for a helper started as a researcher. |
| `[children] watcher` | `"hydrogen"` | The model of the watcher: a helper Razor starts by itself when a client sends a video (the terminal app does not) to a session whose model cannot watch video, and which reports a description and a timeline of key moments. Its key goes in `keys.toml` or the server's environment like any other model's ([Keys](#keys)); for the default that is `GEMINI_API_KEY`. With `provider_only` on, no watcher starts. Without the key no watcher starts, and the session gets only the video's file path. |

### Guards

| Setting | Default | What it does |
| --- | --- | --- |
| `[guards] delete` | `false` | When turned on, refuses `rm`, `rmdir`, `unlink`, `shred`, `find -delete`, `find -exec rm`, `git clean` without `-n`, and a patch's Delete File on paths the session did not create. Best effort, not a sandbox ([Security](security.md#what-agents-can-run)). |
| `[[lines]]` | none | Your hard lines: each has a `name`, a `why` and `spellings`, command beginnings such as `"git push public"` or `"vercel --prod"`. The program is matched by its name, whatever folder it is called from. A shell command or typed terminal input that begins with one is refused, and Razor asks you whether to run that exact command; your Yes, from an enrolled device such as the phone or Mac app, admits it once, exactly as asked, within three hours, and where the command pushes, merges, lands, releases, deploys or publishes, only for the commit the question named, or, where Razor cannot name one, for whatever goes out then, which the question says. A tripwire for spellings, not a sandbox ([What agents can run](security.md#what-agents-can-run)). |

### Notifications

| Setting | Default | What it does |
| --- | --- | --- |
| `notify` | `[]`; the starter pack's is Razor's `scripts/notify.sh` | An optional program and its arguments that carry an agent's note to you; the note is its last argument. Razor reads this setting when the agent sends the note. |
| `ask` | `[]`; the starter pack's is Razor's `scripts/notify.sh` | A program that carries a question to you, as its last argument. If it prints something and exits 0, Razor uses it as the answer unless another answer won first. If it prints nothing, the unanswered question waits for you in a client. |

Both programs run with empty standard input. Razor sets these environment variables:

| Variable | Value |
| --- | --- |
| `RAZOR_SESSION` | The sending session's id. |
| `RAZOR_NAME` | The session's name, as it signs agent mail. This is not its headline. |
| `RAZOR_PROJECT` | The last component of its working folder, or its original checkout's folder for a worktree helper. |
| `RAZOR_ASK` | For a question only, its entry number. A script can answer later through `POST /v1/sessions/<RAZOR_SESSION>/asks/<RAZOR_ASK>` ([Using Razor from scripts](scripting.md#the-local-api)). |

A failed or stopped schedule reports the failed run's session id, name and project; the message itself names the resident. Notes leave `RAZOR_ASK` unset. These programs get the server's environment and the keys `keys.toml` holds when they start.

Commands run without a shell: `$RAZOR_NAME` inside a TOML argument stays literal. Use a small script or `["sh", "-c", "echo \"$RAZOR_NAME: $1\"", "sh"]` for a one-liner that reads the variables; the final `"sh"` becomes `$0` and the message becomes `$1`.

The starter pack's `notify.sh` shows a desktop notification through `osascript` on macOS or `notify-send` on Linux, and does nothing on a machine with neither. On macOS the notifications come from Script Editor, which you may have to allow once in System Settings. Razor's own phone push is separate: it needs a phone registered on this server and [push notifications](security.md#push-notifications) configured. Set `notify = []` to turn off the command without turning off native push; the next note clears any command failure in status. To use [ntfy](https://ntfy.sh) as a command instead, install its app, subscribe to a topic no one could guess, and put it in both lines:

```toml
# ~/.razor/config.toml
notify = ["curl", "-fsS", "-o", "/dev/null", "https://ntfy.sh/your-unguessable-topic", "--data-raw"]
ask = ["curl", "-fsS", "-o", "/dev/null", "https://ntfy.sh/your-unguessable-topic", "--data-raw"]
```

`-o /dev/null` matters: without it, ntfy's reply would become the question's answer.

By default, the sending server holds non-urgent phone and Mac app alerts for notes, deliveries and questions from 22:00 to 07:00 on its clock, then sends one summary. Change the hours in [Voice settings](browser-voice-search.md#spoken-notes-from-agents). This does not change what your own `ask` and `notify` commands send.

### Voice

| Setting | Default | What it does |
| --- | --- | --- |
| `speech` | `[]`; the starter pack's is `scripts/speech.py` | A program that reads a reply's text on standard input and writes MP3 audio to standard output, for replies read aloud and agents' voice notes. |
| `transcribe` | `[]` | A program that reads a voice note's audio on standard input and writes its words to standard output. Every note is transcribed before it is admitted; Astra also hears the recording itself where its ChatGPT sign-in can take it. Empty: recording is refused. |
| `capture` | `[]` | A program that writes 16 kHz mono 16-bit PCM from the microphone to standard output. Empty: no recording. |
| `play` | `["afplay", "-r", "{rate}"]` on macOS, `[]` elsewhere | The player; `{rate}` becomes the speed, and the audio file's path is added last. |

[Browser, voice and search](browser-voice-search.md) has working values for each platform. With `provider_only` on, Razor runs neither `speech` nor `transcribe`.

### Desktop control

Razor starts Cua Driver with the machine's `[desktop]` settings. The starter
pack uses standard mode. Change these settings in your own file or with
`razor config set desktop.<key>`. Set related fields together by giving
`razor config set desktop` one inline TOML table. A valid change restarts
Cua Driver before the next agent turn on that server, not when you save.
A restart can interrupt other agents' desktop calls and lose their desktop handles.
A change also reaches the desktops that agents opened for themselves with `razor desktop`: the driver of each starts again before the next turn of any chat, and the apps on it stay open.

Use `/settings` in the terminal to see this machine's Desktop settings and
where they come from. Authorized callers can stage edits before saving them
together. On shared machines only the local administrative key can save;
other people see a read-only view.

| Setting | Default | What it does |
| --- | --- | --- |
| `permission_mode` | `"standard"` | Standard keeps Cua Driver's approvals. Bounded requires an approved manifest. Unrestricted removes Cua Driver's runtime approvals. |
| `grant` | `[]` | Standard mode only. `"existing-profile"` preauthorizes use of an existing browser profile. |
| `capability_manifest` | none | An optional Cua Driver policy file that narrows available actions. Paths count from the settings file. An empty string clears a path inherited from a pack. |
| `approve_capability_manifest` | `false` | Set this only with a manifest you reviewed. Keep that file outside projects the policy is meant to restrict. |
| `dangerously_bypass_approvals` | `false` | Required for unrestricted, refused in other modes. `razor config set desktop.permission_mode` and `unset` change it along with the mode. |
| `no_permissions_gate` | `false` | Passes Cua Driver's skip-onboarding flag. Razor's embedded driver already skips this gate. |
| `no_automation_prompts` | `false` | On macOS, refuses scripting without existing Automation consent rather than prompting. |
| `no_overlay` | `false` | Hides the desktop cursor overlay. |

These settings don't grant macOS Accessibility or Screen Recording.
Leave unrestricted off unless you trust the agents and the content they see.

### Web

| Setting | Default | What it does |
| --- | --- | --- |
| `[web] search` | `[]`; the starter pack's is `["exa", "parallel", "firecrawl"]` | The providers the `search` tool tries, in order. |
| `[web] fetch` | `[]`; the starter pack's is `["firecrawl", "exa", "parallel"]` | The same for `fetch`, which reads a page. |
| `[web] answer` | `[]`; the starter pack's is `["exa", "parallel"]` | The same for `answer`, a cited answer. Firecrawl has none. |
| `[web.<provider>] base_url` | the provider's public address | Another address for `exa`, `parallel` or `firecrawl`, such as a proxy. |

A web tool appears only while one of its providers has a key, and never with `provider_only` on. With none, agents keep their model's own web tools.

### MCP servers

An MCP tool's result keeps text, resource links and embedded resources in their returned order on every model route. Embedded text is included; a binary resource gives its address and type. Audio gives a notice of its type, without carrying the audio to the model.

`[mcp.<name>]` is one MCP server. Its tools are named `mcp__<name>__<tool>`, so the name cannot be `razor`, Razor's own server, hold `__` or end in `_`; a server named so fails to connect with a sentence saying why, and a tool of your own cannot take a name starting `mcp__`. `razor mcp add` and `/mcp` write these entries for you; `razor mcp add` writes to the current project's private file, `.razor/config.local.toml`, which Razor keeps out of git ([Where settings live](#where-settings-live)), unless you pass `--scope global` (your file) or `--scope project`, the shared file others who clone the repository get; in a folder whose `.razor` is Razor's own home, which has no project files, every scope writes your file. Any other folder, even an empty one outside git, gets its own `.razor/config.toml` or `config.local.toml`.

```sh
razor mcp add files --scope global --config '{"command": "npx", "args": ["-y", "@modelcontextprotocol/server-filesystem", "/home/you/notes"]}'
razor mcp list
```

`razor mcp list` shows each server's scope and whether it is on (`configured`) or off (`disabled`); whether it starts, and its tools, show in `/mcp` in a session.

In the terminal app, `/mcp` opens the list of servers, with their state and tools; `/mcp add <name> <url>` adds one reached over HTTP (`--header NAME=env:VAR` for a header read from the server's environment), and `/mcp add <name> -- <command> <args…>` one that runs as a program. To bring over the servers you already set up in Claude Code, Codex or OpenCode, type `/mcp import <file>` with that program's settings file, such as `~/.claude.json`, a project's `.mcp.json` or `~/.codex/config.toml`: Razor shows what it would add and writes it when you press Enter, leaving out any field that holds a secret for you to fill in. `razor mcp import <file>` shows the same preview without writing anything. `razor mcp sign-in <name>` starts a server's sign-in, and if the browser then lands on a page that does not load, `razor mcp complete '<that address>'` finishes it.

| Setting | Default | What it does |
| --- | --- | --- |
| `command`, `args`, `env` | none | A server that runs as a program, with its arguments and extra environment. It starts in the project's folder. |
| `url` | none | A server reached over HTTP or HTTPS instead. |
| `headers` | none | HTTP headers, each `{ env = "VARIABLE" }` or `{ file = "path" }`, so no secret is written in the file. |
| `oauth` | none | `issuer`, `client_id` and `client_secret` (as `{ env = … }` or `{ file = … }`) for a server that needs a registered client. Other servers sign in on their own: Razor sends you the link. |
| `enabled` | `true` | `false` turns the server off, including one a file beneath defines. |
| `search` | automatic | Whether agents find this server's tools through a search instead of seeing them all at the start. Automatic means yes once its tool declarations pass 8 KiB. Gemini on Antigravity always searches, and calls what it finds through `call_mcp_tool`. |
| `timeout` | `600000` | How long one tool call may take, in milliseconds. |
| `trusted_provenance` | `false` | Set to `true` only in your own `~/.razor/config.toml` to send this server [input origins and your verbatim words](design/mcp.md#razors-keys-in-_meta) on each tool call. A pack or either project file cannot set it. Overriding the server in a project drops this permission. |
| `tools` | all | The only tools this server offers, by name. |

A project's servers start without asking when a session opens there.

### Script tools

`[tools.<name>]` turns a script into a tool. If a script and a plugin share a tool name, neither runs until you rename or remove one. Each call runs the command with bash in the session's folder, with the call's input as JSON on standard input; the output is the result.

```toml
[tools.forecast]
command = "~/bin/forecast"
description = "Today's weather forecast for one city."
input = { type = "object", properties = { city = { type = "string" } }, required = ["city"] }
read_only = true
```

`read_only = true` lets it run beside other read-only calls in the same batch. `input` must be a JSON schema whose top is `{ type = "object" }`.

### Plugins

`[[plugins]]` entries run in the order listed, with advisory input handlers after required input handlers. `file` is a program or a `.js` file; a relative path counts from Razor's home. A program gets each event as JSON on standard input, and allows, changes or refuses it by what it prints and its exit code; a JavaScript file registers its own events and may add tools and commands. `razor plugins` lists what loaded. The full contract is in [docs/design/extensions.md](design/extensions.md).

```toml
[[plugins]]
file = "~/razor-hooks/check-calls"
before = ["call"]
```

| Setting | Default | What it does |
| --- | --- | --- |
| `file` | required | The plugin's file. |
| `before` | `[]` | The events a program sees before they happen, and may change or refuse: `prompt` (a conversation's system prompt as it opens), `input` (a message before it is recorded), `call` (a tool call before it runs). |
| `fail_open` | `false` | Makes this plugin's input hook advisory. It can return `{"context":"…"}` for the model without changing the sender's message. Errors or exhaustion of the advisory chain's 100 ms limit leave the message alone. Has no effect on other hooks. |
| `after` | `[]` | Kinds of record entry. Accepted, but the handlers are not called; `razor plugins` warns on each plugin that registers them. |

### Always-on agents

`[residents.<name>]` defines an agent that runs as part of the server. Its name starts with a lowercase letter and holds at most 32 lowercase letters, digits or hyphens, so it cannot be mistaken for a generated session id. Its keys are on [Always-on agents and schedules](always-on-agents.md#every-setting); omitting `cwd` defaults to `<home>/residents/<name>`, created when the home opens. The top-level `watch_model` and `watch_effort` set the defaults for [watch threads](always-on-agents.md#model-and-effort); both are unset by default. `watch_tells_home`, `true` by default, lets the resident know in its home session and in the thread you are talking to it in [when a watch starts a run and how it ended](always-on-agents.md#where-the-news-goes).

### Capture

Top-level `home = "<resident>"` names your home agent: the resident that takes what you send from the apps, a capture from the Mac bar or the phone's Capture sheet, and what Share and Siri send it by default. Name it in your own file on one server, the one that is your home. It is refused in a pack, in a project file, on a server with `[people]`, and when it names no resident. With no `home`, a server without `[people]` gives captures to the resident with `[residents.<name>.jobs.capture]`, the starter pack's `router`; a server with `[people]` takes none (`POST /v1/capture` answers 404).

Each way in, `capture`, `share` or `siri`, starts a fresh thread of that resident named for the way, never its home session. `[residents.<name>.jobs.<way>]` sets that thread's `model`, `effort` and `startup`; a key left out takes the resident's, and a `startup` list replaces the resident's, as a fresh schedule's does.

```toml
home = "scout"

[residents.scout.jobs.capture]
model = "luna"
effort = "low"
startup = ["scout/capture.md"]
```

On the server holding your home, the shape a device's app takes is one setting: `razor devices set <device> shape=<name>`, or `razor devices add <device> [--person <id>] --shape <name>` when pairing it. A device with none draws `full`. `[shapes.<name>]` holds that shape's options, passed to the device as written; `simple` reads `details`, `detail` and `suggestions`. A device is told its own shape on its own status stream when it connects and whenever the shape or its table changes. A shape can be changed but not cleared: to clear one, remove the device and pair it again. A vault takes both commands too, for a person's device, but tells a device a shape only when one was set for it, and never defaults an unshaped device to `full`; a worker's vault pair takes no shape. A server with neither `home` nor `vault = true` refuses both commands and tells no device a shape.

The old `router`, `router_model`, `router_effort` and `[phone]` settings are refused, each with a sentence naming its replacement.

### Tasks

| Setting | Default | What it does |
| --- | --- | --- |
| `[memory] night` | `"03:00"` | Local time for dreaming across active projects, one at a time; `false` disables it, including `razor dream`. Your file or a pack only. |
| `[memory] model` | server default | Model for dreaming; effort is the server's default. Your file or a pack only. |
| `[memory] remote` | none: plain files | Share project memory through `refs/razor/memory`, as tasks use their own reference. Only `.razor/config.local.toml` may name a remote ([Memory](memory.md#several-machines)). `false`, in your file or a pack only, keeps every project's memory in this home local, whatever its own settings name. |
| `[memory] all_remote` | none: plain files | A Git URL or absolute path through which memories for every project, `~/.razor/memory/all/`, are shared on the hidden reference `refs/razor/all` across your own servers ([Memory](memory.md#memories-for-every-project)). Only your own file or a pack may set it; a project's settings that do are refused. Refused beside `[people]`. `false` in your own file turns a pack's setting off. |
| `[memory] join` | `true` | `false` stops Razor asking whether to join the memory and tasks a cloned repository already shares ([Memory](memory.md#sharing-with-other-people)). Only a project's `.razor/config.local.toml` may set it. |
| `[tasks] remote` | none: plain files | A remote of the project's checkout, or a git URL, through which its tasks are shared, on the hidden reference `refs/razor/tasks` ([Memory](memory.md#tasks)). Only a project's `.razor/config.local.toml` may name a remote; any other file that does is refused. `false`, in your file or a pack only, keeps every project's tasks in this home local. |
| `[tasks] client` | `false` | Set to `true` in a client project's `.razor/config.toml` so only a person can accept its goals, even if a ruling names a resident. |

### The server

| Setting | Default | What it does |
| --- | --- | --- |
| `release_updates` | `true` | Check for stable releases at server startup and daily. Once your rollout wait is over, a release is downloaded and selected for the next `razor restart`. A release needing action is held instead, with its instructions in the terminal, `razor doctor` and one notification. Set `false` to stop future background checks. Source builds and servers with `provider_only` on do not update automatically. `razor update`, typed by you, skips the wait and still works when background checks are off. |
| `release_rollout` | `"normal"` | Take ordinary server releases on the first check once your installation's turn comes. Pick `"early"` for the start or `"late"` for the end. An urgent release, or a later one carrying an urgent fix your installation missed, is eligible on the next check, even on `"late"`. A release needing action is still held. If homes share one installation, an early home can select the release for all of them. |
| `visuals` | `true` | Gives agents the `visual` tool, which posts a checked Folio visual to the session's feed, and lets a question's page be a `.folio` manifest. Seeing a visual needs the iPhone or Mac app at build 3214 or later, or the 0.14.0 terminal app. Older apps and the Android app show nothing for a visual yet; `visuals = false` turns visuals off for a server whose people use those. The setting goes once every app shows a visual or its text. It takes effect at the next turn. |
| `[network] relays` | none: iroh's public relays | The relays this server connects to and puts in its pairing codes, as a list of addresses; pairing refuses any other. A device or server paired before a change is still reached through the relays it was paired with, until you pair it again ([Running your own relay](relay.md)). |
| `[remote] server` | none: this server | The enrollment name of the paired server for new sessions, `--continue`, unqualified `--resume` and `--print`; connections go through this machine's local server. |
| `[remote] folder` | the folder you run `razor` in | The folder on that server where those sessions start. |
| `[mail] resident` | none | The resident that takes notes and questions from another person's server over a [mail-only pair](machines.md#2-the-phone-and-mac-apps). Unset, or naming no resident here, new mail over that pair is refused. |
| `[mail] rate_per_hour` | `60` | How many letters each mail-only pair may send in an hour, 20 of them at once; between 1 and 3,600. |
| `[search] meaning` | `true` | Whether past conversations can also be found by what they mean, not by their words alone. The first such search downloads a model of about 130 MB; with `provider_only` on it is not downloaded, and search goes by words unless it is already there. |
| `[server] https_url` | none | An HTTPS address that reaches this server, used to finish MCP sign-ins. Without it, you paste the address the browser landed on. |
| `[server] name` | empty | This machine's short name, which other servers show. |
| `[server] label` | `name`, else the machine's name | How clients label this home. |
| `[server] realm` | empty | A label for this home, such as `work` or `personal`, that saved views can group sessions by. |
| `[server] shared` | empty: this home | The id (from `server.id` in its home) of the paired server that keeps the shared saved views and voice settings. |
| `[server] wrapper` | empty | A command the background service runs the server through, such as a script that sets up its environment: `razor install` puts it before the server's own command, which it receives as its last arguments and must run, for example with `exec "$@"`. Read when you run `razor install`. |

### The terminal app

| Setting | Default | What it does |
| --- | --- | --- |
| `[ui] motion` | `true` | `false` draws everything still, in its settled form. |
| `[ui] blocks` | `"auto"` | The top bar's clock uses octants, Unicode characters that split a cell into eight blocks, except in tmux or on narrow screens, where it uses half blocks. `"octant"` also uses octants in tmux; `"half"` always uses half blocks. Narrow screens use half blocks for all three settings. Pictures in the transcript do not follow this setting ([Troubleshooting](troubleshooting.md#installing)). |
| `[ui] quit` | `"detach"` | What pressing Ctrl-C twice with an empty draft does: `"detach"` leaves the terminal and the session keeps running, as `/detach` does; `"end"` ends the session you are talking to at once, as `/end` does, then leaves. |
| `[brand] name` | `"Razor"` | The product name clients show. |
| `[brand] chat` | `"full"` | How the iPhone, iPad and Mac apps draw conversations: `"full"` is the whole transcript with its detail levels, step groups, calls, thinking and mail; `"simple"` is the simplified chat, which shows the conversation and a short line for each helper. An app follows the brand of the first server it paired with, for every conversation it shows, so this sets the view for the people whose apps paired with this server first. A personal home shape always gets the simplified chat, whatever this says. Takes effect on open apps at once. |
| `[brand] colours` | none | Replacements for the theme's colours, each name mapped to `"#rrggbb"`; the names are below. |
| `[brand.avatars] <name>` | none | `{file = "avatars/mascot.png", salvage = "avatars/mascot-portrait.png"}`: a small PNG sheet and an optional nine-pose portrait. A custom name can replace a model portrait of the same name; retired creature and resident-only names are reserved. At most 16 names. |
| `[brand.model_avatars] <model>` | none | Maps a model family (such as `helium`, `opus` or `sol`; provider prefixes and versioned spellings normalize to the family), or the normalized model id when no family is known, to a built-in session avatar or a loaded `[brand.avatars]` name. |

The avatar skill installs a nine-pose portrait and makes its small fallback.
Both are single images in 8-bit RGBA PNG. The small `file` is 132 × 33 pixels
and at most 2 KiB: idle, blink, talk, sleep. The optional `salvage` is
432 × 432 pixels, at most 512 KiB, in a 3 × 3 grid. If the portrait is missing
or does not load, the small sheet still works. If the small sheet does not load,
the entry is omitted. Invalid artwork and entries beyond sixteen valid sheets
in name order give a config notice.

Paths count from the config file that names them, including a pack's file.
Razor reads pictures on startup and when settings change. To replace art, save
it under a new file name and update the configured path instead of overwriting
the file in place.

The server chooses each session's avatar in order: the session's own `/avatar`
choice, else its resident's `avatar`, else its model's entry in `[brand.model_avatars]`,
else its model's built-in portrait, else the neutral portrait. The retired
creatures are no longer assigned automatically; saved choices stay.
`abliteration/abliterated-model-large-flash-v2`
uses `deepseek-cyber` as its avatar key, including in `[brand.model_avatars]`.
Older Apple apps draw the neutral creature if they don't have the named portrait.
Switching a session's model or changing `[brand.model_avatars]` updates the
resolved avatar immediately without restarting or rewriting saved sessions, unless
the session or its resident has an explicit avatar.
Choices are per session and are not inherited by helpers; each helper resolves from its
own model.

In `[brand.model_avatars]`, a target must be a built-in session avatar (never a
resident-only name) or a `[brand.avatars]` sheet that loaded after config merge.
An unavailable or resident-only target is ignored with a config notice and falls
through to the model portrait or neutral; it never revives a replaced pack entry.
Within the effective layer, distinct raw keys that normalize to the same family or
model id emit a config notice naming the conflicting keys and drop every entry in
that group, leaving unrelated entries active.

Set a resident's `avatar = "mascot"` (any name: clients draw the ones they know, and neutral
for the rest) in its `[residents.<name>]` table; its home and threads
reflect changes immediately. No two residents share an avatar. The resident creatures `points`,
`plumb`, `compass`, `sunup` and `acty` are for residents only. `/avatar <name>` accepts any other
built-in creature or configured `[brand.avatars]` name for the addressed session, and `/avatar`
clears the session's choice and restores the default for that session.
The session's own choice survives handovers and restarts. If a client cannot
draw a named avatar, it uses its own fallback. The terminal draws no avatars.
For example:

```sh
razor config set brand.avatars.mascot '{file="avatars/mascot.png", salvage="avatars/mascot-portrait.png"}'
razor config set brand.model_avatars.helium mascot
razor config set residents.scout.avatar mascot
```

The theme's colour names:

```text
glass  bezel  bezelHi  recess  strip  data  white  gray  grayDim  cyan  green  magenta
amber  red  violet  violetDim  violetHi  lamp  agentBg  youBg  cyanBg  redBg  amberBg  addedBg
chip  button  group-slate  group-steel  group-indigo  group-plum  group-rose  group-clay
group-sand  group-moss  panel-slate  panel-steel  panel-indigo  panel-plum  panel-rose
panel-clay  panel-sand  panel-moss  panel  panelInk  panelGray  chipInk  clock  clockBg  askWords
```

```toml
[brand.colours]
violet = "#b48cff"
```

Saved arrangements of the agents list are not settings: `/views` edits them.

## Push notifications

The apps are signed by their publisher, so sending to a phone or Mac from your own keys needs an app you signed yourself. For iPhone and Mac, `[push]` holds your Apple `team` and the app's `bundle`, and `[push.development]` and `[push.production]` each hold a `key_id` and `key`, the path of its `.p8` file.

A server that holds the keys can send alerts for servers that hold none. On it, give each person a `[push.people.<name>]` table with a `password` (`openssl rand -base64 24 | tr '+/' '-_'`) and `servers`, a list of the ids in their servers' `~/.razor/server.id`. Each of those servers sets `service`, the sending server's public key, and the same `password` under `[push]`.

### Android push notifications

In your own `~/.razor/config.toml`, point Razor to a Firebase service-account JSON:

```toml
[push]
fcm_credentials = "~/.config/razor-android/keys/fcm-service-account.json"
```

Keep that JSON outside your project and readable only by you. Enable Firebase Cloud
Messaging for its project and give the service account permission to send messages.
Razor reads the Firebase project id from that JSON. The Android app registers its FCM device token with `service = "fcm"`; the same token
can follow several sessions. Apple registrations continue to use their development
or production environment and the existing `[push.development]` or
`[push.production]` signing key. Both services may be configured together.

Razor exchanges a signed service-account assertion for an access token and reuses
it until shortly before expiration. Saving a different credential path applies on
the next send; replacing the credential JSON takes effect at the next token mint. The
whole `[push]` table is refused in project settings, including private project
settings. `[push] endpoint` replaces both services' send hosts for a stand-in;
leave it unset for delivery to Apple and Firebase.
