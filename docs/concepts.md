# Concepts

Razor uses a small, fixed vocabulary: the same words appear in its settings, its messages and these pages. The sections below explain the ones you meet when using it, and the glossary at the end defines each in a line.

## The server and its clients

The server does all the work, and everything else, the terminal app included, is a client of it. The server talks to the models, runs the agents' commands, and writes down everything that happens. The terminal app, `razor --print`, the `razor mcp`, `razor login` and `razor devices` commands, and the Razor servers and apps on your other machines and devices that you pair with it ([More machines](machines.md)) all reach it through its API: on this machine through a socket in its home folder, with a key on every request, and from other machines over connections encrypted end to end, which only a paired device's key can open. Your own programs can use it too ([Using Razor from scripts](scripting.md)).

One server runs for each Razor home, the folder that holds its settings, keys and everything said and done: `~/.razor`, or wherever `RAZOR_HOME` points. `razor install` registers the server as a service, a background program that systemd (on Linux) or launchd (on macOS) starts when you log in. When no server is running, the terminal app and the other client commands start one: the service if it is installed, otherwise a server in the background. Either keeps running after the app quits; `razor stop` stops it and `razor restart` starts it afresh.

## Sessions, turns and states

| Word | What it means |
| --- | --- |
| session | One conversation with one model. It has an id (such as `20261101-203800-b659`), a name, the folder it started in, a model, and an effort (how much work the model puts into each step, `low` to `max`); `/model` and `/effort` change them. |
| turn | The session's work from one input until it waits again: reading, running commands, editing, replying. |
| input | Anything that starts or steers a turn: your message, a schedule firing, or mail from another agent. A message you send while the agent works can join at a tool boundary or wait for the next turn. The terminal shows queued messages, how long each has waited, and what the first is waiting for. With an empty draft, press Up to take back the newest queued message you can still edit. |
| state | One of three per agent: *needs you* (it asked you something, or it is your move), *working* or *done*. The reason beside it says why, such as a question, a plan limit or a turn that failed. |

An agent waiting on helpers stays working between turns, even when a helper needs you. Its own question, pause at a limit, interruption or completion takes precedence. Reported, stopped and settled helpers no longer hold it working; a background job alone does not. A turn that ends well with a job it started still running has not finished: the agent reads as needing you with the reason `job`, and its finished alert waits for the turn that job's end starts. A job an earlier turn left running holds nothing. An agent resting with nothing running says whose move it is: `idle` while it answers a person (their message came since another agent, program or asking session last woke it at rest), `waiting` once a top-level agent declares what it waits on with `agent` `waiting` (shown as "Waiting on …" until its next input other than a restart or handover; it holds the finished alert and the Live Activity's end like a job), `mail` while a `message` question it asked another agent is open (naming that agent when it is here), and `rested` otherwise. The wake that clears a declared wait does not take your turn away: an agent that waited on your behalf reads `idle` when it reports.

Escape stops the current turn and the commands it started. Repeating Stop within five seconds leaves that first stop to finish and preserves the reply's words. If the turn still has not stopped after five seconds, another Stop forces it to end and may lose words not yet saved. A stopped agent stays stopped: messages, mail and job notices that were waiting or arrive later stay pending, through a restart too, until you send it something, its parent writes to it or a resident's schedule fires. Ctrl-C twice quits the terminal app and leaves the session running.

When your message reaches a working agent, it must answer in text before more calls. If it tries calls first, Razor withholds one step and asks it to answer; those attempts stay in the record and leave no failed call cards. Calls already running finish, including calls from a running script, and a direct handover can proceed.

Until the agent sets a headline, a session goes by the first seven words of your first message. A short headline set by the agent also names the session until you name it yourself. Claiming a task changes the headline and keeps the name. `/name <new name>` sets a name of 1 to 64 characters that later headlines leave in place. The top bar and agents list update together, including on a paired server. Helpers and resident home sessions keep their assigned names.

When you come back to a session after three minutes or more away, a recap above the composer catches you up: what is running and what needs you, which Razor reads from the session's helpers, jobs and open questions, and what landed since you left, which the session's model sums up from helper reports and the agent's words.

`/avatar <name>` selects an avatar; see [configuration](configuration.md#the-terminal-app) for the selection and clearing rules.

## The record

Everything said and done in a session is its **record**: every message, tool call and result is a line with a number, saved before Razor acts on it. All records of a server are in one database, its [ledger](design/ledger.md). The record is the truth about a session: after a restart the agent goes on from it, and a call whose result was never saved is marked as an unknown outcome and never run a second time.

You and your agents ask the ledger with the same read-only questions, agents with their `query` tool and you in a terminal:

- `razor query "<sql>"` reads every line, the files agents changed, their commits, checks, questions, helpers and usage; `razor query ""` prints the tables.
- `razor why <commit>` or `razor why <file>:<line>` goes from code back to the words that led to it.
- `razor receipt <session>` shows what a job was asked, what changed and what was checked on which version.

[Asking the ledger](scripting.md#asking-the-ledger) has examples. An agent sees no message you took back, no thinking and no private session. A paired server that copies its ledger here answers `query` and search even while it sleeps ([More machines](machines.md#keep-a-copy-of-each-others-chats)); `why` and `receipt` read this server's own sessions only.

Your past conversations can be searched by words, from the search box, by any agent, or by a program through the API (`GET /v1/search?q=`): every session you started here and on each paired server, by what you wrote, what the agent replied, mail and helpers' reports, and the session's name. The best matches come first: a conversation need not hold every word in one message, a word also finds longer ones that begin with it, a word with a typo finds the word you meant, and lines that mean what you typed are found beside those that say it. The first search by meaning downloads a model of 130 MB.

The terminal's `/search <words>` searches the whole transcript of the session you are addressing, including its tool calls, results and displayed Thinking summaries. It opens the chosen transcript row. Words can come in any order, and each may be the start of a word. The list holds 50 rows, so add a word to narrow a full one; `/search` alone returns to the last list, and Ctrl-End returns to the newest entries. It reads only that session, including when you address a helper; it does not search other sessions or attached files. Tool arguments are searched in full, even where their card shows only a preview.

### Private sessions

`/private`, from a device you enrolled, hides a session and its helpers from every other agent, from search and from every paired server, and moves its words to a file of their own. It deletes itself 30 days after its last message unless you type `/keep`; an always-on agent has no end date. `/save <folder>` writes a copy you keep. Where Razor knows of commits, mail or memories that came from it, it names them once, because it cannot take them back ([what it cannot reach](security.md#what-is-kept-on-disk)). A server with [people](configuration.md#people-on-one-server) has no private sessions. What a private session without a project kept for its folder, such as goals, stays closed to whoever could not open the session, also after it is erased; a session you start in that folder again is private from its first line. Deleting a session hides it at once and erases it 30 days later.

## Starting from a conversation you have

`/new from here`, with a first message, starts a separate session that already knows everything in this one. It works on sessions on this server. The copy sends what the lab has already read and cached, so it costs little more than your next message here would.

`razor fork <session>` does the same from a shell and prints the new session's id. Name a folder to have the copy work in another project, or `--server <name>` to start it on a [paired server](machines.md), in the same project there: `razor fork 20261104-211641-6cae --server desk`. `<session>@<server>` copies one from a paired server.

## When the context fills

When a session's context, what its model can hold at once, reaches Razor's handover point, the agent goes on in a fresh one that opens with a **page**. Razor asks the agent to write it: what it is doing, why, what is settled and what comes next. If it works on without writing one, Razor moves it to a page of its own before the window is full, and the same work goes on there. The default window and handover point depend on the model and are the same whether the session talks with you, works as a helper or starts helpers of its own.

| Models | Window (tokens) | Handover (tokens) |
| --- | ---: | ---: |
| Sol, Terra, Gemini Carbon, Hydrogen and Neon | 500,000 | 450,000 |
| Astra and Luna | 272,000 | 244,800 |
| Opus, Fable and Sonnet | 250,000 | 200,000 |
| Haiku | 100,000 | 80,000 |
| DeepSeek, GLM, and Gemini Helium on a key | 1,048,576 | 943,719 |
| Arlen | 1,000,000 | 300,000 |
| Savant | 4,000,000 | 3,600,000 |

Other models hand over at 80% of their window, or 90% on a window of 500,000 tokens or more. [Settings](configuration.md#models) change these defaults, and an agent can change its own session's from its next request, so you can ask it to. A Gemini session on your Google subscription works within 500,000 tokens and hands over by 450,000 whatever its settings, before Antigravity summarises the conversation itself near 512,000, and Razor refuses a larger window for it.

A line on the page that begins with `@file <path>`, `@lines <path> 10-40` or `@records SELECT …` is replaced by what it names, so the agent brings along exactly what it needs. A page holds at most 40,000 tokens. Under it Razor adds, word for word where the page does not have them, your latest four messages and the agent's last answer, and then:

- messages not yet settled and open questions;
- commands still running, and calls whose outcome is unknown;
- its helpers that are not settled;
- the files changed on disk;
- corrections to anything on the page;
- how many of your messages are not on the page, and the query that shows them.

If the agent wrote no page, Razor makes one from those, the agent's last report and its latest twelve calls. Everything earlier is one `query` away.

A page is also written when you type `/handover`, and after a session holding at least 50,000 tokens has sat idle for 50 minutes ([`[sessions]`](configuration.md) settings). A fresh conversation opens with one when you switch to a model that cannot continue the old one, after a restart if the model's own conversation cannot resume, and each night for an always-on agent.

## Closing a session

`/done` asks the agent for one last turn. It closes finished tasks with evidence, releases unfinished claims with a note, and files missing follow-up tasks. It also reviews open tasks it created, closing any replaced by other tasks and moving work under a larger task when it fits there. It saves useful facts and notes and records your standing decisions as rulings. It settles finished helpers and cleans up the files, build output, branches, and worktrees it made for the session, keeping work that is still needed. Its reply tells you what finished, what is left, and what it cleaned or kept. It may suggest a new skill or a change to one you already use, for your approval.

The agent writes a short closing entry last: what finished, what is left and what the next session needs. Later sessions start with the project's nightly summary and the entries added since; [dreaming](memory.md#dreaming) folds them into the summary. An always-on agent's home session writes its own state, and a closing thread sends the home session what to keep. Helpers report to their parent, who handles updates the helper cannot make.

The session closes when that turn ends. `/end` (or `/quit`) closes it at once, with no last turn. `/detach` (or `/background` or `/exit`) leaves the terminal app with the session still running, as Ctrl-C pressed twice does unless [`[ui] quit`](configuration.md#the-terminal-app) says to end it. A closed session reopens when you send it a message.

An automatic close waits until all inputs have been answered. A fresh scheduled run you wrote to stays open after answering you; a dreaming session closes after the last input is answered.

`/done` and `/quit` clear the command from the composer as soon as you send it. If you type more before closing finishes, the terminal stays on the closed session with those words; sending them reopens it.

## Helpers, and merging or discarding their work

An agent can hand a task to a helper: another agent with a name, a brief (the task written out for it, with pointers), and a fresh context. Razor's screens, settings and branch names call a helper a **child**.

| Question | Answer |
| --- | --- |
| Where it works | In a git repository, its own worktree: a separate checkout at `~/.razor/chats/<id>/worktree` on its own branch, `child/<id>`, started from its parent's current commit. It can instead be told to work straight in a folder, and one started outside git works in its parent's folder. |
| How it ends | It works, commits, and reports to its parent. |
| How many | A child can start children of its own. A session may have 20 working children at once by default, working meaning still running, not yet reported or stopped; `[children] max` changes it, live. |
| What it starts with | Its brief, the project's `AGENTS.md` and `CLAUDE.md` files (`[children] startup`), and nothing of its parent's conversation. |

You ask for a helper in plain words, such as "start a helper to add tests for the parser", or an agent decides to use one. The agent starting it gives it a name and a brief, and may also choose:

- a model, effort and speed of its own; without them the helper gets the first model on its kind's list in `[children]` that the server can run, with that entry's effort, else its parent's model and effort, at standard speed ([Configuration](configuration.md#helpers-children));
- a role, reviewer or researcher, which adds Razor's instructions for that role; a reviewer started on a commit range `target..commit`, read in the reviewer's own folder (in yours for a reviewer on another server), also gets the project's REVIEW.md as it is at the target, and one started on another helper gets it as it was at the commit that helper started from (a helper working in place or on another server is named by id alone); a reviewer finishes with its verdict, pass or block, which opens its report, and with the commit it judged when its start recorded one to review;
- a task of the project's to claim, so the helper's report lands on that task; a worker or researcher started without one gets a part filed for it under its parent's latest claim ([Memory](memory.md#tasks));
- a shared brief: a file whose text goes ahead of several helpers' own briefs, with files and records it names already filled in;
- a folder, and whether to work in a worktree or straight in that folder; a worktree starts from the last commit, so work the helper must see is committed first;
- a server paired with the server the starter runs on ([More machines](machines.md)); the helper works and its branch is merged in the selected checkout there.

A parent uses `agent tell` to give its helper more work before merge or discard; parent notes and questions use the same delivery. The helper can ask its parent questions. Its report or question reaches a parent busy with its own calls within that turn, not only at its end. A helper its parent stopped stays stopped, through a server restart and after its report, until its parent gives it new work or you write to it. A helper that ends its turn while a job of its own runs is waiting, not finished: the job's end starts its next turn, and after 2 hours of waiting (`[children] job_wait`) Razor tells it that the job is still running, and again after each further 2 hours; a fresh run waits the same way. An agent that starts several commands can give them one `wakes` word, and one turn starts when the last of them has ended; with `never`, their ends wait for its next turn. After it reports, its parent can give it more work on the same branch before settling. An agent can start a local copy of itself or of a direct helper with the `source` option to `agent start`. The copy goes on from the original's own conversation where its model can, else from a page about it, and leaves the original as it was.

`agent wait` waits for a helper's report or other news, such as an input from you or a job ending. There is no default deadline. A question or an answer from another agent ends the wait; a note does not end that of an agent with helpers.

When a helper reports with its inputs answered, no unsettled helpers and no edits, untracked files or git-ignored files of its own (and its checkout can be checked safely), Razor removes its checkout and releases its claims without closing its assigned task. Otherwise the checkout stays at its original path. A helper with no checkout, or whose branch holds no commits, is then complete. A later tell reopens a helper and puts a removed checkout back from its branch. If you set a [`[children] check`](configuration.md#helpers-children) command, Razor runs it in the helper's folder when the helper finishes with commits of its own. When it fails, the helper is told what it printed, to fix it and finish again or to report as partial or blocked. When it passes, the helper reports and its commits stay on its branch for its parent. When a helper's branch holds commits, or its checkout or its helpers remain, its parent decides what happens to that work. Razor calls this decision settling, and it has two outcomes:

- Merge: the branch is merged into the parent's checkout, and the helper's worktree and branch are removed. A merge that conflicts is undone, and git's words go back to the parent. While the helper's worktree is on another branch than its own, the merge is refused, because its work would not be in it.
- Discard: the helper's worktree is removed; the branch stays in git, unmerged, so you can still merge or delete it yourself.

Both decisions save ordinary uncommitted edits and untracked files under `~/.razor/chats/<id>/uncommitted/` before removing the checkout. If another session uses the checkout or Razor cannot rule that out, settlement can still finish, but the folder and branch stay and nothing moves.

Even in a busy folder, Razor refuses either decision if it cannot inspect the checkout safely, git-ignored files remain, Git shows a tracked deletion, or the same file has both staged and unstaged changes. This includes a staged rename or removing a file from the index while keeping it on disk. A deletion already committed is fine. The helper keeps its checkout, branch and claim. Razor checks before merging and again before moving files. A later refusal tells you if the merge already happened.

A missing file might be an edit already moved aside. If a move fails or stops partway through, compare the checkout and the Git index with any copies under `uncommitted/`. Reconcile the versions you want to keep, clear any conflicting destination and retry. Razor neither overwrites an earlier copy nor restores it for you.

The settle's result names the commit the helper's branch was at, read from the helper's checkout or, when that is gone, from the folder it started from, and after a merge that folder's HEAD; each is null when it could not be read. The settling session keeps the same two, leaving out any it could not read, and so does a session whose close discards a helper. A refused Git operation leaves the helper unsettled for recovery. If a merge is retried after its worktree is gone, Razor still merges the surviving branch. A merge needs a helper that has reported or been stopped, and is refused while it works. Discarding a working helper stops it first, then tries to settle it, without waiting for a report it has not yet sent. A checkout on a detached commit that no branch keeps is never removed, whatever the decision: create a branch there first.

## Agents talking to each other

Any agent can send mail to any other, by name or session id, on this server or one paired with it: a note, a question or an answer; one note can go to up to sixteen agents. Mail carries information, never orders, and it says who sent it. A question or an answer reaches an agent at once, at work or idle. A note does not wake it: an agent at work reads it at its next step, and an idle one when something else reaches it. For an agent that has helpers a note waits at work too, and is read together with the other notes that waited. Until then it shows as unread on the agent's row. A note from the agent's parent, or from the agent that started it, reaches it at once. A note to a machine that is asleep or off is kept for up to a day: Razor delivers it when that machine is back, with the time it was written, and tells the sender. It goes by the agent's id then; for a name the sender is told which id had it last, because the name may be another agent's by now. A question to such a machine is refused at once, and so is a note over a mail-only pair. Use `message list` to find agents and `status` to see your own tree. An `announce` is a quiet notice: it opens no turn by itself. A reviewer and the helper it reviews, both helpers of one parent here, can write to each other: the note reaches the other as the parent's `tell` would, and the parent gets a copy that wakes no one.

## Questions, notes and deliveries

An agent can ask you a question that waits for your answer; it appears in a band under the conversation, and the number keys answer it. A question from another chat shows there too, but a digit you type then starts your own message: press Enter first, then the number and Enter again, or your own words, which reach the agent and leave the question open until you pick an option; or click an option. A narrow window can cut a long option off: its number then puts the whole option in the editor, where Enter picks it, and `/answer 2` picks the second option at any size. Going to another chat or starting a new one leaves the answer. A question also stays open while you write to its session about something else or talk it through; the agent can settle a choice of direction from your words, and one that spends, publishes or cannot be undone waits for your own answer. Closing the session yourself clears its questions. MCP and sign-in questions still need an answer; a sign-in question shows only while its sign-in can still finish, and leaves when a newer sign-in to that server, a sign-out or a server restart ends it. A session that closes on its own keeps its question. An agent can withdraw its own open question. A late answer to a settled or withdrawn question still reaches the session and reopens it if closed. A question about a commit shows its receipt, and your yes is for that commit alone (`razor yes` says whether there is one). A question bound to a decision is different: closing the session (even automatically when idle) retires it, and Razor refuses late answers instead of reopening it. An agent's question can also carry a self-contained HTML page or a Folio visual, which the apps can open; the question and choices are available without the page. An agent can also post a visual into the conversation itself: a chart, table, checklist or form, which the iPhone and Mac apps (build 3214 or later) and the terminal app draw. Agents also deliver things to your inbox: a file, a link, or a note. The server can carry a link to a dev server on the agent's own machine (`http://localhost:5173`) to your devices, live and hot-reloading, with no Tailscale or `allowedHosts`. A delivered file follows the agent's later edits while its session is open, quietly, so the copy in your inbox is the latest version of a page an agent revises on your feedback. In the terminal app, Ctrl-T opens the inbox in the status pane, and Enter there reads a delivered file in the conversation ([Deliveries](configuration.md#deliveries)). Questions and notes from the sessions you started yourself, as opposed to their children, also go to the programs named in the `ask` and `notify` settings. The programs receive the sender's session id, name and project, and a question's entry number, as environment variables. In a new install those show desktop notifications; they can reach your phone instead ([Configuration](configuration.md#notifications)).

### Who gets asked first in a channel

On a shared server, a channel can send new questions to one person first. Open the channel and press the question status in its heading, or choose **Who Gets Asked First?** from the channel commands. In the terminal, type `/questions` in the channel. Choose **Take the Questions** to be asked first, or **Accept the Questions** when someone has offered them to you.

To hand them over, choose **Offer the Questions to …** in the app, or type `/away @name` in the channel if you are going away. An offer changes nothing until the other person accepts it. If no one takes questions for the whole channel, each agent normally asks the person paying for its conversation. An agent can still ask someone by name. Anyone in the channel can answer, and questions already asked stay with the person they were asked of.

## Always-on agents

An always-on agent is an agent you define in your settings that runs as part of the server, in its own folder, and wakes at the times you set. Razor's settings call it a **resident**. [Always-on agents and schedules](always-on-agents.md) explains how to set one up.

## Memory

Each project keeps a memory across sessions. A session starts with its nightly summary and closing entries, your rulings (each a short rule that keeps your own words), the project's glossary, a list of wiki pages and recent facts and notes, and its tasks. A nightly dreaming pass checks memory against its sources and recent sessions, files lasting knowledge in wiki pages and folds closing entries into the summary. [Memory](memory.md) explains what is kept and where, and how to run dreaming or turn it off.

## Settings and packs

Settings are TOML files that Razor rereads when you save them. Your own file is `~/.razor/config.toml`; a project can add `.razor/config.toml` (shared) and `.razor/config.local.toml` (private, and kept out of git); and a pack sits beneath them all: a folder of default settings, prompt files and skills. Razor ships one, the starter pack, which a new install uses. See [Configuration](configuration.md).

## Tools

Every agent has Razor's own tools, whatever its model:

| Tool | What it does |
| --- | --- |
| files | Reading, writing and editing files. |
| shell | Commands in bash, in the session's folder. A long command becomes a job the agent can wait on, peek at, type into or kill, and an interactive program can run under a real terminal of 40 rows by 120 columns. A job can tell the agent that its command exited while processes it started are still running. Output over 30,000 characters is saved to a file: the result keeps the path and a preview of up to 8,192 characters (the start and end of command output with the lines between that look like errors or start a diff, the start of web or MCP text). |
| `skill` | Loads a skill by name: written instructions for one kind of task. Long text shows its start, states the cut and names the full file. |
| `agent` | Starts, steers, waits for, stops and settles helpers; sets the session's headline. |
| `message` | Find agents, send mail, leave quiet notices, and ask or withdraw a question to you. |
| `status` | The agent itself, its helpers and theirs, and what each is doing. |
| `query` | SQL over the [record](#the-record) of every session it may see: what was said, files, commits, checks, questions, helpers and usage. |
| `memory` | Searches, reads and writes the project's memory ([Memory](memory.md)). |
| `task` | The project's tasks: lists, adds, claims, comments on and closes them. |
| `deliver` | Hands you a file or a link with a line saying what it is. |
| `screen` | Reads the app screen you're using for this turn or asks it to open a page or item and highlight sections. A supporting app can do this during a call, but not during voice confirmation. On a call with the camera on, it takes a photo or rings one thing on it. The tool never activates controls. |
| `visual` | Posts a Folio visual to the conversation: a chart, table, diagram, comparison, checklist, calculator or form, checked before it is shown. On unless `visuals = false` ([Configuration](configuration.md#the-server)). |
| `handover` | Writes the page and goes on in a fresh context on purpose. |

The file and shell tools take the form each model family knows best. Claude gets Claude Code's own `Read`, `Edit` and `Write`, Razor's shell in place of Claude Code's, and Claude's own web search and fetch. Optional Claude code mode keeps `exec` and `wait` but uses Claude Code's JavaScript REPL helpers ([Configuration](configuration.md#model-routes)). GPT on the ChatGPT sign-in runs in code mode by default: an `exec` tool that runs JavaScript calling the tools Codex shows it, such as `exec_command` and `apply_patch`, and `wait` for a run still going ([Models and sign-in](models.md#gpt)). Every other model, and GPT without code mode, gets plain tools: `read`, `write`, `edit` and `bash`. Agents' shells also have ripgrep (`rg`) and `jq`, which ship with Razor and come last on their `PATH`, so copies you already have are the ones they use; your own shell's `PATH` is unchanged.

More tools appear as you set them up:

- `search`, `fetch` and `answer` for the web, while a provider key is set ([Browser, voice and search](browser-voice-search.md#web-search-page-reading-and-answers));
- a real browser, through the `agent-browser` command in the shell ([Browser, voice and search](browser-voice-search.md#the-browser));
- desktop apps, through the `cua-driver` command, on a screen of its own, or on yours where you allow it ([Browser, voice and search](browser-voice-search.md#desktop-apps));
- MCP servers' tools; when a server has many, agents find them with `mcp_search` instead of seeing them all at the start, as Gemini on Antigravity always does ([Configuration](configuration.md#mcp-servers));
- your own scripts as tools, and tools that JavaScript plugins add ([Configuration](configuration.md#script-tools)).

## Glossary

The words you meet in Razor's screens, settings and these pages. Words used only inside the code are in [Contributing](contributing.md#words-used-in-the-code).

- **account**: the Claude, ChatGPT or Google AI subscription a conversation uses; the usage panel shows that account's plan usage where the provider reports it.
- **agents view**: the terminal app's list of agents beside the open session, opened with F2, `/agents` or Left at the composer, and its full-screen overview of every agent, opened with a second Left or F3.
- **arm**: one model and effort pair in a random choice for a role.
- **aside**: a line in a channel that only people see; Razor never gives one to a model.
- **ask**: a question from an agent that waits for your answer; it may carry a web page, which the apps open; the page writes your answer, and you send it.
- **bookmark**: how far you had read in a channel or a thread and when, kept on the server so your devices agree on what is new.
- **brief**: what a child starts from: its task and pointers. A **shared brief** is a file whose text goes ahead of several children's own briefs.
- **card**: how a thread is drawn in its channel: one block with its state, title, live line and answer.
- **canvas**: the shared drawing in a channel or session; a **node** is one versioned item, a **zone** a node arranging other items, and a **point** an area and selection sent to an agent.
- **channel**: a group chat for one project: an ordered log of lines that people and tagged agents see, and a log of asides.
- **child**: an agent a session starts for one task, called a helper in these pages, with a name, a brief and a fresh context. It normally works in its own worktree but can also work in place.
- **claim**: a session's hold on a task, so other agents leave it be; the session's server releases it when the session closes, when a child completes or gives up its checkout at its report, or when its parent settles it.
- **closeout**: a session's last turn, asked for with `/done`: the agent updates tasks and memory, cleans up, and reports back before the session closes.
- **context**: what a model can see at once; it fills as a session goes on, and a fresh one opens with a **page**.
- **delivery**: a file, link or note an agent hands to your inbox; a delivered `.html` file is a web page, which the iPhone and Mac apps open live.
- **effort**: how much work a model puts into each step: `low`, `medium`, `high`, `xhigh` or `max`.
- **fresh run**: a schedule's run in a thread of its own, which closes when its inputs are answered and no job or helper it started is still running.
- **check**: a watch's command, which Razor runs again and again; the lines a run prints that the last run did not are news.
- **group**: a named, coloured part of a view, with matches and up to three levels total.
- **handle**: in a channel, the one word typed after `@` to reach a thread, an always-on agent, a model or a person. A job's handle is under **job**.
- **hand-over**: one delivery of a watch's news to where it goes, numbered, so a restart neither loses nor repeats it.
- **headline**: the one line saying what an agent is working on now.
- **heartbeat**: an input that wakes a resident at set times.
- **home session**: a resident's own session, whose id is its name; its heartbeat, night and schedules run there.
- **input**: anything that enters a session: your message, a schedule firing, mail from another agent. Inputs that reach the model go through admission. Some, like a note from another agent or a helper report a waiting program collects quietly, start no turn by themselves.
- **side reply**: a short answer to your message while a Claude or GPT agent is still working. It appears below the waiting message; the agent reads the message and its own reply together at the next step.
- **job**: a command the shell started. One that outlives its call has a **handle** the agent uses to wait on it, peek at it, type into it or kill it.
- **ledger**: the database in the server's home that holds the record of every session, asked with `razor query`, `why` and `receipt`.
- **listener**: a watch's command that stays running; every nonblank stdout line is news.
- **mail**: a note, question or answer from one agent to another. It carries information, never orders.
- **mark**: a person's one-tap act on a channel's line, such as agreeing it into a ruling or filing it as a task.
- **match**: a repository, folder or session that places a top-level session in a group of a view. A repository is named by its main checkout's folder, so its worktrees carry the same name.
- **memory**: what a project keeps across sessions: Razor's own memory files in its home's `memory` folder, and its tasks. The **startup page** is what a session reads from it at its start: the project's **state** (the nightly summary and the sessions' closing entries), its **rulings** (what you decided, each a short rule citing your message, with your words kept beneath it; only you can make one), its wiki contents and recent **facts** and **notes**, and the project's goals and the session's claims. An always-on agent also keeps its own **layer** of memory inside its project's, which only its own sessions read.
- **news**: what a watch has found and not yet handed over, kept on disk until it is.
- **pack**: a folder of default settings, prompt files and skills that sits beneath your own settings; Razor ships one, the starter pack, which a new install uses.
- **page**: what a fresh context opens with: the agent's own account of the work, with files and earlier lines it asked for filled in, and what Razor adds under it.
- **pair**: to connect two machines' Razor servers, each holding a key for the other, so each shows and reaches the other's sessions (`razor devices add` on one shows a code; `razor devices join` on the other takes it). A **one-way pair** (`razor devices join <name> --one-way`) lets the joining server reach the other and refuses the other's key.
- **mail-only pair**: a server enrollment made with `razor devices add/join --mail-only` that uses a separate network door (`razor-mail/1`) and can only deliver text mail to the other server's configured `[mail] resident` and return single-use answers to open questions sent over that pair.
- **person**: someone using Razor; on a server with configured people, their id and name come from their device's enrollment.
- **plugin**: a program or JavaScript file named in the settings that sees **events** (a prompt, an input, a tool call) and may observe, change or refuse them. A **hook** is a plugin written as a program.
- **post**: one whole piece of text a program sends to a watch with a server key, acknowledged after it is saved.
- **preset**: a named startup list, model and effort for a new top-level session.
- **provider**: where a group of models is reached on an API key: the API it speaks, its address and the variable holding its key, kept in `keys.toml`; a session names its models `<provider>/<id>` ([Models and sign-in](models.md#providers)).
- **receipt**: what a job was asked, what it changed, and what was checked on which version, from `razor receipt` and under a question about a commit.
- **record**: everything said and done in a session, kept in the **ledger**. Each **entry**, or line, in it has a number.
- **resident**: an agent that runs as part of the server, called an always-on agent in these pages, with a persona, memory, a schedule and an identity record; it has a home session and threads.
- **resident project**: a folder in a resident's `projects` folder, shown by the name in its `.razor/name`; threads can start in one, and renaming it never moves the folder.
- **run**: one heartbeat, schedule, watch's news or night of a resident, followed until the turn that answers it ends.
- **screen state**: a supporting app's report of the page, item and sections in view, kept while its session stream or call is open.
- **service**: the background program `razor install` registers with systemd or launchd: the same server `razor serve` runs, started when you log in.
- **session**: one conversation with one model, with its own record; it has an id and can be reopened. A **top-level** session is one a person started, or one started for the person by a top-level agent; it is not a child.
- **settle**: decide whether to merge or discard a helper's work. On close, the parent tries to discard its unsettled helpers. A refusal leaves that helper unsettled and does not stop the others.
- **skill**: a folder of written instructions, a `SKILL.md` and anything beside it, that an agent loads by name.
- **state**: one of three per agent: needs you, working, done.
- **task**: a piece of work a project keeps across sessions, with a number, a title and a description, open until it is closed with a reason; it may be blocked by other tasks, belong to a parent task, and be claimed by one session. A goal is work a person asked for; a loose task is one an agent filed on its own, outside any goal; a part belongs to a parent task. Lists default to all open work, with claims, blockers and parents shown.
- **thread**: an agent session that belongs to a channel; also a fresh session started as a resident, with its identity record, folder, startup files and memory.
- **turn**: a session's work from one input until it waits again.
- **upstream**: a named HTTP destination that a vault lets workers use, with an API key added for a remote service or the worker's identity for a local one.
- **vault**: a Razor server that holds keys for [paired workers](machines.md#pair-a-worker-with-a-vault) and runs no agents.
- **view**: a named, saved arrangement of the agents list, edited with `/views`.
- **visual**: a chart, table, diagram, comparison, checklist, calculator or form an agent posts to a conversation, written in Folio and checked before it is shown; the iPhone and Mac apps (build 3214 or later) and the terminal app draw it, and older apps and the Android app show nothing for it.
- **watch**: a resident's standing instruction to notice a time or a change, with where the news goes and on what model, set with `razor watch`.
- **worker**: a Razor server that runs agents and is paired with a vault to use its upstreams.
- **worktree**: a separate git checkout on a child's own branch. A child's **placement** says whether it works in a worktree or straight in a folder it was given; one started outside git works in its parent's folder.
