# Bound question approvals

A person answers a question card with plain words and a plain choice (`Approve`, `Not yet`): no hash, task number or path in the title, options, notification, transcript or task comment. A program that gates work on that answer still needs proof that the right person chose that option, directly, on the exact prompt and page offered, once. Task stores can be Git-backed and shared, so a comment file proves nothing on its own.

A question carries an optional opaque `bind`. Razor keeps it out of everything a person sees, freezes the prompt and page at ask time, lets each binding win at most once among those it remembers, and on a program's task read re-derives an `answer` object from this server's own session record. Flow 123 checks that tapped answers, not typed ones, yield task proof or a bare `/verdict`.

The trust root is the host: session records on this server, as for gates and cyber approvals. Anyone with raw write access to the host's files is out of scope.

## Asking

`bind` is allowed only on a `message` question to `parent` from a top-level session or resident, with non-empty `text` and `options`, no `plan`, and `internal` not true (so no resident can answer it for the person). It is 1–256 bytes of printable non-space ASCII. Detail fields must survive `Ask::details` unchanged, and `recommended` must be one of the options; callers send details already trimmed, since Rust and Python trim U+001C–U+001F differently. A `page` must be HTML; Folio pages are refused. On a home with named people the question must resolve to one person; on an unnamed home Razor resolves the project's task owner at ask time, records it as `owner` in the tool result, and refuses the question if there is none.

A binding is single-use in a session for as long as the session remembers it, which is until 512 more bound questions have ended there: admission checks completed and in-flight bound questions, and a refused turn never frees it. A session holds at most 256 **open** bound questions, counting in-flight calls as reservations. Closing a card releases its place, not its binding. The summary keeps the bound questions that are open and the last 512 that ended, each with its verdict and the tasks that cite it; past that the oldest that ended goes, and its verdict with it (`crates/shown/src/asks.rs`). Only membership in `questions` marks a promoted ask open; the absence of a tapped verdict does not.

The tool result records `page_sha256`, the SHA-256 of the exact bytes copied into `delivered/` while copying. Question pages are never followed after the ask (only `deliver` follows edits), so the digest matches what the person saw.

`bind` never reaches `Ask`, `AskDetail`, notifications, the card transcript, comment text or activity previews (`calls::target` skips it). Raw `/entries` streams still carry the tool call.

## Answering

A bound question accepts only a direct answer from the recipient's enrolled device: `input.direct`, no Folio tap, no resident, no replacement, and the answering person equal to the owner (named home) or no person (unnamed home). Anything else is refused before the card closes, so a wrong caller cannot spend the person's decision. A task owner who changed since the ask is found only when the verdict is read, and then there is none. A terminal on the server's own machine using the local key is not direct; it must be an enrolled device.

Openness lives in `summary.questions` alone, never in the 64-entry `departed` ring. A bound card:

- stays open when the person chats to the session, as every card does (chat addresses the session, not the card);
- closes on its first answer, withdrawal, refusal of the turn that asked it, or any session close, idle close included;
- refuses every later answer with 409 and never reopens, however many questions later evict `departed`.

A replay of the same request returns the original receipt. A tapped option, with or without `request`, records `BoundAnswer` (`option` and `choice`). An empty text answer closes the card with no verdict; an over-64-KiB text answer is refused at admission with `400` and leaves the card open. No input plugin runs on an answer to a bound question, so nothing changes its text, and admission persists `bound_text_verified: true` on non-empty direct enrolled-owner bound text answers up to 64 KiB. On a page-backed bound question (`has_page` true), folding records `BoundAsk.text = Some((entry, at))` only when `bound_text_verified` is true — zero answer text bytes are kept in `Summary` memory, and `BoundAnswer` stays tapped-option-only. On a page-less bound question, typed text closes the card with no verdict.

## Citing in a task

`task write` with an explicit `ref: n` naming a bound answer writes `answer-ref: <session> <ask> <answer>` into the quoted comment's frontmatter, after `by:` and `at:`. Only Razor writes it; the comment body stays the tapped words. `ref: 0` on a bound answer is refused, and so is a citation from another project or one whose ask is withdrawn, hidden or owned by someone else now. The locator is a pointer, never proof.

## Local reads

`GET /v1/sessions/{id}/asks/{ask}/verdict` returns the answer object below directly to this server's own key, never through a hop. No task or citation is needed. Authorization runs before query parsing, so a non-local or forwarded request returns `403` even with malformed query parameters. The query accepts only empty, `text=false`, or `text=true`; any unknown, duplicate, or invalid parameter returns `400`.

The same fold checks ask and answer visibility, the page digest and the owner's current standing on both read paths. Bare `/verdict` and task citations stay tapped-option-only: a text answer returns `404` and emits no `answer-ref:` or task `answer` proof. No verified answer means `404`, including an unanswered question, an empty text answer, a text answer on a page-less ask, or an owner who no longer holds the role. A `404` says nothing about which of these happened.

With `?text=true`, a tapped option returns the exact same option JSON (`option: <n>`, no `text` field) without reading the record file. A page-backed direct text answer reads the single committed snapshot entry via `Controller::page_view` (which serves both loaded and cold sessions without waking a cold session), enforces a 512 KiB single-entry read cap against `page.replay.remaining()`, re-checks `text_verdict_meta` and `BoundAsk::admits` against that snapshot's summary and entry (requiring `bound_text_verified`, `option: null`, `resident: None`, `replaces: None`, `has_page` with non-null `page_sha256`, and `1..=65,536` UTF-8 bytes), and returns `option: null` alongside the exact `text`.

Flow 123 exercises tapped and typed (`?text=true`) verdicts, a restart, the frozen prompt and page, a spent binding and loss of standing.

## Program reads

Only a program's read of one task or its comment pages (never lists, person reads or agent `task get`) turns a locator into `answer`. Each referenced session is looked up once through `program_summary`. A remote, missing, deleted or other-project session omits `answer`; an unreadable local record fails the read. The row gets `answer` only when all hold:

- the bound ask has an answer with that entry, and both are visible (not withdrawn, not hidden by a refused turn);
- a page, if offered, has its digest;
- a visible citation of this exact task in this project exists;
- the comment text equals the chosen option and its `by` stamp names the owner;
- the owner still holds the same standing: in `people` on a named home, or still the task owner on an unnamed one.

```json
"answer": {
  "person": "<owner id>",
  "bind": "<caller's bind>",
  "session": "<local session id>",
  "ask": 41,
  "entry": 42,
  "at": 1765588000123,
  "option": 0,
  "prompt_sha256": "<64-hex>",
  "page_sha256": "<64-hex or null>"
}
```

`person` comes from the record, never from the stamp. `at` is the original answer time, so a late recopy of an old answer keeps its old time.

## The caller's half

A stale `Approve` must never pass behind a newer `Not yet` that was never copied or was deleted from Git. Razor gives one verdict per binding; the caller does the rest:

- Hash into `bind` everything the decision covers, including the attempt, issuing server, issuing session and intended person, and accept `answer` only when `bind` and `session` match the expected ones.
- After `Not yet`, a withdrawal, a changed offer, or a card that closed without a verdict, advance the attempt (a new `bind`) before asking again.
- With `?text=true`, branch on `option` versus `text`. A text verdict proves the enrolled owner pressed Send on those exact bytes for the frozen prompt and page, not that the page's JavaScript composed them (words typed directly on the card arrive through the same POST). Parse `text` strictly against the caller's own key and schema, treat anything unparseable or unexpected as no decision (never as an approval), and compose human-readable plain lines so the app's native review sheet is a meaningful check.

Never order decisions by comment timestamps or file names.

## `prompt_sha256`

SHA-256 of the compact JSON array `[text, options, why, recommended, meanwhile, if_unanswered]`, with the four details as normalized by `Ask::details` (trimmed, absent as `null`) and `text` untrimmed. Python reproduces it with `json.dumps(..., ensure_ascii=False, separators=(",", ":"))`. For text `Approve Trey’s "job card" design?`, options `Approve`, `Not yet`, why `  Locks the "job card" layout.  `, no recommendation, meanwhile `Build waits on this.` and if_unanswered `Holds until answered.`, the digest is `9a28b78632618c86466d441f9e6b4c742e6521347f522475629667121fe9fc11`.
