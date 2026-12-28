# Providers, keys and contacting only them

Setup offers a Claude sign-in, a ChatGPT sign-in, both, or a provider's API key, and almost any API-key provider can be configured from setup, a client or settings. A separate setting, `provider_only`, keeps Razor to its model providers on a work machine. What a person configures is in [Models](../models.md#providers); what `provider_only` turns off is in [Security](../security.md#contacting-only-your-model-provider).

## A provider owns address, API and key

A provider (`[providers.<name>]`, or a shipped one) is an API (`format`), an address and the variable holding its key. A model row (`[models."<name>"]`) keeps only what belongs to the model: window, threshold, request fields, replay, variant, speed ids. A session names a provider's model `<provider>/<id>`. One fact has one place: a gateway states its address, API and key once, and a model's window lives in its own row.

The API-key routes for the native families are providers too: GPT on a key is `openai/<id>`, Claude on a key is `anthropic/<id>`. There is no second way to point a model at an address.

## Routing a name

`profiles::model` is the one place a model name becomes a route; the controller, readiness, `/model`, recaps, speeds, the video watcher and doctor all ask it, and the controller reads the resulting endpoint, never the name.

- A Claude or GPT family name uses its native sign-in. For the server's own payer only, a sign-in known to be absent can route through `anthropic` or `openai` when that provider has a key or a vault offer. An unknown state never authorizes key use.
- An explicit `anthropic/…` or `openai/…` uses the provider route directly, never the subscription. This explicit name is the choice; a setting or session toggle for it would duplicate it.
- Sign-in presence is remembered by provider and payer. Unless `provider_only` is set, server start discovers Claude slots for the server and each configured person, four payers at a time; the remaining startup checks run in the background. `GET /v1/login` (`razor login claude --list`) discovers Claude slots again; readiness reads the pool rather than rediscovering them. Login and logout update the pool. Doctor makes its own checks and uses `GET /v1/login` to refresh a reachable server's pool before reading readiness.
- With `provider_only`, a route counts only if its provider has a table under `[providers]`; Claude's and ChatGPT's own sign-ins never do. Anything else is refused with a sentence naming the setting, and a default model that fails this is a settings error.

Exact versions do not go through family resolution. The route check rejects known Claude retirements on Anthropic's own endpoints; custom endpoints can serve the same ID on a different schedule. The speed list is the source of Fast eligibility. A known retirement in the chosen preset or helper default is not treated as missing credentials and skipped.

The Responses and Chat paths carry model-unavailable error codes to the turn end without retrying them. The controller also recognizes a provider's explicit model rejection in the error text; Antigravity checks the selected ID against the sign-in's offered models and can name those directly. Razor can suggest up to six configured or shipped choices with a ready route, same provider first. It does not probe or cache another provider's catalog to make those suggestions.

## How each API runs

- Chat and Responses endpoints run in Razor's own loop. The key variable's value is the bearer, read for each request; a configured endpoint without a key can run without authentication. The ChatGPT sign-in is a separate route, with image generation and `web__run` in code mode. Code mode is on by default only there.
- An `anthropic`-format endpoint runs through the shared Claude SDK bridge. Its launch sets the address as `ANTHROPIC_BASE_URL`, the key as both `ANTHROPIC_API_KEY` and `ANTHROPIC_AUTH_TOKEN`, leaves out the ambient OAuth token, sets a `CLAUDE_CONFIG_DIR` inside Razor's home, and disables nonessential traffic. That environment is resolved at each launch.
- Changing a provider's address changes the [profile version](profiles.md#the-version) and opens from a page, so a native conversation never crosses hosts. Claude also versions its key variable and reopens its program when the key value changes. Chat and Responses read the new key on the next request.
- Native Claude conversations and the Claude sign-in check blank ambient API keys, keeping a configured OAuth token or the billing chosen in Anthropic Console.

## Keys

`<home>/keys.toml` (owner-only) is read at start and again when it changes; a variable the environment sets wins over it. Its names, with Claude's keys, `FIREWORKS_API_KEY`, and the web and voice keys, are withheld from agents' shells and MCP servers. Doctor reports the key's source, never its value.

## Through a vault

The [vault](vault.md) also has a dedicated speech selection, independent of model routing. A live `elevenlabs` offer selects the worker listener’s `/elevenlabs` path and its token for the speech program. The worker refuses to spawn that program when permission is denied or the pair is not live. There is no SDK or sign-in on the vault: Claude through the official SDK, ChatGPT and Google subscription credentials and their route selection stay on the worker.

On a worker, `engine::vault` holds what the vault pair learned: the loopback listener's address and token, and the upstreams the vault offers. Each start of the listener (at server start, after the vault pair changes, after the listener fails) picks a new port and token; the token is held in memory only, never logged or written. An offered upstream wins over a local key of the same provider; subscription sign-ins are never routed.

- Routing a name: a provider (`[providers.<name>]`, a shipped one, or `anthropic`/`openai` reached implicitly) whose name the vault offers keeps its API and model and gets the address `<listener>/<name><path of its base URL>`, so `https://api.openai.com/v1` becomes `http://127.0.0.1:<port>/openai/v1`; the vault's upstream holds the host. Its key variable becomes `RAZOR_VAULT_TOKEN`, whose value only `engine::vault` supplies, so each harness sends the token where it would send the key (Gemini's video upload sends it as `x-api-key` and polls the file through the listener). An offered provider counts as keyed for the implicit routes.
- Web search, fetch and answer use the upstream named after their provider (`exa`, `firecrawl`, `parallel`) the same way.
- Each agent command, MCP program and hook gets the current `RAZOR_VAULT_URL` and `RAZOR_VAULT_TOKEN` when it is started, so a vault reached after a session opened is seen by its next command. A program still running when the listener starts again keeps the old address and token, which no longer work.
- `engine::vault::shadowed` names each local key an offered upstream overrides. Doctor's local `POST /v1/network` asks the running server to test a default model on a provider: the CLI has neither the vault's listener token nor the worker's routes, must not test the unused key, and can have other keys in its environment.
- Call keys stay local.

## Context windows are never invented

A model's window comes from its `[models]` row, a shipped family or model default, or a report from the route. Without one it is never asked for a page on size, and doctor says so. Guessing a window would let a session overflow a model that is smaller than the guess.

## Checking a provider

Recaps, `razor doing`, doctor and [`razor answer`](../scripting.md#one-answer-without-tools) share one tool-free answer on the model's own route (`ready::answer`), which sends none of the tools a profile has. Standups use the same underlying Claude and Responses calls. `razor answer` carries text from local callers outside a session, so it also refuses a chat route whose settings add a request field that it does not know to be harmless (`api/answer.rs`). Doctor sends the default model, when it is on a provider, "Reply with OK." and names what to check if it fails. Recaps run on Haiku for the Claude sign-in, Terra for the ChatGPT sign-in, and the session's own model on a provider; a Gemini subscription session gets no model-written recap.
