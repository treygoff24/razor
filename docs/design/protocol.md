# Protocol and types

`crates/protocol/` is the vocabulary every module shares: ids, the record's entries, inputs, states, job events, agent rows and the lines the API streams. Besides the serialized types, it makes and parses ids, reads the clock, tracks tool bindings, and validates and renders [app screen reports](screen.md). It depends on no other crate of Razor's. For key and relay types it uses `iroh-base`, and for URLs `url`, rather than `iroh` and `reqwest`, so it does not wait for those to compile. Each fixed error sentence sits on its variant through `derive_more`, not in a second list. `rooms.toml` holds the words of broadcast and room lines, so each is in one file.

`protocol::sha256` owns the lowercase hexadecimal form of a SHA-256 digest: 64 ASCII characters, two per byte. It validates the text form without changing what each caller hashes or how it rejects a bad field.

The record and its readers share an entry schema. [What each reader sees](#what-each-reader-sees) can differ.

## Ids

A [canvas](canvas.md) room is either a local session ID or a channel ID. The scene and its spatial inputs use the same integer rectangle and actor types. Scene sequence, room log line and session entry are distinct cursors.

- **Session id**: a resident home uses its name. A generated id is `YYYYMMDD-HHMMSS-xxxx`, the UTC start time to the second plus four random hex digits. It sorts by start time as text and holds only digits, `a`-`f` and `-`, so it is safe as a directory name and in a URL path. Two sessions started in the same second collide once in 65,536; record creation refuses the second and the caller draws again. On another server it is written `<id>@<server>`.
- **Entry id**: an entry's position in its session's record, from 1, dense and never reused. It is the API's cursor and the ledger's `line`.
- **Call id**: the tool call's id as the model gave it (`toolu_…`, `call_…`).
- **Job id**: a job's number in its session, shown to the model as `job-N`. The counter goes on from the highest number in the session's lines.

## Entries

An entry is `{id, at, kind, …}` with its body flattened in and tagged by `kind`. What a lab needs to continue its own conversation is not in it: the ledger keeps that apart, as [`lab_memory`](core.md#what-a-route-can-do). Rules the variants carry:

- `start` is the first entry of every session, and only there.
- A `call` is saved before its action starts. On the Claude path the SDK's `PreToolUse` hook holds every call, Claude Code's own tools included, until it is ([the Claude path](claude.md)).
- Every `call` gets exactly one `result`, after it. An `unknown` outcome means Razor stopped first or the model path never reported one; the call is never run again.
- `thinking` is never empty. Reasoning a lab gives only encrypted is in `lab_memory` alone.
- A side reply is a `text` entry with `side_reply: {input, model, usage?}`. It names the earlier input it answers and the model that answered it. Absent usage is unknown. It does not advance the main reply. Its reported usage counts toward the turn's receipts.
- `turn_end.inputs` are the `input` entries no earlier main turn took, up to the latest the model took. A side reply does not take its input.
- A `rebuild` says that the session went on from a [page](core.md#pages) in a new conversation. Its `note` is what the agent wrote for itself.
- `rebuild_staged` says that such a page is ready, which can be days before it is used. `rebuild_dispatched` says that the session starts afresh from it now; `candidate` is the `rebuild_staged` line. A `rebuild` follows, or another `rebuild_staged` when the turn ends first and the page is kept, or `rebuild_superseded` when the page is gone. The apps show a still row for the first and play the handover for the second.
- A `step` is something the model's own harness ran outside Razor's tools (Antigravity's `read_file`), recorded when it ends and never guarded or replayed.

```json
{"id":4,"at":1761603303123,"kind":"call","call":"toolu_01Hx","name":"Bash","input":{"command":"ls"}}
{"id":5,"at":1761603303180,"kind":"result","call":"toolu_01Hx","outcome":"success","output":"a\nb\n"}
{"id":7,"at":1761603305002,"kind":"turn_end","inputs":[2,6],"end":"done","usage":{"input":1200,"output":80,"cache_read":9000,"cache_write":0}}
{"kind":"delta","text":"Two files","start":true}
```

## Data flow

1. A client's input reaches the API, which asks the [core](core.md) to save it; the save gives it a number and a time.
2. A route reports what the model did, and the session's task saves each thing as a line before it acts on it.
3. The shell reports job events, saved as `job` lines.
4. Saved entries are published to attached clients alongside live lines (text and thought deltas, working state, pending inputs, job tails). Live lines are never stored.
5. An attaching client gets `attached` first, then entries after its cursor. A client that falls behind reattaches from its cursor. Entry ids keep their meaning; live lines cannot be replayed. A main-turn `text` supersedes a reply delta; a side reply does not ([response retention](responses.md#data-flow)).

## What each reader sees

Using the record's entry kinds on the stream avoids a second schema to version. The cost is that the entry format is public API under `/v1`. Match entries by session and id, not by comparing serialized lines.

- [Events and entry pages](../scripting.md#session-routes) hide withdrawn words. A page can also show a newer revision on the original visual.
- `GET …/recall/{entry}` omits transcript hashes. Withdrawn inputs return null. A thinking entry or voice caption is unreadable, with the nearest readable entries before and after.
- [`--print=stream`](../scripting.md#json-and-streamed-output) follows the submitted input, not the whole session.

## Context breakdown

`GET /v1/sessions/{id}/context` returns estimated token counts by category as `{name, tokens}`, or none with a `note` saying why. It works for a paired session, times out after five seconds, and does not change the window set by `POST` on the same route. The terminal asks only on `/gauge breakdown` and ignores replies for another focus or an older request.

## Account windows on a row

`AgentView.usage` holds at most 32 account windows for the row's native conversation's sign-in, replaced as one snapshot each time the model path reports them. Absent utilization is unknown, never a measured zero. `Models.windows` carries each model's known context window so a client can draw an empty session's gauge without guessing.

## Glossary

- **native conversation**: a model path's own conversation inside a session (on the Claude path, the SDK's). A [page](core.md#pages) starts a new one.
- **cursor**: the id of the last entry a client has read. Attaching after it replays the rest.
