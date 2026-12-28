# Working on Razor

Read [SPEC.md](SPEC.md), [RULES.md](RULES.md), the glossary in [docs/concepts.md](docs/concepts.md#glossary) with the words used in the code in [docs/contributing.md](docs/contributing.md#words-used-in-the-code), and the design pages for the part you touch before changing code. [Find a change](docs/contributing.md#find-a-change) points to the code, its readers and the checks.

## The bar

Choose the simplest structure that meets the spec's speed and memory needs; reviewers cut every line that does not have to be there.

## Changes

Work lands on `preview`: branch from it and merge back, and keep no other long-lived branch. `main` moves only on Trey's sign-off, and releases are cut from it. Keep a change small, read your own diff, and run the flows nearest it; [docs/contributing.md](docs/contributing.md) has the commands.

Each kind of knowledge has one home: what Razor promises in SPEC.md, how a part works and why in its design page, how a person uses it in `docs/`. Change that home in the same commit as the code. A design page says what runs and marks anything else `Not built`; a design nobody has built is not yet a design page. What happened, who approved it and when goes in the commit message, never in those pages.
