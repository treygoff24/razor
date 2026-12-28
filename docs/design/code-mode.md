# Code mode

In code mode a model writes JavaScript that calls Razor's tools, through one `exec` tool and its `wait`. GPT reads Codex's code-mode shape; Claude reads Claude Code's REPL shape. Both run on one QuickJS engine (`crates/engine/src/code_mode/`). It is on by default for GPT on the ChatGPT sign-in (`[profiles.codex] code_mode`) and off by default for Claude (`[profiles.claude] code_mode`); Chat providers and the Google subscription never use it.

## How a cell runs

- **Admission.** The outer Call is saved before a cell starts; the raw source stays readable in the ledger and is never rewritten.
- **Engine.** A dedicated thread owns a plain QuickJS runtime and drives its pending jobs itself; synchronous host functions send the call and return a promise. No JS work runs on the session's task.
- **Globals (GPT).** `tools` holds every nested tool from the profile, `handover` included, and the profile exposes `text`, `exit`, `image`, `generatedImage`, `setTimeout`, `clearTimeout`, `ALL_TOOLS` and `yield_control` as globals. There is no Node, console, filesystem, network or import loader. Only `exec` and `wait` are direct tools.
- **Names.** A cell is named by its exec's call id, which `wait` takes as `cell_id`; an id must be 1 to 128 ASCII letters, digits, `-` or `_`. A nested call gets `<exec-call-id>:<n>` and queues its Call before returning a promise. The queue holds 64; a full one makes the cell thread wait, never refuses a call.
- **Nested calls** go the same way as direct ones: saved first, normalized by the same profile, and run in [the same order](tools.md) as the calls of one reply: side by side, but for edits and the like. `exec` and `wait` hold nothing up, nor does a wait on a job, so a session can always act on a job it is waiting on. Nested calls are not wire calls.
- **Results.** Each nested result is recorded once, then resolves its promise with the structured value, or with the text when it is not JSON (`handover`'s sentence). A command that ran (an `end` object, exit or signal) resolves even when its outcome is an error; refusals, launch failures and unknown outcomes reject. An uncaught JS error's text reaches the exec's error result verbatim.
- **Yield.** GPT's exec yields after its pragma's `yield_time_ms` (30,000 ms default) or at `yield_control`; `wait` defaults to 10,000 ms on the same cell, and from the second time on it lasts at least 120,000 ms, or until the cell ends or yields, since each one costs a request with all the model has read. The script's end wakes every wait on it, `yield_control` only one. Claude's `wait` does too. Both keep Codex's 10,000-token output default. Set `max_output_tokens` in GPT's exec pragma or `max_tokens` on `wait`.
- A GPT yield asks the runner to hand off eligible pending calls, including MCP and plugin calls, as jobs without waiting out the threshold. Their promises resolve with the running result. Outstanding Claude command waits do not get this early release.
- **Output** is spooled to a file. Up to `max_output_tokens` × 4 characters, capped at 30,000, it is shown whole; past that it gets the shell's view (head, tail, error and diff matches, at most 8,192 bytes, the full-output path beside it). Error-looking lines are always matched, since a script's own status says nothing of the commands it ran. Only bounded spool ranges are read, and `wait` shows only the new range. Exec and wait return Codex's "Script running with cell ID …" and "Script completed" lines verbatim.
- **Limits.** Four running QuickJS runtimes per open conversation, each with a 64 MiB heap, 1 MiB stack and 64 timers. The interrupt handler sees stop and terminate even in synchronous JS. Ending a module drops unawaited promises and timers but never undoes a started action.
- **Lifetime.** A cell ends with its turn; its shell jobs keep running, and a cell and a job have separate lifetimes and ids. A finished cell is just its spool. Its final status is published by rename before the cell is marked done. With no saved status, exec or wait reports the cell running only while the current conversation tracks it as live; otherwise "Script ended with no status saved, so its outcome is unknown; check what it did before relying on it." with the output spooled so far. Escape stops the turn's cells at once, before the model path ends the turn, and their foreground jobs, not detached jobs or helpers. A new page waits for the active batch, never for yielded cells. Restart resumes no JS state and reruns nothing; unfinished calls become Unknown.

**Trap: read status before length.** A result reads the cell's status before the spool's length: once the status is final, so is the length. Reading the length first lets a cell that finishes between the two reads report "Script completed" without its last output.

**`handover` is a nested tool.** Codex shows every tool inside exec, and SPEC section 5 says code mode renders tools inside one `exec`. When `handover` was direct-only, a GPT cell calling `tools.handover({note})` failed with "not a function", the new conversation had no note, and it answered the person's last ask twice. A direct `handover` call still runs, since a call's name is checked against the nested tools too. A cell's handover settles its batch as a cell's `finish` does.

## Why QuickJS, not V8

Codex uses the direct V8 binding. Razor uses rquickjs 0.15.0 (QuickJS-NG): a JIT buys little for scripts that spend their time awaiting tools. In a scratch measurement of fresh runtime, async work and disposal, a QuickJS cell took about a tenth of V8's time, held a fraction of its memory, and its probe binary was about 1.7 MB against 48 MB. Idle sessions keep no engine.

The signal to switch back to V8 is an observed script feature QuickJS cannot run, not this benchmark.

## GPT: Codex's text, and where Razor departs

Exec and wait keep Codex's names, grammar, pragmas, defaults and helper lines. Departures:

- **Tool updates.** On the ChatGPT sign-in, Razor adds just the changed declarations for MCP, scripted and plugin tools (and `mcp_search`) inside the `functions` namespace. Each update follows earlier calls and ordered results, before the new user content. A change to the raw schema alone does not repeat identical rendered text. A removal marks the original name unavailable so adding the same declaration later offers it again. Additions with a completed response or a retained partial reply are kept with the conversation once; an unanswered request's additions are discarded. Resume reads the existing additions, and a new conversation starts with the current tools.
- **Tool list.** A cell gets its JavaScript tools from the request that offered it, including between yields. Dispatch resolves the tool name against the live tool list.
- **A second wait** on a running cell or job: the cell's lasts at least 120,000 ms, and an empty `write_stdin` from a later script returns at once. The descriptions say so.
- The engine line names a fresh QuickJS runtime, not a V8 isolate.
- `store`, `load`, `notify` and `audio` are omitted: across 898 exec cells, `store` was called six times, `load` three, `notify` and `audio` never, and the last two need output kinds Razor lacks. A script reaching for one reopens that omission.
- `image` is a no-op: Razor shows every image a nested result names after the cell's output, so a script passing `view_image`'s result to it runs unchanged. `generatedImage` writes its argument's `output_hint` as text for the same reason.
- The deferred-tool catalog and `tool_search` guidance are omitted: Razor uses [MCP search](mcp.md#search), not Codex's deferred catalog.
- MCP return types stay `Promise<unknown>`: the profile gets no output schema to render. Codex's shared MCP types are left out, since Razor returns its own shape, which the text states in a sentence: `{output, path, images, structured, is_error}`.

`secret_file` is the only secret form: send reads its bounded bytes and records only the path. Nothing scans source for secrets.

## Claude: Claude Code's REPL shape

The rule is never to fight the weights: a program behaves exactly as its model was trained to expect. So Claude does not read Codex's `exec`. Claude Code ships its own code mode, a `REPL` tool over one persistent JavaScript context, and Claude's code mode speaks that shape on Razor's engine, taken from Claude Code's own tool description and global declarations. `[profiles.claude] code_mode` is the one switch.

### What Claude sees

- **Tools:** `exec` (one field, `code`), `wait`, `no_reply_needed` (so a turn can end with no reply), and Claude Code's own `WebSearch` and `WebFetch`. The tool is named `exec`, not `REPL`, because it behaves differently (a context per turn, a yield, no detached scripts) and the record and clients already draw a cell under that name; its description says it runs JavaScript with Claude Code's REPL globals. `wait` keeps its schema, described as Claude Code's `Poll` where the behaviour matches.
- **Description:** Claude Code's template paragraphs, then `## Declarations`: the globals in Claude Code's blocking form (how Razor's call behaves: it returns when the script ends or yields), then one `interface Tools` with Razor's own tools whole. Claude Code cuts its tool lines at 120 characters; Razor's carry procedure, so they are not cut. External tool declarations are not in that interface; a line names them or their servers and points to `searchTools`. Sentences about features Razor lacks are dropped; where Razor differs (yield, the output cut) the text says what Razor does.
- **Globals** (`claude.js`, run once per runtime, built only on `tools.*`, `setTimeout` and two host functions):
  - `` $`cmd` `` and `$(cmd, ms)`: string values single-quoted as one argument, arrays one per item, `{raw}` spliced. The command starts on the next microtask, so chained `.nothrow() .throws() .quiet() .timeout() .cwd() .env() .text() .lines() .json()` apply. It runs as `tools.bash`, so it is recorded like any shell call. If already awaited, the timeout is `wait_ms`; otherwise it starts with `wait_ms: 0` and a later await waits only for the remaining time. The default is 600,000 ms and the maximum is 7,200,000. A non-zero exit throws `ShellError`, except exit 1 from a line ending in grep, rg, egrep, fgrep, find, diff, test, `[`, git diff or git grep, which resolves with a `note`. A job still running at its timeout resolves with `exitCode: null` and `running: {taskId, outputPath}`. When the shell spilled output, `file`, `bytes` and `truncated` are set and `.text()`, `.lines()`, `.json()` read the whole job file, up to 32 MiB.
  - `edit(path, old, next, {all, soft})` runs `tools.edit`; the batch form reads the file once, checks every anchor in order against the text as earlier edits leave it, and only then edits. `write(path, content)` resolves the byte count. `file(path)` reads through `$`, so every read is a recorded shell call.
  - `sleep`, `preview`, `log`, `self`, `console` (a 1,000-line ring), timers and intervals, `atob`/`btoa`, `tools.<name>`, `searchTools` and `describeTool`.
  - Not provided: `running()`, contexts (`tools.agent` starts helpers), `import`, `require`, `process`, and Codex's `text`, `exit`, `image`, `generatedImage`, `yield_control`, `ALL_TOOLS`.

### How a script runs

1. **One runtime per turn.** The turn's first `exec` starts a runtime; later ones run in it, so variables carry between calls. It ends with the turn's stop and is never kept across turns or restarts. The first result from a new runtime in a session that has cell files already starts with "This JavaScript context is new: variables and functions from earlier calls are gone."
2. **One script at a time, in call order.** A script is evaluated as an async global script, so top-level `await` works and the result is its last statement's value. When it settles or is terminated, its timers are cleared. Before the next script, the runtime waits for outstanding shell calls to return, drops other unawaited promises, and leaves any running job to finish on its own.
3. **Top-level declarations are hoisted.** In one context, a second `const out` throws a redeclaration error, yet Claude Code tells the model to keep results in `const` across calls. Before evaluation a Rust scanner (`scan.rs`) turns each depth-zero `const` or `let` that starts a statement into `var` padded to the same width, so error positions match what the model wrote; the record keeps the original. It skips strings, templates, comments and regular expressions, rewrites nothing after a point where it cannot tell a regex from a division, and if the rewrite fails to compile while the original does not, the original runs. A second top-level `class X` still throws; the description says to use `var X = class …`. Loops are not instrumented; QuickJS's interrupt stops them.
4. **The result.** A promise is awaited, as are promise values in a returned plain object's top-level keys. A string shows as itself, an error as its message then stack, `undefined` as nothing, anything else as indented JSON or `String(value)`.
5. **Output.** `log(...)` appends `<log>…</log>` lines as they happen; the end appends `<result>` or `<error>`. Each result is `<repl-output eval="<call id>">` around the new part of the spool, then, while running, a line saying `wait` with that id returns the rest. The engine's cut applies to the whole new part. Nothing is escaped.
6. **Yield.** `exec` and `wait` yield after 120 seconds, the time a plain `Bash` waits by default; `wait`'s `yield_time_ms` overrides it, and `terminate` stops the running script while the runtime goes on. The description names the two ways to sit out a long command without spending calls: start it unawaited and end the turn, or `wait` longer.
7. **Limits** (64 MiB heap, 64 timers) are per runtime, and the four-cell cap counts runtimes. Escape stops the runtime and its scripts at once.

In code mode Razor's image reader can attach PNG, JPEG or WebP images after the cell's output. It does not render PDFs.

Claude's code mode becomes the default only if it finishes no fewer tasks than plain tools with fewer tokens and less time on both `sonnet` and `opus`. Scripts that fail by calling a Claude Code tool name (`tools.Read`, `tools.Bash`, `Glob`) are counted in its evaluations; aliases are added only if that count calls for them.

## Result lines

A result is what a tool returned; a script may print all, some or none of it. Each exec or wait can list nested calls settled since the last read before the printed text. The routes report saved results as `#0`, not as ledger entry ids. Use [`query`](tools.md) to look up the entries themselves:

```text
1 #0 exec_command object ok short
2 #0 task object ok
3 #0 read text error
```

- A line is the call's ordinal in the cell (kept across yields), the result marker, the tool name (at most 52 characters), the JSON type or `text`, and `ok` or `error`. No arguments or hidden fields. Nested tools still return their original values to JavaScript.
- Flags come only from Razor's own result shapes: `running` for a job with no end, with the words to end the turn where a [second look](shell.md#data-flow) did not wait, since a script often prints only the output; `short` for a finished job, or a document tool's result, with text `output` and a spill `path`; `more` for a paged or cut `read`. Completeness is never inferred from a user's field or an ellipsis.
- If the save is never confirmed, the line shows `#? id unavailable`; the promise still settles as it would have, and nothing retries.
- The lines share the output budget and take at most half of it. Errors come before successes when space runs out, a late failure after 64 successes included; omitted lines are counted as `N more (E errors); query reads them`.
- The cell remembers only each print's byte boundaries, never its contents: at most 64 per unread range, with at most four completed unread cells retained. These details go on consumption, eviction or restart; the spool and the ledger remain. When several tracked prints would clip, half the text space keeps the ordinary view and the rest is shared among prints, showing their starts and ends.

**Why.** A call id names an intent, not a result, and guessing the next entry fails as soon as two replies cross. Reprinting raw results would expose data the script filtered. Separate lines show what settled and keep the script's choice of what to print, without another copy of the answers.
