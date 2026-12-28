# Rules of the Razor codebase

Read this before writing a line; reviewers check against it. A new rule is Trey's to add: propose it to him in one sentence.

## Structure

1. A module exposes one small public surface and keeps the rest private. When a caller needs a second way in, deepen the module; do not widen it.
2. No abstraction before the second use. One caller, no trait; one implementation, no trait; a generic parameter earns its place by a second concrete type in the same commit.
3. Data is plain: structs and enums with public fields where the module owns the type, serialization derived where the type crosses a boundary. No builders for types with fewer than six fields; no getters over plain fields.
4. Modules talk only through their public surface. No reaching into a sibling's internals; no crate-visible escape hatch to dodge a design decision.
5. One definition per concept. A thing the codebase knows (a session id, a model name, an event) has one type in one place; a second definition is a bug.

## Errors

6. One error type per module: an enum with a variant per cause a caller can act on, and one catch-all variant carrying the underlying error and a sentence of context. Never `Result<_, String>`.
7. Every `unwrap`, `expect` and `panic!` outside the flows is a bug. Where an invariant truly cannot fail, the `expect` message names the invariant.
8. An error that reaches a person is one sentence: what failed, and what would work.

## Behaviour

9. Nothing blocks inside the loop or the terminal app's draw path: file and process I/O go through the async runtime or a thread of their own.
10. A session's history is never read to decide or to show something: its state (`now`) and what lists show (`shown`) are folded from each fact in the save that adds it, and a request is rendered from those and the lines it names.
11. Nothing unbounded in memory: every buffer, queue and in-memory log has a cap written beside it.
12. Every config key has a reader in the commit that adds it, and every key is live (re-read on change); otherwise it is not a key.
13. A behaviour switch is a config key; there are no compile-time features for behaviour.
14. Logging or telemetry added to Razor has a config key that makes it easy to turn off, so nothing collects data nobody needs.

## Names and text

15. Names are words the reader already has (`session`, `turn`, `record`, `child`). No coined names; the glossary in docs/concepts.md and the code's words in docs/contributing.md are the whole vocabulary, and a review refuses a new term.
16. No comments: the code says what it does. The only comments are those a program reads: `// SAFETY:` beside an unsafe block, a first-line shebang, and a first-line tool-version line. A workaround's outside constraint lives in its name or, where a name cannot carry it, as one line in its subsystem's design page.
17. Text a model reads (a tool description, a prompt section) is data in one place, versioned; it is never assembled from format strings scattered across modules. Razor's own wording never mentions the model's thinking or reasoning, which Claude's filter refuses as reasoning extraction; a maker's pinned prompt is the maker's.

## Size

18. A file over 800 lines or a function over 80 is a review finding unless the reviewer writes why it is the right shape.
19. No code for a future need. If the spec does not name it and a flow does not exercise it, it is not written.

## Dependencies

20. A new crate needs one sentence in the module's design page: what it replaces and why it beats writing it. The spec already lists the large ones.
21. No "utils", "common" or "helpers" modules and no wrapper crates. A shared thing has a real name and one owner.

## Tests and tooling

22. No unit tests, no mocks, no fakes of our own code. The numbered flows in `flows/` (each justified by the ledger header that opens its file) are the tests, and so is the real-model evaluation wherever a checkout has it. The core's rules are also run through random histories (`crates/sim`), on the real core and not a fake of it: made-up crews go through crashes, Stops, limits and lost answers, and after every step it is checked that nothing is lost, done twice or stranded. The core has no clock, disk or network, so that this can be done.
23. Build tooling lives in `scripts/`; nothing in the product knows the gate exists.

## Process

24. A design page says what its module does now and why, and changes in the same commit as the code.
25. Reviews subtract: a finding asks for a deletion, a merge, a rename or an answer. It blocks only when the reviewer shows it failing on the built thing.
