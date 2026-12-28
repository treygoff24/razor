# Every account's plan usage

A session's own windows are on its row. `GET /v1/usage` and the terminal's `/usage` list the windows of every subscription this server and its paired servers are signed in to, used by a session or not. The wire shapes are in [Scripting](../scripting.md#session-routes); what a person sees is in [Models](../models.md#every-accounts-usage).

## Cache-write evidence

Token counts are separate from plan windows. In a Claude request receipt and
its turn total, optional `usage.cache_writes` gives observed `ttl_5m` and
`ttl_1h` subsets of `usage.cache_write`. An absent bucket is unknown; zero
is an observation. Subtract the known subsets from the aggregate to get
unclassified writes. Do not count the subsets as additional tokens. The
[Claude path](claude.md#request-receipts) owns which SDK observations qualify.

The receipts are `response` lines, and `SELECT text FROM events WHERE kind =
'response'` shows them. `python3 eval/records.py <file>` reads the evidence
from a file with one entry on a line, as `/save <folder>` writes for a chat
(`lines.jsonl`), without running a model. The same evidence is included per session in eval results.
The reader compares adjacent measured responses in one continuous open, and
confirms the interval against the complete turn's receipt totals. Reopens,
pages, a copy, changes to model, route, seat, settings or declarations,
retries, and missing or incomplete evidence break the comparison. Unfinished
tail receipts are reported separately. `missing_usage` counts records without
a write total; it is not a token count. The output counts tokens, not dollars.

A rewrite is written tokens strictly above 125% of nonnegative prompt growth
(fresh plus cache read plus cache write). It reports the two entries and the
known prefix status. Responses can report a changed prefix; for Claude the
prefix is unobserved. Possible expiry uses the shortest prior bucket with
positive reported writes, so a mixed five-minute and one-hour receipt does not
imply an hour of retention. With no supporting bucket, expiry is unobserved.

## Where readings come from

- **Sessions.** What a route says of a plan (`FromRoute::Plan`: the Claude bridge's rate-limit events and usage answer, ChatGPT's response headers) is kept under the session's payer, provider and the account of its attempt (`Controller::plan_seen`), and so is a refusal with its reset. A route on a provider's key keeps nothing. At most 32 windows are kept for an account, and a restart takes back those with a known reset still ahead ([Subscription allocator](subscription-allocator.md#window-interpretation-and-freshness)). Each window keeps the provider's observation time, so an old reading never looks fresh.
- **Tokens** are not plan windows. The ledger counts them for each send and what no send counted for its attempt, an answer on the side among them, and `SELECT * FROM usage` has both, by chat, model and account. It has counts and no words, so a refused turn is in it. A count nobody was told is empty, never zero and never guessed.
- **Generations.** A Claude reading counts only while a slot still holds that account ([The Claude path](claude.md#sign-in)). After a login, logout, refusal or mismatch changes a slot, the old reading leaves the list and the allocator.
- **Merging.** Each window merges on its own by reset period ([Subscription allocator](subscription-allocator.md#window-interpretation-and-freshness)): within a period the higher percent wins, an earlier period is dropped, a later one replaces the window whole. Rejection follows the latest explicit provider status: a percent-only reading cannot clear a rejection, and a status-only event cannot erase or redate a measurement.
- **A direct answer.** Asked on demand ([Asking on demand](#asking-on-demand)), an account's own answer replaces what was read before it, so a reading that is too high comes down, as after a plan reset used elsewhere. Merging could not do that: within a period the higher percent wins. A window the answer does not measure (Extra usage, Included models) stays as last read. A reading older than the kept one never raises it, so an open chat that still holds the old number cannot put it back.
- **Used.** A direct answer makes an idle account's reading fresh, so freshness cannot say which account is in use. `used_at` can: only a limit reported by a model call moves it, and `usage.json` keeps it across a restart. A row that leaves it out, saved or sent by an older Razor, counts as used when it was read, because only use could bring a reading then. Headroom's highlight and menu-bar gauge follow it.
- **Names.** A Claude rate-limit event can name a model's weekly limit by a bare code: `264d05e766ec` is Fable's, the same on every account seen, with the percent and reset Anthropic's usage answer gives for Fable. `bridge/usage.ts` maps it; any other bare code is dropped, also from readings kept before, and a refusal under one counts against the model that was asked for.
- **Google.** `agy` answers usage with no model turn, so the route awaits a refresh of each visible payer's Google 1 (ten-second bound, five-minute reuse, failure backoff); extra Google sign-ins come from cache.

## Which accounts are listed

- A sign-in with no reading is listed as unknown, never 0%.
- Claude slots are read at server start for the server and each payer ([The Claude path](claude.md#sign-in)), so each verified slot is listed at once, labeled by its number and email. A Google sign-in appears only after a login, a readiness check or an observed turn: a credential file proves neither a valid sign-in nor subscription billing, so the route does not read those files.
- ChatGPT's credential files (`auth.json`, then `auth-2.json` to `auth-8.json`) carry a parseable account id, so each sign-in is listed at once, one row each; with several, each is labeled by its place and its email. Readings are kept by user and account id, which `/v1/usage` never gives. A new ordinary ChatGPT login discards that payer's old ChatGPT readings.
- Google rows carry the public slot label (Google 1, Google 2, …), never an id, email or picker label.
- A Claude slot that is unverified, refused or unreadable keeps its row, with no id, so it can be seen but not chosen; an empty slot is not listed.
- Readings queued from a replaced Google conversation no longer update the list; the old session keeps its own rows.
- A missing or malformed credential is not a sign-in; an I/O error reading one fails the request rather than hiding an account.
- Console or other API billing is not a subscription.

## Who sees what

Everyone enrolled sees the server's own accounts. The administration key sees every named person's; a named person's device sees that person's; an unassigned device or a paired server sees none. Enrollment itself is trusted ([Security](../security.md#what-the-server-exposes)).

## Paired servers

Unless the request says `local=true` or comes from a server pair, the server asks its direct peers for their local list, concurrently with its own accounts, within twelve seconds (the two-second handshake plus the ten-second bound) and 1 MiB. A pair's request always stops at the receiver. Only the peer's own rows are accepted, labeled with the local pairing name, with the account label removed, so no email crosses a pairing. A peer that does not answer is named in `unanswered`; old results are never substituted.

## The `/usage` panel

One read per opening: a rule per server, a line per account with how long ago it was read, `stale` in amber or `no reading yet`, and each window drawn by the status pane's own code. An unanswered server keeps its rule with `No answer` under it.

## Asking on demand

Listing usage asks each Claude and ChatGPT account the caller sees, as well as Google; so does opening the subscription list (`?open=1`), for that session's payer and provider, and so does writing the overview of everyone's work. None of it takes a model turn. An answer is reused for five minutes, a failure is retried after 30 seconds, doubling to five minutes, and one account is asked once at a time, whoever asks. A request waits ten seconds at most and then lists what it has; a later answer, up to 40 seconds, is stored for the next. Nothing is asked with `provider_only` on. There is no timer: what nobody looks at is not asked. A reading over 20 minutes old is `stale`, and a window past its reset draws as awaiting a reading.

- **Claude** (`claude::usage`, `bridge/read.ts`). Razor starts Claude Code on that slot through the Agent SDK with a prompt that never yields, reads its usage answer and exits. The slot is leased as for a turn, so signing out or in ends the read. With `[claude] base_url` set nothing is asked, because Claude Code sends the usage question to Anthropic itself whatever that address is. Claude Code may renew the sign-in first, and being stopped in the middle could lose it, so the reader gives it 20 seconds to answer. The answer counts only when the organization, account and email are the slot's. A sign-in without `user:profile` (a setup token) has no answer, so it keeps its last reading.
- **Claude's saved copy.** When Anthropic does not answer, Claude Code returns the last copy it saved, however old, without saying so. `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`, which Razor sets for turns, makes it do that always, so the reader leaves it out and turns off telemetry, error reports and updates by their own switches. It accepts an answer only once `cachedUsageUtilization.fetchedAtMs` in that slot's `.claude.json`, written just after a real answer, is no more than a minute older than the question, and dates the reading by it. Usage a conversation asks for by itself is still that saved copy; it merges as any session reading.
- **ChatGPT** (`Responses::usage`). `GET {responses.base_url}/usage` with the account's own sign-in, renewed as for a turn. With `base_url` set to another machine nothing is asked, so a gateway never receives the sign-in of an account no chat has sent it. `https://chatgpt.com/backend-api/codex/usage` answered every real account tried.

## Choosing the subscription for one session

Beside one session's limits, the person leaves the choice to Razor (Auto) or pins one subscription the session's payer holds. A pin changes who serves the session's model, never the model or a sign-in. It lasts through reconnects and restarts. A helper, a copy or a new session starts unpinned: Auto for Claude and ChatGPT, Google 1 for Google. The routes are `GET` and `PUT /v1/sessions/{id}/subscription`; the terminal's `/subscription` panel shows Auto (on Google, Google 1 as the default in its place), then each row with its windows, then the note. `✓` marks the saved choice, and words beside a row say which account is in use, was used last or is next.

### Who may choose

Only a direct device. A server pair or a forwarded request gets 403 before anything is read, and the routes sit outside the forwarding layer, so `id@server` reaches no paired server. The caller must be the administration key or own the session's payer (`Config::owns`): anyone enrolled on a server without named people, the payer's own devices, and only the administration key for a server-paid session on a server with people. Steering a shared session gives no right to its payer's accounts. A session whose payer is no longer configured answers 409.

### The listing

The rows are this server's `/v1/usage` rows for the session's payer and its model's sign-in provider, with no paired server. Only `?open=1` asks the accounts for fresh usage, within ten seconds. `using` marks the latest attempt's account, `live` an active turn, and `next` the choice the next request will use, never Default in place of an unavailable pin. A pin on another provider counts as none for `next` (Google 1 on Google, no row on ChatGPT), while `pin` still reports it, so a PUT's `from` matches. A ChatGPT or verified Claude row's `id` is its account id; a Claude slot that cannot serve has none, and its `status` says why: `out` is signed out, `refused` was turned away by Claude, `off` has a `.config.json` in its folder, `same` has the account of an earlier slot, and `unknown` could not be verified. A signed-out or turned-off slot names its email here, to whoever pays with it, and only its number in `/v1/usage`, which others read too. One left with the account that cyber mode is signed in to is in neither. Under `/cyber` no rows are listed, so cyber sign-ins never appear. When no row can be chosen, `note` gives one sentence: the cyber sentence, "This chat's model is paid for with a key, so no subscription is used.", ChatGPT's or Claude's missing sign-in sentence, "No Claude subscription is signed in here that works. Sign in with /login claude.", "Anthropic Console is not a subscription.", or the route's error. The listing reads what lists show of the session, so it never wakes it.

### The write

A PUT names `from` (the choice the caller read) and `to`. A `to` must match a listed row, otherwise 409 "That subscription can't be used for this chat right now." Under `/cyber` every PUT is 409 "Cyber mode uses a sign-in of its own. Turn it off to choose a subscription." For Google 1, `to: null` with `default` naming the listed generation clears the pin only while that generation still matches. An accepted change is one `subscription` line in the chat, and the core keeps the pin from it (`State.pin`); choosing a row of the current provider replaces a pin on another, since a session holds one pin. The same choice again adds nothing. No input is taken, and no turn starts except in a chat that waits for a reset ([below](#when-it-applies)); the entry reaches the stream, so an open picker reads again. Clients skip entry kinds they don't know.

### When it applies

A save never switches a request under way. The choice is read when an attempt begins: at a turn's start, after a refusal, at a [retry](staying-alive.md#trying-again-now), and in the middle of a turn on Claude or a ChatGPT plan, where a save ends the attempt once every call has its result and the turn goes on with the chosen sign-in ([Binding and stickiness](subscription-allocator.md#binding-and-stickiness)). An open conversation on another account is closed before anything is sent. In a chat that waits for a reset with a known time, a save also tries at once, because another sign-in may have room. A chat that is paused stays paused: the person chooses, then presses Try again now. Auto keeps the account in use while its plan allows.

### Binding

The pin is checked against the route the request actually takes, a scheduled run's model included, and applies only to a route whose lab (`Endpoint::lab`: the sign-in provider of a route with no key, or the shipped `anthropic`, `openai` or `google` provider of a keyed one) is the pin's own; the test (`run/account.rs`) comes before any account lookup and covers the fallback model's route. On another lab's route the session runs as if unpinned (Auto, or Google 1); the pin stays saved and binds again when the session returns to a model of its provider.

- **ChatGPT.** The session's identity is set to the pin while the payer still holds it; credentials then use only that identity, and check it again after a token refresh. A new ID token that names no account fails the attempt.
- **Claude.** A pin binds the slot holding that account id, and the bridge checks the slot's identity before each input ([Launch, identity and exit](claude.md#launch-identity-and-exit)). A pin on an account no slot holds any longer fails closed.
- **Google.** A pin binds its private generation; Google 1 follows the existing home. A change of generation or home opens with a page, returning to Google 1 included.
- A pin that cannot serve on its own lab ends the turn before any request, with one sentence that names `/subscription`, and never uses another account of that lab: when the lab's model runs on a key, when the identity is no longer signed in, or when a Google generation is signed out or gone. After fixing the choice the person sends a message.
- Under `/cyber` the session runs on cyber mode's own sign-in and the pin waits.

### While pinned, nothing moves the session

A Google limit ends the turn as an error, with no wait and no retry. On ChatGPT and Claude a refusal waits on the pin until its reset, pauses when that is more than an hour away, and otherwise ends as limited ([Staying alive](staying-alive.md#waiting-for-a-reset-on-one-account)). Every automatic move stands down: the move to another account after a refusal, the allocator's pick, and the fallback model. On another provider's route they run as usual. A sign-in removed or changed during a turn stays an error, not a limit.

Nothing reports which models a subscription includes, so the listing names none; the provider match is checked when the pin is used.

### Decisions

- **The pin is a constraint, not the last account Auto tried.** Reusing the latter would be smaller, but the next rotation, refusal or credential replacement could silently bill someone else. So a pin fails closed with a sentence, and a row that cannot prove which account serves (a Claude slot not verified) has no id and cannot be chosen. Its label gives its email, and its `status` gives the reason. The cyber sign-in's account is not in a session's list, in whatever slot it is.
- **The next request, never a wake.** A chat is paused because the work was the person's to look at. A new pin says who pays and not that it may go on, at the cost of one press.
- **A fact of its own, not a field on an input.** A pin chosen at a pause must hold for Try again now, which carries no input. And `ModelSettings` travels with each open and a helper inherits it; a pin must reach neither. So it is a settings fact like `Body::Effort`, never inherited.
