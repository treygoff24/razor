# The model picker: ready, needs setup, your own

People learn which models Razor supports, are invited to set up the
ones they lack, and know their own endpoint works, local ones
included, without being nagged. The setup pickers show three groups:

1. **Ready here.** The families that run now on the selected server,
   for this person.
2. **Needs setup.** Dimmed or marked with a lock; each row says what is
   missing ("Needs Google sign-in", "Needs a key"). Choosing an actionable
   row goes straight into that sign-in or key entry, then back to the choice.
3. **Add your own.** One quiet row: API (OpenAI-compatible chat,
   OpenAI Responses or Anthropic Messages), address as the server sees
   it, optional key, model name, optional window.

Group 2 comes before group 3 because most people want the good models
working; their own endpoint is a door that is visible but quiet.
Razor shows no model-discovery banners and no "did you know" anywhere else.

## Surfaces

- **App Start's Model menu and `/model`** (phone, iPad, Mac and Duo
  share one code base) can show all three groups. A sign-in row opens the
  existing sign-in sheet on that provider; a key row opens one secure
  field; Add your own opens the API, address, key, model id and window
  form. The address is as the server sees it: `localhost` is the server. When
  setup ends well, the client reads the models again and applies the
  pick if the family is now ready (selected in Start, staged for the
  next message in `/model`); if not, it shows the new sentence. `/login`
  stays as a command, for switching accounts.
- **Calls** (the live call's menu and call settings) show Ready here
  only: mid-call is the wrong moment for setup.
- **The terminal picker** lists ready models, then a gray, unselectable
  `needs setup` heading and its rows, then `add your own…`. Enter opens
  `/login` on the provider, a hidden key field, or the endpoint form.
  Success stages the model if it is now ready. If the list has more than
  64 models, use `/model` with a name.
- **`razor doctor`** prints three lines, `Ready here`, `Needs setup`
  and `Your own`, from the same function as the API. `Needs setup`
  groups models that share one sentence, so doctor adds no wording of
  its own. Routes a setting rules out are listed by doctor alone.
  Doctor still passes or fails on the default model. Setup ends by
  running doctor, so it shows the same lines. Until settings load,
  doctor omits the three lines; "Settings: invalid" is the fault to fix
  first.
- **Agents** get the "Models set up here" line on their startup page.
  It lists up to 64 models whose routes are runnable without a fresh
  sign-in check. A configured alias replaces its qualified key in this line so agents can pass the
  short name to `agent start`. Display labels do not enter the prompt.

A key without early access to the newest Savant still runs the one before
it, `subq-savant-1.4`. So setup pins that one unless the default already
uses SubQ, and a key saved for the newest is tested on it: the test asks
whether the key is good. The first model-unavailable refusal of the newest
in a server's life adds that earlier id to `models`, so every picker can
offer what the error names; a refusal of the pinned model does not add it.
Presets and routes accept the id always, because a setting saved after a
refusal must still load at the next start.

The API lists each family or provider-qualified key once in `models`.
`labels` maps those keys to display names, including configured labels.
The app and terminal render those names and use the keys for selections.
`aliases` maps typed short names to the same qualified keys so the
terminal can show the label and look up picker details for a typed alias.
Doctor shows the label in Ready here or Needs setup and includes the
qualified key and any alias in Your own.

## The `setup` field

`GET /v1/models?ready=true` returns `unavailable` (model to the
sentence a person reads) and `setup` (model to the action, tagged by
`kind`). No client parses English. With `session=<id>`, readiness and
switch costs use that session's payer and settings.

| `setup` kind | Meaning | Group |
| --- | --- | --- |
| `sign_in { provider }` | This caller's sign-in lands on the payer: its person is the payer, or it has no person and the session no payer | 2 |
| `key { variable }` | This caller may save this key | 2 |
| `operator` | Supported, but this caller cannot set it up; the sentence says who can | 2, no action |
| `settings` | A setting rules the route out (`provider_only`, a table without `base_url`) | pickers leave it out |
| `unchecked` | The Google check missed its two-second deadline; stays out of `unavailable` and choosable | 1, marked |

A model with no entry is in group 1. Mythos is listed only for a payer
with the cyber sign-in. Models in `[providers]` sit in group 1 or 2 like
any family. On a paired server an actionable setup row becomes
`operator`: that server refuses machine changes and sign-ins from a
paired server, and `/v1/keys`, `/v1/providers` and `/v1/login` are not
forwarded.

**One presence test.** `ready::setup` answers the models route and doctor,
building on `Endpoint::missing` for a keyed route; the agents' line uses
the route test without fresh sign-in checks. Readiness checks that keys
are present and leaves credential validation to each transport's own
authentication. Entitlement, quota
and whether the model endpoint answers are left to the model request.
The Claude check reads the payer's slots from the last check of its pool
([The Claude path](claude.md#sign-in)). The ChatGPT check looks for saved
sign-in files without parsing or refreshing them. The API gives the
Google check two seconds. Doctor can ask the running server to rediscover
its Claude slots and does not use that two-second limit for its own check.
Presence is not validity: an expired sign-in, a reached plan limit, an
outage or an unreachable endpoint can list as ready until a turn fails.
A Claude sign-in refused at a turn is remembered as refused. Writes to
the remembered presence carry a generation: a check records only if
the generation it started under is still current, so a slow model read
never puts back the state from before a sign-in.

## Saving a key: `PUT /v1/keys/{variable}`

Body `{"value", "model", "mark"?}`, at most 8 KiB. Success is 204.
Refused, in order: an invalid body (400); a caller the settings rule does not allow (403); a
reserved name (422); a model that cannot route (422); a model whose
keyed route reads another variable (422); a name exported where the
server started (409); a trimmed value that is empty, over 4 KiB, or
contains control characters (422). It then probes the model with the
candidate key, answering 422 with Razor's own sentence for the failure's
kind, or 504 after 60 seconds, each ending "nothing was saved". Under
the settings write lock it rechecks enrollment, write permission,
route, key variable and the previously held key. A changed endpoint
or held key returns 409. The key appears in no reply, log or record.

## The keys a server holds: `GET /v1/keys`, `DELETE /v1/keys/{variable}`

Both use the same permission as saving. The list returns `variable`,
`providers`, `environment` and, where available, `model` and `mark`, for
each held provider key. The model is
a choice that `PUT` accepts for a replacement, so an app can offer to
replace a key without a table of its own. `model` is absent
when none can run on it, as with `provider_only`, or on a vault, which
runs no models and so tests none. Web search and voice
keys are not listed.

Removing asks again under the settings write lock whether the device is
still enrolled and allowed, then takes the line out of `keys.toml`. Only
a name the list has can be removed (404), so no other line of the file
can be touched. A name the environment sets is refused (409) even when
the file has it too: the environment's key would go on being used, and a
204 would say it was gone.

Each saved key's row has a `mark`, a hash of the key under a secret made
at each start, so it says nothing of the key. `DELETE` with `?mark=` is
refused (409) once the key is another, or the server has started again:
a question left open on one device never removes the key another device
has saved since. `PUT` takes `mark` in its body for the same reason, and
looks at it before the test and again as it saves.

## Adding an endpoint: `POST /v1/providers`

Body `{"format", "base_url", "key"?, "model", "window"?}` (8 KiB at most),
answering `{"model": "<name>/<id>"}`. The first host label is trimmed
to a name of up to 32 characters; if it does not start with a letter,
the name is `local`. The key goes under `<NAME>_API_KEY`. Use `chat`,
`responses` or `anthropic` for `format` and a positive 32-bit unsigned
integer for `window`. One function, `setup::endpoint`, validates and
builds the table for both this route and `razor setup`:

- The scheme is exactly `http` or `https`, with no user or password.
- The shipped names (`openai`, `anthropic`, `google`, `fireworks`, `subq`, `abliteration`) are reserved; a name whose key name another table, a web or
  voice key, or a non-exportable name uses is refused, so a new
  endpoint never takes over another's key.
- An Anthropic Messages endpoint needs a key; chat and Responses do
  not.
- A table of that name with the same address and format gains the
  model id. A key sent for it is refused with one sentence: changing a
  key is the key route's job.
- Nothing is written when the probe fails.

## The probe

One send around `ready::answer`, with retries off: the Responses loop
does not retry a refused connection and the Claude CLI gets
`CLAUDE_CODE_MAX_RETRIES=0`, so an address that refuses connections
can answer 422 instead of retrying through the 60-second deadline. Any
completed response is success. The candidate key reaches Responses through a task-local that `setup::key` reads first,
and the Claude path through the environment it is handed. The route's
`model` binds the probe to that exact keyed endpoint: `GEMINI_API_KEY`
with `carbon` probes Google's keyed route, never the subscription
route. The probe uses the live transports' rules for redirects. Doctor's
`Model:` line still prints a provider's own error text after a failed
test request, which can repeat an address a person wrote by hand.

## Writes and the live key overlay

- `config.toml` changes go through `Settings::edit`; `keys.toml`
  writes take the same lock. Each route revalidates under the lock.
  The temporary file is private, in the same folder, renamed only
  after the compare.
- An endpoint's key is written first, under a name no table uses, then
  `config.toml`. A failure between the two leaves an orphan key that
  nothing reads; a later add whose `<NAME>_API_KEY` is already in
  `keys.toml` is refused until it is removed by hand.
- **Keys from `keys.toml` never enter the server's environment**, where
  every program it starts would keep them. `setup::key` resolves every
  model-key read: a probe's candidate, then an exported value (it wins,
  and `PUT` refuses it with 409), then the file, reread when its stamp
  changes. Chat and Responses pick up the new value on the next request.
  A file that fails to parse keeps the last good table.
- Claude's program holds its key for as long as it runs, so a chat on a
  key keeps the one its program was started with (`started_with`). When
  reusing its program or sending to it detects another, the program gives its
  place, as before a restart, and the chat opens anew from there. Until
  then nothing is answered on the side.
- `setup::current` gives `transcribe`, `speech`, notifications, `ask`,
  hooks and the meeting recorder the file's keys as each starts, for
  names the environment lacks. The web tools and an MCP header's `env`
  reference read the same two places. The default shell and MCP program
  environment withholds names from `keys.toml` and the built-in key list.
- Names refused by key setup and not exported from `keys.toml`: `PATH`, `HOME`, `SHELL`,
  `IFS`, `ENV`, `BASH_ENV`, `NODE_OPTIONS`, `SSL_CERT_FILE`,
  `SSL_CERT_DIR`, any `*_PROXY`, and the `LD_`, `DYLD_` and `RAZOR_`
  prefixes.

The machine settings `PATCH` is not the place for keys: it edits the
desktop table from a schema, cannot probe before writing, and keys
live in `keys.toml`, never `config.toml`.

## Who may set up

- **Sign-ins are per person.** Both login routes sign in the caller's
  own payer: the enrolled person, or the server's own account for an
  operator, the local key, or, on a server with no people, a device
  with no person. A paired caller is refused, so one server cannot
  replace another's subscription.
- **Keys and endpoints are machine settings**, shared and billed to
  the owner, so both routes apply the settings route's rule to the
  calling device: with no people configured, a device enrolled without
  a person; with people, an operator; never a paired server. Anyone
  else sees key rows as `operator`, with no form they cannot use. Their
  own sign-in rows work as usual.
