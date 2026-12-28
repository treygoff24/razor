# The vault: API keys for a fleet

A [vault](../machines.md#pair-a-worker-with-a-vault) is a Razor home that runs no agents. A worker can use an [upstream](../configuration.md#a-vault) named there without having the key for it. The unit of trust is the whole worker, not the individual session. One pairing serves every process on that worker, and removing the worker ends that authority.

## Why a separate server

A shell on an ordinary Razor server runs as the user that owns its keys, enrollment file and session records. Moving approval buttons to another machine would leave the keys where they were. The vault instead holds the keys and the local services that act on a person's approval. It needs its own OS account, out of reach of the workers, and a fresh home: enabling a flag cannot make an old home trustworthy. Doctor warns about old sessions.

With `vault = true` the server refuses session creation, input, waking a resident, one-shot model answers and full or one-way pairing. The machine's people, shapes and [services](api.md#local-services) still work. A phone pairs with the vault directly. Its service socket sees a device key; a different socket serving workers sees worker keys. Keep those sockets distinct. The vault does not ask an agent to vouch for who tapped an approval.

The controller also refuses to open a model conversation before connecting tools. Restart recovery can reach that point with saved input, without admitting a new message.

## The two requests

[Vault pairs](devices.md#vault-pairs) have their own keys in enrollment and their own protocol, `razor-vault/1`. Reusing the API protocol would require checking every present and future route and would give older versions no way to tell the two kinds of key apart. The vault never calls a worker.

After connection admission, `api::vault` resolves the worker by its authenticated public key on each request, then admits it against the controller’s published policy. Only a successful settings reload changes that policy.

- `GET /v1/upstreams` takes no body, query or upgrade. It returns `upstreams` (only names available to this worker) and `speech`: `offered`, `denied` (configured but unavailable to this worker) or `explicitly_absent` (not configured). A filtered list alone cannot tell denial from absence.
- `/v1/upstreams/<name>` and the path beneath it send an HTTP request to the named destination. The vault takes a token before reading the body or checking the worker and method/path lists. The bucket starts with one hour's allowance, as does one whose limit is added while the server runs, and refills continuously. A missing list admits all; an empty list admits none. The method and raw path, excluding the query, must match exactly unless the rule's path ends in `/`. That slash makes the path a prefix; the method still matches exactly. CONNECT and TRACE are refused.

The destination comes from settings, not the worker's URL. The vault refuses an authority, consecutive dots, dot segments, double slashes, backslashes, controls and encoded separators in the request target. The query passes through except for the speech restrictions below. The vault shares [header cleaning and WebSocket handling with local services](api.md#local-services): credentials, cookies, forwarding and method overrides, connection headers, worker-supplied Razor headers and API keys do not go upstream. Bodies stream without the phone service's 32 MiB buffer. Five minutes is a read timeout, not a cap on the length of a reply.

- For a URL, the vault sets the configured header from its own `keys.toml`, never the environment. An invalid edit retains the last good keys; removing the key or file gives 503. URL upstreams do not take WebSocket upgrades. The client uses no proxy and follows no redirects. A redirect status returns alone; cookies and the configured credential header never come back.
- For a local port or socket, the vault adds no credential. It sets `X-Razor-Worker` to the pairing name and `X-Razor-Worker-Key` to the connection's public key. The HTTP exchange and both halves of an upgraded WebSocket observe revocation.

Rate buckets use the public key and upstream, not the pairing name; unpair flushes and evicts them. `GET /v1/server/entries` shows the name and `worker_key` as recorded, without looking up a current pairing for older entries. The record counts requests within the rate limit per active worker and upstream each minute and on clean shutdown. Once a request reaches a rate bucket, refusals are grouped by worker, upstream and status and logged at most once a minute; the next log or clean shutdown includes suppressed counts. Unknown upstreams share the empty name. There are at most 8,192 buckets, swept after an hour without use. At capacity a new bucket gets 429. No headers, paths or bodies are recorded.

## Active exchanges

The [startup limits](../configuration.md#a-vault) reserve separate data and discovery pools. Under one lock the vault checks the pool total and the count for the authenticated public key, registers an exchange against the current policy generation, or returns 503 without polling the application body. The HTTP driver has a 16 KiB header buffer and a ten-second header deadline. There is no queue waiting for a permit. The hourly token bucket is a separate 429 check on admitted data requests.

The HTTP driver, streaming bodies and local service connection or upgraded WebSocket bridge hold the same `ExchangeLease`. A final drop returns its one place. The driver watches cancellation even when a downstream write is blocked. A failed request is not replayed. At dispatch the lease must still be current. Publication checks the new worker, method and path rules against active requests and cuts withdrawn access and changed destinations or credential configuration. Unpair independently closes connections and wakes the service and bridge. Neither action undoes a request already received upstream.

## Speech

`elevenlabs` is a reserved HTTPS origin, header and worker list, not a generic URL alias. The raw path rules cannot allow more than `GET /v2/voices` (optional `page_size` of 1–100 and `next_page_token`), and `POST /v1/text-to-speech/<voice>/with-timestamps` (one segment of ASCII letters, digits, hyphens or underscores, and optional `output_format=mp3_44100_64`). No WebSocket, streaming variant, broad account read or other query is allowed. An exact extra rule permits `GET /v1/user/subscription`: only unsigned `character_limit` and `character_count` leave its body. Its `x-speech-generation` binds the credit check to the actual key and the policy generation. The vault verifies a supplied binding on synthesis and strips it before calling ElevenLabs. The reserve is a speech program's spending rule, not access control on other processes of the worker.

The worker atomically records the offering vault’s public key in `vault-offers.json` before using speech. Only local unpair or an authenticated vault’s explicit absence clears a readable selection. Disconnecting, turning on `provider_only` or shutting down leaves it intact. A denied offer, failed discovery or a pair without both live connections refuses speech before spawning. Local speech is for an unpaired worker or an authoritative absence.

Discovery checks the selection on each refresh. A paired worker also checks before admitting or spawning speech: vault speech requires the current vault's key, and local speech requires no selected key. Razor never replaces an unreadable, corrupt, non-regular or over-1,024-byte selection. A failed save or unusable selection refuses speech with 503, not a fallback to a local key. Other upstreams stay live. After repair or removal, the next refresh can select speech again. `razor doctor` names an unreadable selection; the worker log names a failed save.

The bundled program uses the ephemeral loopback route without proxies, inherited ElevenLabs variables or redirects, and checks the nonempty audio and alignment before publishing timed output.

## On a worker

The worker skips the startup discovery wait when there is no network endpoint, including under `provider_only`. After its first vault connection succeeds, with the pair and endpoint still current, it binds a random IPv4 loopback port and generates a token in memory. It accepts `127.0.0.1` or `localhost` with that port and the token as a bearer or `X-Api-Key`. Two outbound QUIC connections share the eight-connection limit per enrolled key. One carries data, one HTTP/1.1 stream per request including WebSocket upgrades. The other carries discovery alone, so a slow consumer filling the data connection's 1 MiB window cannot stall it. A data exchange is never replayed.

The worker discovers on each control connection, then probes 15 seconds from the start of each successful request. A discovery 503 means the control pool is full. The worker reads that status at the headers and retries discovery alone on the same connection, with jittered delays of 250–500 ms, 500 ms–1 s, then 1–2 s. After 15 seconds of continuous 503s it probes every 8–12 seconds. One shared state check lets status, data and vault speech use the last valid result only while both connections are open and less than 30 seconds have passed since that request started. A later valid result renews live status without reconnecting.

Any status other than 200 or 503 drops live status at the headers. An invalid or over-64-KiB body, a stream error or a five-second discovery timeout also drops it. Each request gets the full timeout even if the last result expires while it is in flight. After these failures the worker redials control. Admission refusal on either QUIC connection takes precedence and ends dialing until the local pair, listener or endpoint changes. Failed or expired discovery never switches to local speech.

`GET /v1/vault` on `server.sock` lets a program Razor didn't start read the address with the local administration key. Other callers get 403. A vault or a worker without a pair gets 404, whatever `provider_only` says. A live pair gives 200 with `Cache-Control: no-store` and `url`, `token` and `upstreams`; otherwise 503 says whether it is connecting, discovery failed or the key was refused. The last offers outlive expired discovery and reconnects on the same listener, so [provider routing](providers.md#through-a-vault) doesn't silently switch to local keys. Each new listener gets a fresh address and token; neither is written to disk.

A vault upstream takes precedence over a provider key on the worker. Doctor names the unused key while the server is running. It asks the running server for the state of the link, the offers and which models are ready, since only that process holds them. While a pair exists, a missing key's sentence points to the vault, in the apps too, and never asks for the key to be saved on the worker. Once the vault has refused the worker, its models are not ready; a link that only dropped leaves them so. A worker can have one vault. The loopback token is not a second pairing: it is useless without the worker and its active enrollment.

## Limits

Trust the configured destinations. Pair a worker only with a vault you trust to answer as its providers. A server that echoes its request headers in its response or issues fresh credentials can give the caller a key. Use narrowly scoped keys, TLS for remote URLs and explicit method/path lists. Removing the pair stops future requests and drops current streams; it cannot undo a request the destination already accepted. A worker can spend through its allowance and send data it can read.

Workers share the [enrollment limit](devices.md#enrollment) with devices and other pairs. `171-vault` holds nine streams and a WebSocket while another worker is served, then checks that policy withdrawal and unpairing end the exchanges. It doesn't test a full pool or force a relay-only path. `170-upstreams` checks hourly rate limits; `173-vault-speech` checks the speech key and reserve.

**Not built:** forwarding Claude, ChatGPT or Google subscription sign-ins, or a split desk in the apps. No worker-mediated action is a device-origin approval.
