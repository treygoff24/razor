# Project settings and MCP

Not built: device sign-in, remote skills and cold starts deferred to `mcp_search`.

## Settings files

- Project roots are found once; a child loads settings after its checkout exists, and a linked worktree reads its project settings at the main checkout while running in its own folder.
- Pack, person, project and private files merge; each read is at most 1 MiB. Values override one by one, named entries (such as `[mcp.<name>]`) whole. A relative reference resolves against the file that defines it.
- A `config.local.toml` that git tracks counts as the project's shared file: it may set only what `config.toml` may, and its MCP servers do not start under `provider_only`, so a private server is not added or turned on there while that is on. A held-back shared server's row in `razor mcp list` points to `razor mcp add <name> --scope private --config '<JSON>'`. Razor asks `git ls-files` when it reads the file and again once the main checkout's index has changed (in a submodule, whose index lies elsewhere, once the file has). Where git cannot say, the file is private.
- Project files cannot set machine keys, plugins included. Invalid machine files refuse startup; an invalid later edit keeps that file's last good table and reports its error beside the winning sources. A file changed within 100 ms of its read is read again.
- `razor mcp add` replaces the named entry in the selected scope (`private` by default). `remove` and `enable` require an entry in the file named by the scope. `disable` also accepts an inherited entry and hides it; removing or enabling that marker inherits it again. An unknown name for these three operations changes no file. Writes keep comments (`toml_edit`); the pack is never written. Imports preview and exclude credentials; `/mcp import` can apply the preview. The CLI uses `RAZOR_SESSION` to select the session and put sign-in questions there.

## Servers in a session

- Opening a session's tools or preparing a new attempt or page loads settings and launches missing enabled servers. A changed definition replaces its old server; an unchanged one stays. The request can wait for a connecting server until five seconds after that server's launch. A new input does not reset that deadline; a replaced server has its own window. An elicitation ends the wait early, since only the session can ask it, so a server still connecting then may miss the first request. What a failed server waits for is [below](#a-connection-that-fails). `211-input-ack` covers a held server's release.
- A quiet session parks its servers and drops its conversation (over the idle cap, or after `sessions.park_minutes`: 10 minutes by default, 0 disables the timer), so it keeps neither idle processes nor a conversation in memory. Active turns, calls, waits and jobs prevent parking. Parking kills each stdio server's process group. Opening the tools again connects anew.
- Each server's task connects, lists and starts over; a replaced task's publications are rejected. The allow list (`tools`) filters the catalog before it is offered; a failed listing fails the server.
- Limits: 256 directly offered actions per session and 100 list pages per server, with no cursor after the hundredth. A server's listing may reach 16 MiB, counted as the compact JSON of each page's tools before any filter; the catalogs share 16 MiB per session, charged for full name, plain description and compact schema. Each count streams into a counter, so neither copies a page; neither bounds what the transport reads. Large text spills to a file and images are saved.
- Availability changes are sent with the next request, not as a wake. Found tools survive a reconnect or a new page while the session's tools stay open.
- Stdio commands do not inherit web keys unless explicitly configured. For HTTP, a header can read an environment variable or a key saved in `keys.toml` at connection time. Settings store the reference, not its value:

```toml
[mcp.exa]
url = "https://mcp.exa.ai/mcp"
[mcp.exa.headers]
x-api-key = { env = "EXA_API_KEY" }
```

## A connection that fails

- A server that cannot be reached or that drops shows as `failed`. Three seconds later Razor tries once more by itself, and it shows as `failed` until that try has worked, so the agent reads one word of its coming back and none of the try. If that fails too, or the new connection drops within a minute of the attempt starting, no further automatic retry runs on that task. So a server that keeps crashing is not started over and over. A reconnect by a person resets the allowance, as does a disconnect without a listing or startup error at least a minute after the attempt began. A server that wants a sign-in is not tried again.
- An HTTP server answers 404 to a call on a session it no longer knows, as after its own restart. The call did not run, and the agent is told so. Razor drops the connection, and the same later try makes a new one. rmcp could make the session again and send the call once more by itself; that stays off (`reinit_on_expired_session`), because Razor never repeats a tool call.
- An HTTP server that is down for a moment and still knows the session fails only the calls made meanwhile.
- The agent is told that a call did not run only where that is known: the server answered 404 for the session, or no connection to it could be made. When the connection breaks after the call was sent, or the answer cannot be read, the tool may have acted, so the agent is told that Razor cannot tell and to check before it calls again. The same holds for every later round of a call that asked a question first.

`248-tool-server-news` covers the later try, its limit, a forgotten session, and a local and a web server that act and never answer.

## Search

A server whose offered tools measure over 8 KiB is searched rather than declared; `search = true|false` overrides. `mcp_search` ranks case-folded matches by exact name, name words, description words, then names, and returns up to five names with one-line descriptions; their declarations join before the next request. It also finds [Razor's on-demand tools](tools.md#razors-own-tools). On Antigravity every server is searched, results include the schema, and `call_mcp_tool` reaches any connected tool by exact server and tool name, and Razor's own with the server `razor`. Antigravity calls take `ServerName`, `ToolName` and an `Arguments` object; search results give `ServerName`, `ToolName`, `description` and `parameters`. The wording lives in `profiles/data/{mcp,tools}.json`.

## Protocol and results

- rmcp negotiates the `2026-07-28` revision or falls back to the older initialize handshake. Legacy list-change notices are honoured; modern subscriptions are not used. A tool can have up to ten request rounds. Each elicitation becomes a question; a form answer must be a JSON object, and the server validates its own schema.
- Each round waits for the server at most `timeout` ms (default 600,000), set on `[mcp.<name>]`. The clock for that round does not include the person's time answering a question. Changing `timeout` replaces the connection. At the limit Razor returns an unknown-outcome error and does not retry.
- The session's job threshold releases the caller, not the request. This includes Antigravity's `call_mcp_tool`, resolved to the named MCP action before execution. A server timeout ends a tool job with exit 1. Dropping a pending request, including on timeout or a job stop, sends a best-effort `notifications/cancelled` for its request id on the same peer. A server may already have acted.
- `tools/mcp/round.rs` converts results for every model path. Non-image blocks become text in the server's order; resource links use the title or name, embedded text stays text, binary resources keep their address and MIME type, and audio bytes are not carried. The result has `output`, `path`, `images`, `structured` and `is_error`, plus `output_hint` if text spilled. The Claude bridge passes the whole value as text so the CLI cannot substitute structured data for it.

## Razor's keys in `_meta`

Every `tools/call`, and each of its input rounds, carries `razor/home` (the Razor home, absolute) and `razor/session` (the calling session's id), so a server can post later events, such as a `wait` with `notify`, into that session. Each round sends its own copy because 2026-07-28 requests are self-contained. Nothing else carries Razor's keys: `server/discover`/`initialize` are written by rmcp's lifecycle, a listing has no session reader, and notifications and answers are not requests. rmcp's own keys (`io.modelcontextprotocol/*`, `progressToken`) share no name with Razor's.

The runner takes one metadata snapshot when it starts the call and keeps it for every input round. These fields are independent of the tool arguments:

- `razor/epoch`: the first entry id of the inputs the turn has read or sent, or the call's entry id if there are none.
- `razor/rebuild_epoch`: the entry id of the last [rebuild](core.md#pages), or zero before any rebuild.
- `razor/call_id`: the entry id of the saved call, not the provider's id.
- `razor/session_kind`: `helper` for children, `fresh` for one-shot resident jobs, otherwise `home`.
- `razor/input_origins`: for a [trusted server](../configuration.md#mcp-servers) only, the non-trigger inputs the turn has read or sent, in delivery order. Each gives `entry`, `from` (the origin kind) and `direct` (the admitted direct-device flag). A person's messages and undelegated answers can include their saved `text`, not added context. Private chats, generated inputs and Folio actions give no text. Whole texts share 1 MiB, newest first. A local input marked `person` is not proof of a direct enrolled device.

Trust belongs to a server definition, not its name. The peer and its trust setting travel together from catalog to dispatch. Replacing a machine definition in a project replaces it whole, and each peer carries the trust flag of its own definition.

The runner resolves the name against the live catalog on dispatch. If the server is replaced before the first request is queued, the call can look it up again. Once a first round is queued, its reply and any continuation stay on the same peer. Razor does not replay the round on a fresh connection.

The prefix is `razor/`: one label meets the specification's MUST, leaving only the reverse-DNS SHOULD unmet. Razor is white-label and owns no domain to reverse, and a deployer's domain does not belong on the wire.

**MCP Apps.** A listed tool whose `_meta.ui.visibility` is a list without `"model"` is dropped from the catalog after the listing count and before the allow list, the search choice and the offered-tools measure, so it is in no list, code-mode `tools` object or search result, and a call by its name is refused as unknown. Absent visibility means `["model", "app"]`. The deprecated flat `_meta["ui/resourceUri"]` is not read. Razor keeps no `_meta.ui` fields yet: nothing would read them until a client shows the view, and app-only tools have no call path.

## A sign-in finished at the callback

Authenticated `POST /v1/mcp` takes `cwd`, optional `session` and the operation tagged by `op`, under the settings-write permission. The fixed `GET /v1/mcp/callback` is authorized by its state and returns `{"signed_in":true}` on success. The callback uses `server.https_url` or `http://localhost` if unset; pasting the landed address completes either. A configured client precedes reuse of a registration or dynamic registration. A client secret needs its client id and expected issuer. Razor checks S256, issuer, redirect and state. Only one attempt can be pending per server name. Credentials live in `<home>/mcp-auth.json` (0600 and a 64 MiB read limit), keyed by name and full URL; refresh saves under sign-out's lock.

A sign-in started in a session records a question showing its address, tied to the attempt before the address leaves Razor, so no callback can arrive first. Both ways of finishing answer that question through the session's answer path:

- A **pasted address** completes the sign-in before anything is recorded, so the code never enters the record.
- The **callback** (and `razor mcp complete`) looks up the question by the address's state and answers it with the address. The answer is recorded as `MCP sign-in completed.` and starts no agent turn. With no session (for example, `razor mcp sign-in` outside a chat) it completes directly.

Completion refuses an answer to a different question and leaves the attempt pending for its own. A callback whose asking session was deleted fails at the answer; the person signs in again.

**A question whose attempt is gone.** Attempts live in memory: a newer sign-in for the server, a sign-out, a completion that consumed the attempt or a restart ends one, and its question can then never be answered. `Auth::offered` counts a sign-in question for the row and its needs-you state only while a pending attempt's state is in its address. An ended attempt leaves no line in the chat, so sign-in operations also refresh rows showing those questions. The record keeps the question; answering it is refused as no longer pending.

## Dependencies

rmcp's `auth` and `transport-streamable-http-client-reqwest` features supply the protocol and OAuth, with one HTTP client type (an `AuthClient` with an empty manager before sign-in). `async-trait` implements rmcp's credential store. `oauth2`, default features off and pinned to the version rmcp locks, reads `expires_in`, because rmcp does not re-export the `TokenResponse` trait.
