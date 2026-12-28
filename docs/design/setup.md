# First run

`razor setup` prepares one Razor home on Linux or macOS in the
person's terminal. The bar: a fresh agent can learn and use Razor from
the docs and `razor --help` alone, and every problem line names the
command that fixes it.

## Help

`razor --help`, `-h`, `help` and `help <command>` print before reading
the home: commands, launch options, output modes, exit codes,
`RAZOR_HOME` and where to read the installed docs. Device and MCP arguments
are validated before connecting; a malformed command exits 2 without
starting a server and ends with `Run razor --help.`

## `razor setup [--console]`

1. **Terminal and settings.** Setup needs a terminal on stdin and
   stdout, loads the settings before asking, and creates the
   owner-only home when saving. It keeps settings it doesn't change.
2. **"Use Claude, ChatGPT, both, or an API key [Claude]".** ChatGPT
   alone writes `model = "sol"` only if the person's file sets no model. A key asks
   whose: `anthropic`, `openai`, `google`, `fireworks`, `subq` or
   `other` (the default). For `other`, give its API (`chat` by default,
   `responses` or `anthropic`), address, model id, optional window and
   key. The [endpoint validator](model-picker.md#adding-an-endpoint-post-v1providers)
   is shared with `POST /v1/providers`. Keys are typed hidden and saved
   in `keys.toml` at mode 0600; Enter keeps a saved key for a shipped
   provider. The `google` choice prompts for and saves `GEMINI_API_KEY`
   and selects `hydrogen` for a new setup. The provider's model becomes
   `model`, unless `model` already runs on that shipped provider:
   a new key does not change which model the person uses there. `call_model`
   takes the same model when the person's file has none.

3. **"Contact nothing but your model provider? (for work machines)"**
   is asked only on the key path, default no. Yes writes
   `provider_only = true` and, for a shipped provider, the empty `[providers.<name>]` table that setting needs
   ([providers.md](providers.md)).
4. **The background service** is offered before sign-in, so an installed
   service can start the server rather than a detached sign-in process.
   Yes runs `razor install`; the install command reports its own result.
5. **Sign-ins.** Setup reuses doctor's checks and skips providers
   already signed in, unless `--console` asks to switch the Claude
   account. Claude uses `razor login claude` (or `razor login console`)
   and ChatGPT `razor login`, through the server's sign-in stream.
   A failure or cancellation stops setup before the browser, doctor or
   the offer to open Razor; the sign-in command names its own retry and
   setup adds only "rerun setup". Setup handles Ctrl-C while waiting so
   the child dies and setup prints recovery, then restores the handler.
6. **The browser.** Setup runs the shipped `agent-browser install`,
   except under `provider_only`, where it says how. On Linux a failure
   names `--with-deps`, which uses sudo, so the person runs it.
7. **Doctor**, which must pass before setup offers to open the
   terminal app.

Personalization is the starter pack's `agent-persona` skill writing
`about.md` in the person's words when they ask; setup creates none.

## `razor keys`

Asks for the optional web keys (Exa, Firecrawl, Parallel) and
ElevenLabs with hidden entry, collects every answer, then writes them
together; Enter keeps a saved key, and Ctrl-C or Ctrl-D saves nothing.
Keys live in `keys.toml` at 0600 because a background service does not
inherit the login shell; a keychain would add platform APIs and Linux
session unlocking. Model sign-ins stay in their providers' own stores.

## `razor doctor`

- Starts no server. Claude Code may create its own configuration
  directory during its sign-in check, so doctor promises only that.
- Exits 0 when settings load and the default model can run; missing
  optional keys name `razor keys` and do not fail it.
- **The bar for doctor.** Every problem line keeps its cause, shows no
  credential, and ends with a command that addresses it.
- While the server runs, the server says which search and voice keys
  are set and whether Node can run Claude (`GET /v1/doctor`), which
  models are ready (`GET /v1/models?ready=true`), and it sends the
  default provider's test request (`POST /v1/network`). Doctor falls
  back to local checks when it cannot get that answer; local `PATH`
  and keys can differ.
- The `Model:` line names the default route: a sign-in with its check,
  or a provider with its format, address, model id, key variable and
  its source (the file, environment or vault, not the value), and
  window. On a provider it sends "Reply with OK." through the one-shot
  answer recaps use, within 60 seconds. On failure it names what to
  check, and can include the provider's error.
- It checks the agent-browser executable and the desktop daemon,
  checks an authenticated server answer within two seconds, and reads
  service-file ownership. For the default local Chrome executable it reports the
  executable and version using agent-browser's offline quick diagnostic,
  allowing up to five seconds for cold runs. The desktop status and
  executable version probes each have two seconds. A configured Chrome
  executable is checked with `--version`: bare names use `PATH`, the
  environment override takes precedence, and an empty override names
  its variable or config file instead of checking a blank path.
  An unreadable or malformed explicit browser config is reported separately
  from a missing CLI, and a failing Chrome diagnostic includes agent-browser's
  fix when supplied.
  It does not start a browser or download one.
- On macOS, with the service's server running and a privacy
  permission missing, it asks "Let agents see the screen and control
  this Mac?"; yes has that server ask macOS for Accessibility and
  Screen Recording.

## Stop, start and restart

- **The server lock is a `flock`.** `serve` takes it exclusively
  before initialization, writes its PID into `server.lock`, and holds
  the descriptor until exit. An fcntl lock is released when any
  descriptor of the file closes in the process, and GPT's file tools
  run in the server, so reading `server.lock` once let stop report
  success while the server ran and a second server start.
- **`razor stop`** tries a nonblocking shared lock: absent or unused
  succeeds. Shared probes do not exclude each other, so two stops
  cannot make each other signal a stale PID. Only while the lock is
  held does stop read the PID and send SIGTERM, then wait 25 seconds
  (API shutdown 20, session close 3, runtime teardown 1, margin 1),
  never sending SIGKILL. A held lock with no PID is a server still
  starting: stop refuses and says to run it again. `server.json` and
  the socket never authorize a signal: a socket lookup misses a
  starting server and a stale socket survives exit. A small race
  between the recheck and the signal remains, as in every PID-based
  stop.
- **Start** uses the installed service (`systemctl --user start`;
  `launchctl kickstart`, or `bootstrap` when unloaded) and never
  spawns a detached server against an installed one, nor against [a
  system service](residents.md#the-service). A service file
  owned by another home counts as none for start; install refuses the
  name collision and doctor prints that refusal.
- **`razor restart`** checks the selected next executable with
  `config get model` before changing the running server. A direct
  launch asks the server over its local socket to replace itself in
  the same process, preserving [jobs and terminals](shell.md#data-flow).
  If it cannot replace itself, Razor restarts through the system
  service or stops it and connects again. On first moving from an older
  Razor, `--force` can bypass the live-chat comparison, not a failed
  read of the old home.
- **Readiness.** A new server gets ten seconds for an authenticated
  answer, extended up to 90 seconds while a lock holder, move or service
  is still expected. The service gets at least 30 seconds to take the
  lock. If a detached child exits with no lock holder, one replacement
  is spawned; a second exit fails with the last line of its log. Stop
  does not unload the service: SIGTERM exits cleanly, and neither manager
  restarts a clean exit.
- **`razor install`** takes PATH from the login shell plus directories
  only the caller's PATH has, checks Node for a default Claude route,
  stops this home's lock holder, enables and starts the service, and
  waits for the same answer. If enabling fails, it removes the file
  only when it created it.

Commands select the home with `RAZOR_HOME`. `razor mcp` keeps an inherited
`RAZOR_SESSION` only when that session's folder exists in the selected home;
an inherited resident id can still match a same-named resident in another
home, an accepted residual. When changing homes from inside a chat,
unset `RAZOR_SESSION` to avoid that match.
