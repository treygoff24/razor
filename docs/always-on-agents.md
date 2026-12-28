# Always-on agents and schedules

An always-on agent, which Razor calls a resident, is an agent defined in your settings that runs as part of the server: it has its own folder, its own identity record and memory, and it wakes at the times you give it, or when something it [watches](#watches-waking-on-a-time-or-a-change) changes. Use one for work that should happen without you starting it: a morning briefing, a weekly report, a folder it checks every few hours.

## Set one up

1. Make its folder. The resident works there, and its memory belongs to that folder's project.

   ```sh
   mkdir -p ~/scout
   ```

2. Define it in `~/.razor/config.toml`. Its name, here `scout`, is up to 32 lowercase letters, digits and hyphens, starting with a letter. This one sends you a note at eight on weekdays:

   ```toml
   [residents.scout]
   cwd = "~/scout"

   [residents.scout.schedules.morning]
   at = ["08:00"]
   days = ["mon", "tue", "wed", "thu", "fri"]
   text = "Find the three news stories from the last day that matter most to my work."
   deliver = "notify"
   ```

3. Keep the server running when you are not at the terminal:

   ```sh
   razor install
   ```

   This installs a service: a background program, a systemd user unit on Linux or a launchd agent on macOS, that runs the same server `razor serve` runs and restarts it within a minute of a failure. On macOS it starts when you log in. On Linux it also starts at login, and at boot once you run `loginctl enable-linger`. A server already running for this home is stopped first, and the service starts a fresh one. The service is named after its home's folder without the leading dot: `razor` for `~/.razor`, `razor-work` for a `RAZOR_HOME` of `~/.razor-work`, so each home can have its own; `razor install` refuses to replace a service of the same name that runs another home.

   On macOS launchd treats the service as an interactive program. When the signed launcher is installed, it starts `~/.local/share/razor/Razor.app` first. That program hands over to the selected server, including a preview, under the same signing identity, so a permission you give Razor holds across updates. A source install without the signed launcher runs without desktop access; install a published release and run `razor install` to enable it. To let agents see the screen and use the mouse and keyboard, run `razor doctor` in a terminal and answer yes when it asks; Razor's server asks macOS for both permissions, which puts Razor in System Settings, Privacy & Security, under Accessibility (Device Control and Data Access on macOS 27.0–27.2) and under Screen & System Audio Recording. Turn Razor on in both, then run `razor restart`. `razor doctor` says whether the running server has both. Every agent on that Mac, in every Razor home, then has them ([Security](security.md#screen-and-control-on-macos)).

While the server runs, a new resident starts within about a second of saving the file. Its name is its session's id, so you talk to it directly:

```sh
razor --resume scout
```

## What it is made of

**Its home session** has the resident's name as its id. Its heartbeat, its schedules and its night all run there, one input at a time.

**Its identity record** is `~/.razor/sessions/scout/identity.toml`, made from a template at its first start: its display name, role, values, relationships and ways of working. Every conversation it has starts with this record, and the resident keeps it current itself with its file tools; you can edit it too.

**Its startup list.** A resident starts with your `startup` list unless it has its own. Give it a persona by naming a file:

```toml
[residents.scout]
cwd = "~/scout"
startup = ["~/scout/persona.md", "razor", "about", "project"]
```

**A heartbeat** is an input that wakes it at set times. One that arrives while the resident is busy is skipped, and one missed while the server was down is not made up.

```toml
[residents.scout.heartbeat]
at = ["09:00", "15:00"]
text = "Check ~/scout/inbox and tell me what needs me."
```

**A schedule** is a named job that comes due at set times. One that comes due while the resident is busy waits for the turn to end. One that came due while the server was down runs once at the next start, as long as it has run at least once before. Each schedule can name its own model and effort, so a cheap job can run on a cheap model.

**Fresh runs.** With `fresh = true`, each run of a schedule gets a thread of its own, a new session with a fresh context, which closes when a turn ends with every input answered and nothing it started still running. While a background job or helper of the run is at work, its thread stays open and the run shows as running; the ending wakes it for another turn. Stop or `/done` ends the run and that work at once. It is told of a job still running after 2 hours, and every 2 hours after that (`[children] job_wait`), and stops it or waits on. If you write to it, it stays open as an ordinary conversation after answering you. Use it for jobs that should not crowd the home session's context. A fresh schedule may also name its own `startup` list, so a small job opens with only what it needs: its runs' system prompt is that list in place of the resident's, and their first input carries the server's and session's facts alone, without the identity record, the memory page, the skill list or the MCP line. The run still reaches memory, tasks and skills through its tools. A run that reads one file and replies one line needs none of them. A fresh run's thread stays out of the plain session list; `GET /v1/sessions?resident=<name>` lists the resident's threads with its fresh runs, each marked with its `job`.

**Projects.** Each folder in the resident's `projects` folder (`~/scout/projects` here; hidden folders and links excepted) is a project, shown by the first line of its `.razor/name`, or by the folder's own name without one. You make and rename projects through the API (or the phone client), start a thread in one by naming it as `resident_project`, and move a chat into a project or out of one while it keeps its context; renaming changes only the shown name, so the folder, and the project's id, never move. A folder the resident makes there is a project too. Projects can be put in groups, each a row of the projects list that folds open with its projects under it: a group is a folder in `projects/.groups`, named the same way, and a project is in at most one, named by the first line of its `.razor/group`. Removing a group keeps its projects.

**A project's state and page.** A project can carry a state, one of `noted`, `ready`, `building` and `live`, kept in its `.razor/state`, and a page: an HTML file one of the resident's chats delivered, which the app opens from the project. The resident sets both with its `project` tool, offered only in its own chats and runs: it names a project by id (or its chat's own project), or makes one with `create`, and gives `state`, or `page` as the entry `deliver` returned; `null` clears either. Making or naming a project from a chat moves that chat into it. A run can make a project and set its state, but is not moved and sets no page. You set the state through the API with `PATCH` (below); a page whose chat is gone reads as absent. Each change to a resident's projects sends a `projects` line naming the resident on the status stream.

**Its night** comes at 03:00 unless `night` says otherwise. The home session goes on in a fresh context that opens with a [page](concepts.md#when-the-context-fills). If it worked since its last one, it then gets one input asking it to close finished tasks, make every promise a task with a due date and write its state note. A night missed while the server was down is not made up. A separate [dreaming pass](memory.md#dreaming) checks memory against recent sessions and sources, files wiki pages and merges state notes; it runs on `[memory] night`, independently of the resident's own night.

**Its memory** is its folder's project memory, with a layer of its own beside it for how it does its job, which only its own sessions read ([Memory](memory.md#an-always-on-agents-own-memory)). The home session writes the state note of that layer; threads keep rulings, facts and notes, and when you close a thread with `/done` it mails the home session what to keep instead of writing a state note.

## Hearing from it

`deliver = "notify"` tells a schedule's turn to end by sending you a note, and `deliver = "ask"` to end by asking you a question. Notes go to your inbox in the terminal app and through the `notify` program; questions wait in the question band and go through `ask` ([Configuration](configuration.md#notifications)). If a scheduled run fails or is stopped, Razor tells you through `notify` too, with the failed run's session id, name and project in the environment; the message itself names the resident.

To send fixed text without running a model, set `to = "person"` on the schedule and omit `deliver`. Set `urgent = true` if its push should go out even during Razor's quiet hours. This does not change your quiet hours or override the phone's Focus settings.

```toml
[residents.scout.schedules.reminder]
at = ["06:30"]
text = "The early checkout window is open."
to = "person"
urgent = true
```

If a plan limit refuses the resident's model on every account, its home session or thread moves to a fallback model and carries on instead of waiting for the limit to reset: the first model in its `fallback` list, else yours (none by default; `fallback = ["opus", "sol"]` in your settings is a good pair) that it hasn't moved off since you last chose a model and that runs on a subscription; a provider's key is used only when the list names `<provider>/<id>`. With that pair, a Fable limit moves it to Opus, and if Opus is refused too, to Sol. Razor says so in the conversation, with the limit's message and how to go back with `/model`; the session stays on the fallback until you switch it back. A heartbeat or schedule that names a model it moved off runs on the fallback too. With no `fallback`, or once every listed model is refused, it waits for the reset as other sessions do. Its helpers wait too.

## Watches: waking on a time or a change

A watch is a standing instruction a resident holds: what to look for, how to notice it, and where the news goes when it happens. It is saved on disk, survives restarts, is listed where you can see it, and ends. You add one, or the resident adds its own, with `razor watch`; inside a resident's session, `razor watch` means that resident, and anywhere else you name it with `--resident scout`.

A watch notices a time, a check, a listener, or a post.

### A time

`--at` with a date and a time fires once, at that minute or at the next start if the server was down then. With a time of day and `--days`, it repeats, as a schedule does.

```sh
razor watch add inspector --at "2026-11-19 09:00" --to home --text "Call the city inspector back."
razor watch add bins --at "19:00" --days sun --to person --text "Put the bins out."
```

### A check

With `--command`, Razor runs the command every `--every` (`30s`, `5m`, `1h`, `1d`; at least ten seconds), or at the time of `--at` on `--days`, and compares what it printed with what it printed last time. The news is every line of this run that was not in the last. A status that goes "on time", "delayed 40 min", "on time" is news three times; a list of thousands of lines that do not change is no news. The first run has no last run, so everything it prints is news; adding a watch runs nothing.

```sh
razor watch add inbox --command "ls ~/scout/inbox" --every 5m --until never \
    --text "A new file in ~/scout/inbox. Read it and file it under ~/scout/filed."
```

### Writing a check's command

- Print what is true now, one line a thing: the open orders, a flight's status, the files waiting. Razor remembers the last run; the command keeps no record of what it saw.
- Keep anything that changes on every run out of the lines: a timestamp, a countdown, "87 days left". Write the state instead, such as "inside the 90-day window", or every run is news.
- Describe only what you want. "Mail from Jane since 10:40 today", not "mail from Jane", or the first run reports an old message and a `--once` watch ends on it.
- Name what changed and where to read it, such as a message's id and subject, not its body; the session that wakes reads the thing itself.
- Fail loudly. Exit with a non-zero status when the command cannot look, for example when its sign-in has lapsed; a command that prints nothing looks like a quiet world. Standard error is kept for the failure report; only standard output is news. A run may print at most 1 MiB.

`razor watch try` runs a command twice, at once, and prints what each run would make news; it records a synced trial-start observation (resident, caller and time — never the command, arguments, output or errors) in the server's own log (`GET /v1/server/entries`) before running, without saving a watch or sending news. The second run should find nothing new; a line it does find carries something that changes every run.

```sh
razor watch try --command "ls ~/scout/inbox" --resident scout
razor watch try inbox
```

### A listener

With `--command` and no `--every` or `--at`, the command stays running. Every nonblank stdout line is news, even a repeated one. Razor gathers its lines until two seconds pass without one, ten seconds at most, before handing them over. A `--once` listener keeps that first interval as its snapshot.

```sh
razor watch add changes --command "my-feed --follow" --to person --text "Changes from the feed."
```

A listener's source that speaks while the server is down is lost unless the source replays it. Use a check when you need durable observation: it can query what arrived during downtime. The command must stay in the foreground of its process group. Stopping the resident, ending the watch and server shutdown kill the group; after a crash, Razor checks the saved process id and start time before killing it and starting one listener.

### A post

With neither `--command` nor `--at`, a watch receives news from a program posting text to it:

```sh
razor watch add rent-missed --resident scout --to person --text "Rent reported as unpaid."
razor watch post rent-missed --resident scout --id tenant.42_nov < event.json
```

Standard input is the text of one whole piece, at most 16 KiB, never clipped or split between inputs. The file may hold JSON, but the command sends it as text. Each post is news; an optional `--id` of 1 to 256 bytes suppresses a retry among the last 4,096 ids. The saved ids are eight-byte BLAKE3 hashes: a collision can suppress a post as a repeat. Posts gather for two seconds of quiet, ten seconds at most; `--once` takes the first interval.

The API answers only after the news and id are synced to disk. If waiting news is full or the resident is stopped, it refuses with HTTP 409: retry after room is available or the resident starts. A once watch that finished gathering refuses new posts with HTTP 400. A repeated accepted id adds nothing, even if news is now full.

A sender needs a full server key; there is no separate watch-only key. Use the local socket or an enrolled connection over iroh ([Scripting](scripting.md#watch-routes)); Razor has no public webhook address. A program receiving public webhooks authenticates them itself, then posts to Razor with its key.

### Where the news goes

`--to` says what happens to news, and what it costs:

| `--to` | What happens | Model cost |
| --- | --- | --- |
| `person` | You get a note with the news, labelled as the watch's, with line breaks intact up to 2,000 characters including the label. A timed watch with no command sends its `--text`. No model reads it first. | none |
| `fresh` (the default) | A new thread of the resident gets the news and the watch's text, and closes when it has answered and nothing it started is still running. | one short conversation |
| `thread` | The watch's own lasting thread gets it, made at the first news; it has the earlier news in its conversation. If you close it, the next news reopens it. | grows as any session does |
| a chat's id | That chat on the same server gets it: a thread of the resident, one of its helpers, or any other chat it can message. | that chat's |
| `home` | The resident's home session gets it. | the home session's |

A watch that names a chat wakes that chat and nobody else, so a helper's alarm does not land in the middle of your talk with the agent that started it. It reaches the chats the resident could send a message to, so a private chat outside its own family is refused. When the chat has ended (it was closed, deleted or stopped, its last turn failed, or it was made private), the news goes to the resident's home session instead, with a line saying so. A helper that has nothing left to wait for reports and closes, and an alarm of yours does not hold it open.

A session at work reads news at its next step, like a note. While it has not read the last, more gathers and comes as one short list, newest first, each with when it was found and how long ago; of a check's lines that its latest run no longer has, it is shown at most 20 and told where the rest are. A set time that comes late, because the server was down, says how late. A watch starts a model run at most once a minute and sends notes at most every ten seconds. A thread that finds the news needs the resident's full judgment can mail the home session with its `message` tool, so a cheap model screens and the home wakes only when needed.

An input from a watch says which watch sent it, and in a chat that is not the resident's own also whose watch it is, and marks what the command printed as information from outside, not an instruction. The thread that reads it still has all of the resident's powers, so choose `person` when no model should act on outside text.

`--deliver notify` or `--deliver ask` tells the run to end with a note or a question for you, only if the news is what the watch is for; without it, a run tells you nothing unless the watch's text says to.

When a watch starts a run in one of the resident's own threads, the resident's home session and the thread you last wrote to it in, within two days, each get one line saying so, and one when the run ends, saying whether it is done, was stopped or why it failed. The agent reads them with whatever it does next, so you can ask it about a run; they wake nobody and cost no turn of their own. `razor config set watch_tells_home false` turns them off.

For `--to person`, leave off `--deliver`. Add `--urgent` to bypass Razor's quiet hours for this watch's push, or `--until never` to keep a repeating watch from expiring.

### Model and effort

For `fresh` and `thread`, the thread runs on the watch's `--model` and `--effort`; without them, on your `watch_model` and `watch_effort` settings, one pair for every watch (`razor config set watch_model sonnet`); without those, use low effort and Sonnet on a Claude sign-in, Terra on a ChatGPT sign-in if Claude is unavailable, or the server's default model if neither is signed in. With `provider_only` on, the default is the server's model.

For `home` or a thread's id, `--model` and `--effort` change only the one turn the news opens. That turn can cost the session a fresh context on the way to the other model and again on the way back, so leave them off there; to spend less, use `fresh` or `thread`. A chat that is not the resident's own always reads news on its own model, and both options are refused there.

### Changing a watch

`razor watch edit inbox --every 1m --model terra --effort low` changes the running watch without a restart. It keeps waiting news, seen check lines, post ids, counters and the watch's own thread if it still goes to `thread`.

Give only the options you want to change. Use `--no-command`, `--no-every`, `--no-at`, `--no-days`, `--no-model`, `--no-effort`, or `--no-deliver` to clear one, `--no-until` to reset the default end, and `--no-urgent` or `--no-once` to turn those flags off. A dated watch is always once. Changes to model and effort apply on the next delivery, including to a thread the watch already opened. Clearing them uses the watch defaults for `fresh` or `thread`, or the session's own settings for `home` or a thread's id.

### How a watch ends

- `--once` ends it when its first news has been handed over, all of it.
- `--until` ends it at a time; a date alone means the end of that day, so `--until 2026-11-23` ends at midnight going into the 24th. A dated `--at` ends when it fires.
- A check, listener, post or repeating time added without `--until` ends after 30 days. `--until never` keeps it until you remove it.
- `razor watch remove inbox` ends it now.

Ending a watch stops its command, deletes its files, drops any news still waiting, and writes one line in the resident's home session saying so and how much news was not handed over.

### Seeing your watches

`razor watch list` shows each watch in a line: its trigger, where its news goes and on what model, and how it ends; under it, when it last ran, when it last had news, how many model runs it started today, how much news waits, and whether it is failing. `GET /v1/residents` carries the same rows. The list shows what a running watch is actually using; changing its server-owned files by hand does not edit it. The resident's home session and the threads you start with it open with a line for each of its saved watches, so after a rebuild it still knows what it is watching.

### When a command fails

A check that exits with a non-zero status, prints more than 1 MiB, or runs longer than its interval (at least a minute) and is stopped, is tried again after a wait that doubles each time, from a minute up to 15 minutes. At the fifth failure in a row, the home session gets one input with the command's last error lines, and the list shows the watch as failing until a run succeeds. A listener that exits, even with status 0, is retried the same way; a committed nonblank stdout line resets its failures. News that cannot be handed over, because its model name is unknown, waits, and the watch shows as failing with the reason.

### Limits

| Limit | |
| --- | --- |
| Watches a resident | 64 |
| `--every` | at least 10 seconds |
| A run's output | 1 MiB |
| A command line handed over | 2,000 characters; a longer line is clipped with “… [clipped]” |
| One input | 32 KiB; more news leads the next input |
| One post | 16 KiB of UTF-8 text, kept whole |
| News waiting | 4,096 pieces or 1 MiB; past that, posts are refused for retry, command lines are dropped and counted in the next input |

A watch's name follows a resident's: a letter, then up to 31 lowercase letters, digits and hyphens. It cannot be one of the resident's schedule names. The watch and what it remembers are files in `watches/` in the resident's session folder, which only the server writes.

## Controlling it from a script

Threads, running a schedule now, watches, and stopping a resident go through the server's API. These lines use the `razor_api` shell function from [Using Razor from scripts](scripting.md#the-local-api), which sends each request to the server with your local key:

```sh
razor_api http://localhost/v1/residents                                  # residents, timetables and recent runs
razor_api -X POST http://localhost/v1/residents/scout/run/morning        # run a schedule now
razor_api -X POST -H 'content-type: application/json' -d '{"resident": "scout"}' http://localhost/v1/sessions   # start a thread
razor_api -X POST http://localhost/v1/residents/scout/stop               # stop it; start does the reverse
razor_api http://localhost/v1/residents/scout/watches                    # its watches
razor_api -X PUT -H 'content-type: application/json' -d '{"text": "Call the city inspector back.", "at": "2026-11-19 09:00", "to": "home"}' http://localhost/v1/residents/scout/watches/inspector   # add a watch
razor_api -X PATCH -H 'content-type: application/json' -d '{"text": "Email the city inspector back."}' http://localhost/v1/residents/scout/watches/inspector   # edit it
razor_api -X POST -H 'content-type: application/json' -d '{"command": "ls ~/scout/inbox"}' http://localhost/v1/residents/scout/try   # try a check's command
razor_api -X DELETE http://localhost/v1/residents/scout/watches/inspector   # remove it
razor_api http://localhost/v1/residents/scout/projects                   # its projects, newest activity first
razor_api -X POST -H 'content-type: application/json' -d '{"name": "Garden"}' http://localhost/v1/residents/scout/projects   # make a project; its id is Garden, or Garden-2 when taken
razor_api -X PATCH -H 'content-type: application/json' -d '{"name": "Vegetables"}' http://localhost/v1/residents/scout/projects/Garden   # rename it; the id stays
razor_api -X POST -H 'content-type: application/json' -d '{"name": "Home"}' http://localhost/v1/residents/scout/groups   # make a group, id Home; GET lists them
razor_api -X PATCH -H 'content-type: application/json' -d '{"group": "Home"}' http://localhost/v1/residents/scout/projects/Garden   # put the project in it; null takes it out
razor_api -X PATCH -H 'content-type: application/json' -d '{"state": "ready"}' http://localhost/v1/residents/scout/projects/Garden   # set its state: noted, ready, building or live; null clears it
razor_api -X DELETE http://localhost/v1/residents/scout/groups/Home   # remove the group, keeping its projects
thread=$(razor_api -X POST -H 'content-type: application/json' -d '{"resident": "scout"}' http://localhost/v1/sessions | jq -r .session)
razor_api -X POST -H 'content-type: application/json' -d '{"resident_project": "Garden"}' "http://localhost/v1/sessions/$thread/move"   # file the chat in the project; null takes it out
razor_api 'http://localhost/v1/sessions?resident=scout'                  # its threads and fresh runs
razor_api http://localhost/v1/residents/scout/memory                     # its memories
razor_api 'http://localhost/v1/search?q=garden+plan'                     # search past conversations
```

Starting a thread prints its session id; open it with `razor --resume <id>`. A stopped resident stays stopped until you start it again or the server restarts; starting it runs each schedule it missed while stopped, once. A project's or group's name is one line of at most 80 characters.

## Every setting

| Setting | Default | What it does |
| --- | --- | --- |
| `cwd` | `<home>/residents/<name>` | The resident's folder, created when its home session opens if omitted, and fixed once made. |
| `startup` | your `startup` list | Its own startup list. |
| `model`, `effort` | project or server defaults | The defaults for the home session and each new chat, including chats in a resident project. Choose either setting to override just that one. A live call to the resident uses them too. Existing chats keep their settings. |
| `fallback` | your `fallback` | The models its home session and threads move to when a plan limit refuses theirs ([Hearing from it](#hearing-from-it)). |
| `night` | `"03:00"` | When its night comes, in local time. |
| `heartbeat.at` | required for a heartbeat | The times of day it wakes, `HH:MM`. |
| `heartbeat.days` | every day | The weekdays it runs on: `mon` to `sun`. |
| `heartbeat.text` | required for a heartbeat | The input it receives. |
| `heartbeat.model`, `heartbeat.effort` | the session's | The model and effort for that turn only. |
| `schedules.<job>.at`, `.days`, `.text`, `.model`, `.effort` | as for the heartbeat | The same, for one named schedule. At most 64 schedules are read. |
| `schedules.<job>.deliver` | `"none"` | `"notify"` ends the run with a note to you; `"ask"` with a question. |
| `schedules.<job>.fresh` | `false` | Runs each time in a thread of its own; once all inputs are answered and nothing it started is still running it closes, unless you wrote to it. |
| `schedules.<job>.startup` | the resident's list | A fresh run's startup list, in place of the resident's; its first input then holds only the server's and session's facts. |
| `schedules.<job>.to`, `.urgent` | a run of the agent, `false` | `to = "person"` sends you `text` as a note with no model; `urgent = true` lets its push through quiet hours ([Hearing from it](#hearing-from-it)). |
| `jobs.<way>.model`, `.effort`, `.startup` | the resident's | For the threads that `capture`, `share` and `siri` start ([Capture](configuration.md#capture)). |
| `carry_switches` | `false` | When its home session or a chat you have with it moves to a model of another lab, the new conversation opens with the old one as text, where that fits, instead of a [page](concepts.md#when-the-context-fills). |
| `external` | `false` | Marks a resident that talks to people outside the server: its mail and its helpers' mail to a mail-only pair carry a client-facing warning ([More machines](machines.md)). |
| `avatar` | none | Any name: the picture its home and threads wear unless a session chooses another, drawn from the built-in creature or `[brand.avatars]` sheet of that name, else as a neutral creature. No two residents share one, and the creatures `points`, `plumb`, `compass`, `sunup` and `acty` are for residents only ([Configuration](configuration.md#the-terminal-app)). |
| `person` | none | The id of a person under `[people]` whose questions it may answer while that person's `answering` is on, only where a ruling of theirs settles it; a plan waiting for Go still waits for the person. At most one resident names each person ([People](design/people.md#the-person-file)). |
| `sky` | none | A JSON file, relative to `cwd`, that a separately distributed phone client draws from. |
