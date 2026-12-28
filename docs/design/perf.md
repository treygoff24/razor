# Performance budgets

`scripts/perf.py` measures Razor against the five performance limits in [SPEC section 6](../../SPEC.md#6-budgets) and exits 1 when a measurement exceeds its limit or SPEC has none for it. It reads the limits from SPEC's table rows (`| <name> | <number> ms |` or MiB), so SPEC is their one home. It runs on a quiet machine before a release, not in `scripts/gate.sh`: a shared runner's load moved medians past their limits with no change in the code. To compare one build with another, see [performance experiments](performance-harness.md).

Run it with the release profile and no overrides, as `cargo install` builds, using the flows' Python environment (`scripts/flows.sh 88` once on a fresh machine prepares it):

```text
cargo build --release
RAZOR_BIN=<target>/release/razor <target>/flows-venv/bin/python scripts/perf.py
```

Each line prints `PASS|FAIL perf <limit>: <number> <unit> (<statistic>, <lowest> to <highest>); budget <limit>`. Time limits use medians and print the range; memory is one sample.

## The workload

One run uses `flows/driver.py` with real processes and the model stand-in, on the GPT route (`gpt-6.1-sol`, code mode off), with one resident installed whose heartbeat never comes. The workload is shared with the harness in `perf/workloads.py`.

- **Long session.** 63 turns, each one `read` of a 100-line file and a 58-line answer: 10,017 transcript lines, 442 entries, 1.9 MB of them.
- **Busy session.** One `bash` call printing `seq 2000000` (15 MB) then a line every 10 ms until a stop file appears. It is working through every measurement; its load is Razor's own (output file, the 250 ms job tail, job events), not a CPU hog.
- **Order:** idle memory (twelve seconds after the last save), then ten cold starts, ten attaches, then ten measured turns of three `read` calls each on the long session. Every client quits with Ctrl-C and must exit zero with terminal modes exactly restored.

## What each clock measures

| Limit | From, to | Excludes | Statistic |
| --- | --- | --- | --- |
| Cold start to the first prompt | Just before forking bare `razor` under a 120×40 PTY, to the first whole frame showing the composer. | Starting the server (already running); creating a session; the emulator parsing the final frame. | Median of 10 |
| Draw of a 10,000-line transcript | Just before forking `razor --resume <long>`, to the first whole frame showing the last answer's last line and the composer. | Stream-draw pacing; scrolling the whole transcript. It is a viewport with the bounded history page, not 10,000 rows painted. | Median of 10 |
| Idle memory | One sample of the server process's `RssAnon`, twelve seconds after the last save, when a server at rest has given back what it had read. | File-backed pages (the binary's text, 8–12 MiB varying with the filesystem, not Razor's work), the busy job's processes. What glibc keeps of freed memory counts, because the machine gave it to Razor. | One sample |
| Overhead per tool call | Last byte of a response holding one call, to the next request's arrival. | The model's time. Includes assembling the whole ~2 MB conversation, as the Codex backend takes it. | Median of 30 |
| Overhead per turn | Client sends the input, to the first request's arrival; plus last reply byte, to `turn_end` reaching an attached client. | The model's time and the turn's calls. | Median of 10 |

The stand-in (`flows/standin.py`) stamps each request's `arrived` (headers read) and `sent` (reply's last byte) with `time.monotonic()`.

Trap: the first history page draws at once, like a key or resize; only streaming deltas keep the 83 ms pacing. When the first page waited for pacing, attach measured about 100 ms.

## Two builds against each other

A busy machine moves every number here by more than most changes do. `perf/turns.py A/razor B/razor C/razor` runs several builds at once and measures them in turns, so the noise hits each alike, and prints per call and per turn the middle, the fastest quarter, one in twenty and the slowest, and on Linux processor time, page faults and thread switches. `--disk` puts the homes on the real disk, which is where a wait for the disk shows. A program can get variables of its own: `path/razor,NAME=value`.

`perf/crowd.py` asks the other question: many agents at once. Each round so many new chats (`--agents`, 24) get their first message at the same moment and make five calls each, against a model that answers at once. It prints how long until all are done and the processor time for each request to the model. Linux only.

## What each limit catches

Scratch mutations, three release runs each, never committed:

| Mutation | Effect |
| --- | --- |
| Read and parse the whole history before every request | Per call ~4 ms, per turn ~4.6 ms, idle memory 24–27 MiB: all past their limits |
| Re-read and keep the busy job's whole output at each tail update | Idle memory ~41 MiB |
| 100 ms sleep in each busy-session tail update | No median moved |
| 200 ms block at the start of the draw function | Cold start ~212 ms, attach ~504 ms: the clocks wait for real frames |

Blocking is caught only when it is systematic or crosses sessions through shared state: with two workers, a blocked worker's tasks move to the other, and a periodic block shows only in worst samples, which are printed but not judged (they swing two to three times with other tenants' load). The product still must not block.

## Decisions

- **Scratch home in `/dev/shm`, not on disk.** On a shared disk one sync cost 0.5 or 8.5 ms depending on other tenants, so per-turn medians jumped from ~3 ms to 6–10 ms in one run in nine. A limit high enough to absorb that misses a re-read of the history; one below it fails for nothing Razor did. In memory a sync costs only Razor's code. The cost: what waiting for the disk takes is invisible here (a call has [two saves that wait](ledger.md#saving)), and is measured with `perf/turns.py --disk`; the run needs about 117 MB of `/dev/shm` (left there when a run fails, like a failed flow's scratch), and it is Linux-only.
- **GPT route, not Claude.** The GPT route is Razor's code end to end. On Claude, cold start to the first request is about 344 ms of spawning the bridge and CLI, and each warm session's CLI holds about 136 MiB; those would bury Razor's share.
- **The allocator's limits are set by hand** (`cli.rs`, Linux). A request holds the whole conversation, so each is a little larger than the last. glibc raises its limit for mapping memory to the largest piece it has seen freed, so it mapped every request anew: about 1,200 page faults a turn against 80, and half a millisecond a call. It now keeps up to 4 MB of free room per arena and maps only what is over 16 MB.
- **What a turn asks for again is kept until it changes:** a folder's settings until one of its files does (`Projects`), a model's prompt and tools until the settings, the tools, a sign-in, a key or the vault do (`Made` in `run/hands.rs`), the rules that wait for something until their folder does or ten seconds are over (`waiting` in `memory/selection.rs`), and the repository a folder is in until its `.git` or that repository's settings do, or five minutes are over (`Repo` in `run/seen.rs`).
- **A server at rest gives memory back.** Ten seconds after the last save the ledger lets go of the pages its reading connections had read, which is why the sample is taken at twelve. The connections stay open. SQLite is built to count no memory behind one lock and to give each file no pages before it needs them (`LIBSQLITE3_FLAGS` in `.cargo/config.toml`).
- **Git after a call.** A quick look at the repository removes the same variables an agent's shell omits, without clearing and rebuilding the environment. With a bare program name, changing `PATH` (even to the same value) makes Rust fork instead of using `posix_spawn` on Linux. Then every thread in the server takes page faults when it writes again.
- **Reading a chat.** SQLite can plan the same read again every time the stream number is 1 or the page size is bound. In `book::read_shown` and `Ledger::lines`, unary `+` on those integer parameters, never on the indexed column, keeps the plan. The rows and the list of withdrawn lines are still read each time.
- **Runtimes.** The server runs two worker threads; clients, the terminal included, run a current-thread runtime; `--version` runs none. Two workers keep one free when the other blocks; four cost memory without gain. This cut a third of idle anonymous memory, with no allocator tuning.
- **Connecting.** A client probes the server right after spawning it, then backs off from 1 ms to 100 ms under one 10-second timeout. The old fixed delay cost about 100 ms per start.

## Costs outside the limits

- On Claude, `sessions.idle` (default 4) is a memory setting: each warm idle Claude session holds a CLI of about 136 MiB.
- Pictures have no SPEC limit. Measured by hand: four 4096×2048 PNGs (the terminal's pixel limit) draw in about 185 ms, keys and scrolls over them stay under 3 ms at the median, and the terminal peaks near 42 MiB. The worst single image, a 4096×2048 progressive JPEG, peaked the client at about 100 MiB. Declared sizes over the caps, padded JPEGs and lossless or alpha WebP are refused before any decode. Unchanged frames over pictures write the same bytes as text and open no file.
