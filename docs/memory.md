# Memory

Each project has a memory that outlasts its sessions, so a new session starts knowing where the work stands and what you decided. Razor keeps it in plain Markdown files in its home, one file per memory, which you can read, edit and delete like any other file. It also keeps the project's tasks, the work still to do (see [Tasks](#tasks)).

## What a session starts with

A new session sees the project's nightly summary, then dated closing entries, newest last. The whole section fits in 3,000 bytes. The summary fits in 1,200 bytes. Each closing entry can store up to 16 KiB; startup shows up to 400 bytes per entry, ending the excerpt at the last whole word that fits, and pointing to the full entry. On a busy day Razor shows the newest entries that fit and how many earlier entries are still pending. Read them with `memory get state/entries`; follow `next` for more. Closing entries stay until dreaming folds them into the summary. An existing state note serves as the first summary and remains readable in full with `memory get state`.

Below the project state come your standing rulings, the project's glossary, wiki pages, recent or matching facts and notes, and the session's tasks. A helper's page leaves out the project state and the tasks it does not hold, and gives under each task it holds that task's description, cut at 4 KiB, with word that its comments, decisions included, are read with `task get`; its brief carries its work. A scheduled run can name its own startup list ([always-on agents](always-on-agents.md)).

Nothing else is added to a session's context by itself. During the work, agents search memory, read a memory whole, and write new ones with their `memory` tool, whenever you say "remember this" or they find something worth keeping.

## What is kept

| Kind | What it is |
| --- | --- |
| project state | A nightly summary plus what sessions finished, what is left, and what the next session needs |
| ruling | A rule that will still govern other work a month from now, or a temporary preference with an end date, citing your message |
| fact | Something true about the project or the world that later sessions should know, with its source: where the agent found it, or your message that states it |
| note | What an agent wants to remember for its work, optionally with a one-line description. It goes after thirty days, or when a task it cites closes |
| wiki page | Lasting knowledge filed by dreaming, with sources and a description saying when to read it |

A memory belongs to its project, or to every project when the agent writes it that way. A rule about one thing, such as a folder, a skill, a tool or a kind of helper, stays off the startup page and is shown once in a conversation as the agent comes to that thing; one line at the start says how many wait like that. Rulings, notes and facts the agent found can carry an `expires` date (`YYYY-MM-DD`) and move into the retired folder when next listed or searched after that date. A one-off decision goes in a `decision:` comment on its task and stays off the startup page. A bug report becomes a task, and a one-session instruction stays in that session.

## How your decisions become rulings

A ruling can only come from you. The agent writes one short plain rule and cites the message of yours, or your answer to a question, that it comes from. Razor checks that the cited entry holds your words and copies them into the ruling file under the rule. An answer also keeps a citation to the question it answered. It never attaches the agent's previous reply as a question. Several rulings may cite the same message.

For example, when you decide that every merge waits for the tests, the startup page shows that rule. Reading it whole shows your original message, even if the session has since been deleted or the memory has reached another machine. A ruling file from before this form shows its `agent's reading:` line as the rule. It cannot be rewritten, only retired and written anew from your words.

A rewrite keeps all original citations and quotations; a rewrite without new words from you also keeps the expiry. Dreaming may merge or refine rules with the same expiry. It retires a one-off decision when the work has shipped. For a decision that belongs on an open task, it first records the ruling id on that task, with your exact words and sources if the task store is local, then retires the original ruling. For a real contradiction between your rulings, it writes a task for you. The day agent applies your answer, citing your message, then comments and closes the task.

Scope follows the subject of a ruling. The memory and task tools accept a `project` folder, absolute or relative to the session, to read or write another project's memory or tasks. Without it they use the session's project; `all` means every project and cannot go with `project`. A missing folder or a file is refused. An existing folder outside git is its own project, just as for a session.

A helper (a child) may save a new fact, with `cites`, or note in the project of the folder it was started in. An absent kind means note; descriptions are optional. It cannot replace or retire memory, write rulings, state or pages, or write with `all` or `project`. Facts and notes drop invalid citations and keep the first 32 valid ones; the answer names any dropped citations. Size, secret, destination and storage checks still apply.

## Facts you state

A ruling tells agents what to do; a fact records what is true. A fact the agent found names at least one valid citation in `cites`, which says where it was found rather than proving it; without one it is saved as a note. When you state a fact, the agent writes it citing your message, and Razor keeps your words in the file under the fact and adds a `stated-by:` line naming that message. Such a fact has no expiry, and only your own words change it: replacing it, turning it into another kind of memory or retiring it needs the agent to cite a message of yours asking for that, so the nightly pass leaves it alone. On shared memory without configured people, only the person whose commit added it can have it changed. You can still edit or delete the file yourself.

## An always-on agent's own memory

An always-on agent working in a project keeps its own memory beside the project's: its own state note, rulings, facts, notes and pages, in `residents/<name>/` inside the project's memory folder. Its home session and threads start with the project's page and then their own, under headings with the agent's name; any other session in the folder sees the project's page alone. The agent reads and writes its own memory with the memory tool's `resident: true`, which only its own home session and threads may use, in its own project. Several agents can share one project folder, each with its own memory. A state write from its home session updates only its own state note, not the project summary. The note can store up to 16 KiB; startup shows up to 1,500 bytes, shortening it the same way as a closing entry and pointing to the full note. A thread sends the home session a note of what to keep; top-level sessions closing in the folder add project closing entries. Only [dreaming](#dreaming) replaces the project summary, either on its nightly schedule or when you run `razor dream`. A task can be tagged with the agent's name: it stays in the project's list but off other sessions' pages.

What goes where follows one question: would another agent working in this repository do better knowing it? Then it belongs to the project. Only knowledge about how the agent does its own job belongs in its own memory, and instructions meant only for the agent belong in its startup files. The project's nightly dream runs as one of the folder's agents each night, in turn, and tidies that agent's memory with the project's, moving what was filed in the wrong place. Each night's pass reads the project's sessions for all of them, so an agent's own pass sees only what arrived since the last one.

## Keys and secrets

A memory write is refused, before any file changes, when its text holds what looks like an API key (a word starting with a known key prefix, such as `sk-`, `ghp_` or `AKIA`, and at least 16 more key characters) or a PEM private-key block, a ruling's quoted words included. The refusal never repeats the key. Keep only where the secret is stored. Dreaming retires an older memory holding a key and reports it so the key can be rotated.

## Where the files are

Memories for one project are in `~/.razor/memory/projects/`, followed by the project folder's own path; memories for every project are in `~/.razor/memory/all/`:

```text
~/.razor/memory/
  all/
    fact-20261101-203800-0a1b2c3d.md
  projects/home/you/code/app/
    state.md
    state/20261102-081500-77aa.md
    ruling-20261101-204512-9f3e11c0.md
    note-20261102-081500-77aa0b12.md
```

The project is the repository's main checkout, so a helper working in its own worktree shares its parent's memory; outside git, it is the folder the session started in. A session records its project root when it starts, so dreaming can still find its project after a worktree is removed. Older sessions resolve their folder when discovery runs. Starting a session in a missing folder is refused. A memory's file name says its kind and when it was written, and its id is the name without `.md`. Each file starts with a short header (the entry that wrote it, any expiry date, a fact's or note's description, and a ruling's kind, reason and end condition) between `---` lines, then the text, and under a ruling your words:

```text
---
source: razor:20261101-203800-b659:l-14
kind: default
why: A broken merge stops everyone.
cites: razor:20261101-203800-b659:l-11
cites: razor:20261101-203800-b659:l-12
---
Every merge waits for the tests.

razor:20261101-203800-b659:l-12
> yes
```

You can edit a file, delete it, or add your own; any other `.md` file is a note, and the next memory call sees the change. A link counts as the file or folder it points to, so a project's memory folder can be a link to a folder you keep elsewhere, such as in a repository of your own. Each session replaces only its own closing entry, `state/<session>.md`; dreaming writes the summary, `state.md`. If you move a project to another folder, move its memory folder and its [tasks folder](#tasks) to match. With `RAZOR_HOME` set, the memory folder is `$RAZOR_HOME/memory`.

## Retired and deleted memories

A retired memory is one no longer in use but kept on disk: when an agent replaces or retires a memory, Razor moves its file to the same place under `~/.razor/memory/retired/`, such as `retired/projects/home/you/code/app/ruling-20261101-204512-9f3e11c0.md`. Memories for every project are the exception: they retire to `~/.razor/memory/all/retired/`, inside their own folder, so when [`all_remote`](#memories-for-every-project) shares them every home sees the retirement. Search, reading a memory and the startup page never look in either folder.

A memory past its `expires` date is hidden at once. Plain files move into the retired folder as a read passes them; a shared store keeps them where they are until its next write or nightly pass moves them, so reading never changes shared files.

- Retired: out of use, still on disk. To bring one back, move its file back to the same place outside `retired/`.
- Deleted: gone for good, whether you delete the file yourself or, for an always-on agent's memory, a client deletes it through the server's API.

## How agents search memory

Search matches the query's words as whole words, ignoring case, in a memory's text, in the `scope` of rulings and project facts and notes, and in what a rule waits for, but not in descriptions. Results are ranked by how many of the query's words each memory holds; among memories that hold the same number, the newest comes first. Newest here and on the startup page goes by the time in a ruling's, fact's or note's file name, so a memory fetched from another machine keeps its place; a file with no time in its name goes by when it last changed on disk. A search returns 8 results unless the agent asks for up to 20. Search reads the files each time and holds nothing in memory between calls. It was measured with 2,000 memories in a project and 2,000 for every project; past that, each search takes longer, because it reads every file, but there is no limit.

## Wiki pages

Dreaming keeps durable knowledge in `wiki/` under the project's memory folder, or `all/wiki/` for knowledge shared by every project. Each page has a `name`, a one-line `description` saying when to read it, and a `checked` date. The startup page lists these headers first, followed by unscoped facts and notes written since the last dream and matching scoped ones. Search and get include pages, whose ids are `wiki/<name>`.

A project fact or note with a comma-separated `scope` can appear even after a dream if a phrase matches consecutive words (ignoring case and punctuation) in the opening top-level mail, explicit program input or a single held task title. Sessions opened by helper briefs, schedules, watches or generated program hints check only held titles; sessions opened by your own message skip scoped facts and notes.

Only dreaming writes pages through the memory tool, at most 200 pages in each wiki and 16 KiB per page. Pages cite the original sources and link with `[[name]]`. A filed fact is retired after its knowledge reaches a page. Conflicting claims remain visible with their sources; replaced values keep a dated history.

### The glossary

The wiki page `glossary` holds the terms a project's memory uses that a new reader would not know, one to a line, as `- term: meaning`. Every session starts with it: up to twelve lines in 1,200 bytes, shown above the list of pages and taken out of that list's 24 lines and 2,400 bytes, so the page grows no longer; a longer glossary says how many more lines `memory get` reads, and an empty one takes no room. Dreaming keeps it. An agent that coins a term uses plain words instead, or defines the term in a note (`term: meaning`), which is on every startup page at once and which dreaming moves into the glossary; dreaming rewords a memory that coins a term it does not need, and adds a line for a term inside a ruling, which it cannot reword.

You can write `wiki/_instructions.md` to say what matters for a project. Dreaming reads it first and cannot change it. The file stays yours to edit.

## Sources

Facts and notes can name their sources with `cites`: session entries as `razor:<session>:l-<entry>`, code or design as `file:<path>@<commit>`, cached references as `ref:<path>`, fetched pages as `url:<url> <date>`, and obligations as `task:<number>`. Each citation is a header line beside `source`, which still names the entry that wrote the memory. Rulings continue to quote your words from the record.

For the nightly pass, Razor checks code citations against main and live branches. They are on main, changed since the cited commit, awaiting merge on a branch, or discarded. Discarding a helper counts even while its branch remains on disk. A missing cached reference is listed too.

## Dreaming

At 03:00, Razor starts one fresh dreaming session for each project whose sessions changed since its last pass, finishing each project before starting the next. Automatic discovery skips missing project roots and roots under the system temp directory, `/tmp`, `/var/tmp`, `$XDG_RUNTIME_DIR`, or the user cache directory (`$XDG_CACHE_HOME`, otherwise `~/.cache`). It also skips a project where only programs have started sessions since its last pass, such as a test's folder, unless a paired server has unread sessions of the same project. The first project that starts also tidies the memories shared by every project on that server; the remaining dreams list only their own project's memories. A restart during the night can repeat that shared tidy. A resident's project uses a fresh run; other projects get a top-level session named `dream · <date>`. A dreaming session closes at the end of a turn that leaves no input unanswered, including a turn opened by your answer. The pass uses the server's default model and effort, with `[memory] model` overriding the model and `[memory] night` changing the local time. These two settings belong in your own file or a pack, never in a project. Dreaming cannot use Gemini through Antigravity; set `[memory] model` to `google/<id>` with an API key, or choose another model. Set `night = false` to turn dreaming off, including manual runs.

A server with no read mark starts with its previous seven days. Once it has a mark, unread sessions stay eligible even after a missed week. Dreaming reads the project's recent session digests, its memory contents and changed source citations. It checks claims, files knowledge into wiki pages, folds closing entries into a summary of what is in flight, what landed and what is stuck, using tasks and recent sessions too; it then looks for repeated failures and questions, and prunes what no longer helps. It can read files, query the ledger, load skills, read status, and use memory and tasks. It has no messages, shell or file-writing tools. Memory permits ruling rewrites only as replacements of existing rulings, carrying forward all original quotations and citations; dreaming cannot originate a ruling. Each rewrite works from your original words, preserving the meaning of every ruling that still applies, and each night it checks new rules against their sources.

The dream's input lists current rulings by their rule line and id, including old-form and expiring files: up to 200 lines in 16 KiB, or less to leave room for sessions, with a count of the rest. It reads the original words with `memory get`. Only the first nightly pass includes every-project rulings; a manual pass lists only the project's. Dreaming writes a task for each real contradiction between your rulings, addressed to your checkout’s git identity. Without a git identity, it writes no contradiction task and says so in its closing reply. A day agent receives your answer, applies it to the conflicting rulings citing your message, then comments and closes the task. After changing rulings it leaves one project note: how many it merged, retired and reworded, with the affected ids and a citation to its session. The note expires after seven days and appears on the next session's startup page. A pass that changed none leaves no summary note. Its closing reply gives those counts alongside memories read, corrected and filed, and repeated rulings.

Run `razor dream [folder]` to start a project's pass now and print its session id. The folder defaults to the current folder. A manual run tidies only that project, can explicitly target an existing temporary folder, and refuses a missing folder before claiming a pass. With dreaming off, the command prints that it is off and starts no session. A stamp written before the start prevents a crash from repeating that night's pass; only a pass that closes Done marks its included sessions read. It takes the oldest unread sessions that fit with digests, leaving the rest eligible for later nights. An automatic pass with no session evidence does not claim the night; a manual pass still runs.

## Several machines

Each Razor home keeps its own memory unless a project names `[memory] remote` in `.razor/config.local.toml`. As with tasks, this may name a checkout remote, a git URL or a path. The project's memory folder becomes a checkout whose commits travel only as `refs/razor/memory`, independently of tasks and source branches. Memories for every project under `all/` stay local unless your own settings name `[memory] all_remote` ([below](#memories-for-every-project)).

Writes, replacements and retirements are fetched, applied and pushed before they answer; a raced push retries against the remote's latest files. Replacing or retiring a memory already replaced elsewhere is refused. Replacements keep their scope: `all` must match the original memory. Reads keep working on the last fetched files while the remote is unavailable; writes are refused until it returns. Edits you make by hand are committed and rebased onto the remote’s files; a conflict refuses the call until you resolve it.

A shared project has one pass a night among a person's homes that can reach each other; a home none of them reaches runs its own. An unread session stays eligible until a pass that includes it closes Done. Different servers can offer it again. The first of your [paired servers](machines.md) to claim the night, through the same push, reads your sessions of the project from every one of them that answers; the others skip that night. A project is the same on two servers when their memory folders share a history, whatever its path on each. The stamp `.dream` in the project's memory keeps a line for each server: when its night was last claimed and how far its sessions are read. The first claim for a server without a read mark starts with the previous seven days on that server's clock. A Done close advances each server only through the sessions it included. A damaged local record is logged and bypassed, and a record with no entries for a digest is bypassed silently. Other digest failures stop that server’s progress at the failure. An unavailable server keeps its read mark. When one of your servers has an always-on agent in the project, the others leave the night to it, since only its pass tidies that agent's own memory; they run the pass themselves when it does not answer. A pass never reads another person's sessions: their own servers run their own pass.

```toml
[memory]
remote = "ssh://git@git.example.com/you/app.git"
```

A home whose memory or tasks folder already has its own files and a different history keeps that folder local and gives a warning on the startup page: to line it up by hand, move it aside, make a call to take the shared files, then copy back memories under unused names or recreate tasks with the task tool.

Only the project's private settings may name a remote. Choose a repository whose readers may see the project's memory. With no remote named, the memory folder remains plain files.

A home that must never touch shared stores, such as a demo or throwaway server, sets `[memory] remote = false` in your own file or a pack: every project's memory there stays plain files, whatever its own settings name. Nothing is fetched or pushed, a folder that was already a checkout is left as it is, no startup page offers to join, and the nightly pass claims no night across servers. `[tasks] remote = false` does the same for tasks.

### Memories for every project

To keep one set of memories for every project across your own servers, name a repository for them in your own file or a pack:

```toml
[memory]
all_remote = "ssh://git@git.example.com/you/memory.git"
```

It takes a Git URL or an absolute path, never a checkout's remote name, and a project's own settings may not set it. `~/.razor/memory/all/` becomes a checkout whose commits travel only as `refs/razor/all`, with its own lock beside the project's: a write takes the project's lock, then this one, so two writes on one server wait their turn, and a raced push from another server retries against the latest files. Each commit is authored as this machine's person, from git's global `user.name` and `user.email`; until both are set, a write for every project is refused and nothing changes. All of them are one person's, so any of your servers may retire or replace any ruling there, whichever git identity each uses; a stated fact still changes only on a fresh citation of your words.

The first server to share publishes its `memory/all` once (a one-time step that merges what each home already holds); every other server joins only a repository that already has `refs/razor/all`, and a home whose `all/` folder has files of its own outside that history keeps them and syncs nothing until you move the folder aside. The repository it joined is recorded inside `all/.git`; if `all_remote` later names another one, nothing for every project syncs or changes until you move `memory/all` aside to rejoin. `all_remote = false` in your own file turns a pack's setting off.

This is for one person's servers. A server whose settings name `[people]` refuses `all_remote`, and while settings have errors, memory for every project stops syncing and changing until they are fixed, whether or not they name `all_remote`.

### Sharing with other people

Each shared change, to memory or tasks, is committed as you: with `user.name` and `user.email` as git reads them in the project's checkout. Until both are set, a shared write is refused and nothing changes; a project that shares nothing never needs them. The author of the commit that added a ruling is its owner. In a shared project each ruling someone else added ends with their name on the startup page, one without a name is yours, and only the owner can retire or replace it, dreaming included. When people disagree, each records their own ruling, both show, and each person's agents follow their own person's.

To record an agreement, write it as a new ruling citing your words, with your old ruling in `replaces` and the other person's ruling ids in `settles`. Leave out `expires`: a one-off ruling cannot set aside a standing one. Those rulings are set aside at once, and everyone follows the agreement. When the other person next opens the project, their page asks them about each of their rulings set aside: yes retires it; no replaces it with a fresh copy, which stands again. Other work goes on meanwhile.

A repository you cloned may already share memory or tasks on its origin. Once per project, in the background and never while a session starts, Razor asks the origin; when it holds either, a later startup page asks you whether to join. Yes sets both remotes to `origin` in `.razor/config.local.toml`; no sets `[memory] join = false` there, so you are not asked again. Nothing is shared until you say yes. A page asks at most five such questions, then counts the rest.

Until project memory folders are isolated, shared memory refuses a directory outside its defined structure: at the top, any directory besides `state`, `wiki`, `residents` and `.git`, and inside `state` or `wiki`, any directory. The refusal names it: move it out of the project's memory folder, or remove `[memory] remote` from `.razor/config.local.toml` to keep the memory local. This check runs before every shared change and refresh, so a folder added after sharing also stops the next push. It does not remove anything already pushed. A nested project under `state`, `wiki` or `residents` can be indistinguishable from the parent's own files and remains a limit.

## Tasks

Each task store serializes its own writes; a slow write in one project leaves other projects' task stores available.

A [program's own key](scripting.md#give-a-local-program-access-to-one-projects-tasks) can note tasks, file and close parts, and replace blockers in one project. Its task, close and comment stamps start with `program:<name>`, never a person or session id. A program's close puts the work up for the person's review, not acceptance.

A project's tasks are the work still to do: each has a number, a title, a description and a priority (0, most urgent, to 4), and may have a parent task, tasks blocking it and a claim. Agents keep them with their `task` tool; lists default to all open work, including claimed, blocked and parent tasks, and can filter open or closed. A **goal** is something a person asked for: a task with no parent that a person filed, or that an agent filed citing their words with `ref`. Its title is a short name and the person's words are its first comment. Work an agent finds on its own is a **loose task**: one filed with no parent and no claim, or with `parent: 0` and no `ref`, which records the task the agent held as `found:` when it held one. A loose task shows on no startup page but its holder's. File other work, including promises, under its goal or the part it serves. Put a real outside deadline in the title; use a schedule for work that must run on a date.

The `task` tool lists 50 rows at a time. To look up 1 to 50 task numbers, use `ids`, which passes over the filters: open and closed tasks appear once in the order asked, with unknown numbers in `missing`. If `more` is nonzero, repeat the same search and filter with `offset` set to the number of rows already read. Use `parent` to list direct parts (`0` lists the tasks with no parent, goals and loose tasks) and `created_here: true` to list tasks this session filed. Closing a task with open parts names them in the reply. Closing the last open part of a goal says to report what was done so the person can accept it. An agent can record your yes after filing with `ref`: the entry number in this chat (0 for your latest), or `"SESSION:ENTRY"` in another chat it can read on this server.

You can let an always-on agent accept your internal goals for you. Give it a standing ruling with a confirmed scope item like `accept goals: ember`, where `ember` is its id. The agent must cite your message and use `confirm: ["scope"]` when saving the ruling; a draft does not count. That agent or one of its threads can then name the ruling id in `ruling` when closing a goal. The close says who accepted for whom and names the ruling. You can reopen the goal, and retiring the ruling ends the permission. To keep a project's goals yours alone to accept, put `client = true` under `[tasks]` in the project's `.razor/config.toml`.

- A **claim** says which session is on a task and sets its headline to the task title. The header records the time in UTC to the millisecond as `claimed-at:`. Task lists and reads show `claimed_at`.

  A session releases its own claims on `/done` or `/quit`. A parent can start a helper on a task in the helper's project on its server. When the helper completes or gives up a clean checkout at report time, or its parent settles it, the report becomes a comment on tasks it still holds and those claims end. Settlement closes no task: whoever verifies the work closes it.

  When a parent closes, Razor tries to discard each unsettled helper. Success releases its claims even if another session may be using the checkout and Razor leaves the folder and branch in place. If the owner is unreachable or [settlement is refused](concepts.md#helpers-and-merging-or-discarding-their-work), that attempt leaves the helper unsettled and its claims held. The parent gets a notice and Razor continues with the others. Idle close keeps helpers available.

  After a server start or a failed release, claim recovery can release a helper's claims if it can trace the helper to a closed top-level session on that server. This does not settle the helper or remove its checkout.

  Helpers can read tasks, claim available work and comment, closed tasks included. They may release or close only claims they hold, or claim and close in one write, and name every task they closed in their report. If the helper's server was out of reach when the parent closed, reopening the parent and closing it again retries the discard, or the person can release the claim.
- Search before filing and comment on an existing task for the same work. A new task records its creator. Set `parent` explicitly or let it use the task you most recently claimed in the project. With no claim and no parent, the task is loose; `parent: 0` with `ref` files the person's ask as a goal.
- When a claim on an open task ends without closing it (the holder's own release, a close-out, a settlement, a discard or a recovery), the task's header records `released:` with the time and `report` when a report or comment came with it, else `none`. A new claim or a reopen clears it. A session closed with `/done` passes its closing reply as that report, and its closing turn lists the open parts its session and helpers filed or hold, to close, move or explain.
- A worker or researcher started without a task in its parent's project gets a part filed for it under the parent's latest claim, titled with the brief's first sentence, so its claim and report land there. No part is filed for a reviewer, when the parent holds no claim in that project, or when that claim is below a goal's direct parts.
- Ask a top-level agent to reopen a task with `task write`, its id, and `reopen: true`. A helper can also reopen a task closed by one of its direct helpers. Reopening returns it to the open list without a claim. If an ancestor is closed, the tool names it so someone with permission can reopen it or move the part. On a paired server with a separate task store, ask an agent on that server.
- A task may carry `resident:` with an always-on agent's name; the task stays in the list, and only that agent's sessions see it on their startup page.
- When a task closes, its header records `closed:` with the date, the time with its offset from UTC, and the reason, and `closed-by:` with the closing session's id, server id, name and machine, in a claim's form. A settlement's report comment names the helper. Older closed tasks may have no `closed-by:` line.
- Razor writes a task's progress itself. With a helper's report comment it writes the header `progress:` with `reported`, the report's time in UTC, its status (`finished`, `partial` or `blocked`) and, when the helper committed on its branch, that branch's commit as it stood at the report, after the check. A report carrying a reviewer's verdict writes `reviewed`, its time, the verdict (`pass` or `block`) and any commit it judged in their place. A later report replaces it. Lists and a task's own read add `landed`, worked out at each read and never stored: `landed` when the commit (for a verdict, the judged one) is on `main` in the project's checkout, `not yet` when it is not, and `unknown` when the checkout cannot tell: it lacks the commit, `main`, or a commit between them, as a shallow clone can. A landed row also has `installed`, `true` when the commit is in the build the server runs and `false` when it is not, or no `installed` when the server does not know its build or the checkout cannot tell, as when it lacks the build in a project other than Razor or lacks a commit between the two. On a shared list the commit, status and time are visible to everyone who reads the task remote, collaborators included.

The iPhone, iPad and Mac apps show the person's goals on their Goals screen: open goals and those closed in the last 14 days, by project or by state, in the person's order, with a Later shelf and a drawer of loose tasks. Razor works out each goal's state at each read, from the goal, its parts and the sessions holding them; the first that fits wins:

- **Done** or **Dropped**: the goal is closed, Dropped when the person dropped it.
- **Later**: the person put it on the Later shelf.
- **Needs you**: a session holding the goal or one of its open parts has a question open to a person.
- **Working**: such a session is in a turn, or its last turn ended under an hour ago.
- **Left in flight**: the goal or an open part was released with no report, or its holder's server says the session is closed.
- **To review**: every open part is delivered (closed, reported finished, or its commit landed) and at least one part is, or, with no parts, the goal was released with a report.
- **Gone quiet**: something happened on it once: a claim, a release, a report, or a part an agent filed or closed.
- **Not started**: nothing has.

The person accepts a goal as done, drops it, moves it up or down, puts it on the Later shelf or takes it off, makes a loose task a goal, or moves a task under another; sending a goal back is a new part carrying their words. Apps read goals with the server's `goals` read ([Scripting](scripting.md#session-routes)).

You see a project's tasks in the terminal app, read-only; to change one, tell an agent.

- The status pane's TASKS section shows the project of the session on screen: the tasks that session holds, then the rest by priority and number, three at first, with `▸ N more · ✓ k done this session` under them. Clicking that line lists every open task, fifteen to a page, then the ones this session closed.
- `/tasks` lists the same tasks grouped under headings: held by this session, open, in progress, blocked, and done this session. A click on a task, or `/tasks <number>`, opens its card: state, claim, priority, the tasks blocking it, its parts, its description and its newest comments. Esc goes back to the list.
- Both follow changes as they land, from any session or machine sharing the list; programs read the same lists through the API ([Scripting](scripting.md#the-local-api)).

Each project's tasks are one folder in `~/.razor/tasks/`: a folder for each part of the project's path (with `%` written `%25`), then a folder named `%`, so a nested project's tasks never sit inside its parent's. An open task is `<number>.md`; a closed one moves to `closed/`; comments are files under `comments/<number>/`:

```text
~/.razor/tasks/home/you/code/app/%/
  12.md
  closed/9.md
  comments/12/20261102-161200-0a1b2c3d.md
```

To share a project's tasks between your homes and machines, or with people working on the same repository on their own, name a remote in the project's private settings file, `.razor/config.local.toml` (only that file may set it): a remote of the checkout, or a git URL or path (a relative path is read from the checkout). A URL keeps the tasks where you put them when the checkout's remote later moves elsewhere, a public repository included; a name follows the remote wherever it goes.

```toml
[tasks]
remote = "ssh://git@git.example.com/you/app.git"
```

Anyone who can read the repository can fetch its tasks, so name a remote only for a repository no stranger can read.

The tasks folder then becomes a git checkout whose commits go only to the hidden reference `refs/razor/tasks` on that remote, never to a branch, so they start no CI run and never reach a pull request. Each change is applied to the remote's tasks as fetched within the last 30 seconds, committed and pushed before it answers, and if another machine pushed first Razor fetches and tries again, so a claim that lands is the only claim; a change is refused while the remote is out of reach, or while the project's settings do not read, and reading keeps working on what was last fetched. Edits you make by hand in the folder are committed and kept. A failed release from a closed root or locally settled helper runs on start and is retried within a minute of the remote answering again. For a paired helper, the failed release fails settlement and retains its worktree; settle again when the remote answers. A project naming no remote, or in a home whose own settings say `[tasks] remote = false`, is plain files and always writable. A session’s startup page lists its claims and the open goals its home has fetched, with their open part counts, in the person's order with goals put off for later last. A helper sees only its claims; in a shared project with no open task there, it says to run `task list`, since this home may not have fetched them yet.

### Questions for another person

A task can be addressed to this home’s person using `for:` with the checkout’s git name or email, on shared and unshared lists. A shared list also accepts another person’s name or email from their commits to the list. Such a task is a question only they can answer. It shows among the questions on their startup page and on no one else's page; an unknown name is refused with the names it could be. When no identity is available, the refusal asks you to set git’s user.name and user.email in the checkout. An agent unsure what another person's term means takes the likeliest reading, writes that reading as a comment on the task and carries on. Each person's nightly pass is shown the questions for them with those comments, so it can correct a wrong reading in memory or the glossary; dreaming itself puts a question for another person in a task for them, never to you.

