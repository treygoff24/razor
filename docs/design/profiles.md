# Profiles

`crates/engine/src/profiles/` turns a session's actions into what one model
sees: the declarations, the system prompt and the opening page, and the
native conversation that carries them. A profile binds declarations to
[tool-service](tools.md) actions; it owns neither the actions nor any
transport I/O. Routes, providers and sign-in are in
[providers.md](providers.md) and [generic.md](generic.md).

## Declarations are pinned data, separate from actions

The [canvas](tools.md#the-rooms-canvas) declaration and startup instructions are omitted for helpers on every profile.

Each family sees declarations shaped the way its maker trained it, while one
set of actions does the work. A single universal declaration would falsely
equate Codex's raw custom input with JSON arguments; an executor per family
would duplicate file and process behaviour. So declarations are data in
`data/`, and Razor runs the same actions whatever the route.

- **Codex's shapes** for GPT come from [Codex 0.177.4](https://github.com/openai/codex/tree/50c90d2e9294930c2a5ee77eb106498f1e2a096e):
  `exec_command`, `write_stdin`, raw `apply_patch`, and in code mode `exec`
  and `wait`, with TypeScript input declarations from the pinned schema
  renderer for built-ins, scripts and MCP tools alike. It intersects local
  keywords with `anyOf`, `oneOf` and `allOf` groups, so a name a group
  requires stays required and applies only to the type it constrains; `oneOf`
  becomes a plain union, and a required name that its object, or a closed
  object it is composed under, forbids becomes `never`. Sandbox, approval and
  alternate-shell fields are removed. `write_stdin` adds `secret_file`. GPT
  and nested shell results keep the tool service's job
  result shape, and declarations name that shape rather than Codex's wrapper.
- **Plain GPT** (code mode off) uses `read`, `write`, `edit` and `bash` plus
  Razor's own tools. GPT code mode is on by default on the ChatGPT sign-in
  and uses Lite there; a GPT key route or a chat route refuses it. Claude
  code mode is off by default.
- **Claude** uses Claude Code's built-ins (Read, Edit, Write, the shell
  aliases) and Razor's tools as MCP declarations; Claude code mode exposes
  `exec` and `wait` the same way. The SDK adds its own cwd, model, date and
  permission text; the profile owns only what Razor sends. Claude's `Grep` and
  `Glob` are not declared: they were almost never called and cost thousands
  of bytes in every request.
- **One source of Razor's tool wording.** `data/tools.json` holds the shared
  declarations; `data/claude.json` keeps only Claude Code's built-ins and
  the shell aliases. Copies drift, and five of eight once had.
- **Role overlays.** Helpers (`child-tools.json`), answering sessions and residents get overlays
  with the same field paths as a variant. Dreaming filters down to its own
  small set of actions. The backend still enforces every permission; the
  overlay only offers what the role may do.
- **Web.** Claude declares `WebSearch` and, unless `provider_only` is set, `WebFetch`. Plain GPT
  carries the hosted `web_search`, and GPT code mode nests `web__run`
  ([responses.md](responses.md)). The resolved model ID selects Codex's
  standard or compact web instructions. As in Codex, the declaration omits
  `finance`, `weather`, `sports` and `time`. The `[web]` verbs are declared only when a
  provider with a key is configured ([web.md](web.md)), and each verb's own
  description tells the model to use its native web tool first: that
  description is the one place present exactly when the verb is, on every
  route.
- **Readers in GPT code mode.** Code mode offers `view_image` and `read`,
  both bound to the one `read` action ([tools.md](tools.md#reading-files-together)),
  so independent reads run in parallel rather than through the shell.

Traps:

- **Nested results keep their shape.** A code-mode cell gets the action's
  JSON as a value or the action's text as a string, never Claude Code's
  trained text, or the script fails to parse it.
- **Job notices are input, not another Result.** The controller supplies a
  notice's absolute spool path and job id; a shell result carries `path`
  only when the output spilled, was cut, or the job still runs.

### Variants name only what they change

A variant's `tools` entry is laid over the shared declaration of its
`action`: each key is a path of field names joined by `/`, a missing step is
created, and the value replaces whole what is at its path.

```json
{"action": "read", "description": "Read a file by lines, at most 200 at a time. …",
 "schema/properties/limit/description": "Lines to read, at most 200.",
 "schema/required": ["path", "limit"]}
```

An entry's `description` also sets its chat wording (`generic`) unless the
entry names `generic`. A JSON merge patch is the tempting alternative and is
wrong here: it always merges objects, so a variant that must keep its own
schema whole (a maker's declaration, say) would silently take on every
property `tools.json` gains, while a path naming `schema` replaces it whole.
A variant that copies a whole shared declaration to change one sentence goes
stale at the next shared change; name only the changed field.

### The version

`Profile.version` names what a model sees: the shipped data revision, the
family and route (URL for keyed routes, also the key variable for Claude,
and the cyber flag for sign-in routes), the mode, the web
verbs on Claude code mode, the visual tool, and the people text. A native
conversation resumes only under an equal version; a change opens every
conversation anew from a [page](core.md#pages) at its next turn and loses its prompt cache. So declaration
wording changes go through the [addition path](tools.md#tools-added-mid-conversation)
and keep the version; bump it only when what the model is shown cannot be
offered in place.

Shipped tool wording that changes between builds does need a bump. A resumed
Claude conversation is sent the current declarations, and Claude ties its
earlier thinking to the tools it was written under: changed wording can lose
that thinking without a word, where a page carries the work across and says so.

## What a model is given at opening

**The startup list builds the system prompt.** A prompt hook can edit it.
Chat routes append the page's shared part to the system prompt; other
routes send the page in the first input. Keeping per-session facts out
of the system prompt keeps it identical across sessions with the same
shared startup, so it caches.

The list is the `startup` setting, or a resident's, a schedule's or a job's,
or a preset's, or `[children] startup` for helpers (keys and defaults in
[Configuration](../configuration.md)). The runner passes the chat's name,
folder and role to `startup::opening_for`, which reads these entries:

- `razor`: Razor's own text (`data/razor.md`), then the route part for this
  family and mode.
- `project`: each `AGENTS.md` then `CLAUDE.md` from the local root down to the
  session's folder (a worktree's own root, so a helper reads its branch's
  files), each after a line naming its path, so an agent does not re-read a
  file it already has. Outside git, the session's folder alone.
- `about`: `<home>/about.md`, when it exists.
- A file, or a folder (its first 64 `.md` files by name). A line that is only
  `@<path>` includes that file, relative to the including file unless it uses
  an absolute or home-relative path. A missing include stays as written.

Each file and reserved word is used once. Files are limited to 64 KiB each
and 1 MiB in total. An unreadable or oversized file is named in the opening
page, not fatal. Files are read on a blocking thread.

**The `razor` part is assembled per route.** It is one template filled with
the route's shell and tool names (`Bash` and `mcp__razor__` on plain Claude,
`tools.` in code mode, and so on) and with parts that apply only sometimes:
the person-facing parts for top-level sessions only, a desktop line on macOS,
one image tip naming the available tools or helpers: GPT when its signed-in
tool is enabled, Gemini when the payer has a verified Google sign-in and its
subscription route is available. A pending recheck does not erase a verified
Google sign-in. The tip names a helper only if the agent can
start one; when both are available it suggests letting Gemini combine the
best of both. There is a Savant tip only when
a Savant route is runnable and not the session's own, a batching line only
outside code mode, the visual part only when visuals are on, and the record
guide (`data/record.md`). The route part is `data/claude.md`, `claude-code.md`
or `gpt.md` (its `functions.exec` lines dropped in plain mode), or the
variant's route on chat and Antigravity routes. SPEC section 3 requires
Codex's batching instruction verbatim in GPT code mode.

**A list without `razor` still gets the route part, the tips and the record
guide, after its last entry.** That is how a person replaces Razor's editable
text: copy what they want from `startup.md`, edit it, and name the copy where
`razor` was. The tail goes at the end so the person's first entry stays first
and nothing is inserted between entries. A second key such as `prompt =
<file>` would give two ways to drop Razor's text and still need this rule.

**The opening page** (`Opening::page`) has two parts. `shared` holds what
changes only with server config, version, project or resident: the server and
paired servers, the release's changelog path, skipped entries, the resident's
identity and watches, and the skills list. `session` holds live MCP status,
the memory page and this session's facts: name and id (so an agent can sign
and be addressed), date, time, folder, ready models and the git branch with a
short commit. The person's words, or a helper's role text and brief, follow the page.

**`<home>/chats/<id>/startup.md`** is replaced at every opening from a page
(never in a private session) with the system prompt, the declarations as sent and the page, each
with its size; a copy has the source's, with what it was told as a copy added; the API serves it and the terminal's `/startup` opens it. A
failed write never stops the opening.

**A resumed conversation keeps the prompt it opened with**, whatever the
files now say; on Claude the SDK carries the original prompt across a resume
too. A changed file reaches the model at the next fresh conversation, and `startup.md` shows it then. There is deliberately no version bit
for the list: folding the files into `Profile.version` would mean reading
every listed file at each turn's admission.

The prompt size limits apply to Razor's default list; a
person's own list is theirs, and `startup.md` shows its size.

Razor's Responses and Chat replay keep the lab's own history values, which
[`lab_memory`](core.md#what-a-route-can-do) holds. Each conversation also keeps compact JSON bytes (up to 4 MiB) and
change stamps for its plain history items, sharing those bytes with any clone.
Sending prepares new bytes; native resume and snapshot validation do not.
The request copies them as written; it still renders the envelope, tool
updates that depend on the route, file-backed media, and the item receiving a
recording at send time. A spent video becomes a text item before it can be
cached. An item that doesn't fit stops the cache from growing; discarding an
offer can clear the block. Until then requests render uncached history directly
from its values.

## Model family names

Natural family spellings (`opus`, `Claude Opus`, `sol`) normalize to a stable
lowercase alias through `protocol::models::id` wherever a name enters Razor:
settings, session creation and input, model switch, helper start, residents
and their schedules, dreaming and the picker. The family table in
`crates/protocol/src/models.rs` maps each alias to its current exact model id
and display name; [Models and sign-in](../models.md#family-names) says what
people type. Exact ids and provider-prefixed names pass through as pins.

- **The ledger keeps the alias.** Settings, Start, Input and turn-end `model` keep
  the chosen family, and the exact id is resolved only when a request profile
  is rendered. Moving a family's target therefore moves its sessions at their
  next turn, under the same fit checks as a model switch. Keeping full ids
  would pin old sessions when a family moves.
- **The served model is a separate fact.** A turn end's optional
  `served_model` records the id the provider reported; status shows it beside
  the choice. Replacing `model` with it would silently pin sessions after a
  resume. An absent provider id stays absent.
- **One row wins whole.** A model-settings lookup tries the alias, then its
  exact id, and the first row found wins with no field merge, so a setting has
  one source. Two spellings of one family are a configuration error.
- **Labels come from the server.** `GET /v1/models` carries `labels` beside
  `windows`, `efforts` and `speeds`; clients show the label and send the key,
  so `DeepSeek` and `GLM` are spelled once, not capitalized per client.
- The picker lists families first, then chat and provider models, without
  versioned native ids.

### The model mismatch guard

Each model path compares the provider's evidence with the model Razor asked
for, not with a model the provider says it intended to use. See [Claude's
reports](claude.md#model-evidence), [Responses and chat
streams](responses.md#model-evidence), and [Antigravity's
configuration](antigravity.md#model-evidence). An absent model id is not
evidence, and a later matching id does not undo an alarm. Each path keeps
at most 16 distinct mismatches per turn.

`FromBridge::ModelMismatch` carries the two ids and flags for Claude's
fallbacks, not the prompt or output. The route passes it on as `FromRoute::Served`, and `another_answered`
(`controller/admit.rs`) saves a notice naming the path and the session and
raises one alarm. There is no retry,
switch-back or refusal of the turn. The session's own server sends a
time-sensitive system push with sound past quiet hours and mutes, unless
notifications are Off. On a one-person server it also makes an urgent Notes
row and runs `notify`; on a server with people only the session's named
payer gets the push, and nothing is written to shared Notes or `notify`.

A helper raises its own alarm by name. It also sends the same words to its
parent as agent mail, locally or over a two-way pair, with no second alarm.
The note follows the existing mail admission and reachability rules; a
one-way pair cannot send it back. The alarm can still reach devices
registered to the helper's server through its push route.
