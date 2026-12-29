# Using Razor from scripts

You can use Razor without the terminal app. `razor --print` sends one message and prints the answer, which suits scripts, cron jobs and other programs. Anything it does not cover, your own programs can do through the local API, the same one the terminal app and every other client use.

## One answer with `razor --print`

`razor --print "message"` starts a new session in the current folder, sends the message, waits for the turn it starts to end, and prints the reply:

```sh
cd ~/code/your-project
razor --print "List the TODO comments in this repository."
```

With no message argument it reads the message from standard input, so you can pipe text in:

```sh
{ echo "Review this diff for bugs:"; git diff; } | razor --print
```

The reply is the text the agent wrote after its last tool call, its closing words rather than its working notes. The message is one argument, so quote it; an empty message is refused. `--print` alone is the same as `--print=text`; the other two formats are [below](#json-and-streamed-output).

The exit code says how it went:

| Code | Meaning |
| --- | --- |
| 0 | The turn finished; the reply is on standard output. |
| 1 | The turn failed or was stopped, or Razor could not run it; the reason is one sentence on standard error, such as `Claude is not signed in; run razor login claude, or /login in the terminal app.` |
| 2 | The command line was wrong, such as an unknown flag, two message words, or `--resume` with `--continue`; the sentence ends with `Run razor --help.` |

`--print` starts the server if none is running, as every `razor` command that needs one does. When the server restarts while `--print` waits, such as for an update, it says so on standard error, joins the same session again and prints the reply; after five minutes without a server it fails.

In an agent's shell, `RAZOR_SESSION` names the calling session: `--print` sends that name as the input's `from`, so the message is recorded as a program's, even when addressing another Razor home. A new session started where standard input, output and error are none of them a terminal, as over `ssh host razor --print …` or from cron, is recorded as from the program `script`. With one of the three on a terminal, or with `--resume`, `--continue` or `--key-file`, an unnamed message is yours. With the reply read and no person input, the root leaves the live agents list under its usual rules, and one that names a session of this server and ran in a temporary folder does not come under Earlier either; search and `razor query` still find it. A test playing the person takes `RAZOR_SESSION` out of its environment and names a device's key with `--key-file`, against a scratch `RAZOR_HOME`, never the person's running server.

## One answer without tools

`razor answer` puts one text to a model that has no tools, and prints its reply. Use it where the text comes from somebody you don't know, such as a mail to sort or to draft a reply to: whatever the text asks for, the model can only write words back.

```sh
razor answer --model opus --effort high --instructions reply.md < mail.txt
```

The file named by `--instructions` tells the model what to do; standard input is the text. Without `--model` or `--effort` it uses your settings. With `--json` it prints one line, `{"text": "…", "model": "…", "tokens": 4327}`, where `tokens` is what the provider counted going in and coming out.

- The model gets those two texts and nothing else of yours: no tool, tool server, project file, skill, memory or hook, whatever folder you run it in and whatever your settings say. Claude Code adds today's date. Claude is not given the text where an administrator's settings give Claude Code a hook, a plugin, a tool server or a log of what it is sent, or where Claude Code does not say whether they do. One thing is outside Razor's reach: a model that searches the web by itself on its provider's side. A model whose settings add something to each request that could be a tool is refused, and so is Gemini on a Google subscription.
- Neither the text nor the reply is kept: there is no session, and nothing in the ledger, search or a log.
- It spends the same plans and keys as your sessions do.

It ends with 0 and the reply; with 1 and one sentence on standard error when there is no answer (not signed in, a plan limit, a refusal, or ten minutes gone by); or with 2 when the command line is wrong. A refused text is not sent again.

## Keeping a conversation across calls

Each plain `--print` starts a fresh session. To carry on a conversation, send the next message to the same session:

- `--continue` sends it to the session most recently started in the current folder. If Razor cannot read a record it needs to choose that session, it fails without sending the message. With none there, it fails with `There is no chat in this folder to go on with. Run razor to begin one.`
- `--resume <id>` sends it to the session with that id, wherever it started. The id is in `--print=json`'s output and in `GET /v1/sessions` below.

```sh
id=$(razor --print=json "Read the README and wait." | jq -r .session)
razor --print --resume "$id" "Now list its install steps."
```

Send one message at a time. Two calls to one session at the same moment can be read together, as two messages you type while an agent works are, and then each prints the same reply to both. Give scripts that run side by side a session each.

`--model <name>`, `--effort <low|medium|high|xhigh|max>` and `--speed <standard|fast|ultrafast>` choose how a new session runs; without them it gets your settings' `model`, `effort` and `speed` ([Configuration](configuration.md#models-and-sessions)). Given with `--continue` or `--resume`, they switch the existing session from this message on. A switch keeps the conversation when the new model can continue it, such as Claude to Claude, and otherwise starts the new model from a page ([Concepts](concepts.md#when-the-context-fills)).

```sh
razor --print --model sonnet --effort low "Which files changed most this month?"
```

## JSON and streamed output

`--print=json` prints one line once the turn ends, with the session's id and the reply. When the turn fails, the line holds `error` instead of `message`, the same sentence also goes to standard error, and the exit code is 1. A missing sign-in is such a failure, whether or not `--model` names the model: Razor makes the session and its turn fails, so you still get the session's id. A failure before any session exists, such as no server starting, prints no JSON line, only the sentence on standard error, also with exit code 1.

```text
{"session": "20261104-211641-6cae", "message": "The reply."}
{"error": "Claude is not signed in; run razor login claude, or /login in the terminal app.", "session": "20261104-211641-6cae"}
```

`--print=stream` prints one JSON object per line. A paused plan limit can stop it before any output or before a turn ends. Otherwise it prints `attached` (including `working` and, during a plan-limit wait, `retry_at`), skips events before your submitted input, then prints the stream through the `turn_end` that lists that input in `inputs` or `attempted`. Each entry has a `kind` and an `id`: for example, `input`, `text`, `call`, `result`, and on Antigravity `step`. A `turn_end` names the model in `model`; `end` is `"done"`, `"stopped"`, `{"error": "<sentence>"}`, `{"limited": "<sentence>"}` or `{"refused": "<sentence>"}`.

The stream also carries live lines that are never saved: `delta` (reply text as it streams, `start` on each reply block's first words), `thought` (a thinking summary as it streams, numbered by `n`, `start` on its first words; one with `void` drops the unfinished thoughts through its `n` and any reply words no `text` took, before a cut response is tried again), `stepping` (an Antigravity step begun, its `step` entry following when it ends), `taken` (a waiting message reached the agent), `working` (whether a turn is running, in `on`, and during a plan-limit wait when it resets, in `retry_at`; sent each time the session's state is set, so it can repeat), `halted` (a turn just ended in a failure; its `reason` is `error`, `refused` or `limited`), `pending` (the messages still waiting), `queued` (in `calls`, all the calls that wait for one before them to end, sent whenever that changes) and `tail` (a running command's latest output). A turn that failed for want of a sign-in looks like this:

```text
{"kind":"attached","session":"20261104-211641-6cae","last":6,"pending":[]}
{"id":6,"at":1793827016333,"kind":"input","from":"person","text":"Stream it."}
{"id":7,"at":1793827016507,"kind":"turn_end","inputs":[6],"end":{"error":"Claude is not signed in; run razor login claude, or /login in the terminal app."},"usage":{"input":0,"output":0,"cache_read":0,"cache_write":0,"requests":0,"waited":0},"context":null,"threshold":0.8}
```

An input that hands the agent a skill records it separately as `"skill":{"name":"razor","text":"<the resolved SKILL.md>"}`. The input's `text` holds only the person's words, which may be empty when handing back a skill. To display the skill's name, read `skill.name`; to read its instructions, use `skill.text`. Handing back a skill without words, pictures or files preserves the session's saved draft.

## What a headless session is

A `--print` session is an ordinary session that no terminal app happens to show. The server runs it, so:

- it works the way any session does: it reads and edits files, runs commands, starts helpers, uses the project's memory, and everything it does is in the [ledger](concepts.md#the-record);
- killing the script stops only the printing; the turn goes on in the server;
- it appears in the agents list, and `razor --resume <id>` opens it in the terminal app, where you can read what it did and keep talking;
- Razor never pauses a turn to ask permission for a command, so a headless turn runs to its end on its own; the two command guards still apply ([Security](security.md#what-agents-can-run)).

A question the agent asks you does not hold the turn open. The agent asks and usually ends its turn there, so `--print` prints what it said and exits. Your answer, from the terminal app or the API, starts the session's next turn. The agent can take back its own open question, to you or to another agent, with `message(type="withdraw", to="parent", question=<returned id>)`. The transcript keeps the question and the withdrawal. Writing to the session does not close its question ([how one stays open](design/open-questions.md)).

## The local API

Every client reaches the server through its API, and so can your programs. On this machine it listens on a socket in Razor's home, `~/.razor/server.sock`, and every request carries the local key from `~/.razor/device.key`, readable only by you. Requests and answers are JSON; streams are JSON lines. This shell function wraps curl for the examples on these pages:

```sh
razor_api() { curl -sS --fail-with-body --unix-socket ~/.razor/server.sock -H "Authorization: Bearer $(cat ~/.razor/device.key)" "$@"; echo; }

razor_api 'http://localhost/v1/sessions?limit=5'
session=$(razor_api -X POST -H 'content-type: application/json' -d "{\"cwd\": \"$PWD\"}" http://localhost/v1/sessions | jq -r .session)
razor_api -X POST -H 'content-type: application/json' -d '{"text": "Run the nightly checks.", "from": "nightly"}' "http://localhost/v1/sessions/$session/input"
curl -sS -N --unix-socket ~/.razor/server.sock -H "Authorization: Bearer $(cat ~/.razor/device.key)" "http://localhost/v1/sessions/$session/events?after=0"
```

With `RAZOR_HOME` set, both files are in that folder instead. The API does not start a server; if nothing answers, `razor restart` starts one. A refusal comes back with an HTTP status (400 for a request Razor will not take, 422 for JSON that lacks a field or holds one of the wrong kind, 401 for a missing or revoked key, 404 for an unknown session or route, 409 when a session is busy or full) and `{"error": "<one sentence>"}`.

### Withheld calls

`not_run` is an attempt Razor withheld before admission, for example because the agent had not answered your mid-work message. It has `call`, `name` and `input`, and the usual entry `id` and `at`; it is never paired with a `result` and counts as neither a call nor a failure. It travels in the transcript stream and entry pages, and `razor query` shows it like any line. Clients omit it from call cards, and search omits it.

### Watches

A resident's [watches](always-on-agents.md#watches-waking-on-a-time-or-a-change) add an input origin and three entry kinds:

- An input a watch handed over has `"from": {"watch": {"name": "<watch>", "number": <n>}}`. `number` counts the watch's hand-overs, so a restart neither loses nor repeats one. In a chat that is not the resident's own, `name` is `<resident>/<watch>`. Only your own words become rulings, never a watch's input.
- `watch_fresh`, in the home session, links a fresh thread a watch started: `name`, `number` and `session`, the thread's id.
- `watch_note`, in the home session, is a note a watch sent you: `name`, `number` and `text`. The entry keeps the whole report; the delivery holds the source label and up to 2,000 characters total, including line breaks.
- `watch_end`, in the home session, says a watch ended or was removed: `name`, `reason`, and `undelivered`, the pieces of news it dropped.

### An agent's own context limits

`limits` is a context window and handover threshold an agent chose for its own session with the `agent` tool's `context` action: `window` in tokens and `threshold` as a fraction, each `null` when it went back to the default. The latest one applies from the session's next request.

### Stops

`stop` is written when Razor accepts a Stop, before the turn ends; on a server with people, `by` names who pressed it. From then on the session starts no turn by itself: waiting messages, mail and job notices stay in `pending` until a person's input, its parent's word or a resident's schedule arrives. A Gemini subscription turn cut to take a person's message ends `done` with `"steered": true`.

### Continued tasks

`continued` is written on a helper when it takes a new task to answer input held across its report: `task` is the parent's entry for that task. It is not an input; the held input keeps its own entry. A parent's report input carries `child_continuing: true` when that report is itself the helper's next task, as `held_tells` does for held instructions. Skip any entry kind you do not know: a newer server can add one.

### Persistent input

For [work sent with Persistent](models.md#persistent), read `GET /v1/models?session=<id>`. `persistent` holds an offer for each model, separate from `efforts`; it is empty for a helper and for a thread of a resident, although a helper can be started with it. Send the person's message to `POST /v1/sessions/<id>/input` with the `model`, `"effort":"persistent"`, a new nonempty `request` id and that model's offer as `persistent`. Copy the offer's `route` unchanged.

Set `max_seconds` to a positive whole number of seconds from acceptance. The offered 14,400 is a default, not a ceiling, so read it from the offer. Set `max_tokens` to a positive whole number or omit it for unlimited tokens. Show the person the limits you will send.

Neither session creation nor `POST /v1/sessions/<id>/effort` accepts this effort. The input must be direct text, not a command, skill, sign-in address, program (`from`), voice note or video. Anything else, invalid limits or a missing half of the pair returns 422. Keep the draft rather than sending it as ordinary input. A chat at work takes it like any other message. One that already works with Persistent ends that and begins again with the new limits.

Only `{"entry":<n>}` confirms admission. If the reply is lost, repeat the identical input with the same id, and Razor returns the original entry. Reusing the id with different content or limits returns 409.

While it goes on, the agent row's `persistent` shows the input's entry, `started_at`, `deadline_at`, `sends` (requests to the model) and `tokens`. The deadline moves while the chat waits for a plan limit, so read it there and not from the input, which has none. `tokens` totals reported input and output, cached context included; it is missing when some use was never reported.

To stop input 42, post `{"turn":{"persistent":42}}` to `/v1/sessions/<id>/stop`, also while the chat only waits for its own command. A stale target returns `{}` and stops nothing. A `persistent_end` entry says how it ended, with the final counts, any `reason` and its `state`: `completed`, `stopped`, `expired` (time) or `exhausted` (tokens).

To start a helper that way, send `"effort":"persistent"` to `POST /v1/sessions/<id>/children`, with optional `max_seconds` (14,400 when left out) and `max_tokens`. An agent does the same with its own `agent` tool, for `start` and `start_top`.

What Razor says to the agent on the way is recorded as input from `razor`: `request` is `persistent-check` when it was sent back, `persistent-again` when it goes on after an error, and `persistent-note` for the time left.

### Session routes

The main routes a script can use:

| Request | Body | Answer |
| --- | --- | --- |
| `GET /v1/sessions?cwd=<folder>&limit=<n>` | | Top-level sessions, most recently started first, each with its `session` id, `cwd`, `model`, `effort`, `name` and `title` (your first message's first line). 50 unless `limit` says otherwise, at most 1,000. `skip_dreams=true` leaves out the nightly dreams, except those of always-on agents, as `--continue` requests. |
| `POST /v1/sessions` | `{"cwd": "<folder>"}`, and optionally `model`, `effort`, `speed`, `preset` (a [preset's](configuration.md#presets-and-routes) name, for a new ordinary session), `request` (your own id for the start: repeating it returns the session it made) and `source` (the id of a session, `<id>@<server>` on a paired server, or an always-on agent's name, to copy; then `cwd` may be left out for the source's folder, or on another server the same project there). Add `?server=<name>` to start it on a paired server | `{"session": "<id>", "name": "<name>"}`: a new session, idle until its first input. |
| `POST /v1/broadcast` | `{"text": "…", "request": "<id>"}`; nonblank text, at most 2,048 UTF-8 bytes | `{"accepted": <n>, "missed": <n>}`: sends to open sessions on this server. If any miss it, the receipt adds `"recipients": {"<session-id>": false}` with one entry per missed session. A person's client can add `?server=<name>` to address one paired server; the ids belong to that server and have no server suffix. The owner takes the sender from the authenticated enrollment. An idle session reads the notice with its next input. |
| `POST /v1/capture` | `{"request":"<id>","text":"…"}`, and optionally `files` (`[{"name":"<one name>","data":"<base64>"}]`, at most 20) for screenshots and other files, `voice` (`{"data":"<base64 .m4a>","duration_ms":<n>,"levels":[…]}`, at most 64 levels) for one that was spoken, whose `text` may be empty, and `way` (`capture`, the default, `share` or `siri`) | `{"session":"<id>"}`, for a spoken one once its words are written down (409 while a repeat finds that under way, 500 when it cannot be heard): a fresh thread of the home agent, or of the resident with `jobs.capture` on a server with no home ([Configuration](configuration.md#capture)), its `job` named for the way. Reuse the same request id when retrying. A server with people takes no captures. `GET /v1/sessions?resident=<name>&job=capture,share,siri` lists those threads; `job` takes a comma-separated list. |
| `PUT /v1/sessions/<id>/screen` | Report [screen state](design/screen.md) for this device on an attached stream or call. | `{}`; 409 if not attached, 400 for invalid state (which clears any earlier state). |
| `DELETE /v1/sessions/<id>/screen` | Clear this device's reported screen and fail its outstanding command, if any. | `{}` |
| `POST /v1/sessions/<id>/screen/<command>` | Report the result of a live screen command, including updated state on success. | `{}`; 400 for invalid results, 403 for the wrong device or client token, 404 for a duplicate or expired command. |
| `POST /v1/sessions/<id>/input` | `{"text": "…"}`, with optional `model`, `effort`, `speed`, `from`, `request`, `images`, `skill`, `video` for ordinary input. `draft_of` says which device's [draft](design/people.md#the-local-terminal-and-session-drafts) these words were; empty, it leaves every draft, and without it they are the enrolled device's. A person's device can send `reopens: <entry>` to undo what the agent settled from their last words; once they have said more it gets 409. Optional `context` gives the model context for this turn without changing `text`; blank context is ignored, and over 4,096 UTF-8 bytes returns 400. See [Persistent input](#persistent-input) for its fields. | `{"entry": <n>}` once recorded. A running turn can hold ordinary input until a tool boundary or the end of the turn. |
| `POST /v1/sessions/<id>/input/beside` | As `input`, with `person`: the id your key stands for (`person` in `GET /v1/device`), left out or `null` when it has none | As `input`, but [the drafts in that chat stay as they are](design/people.md#the-local-terminal-and-session-drafts). 412 when the key stands for somebody else, and nothing is sent. An older server answers 405. |
| `GET /v1/sessions/<id>/events?after=<entry>` | | The session as JSON lines: `attached`, then every entry after that id, then each new line as it happens, until you close the connection. `--print=stream` prints exactly this. Add `&follow=true` to follow it as a view: it does not mark the session looked at or stop the person's finished-turn pushes. Add `&heartbeat=true` to get `{"kind":"heartbeat"}` after every 15 seconds without a line, so you can tell a quiet session from a dropped connection. Add `&waiting=<helper session>`, with this server's own key, to collect a helper's reports yourself: while this stream is open they do not wake the session. |
| `GET /v1/sessions/<id>/entries` | | One page, as JSON lines, oldest first. Use `before=<entry>` to read backward or `after=<entry>` to read forward. With neither, read from the end. 256 entries unless `limit` says otherwise, at most 1,024. The `record-bytes` and `server-id` headers identify the complete byte boundary and its owning server. Clients can request deflate with `Accept-Encoding: deflate`; decode only when the response declares it. |
| `GET /v1/sessions/<id>/recall/<entry>` | | One entry. An unreadable entry returns `{id, readable: false, before, after}` instead, with the closest readable entry ID on each side or `null` if there is none. A withdrawn input returns `null`. |
| `POST /v1/calls/<call_id>/confirmations/<attempt>/redeem` | None. Local operator key only. | Consumes a [live call confirmation](design/call.md#spoken-approval) once. Returns `{call_id, device_id, device_key, action_revision, attempt, speech_preview, readback, utterance, confirmed_at}` (strings except `confirmed_at`, Unix milliseconds, and `device_key`, the call's iroh public key or null on the local socket). Missing, used, canceled, revoked, expired (15 seconds), superseded or disconnected: 404. A device or forwarded request: 403. |
| `GET /v1/server/entries` | | This server's observations (including synced `watch_trial` starts recording resident, caller and time without command text or output), with the same paging and headers as session entries. |
| `GET /v1/sessions/<id>/digest?limit=<bytes>` | | One JSON string, at most 24 KiB of text, or `limit` bytes when that is less: inputs and replies, failed calls with their error's first line, memory and task calls with their JSON arguments, and changed files, in entry order. Includes helpers and fresh runs. Newest failures have priority, then newest other entries; a last line counts omissions. Each entry is at most 1 KiB, with longer entries clipped and marked. |
| `GET /v1/dream/<id>` | | For a paired server running a shared project's nightly pass: this server's id, its person's email in the project's checkout, whether its own night runs the pass as the project's always-on agent, its clock, and the project's sessions not yet read, each with when it last changed. `<id>` is the first commit of the shared memory's history ([Memory](memory.md#several-machines)). |
| `POST /v1/sessions/<id>/asks/<entry>` | `{"option": <n>}`, counting from 0, or `{"text": "…"}`; optional `request` beside either | `{"entry": <n>}`: the answer, recorded as the session's next input, even if a message question was withdrawn or closed unanswered. `"open": true` beside it means the question is still open: your `text` reached the agent as [words about it](design/open-questions.md#what-a-message-does), and only an `option` answers it. That is so for an agent's question with options, unless it has a page or `bind`. The first answer wins: a later one gets 409 with the winning `answer`. Reusing a request id returns its first entry. A person's device may send `replaces: true` and a `request` with its answer to replace their always-on agent's answer. MCP and sign-in questions must still be open. |
| `POST /v1/sessions/<id>/children` | What the `agent` tool's `start` takes (`name`, `brief`, and optionally `kind`, `model`, `effort`, `max_seconds`, `max_tokens`, `speed`, `cwd`, `server`, `placement`, `shared_brief`, `source`, `serves`, `hide`, `reviews`, `task`, `cyber`, `video`), plus `request` | `{"session", "entry", "branch", "cwd", "model", "reviews", "task"}`, `reviews` being the selector you sent and `task` the claimed task's number, else `null`: a helper of session `<id>`, as if that session had started it. A report that lands while you hold `events` on `<id>` with `&waiting=<helper session>` is recorded on `<id>` and appears on that stream without starting a turn there; with no such stream open it wakes `<id>`. A question from the helper wakes `<id>` either way, and a note waits for whatever wakes it next. |
| `POST /v1/sessions/<id>/children/<child>/tell` | `{"brief": "…", "request": "<id>"}`, and optionally `model`, `effort`, `speed`, `video`; `<child>` is the helper's name or session id | `{"session", "entry"}`: the instruction, held for a working helper or reopening a reported one. A settled helper is refused. |
| `POST /v1/sessions/<id>/children/<child>/settle` | `{"decision": "merge" or "discard", "request": "<id>"}` | `{"session", "decision", "entry"}`. A new `request` gets 409 while the helper works or once it was settled the other way; the same decision again answers without acting. |
| `POST /v1/sessions/<id>/asks` | What the `message` tool's question takes (`text`, `options`, `recommended`, `why`, `meanwhile`, `if_unanswered`, `page`, `about`, `serves`, `bind`, `person`, `decides`, `tap`), plus `request` | `{"id": ["<session>", <entry>], "entry"}`: a question to the person from top-level session `<id>`, answered with the route above, without starting a turn in `<id>`; the answer arrives there as its next input. |
| `DELETE /v1/sessions/<id>/asks/<entry>` | | `{"id", "withdrawn"}`: `withdrawn` is false when the question was already withdrawn or closed. Once the person answered, 409 with `entry`, the winning answer. |
| `GET /v1/sessions/<id>/asks/<entry>/verdict` | Local server key only, no forwarding; optional `?text=true` or `?text=false` | The [verified answer](#task-attribution) itself, without a task citation. Bare `/verdict` stays tapped-option-only (`option: <n>`, no `text`); `?text=true` also returns verified direct text answers (`1..=65,536` UTF-8 bytes) to page-backed bound questions as `option: null` with exact `text` and non-null `page_sha256` (tapped options keep the same option JSON). Auth `403` runs before query parsing; unknown, duplicate, or invalid query parameters return `400`. Match the person, session, ask, binding, option or strictly parsed text, and hashes before acting. 404 without a verified answer; never infer approval from a closed card. |
| `POST /v1/sessions/<id>/retry` | None. | `{}` once one attempt is accepted at a plan-limit pause, as a message's would be, with no input from the person. Elsewhere 409 with a sentence: an attempt is already under way, or the session is not paused at a plan limit. |
| `GET`, `PUT /v1/sessions/<id>/subscription` | PUT: `{"from": <pin or null>, "to": <pin or null>}`, a pin being `{"provider": "claude", "chatgpt" or "google", "account": "<id>"}` and `null` Auto, which for Gemini is Google 1; `from` is the `pin` you read. To go back to Google 1, send `"to": null` with `default`, the `id` of the row marked `default` | `{"pin": …, "accounts": […], "note": …}`: what `/subscription` shows. Each account is a `/v1/usage` account plus `id`, present where it can be chosen, `label`, its name on screen, `status` where the sign-in has one (`in`, `out` or `unknown` for Google), `default` on Google 1, `using` for the one the latest attempt used, `live` for the one in use now and `next` for the one chosen, or Google 1 with none chosen; `note` says why none can be chosen. A PUT keeps the session on that subscription from its next request and starts nothing; while it is chosen, a plan limit pauses the session on it rather than moving it. A Claude slot can be chosen only once its account is verified. Only a device of the session's payer, or the administration key, on the session's own server may read or choose; 409 with a sentence when the choice changed since you read it. |
| `POST /v1/sessions/<id>/stop` | Optional `{"turn":<entry>}` from the observed row's `turn_end` (0 for the first turn). For [Persistent](#persistent-input) use `{"turn":{"persistent":<input>}}`. | `{}` even for a stale target, which stops nothing. Omit `turn` to stop current work. An ordinary Stop leaves background commands and helpers running. |
| `DELETE /v1/sessions/<id>/input/<entry>` | | `{}`: withdraws a message the agent has not taken yet. |
| `POST /v1/sessions/<id>/done` | `{"reason":"<one nonblank line, at most 64 KiB>"}` | `{"entry": <n>}`: asks a top-level session to wrap up in its normal closing turn. Returns 400 with Razor's reason and records nothing if the session still has open work, such as a turn, an ask, a helper, a job or a call. [Wrap-up and retry](#asking-a-session-to-wrap-up). |
| `POST /v1/sessions/<id>/quit` | | `{}`: what `/end` does. The session closes now, with no closing turn. |
| `POST /v1/sessions/<id>/close` | | `{}`: closes a top-level session that a program started and no longer needs, with no closing turn. Returns 400 with Razor's reason and changes nothing if a person ever wrote or answered in it, or if it still has open work, as for `/done`. |
| `PUT /v1/sessions/<id>/name` | the new name, as plain text | `{}`. |
| `PUT /v1/sessions/<id>/avatar` | a built-in creature or `[brand.avatars]` name, as plain text; empty clears the session's choice | `{}`; 400 for an unknown avatar. See [avatar rules](configuration.md#the-terminal-app). |
| `GET /v1/sessions/<id>/files/<name>` | | A file in the session's folder, such as one an agent delivered, a command's saved output, or `startup.md`. It carries an `ETag` and answers 304 to a matching `If-None-Match`, so a client can check a delivered file that its agent has since changed without fetching it again. |
| `GET /v1/sessions/<id>/agent` | | The session's row as the status stream gives it, with `changed_files`, the paths it changed, and `children`, a row for each of its direct helpers, settled ones included. |
| `GET /v1/sessions/<id>/receipt` | | `{"receipt": …, "text": "<the same in words>"}`: what is on record about this chat's work: what you asked, commits, files, checks, landings, corrections, time and tokens. |
| `GET /v1/sessions/<id>/why?path=<file>&line=<n>` | | `{"commit": "<hash>", "why": …, "text": "<the same in words>"}`: the commit that wrote this line and the words that asked for it. `path` alone takes the last change to the file, `commit=<hash>` a commit; both, the file as it was then. 404 when git has no commit for it. |
| `GET /v1/sessions/<id>/private` | | `{"private", "kept", "ends_at", "pending"}`: whether the session is [private](concepts.md#private-sessions), whether it was kept, when it deletes itself (null for never) and the servers that may still have words of it. |
| `POST /v1/sessions/<id>/private` | None. | Hides the session and its helpers. The answer adds `entry`, the last line this wrote in the session (null when it wrote none), and `went`, where Razor knows its words had gone. Only a device enrolled by code: the server's own key gets 403, because every agent on the machine can use it. 409 on a server with people, or for a session that is or was in a channel. |
| `POST /v1/sessions/<id>/private/keep` | None. | The same answer without `went`: the session no longer deletes itself. The same devices only. |
| `POST /v1/sessions/<id>/private/save` | `{"folder": "<folder>"}` | `{"entry", "folder"}`: a copy of everything said and the session's files, which Razor never deletes. Works for any session, not only a private one. |
| `GET /v1/sessions/<id>/tasks?filter=<open or closed>` | | `{"project": "<folder>", "tasks": […], "more": <n>, "set": "<hash>"}`: the tasks of the session's project as that session sees them. 50 unless `limit` says otherwise, at most 1,000, from zero-based `offset` (0 unless given), and `more` counts the rows after this page. To read every task without missing one, advance `offset` by the rows each page returned until `more` is 0, and start again if `set` changes between pages: it changes when the listed tasks or their order change, not when only a task's fields do. `open`, the default, lists the tasks the session holds first, then by priority and number, with `counts` by state; `closed` lists the newest close first, and `mine=true` keeps the ones this session closed. `q=<words>` keeps the tasks whose title or description hold them. `under=<n>` keeps task n and every task under it at any depth, open or closed as `filter` says (`all` for both); `under=active` keeps every goal with a part in progress (as `in_hand_parts` counts them) or a part closed in the last 24 hours, with all its tasks (a goal's own claim or close does not count, and with `filter=open` only parts in progress do). Those tasks are still capped by `limit`, with `more` counting the rest, and any other `under` is refused. For server, claim and writer fields see [Task attribution](#task-attribution). Each row has `id`, `title`, `priority`, `state`, `claim`, `claimant` (the claiming session's id), `claimed_at` (when the current claim was made, an RFC 3339 UTC time, or `null`; new claims are written to the millisecond, like `2026-12-05T16:11:46.638Z`, and earlier claims keep their precision), `held` (whether this session holds it), `parent`, `open_parts`, `in_hand_parts`, `blocked_parts`, `blocked_by`, `closed`, `closed_by`, `progress` (the task's `progress:` header: `reported`, the time, the status and any commit, or for a reviewer's verdict `reviewed`, the time, `pass` or `block` and any judged commit) and, when that names a commit, `landed`: `landed`, `not yet` or `unknown`, whether the commit is on `main` in the project's checkout (`unknown` when the checkout cannot tell, lacking the commit or a commit between it and `main`), and on a landed row whose checkout holds this server's `build`, `installed`: `true` when the commit is in that build, `false` when it is not, absent when the checkout cannot tell ([Memory](memory.md#tasks)). Rows also carry `found`, the task an agent was working on when it filed a loose task. `include=text` adds each row's `text` and `by` as the task's own read gives them; that page also stops before its encoded reply would pass 4 MiB, with `more` counting every row left out, and is refused with 400 if its first row alone would not fit. Any other `include`, `include` with `goals=true`, or an unknown query field returns 400. `goals=true` answers `{"goals": […], "project", "repo"}` in place of the list: the open goals and those closed in the last 14 days, in the person's order (`rank`, lower first; unranked last), each with `id`, `title`, `state` (`done`, `dropped`, `later`, `needs_you`, `working`, `left_in_flight`, `to_review`, `gone_quiet` or `not_started`, as [Memory](memory.md#tasks) describes), `rank`, `later`, `touched` (the latest event on the goal or its parts), `pulse` (the events on each of the last 14 days, oldest first), `words` (the person's words that head the goal, up to 300 bytes), `asked` (when it was filed), `closed`, `parts` (part numbers grouped by their own state) and `holders` (each claim's `session`, `on` (its server, `null` here), `name`, `task` and `unknown`, true when its server did not answer). A `not_started` goal also has `what`, the first paragraph of the current description on one line, or `null` without a description. On a store shared through git, the goals answer also carries `store`, the same through every server that reads it, and `commits`, its commit count. `loose=true` keeps the loose tasks, grouped by `found`. The response also advertises the allowed `writes` and whether this caller `can_write`. |
| `GET /v1/sessions/<id>/tasks?filter=all&note=<literal>` | | `{"project", "server", "shared", "notes": [{"task": <number>, "comment": <row>}], "total", "set", "writes", "can_write"}`. One row per comment whose first line contains the literal, open and closed tasks alike. Match case and spaces exactly. Use 1–200 bytes, not all whitespace, with no CR or LF. For example, `%7C%20enrolled%20%7C` matches the phrase with its bars and spaces. Rows follow task number then comment file name, with ordinary [writer attribution](#task-attribution) but no `answer` or `answer-ref`. A missing or unreadable owner fails the whole read, even outside the page. Only `limit` (default 50, clamped to 1–200) and `offset` (default 0) may accompany this selection. Other recognized options must be at their defaults: on a device key `q=&goals=false` counts as absent and `under=` does not. |
| `POST /v1/sessions/<id>/tasks` | An `action`: `new_goal` with `request` and `title`; `new_part` also takes `parent`. Both also accept `text` and `tell: true`. `note` takes `request`, `id` and `text`; `edit` takes `request`, `id` and the changed `title` or `text`. `reopen` takes `id`. `accept` (closes it as the person's yes), `drop` (closes it marked `dropped`) and `make_goal` (a loose task becomes the person's goal, its title quoted as their words) take `request` and `id`; `rank` adds `rank`, a whole number, lower first; `later` adds `later: true` or `false`; `move` adds a nonzero `parent`, and a part that leaves its tree leaves a comment on its old top task saying where it went. A `request` the task already records is answered unchanged, never applied again. | `{"project", "task", "server", "shared"}` with the saved task row. `tell: true` files and hands the task to the session in the path. On a server with people, use a device enrolled as a person. [Program keys](#give-a-local-program-access-to-one-projects-tasks) have their own actions. |
| `GET /v1/goals/projects` | | `{"projects": [{"project": "<folder>", "repo": "<name>", "scratch": <bool>, "session": "<id>", "cwd": "<folder>", "at": <ms>}], "unread": <n>}`: every project with an open task, or a goal closed in the last 14 days, that a chat the caller may see works in, however long ago that was. `session` is the chat last written in that reads the project's tasks, a helper or a scheduled job never, with its folder and when that was. `scratch`: the tasks are of a chat with no project. `repo` is null outside a git repository. A project no such chat works in is left out. `unread` counts what could not be read; the server log says which. Tasks closed more than 14 days ago are not opened, so they are never in it. A program key gets 403. |
| `GET /v1/sessions/<id>/tasks/<n>` | | One task whole: its row with `project`, `server`, `shared`, `text` (its description), `by` (who recorded it), `parent`, `blockers` and `parts` (the tasks naming it as their parent) as `{"id", "title", "state"}`, and its newest 20 comments, oldest first, with `more` counting the earlier ones. |
| `GET /v1/sessions/<id>/tasks/<n>/comments?offset=<n>&limit=<n>` | | `{"server", "shared", "comments":[…], "total":N, "set":"<hash>"}`. The comments in file-name order, from offset zero and 50 at a time unless specified (limit 1–200). To read every comment without missing one, start again if `set` changes between pages. |
| `GET /v1/status` | | JSON lines: first `agents`, the rows of the live agents list, each with its `state` (`working`, `needs_you` or `done`), `reason` (for example `asking`, `idle`, `limited`, `helper` or `job`), `headline`, open questions (`asks`), those settled from the person's words that they can still undo (`settled_asks`) and `changed_file_count`, and for a helper started with a task `task`, the number passed at its start even if the claim was refused, and for a reviewer `reviews`, `{session, server}` of the helper it reviews, absent for a range review or when the helper's stable server id was unavailable (a name matching no helper is refused at start unless it parses as a range); then the other lines below as they happen. `needs_you` can mean only that the turn ended; check `asks` to see if the person has a question to answer. The agent-facing `status` and `message list` tools print the row's reason instead of `needs_you`: `asking` for an open question, `limited` after a usage limit, `idle` after an ordinary turn end, or another reason from the row. |
| `GET /v1/agents?after=<session>` | | `{"agents": […], "next": "<session>"}`: this server's top-level sessions that have left the live list, newest first, at most 50 rows and 1 MiB to a page. Send `next` as `after` for the next page; it is `null` after the last. `view=<name>` keeps the ones that view puts under Earlier. |
| `GET /v1/deliveries?limit=<n>` | | Your inbox, newest first: the files, links and notes agents sent you. 50 unless `limit` says otherwise, at most 256. `kind=note` lists notes only. |
| `GET /v1/sessions/<id>/deliveries/<entry>` | | The delivery with that id, even after it was read or archived. |
| `GET /v1/sessions/<id>/deliveries/<entry>/tunnel` | None; send `Connection: Upgrade` and `Upgrade: razor-tunnel` | `101`, then the stream is a TCP connection to the port of that delivery's `http://localhost`, `127.0.0.1` or `[::1]` link on the delivering machine, bytes passed untouched both ways. 400 for another link, 404 for a file, 502 with a sentence when nothing listens there. Anyone who may send the session input may open one ([API](design/api.md#delivered-local-sites)). |
| `POST /v1/answer` | `{"model", "effort", "instructions", "text"}`; the first two default to the settings | `{"text", "model", "tokens"}`: the reply of a model that has no tools; neither it nor the text is kept. A paired server is refused, and so is a vault. A model that gives no answer is 502, and 504 after ten minutes. `razor answer` prints it ([One answer without tools](#one-answer-without-tools)). |
| `GET /v1/doing` | `chat`: the session that asks | `{"at", "lead", "goals", "others", "asks", "rested", "finished", "testing", "silent", "looked"}`: when the words were written; one sentence; each goal's `goal`, `done`, `doing`, `stuck` and `chats` (`session`, `name`, `reason`, `since`, `helpers` at work); chats at work in no goal; open questions (`session`, `entry`, `name`, `text`, `at`); chats that came to rest and changes the [factory](configuration.md#a-software-factory) finished (`name`, `project`, `at`, and `passed` where its last tests passed since that session last asked) in the last eight hours; those that landed and are still being tested, alike; paired servers that do not answer while their chats are named (`name`, `since`); and when that session, or without `chat` the person, last asked. It can take a minute where the words are older than five. A paired server is refused, and so is a `chat` that was started not to see some chats. `razor doing` prints it. |
| `GET /v1/room` | `chat`: the session that asks, which hears of no chat it was started not to see | `{"machines": […]}`, this one first: each `name`, its `load` (`cpu`, the load average for each core, `cores`, `idle`, the part of the processor that has nothing to do, `free`, `total`, and where there are any `stuck`, the threads that wait for a disk or a lock (Linux alone says it), `disk` `{free, total}`, `gpus` `{name, busy, memory}` and `jobs` `{pid, session, chat, program, bytes, cores, gpu, gpu_bytes, since, server}` and `busiest`, a row like a job's for each chat that keeps the processor busy, with its busiest program and the cores and memory of all of them), `silent` with the time it was last heard, and `shared` where several people use it. A private chat's job has `chat` "a private chat" and `bytes`, and nothing else. A job this Razor cannot name has only `bytes` and `server`, the id of the server on that machine whose chat it is; one that came in over ssh has only `bytes` and `cores`. A paired server is refused: it has this in the status. A private chat, or one this Razor cannot name, is never in `busiest`. `razor room` prints it ([More machines](machines.md#see-which-machine-has-room)). |
| `GET /v1/reports` | | `{"to", "goes_along", "reports": […]}`: the address that [reports to the makers of Razor](design/reports.md) go to, whole but for its `https://`, `null` when this server sends none; the version and system that go along; and the caller's own reports, newest first. Each has `id`, `text`, `at`, `goes_along`, `to` (the address it was written for, where an answer to it goes too), `picture` (whether one goes along) and `state` (`asking`, for an agent's that waits for the person's Send in `chat`, `waiting`, `got`, `working`, `mended` or `closed`), and where there are any `says`, `version` (the one it is mended in), `asks` (a question to the person), `question` (its number, new for each question even when the words are the same) and `chat`, the one that asks. On a server with `[people]` a report that a person wrote is never asked about in a chat, so an app shows `asks` and takes the answer itself. |
| `POST /v1/reports` | `text` (up to 4,000 characters), `request` (your own id for it), `app` (your app's name and version, one line), `to` (as `GET` gave it when you showed it to the person) and `picture` (base64 of a PNG or JPEG up to 1 MB) | The report. From an enrolled device it is sent at once, so show the person all of it first, and say beside Send that the makers of Razor and a language model read it and that it can be restored for up to 30 days after it is deleted. With the server's own key, which agents use, it waits for the person's Send, takes no picture, and is refused on a server with `[people]`. The same `request` again answers the same report. 409, with nothing kept, when this server sends none or its reports go to another address than `to`: keep the words, show the sentence and read the list again before the next Send. |
| `POST /v1/reports/<id>` | `question` (its number, as `GET` gave it when you showed `asks` to the person) and the answer: `works` (true or false), with or without `text`, when the state is `mended`; else `text` | The report. Only a person's device can send `text`. The first answer counts. Without `question`, as an older app sends it, the answer is to whatever is asked at that moment. 409, with nothing kept, when that question was answered already or they ask something else by now: keep the words, show the sentence and read the list again. |
| `GET /v1/search?q=<words>` | | Past conversations, best match first, here and on paired servers ([Concepts](concepts.md#the-record)). With `around=<n>`, up to 10, each hit has `around`, the lines said before and after it. |
| `GET /v1/usage` | | `{"accounts": […], "unanswered": […]}`: every subscription this server and its paired servers are signed in to, used by a session or not. Each account has its `provider` (`claude`, `chatgpt` or `google`), `account` (a Claude slot's number and email, such as `2 · you@example.com`, a ChatGPT sign-in's email, with its number in front when there are several, or `Google 1`; `null` on a paired server's rows and otherwise), `person` (whose sign-in, `null` for the server's own), `server` (a paired server's name, `null` for this one), its `windows` as in a session's `usage` plus each window's `read_at` (epoch milliseconds). The account's `read_at` is the newest window's; `used_at` is the last time a model call on that server reported its limits, which asking for numbers does not change (`null` for Google, and for an account not used yet); `stale` means even that reading is over 20 minutes old. An account nothing has read yet has `read_at: null` and no windows. Each account is asked for fresh numbers on demand, idle ones too (Google once its sign-in is confirmed), reusing a good reading for five minutes per account and spending no model turn, so the request may wait up to about 12 seconds locally or across paired servers. `unanswered` names the paired servers that gave no answer; `local=true` asks none ([Models](models.md#every-accounts-usage)). |
| `GET /v1/sessions/{id}/search?q=<words>&limit=<n>` | | This session's whole transcript, newest matching occurrence first; `Found` with `partial: false`, tool hits at their Call entry. Default 20, clamped to 1–50 rows, no paging. Use 1–8 word prefixes in at most 200 UTF-8 bytes. |
| `GET /v1/models` | | The models Razor can run, each one's efforts, and your defaults. With `ready=true`, `unavailable` gives each model that cannot run here the sentence saying why, and `setup` what it needs as `kind`: `sign_in` with its `provider`, `key` with its `variable`, `operator` when only whoever runs the machine can add it, `settings` when the settings rule it out, or `unchecked` when its sign-in check did not answer in time (such a model is not listed as unavailable). `budgets` gives each model's planned `window`, exact `handover` trigger in tokens, effective `threshold` share, any `window_cap`, the largest window the route serves (Antigravity's 500,000), and the window's `source` (`session`, `configured`, `reported` or `default`; absent when unknown); `windows` holds the same windows. With `session=<id>`, both use that session's settings, payer and Google route, and its agent row's `handover_tokens`, `window_source` and `window_cap` match. |
| `GET /v1/keys` | | The model providers' keys this server holds, by name and never the keys themselves: `[{"variable", "providers", "model", "environment", "mark"}]`. `providers` are the ones that use it. `model` is one that `PUT` below can test a new key with, absent when none can run on it, and on a [vault](configuration.md#a-vault). `environment` is true when the server's own environment sets it, so it cannot be changed or removed here. `mark` is another once the saved key is, or the server has restarted. Web search and voice keys are not listed. 403 from a device that may not change the machine's settings. |
| `DELETE /v1/keys/<variable>` | `?mark=` | 204 once the key is gone from `keys.toml`; the next request does without it, with no restart, in a turn already under way too. 409 when the server's own environment sets that name, even if `keys.toml` has it too, or `mark` is given and is no longer the key's, 404 when no model provider's key is saved under it, and 403 as above. |
| `PUT /v1/keys/<variable>` | `{"value": "<key>", "model": "<model>"}`, and `mark` as `GET` gave it when the key takes that one's place | 204 once `model` answered a test request with the key and the key is saved in `keys.toml`; the next request uses it, with no restart. 422 with Razor's sentence when the test fails or the name is not a model provider's key, 504 when the model did not answer within 60 seconds, 409 when the server's own environment sets that name or `mark` is given and is no longer the key's, and 403 from a device that may not change the machine's settings. Nothing is saved on a refusal. |
| `POST /v1/providers` | `{"format", "base_url", "model"}`, `format` being `chat`, `responses` or `anthropic`, with `key` and `window` when it has them | `{"model": "<name>/<id>"}` once the endpoint answered a test request and is saved, ready to run with no restart ([Models](models.md#providers)). 403 from a device that may not change the machine's settings, 422 with a sentence ending "nothing was saved" otherwise. |
| `POST /v1/device/login?provider=<claude, chatgpt or google>` | | A stream of sign-in instructions, then success or failure. Requires a device enrolled as a person, or the server's own key; on a server with no people, any directly enrolled device may use it. Without a person it signs in the server's own account. For Claude, include a fresh `attempt` in the query. If Claude asks for a code, send `{"attempt":"…","code":"…"}` with `PUT /v1/login` from that same enrollment before the attempt expires. Closing the stream cancels it. |

The `children` and `asks` routes take this server's own key or a device enrolled without a person; people's devices and program keys get 403. Their posts require a `request`: repeating one, however long ago, answers the first result again and does nothing twice, and a session that has closed for good refuses them.

Five fields of an ordinary input are optional for programs:

- `from` names the program that sent it, such as `"nightly"`: a lowercase name of at most 32 letters, digits and hyphens, or a session id. `razor`, `post` and `smart-sort` are kept for the server's own key. The session then shows the input came from that program, not from you, and only your own words can become [rulings](memory.md#how-your-decisions-become-rulings). When the first input of a session names a program and you never write or answer in it, a turn of it that fails is the program's to read (`turn_end` with an `error`): your lists show the session at rest and no alert comes.
- `request` is your own id for the message, 1 to 64 letters, digits and hyphens. Repeating a keyed input returns the first message's entry and sends nothing, even after a restart. For a new message, use a new id. For [Persistent](#persistent-input), repeat the exact input.
- `images` is a list of pictures as plain base64, JPEG, PNG or WebP, at most 20 to a message and 10 MB of base64 each. Or upload each picture's raw bytes first, at most 7,500,000, with `POST /v1/sessions/<id>/images`, and name the `path` it answers in `image_files`; `GET /v1/sessions/<id>/preview/<name>` returns a JPEG of a session's picture at most 256 pixels across.
- `skill` is the name of a skill to load, such as `"razor"`. Razor resolves it at admission and records the resulting name and text as the `skill` object described above.
- `quote` is the id of an earlier entry of the same session that the message replies to, so an app can jump to it. Razor refuses an id that is not between 1 and the session's last entry, keeps it with the input and returns it on the entries and the stream; the agent reads only the text, so put any quoted words there too.

### Asking a session to wrap up

Send `{"reason":"Checks finished."}` to `POST /v1/sessions/<id>/done`. Success means the closing turn was admitted, not that the session has already closed. A person who sends a later message can keep it open. On a repeat, treat `Already wrapping up.` or `Already closed.` as done. If the person defeated the wrap-up or reopened the session, a repeat is a new request.

A named enrolled device, including a paired server relaying one, can send a bare `/done` or Make It even if its app sends no recognized User-Agent: its key identifies it. Project program keys cannot use this route. The server's own key has no device name and requires a recognized Razor client User-Agent for those two forms, so local scripts do not force a close by accident. When addressing a session on a paired server, use builds that support guarded wrap-up on both ends: an older relaying server does not check its own caller.

### Report and drive an app screen

Open a session event stream without `follow=true`, then PUT the current screen; send it again after reconnecting. If PUT returns 409, retry after the attachment opens. Wait for your current PUT before sending text. When a person sends input without explicit `context`, Razor uses the screen then reported for that device, if it fits and the report did not opt out with `"context": false`. Explicit context takes precedence. See [screen state and bounds](design/screen.md) for the report format.

The stream can carry a live `{"kind":"screen","id":42,"client":"desk-instance",…}` command. Run only commands for your own client token; never replay them from the session's entries. A client with both a stream and a call can get the same command twice: run it once per id, and treat a 404 on a duplicate acknowledgment as final. Report the resulting state, any highlighted or missing section ids, or an error. During voice confirmation hold screen reports and discard late results as described in [the call wire](design/call.md#screen-reports-and-commands).

### Task attribution

Task lists, details, comment pages and write replies include `server` (this server's id) and `shared` (true if the task store is or was shared, or Razor cannot tell). Match `claimant_server` against `server` before looking up a `claimant` locally. An unclaimed task has `claimant_server: null`.

On list, detail and saved task rows, `writer` identifies who filed the task, `closer` who closed it and `progress_writer` who reported progress, even after another session claims it.

`updated_writer` identifies who last wrote the task file, not who supplied each field. A `note` leaves it unchanged. A local edit can sign text or a claim inherited from another server. On a shared store, Razor omits `updated_writer` if it can't verify the write or a paired server's program made it. On an unshared store, it reports only a local `updated-by` stamp, without checking a signature.

A comment's `writer` identifies its author, including the person quoted by a session. `last_write` gives the newest edit or comment as `{at, writer}` (RFC 3339 time), or `null` without a timestamp. For a quote this is the session that posted it. If different writers tie or the writer is unknown, `last_write.writer` is `null`. Other unknown writer fields are omitted. On list and write rows, `comments` is the task's number of comments; a detail's `comments` holds the newest ones and `more` counts the rest.

Each writer is `{"kind":"program"|"person"|"agent"|"channel","id":"…","server":"…"}`. The id is the enrolled name, person id, session id or channel name. Compare **all three fields**. For local decisions, require the writer's 32-hex `server` to match the response's `server`. Two servers may use the same id for different people or agents. Programs appear only on their own server. Display text such as `by` is not proof of identity.

On shared stores, Razor verifies signatures from this server and [admitted peers](security.md#a-key-for-one-projects-tasks). Unsigned records, including ones made before upgrading or sharing, keep their text but lose attribution. An unverifiable latest task edit hides earlier task writers too. A fresh comment cannot restore the original writer. Upgrade every server that shares a store together: an earlier build shows the signature headers to its agents, and its edits hide a task's writers until a trusted server makes a new signed edit to that task; a comment on its own or an unsigned edit does not, and afterwards only writers whose signatures still verify are shown.

On program reads of a task or its comments, a quoted [bound question](#session-routes) choice can carry `answer`: `{person, bind, session, ask, entry, at, option, prompt_sha256, page_sha256}`. The asking session proves who answered (`person`), which option they chose (zero-based), and when (`at`, Unix milliseconds). Match the expected person, session, binding, option and prompt and page hashes before acting (`page_sha256` is null without a page). The comment must match the recorded choice, person and server. An unsigned shared comment can have an `answer` without a `writer`. Typed and text answers never produce `answer` on a task read.

### Sending a video

A video goes in two requests: upload the file's raw bytes, then send an input naming the path the upload returned. Run from the clip's folder, with `session` the session's id (an agent's own is `$RAZOR_SESSION`; `POST /v1/sessions` makes a new one):

```sh
set -e
home=${RAZOR_HOME:-$HOME/.razor}
razor_api() { curl -sS --fail-with-body --unix-socket "$home/server.sock" -H "Authorization: Bearer $(cat "$home/device.key")" "$@"; }
session=$RAZOR_SESSION
upload=$(razor_api -X POST --data-binary @clip.mp4 "http://localhost/v1/sessions/$session/files/clip.mp4")
path=$(printf '%s' "$upload" | jq -er .path)
razor_api -X POST -H 'content-type: application/json' \
  -d "$(jq -n --arg file "$path" '{text: "What happens in this clip?", video: {file: $file, duration_ms: 3000}}')" \
  "http://localhost/v1/sessions/$session/input"
```

The upload is at most 32 MiB, MP4 or QuickTime, and answers `{"path": "files/<hex>/clip.mp4"}`; `duration_ms` is the clip's length. Gemini sessions on the Google subscription or through `GEMINI_API_KEY` see and hear the clip.

On the subscription, send at most 18 MiB of raw video if the clip is alone, and less if the prompt has other attachments. Videos and images share 24 MiB of base64-encoded data per ACP prompt. Razor gives the newest input first use of the budget, with video before images within one input; it does not reorder the prompt. In a fresh conversation, a new screenshot can leave a large older clip out. An attachment that does not fit is replaced with a line explaining why. In tests, `agy 1.6.0` silently omitted clips just over 18 MiB through 20 MiB and rejected larger clips before running the turn. If agy rejects embedded attachments at validation, Razor retries once on the same session without them. Overflow from native `read_file` media opens a fresh conversation instead; in one test on that version, an 18 MiB embedded clip followed by a small native PNG read finished without overflow. The [video design](design/video.md) has the details.

For other models Razor starts a watcher, a helper that watches the clip and reports, only when `[children] watcher` names a video model on that key, the key is set and `provider_only` is off; otherwise the session gets only the file's path. The default `hydrogen` takes the subscription while it is signed in, so with both Gemini routes set `watcher = "google/gemini-4-hydrogen"` under `[children]`, or send the clip to a session started with `"model": "google/gemini-4-hydrogen"`.

To give a helper the clip, upload it to the **parent** session and pass the same `video` object alongside `brief` in `agent start`, `agent tell`, or the corresponding `/children` or `/children/<child>/tell` route (with a `request` id for HTTP). Razor copies it into the helper's session and applies the same native-video and watcher rules there. Helper video is same-server only. For a paired helper, upload the clip on its server and send it there, or start the helper on the parent's server.

### Avatars on the status stream

Every agent, detail, session-list and delivery row carries its server-resolved
`avatar` (see [selection order](configuration.md#the-terminal-app)). Paired
servers resolve their own rows. Add `?avatars=true` to the status stream to
receive `brand.avatars`, a map from custom name to base64 PNG bytes, on every
`agents` snapshot, and optional `brand.portraits`, a map from the same names to
64 lowercase SHA-256 hex digits. Without the flag `brand.avatars` is empty and
`brand.portraits` is omitted.

Retrieve a digest from its own server with `GET /v1/portraits/<digest>` using
the same authorization as status. It returns the loaded PNG as `image/png`, or
404 for a digest the server does not have. The nine cells, left to right then top
to bottom, mean Read, Code, Test, Wait, Ask, Stuck, Finished, Working and Resting.
If no portrait can be fetched, use the small sheet in `brand.avatars`; its four
cells are Idle, Blink, Talk and Sleep. Keep each server's maps separate: a name
from a paired server must never pick up the local picture of the same name.

Settings are checked once a second. A changed small-sheet or portrait path, `[brand.model_avatars]`
map or resident selection resends `agents` with the new `brand` and resolved rows
without a session turn. To re-roll, write a new file and change its configured path;
overwriting the old file alone does not trigger a reload. See
[configuration](configuration.md#the-terminal-app) for artwork bounds.

### Other status lines

On `GET /v1/status?compact=true`, a large line may arrive as `{"kind":"compact","zlib":"…"}`. Decode the standard padded Base64, then inflate the zlib data to get the original JSON line without its newline (at most 1 MiB). Read each line independently. Plain lines, including those from a server without this option, need no decoding.

The status stream carries the agents of the live list: the always-on agents, every session at work or asking, an idle one with an unread delivery, your input or your read of it in the last twelve hours, a terminal open on it, a reply you have not looked at or a pin, and their helpers. The rest stay on disk, read a page at a time with `GET /v1/agents`. An `agents` line's `config`, when present, is a settings error that keeps agents from starting. Its `notices` may include settings notices that stop nothing ([Configuration](configuration.md#when-a-change-applies)) and the latest notification failures: a failed `notify` command, a phone with neither the matching push credentials nor a push service, and a note the push service or provider refused or may not have delivered. They also say when the file of saved chats was damaged and made again, and where the damaged one is kept. Notices name the provider and its reason when available; they do not include the note or credentials. A successful command or the next note with `notify = []` clears the command failure. Finding a route on a later send clears the missing-route notice for that phone, and provider acceptance of an alert for it clears its push failure; a Live Activity does not. The notices do not survive a server restart. After the first line, the stream sends:

- `agent`, one row, when an agent in the list changes or joins it;
- `agents` again, whole, when one leaves the list or a notice changes: replace what you hold with it;
- `delivery`, when an agent sends you something. A finished result can carry `result` with the agent's summary, checks run and checks omitted. A file the agent changes afterwards, while its session is open, comes again as the same row with `revised`, the time of its newest copy; it raises no alert, and a view showing the file asks the files route again with its `ETag`;
- `views`, if requested with `views=true`. Alongside saved layouts, `needs_you` and `ready` list open questions and eligible results as pairs of session id and entry, newest first. `working` lists the root sessions retained on this home screen; their rows can also be idle;
- `server`, what this server or a paired one says of itself. Its `load` is the machine: `cpu` (load for each of its `cores`), `free` and `total` memory in bytes, `disk`, `gpus` and `jobs`, the large processes of agents, as `GET /v1/room` lists them. Its `build` is the full commit the running binary was built from, absent when the build did not say. Its `release_ready` names a downloaded version waiting for `razor restart`, and its `release_action` the message, as `razor doctor` prints it, saying what to do for a release that needs your action. Its `silent`, also on each server in the `agents` line's `servers`, is set while a server is not answering, to when it was last heard from, or after it said it was going to sleep: a Mac's server says so on this line a second before the Mac sleeps and clears it when it wakes, and its paired servers pass that on;
- `receipt`, `{"kind":"receipt","session":"<id>","receipt":{…}}`, when a chat that changed files or committed is done, and again when more comes to it, as `GET /v1/sessions/<id>/receipt` gives it;
- `tasks`, `{"kind":"tasks","project":"<folder>"}`, when a task changes locally or on fetch. A paired server adds its name as `server`. Read the project's tasks again;
- `projects`, `{"kind":"projects","resident":"<name>"}`, when one of that resident's projects changes: its name, group, state or page, a chat moving into or out of it, or a group's removal ([Always-on agents](always-on-agents.md)). Only its own server sends it; read the resident's projects again;
- `shape`, `{"kind":"shape","shape":"<name>","options":{…}}`, on a device's own stream from the server holding its person's home or from a vault, after each `agents` line, before any other line, when its shape or that shape's `[shapes.<name>]` options changed: `full` when none is set, from the home server only; a vault sends a shape only to a device given one ([Configuration](configuration.md#capture)). A paired server never passes it on.

Skip a kind you do not know: lines only the apps use, such as `channel` and `boards`, come on the same stream.

Full agent rows, including `GET /v1/sessions/<id>/agent`, can carry `limited_model`: the model held at its plan limit, in the same form as `model`. It is present when the hold names a model and the row has `reason: "limited"` or `paused_limit: true`, even while a question takes the state. Otherwise it is omitted, not null. The [ticks](design/channels.md#rows-ticks-and-the-status-feed) a client can ask for with `ticks=true` do not carry it.

### Tapping a Folio control

Use `POST /v1/sessions/<id>/visuals/taps` for a visual in the session feed, `POST /v1/sessions/<id>/asks/<entry>/taps` for a checked question page, or `POST /v1/channels/<id>/visuals/<line>/taps` for the exact visual projection on a channel line. Send:

```json
{
  "visual": 31, "revision": 34, "control": "submit",
  "state": {"rev": "…", "data_rev": "…", "inputs": {}, "step": 0},
  "digest": "<64 lowercase hex digits from Folio>",
  "request": "<new request id for this press>",
  "seen": {"owner": 38}
}
```

When a channel row draws its `latest` revision, use `latest.room_line` in the tap route, not the original row's line.

`visual` is the original owner entry and `revision` is the shown owner entry; for a question both are the question entry. Pass the raw selected state and action digest from Folio, not displayed words or program arguments. `seen.owner` is the last owner entry observed at the press. On a channel tap, add `seen.room`, the last channel line observed. If the channel view has not seen the owner's latest entry, get it with `GET /v1/sessions/<owner>/entries?limit=1` using the owner on the projection; if it cannot be read, show the refusal rather than sending the tap. Keep the original route, request id, cursors and action identity on retries, including after a feed refresh. Use a fresh request id only for a new press. Editing a control locally makes no request.

A Send or answer returns `{"entry": <n>}`, the owner input entry or the channel message line. A Run returns its owner input entry with `"end":"unknown"` until an outcome is established; a retry can return the recorded job end or `"error":"The bound program did not start."` for a definite pre-start failure. A channel Run adds no channel line or model input to read. Reusing a matching request returns its receipt even if the supplied state differs; changing the target, control or digest conflicts (409). If the bounded history cannot prove a request is new, refresh before the next press rather than resending it under a new id.

### Watch routes

A resident's watches have routes of their own; `razor watch` uses them ([Always-on agents](always-on-agents.md#watches-waking-on-a-time-or-a-change)). `<name>` is the resident's.

| Request | Body | Answer |
| --- | --- | --- |
| `GET /v1/residents/<name>/watches` | | The resident's watches, each with `name`, `text`, `trigger` (a phrase such as `check every 5m` or `at 2026-11-19 09:00`), `command` (null for a time or post), `to`, `model` and `effort` (null where the destination's own are used or the watch default applies), `urgent`, `once`, `until` (null for never), `last_run` and `last_news` (null before the first), `runs_today` (model runs started since midnight), `waiting` (pieces of news not yet handed over) and `failing` (the reason, null unless it is). Times are milliseconds. A running watch's live definition takes precedence over the disk file. `GET /v1/residents` gives each resident's row the same list as `watches`. |
| `PUT /v1/residents/<name>/watches/<watch>` | the watch: `text`, and any of `command`, `every`, `at`, `days` (a list), `to`, `model`, `effort`, `deliver`, `urgent` (true only with `to: "person"`), `once` (true or false), `until` | 201 and the new watch's row. 400 with the reason for a field that is unknown, invalid or meaningless with the others, a chat in `to` that has ended or that the resident cannot message, a name already taken, or a 65th watch. Use PATCH to change an existing watch. |
| `PATCH /v1/residents/<name>/watches/<watch>` | one or more of the same fields; use null to clear `command`, `every`, `at`, `model`, `effort`, `deliver`, or reset `until`; use `[]` to clear `days` | 200 and the updated row, without restarting the server or clearing news, seen check lines, post ids or counters. A watch still going to `thread` keeps that thread. 400 for malformed or invalid edits (including `once: false` for a dated watch), 404 if the resident or watch is missing or the watch has ended. |
| `DELETE /v1/residents/<name>/watches/<watch>` | | `{}` once the watch's command has stopped, its end is recorded and its files are gone; 404 for no such watch. |
| `POST /v1/residents/<name>/watches/<watch>/news` | `{"text":"…","id":"optional"}` | 200 `{"accepted":true}` after the whole post and id are synced, or `{"accepted":false}` for a repeated id. Text is nonempty UTF-8, at most 16 KiB, one whole piece. Id is any text of 1–256 bytes; the last 4,096 eight-byte BLAKE3 hashes suppress retries (a collision can suppress news). 409 when waiting news is full, the resident is stopped, or the watch is being swapped after an edit: sender retries. 400 for malformed posts, a non-post watch or a once watch that has finished gathering; 404 for no such watch or resident. |
| `POST /v1/residents/<name>/try` | `{"command": "…"}` | `{"first": […], "second": […]}`: the command (nonblank, at most 32 KiB) run twice now, as the resident runs it; `first` holds the first run's lines, all news, and `second` the second run's lines that were not in the first. Follows machine-settings operator access (403 from paired servers, or from non-operator devices when `[people]` is set). Records one synced `watch_trial` server observation (resident, caller and time — never the command, arguments, output or errors) before the first run, and does not run if that write fails. 400 with the reason when the command is invalid or fails. No watch is saved and no news is sent. |

To answer a question, find it in `GET /v1/status`: each row's `asks` lists its open questions with their `text`, `options`, `id` and, when only a person's own answer counts, the reason as `tap`. The `id` is the session and the entry to put in the `asks` route. Repeating an ordinary question's winning answer with its original request id returns that answer's entry without sending it again. An unanswered question can still accept its first answer after withdrawal while it remains among the newest 64 departed questions; older ones are closed. The always-on agents' routes are on [Always-on agents and schedules](always-on-agents.md#controlling-it-from-a-script), the channel routes are in the [channels design](design/channels.md), and voice settings are in [Browser, voice and search](browser-voice-search.md#spoken-notes-from-agents). Every other route, the ones the terminal app and the phone client use, is described as it was designed in the [API design page](design/api.md).

## Asking the ledger

The server's [ledger](concepts.md#the-record) answers questions about everything said and done on it. The commands ask the running server, so they work from any folder, a script or an agent's shell:

| Command | What it prints |
| --- | --- |
| `razor query "<sql>"` | The rows of one read-only SQLite query, tab-separated. `razor query ""` prints the tables and their columns. |
| `razor why <commit>` or `razor why <file>:<line>` | The words that led to a commit or a line of code, step by step, and what was corrected since. Run it in the repository. |
| `razor receipt <session>` | What a job was asked, what it and its helpers changed, where that landed, what was checked on which version, and what turned out wrong. |
| `razor yes [<commit>]` | Whether the person said yes to exactly this commit (`HEAD` when left out). Exits 1 with the reason if not. |
| `razor checked -- <command>` | Runs a check. In an agent's shell its result goes on the receipt of the commit it ran on; in your own terminal it only runs, since no session's record holds it. A program uses its [own key](#give-a-local-program-access-to-one-projects-tasks). |
| `razor correct <server>/<session>/<line> "<what is true>" [--seen-on <commit>]` | Pins what is true to a line that was wrong; empty words take it back. |
| `razor history` | How far an older Razor's records have been read in, and what did not come across. |

A line's address is `server/session/line`, its number being the entry's `id`. Some questions:

```sh
# What was said about slow builds, best match first
razor query "SELECT address, time, text FROM search WHERE words MATCH 'build AND slow' ORDER BY rank LIMIT 10"
# Who changed a file last
razor query "SELECT t.chat, c.title, t.time FROM files t JOIN chats c ON c.chat = t.chat AND c.server = t.server WHERE t.path = 'src/main.rs' AND t.how = 'changed' ORDER BY t.id DESC LIMIT 5"
# Which questions still wait for you
razor query "SELECT chat, line, text FROM questions WHERE state = 'open' ORDER BY id DESC LIMIT 20"
# Tokens by model
razor query "SELECT model, sum(tokens_in), sum(tokens_out) FROM usage GROUP BY model"
```

A query stops after 30 seconds and prints at most 20,000 characters, with a line saying where it was cut. Name a session or words to search for, and use `LIMIT`. In `events`, name a time by `at`, which has an index, as `at > unixepoch('2026-12-22 18:40', 'utc') * 1000 ORDER BY at DESC`. What you get depends on who asks: these commands use the machine's own key, which opens no private session, and an agent's own `query` tool leaves out withdrawn messages and thinking as well. `query` also reads the [copies this server keeps](machines.md#keep-a-copy-of-each-others-chats) of your other servers, says how old they are, and names each row's `server`; `why`, `receipt`, `yes` and `history` read this server's own sessions only.

Over the API:

| Request | Body | Answer |
| --- | --- | --- |
| `POST /v1/ledger` | One question: `{"query": "<sql>"}`, `{"why": {"hash": "<commit>"}}` (with `at`, its time in milliseconds, and `change`, its `git patch-id --stable`, to find it after a rebase), `{"receipt": "<session>"}`, `{"yes": {"commit": "<full hash>"}}` or `"history"` | A query gives `{"columns", "rows", "cut", "as_of"}`; `why` and `receipt` give `text` and the same in parts, `yes` gives `text`, and `history` gives `history`. 400 with a sentence for a question it cannot answer, a commit without a yes included. |
| `POST /v1/checks` | `{"name", "outcome", "commit"}`, and optionally `evidence`, `repo` and `chat` | `{}`. Only a program's own key ([below](#give-a-local-program-access-to-one-projects-tasks)). |
| `POST /v1/corrections` | `{"line": "<server>/<session>/<line>", "says": "<what is true>"}`, and optionally `seen_on` | `{"corrected": "<address>"}`. At most 4 KiB of words. |

## Give a local program access to one project's tasks

Use the local administration key to enroll a program under its own name and key at the project root. Give the program only its own key, not the administration key. Pass it a session id in that project as `$session`.

```sh
KEY=$(openssl rand -hex 32)
razor devices add nightly --key "$KEY" --program "$PWD"
curl -sS --unix-socket ~/.razor/server.sock -H "Authorization: Bearer $KEY" "http://localhost/v1/sessions/$session/tasks"
```

The program key can read only that session's `tasks`, `tasks/<n>`, `tasks/<n>/comments` and `agent`, and write only to `tasks` and its own [checks](#asking-the-ledger). A subfolder or worktree of the project counts; an address on a paired server does not. Only the list takes `filter`, `under`, `include` and `note`; the list and comments take `offset` and `limit`. With `note`, omitting `filter=all` or adding `under` or `include` returns 400. Any other query field, even `goals=false`, returns 403. A program cannot read the goals view. Both the wrong session and the wrong route return 403, with different sentences.

To page through `notes`, advance `offset` by the rows returned and stop at exactly `total`. Restart at zero if `set` changes. It covers matching task numbers and comment file names, not text, writers or freshness. A `warning` means the shared copy may be stale, even for zero matches. Check each row's `writer` against the program and server you expect. Unverified matches still appear without `writer`; never infer one from `by`.

The program's `agent` returns `session`, `state`, `reason`, `state_at`, `last_activity`, `task`, `kind`, `closing`, `close_reason`, `questions`, `helpers` and the session facts below. As on the ordinary agent row, `closing` marks a closeout with no running job. Direct local helpers in the same project have the same fields and no nested helpers. `kind` is `null` only for a top-level session; a helper recorded without one reads `"worker"`.

- `questions` lists open questions except tool sign-ins. Each has `for` (a configured person's id or `null`), `at` (ask time in Unix milliseconds) and `bind_digest`. Only an explicit `null` digest means unbound.
- `last_own_activity` is the time of the session's own latest turn output, not incoming mail, or `null` before any output.
- `active_task` hints at the open task the session holds and most recently touched, or is `null` if it holds none. `task` is still the number supplied at helper start.
- `stopped` is `null` or `{by, id, at}`. `by` is `person`, `system` (a parent agent's stop too) or `unknown`, and `parent` only for stops recorded before 2.0; the configured person id and stop time can be null.
- `agent_waits` lists open mail and bridge questions as `{to, remote, at, task}`. Only local recipients in this project have a non-null `to`. Paired and bridge questions set `remote`. `task` is always `null`.

To match a question to your offer, hash the exact bytes of the whole `bind`, including any prefix, with SHA-256. Compare the 64 lowercase hex digits with `bind_digest`. A match says nothing about approval.

A program can take these actions:

- `note` and `new_part` use the bodies above; a program cannot set `tell: true`. It may note any task, but may file a part only under an open task that does not ask a person.
- `{"action":"close","request":"check-1","id":42,"reason":"Checks passed."}` closes a part without open parts under it, even if a session holds it.
- `{"action":"block","request":"wait-1","id":43,"blocked_by":[42],"note":"Wait for the checks."}` replaces a part's blockers. Use an empty list to clear them. Each blocker must be another existing part, and the list must not form a cycle. A failed write on a local list can leave the note without the move. On a shared list a failed write is rolled back whole. Recheck task state before retrying.

A program cannot close or block a goal, loose task or task that asks a person. It cannot send input, record a person's words or yes, edit or reopen tasks, or manage claims. Repeating a retained request returns the task unchanged after checking permission again.

Only on a non-shared store can a local resident's own home-session comment carry `writer.resident` (its name) and `writer.resident_home: true`.

Names are 1–32 lowercase letters, digits or hyphens; `razor` is reserved. Do not reuse another device's key or give a program `--person`, `--shape` or a pairing code. Only the local administration key can remove it: `razor devices remove nightly` revokes the key and its grant together. Enrolling a new program under an old name reuses that name's attribution and retained requests.

A program also says what it checked, on exactly which commit of its project, and that stands on the receipt of the job the commit came from:

```sh
razor checked flows passed --key-file ~/.nightly.key --commit "$commit" --evidence "61 of 61"
```

The outcome is `passed`, `failed` or `not-finished`. `not-finished` without evidence says that the check is expected: until it has an outcome on the version in hand, the receipt lists it under "Nothing recorded for". For a commit of another repository than its own project a program adds `--repo <name>`: the last part of that repository's origin, without `.git`. With `--chat <session>` it names the session whose work it checked, on the same server: then the check is private when that session is, and is erased with it. Without it every agent on the server can read the check for good. Razor's answer is the same when there is no such session, and then nothing is kept. The same over the API is `POST /v1/checks` with `{"name", "outcome", "commit", "evidence", "repo", "chat"}`, where `outcome` is written `not_finished`, `commit` is the full hash and `evidence`, `repo` and `chat` may be left out. Any other key gets 403, because the check is signed by the key it came with. An agent has `razor checked -- <command>`, which runs the command and leaves a weaker record: that the agent ran it, and how it ended.

To pin what is true to a line somebody got wrong, use `razor correct <server>/<session>/<line> "<what is true>"`, or `POST /v1/corrections` with `{"line", "says", "seen_on"}` and any key but a program's. Empty words take yours back.

## Other devices and programs

A program on this machine can use the socket and the local key, as above, or use an ordinary enrolled device key:

```sh
KEY=$(openssl rand -hex 32)
razor devices add nightly --key "$KEY"
```

Without `--key`, `razor devices add` shows a pairing code for another Razor server instead ([More machines](machines.md#1-pair-two-servers)).

The name is 1 to 32 lowercase letters, digits and hyphens. Keep the key like a password: without `--program` it has ordinary device access, including session transcripts and settings, subject to person enrollment on a shared server. The key works only on this machine's socket, in place of the local key:

```sh
curl -sS --unix-socket ~/.razor/server.sock -H "Authorization: Bearer $KEY" 'http://localhost/v1/sessions?limit=5'
```

`razor devices` lists every enrolled program and paired device, and `razor devices remove nightly` revokes the key at once: its next request gets 401, and its open streams end.

A program on another machine reaches Razor as the phone and Mac apps do, through Razor's network library: it is paired by a code from `razor devices add` and sends each request over a connection encrypted end to end ([More machines](machines.md)). Nothing on the network speaks plain HTTP to Razor.
