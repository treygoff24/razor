# Networking on iroh

Razor connects its machines (paired servers, the remote terminal, the phone and Mac apps) over [iroh](https://iroh.computer): a device is dialed by its public key, every connection is encrypted end to end between the two devices' keys, and traffic goes directly through home routers when it can and through a relay that cannot read it when it cannot. Nothing speaks plain HTTP on the network, and no VPN is needed anywhere.

## Why

- **A phone VPN gives one failed dial a way to stop every connection.** An app with its own connections doesn't share that failure.
- **Company laptops forbid VPNs and demand encryption.** Razor must encrypt everything itself, and must be able to run with no traffic between machines at all, or only to places a company approves.
- **Pairing needs no other software.** A code shown on one device and scanned or pasted on the other: no account, address or port.

## How iroh works, briefly

Each device keeps a connection to a home relay, which is how others reach it from behind a router. A dial can start through that relay while the devices exchange addresses and try a direct path. The relay cannot read the bytes, but sees which keys connect, from where, when and how much.

A relay connection is HTTPS on port 443 upgraded to a WebSocket, so it passes firewalls that block UDP. A filter that blocks WebSocket upgrades stops it until the relay's host is allowed. iroh's public relays are rate-limited, carry no uptime promise and support only the latest stable iroh, so using them obliges Razor to stay current.

Sources: [relays](https://docs.iroh.computer/concepts/relays), [public relays](https://docs.iroh.computer/iroh-services/relays/public), [rate limiting](https://docs.iroh.computer/relays/rate-limiting), [configuring networks](https://docs.iroh.computer/configuring-networks).

## Identity and admission

- Each Razor home makes `node.key` once, mode 0600. Its public key is the server's network identity; `server.id` is its id elsewhere.
- **A home keeps its UDP port,** picked by its public key between 20,000 and 31,999, or any free one when another program has it. After a restart a peer that remembers a direct address can use it before the server finds its home relay.
- **One process owns a key.** A second endpoint with the same key takes over the first's relay connection, so a home's key is used only by that home's server.
- **The remote terminal is a setting on a paired server.** A laptop runs its own server, and `[remote] server` names the paired server that new sessions, `--continue`, `--resume` and `--print` go to, with optional `[remote] folder` (otherwise the launch directory's path), over the forwarding and remote-start routes paired servers already have. There is no second client path: an operation the remote terminal needs is added to forwarding.
- **The phone has one enrollment and several keys.** The app and each extension (notification service, notification content, widget, share) can run at once, so each has its own key, made together at pairing and kept in the shared Keychain group with `AfterFirstUnlockThisDeviceOnly`. The server records them under one device entry, so `razor devices remove phone` revokes them all. The Mac app does the same.
- **Admission.** The endpoint checks the connection's key and protocol after the handshake, before any request is served. An unknown key never reaches the `razor/1` API router. The accept loop allows 512 handshakes at once, each with a 10-second deadline, and at most 512 established incoming connections. Pairing, push and mail (`razor-pair/1`, `razor-push/1`, `razor-mail/1`) each have a separate router, body limit and deadline. [`razor-vault/1`](vault.md#the-two-requests) has its own streaming router. None gets the ordinary API router.
- Each request served over iroh carries the device found from its connection key; the bearer key is checked only on the local Unix socket.
- **Revocation** closes every open connection of the removed device's keys, including one accepted while the removal was being saved.

Razor owns the enrollment list, admission and pairing; iroh owns the cryptography.

## What travels on the connection

Razor's API stays HTTP: each request is one HTTP/1.1 exchange on its own QUIC stream of the one connection between two devices; an event stream or WebSocket upgrade keeps its stream. Opening a stream on an open connection costs no round trip. Keep-alive is off (one request per stream), and cancelling a request cancels its stream. The server runs hyper's HTTP/1.1 server over each stream with the same axum router the Unix socket serves; peer clients use hyper over a stream, not reqwest. HTTP/2 inside one stream would put every request back in one ordered byte stream; HTTP/3 brings a second HTTP stack. Streams still share congestion and flow control, and a relayed connection the relay's rate limit, so a large upload can slow an event stream.

- **Nothing that may have run is replayed.** If the client fails before writing request bytes, it knows the request wasn't sent. Once it writes, a failure is uncertain, except for [admission refusals](network.md#why-the-constants-are-what-they-are). See [paired transport](devices.md#transport) for child and mail deadlines. Cancelling a read leaves its shared dial running to its five-second bound for the next read. A server closes its endpoint on shutdown so peers' cached connections end at once.
- **A request already in flight when its only path dies** ends at the transport's idle limit, about thirty seconds, and may not have arrived; a caller needing less sets its own deadline, as mail does. The server's own idle limit is 120 seconds.
- **A dead path hands over in seconds.** The [path limits](network.md#why-the-constants-are-what-they-are) give up a silent direct path sooner, at a measured cost of about 1.4 keep-alive packets a second each way. Six seconds is a path idle limit, not a promised recovery time.
- **A call has a connection of its own,** uncached and API-only, with a send window of 16,000 bytes (`CALL_WINDOW`), so audio written during a stall cannot pile up ahead of the call's next control. Over a relay a quarter second away, 16,000 bytes dropped no 20 ms frames and kept about 0.2 seconds of audio ahead of a control; 15,000 dropped some; a one-megabyte window banked 1.6 seconds. A window this small starves bulk transfers, so nothing else uses it.

## Pairing

1. On the server being joined, `razor devices add laptop` prints a code as a QR symbol (black on white, so either terminal theme scans) and one line of text, and waits until a device joins or the code expires after ten minutes. A home has one outstanding code; a new `add` replaces it and ends the first with a line saying so.
2. On the joining device, `razor devices join desk` asks for the code (pasted, so it stays out of shell history and process lists), or the phone scans it. It dials the key in the code on `razor-pair/1`; iroh's handshake reaches that key or fails, so the joiner checks nothing else. It sends the secret, its keys and its relays; a server also sends its server id.
3. The joined server, under one lock, checks the secret against the outstanding code, records the authenticated connection's key first and the further keys the joiner lists (unproven, up to eight total), saves the enrollment, marks the code used and replies with its `server.id`. A wrong or expired secret is refused without spending a valid code. Only an enrollment with both keys and a server id has paired-server authority; a phone sends none.
4. The joiner records the server only when the reply arrives. If it is lost, the person pairs again with a fresh code, and the server's enrollment, being by key, is replaced: nothing is left to repair.
5. The waiting `add` prints which device joined. That and `razor devices` are the only notice, so a wrong device is removed at once. Holding a fresh code is the consent, as linking a computer to WhatsApp works: a screenshot, clipboard or scrollback holding an unused code is the credential until it expires or is used.

The text code is `razor1-` followed by unpadded base64url: a version byte (1 ordinary, 2 mail-only, 3 vault), the 32-byte public key, a 16-byte random secret, then each relay as a two-byte big-endian length and its UTF-8 URL. At most eight relay URLs of 256 bytes each fit. A relay password in the URL [travels with the code](../relay.md#razors-setting). The pairing protocol accepts unknown keys only while a code is outstanding, for one request with a 4 KiB body limit and a 10-second deadline. The four connection slots are shared, so a stranger can hold them or tell that a code is outstanding. The pairing secret never appears in a URL, log or error.

With `relays` set, each side refuses relay URLs outside its configured list at this exchange, comparing the whole URL including any password.

## Finding a paired device later

There is no lookup service: the endpoint uses iroh's Minimal preset, so it neither publishes nor looks up addresses through DNS, pkarr or local-network discovery. Razor stores only the relays exchanged at pairing and dials through them; iroh learns current direct addresses through the relay on each connection, and a dial reaches a live relay when another in the address is down. Two devices on one network still connect directly. A device that moves to a relay its pairs do not know is paired again.

## Settings

```toml
[network]
# The relays this server uses and advertises. Unset: iroh's public relays.
relays = ["https://relay.example.net"]
```

- Unset, Razor uses iroh's public relays. An empty list is refused.
- For supported addresses and relay versions, see [running your own relay](../relay.md).
- **Set, it is the list of this server's own relays and the list allowed at pairing.** An existing pair keeps the relays saved at pairing and is dialed through them until paired again. iroh picks among listed relays by measured latency, not order, so listing public relays as a backup could use them while a private relay is healthy. If a relay is down, a working direct path can still carry traffic.
- Changing `relays` or `provider_only` reopens the endpoint without a restart.
- Relay TLS uses the system's certificate authorities, except [on Android](network.md#why-the-constants-are-what-they-are).
- A proxy comes from the environment's proxy variables (`proxy_from_env`).
- **`provider_only`** (the work-machine setting) opens no endpoint at all.
- **Not built:** `relay_only` (no direct UDP paths, port mapping or probes beyond the relays), to be written only if a real company laptop shows direct-path attempts are blocked or flagged.

## The phone and Mac apps

- **One Rust library for every client,** the [network crate](network.md): the endpoint, pairing and the hyper client, bound to Swift by a hand-written C interface. iroh's Swift bindings lack what admission and the relay rules need (proxy, certificate authorities, hooks, transport controls). The terminal's client and the apps' client are one implementation. iroh and this library are the one exception to the app's rule against third-party code.
- No App Transport Security exception remains: nothing in the app speaks plain HTTP over a network. Pairing the phone is scanning a server's code.
- **The lock screen's programs.** The notification service extension has about 30 seconds and 24 MB. It opens a short-lived endpoint with its own key, fetches what the notification needs and closes. The first wake after iOS discards the extension's process opens a fresh endpoint and connection, slower than an already-open tunnel; it happens once per quiet stretch.
- **Recordings after Stop upload later.** The iOS background upload process cannot use iroh. Pieces stay on the phone until acknowledged and finish uploading the next time the app runs.
- **Networking follows the app's life:** the endpoint closes when iOS suspends the app and reopens on return; a live call or recording keeps its own background rights.
- **A sleeping Mac costs one request a timeout,** not a frozen phone, so there is no asleep list, request gate or Restart Tailscale button. The server's "going to sleep" line still shows a sleeping Mac at once.
- **Reconnecting stops.** After a machine drops, the phone retries with exponential backoff and jitter (about 1, 2, 4, 8, 16 and 30 seconds), then shows it offline and stops. It tries once more when the app comes to the front, the network changes, the person taps that machine, a push arrives from it, or another machine's status lists it answering. A machine that said it is going to sleep skips the burst and shows asleep at once.

## Measurements

On a Linux server with a local relay: idle memory rose from 9.5 to about 10.5 MiB with the endpoint open and two peers connected; idle CPU 0.05% of a core with the relay up, 0.12% the minute after it went away. The release binary grew by 16.7 MiB and Cargo.lock by 132 crates; iroh compiles its lookup code even though the Minimal preset installs none.

Through public relays, the iPhone notification extension took 0.45–0.51 s to fill on Wi-Fi and 0.83–1.23 s on cellular, with peak memory of 6.7–8.5 MB. Most of the time was the first request; a second request took 13–25 ms on Wi-Fi and 104–247 ms on cellular. Targets: warm under 0.15 s on Wi-Fi and 0.35 s on cellular (the VPN baseline), cold under 0.75 s and 1.5 s, and a stale connection no slower than cold.

## Dependencies

- **`iroh`** (MIT or Apache-2.0), default features off, with `tls-aws-lc-rs`, `portmapper` and `platform-verifier`: QUIC, hole punching, relay fallback and key-based connections. Writing these would mean owning QUIC, NAT traversal and a relay protocol. iroh is young, and the public relays oblige Razor to follow its releases.
- **`vendor/noq-proto`**, the QUIC library under iroh at 1.7.0 with one fix, used through `[patch.crates-io]`. In the original, a path that fails before the other side has seen it uses up its number for good; after seven of those a connection can open no direct path and stays on the relay until it closes. With the fix the number comes back once the path has drained, and neither side keeps anything of a path that is gone. The dialed side counts the numbers, so it is the one that needs the fix. An iroh update that asks for another version leaves this copy unused with only a warning from cargo, so in the same change carry the fix over, or delete the folder and the patch line once upstream has it.
- **`hyper`**, declared directly for its HTTP/1.1 client and server connections, already compiled for axum.
- **`qrcode`**, default features off, for pairing codes: a handwritten encoder's error correction and layout would be security-sensitive code for no benefit.
- **No crate for the Swift binding:** a hand-written C interface. Memory ownership across it and how a cancelled stream ends are security-sensitive.

Razor runs no relay of its own and no lookup service; iroh ships `iroh-relay` as a ready program. The runner-up was Tailscale built into the app (libtailscale): it removes the phone's VPN but still needs a Tailscale account on every device, a Go library in a Rust server and a Swift app, and a company that must allow Tailscale.
