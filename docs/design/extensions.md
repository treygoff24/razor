# Extension surface

Plugins change or refuse work at three before-events. A plugin is a program that gets JSON on stdin, or a JavaScript file run in the QuickJS engine code mode already ships. Both are listed under `[[plugins]]` ([Configuration](../configuration.md#plugins)). On a settings refresh Razor reloads changed definitions and changed JavaScript files. `razor plugins` loads them locally, without a server, and prints what each registered. It warns on a plugin that registers after-handlers: Razor does not call them. The code is `crates/engine/src/extensions/`.

## Why three handoffs

Before-events sit at the three points where pending work passes into Razor: a prompt, an input, a call. Mutating each request the way Pi does would need seams inside the SDK's own request rendering, which Razor does not own, and would let requests drift from what was saved. Mutating every save would change results after the action already ran. So changes happen at three handoffs. With no plugin interested in an event, `Plugins::before` returns after one atomic read of the event mask, before serializing a payload or reading the plugin list.

## Events

A program's `before` and `after` lists default to empty; a JavaScript file registers its own. `rebuild` and after-event registrations are accepted but not dispatched. A before payload holds `before`, `session`, `cwd` and the event's fields. Required handlers run in configuration order, and each sees its predecessor's change. Private chats skip before hooks. A returned field keeps its JSON type; an omitted field is unchanged. Nothing reaches the pending work until every required handler succeeds.

| Event | When | What may change, and where it goes | On refusal |
| --- | --- | --- | --- |
| `input` | as an input is admitted, before the size check and save | `text`, to the ledger and every delivery path; `context`, optional context for this turn's model delivery | unless advisory, the sender gets the sentence and the stream a plugin line; no entry, no state change |
| `prompt` | as a conversation opens, after the resident persona | `prompt`, to the model only | opening fails and pending inputs end with its error |
| `call` | before the call is saved | `input` (the saved shape: decoded arguments, or verbatim custom or malformed source), to the ledger and the action, through both model paths and nested code-mode calls | the original call is saved and answered with an error result; the action never runs |

Input hooks also receive `from`. For turn inputs, `context` starts with the client-supplied value, automatic [screen context](screen.md) when available for a person's message or voice hand-off, or null. Only a required handler can edit `text` or replace or clear context. If a required edit to `text` leaves too few bytes for context, Razor admits the text alone and reports the omission on the stream and in the server log.

A plugin with `fail_open = true` runs its input hook after the required input handlers, in configuration order among the advisory handlers. Missing, null, non-string and blank context replies leave context unchanged. A nonblank reply becomes the context if the prior context was absent or blank, or if the reply contains the entire prior context with the start of the reply or a line feed before it and the end of the reply or a line feed after it. Otherwise Razor adds two line feeds and the reply to the prior context. Razor skips and reports a result that would take the input over its byte limit, leaving the prior context and earlier hints intact. When no bytes remain for context, Razor does not run the advisory handlers. A failure leaves the input and earlier edits alone. Broadcasts have no context field and skip advisory handlers. `fail_open` does not change any other event or a plugin tool.

Verified Folio inputs bypass before-input handlers and slash commands.

The `call` payload includes the [server's call metadata](mcp.md#razors-keys-in-_meta) at the top level, including `razor/input_origins`. `call` is the model path's id. The hook's `razor/call_id` is the next entry number before the call is saved; use `call` to match the hook to the recorded call. A hook can change `input`, not metadata. Both program and JavaScript hooks come from the machine or its pack, never a project.

The first plugin in config order owns a name shared by several plugins. A session's built-ins take precedence. If a valid script and a plugin share a tool name, neither can run: the server log names the conflict and removing or renaming one restores the other on reload.

Dispatch resolves the plugin by name in the session's tools and runs the current instance at that plugin's path. Plugin tools are never read-only.

## Programs

Before a prompt, input or call, the server passes the folder and its `no_project` flag together. For a new chat or helper the first input hook gets both from the pending start, before the first line is saved. Later hooks get both from the summary without reading that line again.

A program runs in the session's folder (Razor's home if that folder is gone), with the server's environment, saved keys it can export, vault variables and its own process group; the payload's `cwd` stays the session's. Exit 0 allows, and stdout is empty or a JSON object with the changed field. Any other exit refuses with trimmed stderr, or the exit status when stderr is empty. Stdout is capped at 4 MiB and stderr at 4 KiB; reaching a cap closes that pipe. A timed-out run's whole process group is killed, not only its leader. This is Razor's own contract, not Claude Code's hook field names or exit 2.

## JavaScript

No imports, timers, files or network. Registration works only while the module loads:

```js
razor.before(event, handler)                       // prompt | input | call
razor.after(kind, handler)                         // registers, but is not dispatched
razor.tool({ name, description, input }, handler)  // input schema root: object
razor.command(name, description, handler)          // /name rest -> input text, person inputs only
razor.prompt(text)                                 // append a section to the prompt at open
```

A handler returns the payload, changed or not, or nothing; a throw refuses with its message. Tool handlers return JSON. Promises run to completion; one left with nothing to settle it refuses. Each plugin has one thread, a 64 MiB heap, a 1 MiB stack and a source file of at most 1 MiB. A file is reread when its mtime or length changes.

The JavaScript interrupt handler checks whether a waiting caller has dropped its reply channel, so stopping a tool job interrupts running plugin code as well as skipping queued work.

## Limits and timing

- At most 32 plugins. A failed edit keeps the last good version; a removed plugin drops out.
- One ten-second deadline covers a before-event's required chain, queueing included; the advisory input chain then gets its own 100 milliseconds, also including queueing. Tools have ten seconds, and loading has ten seconds covering the file read, thread start and evaluation. An expired job is refused before a program starts or JavaScript runs.
- Each JavaScript queue holds 256 jobs. Before-events and tools wait for room within their deadline. JavaScript runs one invocation at a time per plugin; program hooks run in their callers, so different sessions' hooks can run at once.

## Known costs

- An input change replaces the person's words in the ledger, a page's verbatim asks included, and nothing marks it as a plugin's edit.
- Plugin notices are not recorded. Advisory failures other than size-limit skips are silent.
- A program running as an input hook can stall until its deadline if it waits on another input to that same session.
- Claude Code's own hooks follow the bridge's setting sources, not this surface.
