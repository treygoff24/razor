# Live Browser

On a personal server, one directly enrolled device can watch a top-level chat's local `agent-browser`. The person can take over at rest, hand control back, or leave the chat paused. The server never makes a browser port remotely reachable. The native app viewer is checked in its own repository, not by the server flows.

## Discovery and access

`engine::config::browser::prepare` uses the absolute UTF-8 home path without trailing slashes or symlink resolution. A home of at most 57 bytes uses `<home>/browser` for sockets: the directory plus `/<32-byte session id>.sock` must fit the pinned `agent-browser`'s 103-byte Unix socket path limit. Razor clears inherited setgid only on directories it just created. The limit for Razor's separate `<home>/server.sock` still applies (at most 91 home bytes on macOS, 95 on Linux).

For longer homes, Razor first tries a short private `XDG_RUNTIME_DIR`, then the private system temp directory (`TMPDIR` on Unix), and finally `/tmp`. Private roots must be real, owned `0700` directories. Razor draws a fresh `rz-` name, creates it exclusively with mode `0700`, retries collisions, and verifies the resulting directory before use. It holds a best-effort shared lock on the fallback directory while running so `systemd-tmpfiles` can skip it.

Razor atomically writes `<home>/browser.dir` as an owned `0600` file with the path and a BLAKE3 tag over the server id, normalized absolute home, and fallback path. The tag checks consistency, not authenticity against processes running as the same uid. A valid pointer to a still-private directory is reused across restarts, including a restart with a trailing slash on the home. A missing pointer or one confirmed stale gets a fresh fallback; a stale replacement is logged and Razor leaves the old target alone. A directory at `browser.dir` or an indeterminate I/O error stops startup without replacing existing state. Short homes never use `browser.dir`.

The fallback is temporary storage. Besides the socket it can hold per-session `.settings` (allowed domains, action policy, and confirm actions), `.target`, and `.attach` files. A reboot, logout, temp cleanup, or pointer rotation can lose them and hide already-open browsers. Pass containment flags on every command with a long home rather than relying on saved settings, or use a home of at most 57 bytes. If `agent-browser` recreates a missing socket directory using a shell umask that makes it non-private, Live Browser stays off until the directory is private again. Restarting can replace a stale fallback, but does not replace either of the directories inside the home.

Managed shell tools and the Antigravity launcher export `AGENT_BROWSER_SESSION` as the local session id, `AGENT_BROWSER_SOCKET_DIR` as the chosen directory, and an empty `AGENT_BROWSER_NAMESPACE` so the daemon uses the default state location rather than adding `namespaces/<ns>/run`. A non-empty namespace inherited by the server is ignored and logged. A differently named browser is not discovered.

Razor creates `<home>/browser` and `<home>/browser/flows` even when sockets use a fallback. Startup requires both to be real directories owned by the server's effective uid with exact mode `0700`. Correct the mode of an owned directory with `chmod 00700`, or move an unsuitable entry aside to let Razor recreate it.

The same launch paths export `AGENT_BROWSER_FLOWS_DIR` as `<home>/browser/flows`. Agent-browser reads it when its daemon starts; a running daemon keeps its launch-time directory until it closes. This keeps saved flows separate across Razor homes under one OS user; it is not a credential or network boundary.

`allowed` in `crates/server/src/api/browser.rs` runs for both endpoints. The caller must satisfy `here` and `caller.direct()`, not use a program key or carry an `Origin` header, and the server must have no configured people. The session must be local, not a helper and not `channel_bound()`. An unknown or addressed session is not found. A normal chat created with a request id is not channel-bound.

`discover` asks the same-uid Unix socket `<dir>/<id>.sock` for `stream_status` and `tab_list`, under a two-second deadline. On every fresh lookup, `browser::socket` also verifies the directory is still an owned, real `0700` directory. It logs once when that check starts failing and accepts fresh lookups again when the directory is private. It does not continuously check an already-connected viewer. Only a connected, enabled daemon with a valid port (at least 1024) is active. It does not read a `.stream` file. `upstream` connects to `ws://127.0.0.1:<port>/?pacing=ack&maxFps=<N>` without an `Origin` header. A process already running as the server's uid is outside this boundary.

- `GET /v1/sessions/{id}/browser` fetches `active`, `origin`, `engine`, `tabs` (count), `control`, `paused`, and `busy` on demand. Details do not enter the agent row or paired status relays.
- `GET /v1/sessions/{id}/browser/live?maxFps=10` uses Razor's authenticated WebSocket path, including over iroh. `maxFps` defaults to 10 and is clamped to 1–30. It opens in Watch unless rejoining the same enrolled device's live grace slot. `BrowserHub` allows one viewer per session and up to sixteen rooms. Additional viewers get `viewer_limit`.

## Pause belongs to the session

The code is `crates/server/src/controller/live_browser.rs`. `watch_browser` subscribes to `BrowserState`, which moves with every save in the session. `pause_for_browser` refuses while work is in flight or another viewer's grant is live, then saves `BrowserPaused`. The room owns the live grant; the session's side keeps a weak reference, not a second lease. Taking over does not issue a `Stop` or clear one.

While the fold's `paused` is set, the [core](core.md) begins no turn, wakes for nothing and asks for no page: what arrives waits as unread, across a restart too. Folio actions that start a program are refused. An independent `Stop` remains in effect.

- **Hand back:** `resume_from_browser` checks the current grant and saves Razor's fixed hand-back sentence as an input, then `BrowserResumed`, which lets the session wake with it and whatever else waited. An independent `Stop` still holds the turn.
- **Leave paused:** `Room::input` checks `grantId`, drops the live grant, and returns to Watch without clearing `browser_paused` or waking held inputs.
- **Resume in chat:** `resumes_browser` requires a new person-addressed input after the live grant is gone, excluding folio, channel and live-call inputs. That `Input` is saved, then `BrowserResumed`.
- **Disconnect:** With a live grant, `Room::run` holds it for up to 60 seconds. The same enrollment can rejoin with the matching `grantId`; opening without it retires the grant and watches read-only. A wrong `grantId` cannot rejoin the slot. Daemon exit, grace expiry, revocation and server restart release the grant, not the pause. `room` watches device `Gone` for both the connected viewer and grace period. The socket pings after ten seconds and closes on fifteen seconds without viewer activity.

A refusal or a failed save starts no turn. Once a line is saved it stands, whether or not the viewer is still there to hear of it.

## Viewer wire

Server text messages are `status`, `tabs`, `url`, and `error`. `status` carries `control` (`agent`, `pending`, `person`, `handing_back`), `youControl`, `grantId`, `paused`, `busy`, `interrupted`, `heldMessages`, `engine`, and `viewport`. It does not carry a grace countdown. `tabs` lists at most 32 `{tabId,host,active}` rows. `url` reports only scheme and host. Titles, full URLs, and browser input are not written to the record; the rendered page itself can show private content.

A binary frame is a big-endian `u32` sequence, `u16` width and `u16` height, then up to 2 MiB of JPEG. `upstream` acknowledges daemon frames at the configured rate (1–30 fps), including frames too large to forward. It overwrites one latest-frame slot. The viewer separately acknowledges its outstanding frame with `ack {seq}`; a slow viewer cannot hold up daemon acknowledgements.

Viewer messages fit 64 KiB. The viewer can send `config {maxFps}`, `takeover`, `handback {grantId}` and `leave_paused {grantId}`. Only a controlling viewer can send `mouse`, `keyboard`, `insert_text`, `reload`, or `tab_switch {tabId}`. `Room::watch` coalesces mouse moves and wheels; `Room::input` forwards tab switches and reloads on the Unix socket. A refused switch or reload does not take away control and is not reported to the viewer.

An `error` carries a `code` and `message`. Only `viewer_limit` (no viewer slot) and `browser_closed` (the daemon is gone) end the view as wire errors. The other errors are followed by authoritative `status`:

- `read_only`: the command is not available under the current control state or grant.
- `busy`: only a takeover refused by `browser_state().busy` after ruling out a closed session or another grant.
- `failed`: any other takeover or hand-back failure, with a single-line controller message. A repeat takeover leaves the existing grant alone. If a hand-back with the current grant fails to resume the chat, the viewer returns to Watch and the chat can still be paused.

The server guard is `180-live-browser` in the source checkout. It exercises the daemon socket and wire with deterministic page frames and commands. The separate acceptance smoke uses a real daemon to check discovery, status and a JPEG frame; it is not a numbered flow. No numbered flow covers the discovery and fallback above or a voice call's input arriving around a browser resume.

Not built: shared-server, channel, child or mid-turn takeover; remote clipboard read, address bar, arbitrary tab creation or closing, audio, file upload, or recording.
