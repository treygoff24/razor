# Memory: Razor's own memory files

Razor keeps each memory as a Markdown file in the server's home (`crates/server/src/memory/`). What a person and an agent see, the folder layout, search, sharing and the rest of the behaviour are in the [memory guide](../memory.md); the nightly pass is [dreaming](../memory.md#dreaming); the task list is [tasks](../memory.md#tasks). This page holds the decisions behind the store and the traps.

## One file per memory

Every write is a temporary dotfile with a random name, `sync_all`, then one rename onto its name, so a reader or a crash sees the old file or the new one, never half. No two writes share a file and none needs a lock, and the folder is the memory a session sees: a person can read, edit, delete or add a file, and the next call sees it. One append-only log per project would make `forget` a rewrite, race a person's edits against Razor's appends, and give the person a log of events instead of their memory; one file for everything would rewrite the whole store under a lock and lose a person's edit made during a write.

**Replacing.** A write with `replaces` stages and syncs the complete new file, moves exactly the named old file into the retired tree by one rename, then publishes the staged file by another. Only one retirement rename can succeed, so of several writers replacing one memory exactly one publishes; the others are refused saying it was already replaced or retired. A crash between the renames leaves the old words retired and the new words staged, with the write also in the session's lines: nothing is lost and two versions are never current. Retiring is that move alone, so a person's hand-written words stay on disk; the person's `forget` deletes the file, since they asked for the words to be gone.

**The retired tree is separate** (`memory/retired/projects/…`), not a `retired/` folder beside each project's, because a project whose own folder is named `retired` would otherwise read its parent's retired memories as its own. Memories for every project retire inside `all/retired/`, so a shared `all` repository carries the retirement.

**Reading.** A file is opened without waiting on a pipe, and one that is not a regular file is no memory, so a named pipe cannot hang a read. At most 17 KiB is read per file. An id holding `/` names a memory only as `wiki/<page>` or `state/<session>`, each checked for its form, so no call reaches outside the folders. A link counts as what it points to: memory is not a boundary against the person's own agents, whose shells can already write anywhere the person can.

**A memory's time comes from its id**, the stamp in a ruling's, fact's or note's name, and only a file with no stamp falls back to the file's time. A fetch writes files anew, so file times made another home's old facts look "written since the last dream" and shuffled the newest-first rulings.

**What an agent noted for itself wears off.** A note without an `expires` is written with one thirty days on, and one that cites `task:<number>` in the project is retired when that task closes, whoever closes it. Facts, pages and rulings are for others and stay. A note without a date, such as one written by hand, stays until the nightly pass tidies it.

## Search without an index

Search reads the files on each call, on a blocking thread, keeping only the best results. It adds nothing to idle memory, and its cost grows with the number of memories in two folders, not with how long the server runs. A word index held in memory would hold several times the text for the server's whole life against the idle memory budget, be built by reading every file at start, and go stale at a person's first edit; noticing edits means a stat per file per query, which is most of a scan's cost anyway.

Supported: 2,000 memories in a project and 2,000 for every project. At that size a search took about 67 ms with the files in the page cache, and about 1.2 s on a cold scratch volume where every file is a disk read. The startup page opens only what it shows, so its cost follows the rulings, not the memories.

## Standing rulings

A ruling still governs other work a month from now, or carries the date a temporary preference ends; a one-off decision is a `decision:` comment on its task. The agent writes one short plain rule; Razor checks that the cited entry is the person's input or answer and copies the exact words into the file under the rule. For an answer it also cites the question, without quoting the question as the person's words. Scope follows the subject: this project, every project, or another project's folder through `project`.

- A replacement carries every predecessor's quotation and citation forward word for word. Only a new quotation must be the person's `razor:` entry; a predecessor with no quotation cannot be replaced, and its file stays untouched. A replacement without a new citation keeps the predecessors' shared expiry and refuses to merge different expiries.
- A dreaming session writes a ruling only by replacing existing rulings; it cannot originate a decision.
- Validation and staging finish before any predecessor moves to the retired tree.

**The hard decision: carry the source words in the file.** Keeping only a pointer to the entry is smaller, but sharing a memory or deleting a session would remove its evidence. Letting the model copy the quotation would make an invented quotation indistinguishable from the person's words. So Razor copies verified words at the first write and carries those immutable quotations through every replacement. The check binds the `memory` tool only: a memory file written by hand, an agent's included, is not checked, because Razor is not an authentication layer over a person's own files.

Each kind of thing has one home, which the system prompt states: the person's decisions are rulings quoted from their words; anything owed is a task; what is true about the project or the world is a fact; stories go in a journal file of the agent's own.

## A resident's own layer, and sharing between people

**The layer is selected explicitly, by the caller's record.** An always-on agent's own memory lives in `residents/<name>/` inside the project's memory folder, so it travels with the project and needs no second repository; a private agent's stands apart, in `private/memory/<name>/` in the server's home, in no git. Only its home session and threads use it, with `resident: true`, and the caller's record decides who that is (its thread's resident, or the home session's own id), never its folder; a helper never has a layer, and `all` cannot go with it. Redirecting every memory call made in a resident's folder is how a resident's to-do list came to open every session in its repository; a repository per resident would double the project's lifecycle and sync. One flag and one check per call keep ordinary writes in the project, on its one checkout, sync and nightly claim.

The project's nightly pass runs as one of the folder's residents, a different one each local day, and tidies that resident's layer with the project's. Known limits: the pass still digests every non-dream session in the project, other residents' threads included (it leaves out their own-layer calls and state writes); a project placed at `<root>/residents/<name>` is the same folder as that resident's layer; and a `query` for a session's lines can return a logged own-layer `get` result.

**Authorship.** A shared change is committed as the person, from `user.name` and `user.email` in the project's checkout, passed to each committing git command; with either unset a shared write is refused before anything changes. A ruling's owner is the author of the commit that added its file, read with `git log --no-renames --diff-filter=A`. No renames matters: a replacement holds its predecessor's words, and git would otherwise pair the two files and credit the replacement to the original author. Every retirement and replacement goes through one function, which refuses another person's ruling.

For startup, Razor keeps one Git history result (at most 64 KiB of Git output), keyed by the memory folder and its commit. The walk names that commit so a concurrent update cannot put the wrong history under the key. Each page reads the current checkout identity once for both shared rulings and questions for that person. A page without shared project memory skips the lookup if there is no task folder or the reader gets no questions. It still reads the current memory files. Writes check authorship separately.

**Settling.** A new ruling citing the person may name other people's rulings in `settles`, a header carried forward through replacements like `cites`. A settled ruling shows as set aside, and its owner's page asks once per ruling: yes retires it, no replaces it with a fresh copy whose new id no `settles` names, so it stands again. Nothing is stored about the question itself.

**Joining.** The first startup page of a git project naming neither remote, and not declined, starts one background `git ls-remote origin refs/razor/memory refs/razor/tasks`, at most once per project and 256 projects per server run; the start path never waits on it. A populated local store with no history in common with a populated remote keeps its own files; the check runs after fetch and before staging, committing or rebasing.

**A question for a person** is a task header, `for:`, matched against the checkout's git identity or a person's commits to the shared list. There is no assignee model and no inbox: who a person is stays the one identity rule of shared commits.

**Remotes off.** `[memory] remote = false` and `[tasks] remote = false` in the person's own settings are read by the one place a project's remotes are resolved, so no caller sees a remote, and nothing fetches, pushes, probes for a join or claims a night across servers.

## Store locks

Each task store has one mutex keyed by its folder; a write or refresh holds it until its git work finishes, then releases it before sending notes to the controller. Tasks and memory have separate checkouts, so a slow task store blocks neither another project's tasks nor memory. Memory has one mutex for all projects' folders, until those are isolated, and one for every-project memory; an unshared memory read takes none. One separate mutex prevents overlapping background scans; a scan only tries each store's mutex, a busy store waits for the next scan with its claim recovery still owed, and the scan releases every store before delivering notes or releasing claims.

A push that somebody else's came before (`[rejected]`, or `cannot lock ref` when the two meet at the remote) wrote nothing, so the write is undone here, fetched again and made on what is there now: up to twelve times, with a random pause between them, at first 0.1 to 0.3 seconds and in the end 0.8 to 2.4, or those who met would only meet again. Only then is it refused. A push whose outcome is not known is never tried again.

A git step that fails on `.git/index.lock` removes the lock and retries once only when the lock is over ten minutes old, five times the longest local step. A younger lock stays, and the refusal gives its removal command and how to check for an outside git first.

Shared memory refuses a directory outside `state`, `wiki`, `residents` and `.git` at the top, or any directory inside `state` or `wiki`, before git runs, under the memory lock. The refusal leaves existing files and remote history untouched, and goes when project memory folders are isolated. A nested project under `state`, `wiki` or `residents` stays indistinguishable from the parent's own files.
