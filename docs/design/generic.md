# The generic path: Gemini, DeepSeek, GLM, Savant and Arlen

Models on an OpenAI-compatible chat host (`Transport::Chat`) run on the Responses task over a second wire, `POST {url}/chat/completions`, streamed. Where a model is reached is its provider's ([providers](providers.md)); a `[models."<model>"]` row holds what is the model's ([configuration](../configuration.md#models)).

On the combined settings, Razor validates provider model aliases and builds
the short-name lookup. Creating a session and admitting an input resolve an alias
before the choice is saved; the route splits that same qualified key into
provider and model ID. Neither the alias nor the display label is sent as
the model ID on the wire. An alias cannot take a built-in model's name, except
on a row for that same chat model at a provider of the person's: someone who
added a model before Razor shipped it keeps the name, the key and a server
that starts.

## The models and their hosts

| Razor's name | Provider | Id on the wire | Effort sent |
| --- | --- | --- | --- |
| `gemini-3.8-flash` | `google` | `gemini-3.8-flash` | low, medium, high; xhigh and max go as high |
| `carbon` | `google` | `gemini-4-carbon` | low, medium, high; xhigh and max go as high |
| `hydrogen` (also `gemini`) | `google` | `gemini-4-hydrogen` | low through xhigh; max goes as xhigh |
| `neon` | `google` | `gemini-4-neon` | low through xhigh; max goes as xhigh |
| `helium` | `google` | `gemini-helium` | low through xhigh; max goes as xhigh |
| `deepseek` | `fireworks` | `accounts/fireworks/models/deepseek-v4p1-flash-1214` | as named; max is sent explicitly |
| `glm` | `fireworks` | `accounts/fireworks/models/glm-5p3-flash` | as named |
| `savant` | `subq` | `subq-savant-1.5` | low through max; SubQ runs medium as high and xhigh as max |
| `arlen` | `abliteration` | `arlen-1` | low through max; Abliteration runs medium as high and xhigh as max |

Context windows are the [family defaults](../concepts.md#when-the-context-fills). Arlen hands over at 300,000 tokens: Moonshot measured Kimi K3, the model before Arlen's base, slightly better on BrowseComp when it compacted there than on its full window (91.2 against 90.4), and each request costs cached input for all it carries. Razor sets no output cap. A typed `google/gemini-helium` keeps Helium's efforts and Gemini variant, looked up in the route alone; any other `google/<id>` goes as typed, with every effort and no variant. Gemini Fast uses the `service_tier: "priority"` the compatible endpoint takes.

**Each host's echo rules.** Sending reasoning back is necessary but not always sufficient: a host can need a request-side field to keep what it is sent.

- **Google** checks the echo. A thought signature rides on a call as `extra_content.google.thought_signature`, and the first call of each step in the current turn must carry its own, or the request fails with 400 ("Function call is missing a thought_signature"). Parallel calls must be followed by their results in order. Gemini's compatible stream sends whole calls with no `index`. Google reports cache reads (`prompt_tokens_details.cached_tokens`) but no reasoning tokens apart from `total_tokens`. It accepts Razor's schemas, `additionalProperties: false` included. Chat completions is the only OpenAI-shaped route Google documents.
- **SubQ.** Savant's `reasoning` is `rt1.0.` and base64 of high-entropy bytes, a token for SubQ and not words, though SubQ documents it as "the reasoning text". So reasoning on the `subq` provider's chat route is opaque whatever the model: never a thought or Thinking entry, but replayed exactly as it came. SubQ returns 400 for `reasoning_effort: "none"` or a `temperature` other than 1; Razor sends neither.
- **Fireworks** streams `reasoning_content`. DeepSeek and GLM send it back under that name and default to `reasoning_history: "preserved"` to keep reasoning across turns. DeepSeek Standard and [Ultra-fast](../models.md#deepseek-on-fireworks) use the same host and key. No automatic failover between hosts: that would need a second key and a cold cache, and would change the host without the person's choice.
- **Z.ai** (GLM's own API) drops earlier turns' reasoning unless `thinking.clear_thinking: false` is set and the complete `reasoning_content` comes back.

## One chat wire, not a native Gemini adapter

All chat hosts share one rule: send each assistant message back whole. That keeps Gemini's signature rule and every host's reasoning text without per-host code. A native `generateContent` adapter would add a second request shape, stream reader and conversation shape, for cached and thought token counts, text-part signatures and thought summaries; none is a correctness rule, and Google now leads with a different API (Interactions) anyway. Build a native adapter only if the evaluation shows Gemini losing to its peers in ways a transcript traces to continuation.

The chat wire lives inside the Responses module and the profiles, because the turn is the same on both. Shared: the route and what it says of itself ([Responses](responses.md#what-the-route-says-of-itself)), the whole task (inputs, answers in call order, results, images, stop), `post`'s [retry budget](responses.md#data-flow), the error type, the 64 MiB caps and idle timeout, the byte framer, and `Conversation`'s prefix descriptor and additions, which are what a place is made of on either wire. Not shared: the ChatGPT sign-in and its headers, Lite and plan-usage windows, code-mode cells and `web.run`, hosted `web_search`. The wires differ at four points (URL and headers in `post`, the reader, mapping a message to entries, `Conversation`'s chat shapes), which four matches cover more simply than a trait.

## How a turn runs

1. `config.profile` applies the model's row and `load` renders the profile: its endpoint, its declarations (the variant's where it gives them) and its route text. The profile version names the variant, host address and id, and replay setting, so a score certifies them, and after a change of any of them a chat goes on from a page instead of its place.
2. A request is `Conversation::body`: `{model, messages, tools, reasoning_effort, stream, stream_options: {include_usage: true}}` plus the row's `request` fields, with the provider's key (from the server's environment, then `keys.toml`) as the bearer. No `max_tokens`, `tool_choice`, `parallel_tool_calls` or `temperature`: each host's default is what Razor wants. Changed declarations are kept as one `razor_tools` item, which never goes out itself and is folded into `tools` with a later declaration replacing a same-named one in place; chat has no append path, so an addition costs one cache rewrite at the next request.
3. `chat::read` assembles the message. `content`, `reasoning`, `reasoning_content` and each call's `function.arguments` are appended; every other non-null field is set, so a `role` repeated in every chunk is not doubled. A call delta continues the latest call with its `index` unless it has no `index` or names another `id`. The response is complete only at `[DONE]` after a `finish_reason` of `stop` or `tool_calls`, with every call holding a unique id and a name. `length` is `Cut`: the [partial reply and reported usage](responses.md#data-flow) are kept, but `post` does not retry it, since the same request would stop the same way. A `content_filter` finish is a refusal, ending the turn without waiting for `[DONE]`. Anything else, including a stream that closes without `[DONE]`, is incomplete, and [asked for again](responses.md#data-flow). Nothing runs before the message completes.
4. Usage: cache read is `prompt_tokens_details.cached_tokens`, input is `prompt_tokens` less that, output is `total_tokens` less `prompt_tokens`, so reasoning a host counts outside `completion_tokens` is still counted.
5. The task makes Thinking from `reasoning` or `reasoning_content` (except on SubQ), Text from `content`, and one Call per tool call with arguments decoded from JSON text; malformed arguments stay verbatim and become that call's error result. Then `Conversation::response` makes the message what goes back, so the place holds what is sent: `content` is `""` when none streamed, a call whose arguments are not a JSON object goes back as `{}`, and reasoning goes back as the row's `replay` says (default `streamed`).
6. Each result is a `tool` message naming the call's id and function. Images a tool result names go in one user message after all of the batch's tool messages ([tools](tools.md)).
7. After a restart the chat goes on from its place; a model switch or a changed profile version opens with a page. No reasoning or signature is ever on a page, and none is made up.

The key's value is never written to the ledger, a log or an error: `post` takes it out of any host text that echoes it. An unset key, or a 401 or 403, is `Key` and says how to save the key; it is never retried. A transient 429 from a chat host shares the retry budget and honours `Retry-After` in both forms: delay seconds or an HTTP date. An unclassified 429 for an exhausted balance waits until the budget runs out. The session stays working while it waits, with no live notice; the wait is saved with the success or named in the final error ("…; Razor retried for 31 s"). There is no jitter.

Code mode is refused on chat. The cells are wire-agnostic, so adding it later is the `exec` declaration in function shape and a route text. Web on this route is the three Razor verbs when `[web]` names a provider, worded without "use your native web tool first"; with none, no web.

## Limits and overflow

Every model accepts `window` and `threshold` in its `[models]` row; configured values beat the catalog and Claude's SDK report, and `rebuild.threshold` is the default. Claude's override governs only Razor's threshold and fit checks, never what the SDK sends. Limits are resolved from the live config at the next admitted turn, with no cache.

A host that rejects a request as too large for the context window ends the attempt as `TooLarge` (Responses and chat preserve `ContextOverflow` as `prompt_too_long`; Claude forwards the SDK's `terminal_reason`). The chat goes on from one page that Razor makes, since a request for the agent's own would not fit either. What the rejected request carried goes with it. If that is rejected too, the turn ends and says that what the agent carries is too large for the model.

## Variants: tool choices as data

A variant is JSON data an evaluation arm or a model row names, never code: `tools` entries that omit a declaration (`"omit": true`), set fields over the shipped declaration by path, rename arguments (`keys`: `{"file_path": "path"}` before the action sees them) or bind a declaration to another action; and `route`, replacing the route part of the prompt. Its `version` enters the profile version. A configured variant replaces the row's whole, never field by field: a merge would leave no way back to plain and make a variant's meaning depend on which row it lands on. The empty variant `{}` is the plain profile, and its missing version reads `plain`.

The shipped defaults in `crates/engine/src/profiles/data/variants/` are each model's evaluation leader:

- **DeepSeek and GLM: `bash-coord`**, which omits `read`, `write` and `edit` so the model works through `bash`, with a route naming only the tools it declares. Over thirty tasks it cut tokens by a fifth to a quarter against plain and finished more (DeepSeek 89 of 90 against 87; GLM 87 against 78). It was evaluated with coordination wording on `agent` and `message` (how to settle a reporting child, how to post to the channel), whose absence caused plain's misses on delegation and channel tasks.
- **Gemini: `gemini-lean`**, which keeps every declaration and adds two route lines: read only what the task needs and batch independent reads; make the change and run one check that proves it, reading git history and the environment only as far as the change needs and writing extra test scripts only when asked. Gemini made twice DeepSeek's requests on plain; lean cut tokens by about a third with no loss.
- **Savant: `savant`**, shell-only file work like `bash-coord`, with route lines that ask for batched reads and one check before stopping.
- **Arlen: `shell-read`**, `savant` with `read` kept, since Arlen sees images and a file on disk reaches it no other way. All six setups tried passed every task of a first round; shell setups with the route lines used the fewest tokens, and Moonshot's own tool shapes twice as many. [FrontierHarness](https://frontierharness.org/leaderboard/v1.1/) points the same way for Kimi K3: of 22 harnesses the one with only a shell passed most, and Kimi Code came fourteenth. Route lines that ask for a reproduction, a re-run and edge cases found no more planted flaws and cost nearly twice as much, and `max` effort was dearer again, so neither is the default.

## The conformance probe

The evaluation runner's `--set probe` runs five steps against the real host, one attempt each, under the evaluation's spend proxy. SPEC section 5 asks for steps 1 to 3 before a new endpoint is evaluated; a refusal in any is a transport defect.

1. **One call round trip**: read a file and reply with its code.
2. **A second step with reasoning replay**: a reply with no call, then a turn of two sequential tool steps. Google validates every step's signature, so passing proves the echo.
3. **Multiple calls in one response**: two reads, both codes, in two requests.
4. **Retention within a turn**: choose a number in private reasoning, run `echo ok`, then reply with the number. Only reasoning sent back with the call can carry it past the tool result.
5. **Retention across turns**: the same, across a user message.

Steps 4 and 5 are inconclusive, never passed, when the reasoning chose no number or the number leaked into a message or call; on Google they are inconclusive by construction, and step 2 proves its continuation. A model that will not keep a number out of its messages (GLM across turns) is judged by the evaluation's carry check instead: a fixed history whose only copy of a code word is earlier reasoning, sent under each field and under neither as the control. A row's `replay` and `request` are the setting under which retention passes; streamed is tried first.
