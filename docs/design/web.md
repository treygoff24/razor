# Web

Two kinds of web tool reach a model: the vendor's own, and Razor's `search`, `fetch` and `answer` verbs, only where `[web]` configures a provider. Dreaming sessions get neither. The verbs live in `crates/engine/src/tools/web/mod.rs`.

## The vendor's tools

The subscriptions pay for web search: each family gets its vendor's web tools whatever `[web]` says, and runs them on the person's subscription:

- **Claude**, both modes: Claude Code's `WebSearch` and `WebFetch`. `provider_only` removes `WebFetch`.
- **Plain GPT**: the hosted `{"type": "web_search"}` (not in a dreaming session).
- **GPT code mode**: `web__run`, Codex's client-run search on the ChatGPT sign-in ([Responses](responses.md)).
- **Other families** get only the verbs.

## The verbs

`[web]` lists, per verb, the providers to try in order: `exa`, `firecrawl` or `parallel`, empty by default. A verb is declared when its list names a provider offered by a vault or whose key is set. Without a vault the key is the provider's own `EXA_API_KEY`, `FIRECRAWL_API_KEY` or `PARALLEL_API_KEY`, read at each use from the environment or the Razor home's `keys.toml`. `provider_only` disables these verbs. `[web.<provider>] base_url` points a provider elsewhere; without it the public endpoint is used. Config loading refuses a provider named twice in one list, Firecrawl in `answer` (it has none), an unknown provider or key, and a `base_url` that is not HTTP or HTTPS.

| Verb | Input | Returns |
| --- | --- | --- |
| `search` | `{query}` | Up to ten titles, URLs and excerpts. |
| `fetch` | `{url, find?}` | The URL and extracted text; a literal, case-sensitive `find` keeps the numbered matching lines and neighbours, and says so when nothing matches. |
| `answer` | `{query}` | The provider's answer and citations, never a Razor synthesis. |

Output is `{output, path}`. Full text starts with the provider's name. Text past `SPILL` (30,000 characters) is saved whole and the output keeps its first 8,192 characters, or the matches with `find`. With `find`, the full text is saved when it exceeds `SPILL` or when the matches are clipped, not merely because lines were filtered. Configured provider keys are redacted from the text before it is saved or shown.

When every provider fails, the refusal names the last provider, then each provider's failure, and says to try native web tools if offered or ask the server operator to check the providers; for `fetch` it says to check the address first. HTTP failures give the status, never the provider's body. Where the provider answered that the page failed, its short code and the page's HTTP status are given, such as `CRAWL_NOT_FOUND 404`.

One HTTP client per process: no redirects, since an `x-api-key` would follow one; 90 seconds per call; one response of at most 4 MiB per attempt.

### Native first, the verbs second

A model with both sees two ways to search. The rule: native tools for the first pass and anything routine, and a provider only when that did not give the model what it needs, a page refused it, or a claim needs a second, independent check. Each verb's own description in `crates/engine/src/profiles/data/tools.json` says this, so the rule is declared exactly when the verbs are and never names a tool the model lacks.

Keeping the verbs off Claude and GPT altogether is tempting, but the default routes would then lose them. The spend on a provider stops when the person's `[web]` stops naming it.

### Fallback on documented failure fields only

The next provider is tried on any attempt error (no key, HTTP 4xx or 5xx, a cut or oversized body, not JSON), a failure the provider reports, or empty text. Other statuses reach JSON parsing without following redirects. Failure is read from the documented response fields: [Exa](https://docs.exa.ai/reference/get-contents) errors and `statuses[].status`; [Firecrawl](https://docs.firecrawl.dev/api-reference/endpoint/scrape) `success: false` or `data.metadata.statusCode >= 400`; [Parallel](https://docs.parallel.ai/api-reference/extract) `errors[]` and responses `status: failed|incomplete`. Text comes from the one field each documents. Nonempty error pages and JavaScript shells pass through.

Trap: a short result is not a failure. In probes Exa returned 383 characters of a JavaScript app where Firecrawl returned 12,827, without signalling failure, and a correct PDF extraction was 16 characters. Length or keyword guesses discard valid text; judging with a model adds cost and uncertainty.

### Turning a verb on or off mid-session

A verb configured or dropped mid-session joins or leaves as an MCP tool does: declared at the next turn in the same conversation; a dropped one is refused by name until a new conversation takes it off the list. The profile version does not name the verbs, because a version change opened every conversation anew and could make the model announce a model switch.

Exception: Claude code mode. Claude Code keeps the tool list it opened with and replaces a definition in place only for a tool it first announced inline, so a changed `exec` never reaches the model; a verb turned on was callable in a cell but never declared. On that route the version names the verbs (`-web-` and one digit each), and a toggle opens a new conversation from a page.
