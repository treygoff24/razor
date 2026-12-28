# Contributing

[Open an issue](https://github.com/treygoff24/razor/issues) to report a problem or propose a feature. The steps below are for contributors with a source checkout; [design/release.md](design/release.md) says how a build is made.

## What to read first

- [SPEC.md](../SPEC.md): what Razor must do, what was deliberately removed, its architecture and its budgets. A behaviour is in Razor because the spec names it.
- [RULES.md](../RULES.md): the rules, one line each, that every line of code keeps to. Reviews check against them.
- The vocabulary: [the glossary in Concepts](concepts.md#glossary) and the [words used in the code](#words-used-in-the-code) below. A name in neither is sent back in review; propose a new word as a line for one of them.
- [AGENTS.md](../AGENTS.md): how an agent works in this repository, which applies to people too.

## Design pages

Look under `docs/design/` by topic, not module name. Change the page with the code: what runs, its public surface, how data flows and the hard decision with what each option cost. Keep plans, dated logs and approvals out.

Propose a new module, or a change to a module's public surface, in an issue before writing code: the surface as types and function signatures, about ten lines on the data flow, and the hard decision. A structure that is wrong at the start cannot be reviewed back into shape later, and a proposal can be thrown away for free.

## Find a change

Search for the type in the checkout, then follow its writers and readers. Use the full flow stem: two files can share a number.

- **Agent rows.** Start with `agents-feed` in the checkout, [ticks](design/channels.md#rows-ticks-and-the-status-feed) even outside channels, [what lists show](design/core.md#what-lists-show) and [the API](design/api.md). A fact is folded into `shown::Summary` (`crates/shown`), the controller makes an `AgentView` of it, and the terminal's `streams.rs` reads that and `Tick`.
- **What may follow what.** The rules are in `crates/core` ([the core](design/core.md)): a `Move` in `lib.rs`, what it does in `step.rs`, the state it leaves in `fold.rs`, what should go on in `state.rs`. `crates/facts` has the types. Try a changed rule with the random histories in `crates/sim`.
- **What is kept, and who may see it.** `crates/ledger` ([the ledger](design/ledger.md)): `schema.sql` and `lookup.sql` for the tables, `views.sql` for what `razor query` shows, `seen.rs` for the one rule of who sees what.
- **A running session.** `crates/server/src/run/` carries out what the core wants ([the controller](design/controller.md)), and `routes/` speaks to each lab.
- **Helpers.** Follow [an act](design/children.md) from `tools/helper.rs` through `run/acts.rs` to `helpers.rs` in the core, then the report, settlement and claims. See `11-helpers`.
- **Withheld calls.** Follow [`NotRun`](scripting.md#withheld-calls) from the core's `step.rs` to `shown`, the digest and the recap. See `193-side-replies`.
- **Settings.** Check [configuration](configuration.md), [packs](design/packs.md) and the affected feature. For a [script tool](configuration.md#script-tools), follow `Settings` to the [offered tools](design/tools.md) and `CallBinding`.
- **Resume.** Follow [`--continue`](scripting.md#keeping-a-conversation-across-calls) from `newest` to the session list, a lookup in the ledger. Trace `--agents` and `/continue all` separately.

In a helper worktree, [run the nearest flow](#tests) in the shared checkout to reuse the build. Review against the destination branch's `REVIEW.md`, not the change's copy. The source checkout's export check is separate from [the gate](#the-gate): `python3 scripts/export.py --check HEAD`.

## Line counts

`scripts/size.py` reports each part's line count, the total and each product part's growth since the last release recorded in `scripts/size.tsv`. It counts non-blank, non-comment lines of Rust, TypeScript, JavaScript, Python, shell and Swift. A script without a suffix in a counted directory counts by the interpreter on its `#!` line. It also counts comments no program reads ([RULES](../RULES.md) 16) and tests outside `flows/`, for whoever tidies the code. It is a report: no gate runs it, and no count stops a change.

```sh
python3 scripts/size.py
```

`scripts/perf.py` measures the spec's five performance limits on Linux.

## Tests

The numbered flows in `flows/` exercise Razor through its public interfaces, usually in scratch homes with stand-ins for outside services. Terminal journeys use a pseudo-terminal and Claude journeys against a stand-in run the real Agent SDK and Claude Code. Some flows test the harness or use explicitly supplied live sign-ins. [Flows and tasks](flows-and-tasks.md) points to what each flow covers.

Run flows by number or name. Use `--list` first to see the matching files, without preparing the build, bridge packages or Python environment:

```sh
scripts/flows.sh --list 175
scripts/flows.sh 175-canvas
```

With no arguments it runs every numbered flow, as many at a time as the machine has CPUs, 32 at most; repeated selectors run each file once, and `--repeat N` runs the selection N times. `RAZOR_BIN` may name another binary under test; otherwise the command uses this checkout's debug build. The gate refuses that override; both routes require Python assertions enabled. A Linux-only flow prints the reason it skipped on macOS; the Linux gate runs it.

Each checkout uses its own Cargo target: the gate, the flows and the local installer ignore inherited target or build directory overrides, and refuse a `target` that links to a folder outside the checkout. You can share compiler results between those targets with a Cargo compiler wrapper.

Tests keep their temporary files in memory: flows on Linux in `/dev/shm`, and on a Mac flows and every test program `cargo test` builds on a disk in memory, which makes and ejects itself. A failed flow's files are copied to the drive. `scripts/memory-disk.py COMMAND` gives the disk to anything else.

The structs that nearly every task and route of the server holds (`Api`, `Inner` of the controller, `face::Server`, `Hub`) are declared inside `shared!`. rustc otherwise proves again, field by field, that the whole server is `Send` and `Sync` for each future and blocking task that holds one, which was an eighth of the work of compiling the crate. The macro has each field's type checked once. Add a field as in any struct: one that is not both fails to compile, and the error points at it. Inside the macro a field names its struct instead of writing `Self`, and rustfmt leaves the lines as you wrote them.

rustc puts all the code that drops values in one codegen unit per crate, and an edit inside an async function compiles that whole unit again, half the work of such an edit in the server. Each task Tokio runs adds about ten functions to it for every type of work. `chats::spawn` and `chats::same_caller` box what they start, so work with the same result shares them.

rustc divides a crate into codegen units and compiles only the units an edit changed. The server has about 1,475, and rustc merges the smallest by size until they fit the limit, which is 256 for a debug build. An edit that makes one function longer then regroups more than a hundred others. `Cargo.toml` gives the server 512, where real commits cost it about 30% fewer instructions; more than that makes small edits dearer, because rustc copies every unit on every build.

A worktree you make by hand on a Mac starts with a built checkout's libraries when you clone its build folder before the first build: `cp -cR ../razor/target/. target && rm -rf target/debug/incremental`. Keep the `/.`: `target` there can be a link, and without it only the link is copied. That shares the blocks and writes almost nothing. Razor does it for its helpers.

In a `child/*` helper worktree, `scripts/gate.sh --quick` checks the helper's commit in its own temporary checkout. It builds nothing and does not wait for the shared checkout. Full and `--static` gates and flow runs share the detached checkout at `~/.cache/razor/checkouts/<sha256 of the main checkout's path>`. It keeps build output and bridge packages warm between checks, but only one check can use it at a time. Use `scripts/check.py --fresh gate` (or `flows`) when you want a separate checkout for one of those runs. It starts with a cold build and removes the checkout afterwards.

Every route refuses uncommitted edits and non-ignored untracked files in the helper worktree, and a reused checkout must be clean too.

Each file has one `FLOW` line per repetition with its time, exit code and verdict (`PASS`, `FAIL` or `SKIP`). A change runs the flows nearest it, and a change that removes a feature removes that feature's flow. A new flow must be able to fail the way the product fails; prove it by breaking the code it covers and watching it fail. When a flow tests a state change on a feed, first wait out any known startup change that could discard an update a snapshot will not restore, then open the feed before causing the action, and accept the expected state from a snapshot or an update; ignore unrelated lines, and check absence or order only against a marker the flow itself causes. A change in saved-view retention, as when residents load at startup, can replace a feed's queued rows and channel patches with a fresh snapshot, and a session can publish its unchanged row again when it goes idle, so a wait on one line passes or fails by timing.

## The gate

See [the spec](../SPEC.md#7-how-it-gets-built) for path exemptions. Check which files the build embeds and which scripts the flows run, even under an exempt path. A model-facing change and a change to live settings have their own review rules even when the gate is skipped.

The gate runs, in order: DESIGN.md's colours against the terminal's theme, the table of who may call each API operation against the routes, `shellcheck`, `cargo fmt`, the bridge's type check, `cargo clippy` with warnings denied, then the debug build and every flow. The performance limits are measured on the release build at each release, by `scripts/perf.py`.

```sh
scripts/gate.sh
scripts/gate.sh --quick     # what takes seconds: the source checks, shellcheck and the format
scripts/gate.sh --static    # everything but the debug build and the flows
```

The flows need the tools they start: Rust with a C compiler, Git, Node 22.18 or later, Python 3.11 or later with `venv`, and the `openssl` command; `ffmpeg` is used if present. The first run builds the network flows' relay at the version pinned in `Cargo.lock` and installs it in `$XDG_CACHE_HOME/razor/iroh-relay-<version>-server` (default cache: `~/.cache`). Other checkouts reuse that version; old versions can be removed by hand when no flow uses them. The flows that move over from an older Razor, or go back to it, need that one too: when one of them is selected, the runner builds what is missing of 0.18.1, 0.9.1 and 0.2.0 in `~/.cache/razor-old/<version>` from its commit in this history. They are skipped only in a copy whose history lacks that commit. `RAZOR_OLD_BIN` (0.18.1) and `RAZOR_OLDER_BINS` (the other two, with a colon between) name other programs instead. The gate runs on Linux and needs `shellcheck`. The full suite needs a running systemd user manager.

## Sending a change

For a new module or a change to a module's public surface, open the proposal as an issue first, so the structure is agreed before the code. In the source repository, keep a pull request small, review your own diff before anyone else does, and say in its description which flows and checks you ran and what they showed.

A pull request is not merged as it stands. When one is accepted, a maintainer applies it with you as a co-author of the commit, and closes the pull request with a link to the release that ships it.

Unless you explicitly state otherwise, any contribution you intentionally submit for inclusion in Razor, as defined in the Apache-2.0 license, is dual-licensed under the [MIT license](../LICENSE-MIT) and the [Apache License 2.0](../LICENSE-APACHE), as Razor is, without any additional terms or conditions.

Reviews here subtract. A review comment asks for something to be deleted, merged or renamed, or asks a question; a request to add a check, a mode or a layer needs a reason the spec already gives.

## Words used in the code

These are the words the code and its reviews use beyond [the glossary in Concepts](concepts.md#glossary); together the two lists are the whole vocabulary.

### Models and the API

- **network**: the crate that connects Razor's machines over iroh: the endpoint, admission, pairing and the HTTP client that the server and the apps share.

- **vault**, **worker**, **upstream**: the two ends of a [vault pair](design/vault.md) and a destination the vault serves to a worker. `VaultPeer` identifies the calling worker; `VaultLink` is the worker's way back to its vault.
- **request**: what is sent to a model for one step, rendered from the session's lines. A **response** is one model reply on Razor's own loop: the output items of one request, saved whole once complete, or not at all.
- **native conversation**: a model path's own conversation inside a session (on the Claude path, the SDK's). A **page** starts a new one.
- **model path**: the code that talks to one kind of model: the Claude path (the SDK), the Responses loop (GPT), the Antigravity path (Gemini on a Google sign-in, through Google's `agy`), the generic loop (everyone else).
- **profile**: what one model family sees: its tool declarations, prompt register and continuation rules.
- **action**: what a tool does. A **declaration** is how a profile shows it to a model. A **transport** is the wire it travels.
- **code mode**: a profile that shows one `exec` tool running JavaScript against the tools, behind a config flag. A **cell** is one `exec` call's JavaScript run, named by an id; it may yield, and `wait` resumes it.
- **overflow**: a host rejection because a request exceeds the model's context window; Razor opens one new conversation from a page, and goes back to the one before it if the page itself is too large.
- **open log**: a channel's lines, shown to people; an agent is given a line only when the line tags it, with a bounded run of the lines before.
- **private log**: a channel's asides, written and read by people only and never given to a model.
- **talk**: the lines of a channel that people read as the conversation: a message and a reply that answers a line of the channel. The design also includes milestones, which are not yet built. Only talk is given to an agent as context.
- **who-will-act line**: the line above the composer that says, before a send, what the send will do; the send carries it, and the server refuses a send it reads differently.
- **effects task**: a channel's one task, which carries out in line order what each line does beyond being written, such as starting a thread or delivering to one.
- **receipt**: the one write that shows an effect is done, looked for before the effect is repeated.
- **heard line**: the highest line of its own channel that a thread holds; the context before a delivery is the talk after it.
- **cursor**: the id of the last entry a client has read; attaching after it replays the rest.
- **program status**: what the terminal app tells its terminal through OSC 7501 (the Program Status Protocol): the state of the attached session and of each live descendant, written only after the terminal has answered the protocol's query.
- **layout**: a view resolved by the server into ordered sections.
- **section**: a heading and its ordered session ids within a layout.
- **search index**: the word index in the ledger's own SQLite file (FTS5) over what people and agents said, and `<home>/search-meaning/`, the vectors `crates/meaning` makes for search by meaning. Both are worked out from the lines and made again if they go bad.
- **hit**: a search's answer for one conversation: its best-scoring entry, or with `session` each matching entry.

### The ledger and the core

- **fact**: one thing that became true: a line people see, or something Razor did. A **save** is the facts that became true together, and a **stream** is what a fact belongs to: a chat, a channel, the server.
- **ledger**: where a server keeps its facts ([ledger](design/ledger.md)). Its **journal** is the file each save is written to first.
- **core**: the rules that turn a request and a chat's state into facts, or a refusal. It has no clock, disk or network. What it is asked is a **move**, and what a chat asks of a server is an **act**. The **runner** carries out, for one chat, what the core says should be going on.
- **attempt**: one try at a turn, on one model and one account. A **send** is one request of it, and a **place** is where the lab's own conversation can be carried on from.
- **page**: what a new conversation opens with: what the agent wrote for itself with `handover`, and what Razor adds.
- **histories**: the random runs of the core's rules in `crates/sim`.

### Tests and checks

- **flow**: one end-to-end test script that drives the built binary against a **stand-in**, a scripted fake of a model's API.
- **gate**: the Linux checks on a candidate: build, lints, flows and source checks.
- **budget**: a number a check enforces: one of the five performance limits, measured at each release.

### How the work is organised

- **override**: an updater-owned copy of a pack skill in the Razor home, searched before its bundled copy.
- **design page**: the page that says how a built part works and why: its public surface and its hard decisions.
- **lane**: a child building one module of this repository.
