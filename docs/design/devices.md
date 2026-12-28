# Devices and paired transport

`engine::devices` owns enrollment: the phones, terminals, programs and servers whose keys this server accepts, and the connections to paired servers. The controller opens one `Devices` before sessions restart and shares it with the API, children, mail, search and status.

## Enrollment
A [canvas](canvas.md) write takes an enrollment read guard and rechecks the request’s revocation receiver at publication. This orders the final commit with enrollment removal; a handler-only check after the reply would be too late.

- This module reads `devices.json` for the running server. A missing file is an empty enrollment; an unreadable or malformed one refuses startup. The limit is 64 entries across devices and all kinds of pair.
- Every change, from the API, the CLI or a phone, goes through one locked replacement: `save` moves the owned enrollment write guard into one `spawn_blocking` call that writes and syncs `devices.json.new`, renames it over `devices.json`, syncs the home folder and commits the in-memory change before releasing the lock. A dropped request stream does not cancel that task or release the lock early. If a step through the rename fails, memory stays unchanged and the pair name is republished from memory; once the rename succeeds, memory and watchers are committed even if the folder sync fails, and the sync error is still returned. A removed device stays removed, and all that follows a removal is done before that error is told.
- `POST /v1/devices/join?digest=sha256:<hex>`, with the local key only, is how [the terminal joins](terminal.md#joining). An entry whose `key` begins with `sha256:` is matched by the hash of what a caller gives, never by those words themselves.
- Each device has a revocation receiver. Authorization, open streams, follows and peer connections hold it, so removing a device ends them at once, in both directions.
- A server that is removed may have to be asked for the last time to delete its copy of this one's ledger, and that can take a minute. How to reach it (`way`) is taken before its entry goes, and it is asked after; admission lets that one dial out (`one_question`) and nothing of that server's in. All of it runs in a task of its own, so it ends also when whoever asked has gone.
- `kept` creates `device.key`, `node.key` and `server.id` with mode `0600` and sets existing files back to `0600`; failing to set the mode stops startup or endpoint open with the reason.
- Ordinary pairing replaces the entry whose first (authenticated) key matches, or takes the name of a lost server during [copy recovery](ledger.md#putting-a-dead-server-back). It refuses this server's own id, another entry's id or key, and a name held by another live entry, including a bearer-only entry. The replacement keeps push registrations, notification choices and shape for the same person; an explicit shape overrides the old one, and a pair that cannot connect back keeps no pushes or follows. For another person it starts as a new device.
- `list` hides bearer keys, relay URLs and push registrations, not public keys. On a server with `[people]`, a non-operator sees only entries in their enroll and revoke scope (same person association, excluding programs and all kinds of server pair). `notifications` gives the defaults after removal.

## Apps from before 2.0

The iPhone, iPad and Mac app names its build on every request (`Razor/5121 (iphone)`). Only the stock Apple app, builds 2 through 5121, gets `426` and a sentence that says to update in TestFlight. The status stream still opens with that sentence in `notices` (used on Home by build 5121, not by 4754); refusing the stream would look like a server out of reach. `/v1/devices/self/…` stays open so the app can turn its pushes off when unpaired. `POST /v1/capture` gets `503` instead: a final refusal would delete the old app's queued Quick Capture and its files, while a temporary failure keeps them. Build 1 is an unnumbered local build. Private app names, Android, terminal, program keys and server pairs are not subject to this check.

## Pairs and people exclude each other

A full or one-way server pair and configured `[people]` never coexist. The settings refuse `[people]` while such a pair exists; pairing is refused while the live or on-disk settings name people, or while the settings do not read. A server enrollment reserves its name before it rereads `[people]` from the files, and a settings merge reads the files before the reservation, so a reload and a pairing cannot both win.

A device enrolled for a person outside the configured ids is refused at authorization, left out of pushes and follows, and its revocation fires so its streams end. A named device's request rereads the settings first, a metadata check when they are unchanged.

## Transport

Requests authenticate by enrolled iroh keys over one shared network client, replaced when the endpoint changes. Each request resolves current enrollment and its stored relays.

- Ordinary reads and forwarding share cached connections. If a dial a caller joined fails, it may start or join one replacement; a refusal is final.
- A paired server that crashed and is back is reached again within seconds (`devices/silent.rs`). iroh dials a server only where its open connections go and forgets that only when the last of them closes ([iroh 4600](https://github.com/n0-computer/iroh/issues/4600), open in 1.7), so the dead connections, up to two minutes old, would send every new one to where that server was. When it connects anew, this server waits 6 seconds and closes the connections on which nothing came, if something came on another: each side sends something every 2, and a server that is only asleep is silent on all of them. If none of those left goes where iroh sends, they are closed too. A one-way pair never connects anew to the server that joined it, so there the old connections still have to time out, half a minute or more. Requests on them end as "may have run". Take this out when iroh has the fix.
- Reading another server's chats for a tool drops rows and questions (`ask.id.0`) carrying `@<server>` at intake. The message list gives it two seconds; finding who has a name, before a note is sent, gets five to connect and twenty overall. The API keeps its own cached peer snapshots.
- Child operations and mail on a full pair reuse the API connection; mail-only pairs dial fresh. Children get five seconds to connect and thirty overall; mail gets five and ten.
- Asking a server to remove its copy of this one's ledger dials afresh too: it is asked once, and on a cached connection from before that server crashed the question would be lost. It gets five seconds to connect, and twenty while a connection with that server is open, since one that is dead holds the new one up until it is closed.
- A request that may have run is never replayed. See [the network client](network.md#why-the-constants-are-what-they-are) for admission refusals and [iroh](iroh.md#what-travels-on-the-connection) for when a send becomes uncertain.
- API forwarding keeps its one-hop guard, header deadline and streaming cancellation.
- Enrollment refusals keep the HTTP status the device routes return; transport failures keep their cause, except that a peer's close reason is replaced with a fixed sentence.

## One-way pairs

`razor devices join <name> --one-way` lets the joining server reach the other without the other reaching back. The joining server's entry is `Out`; the joined server's is `In`. Like every server pair, neither end may have people.

- The joining server refuses the joined server's key at admission, as it refuses an unknown key, and even on a connection admitted earlier.
- Every list of servers to call (status, agents, search, broadcasts, the nightly pass, the owner of shared settings) and every outgoing request skips an `In` entry, because `paired` and `request` filter on `reached()`. Incoming checks (`/v1/children`, `/v1/mail`, `/v1/announce`, forwarding's guard) and task claims still identify a caller in either direction.
- One-way joining has its own route locally and on the wire, so a server that only knows ordinary pairing cannot enroll the other end as two-way by mistake. The offerer requires a server id.
- Direction is fixed at enrollment. Pairing again the same way replaces the entry and closes its connections. To change direction, settle the helpers, remove the pair on both machines and pair again.
- A child on the joining server cannot call its parent. The parent's server reads the child's report with the `Report` request, at once when the child stops working and at every heartbeat while it works; before continuing a finished child it appends `Continued` itself. The child's server refuses to renew a finished child on its own.

A helper's report or plan-limit notice stays an open act in its own chat (`crates/server/src/run/acts.rs`). The parent's server asks with `Unheard` when the pair connects, when the helper comes to rest and at every heartbeat. It takes each act under the helper's key so a repeat counts once, and ends it by sending `Heard` with the outcome. A checkout that holds nothing is removed when the report is asked for, not before. Flow `264-one-way-reports` checks a report made while the parent's server was away, a kill as it arrives, a restart of the other server, and a pause.

**Why the joining server enforces it.** Marking only the joined server would trust the less trusted side to stay away, and leaving the pair out of lists would leave the key working. So the refusal sits at the joining server's admission and its entry carries it across restarts; the joined server's mark only stops it dialling a server that would refuse it. The cost: nothing is sent toward the joining server. Reports are read rather than sent, and mail from the joined side is refused with a sentence. A mailbox the joining server polled would let agents on the joined side put inputs into its sessions, which is what the pair exists to prevent.

Trap: a release that predates one-way pairs ignores `one_way` in `devices.json` and accepts the key again. Remove the pair before going back to one.

## Mail-only pairs

A mail-only pair ([Mail-only](mail-only.md)) is an entry with `mail_key` set, `keys` empty, no `server_id` and `pair` false, so every full-pair path leaves it out. It coexists with `[people]`.

1. Admission takes a `razor-mail/1` connection, either way, only from a key that is some entry's `mail_key`, and refuses every mail-only key on `razor/1`. Closing covers `keys` and `mail_key` on both, so removal, a person's removal from `[people]` and pairing again cut open mail connections at once.
2. Pairing has its own routes (`/v1/pairing/mail`, `/v1/pairing/join/mail`, `/join/mail`) and a version-2 code; each kind of join refuses the other's code. The mail-only join carries only the authenticated key, no server id, and runs no people check. A mail-only name or key is taken for every other enrollment, and a mail-only pair never replaces another entry.
3. `razor-mail/1` mounts one route, `POST /v1/mail`. The caller is a `MailPeer`, not a device acting for a person. A per-pair token bucket runs before the body is read; refusals are logged at most once per pair and status a minute. On a server with `[people]`, only the local administration key can remove a mail-only pair.

## Vault pairs

A vault pair joins a worker to a vault ([vault](vault.md)). It is built as a mail-only pair is: an entry with `vault_key` set, `keys` empty, no `server_id` and `pair` false, so every full-pair path leaves it out, and it coexists with `[people]`. `vault_role` names the other end: `worker` on the vault, `vault` on the worker. An entry missing either field admits nothing.

1. Admission takes a `razor-vault/1` connection only in one direction: incoming from a `worker` entry's key, outgoing to a `vault` entry's key. A vault pair's key is refused on every other protocol, and the worker refuses its vault's key on every incoming connection. Closing covers `vault_key`, so removing the pair on either end cuts its connections at once and fires the entry's revocation receiver.
2. Pairing has its own routes (`/v1/pairing/vault`, `/v1/pairing/join/vault`, `/join/vault`) and a version-3 code; each kind of join refuses the others' codes. `--vault` adds only on a server with `vault = true` and joins only on one without it, and a worker joins one vault. The join carries only the authenticated key and runs no people check. A vault pair's name and key are taken for every other enrollment.
3. A vault refuses full and one-way server pairs at both ends with a sentence naming `vault = true`, and `vault = true` is not loaded while such a pair exists, as `[people]` is not; a person's device pairs with it as with any server. A `--vault` code or join refuses `--person` and `--shape`.
4. On the vault, `vault_caller` turns an admitted key into the worker's name and revocation receiver. On the worker, `vault_link` gives the vault's address and receiver, and `changes` fires on every pair change. On a server with `[people]`, only the local administration key can remove a vault pair.
