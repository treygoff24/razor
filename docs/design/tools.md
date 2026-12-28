# Tools

`crates/engine/src/tools/` holds one session's actions, the list every
profile renders (SPEC section 5, "Tool service"): the file actions, the job
verbs over the shell, `skill`, web verbs, plugins, scripted tools and MCP
tools, which can join while a session runs. It also holds the guards and
the spill. It saves nothing, orders nothing and renders no text a model
reads. `crates/server/src/run/hands.rs` runs the calls the [core](core.md)
lets go, and the [profiles](profiles.md) turn each action into the
declaration its model sees.

`crates/server/src/tools/` holds [Razor's own tools](#razors-own-tools), what
an agent does with Razor itself.

## The action contract

An action takes JSON and `&Tools` (the session's directory, cwd, environment,
`since`, shell and config) and returns JSON, never rendered text. Claude's
shell reports an exit as text, Codex's as a field, and code mode needs an
object; one text format would have profiles parsing text, so profiles map
fields as data instead. Errors are `Refused` (one sentence the model should
act on: unknown action, bad input, a guard, an edit that matched zero or
several times, an MCP tool's own error) or `Other` (a machine failure with
context). Unknown input fields are ignored.

Each action is one variant of a private enum handled by one arm of `run`'s
`match`: exhaustive, unboxed, and every action visible in one screen. A trait
per action (Codex's `ToolHandler`) would add boxing and vtables. Profiles bind
declarations by action name. In signed-in GPT code mode a script, plugin or
MCP call also carries a `CallBinding`: dispatch checks the live action's
identity so a replacement cannot take an earlier call.

Action names match `[A-Za-z0-9_-]{1,52}`, so with the Claude route's
`mcp__razor__` prefix they still fit the 64-character limit every route
accepts; a scripted or MCP tool named otherwise is left out. A session holds
at most 256 actions. On every settings change the session considers all
valid scripts and [plugin tools](extensions.md) again, scripts first and
each set in name order. A name in both sets takes no slot. A freed slot
can admit a previously omitted tool. Only a still-listed, unchanged script
or plugin tool from the same loaded instance keeps its call identity.

**Ordering.** The core orders the calls of one reply. Each has a kind (`Runs`,
picked by `Hands::runs`), and waits only for those before it that its kind has
to come after (`Runs::waits_for`):

| Kind | Calls | Waits for |
|---|---|---|
| `Free` | `query`, `status`, `skill`, `mcp_search`, the web, waits, and a task, memory or message that is only looked up | nothing |
| `Together` | commands, `read`, GPT's own image generation, scripts that say they only read | `Alone` |
| `Records` | messages, tasks and memory that are written; `agent`'s `tell`, `stop`, `headline`, `waiting` and `context` | `Alone` and its own kind |
| `Remembers` | `send` and `terminal`, MCP servers, plugins, other scripts | `Alone` and its own kind |
| `Alone` | edits, what a hard line stops, `kill`, `deliver`, a helper's start and settling, what ends the turn | all but `Free` |

Commands run beside commands because the one who sends them together says they
are independent, and the tool's description says so. Two that name the same file
(`notes.md` or `.env` by its last part) often are not: one writes the script the
other runs, or both rewrite one file. Those are `Remembers`
(`Hands::keep_order`), and wait only for each other. A code cell saves its calls
one at a time, so the first has begun as `Together` before the second is known:
there the second is `Alone`. A word with no dot, such as `Makefile`, counts where
it is a file that is there, seen from the folder the command begins in (`cwd`, or
a leading `cd … &&`). A new file of such a name, and one that a program changes
unnamed, as `npm pkg set` does `package.json`, are not seen: two such commands
sent together can lose a change. A command that a hard line
stops is `Alone`: nothing changes beside what the person allowed, and the next one
sees the question this one put to him. A queued `git push` behind commands in
separate checkouts can be refused as soon as its call is saved, even when a
code cell saves its calls one at a time. Razor reads the working folder of a
plain command, including a literal `cd … &&` or `git -C … push`. It also
recognizes the release push's plain `D` or `DOWNLOADS` path assignment,
SSH option and optional `2>&1` or `tail`. If that shell call also runs other
commands, its card still waits. This only affects when the card appears, not
what a Yes is bound to. Adjacent copies of that push share the refusal. If
the push might already be allowed,
the gate is still checked at its normal place; nothing runs or returns a tool
result out of order. On a model whose only editor is the shell (`Profile::edits`),
two commands may be two edits of one
file, so there a command is `Remembers`. An MCP tool is never
taken for a look, whatever its server says: `readOnlyHint` is a third party's
word. The saved `Queued` fact names the calls held back, and the live line
[`queued`](../scripting.md#json-and-streamed-output) has the screens show them so.

## The actions

Paths are relative to the session's cwd unless absolute. Field names follow
the generic profile's declarations, so that mapping is one to one.

- **`read`**: a file page (default 2,000 rows, lines cut at 2,000
  characters, `SPILL` in total, `next` for the first omitted row), a
  directory listing, a literal `find` search, `repo: true` for Git root,
  branch and commit, or an [image](#seeing-an-image-file). See
  [Reading files together](#reading-files-together).
- **`write`** makes missing parent folders. **`edit`** replaces exactly one
  match (or all with `replace_all`) and refuses zero or several, naming the
  lines and leaving the file untouched.
- **`apply_patch`** takes Codex's raw patch grammar. The whole patch parses
  first, so one that does not parse changes nothing; then files apply in
  order, each derived and matched in memory before it is written, and a file
  whose hunks do not match stops the patch naming it and the files already
  written. Context matches exactly, then ignoring trailing whitespace, then
  surrounding whitespace: Codex's first three passes. Codex's fourth, mapping
  typographic punctuation to ASCII, is left out on purpose, and a line ending
  in a lone carriage return is not split there.
- **`bash`** starts a job: `wait_ms` (default 60 s) before returning with the
  job still running, `deadline_ms` to kill it, `pty`, `stdin`, `open` to keep
  input open for `send`, `pattern` and `quiet_ms` (so the Claude route's
  `terminal` returns at a program's first prompt), and an optional
  `description` a live call's voice says while it runs. Each call is its own
  process, so cwd does not carry over, and the `Bash` declaration must not
  promise Claude Code's persistent working directory.
- **`wait`**, **`send`**, **`kill`** reach a job by number. `wait` with no
  timeout is a peek, and a pattern is searched only in output after what this
  session last saw. A second look in a later reply that asks only for the end
  does not wait ([shell.md](shell.md#data-flow), 6). `send` takes exactly one of `text`, `key`, `secret_file`
  or `end`; an empty `text` is refused, so a poll never holds the session's
  order (Codex's empty `write_stdin` maps to `wait`). `secret_file` is the one
  implementation of secret input: the call's line has only the path, and `send`
  types the file's bytes (at most 64 KiB).
- **`skill`**: see [Finding a skill again](#finding-a-skill-again).
- **Razor's own tools** are variants `run` refuses; the server runs them
  itself ([below](#razors-own-tools)).
- **A scripted tool** (`[tools.<name>]`) runs its command with bash as a job
  in the cwd, the call's input as JSON on standard input; its input schema's
  root must be an object.
- **`mcp__<server>__<tool>`** returns the text blocks joined, with `path`
  when spilled; MCP servers, transports, OAuth and search are in
  [mcp.md](mcp.md).

**A job result** is one shape for `bash`, `wait`, `send`, `kill` and scripted
tools, and profiles map its fields rather than parse text:

```json
{"job": 3, "end": {"exit": 0}, "output": "…", "path": null, "cursor": null, "wall_time_seconds": 0.41}
```

`end` is `{"exit"}`, `{"signal"}`, `"unknown"`, or null while running.
`output` is at most `SPILL` characters, and once the job's output is longer,
the shell's view of it (start, end and the matching lines between) in at most
`PREVIEW`; for a `pty` job, the screen. `path` names the job's whole spool
while it runs (so Claude's `Read` can follow a background job) and after it
ends whenever `output` is not all of it. `cursor` is set for `pty` jobs.
`waited: false` is there only when a [second look](shell.md#data-flow) did not
wait. `max_output_chars` lowers the preview cap. Codex's `exit_code` is
`end.exit` and its `session_id` is `job` while running.

## Razor's own tools

`agent`, `canvas`, `deliver`, `handover`, `memory`, `message`,
`no_reply_needed`, `project`, `query`, `screen`, `status`, `task` and
`visual`. A tool that is not in `BUILT` (`tools/mod.rs`) is offered to nobody.
One whose row in `profiles/data` says `on_demand` (`canvas`, `screen` and
`project`) is not in the first list: few sessions use them, so `mcp_search`
names each with what it is for and finds it, and its declaration then joins as
any tool does [mid-conversation](#tools-added-mid-conversation). A call by name
works without the search too, as after a restart.
Each runs as its chat: what it writes is signed by that chat and what it reads
is what that chat may see. It saves what it makes true before it gives its
answer.

- **`query`** is one read-only SQL query over the [ledger's](ledger.md) views,
  with word search, for everything an agent wants to look up: its own past,
  other chats, files, commits, checks, helpers, usage. Its description is the
  one-page guide `crates/ledger/src/guide.md`, which lists the views. It stops
  after 30 seconds (four run at once, and one that takes over five seconds
  no longer counts, so a quick one never waits for its end), gives at most 20,000 characters and says how to narrow
  it, and names in `other_servers` which copies of other servers are behind. When it
  finds nothing and the query names a helper of the chat's on another server,
  `note` says where that helper's lines are.
  One entry is `SELECT text FROM events WHERE chat = me() AND line = 412`,
  and a long one is read in slices with `substr`.
- **`handover`** takes the [page](core.md#pages) the next conversation opens
  with. It fills in the page's `@file`, `@lines` and `@records` lines at once,
  refuses it when something is missing or it is too long, and answers with the
  size of each part. The conversation changes over when every call of that
  reply has its result.
- **`agent`** is [helpers](children.md), and what an agent says about itself:
  headline, what it waits for, its window, making its chat private when the
  person asks. **`message`** is [mail](mail.md) and questions to the person.
- **`wakes`** is a field of the shell's declarations (`Bash`, `bash`,
  `exec_command`), for a command in the background: `never`, or a word shared
  by the commands that are to wake the agent once, when all have ended
  ([messages](core.md#messages)). The runner reads it from the call when the
  command starts.

## The room's canvas

`canvas` is one ordered session action across model paths, including code
mode. It verifies the pending call belongs to the executing session. A
channel thread acts in its current channel; an unplaced session acts in its
own session; either names a [standalone board](canvas.md#standalone-boards)
it is on with `board`. Helpers have no canvas tool and cannot run it. No
actor or other room is a tool argument. Room access and the actor are checked
by the same [canvas entry points](api.md) that serve devices.

- `list_boards` returns `{id,title,role}` for each standalone board this chat
  is on, by name or through its channel.
- `summary` returns live and tombstone counts, world bounds and up to 32
  layout zones with their child counts. `query_rect` pages live nodes by ID
  in the given rectangle and `list_zone` pages children in zone order.
  Both return IDs, versions and resolved rectangles; pass `next_after`
  back as `after`. Every read includes the room, generation and sequence;
  pages at different sequences are not one snapshot.
- `get_nodes` takes 1–32 IDs and returns full nodes, including tombstones;
  an unknown ID maps to null. Results are capped at 64 KiB; for full nodes,
  ask for fewer IDs if the result is too large.
- `mutate` takes the same transaction as a person and returns its receipt
  from the same sequencer. Match an observed version for a preconditioned
  edit. A stale node conflict returns the current node when available. All
  agents share one [undo pool](api.md#scene-and-atomic-edits), so one can
  take back what another drew.
- `upload` takes a `path`, relative to the session's folder, that stays in it
  and passes through no link, and optionally
  `kind` (`image`, `video`, `bundle`, `unleashed` or `model3d`), which must
  match the file. Left out, a picture or clip is told by its bytes, and else
  `.html` and `.htm` are a `bundle` and `.usdz`, `.stl`, `.obj`, `.glb` and
  `.gltf` a `model3d`; an Unleashed source has to be named. A model's format
  is always its file ending. It stores the file, a picture or clip [without
  its place, time and device](canvas.md#subscriptions-and-lifetime) but with a
  video's captions as they are, in the
  room under the [media limits](api.md#media-and-checked-visuals) and returns
  `{media,kind,mime,bytes}`. It adds no node; `mutate` does.
- `mark` draws a loose circle round, or a highlighter sweep over, 1–32
  `nodes` or a `rect`, in an optional `color`, with an optional `label` of at
  most 120 bytes on one line above it. The server works out the stroke, so an
  agent never writes points; it commits one inline [ink](canvas.md#ink-and-marks)
  node (and a text node for the label) as an ordinary edit in the agents' undo
  pool, and returns `{room,generation,sequence,node,label_node,rect}`.
- `spotlight` takes a node or world point and emits a transient highlight.
  It does not commit an edit, retain the target for future viewers or move
  anyone's camera.
- `camera` takes `target` (`{node}`, `{nodes}` with 1–32 IDs, `{rect}` or
  `{at, zoom?}` with zoom 0.05–8) and an optional `label` of up to 120 bytes
  with no control characters, and asks to
  [move the view](canvas.md#camera-turns) of the person being answered.
  It waits up to 1.5 seconds and returns `{status,resolved,sequence}`, where
  status is `shown`, `yielded` or `nobody_watching` (no open connection, or
  none that answered in time). Not built: the apps' side, so no app answers
  yet.

## The guards

`guard.rs` checks the text of a `bash` command, and a patch's deleted files,
before anything runs. They are lexical checks, best effort and not a sandbox
(SPEC, "Trust"): a script the command runs, or a string handed to another
shell, can still do either thing. The hard-line check (`run/before.rs`) reads
commands with the same lexer (`crossed`).

**Reading the text.** Words split at unquoted blanks, with quotes and
escapes honoured and substitutions kept inside their word. Commands split at
`;`, `&&`, `||`, `|`, `&`, newlines and bare parentheses. Redirections,
heredoc bodies and comments are left out. At the start of each command,
`NAME=value` words, the wrappers `sudo`, `env`, `command`, `exec`, `nohup`,
`nice`, `timeout`, `time` (with their option and number words) and bash's
reserved words (`then rm -rf x` is an `rm`) are stepped over. A command's
name is the last part of its path. The inside of a substitution, `bash -c`,
`eval` and `cd` targets are not read.

**Killing by pattern.** `killall`, `kill -1`, `kill $(pgrep …)`/`pidof` and
`pgrep … | xargs kill` are refused, with the session's running job ids in
the refusal. A plain `pkill [-f|-x] [signal] pattern` is narrowed to this
session's own jobs: Razor matches the pattern against each running job's
process group, kills the jobs that match, then runs the rest of the command
with `pkill` as a no-op. A `pkill` that matches no job of its own, uses other
flags or an expanding word, or sits behind a wrapper is refused (a wrapped one
after its own jobs are stopped).

**Deleting what the session did not make** is refused while `guards.delete`
is on (off by default). Targets are the operands of `rm`, `rmdir`, `unlink`
and `shred`, the start paths of a `find` with `-delete` or `-exec rm`, a `git
clean` without `-n`, and a patch's deleted files. An unquoted `~` expands to
the server user's home unless the text sets `HOME=`. A target the text cannot
name literally (a substitution, `$`, a glob, an unresolved tilde) is refused;
one that does not exist is allowed; one born before `since`, or on a
filesystem with no birth time, is refused with a sentence naming the path and
`razor config set guards.delete false`.

"Not made by this session" means born before `since` because that needs no
list of what the session made, survives restart, and covers everything a
command made (`cargo build`'s `target/`); a list of Razor's own writes would
refuse the most common clean-up. The cost: a resident's weeks-long session
may delete what the person made meanwhile. `since` is the session's `Start`
time; a child's worktree must be made after its `since`, or the child cannot
delete files in its own branch.

## The spill

`SPILL` is 30,000 characters and `PREVIEW` 8,192. MCP and web text past
`SPILL` keeps its first `PREVIEW` with `path` naming the full text in
`dir/spill/<at>`. Job output and each new range of a code-mode cell's output
get the shell's view instead. `read` pages rather than spills, and a `query`
is cut at 20,000 characters.

## Tools added mid-conversation

Within a conversation the list only grows. At each request a profile renders
the list and offers every declaration whose name and bytes are not already in
the conversation's prefix or additions, through its route's append path. The
comparison needs no counter and holds across restart, since prefix and
additions are in the chat's place. Sending the whole list again would invalidate
the prompt cache (the `tools` array sits before `system` in Anthropic's
hashed prefix), deferred tool search cost a cache rewrite and an extra
request, and holding additions until the next page breaks "tools register live".

- **Claude.** The bridge registers the tool on its in-process MCP server,
  marked always-loaded, and starts the CLI with `CLAUDE_CODE_INLINE_TOOLS=1`
  (and tool search on). The CLI then appends a `tool_addition` system message
  by value and the `tools` array stays byte-identical. Trap: without the
  switch the array changes and additions go by reference, depending on rollout
  state the bridge does not control. The array must keep at least one tool
  that is not deferred, which Claude Code's own tools provide.
- **Responses** appends a developer-role `additional_tools` item, kept in the
  place where it was sent, so a request after restart is the same
  request.
- **Code mode** appends the re-rendered `exec` in an `additional_tools` item.
- **The chat route** has no append path; see [generic.md](generic.md).
- A **changed** tool is a known name with new bytes and goes the same way,
  except on Claude, where its new declaration is written before the next
  message's words.
- A **removed** tool is refused by name from then on. Its old declaration stays
  until the next page so the cached prefix holds, and only code mode's
  re-rendered `exec` says that it is gone.

## Seeing an image file

`read` returns an image rather than lines when a file's first bytes are PNG,
JPEG or WebP, whatever its name. It copies the file to
`dir/images/read-<at>.<ext>` and returns `path` and `images: [{path,
media_type}]`, the shape MCP images already take, so every model path
carries it. `crop` takes `[x, y, width, height]` with a bare path. An image
over 7.5 MB, checked while copying, is refused with what would work. The copy
is what the model sees, so a later command in the batch overwriting the file
cannot change it. GIF, BMP, SVG and HEIC read as lines.

Most harnesses show images through their file reader, so routes that have
`read` (plain GPT, generic) show images through it rather than adding a
second way to open a file. GPT code mode has Codex's own `view_image`, bound
to the same `read` action. Claude uses Claude Code's Read. The tool
list stays as small as it can be.

**Placement trap.** A result's images go at the head of the next request's
user message, each after its path, never straight after the output that
named them. OpenAI's chat endpoint refuses a user message between two `tool`
messages answering one assistant message, and in code mode a nested call's
image would land between `exec` and its output. After the batch's last output
is the one place every wire accepts. Claude code mode carries nested images
with the next `exec` or `wait` result. Code mode's `image()` is a no-op
because nested results' images are already attached, so scripts written for
Codex still run.

Nothing resizes: providers scale large images before counting tokens, so a
large file costs upload size and disk space, not tokens. There is no
per-model image switch; a variant that gives a text-only model `read` fails
at its first image.

## Reading files together

The GPT code profile offers `read` beside `view_image`, so file and repository
reads need no shell command.

```text
read(path, offset?, limit?)          -> file lines, image or directory entries
read(path, find, offset?, limit?)    -> matches with path, line number and text
read(path, repo:true)                -> {root, branch, commit}
```

- A directory lists immediate names and kinds. A nonempty `find` searches for
  literal text in a file, or in tracked working-tree files under a
  repository folder; outside a repository, directory search is refused but
  listing and file reads are not. Scans follow no links and read no special
  files. Binary files (invalid UTF-8 or NUL) and deleted tracked files are
  counted separately, and a binary prefix never yields hits. Zero matches
  after a complete scan is success.
- Contents and tracked names stream; the tree is never collected, and
  directory pages hold only a bounded window of sorted names. Positions are
  one-based in a stable order. Cut lines are marked, `next` is the first
  unreturned row, and an incomplete scan says why in `incomplete`.
- Git runs with fixed, noninteractive arguments for metadata and tracked
  names only: no optional locks, lazy fetch, hooks, external filters or
  caller-supplied arguments, bounded in time and bytes, killed on drop. HEAD
  and branch inspection is shared with the startup facts; a detached HEAD
  reports the full commit and a null branch.

## Finding a skill again

```text
skill(name)                    -> {name, dir, output, path, version, next}
skill(name, info:true)         -> {dir, version}
skill(name, version, offset)   -> {dir, output, path, version, next}
```

- The [opening page](profiles.md#what-a-model-is-given-at-opening) lists skill
  names and descriptions, not the text of earlier loads. The tool and
  `find_skill` use `locate` in `Settings::skills` order. A bare name reads the
  current `SKILL.md`, rereads included.
- A page is at most 30,000 characters with no cut notice. `path` is null when
  the text is complete (the terminal uses that to show the description and
  icon) and names `dir/SKILL.md` otherwise. Linked pages are read by path
  relative to `dir`, with no second skill load.
- `version` is the BLAKE3 digest of the exact file text. `next` is the
  zero-based character offset of the first omitted character, or null at
  the end. Continue with `version` and `offset` together; a changed version or
  an out-of-range offset is refused, naming the current version, so two
  versions are never joined.
- `info` returns only the current directory and version, both null if the
  skill is missing. Neither a lookup nor a continuation counts as a load.
  Only a bare read's first page carries `name` and updates the session's
  list of loaded skills.

Returning text to a script does not prove the agent saw it, and suppressing
a second bare read could strand the agent, so a bare read always returns the
text.
