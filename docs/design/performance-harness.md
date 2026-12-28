# Performance experiments

These measure a named Razor binary against another build of it, through the flows' real server and the model stand-in. They are separate from the release budget check, `scripts/perf.py` ([perf.md](perf.md)). `perf/turns.py` times ordinary turns, `perf/stream.py` streamed words until the terminal shows them, `perf/crowd.py` many chats at once, and `perf/history.py` a home with a long history. Each one's docstring and `--help` give its flags; `perf/workloads.py` holds the shapes they share.

The stand-in replays response bytes over loopback, so results describe local behaviour. They say nothing of a live provider or a network.

## Comparing candidates

- Keep every raw run, failures included. Hold the build profile, limits, filesystem and work equal on both sides, and add no background load.
- Take at least five unchanged pairs first to estimate noise. Alternate A/B and B/A with a fresh home each time.
- Declare exclusions before sampling: technical failure, incomplete or different work, the wrong binary, changed limits or filesystem, compiler processes appearing or vanishing across a pair's edges, or a load ratio above 1.5. Report excluded pairs with their reasons; never exclude a sample for its result.
- A gain counts when it is at least 3%, its paired 95% interval excludes zero, a trace or profile explains the lower cost, behaviour checks pass, and another runner reproduces it. Otherwise report it as inconclusive.
- Three experiments without a win can retire an approach, not a campaign that still has other open opportunities.

## A long history

`perf/history.py` makes a home full of made-up chats (`build`), measures a server in a copy of it (`measure`), and puts two results side by side (`compare`). Build one of the size he has and one ten times as long, and give both to the same binary.

- Look at the bytes read before the times. They are the same at any load, and what grows with the history shows there first. Only Linux counts them.
- Beside its turns it times a flush of the disk alone. Where that stalls, so does every save, and the slowest one in a hundred says nothing of Razor.
- The copy is a clone where the file system can make one, as APFS can with `cp -c`, and then costs the disk nothing. Elsewhere it is written out, and the measuring begins when that is on the disk.
- The made-up chats have no changed files, commits or questions in them.
