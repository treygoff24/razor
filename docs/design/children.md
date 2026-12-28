# Helpers

A helper (in the code a child) is a chat that another agent starts with `agent start`. It works on its brief and reports with `agent finish`, and its parent then settles it with merge or discard.

| Where | What |
| --- | --- |
| `crates/core/src/helpers.rs` | What a parent may ask of a helper, what a helper owes its parent, and what an answer means |
| `crates/server/src/tools/helper.rs` | The `agent` tool's actions for helpers: turns what was asked for into a whole act |
| `crates/server/src/run/acts.rs` | Carrying an act out, here or on a paired server |
| `crates/server/src/children/` | Git and rows: checkouts, settling, names, folders |

A parent's own state holds its unsettled helpers: name, address, the key of the present assignment, and how it stands (asked, working, resting, reported, stopped, complete). Anybody can look them up: `SELECT * FROM helpers`.

## Acts between two chats

Everything between a parent and a helper is an act with a key ([core](core.md#acts)), on one server as on two. The side that does it keeps the key and its answer in the save that did it, so asking twice does it once.

- **At once or not at all:** starting a helper, telling it more, a question, an answer. If the other server cannot be reached the act is refused and nothing was sent. If it took the act and no answer came, Razor asks what became of the key, and the call says after a minute that this is not known yet.
- **Wanted until it is done:** stopping, settling, reporting, erasing, ending cyber mode, and for a day [a note](mail.md#across-machines-the-servers-call-each-other). The call comes back at once with that, and the agent is told later how it ended. Each names the piece of work it is about by its line, so a late one cannot end the next piece.
- **What another server may say** is made anew from the few things an honest one has (`heard`): who, what, a verdict, a pause. So none can say that its words are the person's. A report is taken only from the server this chat gave that work to; any other is answered and changes nothing.
- **A one-way pair** can be asked in one direction only. The server that may call looks for reports there (`look`).
- **Unpairing** ends every act that is open there as void. Its working helpers count as stopped, open questions to it are taken back, and the chat is told. A chat asks for the same when it begins to run (`Chat::unpaired`), because its server may have been unpaired before the chat came over from before 2.0. A pair for mail alone counts as paired there, and so does any pair while `provider_only` keeps this server from reaching others.

Any agent, a helper too, can start helpers on any server its own is paired with. That server starts it in no family of its own. A start that is a copy takes the conversation along when that is not on the server that starts it ([copies](core.md#copies)).

**A server from before Razor 2.0** does not know acts and answers 404, so nothing was done there: starting, telling, stopping and settling are refused with the server to update, both ways round. `run/older.rs` is all that is kept of the old requests: a report or a pause at a plan limit still arrives and counts once, and cyber mode can be ended. An erase stays pending.

## Starting a helper

`Call::start` checks everything and works out the whole start; `Hub::birth` checks it again where the helper will live, before anything is made. The chat, its first line and its assignment are one save. The checkout is made by the helper's own runner, whenever it is missing.

**The brief** is the contract (`tools/text/child.md`), the role's text, the task it was given by number, then the brief: at most 64 KiB together, for a reviewer 256. A reviewer's or researcher's role is the file named by `[children] reviewer` or `researcher`, read at each start, else Razor's own. It stands in the first message and not in the system prompt, because `startup` is the system prompt. Startup files are those of `[children] startup` on the server where it starts, `["project"]` by default.

**A shared page.** `shared_brief` is a line of its own beside the brief, and goes to the lab before everything else, because a lab's cache matches from the front. On Claude it carries a cache mark, and the project's files in the system prompt are named by their place in the project and not by the checkout's path, so a second helper reads everything up to the end of the page from cache. A ChatGPT sign-in refuses such a mark and shares nothing between chats.

**Lines it fills in.** `@records SELECT …`, in the brief or the page, is filled in where the parent is, as the parent may read its records. `@file` and `@lines` are filled in where the helper starts, from the commit its checkout is made from, or from the folder with `in_place`. Something missing, or more than 160,000 bytes in all, refuses the start while the parent is there to mend it. A helper that is handed over gets its brief again and is told where the page is.

**What it is for.** `serves` names the person's lines the work is for. The helper gets them word for word, with what was corrected since ([ledger](ledger.md#which-words-a-piece-of-work-is-for)).

**The model** is the one named, else the first of the kind's list in `[children]` (`worker_models`, `reviewer_models`, `researcher_models`) that can run here on the parent's sign-ins, else the parent's own. A reviewer takes the first from another lab than the one whose work it reads. Another server is sent the first entry unchecked and says itself whether it can run it. The effort goes with the entry, unless it is named.

**Placement.** In git a helper gets a checkout of its own on branch `child/<id>`, at the commit the folder has now; what is not committed stays behind. `in_place`, and any helper outside git, works in the folder itself. On a paired server the folder is that server's.

**Where there is room** (`run/place.rs`). A helper with a checkout of its own that names no server may start on a paired one, unless [`[children] place`](../configuration.md#helpers-children) is off and `[sessions] background` is too. One with a `task`, a video, cyber mode or a copied conversation stays here. When this server is at least 0.7 full it asks every paired server at once how full it is (`Asked::Room`), with the kinds of machine that will do and the newest 3,000 commits of the parent's branch. Where this server's own `[children] one_way` lists repositories, one paired one way is asked about those only: it is less trusted than this one, and what it says of itself protects nothing. For the same reason no commit goes there: it takes a helper only when it already has the one it starts from and those its brief names, by a way of yours. One answers with its fullness, the folder of its main checkout and the newest of those commits it has, or says why it takes none: another kind of machine, less than 40 GB of disk or little memory, no checkout of the repository, a model it cannot run. The parent's server takes the emptiest when it is under 0.8 of its own fullness, counting the helpers it is sending to each at that moment (with `[sessions] background` on its own fullness counts as endless, so any that takes one gets it, except a Mac that a person is at, as `his` in the answer says; among those with room a Mac counts as one fuller for work that Linux can do as well, since only a Mac can build and try the apps), sends the commits that one lacks as a git pack (`Asked::Bring`), which git there clears away by itself once no branch needs them, and starts the helper there by the ordinary act, with `placed`: the commit it starts from, and the folder here that its work goes back to. Whatever fails before that act means it starts here, and the server's log names what each machine answered.

Fullness (`engine::room::full`) is the busy part of the processor, or what is ready to run for each core where that is more. The second counts only once less than a fifth of the processor is idle, and then more and more until none is. On Linux it is the load. On a Mac it is the threads that run at that moment, for a Mac's load counts what waits for a disk or a timer. Work that is on its way counts too, or a dozen helpers started at once would all go to the machine that was empty a second ago: 15 seconds from a server's answer, and four minutes from a birth, 4 cores each. Where somebody touched the keyboard or mouse in the last ten minutes it counts double and one more. A parent's server short of memory counts as full. For the flows, `RAZOR_FULL=<fullness>` says how full a server is and that it is short of nothing, and `RAZOR_KIND=<macos or linux>` what kind of machine it passes for.

A repository with submodules keeps the helper here, and so does a brief that names an existing path outside the repository, or one in it that is not committed. Paths in the parent's checkout are written as they are from its top, the lines it fills in are filled in here, and commits and branches the brief names go along.

Its parent's server fetches the helper's branch before it takes the report (`Asked::Commits`), and again before it settles, when that server first says whether anything keeps the helper's folder there, so that a merge is refused before it happens. A commit the parent made on that branch meanwhile is kept, and a merge waits until the branch has the helper's newest too, and until the parent's checkout is on another branch. The folder they go to is the one in the parent's own record of that helper (`Helper::home`), and the other server's word reaches git only as a whole commit hash, so a server that was broken into can move no other branch and write in no other repository. A merge happens in the parent's repository, of the commit that was checked; then the settle act tells the helper's server which commit was merged, and that one only takes its checkout and branch away, or refuses when it has a newer commit.

**A warm checkout.** With the checkout comes each cargo `target` that the parent has: beside the checkout's top and beside any `Cargo.toml` that git tracks, so a workspace deeper in the repository starts warm too. Each comes along on its own, all at the same time, where it is a folder of the parent's checkout, reached through no link on the way, itself or behind a link (`target -> .target.noindex` keeps Spotlight out), that marks itself as a cache, the checkout ignores that folder as a whole and the filesystem can clone files (APFS, or `FICLONE` on Linux); elsewhere nothing is copied. The copy shares its blocks with the original (on ZFS it still counts whole against a quota), is made beside the checkout, in a folder with a name of its own, while the helper is already at work, and is renamed to `target` when it is whole and has its own `CACHEDIR.TAG`, never over one that is there: a helper that builds before its copy is whole builds from nothing. The compiler's `incremental` folders stay behind, because it drops them for a checkout at another path. So do the object files (`.rcgu.o`) that each run of it on a Mac leaves behind under new names, by the thousand; nothing but a debugger reads them, at the parent's path. So does every file from after the checkout was begun: cargo goes by age, so what the helper has must be newer than any build it was not in. A file that changes or goes while it is copied stays behind too, and one that ZFS has not yet written out, which it cannot clone; cargo makes again what is missing. A crate whose folders hold the same names as the parent's, and its tracked files the same bytes, gets their age, so cargo finds the repository's own crates as fresh as they are for the parent and makes only what differs.

That age is one for the whole crate, which is all below the nearest `Cargo.toml`: the newest that any of its files and folders has. So a crate with any change since it was built is made again, whoever reads the file that changed; cargo alone knows only of the files it was told about. A folder counts because it changes when a file in it goes; only the checkout's own top folder does not, for its age changes with every file put beside the crates. Putting the copy in place ages a deeper workspace's own folder too, so a crate in that very folder is made once more for a helper's helper; leaving its age out would hide a file deleted from it. The names count because the parent may have built with a file that git does not track, which its helper does not have. A file's age is the later of when the parent's was written and when the system says it last changed (`ctime`), which no program can set back: an older file moved into place is newer than the build, though the parent's own cargo misses it. The ages are set once for all the build folders, when the first is copied: setting one is itself a change, so a second round would take every file for edited. The times that Razor itself set are listed in each `target/ages-kept`, so that a helper's helper starts warm too. The helper may already be at work while the copy is made, so a crate with a file or folder that changed since its checkout was made keeps its new age: the helper may have built it with an edit and then taken the edit back. What cargo could not see is left out of the copy, and so made again:

- **A unit whose records name the parent's folder**: cargo writes a file from outside its crate down by its full path, and would watch the parent's. So would a build script that prints one. Its `.d` list tells of a variable that holds the path (`env!("CARGO_MANIFEST_DIR")`, a test's program). That very `target` does not count.
- **A crate whose source may read outside itself in silence**: a macro that takes a whole folder or a file of the workspace (`SILENT` in `warm.rs`), or `CARGO_MANIFEST_DIR` at run time. Its files keep their new age. `warm.rs` writes those words in pieces, or `server` would be such a crate itself and made again in every checkout.

What is still missed: a macro that is not in that list and reads, without telling cargo, a file outside its crate; and a file that git does not track and both checkouts have under one name, say from a project's hook, when something reads it without telling cargo, because only its name is compared.

A crate outside the workspace that builds it is always made again, with all that uses it, because cargo names its result after its full path: `../crates/protocol` for a workspace in `desktop/`. What comes from a registry, from git or from the workspace's own folders is not.

So a crate of Razor's includes no file from outside its own folder, or every new checkout makes it again. A crate that changes often has no build script: the script watches only what it named, so its last run is older than the crate's age, and that too makes the crate again. That is why SQLite's checksum add-on is a crate beside the ledger's (`crates/checksums`). What needs the path or such a file (`scripts/install-release.sh`) gets it from `main.rs`, which costs a link. Clippy's records always name the workspace's `Cargo.toml`, so its results never come along. A `git checkout .` before any `git status` writes every file anew, because git goes by age too; that costs a build and hides nothing.

A symbolic link in the build folder stays behind, for it can lead a helper's build to files outside its checkout. A Python environment (`target/flows-venv`) stays behind whole, because its `pip` would install into the parent's; `flows.sh` makes it again. Where a build script made either, all that it made stays behind too, because cargo takes its run as done. Whatever goes wrong costs only a whole first build, and is logged. When the checkout goes before the copy is whole, the copying stops by itself and takes away what it made, and the checkout's files are deleted after that; a server that dies meanwhile leaves the folder, which goes with the chat and is not part of a saved copy of it. A settlement waits for neither: it renames the checkout, takes it out of git and deletes the files in the background.

**Reviews.** `reviews` names a helper of the parent's, or a range `target..commit`. Both ends are resolved to full commits, because a branch moves. The brief gains the range, the first 8 KiB of `REVIEW.md` at the base, and what the reviewed helper was asked, corrections included. The newest messages are whole as far as some 44,000 characters go, and the oldest, which say what the work is, as far as 20,000 go; of one over 8,000 the middle goes, and it says so. Those in between share another 20,000: short ones stay whole, and the longer ones lose as much of their middle as it takes for all to fit. When that helper is on another server, that server is asked what a person typed there (`typed_there`) and leaves out what he took back. The brief says so when it does not answer. The reviewer may not read that helper's chat, nor any chat named by `hide`, nor what its parent may not read. It reads nothing of another reviewer of the same parent.

**Tasks.** A helper started here without a `task` gets one as a part of the task its parent holds, unless it is a reviewer. So does one that was placed on another server by its room: the task stays on its parent's server, held by the helper's address until it is settled. One started on a server by name gets none, and a helper with a `task` stays here.

**Limits.** At most `[children] max` (20) helpers of one chat work at once; a tell to one that has reported counts too. A name belongs to one helper of a chat for good, settled ones included.

**Private and cyber.** A helper of a private chat is born private, and its chat starts none on another server. A cyber helper needs the person's yes to a question that names the model, the project and the reason, unless his yes was to the parent's own cyber mode. When cyber mode ends in a chat, every helper that was in it only for that reason leaves it with its next request (`Act::CyberOff`), on this server or another. Until its server has said so the parent's row has `off_unconfirmed`. One he approved by itself stays as he approved it.

## Telling it more

`agent tell`, and a note or question to a helper of one's own, joins the work it is at. To a helper that has reported or was stopped, a tell is a new piece of work with a report of its own, and so is the answer to something it had asked; a note or a question is refused, because its chat is closed, and the refusal names `agent tell`. One that rests after an error ([below](#reporting)) is not closed: a tell or a note is new work to it, and a question wakes it with the work it had. A tell can change the model, effort and speed. A merged or discarded helper takes no more.

A note between a reviewer and the helper it reviews is like one between any two agents ([mail](mail.md)): it wakes nobody, and is refused once the other has reported.

## Reporting

**`agent finish`** ends the turn in the save that takes the report, so its parent never settles a helper that is still at work. It is refused while there is something new from the person or the parent that the helper has not read: it comes with the refusal. What joins no turn, such as a program's message, does not hold it up: the report goes, and that message then has a turn of its own. A finished report from a helper with a checkout runs `[children] check` first, where one is set.

A reviewer's report needs a `verdict`. It counts for the tip the reviewer was given, unless its `commit` names another in full: a commit made since then stays unjudged. The parent's save of the report also records it as a check of that commit ([receipts](ledger.md#what-a-receipt-stands-on)).

**Without one** the core reports for it, as soon as its turn has ended and nothing it waits for is still to come: a command, a helper, an answer it asked for, a plan that resets.

| How it ended | What its parent reads |
| --- | --- |
| Done | `finished`, with its last words and a line that no report was written |
| An error, or a plan limit nothing will lift | `blocked`, the reason first, then its last words, then to tell it to try again |
| Refused | `blocked`, with a line not to try again and that Razor itself asks the person about a re-run. None of the refused turn's words |
| The person pressed Stop | `partial`. The parent hears of it and is not woken |

- A turn that only answered the person's own words reports nothing: he is reading it. That goes for one that rests after an error too.
- A stop from the parent brings no report.
- A helper that waits for the person at a plan limit tells its parent once, in a note.
- **What the person had run again** reports to the refused chat, which stays refused: the report wakes nobody there. Two notes go to the agent that gave a refused helper its work. The first says that the run began, and wakes nobody. The second says how it ended, with the line of its report, its folder and commit, and wakes that agent, since the work is now its own to carry on. Neither holds a word of the report, which could get that agent refused too. A closed agent passes both on to the one above it, and so does one that closes before it has read them: then only the second, if it has that. A note that wakes its reader waits for a server that sleeps; one that wakes nobody is dropped, so that word of the start never comes after word of the end.
- **After an error or a limit it only rests** (`child_rests`). The work is not over: the chat stays open, its own helpers and commands go on, and its checkout stays. Its parent is told once for each turn that ends so. The parent's next word sets it to work, and a report of one of its own helpers waits until then. It still owes the report of how the work ended.
- Any other report stops the helper's own working helpers and closes it. A report is at most 64 KiB; the rest is in its chat.

**Nothing left.** A helper with no unsettled helpers whose checkout has no commit and no changed file is complete with its report: the empty checkout goes, its tasks are given back, and there is nothing to settle. A settlement then answers the caller directly, even inside a script, without asking either server to act again. It can still be told more, and gets its checkout again. While a message that came as it finished still has a turn there, its folder stays, and its parent settles it. Of others the report says what is left: a branch, a folder and why it stays, tasks still open.

## Stopping and waiting

A parent's Stop ends the helper's turn, its commands and its own helpers, and nothing wakes it but new work. What it was told and has not read waits for the next tell. The person's Stop on a helper is his own: it ends as his Stop ends any turn, and it reports.

`agent wait` hands over the next report, notice or mail that does not wait ([mail](mail.md#waking-and-headers)) inside the call. The person's words, or the parent's, end it at once with nothing, because they go to the model as what they are. A message that joins no turn, such as a program's, ends it with a line that says to end the turn to read it. With nothing still to come it says so. What was asked for before it in the same reply counts as still to come, begun or not. It adds a line for each helper that waits to be settled. A restart takes a wait up again.

## Settling

`merge` needs a helper that has reported or was stopped. `discard` stops one that works first. The order is: the helper does nothing more by itself, its own helpers are discarded (their checkouts may hang on its own), then git, then the save that says so. One settlement runs at a time on a server, because two would change one repository together. A merge that lands is recorded in `landings`. Its own helpers get up to two minutes, and the wait ends sooner once each of them is settled or has been refused. When git refuses, nothing is settled and the answer says why; a helper that was at work is then stopped, and its parent is told that.

A server that was wiped still knows acts, but its ledger reports no such chat, so there is nothing to settle. A discard then frees the helper, and says that nothing was stopped or removed there. A merge is refused, and the helper stays. While that server still reads old records in, a chat it has not read yet is not missing: the act is not taken yet, and stays wanted.

When a chat closes for good, every helper it has left is discarded. An idle close, a Stop and a handover settle nothing.

**A discard writes no commit** and leaves the branch as the helper left it. Committing for it would change its branch where hooks or a merge in progress could refuse. So both decisions:

- Refuse on a tracked deletion, or a file changed both in the index and in the folder. A committed deletion is clean. The answer names one path.
- Read the whole listing before moving the first file. Skipping a deletion would silently undo it.
- Move edited and untracked files, as bytes at their paths, to `uncommitted/` in the helper's folder, over nothing that is there. Only when every move worked does `git reset --hard` run, and only a clean last look lets the checkout go.
- Refuse while git-ignored files remain. Only a folder that says of itself that it can be made again goes with the checkout: git ignores it as a whole, which it says with a slash behind the name and only of a folder that holds nothing tracked, and it is a real folder with a real `CACHEDIR.TAG` whose first 43 bytes are the [standard signature](https://bford.info/cachedir/). Cargo marks its `target` that way. There is no list of names. A merge or a discard leaves such a folder where it is, so it is never moved to `uncommitted/`, also from inside a new folder, whose files are moved one by one.

`git status` runs with the filesystem monitor off and no index refresh. An error, a warning, a malformed line or more than 64 KiB of output refuses. A move that was cut off can leave some files saved and some not; asking again looks at things as they are.

**What can be removed** is only the checkout Razor made for a helper. It stays when it has hidden files, a lock, submodules, an unfinished git operation or commits that only this folder names; when its link to the repository is broken; and when another open chat works in it, and then the answer says who.

One pass over `git ls-files -v --stage -z` gives both the flags that can hide a change and the paths of submodules. Razor checks each such path itself: even a submodule Git has not initialized can have files in it.

**Merge** goes into whatever the parent repository's folder has checked out. Git's no-overwrite flag protects ignored files in fast-forwards, not three-way merges. If the parent has ignored files, Razor checks the proposed tree's new paths, including any made by a directory rename. This preview needs Git 2.38 or later for a three-way merge and does not touch the index or checkout. It can check for ignored files even when the preview has conflicts; the real merge reports and aborts them. The branch is deleted only after its checkout is gone, and only if it still is at the commit that was merged. With that folder missing, merge is refused with the branch's name, and discard still works. A crash in between is harmless: a branch that is merged already merges to nothing.

## Git

Git is a program run to its end: at most 64 KiB of each stream is kept and the rest is read and dropped, so git never waits on a full pipe. A merge that exits 1 began here and is aborted; exit 128 is one somebody else began, and is not touched. A refusal is git's own words.

## What holds this

Flows `11-helpers`, `88-network`, `230-helper-asks`, `232-helper-gives-back`, `245-helper-page`, `254-mixed-versions`, `299-private-helper`, `314-warm-checkout` and `319-lost-server`, `328-broken-reply` and `329-rests-elsewhere`, and the crews of `razor-sim`, where every assignment reports once, an error stops nothing that a helper started, and a lost answer never starts a second helper.
