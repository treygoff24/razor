# The network client

`network/` is the `razor-network` crate the server, terminal, phone and Mac apps share: the iroh endpoint, an HTTP/1.1 client over its streams, pairing, and a hand-written C interface (`network/include/razor_network.h`) for Swift. An HTTP request that may have run is never replayed.

## Pull calls across C

Swift pulls reads and writes on worker threads instead of taking callbacks. Backpressure is explicit; callbacks would need Swift context lifetimes, serialized callbacks and a completion rule during close. Pull calls stream uploads and expose raw bytes after a WebSocket upgrade; the caller frames the messages.

## Dependencies and building

iroh supplies the encrypted connections ([Networking on iroh](iroh.md#dependencies)); `hyper` the HTTP/1.1 parser and driver, with `http`, `bytes`, `http-body-util` and Tokio. No binding generator or binding crate.

`scripts/apple-network.sh [OUT]` builds arm64 slices for iOS, iOS Simulator, Mac Catalyst and macOS, targeting 27.0. It bundles them with the header as `RazorNetworkFFI.xcframework` in a Swift package (default `target/apple/RazorNetwork`, under `CARGO_TARGET_DIR` if set). It links a test library for each target before replacing the package, catching missing `linkerSettings`. aws-lc-rs needs Xcode's SDK, so only a Mac builds it.

- The workspace pins `libc = "=0.2.189"`: 0.2.190 dropped iOS items iroh's netwatch and netdev use. Drop the pin once an iroh release builds for iOS against a current libc.
- iroh's features are `tls-aws-lc-rs`, `portmapper` and `platform-verifier`, defaults off. Switching to `tls-ring` needs its own measurements: cold extension start, threads, peak memory and completion through a relay, on the device against the notification extension's limits of about 24 MB and 30 seconds.

## In a Swift app

An app adds the assembled directory as a local Swift package and imports `RazorNetwork`; the package links every system framework the library needs. Each process (the app and each extension) opens one `NetworkClient` with a key of its own, off the main thread, and closes it before it suspends or before another client opens with that key.

```swift
let client = try NetworkClient(key: secretKey, relays: relays)
client.networkChanged()   // after the app observes a network change
let (head, body) = try await client.send(machine, "GET", "/v1/status", idle: 30)
let (_, chunks) = try await client.open(machine, "GET", streamPath, idle: 60)
for try await line in NetworkLines(chunks) { handle(line) }
guard let code = PairingCode(pasted) else { return }   // the code `razor devices add` shows
let serverID = try await client.join(code, keys: publicKeys)
client.close()
```

The package installs no path monitor; the app reports changes with `networkChanged()`. The Swift idle watchdog runs while the caller waits for a read or write, including a queued request. On timeout it cancels the request and logs its phase, bytes received, outstanding requests, client age, time since the last response head and whether a network change was reported, in the `network` log category. `send` buffers up to 64 MiB by default; `NetworkLines` limits each line to 64 MiB.

`RazorNetworkResponse` includes `head_ms` (elapsed milliseconds from request creation until the response head arrived) and `path` (the selected connection path kind at head arrival: `unknown`, `relay` or `direct`), exposed on Swift's `NetworkResponse` as `headMs` and `path`.

## Why the constants are what they are

- `Client::dial`: no 0-RTT, since a failed fresh handshake must prove no request bytes were sent. The 20 MiB connection window covers 64 unread 256 KiB streams plus QUIC's one-eighth update margin; without the C interface's limit of 64 requests at once, server forwarding stalls past about 72 unread streams. The idle send window makes blocked writes wait on the peer's acknowledgement.
- `AT_ONCE` and `ORDINARY` (C interface): at most 64 active requests, with at most 48 ordinary ones, so ordinary reads cannot fill all the places. Extra requests wait. Only `GET` can be ordinary. In Swift, `send` makes a `GET` ordinary; `open` and `request` default to live.
- `ONLINE_WINDOW`: for 10 seconds after `Client::new` (unless the C client opened with no relays), `dial` races an immediate try against one when `endpoint.online()` is ready, within the same cutoff. Waiting for `online()` alone added about 3.2 seconds on app return; an immediate try can connect in about 10 ms directly or 0.35 s over a relay. The extra try helps a just-bound endpoint whose relay isn't ready.
- `CALL_WINDOW`: the smallest send window that carried a call's audio over a relay a quarter second away without dropping frames. Smaller starves the audio; larger lets a stall bank seconds of audio ahead of the call's controls.
- `transport`: two-second path keepalives, a six-second path idle limit, and `.datagram_receive_buffer_size(None)` (Razor reads no datagrams, and noq's default reserves 1.25 MB per connection), so a silent direct path hands traffic to the relay in about six seconds rather than iroh's fifteen. The server and every client start from it.
- `open`: sets `.min_relay_protocol_version(RelayProtocolVersion::V3)` so an endpoint never signs the old relay handshake that a relay it dials can replay (GHSA-6c8f-xpqm-ff3v). Every relay it uses must be `iroh-relay` 1.6.0 or later and know its own address.
- `allowed_relay`: relay addresses must use `https`, or `http` on loopback (`127.0.0.0/8` or `::1`, not `localhost`), checked in config, pairing and the C interface (`razor_network_open` and `razor_network_request`).
- In production, only the server's admission hook sends close codes 2 (refused) and 3 (busy), before any stream is served. On an honest server, those codes prove no handler read the request, not that no byte left the device.
- `Cargo.toml` and `crates/protocol/Cargo.toml` require `iroh` and `iroh-base` `1.7.0` or later.
- `Stream` resets on drop; otherwise QUIC finishes the send side as if the cancelled request completed.
- `WriteError::Stopped`: a peer that stops reading the body may already have sent its response, so the rest of the body is discarded and hyper still reads it.
- `CLOSE_TIMEOUT`: two seconds for iroh to notify peers, without blocking the next client on a silent peer.
- The C `open` binds the endpoint on a worker thread of its own: binding on the caller's thread added about 0.6 MiB to one request's peak memory.
- `Upload`: hyper stops at Content-Length, so a short upload waits rather than reporting premature EOF.
- `ca_tls_config` uses compiled-in roots on Android: its own certificate checks need the app's Java set up, and its apps trust no user-installed authority by default, so nothing is lost.
- `Package.swift` `linkerSettings`: what `rustc --print native-static-libs` lists, less what every Apple program already links. It links Network on all supported platforms, even where the Rust code doesn't need it.
