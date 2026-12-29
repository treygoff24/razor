# The Claude path

Claude runs through the Agent SDK pinned exactly in `bridge/package.json`,
with its bundled CLI. `crates/server/src/routes/claude.rs` is the route the
[core](core.md) sees, `crates/engine/src/claude/` the sign-ins and the start
of the CLI, and `bridge/main.ts` one Node process for every Claude session.
Claims about the CLI's behaviour come from runs of the real SDK and CLI
against a local capture server; re-check them when the pin moves.

## What the route says of itself

`Can` ([what each field is for](core.md#what-a-route-can-do)):

- **`acts_itself`**: Claude Code reads, edits and looks on the web with its
  own tools. While one of those calls runs, what it has done is not known, so
  a reply that is lost then waits for the person or the parent. One that
  [broke off](#a-reply-that-breaks-off) does not, nor one that a restart cut
  while none of them ran, because
  [every call is a line before it runs](#every-call-is-a-line-before-it-runs).
- **`mid_turn`**: a message joins between two steps. **`moves`**: any plan
  account of the same payer can carry a conversation on, because they share
  one folder of transcripts.
- It does not hear recordings. A page may be 180,000 tokens, so the 40,000 of
  the core is what counts.
- It answers a person [on the side](#side-replies) while a call runs.

**Whose move it is.** A request counts as with the lab until the bridge says
that the CLI waits for Razor. It says so (`with_us`) in three cases: every
call the reply still needs is Razor's; the first call of the reply is one of
Claude Code's own that waits to be told to go ahead; and Claude Code's own
last call is done and it asks whether more words go in. When the CLI wants a
result while a tool of its own is still at work, the result is owed but the
move stays the lab's. It asks for several results at once where calls may run
side by side, and for each only once. So the route keeps what it asked for,
and after each send that leaves some of it out says again that a result is
owed.

An attempt that Razor ends for its place, as when his words come while a
scheduled run is on another model, ends with the last result it gives.
Where the reply's last call was one of Claude Code's own, there is none left
to give, and the CLI waits to be told that it may ask again. It is interrupted
there.

**A place** is `{conversation, uuid}` with the payer, the store and the
account: the CLI's own name for the conversation and the last message it can
start again from. It replaces the one before, so each place is one item in
`lab_memory`. A second item, `"cut"`, stands beside it when a stop of Razor's
own cut a call off. The CLI tells Claude then that the user turned the call
down, so the next message begins with a line that a restart did it.

**The name of the conversation** and the folder the CLI writes it down in are
saved (`Did::Conversation`) before anything is sent in it, and again if the
CLI calls it something else. An erase finds every transcript by these, under
every sign-in. Razor gives a new conversation its name, and a copy of a chat
goes on under a name of its own (`fork`). The CLI finds the transcript from
another folder too, and says there what has changed ("Environment update").
For [a copy on another server](core.md#onto-another-server) the transcript goes
over as the bytes it is, and is resumed there under a new name.

**The tools a conversation was opened with** are given to the CLI again at
every open, as they were then, because one that is missing, new or changed at
an open rewrites the tools array and with it the whole cache. What came since
goes in as an addition, and a definition that changed is told in words with
the next message. The place holds the list, and a copy takes it with the
conversation.

## One bridge, a bounded number of warm CLIs

One Node bridge serves every session; each open conversation is a Claude Code
CLI child of it. The bridge with the SDK loaded holds about 73 MB and each CLI
about 167 MB. A warm conversation's next message reaches its first delta about
half a second sooner than one whose CLI must start and resume. So the server
keeps at most `sessions.idle` idle conversations warm (default 4) and closes
the longest idle first.

## Every call is a line before it runs

Every tool call, Claude Code's own tools included, waits in the SDK's
`PreToolUse` hook; the hook blocks on failure. This is the only point where
the SDK lets Razor hold a built-in tool, and it costs one pipe round trip per
call.

- **The calls of a reply are saved together** once the reply is whole and was
  not refused, in the order Claude Code makes them. So nothing of a refused
  reply runs. Claude gets the results together. Outside code mode its
  instructions say to send a wait later if it needs another result first.
- **Razor's own calls** the server runs, and it alone writes their results.
  The CLI's copy of a result Razor gave is dropped.
- **Claude Code's own** wait for a go-ahead, sent when their `Started` is
  saved. The result the CLI reports for one is its line.
- **A tool Razor does not have** is Claude Code's to answer: it says that
  there is no such tool, and Razor runs nothing it could guess was meant.

Razor's `bash` replaces Claude Code's `Bash` through `toolAliases`. The alias
target is also declared to the model, so it sees `mcp__razor__bash` beside
`Bash`; its description is one line. The undocumented
`_meta["claudecode/toolUseId"]` on the MCP call equals the hook's
`tool_use_id` and ties a `Run` to its call.

## The ledger is the record; the SDK's files are a cache

What Claude says becomes lines. Of the SDK's own data Razor keeps the place
and nothing else: no raw frames, no thinking signatures. The SDK makes every
request on this path.

Razor never reads the SDK's session files. The CLI reads them in one case: an
attempt opens from a place and its conversation is no longer open here, as
after a restart, on another account, or once an idle CLI was closed. Then
`Open` carries `resume` and `resumeSessionAt` with the place's message, and
the conversation keeps its id. A turn that ended with no message to start
again from has no place, and the next attempt opens with a page. So does one
whose instructions, kinds of tools or model family have changed, because the place
carries the profile's version. A missing middle of a transcript is not
detectable from a good tail.

- *Why not read the SDK's files as the record:* their entry format is
  CLI-internal and outside the SDK's API, so any CLI upgrade could break the
  reader; the spec rules it out too.
- *Why not `persistSession: false`:* every restart and every closed idle CLI
  would begin again from a page, losing the tool results and file contents the model
  was working from and writing the prompt cache again; avoiding that would
  mean keeping every idle CLI alive.

The files live where the CLI keeps them, so they also show in a person's
`claude --resume` list. They only grow: files past Claude Code's 30-day cleanup
stay in Razor's folder, and Razor removes one only when its chat is erased.

## Sign-in

The server runs the bundled CLI's `auth login` (`--console` for Console
billing) in the chosen store's folder. The CLI owns OAuth, callbacks and
credential storage; Razor passes instruction lines out and single codes in,
caps each pipe at 64 KiB, and after exit zero reads the store again (below).
`POST /v1/login?provider=claude|console|chatgpt` starts one (ChatGPT when
omitted) and `PUT /v1/login` sends `{code}` to the device's running Claude
sign-in without recording it. Setup, `razor login` and the terminal panel
share this path.

**Expiry.** A result's `credential_expires_at` is the end of a stored
claude.ai login's refresh chain; tokens from the environment and API keys
send none. Within three days of it, the server's own sign-in raises the
`ClaudeSignIn` notice; a named payer's gets a log line instead, because
status notices reach every person. The remedy sentence has one owner,
`claude::SIGN_IN`.

**Refusals.** `turn_end`'s reason is the result's `terminal_reason`, except
that `api_error` gives way to the last assistant message's typed `error`; no
message text is matched. `authentication_failed` (signed out, or a refused
or revoked token) and `oauth_org_not_allowed` close the conversation and end
the attempt as `SignInFailed`, with no server restart, and the turn keeps
Claude's own words. `oauth_org_not_allowed` also marks its slot refused
(below), since the CLI goes on calling that login signed in.
`authentication_failed` marks nothing: a good login whose token ran out while
it could not be renewed gets a 401 too. When the lab refuses to renew a login
the CLI empties it, and the look before the next request finds that. The pool's published
sign-in status, which helper defaults read, stays signed in while any plan
slot is eligible. The CLI
also reports an HTTP 403 as `authentication_failed`, but a 403 is the network
or a permission, not a sign-in: when the result's `api_error_status` is 403
the reason is `forbidden`, an ordinary error that leaves the sign-in alone. Other
failures leave the sign-in alone.

**The pool.** Each payer (the server, or a named person) has up to eight
plan slots, a cyber store and a key store in
`engine::claude::pool`. Slot 1 for the server in the default home
(`$HOME/.razor`) is Claude Code's own sign-in: `CLAUDE_CONFIG_DIR` stays
unset, so it shares `$HOME/.claude.json` and `$HOME/.claude/projects` with
the standalone CLI. In any other home, or for a named payer, Slot 1 is
`<sign-in dir>/claude`, where the sign-in dir is the home or
`<home>/people/<id>`. Slots 2 to 8 are `<sign-in dir>/claude-N`, always that
literal absolute path, never moved, renamed or compacted, so a slot's
transcripts and Keychain item (named by the CLI from the folder's path) stay
put. The other stores are `cyber/claude`, `claude-key` and, for the server
alone, `claude-console`. The path to the home can pass through a system
link such as macOS's `/var`. Inside the home each sign-in folder and its
parents must be real directories. Slot 1's `projects` can be absent but
never a link. At login or launch, slots 2 to 8 get `projects` as a link to
Slot 1's; a foreign, broken or escaping link, or a nonempty folder there,
is refused rather than replaced, and cleanup never follows a link. A slot's
`settings.json` that would change the sign-in route is refused by name.

**Identity.** A slot's account id is `<organizationUuid>:<accountUuid>` from
`oauthAccount` in its `.claude.json`, taken only when `claude auth status`
in that folder reports a first-party claude.ai sign-in with the same email
and, when reported, organization id, and the account did not change across the check. The email
is a display label: never a key, pin, record field or notice text. The SDK's
`accountInfo()` carries no ids and is only a cross-check. Each read gives a
slot one of: empty, plan account, Console, unverified, refused or unreadable;
a failed or partial read is unknown, never empty. A reading that changes
bumps the slot's generation, a counter unique across the process. When two
slots hold one account, only the lower one is eligible.

**Choosing a store.** With any eligible plan slot the payer is on its plan,
and `run/account.rs` picks the slot for each attempt. Only the server
checks Console, and uses it only when every plan slot is verified empty and Console is signed in;
an unknown, refused or exhausted pool never falls through to Console or a
key. The cyber store never enters Auto, the picker or usage. The server reads
the ordinary stores for itself and each payer at start,
on roster settings changes, on an explicit `GET /v1/login` and after a
`mismatch`. Mutations reconcile the stores they touched. Ordinary readiness checks
and the usage panel read the cache.

Discovery never makes a missing slot folder. Even `auth status` would write
initial settings there. On macOS Razor instead asks `security` whether the
CLI's Keychain item for that folder
exists, without requesting its password. An item without its folder means
unverified, not empty.

**Mutations.** Login and logout hold the payer's mutation lock, so credential
writes never compete. `razor login claude` takes the first slot read as
empty; with all eight holding plans it says to remove one first. An
unknown slot is never a candidate for a new login. A Console sign-in is the server's
alone. The changing slot is fenced (no new binding) and drained (its
conversations finish, at most 30 s, else the change fails), and every
changed slot is read again with a new generation when the change ends.
After OAuth, Razor checks Slot 1 again before retiring a duplicate. Slot 1
wins only if it still holds the same account. On cancellation Razor reaps
the login process and removes a newly made managed slot only when it holds
nothing beyond the initial CLI settings and their backups, the slot marker
and the projects link. An account, credentials or unknown data stay put.

Logout takes the listed generation and account id, or the physical number
for a managed slot with no listed id. It rechecks the slot after draining,
runs `auth logout` in that slot and requires an empty reading before removing
a Razor-made folder. Slot 1's folder and the shared transcripts stay put.
The terminal lists the slots again to report a surviving copy by account id.

**Launch.** `engine::claude::pool::Launch` is the only way to start the CLI or
SDK, for status, login, logout, readiness, opens, resumes, retries,
`claude::answer`, standups and watches. It clears the environment and keeps
an allow-list of the server's own (`HOME`, `USER`, `LOGNAME`, `PATH`,
`TMPDIR`, `LANG`, `LC_*`, `TERM`, `SHELL`, `TZ`, `RAZOR_VERSION`,
`HTTP_PROXY`, `HTTPS_PROXY`, `ALL_PROXY` and `NO_PROXY` in either
case, for a machine that reaches the internet only through one, and
`NODE_EXTRA_CA_CERTS`, `SSL_CERT_FILE` and `SSL_CERT_DIR`, for a proxy that
opens TLS with a company's own root), then adds only the route's settings: a
plan or cyber slot's `CLAUDE_CONFIG_DIR` (none for the shared Slot 1) and
`ANTHROPIC_BASE_URL` from `[claude] base_url` alone; a key route's key, URL
and `claude-key` folder; Console's folder. No ambient Anthropic key, token,
base URL, secure-storage folder or helper override reaches the CLI. Where a
proxy is set, Razor adds this computer's loopback addresses to its own
`NO_PROXY` as it starts, because the CLI and Razor's HTTP client would
otherwise send a vault worker's or a local model's requests to the proxy.

**Refusals and moves.** Before a one-shot request the slot's sign-in is read
again, and one that has changed or gone is marked refused, so Auto skips it
until a read finds it signed in again. In a chat `oauth_org_not_allowed` marks
the slot too, unless it is the payer's only usable one: that goes on being
asked, so the person keeps Claude's own words and it works once they have paid.
A slot refused in a chat for any other reason is passed over for the rest of
that turn only. A `mismatch` from the bridge means that somebody else is
signed in there now. The bridge looks before each request, so this one never
left: the route reads the payer's pool again and ends the attempt as
`NeverLeft`, and the same messages go again: once as they are, then once from
a page. A third time ends the turn.
A start that fails while Razor is stopping counts as `NeverLeft` too, because the
stop can cut off the check of its files.

The server's status warns about the earliest reported credential expiry
within three days among its currently eligible slot generations. A report
from one slot cannot clear another's warning; a retired generation stops
contributing. Named payers' expiry warnings stay in the local server log.

**Moving accounts.** Every plan slot shares Slot 1's `projects`, so a chat
that moves between plan slots of one payer keeps its conversation, also in the
middle of its work. A key, Console and the cyber store have folders of their
own.

**Keys never reach model text.** The bridge removes each value of
`claude::KEYS` (from the conversation's env) of 16
characters or more, longest first, as `[key removed]`, from text, thinking,
calls, notices, errors and `turn_end`; shorter values are placeholders whose
removal would cut ordinary words. A call's name, input strings and field
names are cleaned, and when that changed the input the `PreToolUse` hook
returns the cleaned copy as `updatedInput`, so the call runs as its line says.
Nested code-mode calls are cleaned by the Rust task with keys the bridge
sends at open. Streaming deltas hold back any tail that could still become a
key, so the joined pieces equal the entry; what is held goes out before the
block's entry and before `turn_end` or `closed`. Tool results keep what they
hold. A sign-in that lives only in the CLI's credentials file is unknown to
the bridge and not removed.

## The bridge's options and why

Everything the model sees comes in `Open`: the startup list as
`systemPrompt` ([profiles.md](profiles.md)) and the tools, split in the
bridge alone into Claude Code built-ins, aliases (`{"builtin": "Bash", "to":
"bash"}`) and Razor's tools served raw on an in-process MCP server. Raw
serving puts each declaration on the wire byte for byte. Commands carry the
`open` stamp of the conversation they were sent to, and the bridge ignores
one whose conversation was replaced or closed.

- **`settingSources: []`.** Instruction files reach the model through the
  startup list in the person's order on every route; the CLI's own loading
  would add them twice, with its hooks. So no Claude Code hooks run. The SDK's
  `project` source would also take the folder's permissions, environment,
  model, MCP servers and plugins, which Razor must never take from a folder.
- **`settingsDelivery: 'initialize'`.** The SDK sends settings in the stdin
  initialize request and waits for `settings_applied: true` before forwarding
  work. Razor does not put settings on argv or try a second initialize.
- **`verbatimPrompts` on.** It skips the CLI's per-turn attachment pass, but
  the CLI still sends its own environment section (working directory,
  platform, model, date), so Razor's route prompt has none.
- **A fixed title** (`razor <session>`), so a conversation makes no title
  request.
- **Attribution off**, since without the person's setting the CLI adds an
  attribution reminder to every first message.
- **No claude.ai connectors.** With a claude.ai sign-in the CLI would connect
  the account's connectors in the background: undeclared tools, run outside
  the tool service, rewriting the cached prefix from the second request.
- **Compaction off** (`autoCompactEnabled`, `precomputeCompactionEnabled`,
  `idleCompaction`): Razor owns the context gauge and the handover. Left on, a
  `prompt_too_long` makes the CLI summarize the conversation on its own; off,
  the attempt ends `TooLarge` and the chat goes on from a page.
- **Tool search on with `CLAUDE_CODE_INLINE_TOOLS=1`.** An addition then
  travels inline and the tools array stays byte-identical
  ([tools.md](tools.md#tools-added-mid-conversation)). The array gains one
  inert placeholder; no search tool is offered and nothing is deferred.
- **`CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH` = 1,000,000**, because the CLI
  cuts MCP descriptions at 4,096 characters and code mode's `exec` carries
  every tool's declaration.
- **`CLAUDE_BASH_MAINTAIN_PROJECT_WORKING_DIR=1`** makes `Bash`'s declaration
  say a `cd` does not carry over, which is true of Razor's shell.
- **A one-shot answer** (`claude::answer`) runs the CLI in `/` with no tools,
  settings sources, tool servers or connectors. Trap: in the last text block of a
  message the CLI reads a file named after an `@` and runs a `/command`, with
  no tools and no settings too. So the text goes in as `stream-json`, in a
  block before a fixed last one (`claude/answer.md`), and arrives word for word.
  Trap: the CLI tells the model the account's email address, which it reads from
  `.claude.json` or looks up, and no switch stops it. So each answer gets a new
  `CLAUDE_CONFIG_DIR` whose `.claude.json` has the account's ids alone, and
  `CLAUDE_SECURESTORAGE_CONFIG_DIR` names the real sign-in, which the CLI reads
  and renews in place. Of its own, the CLI then adds only today's date.
  The folder is open to its owner alone, and holds the instructions too, because
  every user of a machine can read a program's arguments. No switch turns off an
  administrator's hooks, plugins, tool servers or prompt logs. So for
  `razor answer` the CLI is first asked `get_settings` on standard input
  (`check_managed`). It lists its managed settings from files, a Mac's
  profile, a `policyHelper` or Anthropic's server, and gets the text only when
  none of those is in them. `served_settings_state` says where the server's stand:
  `pending` is asked again, and all but `ok` and `ineligible` end the answer.
- **Refusal retry and fallback off.** Each conversation and one-shot answer
  sets `CLAUDE_CODE_DISABLE_REFUSAL_RETRY` and `_FALLBACK`. Trap: the CLI
  applies the `env` of its managed settings and legacy config over them
  whatever `settingSources` says, and with both at `0` one refused turn sent
  three requests. So before the CLI starts, `claude::check_refusal_retry`
  reads the files that CLI would read, found as it finds them
  (`.claude.json`, `.config.json`, `remote-settings.json`,
  `managed-settings.json` and `managed-settings.d/*.json` in their platform
  folders), and fails the open with a sentence naming the file if any sets
  either switch to something other than true. It cannot see Mac
  configuration profiles, Windows registry policy, uncached server-managed
  settings or edits after the check.
- **Helpers** get `CLAUDE_CODE_SILENT_TURN_REMINDER=false`, since a parent
  reads its helper's report, not what it writes on the way. Other
  conversations keep the CLI's default, which reminds some models to write to
  the user.
- **Hooks block on failure** (`onFailure: 'block'`): a callback that throws
  refuses the call or stops the batch, where by default the CLI treated its
  answer as empty and ran the call unadmitted.
- **Thinking is adaptive with `display: "summarized"`** (below).

## Calls and turns

- **`Input`** becomes one SDK user message per admitted batch, each input's
  images (read from their files, base64) before its text, in entry order. The
  message UUID combines the position at open, an in-memory count of
  opens there, the batch's last entry and a Razor marker, so a reopen at the
  same position (an account switch after a refused input) gets a new UUID.
  The CLI skips a UUID it already stored. Its `command_lifecycle` frames say
  which input it has taken; the turn's end carries the last one (`took`). A
  message that joined a turn and was not taken before that ended goes again,
  as one that never left. The frames are missing from the pinned SDK's types.
- **Ending a turn.** A `Result` with `settle` (handover, finish) marks the
  turn, and while marked each result carries `_meta['claude/endTurn']`, which
  ends the CLI's turn with no further request. A successful
  `no_reply_needed` carries the same mark, because the CLI answers a response
  with no visible text by asking once for one, so an empty end is not a quiet
  one. `PostToolBatch` still stops a marked batch whose result the CLI does
  not end on. Trap: the hook's stop writes a note after the result that every
  later resume puts back mid-history, rewriting the whole cache, so
  the end-turn mark is the primary path.
- **History stays append-only.** Fable checks the history before each
  thinking block, and an edited prefix is a 400, not a cache rewrite. Tools
  are added inline and settling ends the turn for the same reason. Fable's
  thinking is bound to its account, so a resume on another account or a
  switch away drops earlier reasoning; the request still succeeds.
- **`Effort`** applies effort, speed and model together before the next
  queued prompt; if the SDK throws, none changes and the bridge warns. When
  `supportedModels()` lists levels that exclude the chosen effort, the bridge
  warns once per session (remembered for 64 sessions, not across restarts).
- **Order is Razor's, but for Claude's own tools.** The CLI runs what is marked
  read-only together and all else alone, so the bridge marks every tool of
  Razor's read-only and the core [orders them](tools.md). Of Claude Code's own,
  the CLI still holds back `Edit` and `Write` until all before them is over,
  and all after them until they are. No call steps
  aside for a person's message: the CLI allows that only without a
  `PostToolBatch` hook, and every conversation registers one.
- **Scripts.** In code mode the route runs top-level `exec` and `wait`; calls
  from a cell go to the runner, outside the SDK's tool batch, and their results
  go back into the cell. When a cell stops waiting, its calls that can go on as
  jobs do; when the cell ends, its commands can go on too.
- **The end of a batch is Razor's to use.** That hook asks Razor at the end of
  every batch whether more is to go in (`side_boundary`) and holds the CLI
  until it hears. Where a send that closed this batch has left, all that waited
  went with it and the CLI is let go at once. What went with an earlier batch
  says nothing of this one. Otherwise, as where only tools of the CLI's own ran
  or one of them ended last, the boundary counts as a reply of its own and the
  CLI is held for the send that answers it: waiting mail and the ask for a page
  go in there, and a conversation with a page to go on from ends there.
- **Escape.** The CLI's own `tool_result` for a call stopped before Razor's
  answer reached it is not mirrored; the turn end records that call
  `Unknown`.
- **A resume the CLI refuses.** The typed pre-init
  `resume_target_not_found` result, the CLI's own words that its transcript
  lacks the message to resume at (`No message found with message.uuid of:`
  with `num_turns === 0`; it gives no typed reason for that), or a writer
  fence that prevents starting the CLI at all, proves that nothing left.
  The conversation is tried once more, and then a page takes its place. A
  close or EOF without that evidence proves nothing, and the reply counts
  as lost. An unexpected mid-turn close logs the reason to the server log.
- **Notices.** `system/informational` lines become notices only at level
  `warning` or when they stop continuation; the rest are the CLI's own
  screen tips.
- **Missing attachments.** When the CLI drops an image it cannot process and
  retries, its synthetic error carries `api_error: "media_removed"` outside
  the SDK's type; the bridge reports one notice, after the input was
  accepted, without paths.
- **`/gauge breakdown`** asks the open conversation for the SDK's context
  categories outside the turn queue, one lookup at a time, answering within
  four seconds. Razor labels used categories by their stable SDK IDs, not the
  SDK's display names, and omits unrecognized IDs. Only Razor's gauge sets
  the window and the handover point.

## How Razor's job verbs reach Claude

Claude Code's own shapes for everything they cover, adapted to Razor's
shell, and one Razor tool, `terminal`, for what they do not. The model
already knows `Bash` with a timeout or `run_in_background`, reading the
output file to peek, a `<task-notification>` when a background job ends, and
`TaskStop`: the loop Claude models run every day. Razor's own verbs beside
`Bash` would give the model names it was not trained on and two accounts of
the same job, since Claude Code's `Bash` declaration is shown whatever Razor
declares. Folding verbs into `Bash`'s fields is impossible: Razor cannot
change that schema.

| The model sees | Runs |
| --- | --- |
| `Read`, `Edit`, `Write`, `WebSearch`, `WebFetch` | Claude Code itself |
| `Bash` | Razor's `bash`: background is `wait_ms: 0` with `timeout` as an explicit deadline (none without it); foreground waits `timeout` or 120 s, at most 600 s, then keeps running in the background |
| `TaskStop` (`task_id`, or deprecated `shell_id`, as `job-N` or `N`) | Razor's `kill` |
| `mcp__razor__terminal` | `bash` with `pty`, `send` or `wait` |
| Razor's tools from `data/tools.json`; scripted and MCP tools as `mcp__razor__<name>` | Razor's own tools or the tool service |

The served `bash` and `kill` exist only as alias targets, each one line
sending the model to `Bash` and `TaskStop`. Claude Code's Monitor is not
offered: an until-loop started
with `run_in_background` prints its event and exits, and the end notice wakes
the agent.

**`terminal`** runs a program under a real terminal, 40 rows by 120 columns.
`command` starts it as `job-N`; `job` with one of `text`, `key` or
`secret_file` types it, then waits for `pattern`, `quiet_ms` of stillness,
exit, or `timeout_ms` (default 10 s), and returns the screen; `job` alone
returns the screen at once. An installer with N prompts takes N + 1 calls.

**Results are worded like Claude Code's `Bash`, in Razor's words:** "Exit
code N" then output (an error when N is not 0); a running job as running in
the background with its output file; a foreground timeout as moved to the
background; a spill as `<persisted-output>` with the shell's view, only when
the job ended and spilled; `kill` as "Stopped job-N."; `terminal` as a status
line and the screen; a job's end as `<task-notification>` with Razor's job
id, call id, output file, status and the call's `description`. The file is
for progress needed now. A foreground sleep can keep Claude from hearing
that the job has already ended.

Claude Code's `Read` returns a file whole up to 25,000 tokens and refuses
more, bypassing Razor's paging. Razor leaves that default: Read is a small
share of result text, and a lower cap would refuse a tenth of reads, each
costing a turn.

**Where the CLI's text is not true of Razor:**

- `Bash`'s declaration says the shell reads the user's profile, blocks
  foreground `sleep`, and has a background default of 30 minutes and maximum
  of two hours. Razor's shell does none of these; the plain Claude route
  prompt corrects the timeouts, because the CLI's switch to drop that text is
  unreachable through the SDK.
- When `Read` shrinks an image past 2,000 px, the CLI appends its scale note
  (`[Image: original …, displayed at …]`) as a separate user message, merged
  into the person's turn. An agent once took it for the person's words.
  Razor cannot move it; it is never a line and no page carries it.

## Progress updates and reasoning

The bridge requests adaptive thinking with `display: "summarized"`, which
returns both reasoning and the notes a model writes for the person between
tool calls, each as its own signed thinking block. The "updates" display
would empty the reasoning.

The CLI reads each block's kind from its signature and lists the note blocks
in the assistant frame's `narration_block_indexes`, a field absent from the
SDK's types, read through a cast. In recorded responses the mark agreed with
Anthropic's documented rule on every block. Blocks become lines as their
frames arrive, except calls, which wait for the end of the reply:

| Block | Recorded |
| --- | --- |
| thinking with words, listed | a `void` line, then `Text` with `summary: true` |
| thinking with words, not listed | `Thinking` |
| thinking without words; `redacted_thinking` | nothing |
| text, tool_use | `Text`, `Call` |

Position is not consulted. Every thinking delta streams live as a Thought; a
note's void drops its live words as its reply lands, and the terminal marks
it "· summary". The void and the entry are written before the bridge waits on
anything, so a close cannot leave words voided and unrecorded. The words are
Anthropic's summaries; the SDK keeps the original signed blocks for the next
request. A note before a call lands as Text ahead of the call, and counts as
the answer a person is owed before more work.

If the CLI stops sending the field, every block becomes a Thought: nothing is
lost.

## Request receipts

Each main answer's blocks are recorded as they arrive, then a `Response`
without native data at `message_stop`, counting input and both cache
counters from `message_start` and output through the last `message_delta`.
An abandoned or unfinished attempt gets no receipt. `sent_at` is the SDK's `requesting`
signal, not a wire time; `first_ms` runs to the first nonempty delta.
Receipts precede `limited`, `settled` and `turn_end`, because a later receipt
would clear a pending limit. For each SDK result the bridge subtracts what
receipts already counted and carries the remainder; a receipt sum above a
result counter, or an incomplete result, marks the turn's usage incomplete.

The pinned Agent SDK forwards `cache_creation` from main-thread message starts
and usage deltas. The assistant envelope can precede the final delta, so the
bridge takes the last cache-bearing snapshot in that message's stream, not a
sum of snapshots and not the CLI result. An aggregate-only delta leaves the
last split in place if its aggregate agrees with the start; a contradictory
aggregate invalidates the split. Each lifetime count must be a nonnegative safe
integer, and their sum cannot exceed the aggregate. Bad splits are discarded;
an explicit zero survives and a missing bucket stays missing. The result's
residual never has a split; receipts are added to it once.

When a request clock belongs to the same settings and declaration span through
the receipt, `cache_context` carries its open, span and served model. Settings
and tool changes, SDK retries, fallback, conversation reset and unfinished
streams split the span. This records a boundary, not prompt-prefix equality;
Claude has no signal for that. See [Cache-write evidence](usage.md#cache-write-evidence).

## Account usage

Each conversation asks the SDK's experimental usage call at init and after
turn ends, at most once a minute, one at a time. Valid readings become
percents with millisecond resets. `model_scoped` rows replace a legacy reading
only under the same model name; equal numbers do not prove models share a
limit. The all-model 5-hour and 7-day readings stay separate. Inside a
conversation this answer is Claude Code's saved copy; fresh numbers come from
[asking on demand](usage.md#asking-on-demand).

When the call fails or changes shape, `rate_limit_event` rules: it updates
only the named windows, and a status without a measurement keeps the
window's numbers and sets only `rejected`. The CLI's untyped `unifiedWindows`
on that event gives the 5-hour and 7-day fallback (event utilization is
fractional, the usage answer is percent), and its untyped `usageScopes`
(`others`, up to 30 entries, then `claimed`) feeds scoped windows with
`scoped: true` and `status` from `at_limit` (a rejected event whose
`rateLimitType` is neither `five_hour` nor `seven_day` treats a `claimed`
entry without `at_limit` as rejected, falling back to the event's `resetsAt`).
If a rejected event leaves the requested model uncovered by any live rejected
window measured in that event (`appliesTo` in `bridge/usage.ts`, mirroring
`crates/protocol/src/status.rs`), the bridge reports a scoped rejection named
after `usageScopes.claimed.usage_scope` when it is 1 to 64 characters, its key
is non-empty and neither `5-hour` nor `7-day`, and `appliesTo` matches the
requested model; otherwise it uses the requested model id, without inferring a
5-hour or 7-day quota, and sends `usage` before `result` emits `limited` or
`turn_end`. A rejected window carries
`reason` from the event's `limitScope`, `overageDisabledReason` and
`errorCode`, which the status pane shows. At most 32 names of 64 characters are
kept.

The usage answer's `utilization_precise` wins over `utilization`; its
`resets_at` is ISO time, the event's `resetsAt` unix seconds. Each
`model_scoped` row keeps its `display_name` verbatim and goes out with
`scoped: true`, even with no numbers; an absent `model_scoped` measures
nothing and clears nothing. The bridge and allocator share the same
[window matching and merge rules](subscription-allocator.md#window-interpretation-and-freshness).

A refusal whose reset has already passed comes without a `rate_limit_event`.
Claude Code then says it only on its synthetic assistant message, whose untyped
`api_error` is `usage_limit_reached` and whose `api_error_params.rate_limit_info`
has the event's shape; the bridge reads it as that event when none was a hard
refusal. `limited` then says a minute from now.

`limited` carries the latest reset among this attempt's hard refusals, or
`null` when any of them had none. A rejection while overage is in use or
allowed is not a hard refusal; without a hard refusal, errors, safety stops
and unsupported models never send `limited`. A `limited` hint is
attempt-local, does not override a terminal sign-in rejection, and is dropped
when the bridge exits without a terminal result.

## Launch, identity and exit

Before a turn opens a conversation, the server checks that the chat's working
folder still exists as a directory. If it is gone, the turn ends naming the
folder and nothing is sent; the message waits, and the same conversation goes
on once the folder is back. A conversation that is still open goes on without
the folder. Razor never changes a chat's working folder by itself.

The open carries the CLI's whole environment in `env`. The bridge passes it
to the SDK on a fresh object in which every name of its own environment that
`env` lacks is `undefined`, so no ambient key, config or secure-storage
folder reaches the CLI.

An open for a plan slot carries `identity`: the slot's folder (`null` for
the shared `$HOME/.claude.json`) and the organization and account UUIDs.
Before every prompt and held input reaches the SDK, the bridge reads
`oauthAccount` from that folder's `.claude.json` and requires both UUIDs;
off the Mac, whose store is the Keychain, it requires the folder's
`.credentials.json` (`$HOME/.claude/` for the shared slot) to hold a
non-empty `claudeAiOauth.accessToken`, checking presence only, so the CLI's
in-place token refresh passes. It requires the SDK's `accountInfo()` (read
once per process) to report `firstParty`, no token or key source, and the
file's email. A file that cannot be read or parsed, or has the wrong shape,
is a difference, and neither its contents nor the parser's message are
logged. On any difference it sends `mismatch` with `unsent`, the input
entries not yet given to the SDK, and closes. The reason names no account.

These checks bind the slot's `.claude.json` account, the presence of its
stored sign-in and the allow-listed environment; they cannot prove the token
belongs to that account. `accountInfo()` carries no UUIDs and an OAuth
bearer token is opaque, with no account claim to read offline, so a
`.credentials.json` replaced out of band while `.claude.json` still names
the old account is not detected.

The bridge spawns the CLI itself to see it exit. An erase waits for that exit
too, because a CLI may write in its transcript until then. Closing a
conversation waits up to `EXIT_FENCE` for that exit; the next open of the same Razor
session, or one resuming a transcript that process wrote, starts only after
it. A resume whose writer was not seen to exit closes with an error, so the
chat goes on from a page, and that writer's fence stays until its CLI does
exit. An open that never started a CLI holds no fence: closing it neither
replaces nor clears its predecessor's. A stale open's lines are dropped by
its `open` number. Each spawned CLI's exit sends `exited` for its open once;
none is sent for a CLI not seen to exit, so Razor treats it as still writing.
The CLI's stderr keeps a 1000-character tail that a failed close's error
carries, as the SDK's own spawn did.

### What a lost reply may have been

Anthropic refuses some requests, and Razor never sends a refused one again. So
the order of things around a request has to show, after any crash, whether an
answer could have been a refusal.

- **Saved, then sent.** The core saves `Sending` before the route hands the
  bridge anything. From then on the request may have gone.
- **The last result goes back only from a save.** Once a reply is whole
  and the CLI wants the result of one of its calls (`claude_dispatch`), the
  route says `with_us`, and the results go back in a `Send` of their own. The
  bridge counts the calls of the whole reply, not only those already running,
  and a batch that is denied, left to the SDK or interrupted waits for the
  same word.
- **A close while Razor has the move** kills that CLI before its callbacks are
  released: an SDK interrupt can make up a tool result and send a request
  though Razor never gave one. When the server exits it closes the bridge's
  pipes and does not kill the bridge first, so the bridge can cut those CLIs
  before they see the end of the pipe.
- **A refusal is said first.** The bridge sends it and waits until the route
  has dropped the reply's calls and told the core, and only then lets the tool
  hooks go. The core saves it (`Replied`, `refused`), so a crash or a planned
  stop before the turn's end is a refusal too, and nothing asks again. What is
  still open is a crash before that save, in the moment after the answer came. The
  first sign counts: `stop_reason: "refusal"` in the stream or on the message,
  or the CLI's `model_refusal_…` notice.
- **What proves that nothing left:** the CLI was never started, it could not
  resume, it is signed in as somebody else, or, on a planned stop and never in
  cyber mode, its turn had not begun. Silence, an end of the pipe or a missing
  acknowledgment proves nothing, and the reply is `Unknown`.

On a planned stop the bridge interrupts the turn as an Escape does, and names
in its end the last message the transcript stands at (`stands`), even when
Claude had not said a word yet. That is the place the chat carries on from.

### A reply that breaks off

The bridge lets no call of a reply run before the reply is whole
(`message_stop`). When the stream ends early after a call was written, the CLI
goes on as if the reply were whole, asks for that call, and is denied. The
bridge ends the turn as `unfinished`, and the route says `Unknown` with
`broke_off`, so the core [asks again](core.md#when-an-attempt-ends).

- **Where it goes on from.** The CLI has written the broken reply into its
  transcript, so the bridge keeps the place where that reply began (`before`)
  and names it as `stands`. What came before it is neither lost nor repeated.
- **Words that joined the turn** and that the CLI never took are not at that
  place. Then the route names none, and they go again as maybe seen.
- **A stream that breaks off before any call is whole** is asked for again by
  the CLI itself, several times. When it gives up, it ends the turn with an API
  error, and Razor does not try once more.

The other routes need none of this. GPT's calls run only after a whole reply,
and it asks again by itself before the core does so once. Google's program may
have been at work beside the reply, so a lost one waits (`waits_if_lost`).

## Model evidence

The [model mismatch guard](profiles.md#the-model-mismatch-guard) compares
the bridge's own requested model, latched per prompt, with
`message_start`'s model (so an aborted stream still
counts), the assistant message's model and any `fallback` block's
`to.model`, `usage.iterations` entries of type `fallback_message`, and
`system/model_refusal_fallback` unless it reverts. `init.model` and
`modelUsage` are not evidence. IDs match when equal after removing a trailing
`[1m]`; nothing else is blurred, and empty IDs and `<synthetic>` are ignored.

With refusal fallback off, as Razor sets it, a refusal yields a
`<synthetic>` message, so the fallback event is read but cannot be driven
by a live refusal in that mode.

At turn end, only a unique `modelUsage` entry matching the observed model can
set the window. The SDK's totals include earlier models, so taking their
largest window can hide a switch to a smaller one. Without a unique match,
the bridge uses the SDK window measured at open or on the last model switch.

## Side replies

The bridge sends the pinned CLI's undocumented `side_question` control request
through the SDK's `Query.request`, only after the active prompt reports its
requested model, on that CLI and its payer. The SDK's own `askSideQuestion`
sends the same request but cannot pass pictures. The CLI takes them as
`images: [{media_type, data}]` beside a string question. It drops one over
5 MB of base64 and forwards a malformed one unchecked, so the
[runner](controller.md#side-replies) sends only pictures that fit, whose type
Razor read from their bytes when they were stored. A picture that cannot be
read any more ends the attempt without a reply.
Razor sends the shared side instruction with the person's words as a quoted
JSON string. It tells Claude that its next main step will receive the message,
so a side reply defers action without asking the person to send it again.
A family name on a key, such as `anthropic/opus`, goes to the CLI as written,
which tries older versions when the API rejects the newest. The bridge compares
answers with the full id that the CLI's model list gives for it.
A different main model, observed fallback or in-place model change cuts off
the side path for that prompt. The CLI builds the side request with
the main request's model and context, for one turn with no tool execution,
no cache writes and no native transcript entry. Razor passes earlier shown
side pairs as history. It drops synthetic, unfinished, empty and refused
answers. Cancellation signals the SDK and frees the slot without waiting for
it. An observed refusal fallback emits a model alarm before a textless reply.

The pinned Claude CLI can call `ListTools` while its `PostToolBatch` callback
waits, so a relist ahead of an input does not wait for the hook to return.

The pinned CLI's control reply does not report served model or usage. Razor
records the prompt's requested model and no usage. This is weaker than the
main turn's served-model guard: a fabricated Messages response naming a
different model can return its words without a fallback marker. The request
model does not prove which model answered. A later main request only raises
the alarm if it receives evidence of a different model itself.

## Outside constraints

- The SDK sends a block's message before its `content_block_stop`.
- `usage` is per CLI turn and `modelUsage` cumulative; an aborted result can
  omit a request.
- Razor's lines end at `\n` alone; node's readline also splits at U+2028 and
  U+2029, which JSON leaves unescaped, so the bridge splits lines itself.
- The bridge outlives the SDK's TERM and KILL timers on exit
  (`SDK_CLOSE_GRACE`, `SDK_KILL_GRACE`), or it could strand the CLI child.
