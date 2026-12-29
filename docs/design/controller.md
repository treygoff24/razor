# The controller

Everything between the API and the [core](core.md): what a request has to be before it is saved, and what carries out what the core says should be going on. The code is `crates/server/src`:

| Where | What |
| --- | --- |
| `chats.rs` | The one place where the API meets the ledger: who is asking, what they may read, `ask`, and what a screen follows |
| `face.rs` | Opening the ledger at a start, telling the chats that they woke, and the few things about a running server that are on no disk |
| `controller/` | What the API and the tools call: admitting a message, lists, screens, files, questions, private chats, settings |
| `run/` | One runner for each chat with something open, what it opens a conversation with, tools, sign-ins and acts between servers |
| `routes/` | The code for each lab, behind one trait |

Only a save changes a chat. Nothing here keeps a second state of one, and a runner that dies is started again from the ledger.

Routes share the wait for an open lab bridge and the send of one batch to the runner to save. Each route still opens and closes its own bridge and decides which events belong in the batch.

## Who is asking

A connection says who it is (`Writer`), and `chats::called_by` keeps that with the work done for it. Everything the work writes is signed by that credential, and everything it reads is what that reader may see. A task or thread it starts has to be started through `chats::spawn` or `same_caller`, or it is nobody: it writes as Razor and opens no private chat. Razor's own work says so with `as_razor`.

- What it cost: a plain `tokio::spawn` compiles and loses the caller without a sign. It fails closed, and a test in `chats.rs` holds that.

## A message

`admit` makes a message ready and then asks the core, one request at a time for each chat (`controller/admit.rs`, `session.rs`):

1. Settings are read as the files now are. An unknown model or speed, a quote of a line that is not there and a path outside the chat's folder are refused here, before anything is saved.
2. Cyber mode, or a model that is only for it, needs an enrolled device.
3. Input plugins run. They may add context or refuse the message. A person's or a program's text may be 1 MiB, other agents' 64 KiB, and a helper's brief with what was filled in 160,000 bytes.
4. The message is one save, and the answer is its line. A request with a key it has seen gets the first answer again, for good.
5. The [drafts](people.md#the-local-terminal-and-session-drafts) that went with the words are cleared; none is when the words were not written in the chat's own box. One that cannot be cleared is only logged.

The answer says that the message is on the disk, not that a turn has begun. A heartbeat is refused as busy while a turn is open, a helper works or its next try has a time (`State::busy`), and a watch while its last news is unread there or the next try has a time (`State::holds_news`). It then keeps the news and asks again each second. While the plan is used up a notice says until when the message waits.

Which messages wake a chat and which join a running turn is [the core's](core.md#messages).

## The runner

`Hub::follow` reads every save in order and wakes the runner of each chat it touched, or starts one. A runner does one thing in a loop (`run/chat.rs`): it asks the core what should be going on, starts what is missing, stops what is no longer wanted, and turns whatever comes of it into another ask. It reads its chat again only when `Ledger::changes` went up since it last did, so the words its lab says in between cost no read.

- **Settings** follow the folder and `no_project` from the first line. Neither changes, so waking a chat need not read its list row, which after an update can mean reading the whole chat.
- **It decides nothing.** An effect that is wanted and in hand is left alone; one that is not wanted any more is aborted. So a Stop, a withdrawal and a later message need no code of their own here.
- **A request leaves once.** It is saved as `Sending`, and handed to the route only from the fresh save.
- **Calls** run through `Hands`: the shell, files, MCP and plugin tools, and Razor's own tools in `tools/`. Before a call is a line, plugins may change or refuse it, and what the agent should know about the file or skill is put beside it. A command that crosses a hard line is stopped just before it runs, and the question to open it is asked ([hard lines](../security.md#what-agents-can-run)).
- **Results** are written by the server alone, for every lab, so a result Razor has is never lost with a route.
- **It waits on no other runner.** Everything slow is a task beside the loop, and anything asked of another chat goes through the ledger as an act.
- **It leaves** when nothing is open and its conversation is not kept. `[sessions] idle` is how many idle conversations stay open on the server, the last used first, and `park_minutes` for how long. A chat whose conversation was closed opens it again from its place.
- **Opening a conversation** reads the system prompt and runs its hooks. Memory, tasks and skills are read for a new page or a copy, not again when opening from that page or a saved place. The Chat route still needs them at open because part of the page goes in its system prompt.
- **What a page or a sign-in cannot do** ends the turn with the reason, instead of trying for ever.

## Commands

A command runs in the shell's own process and outlives the call, the turn and the server. Its start is a line, with what is needed to find it again.

- A call that runs in the foreground gives its result when the command ends. The end and the result are one save, so the end is not told twice.
- A command in the background tells of its end in a message, also when it ended just as its call answered that it still runs. The runner turns the recorded notice into the route's own words for the model and quotes the output separately. It reads at most 64 KiB from the end of the spool, skips escape sequences and overwritten progress text, and sends up to 20 lines and 1,000 characters. It keeps whole lines except when the last line itself is too long. The file is named once, and the notice says if it printed nothing or more is on disk. Neither the recorded lines nor [what wakes the agent](core.md#messages) change.
- A Stop kills what the turn’s open calls started and the commands that gave way to his words. A command the agent left in the background goes on. Closing the chat kills them all. The end of one that was killed is no message: the agent reads it with its next request.
- If a command exits and its processes run on, a separate `job-N-exit` notice says how the command exited and that the job is still running. For a job given a wake word (including `never`), this notice goes with the next request and does not wake the chat. Only the end of the whole job counts toward that wake word.
- After a start each command that still runs is followed again, and one that ended while no server ran is told from its output file, with no exit code.
- A helper or a fresh run that has waited longer than `[children] job_wait` for a command is told so once.

## Side replies

When only a plain foreground command stands between the agent and a message from the person, the runner lets the command have its first second for a full result, then releases the wait instead of asking for a side reply. It measures from the recorded command start, not from the message or the model’s call. It leaves a script, a terminal, a wait for a pattern or silence, a command with its own wake instructions and calls still waiting for each other alone. The shell tells the agent the job is still running, not to start it again and how it will hear the end. The result marks a command that actually gave way, even when the message came just before the command started. Stop during that turn still ends it.

His words that come while another call is running get an answer at once, beside the work, on Claude and on GPT models. One question is out at a time, for at most thirty seconds, with what was said on the side before. The answer is a line linked to his message. It reads nothing and settles nothing: the message still goes with the next request, with the answer beside it so the agent stands by it. An answer that comes after that is dropped. The question carries his words and his pictures. The runner decides which pictures go (`seen_on_side`): each up to what the route takes, 7.5 MB on GPT and 3.75 MB on Claude, and 15 MB together, since the conversation goes in the same request. Once he has chosen another model, none goes to the one at work. A note names what the side reply cannot see, a picture that did not go, a file or a video, because the agent gets it itself at its next main step. Pictures without words are a question too. Later questions carry the words of the earlier ones, not their pictures, and say so.

Gemini answers nobody on the side. There the waiting call comes back and its command goes on in the background, so his words can cut the turn.

His answer to a question of the agent's is not for the side, on any model: the agent asked because it needs it. Whatever call it waits in then comes back and goes on in the background, and the answer goes with the next request. A Stop in the same turn still ends that command. A command inside a script stays, because the script would begin its next step before this one is done; there the answer goes when the script yields, within 30 seconds for `exec` on GPT. If the script itself leaves that command in the background, a later Stop leaves it running too.

When the agent goes on calling tools before it has said a word to him, the calls of that reply are not run, once, and it is told to answer first. A handover and calls inside a script are let through.

After a Stop the apps send a message that carries context and none of his words, so that the unread is read. The turn it opens may end without a word when everything else it took up was already answered on the side.

## Escape keeps the conversation

A Stop is a line, saved before anything is told to stop. The route gets five seconds for its last words, then the turn ends without them, and what the screens had shown of the reply becomes a line. The conversation goes on from its last place, so the lab still has it in cache. Every call that was open gets a result that says that it was stopped or never ran. The chat rests until someone says something new.

A Stop that names a turn does nothing once that turn has ended, and one that arrives twice is one Stop. A Stop on a helper on another server is saved here and stays asked until that server has done it.

## Closing

- **`/done`** is a message that asks for a closeout ([done](done.md)). The turn that reads it is the chat's last, unless a person writes again.
- **`/quit`** closes now: a running turn is stopped, waiting messages and open questions are taken back, commands are killed, and helpers are dropped.
- **A closed chat** opens again only for a person, a schedule, a watch or a heartbeat of its own. Mail and reports to it are refused.
- **A fresh run** of a schedule or a watch closes by itself when its messages are answered and nothing it started is still running. A person who writes to it makes it an ordinary chat. A [dream](../memory.md#dreaming) closes by the same rule, and stays a dream when a person writes to it.

## A planned stop

On SIGTERM nothing new begins, and every runner with a request out asks its route where it can carry on from. The server waits at most eight seconds for that, one of them for calls that have only just begun; live calls get up to twenty to finish recording. Commands go on by themselves.

`razor restart` asks the server for the same stop over [its API](api.md), and the server then becomes the program its next start would run, in its own process (`execve`). Only a parent is told how a command ended, and a Linux before 6.15 tells nobody else, so a server that left and came back would call every end unknown. In the same process the commands stay its children, and one that ends before the new program is up waits with its code. The program is given the environment this one was given, before anything was added to it. A service that starts Razor through something else first, such as a script that fetches its keys, is stopped and started by `razor restart`, so that this runs again; a shell in between would clear the ended commands away. Only [a system service](residents.md#the-service) of an administrator's stays in place there. An install replaces the server in place there too, with the keys it had. `server.lock` is let go just before, because the new program takes it for itself. Programs the old one had started and not cleared away, such as its bridges, are cleared away as they end (`shell/left.rs`). A server that dies, is stopped by a signal, or is from before 2.0 is started anew, and how the commands it left ended is not known.

A route that gives a place carries on in its own conversation after the start. Where Claude's program was cut in the middle of a call of its own, the agent is told that Razor did that, because the program tells Claude that the person turned the call down. Gemini has no place to give and goes on from a page. What the core does with each chat at the next start is in [After a crash](core.md#after-a-crash), and the reasons for the rules in [staying alive](staying-alive.md).

## A full disk

With less than 32 MB free nothing new begins: no conversation, request or command. What is under way can then still be saved. A save that fails for lack of room is tried again every second at most, and what a lab has answered is held until then. Every screen says why, and the chat says how long it waited. It all goes on by itself when there is room.

## Lists and screens

`Controller::follow` reads the same saves and works out the row of each chat they touched, from `shown::Summary` and the core's `glance`. A list never reads a history. A list somebody asks for is read in one go (`Chats::rows`), and only a chat still on its way from before 2.0 by itself.

`attach` sends a screen the lines after its cursor, then each line as it is saved, with the words between them. Live words carry the number of the last save when they were said, so words and lines are put in one order. All open screens share the saves that are in memory. A screen that falls behind starts over from the last line it was sent. It ends when the chat is deleted, or becomes private and does not open for that device.

## Settings

Any reader gets the settings as the files now are, through one shared reading behind a short lock, with the project's two files over it. The person's file or a pack that stops parsing keeps the last good values, and the reason is shown on every screen until it is fixed. A project's file that does counts for nothing until it is fixed.

What needs more than reading (loading a plugin, a network setting, telling of a broken file) is done by `config()`, which the residents' loop calls when a reading shows a change, and the API's own requests. No runner calls it, because a plugin's load would then hold up a chat. A change of people, residents or the home waits for whoever holds the people's lock, and until then the old reading stands. While there is a private chat here, `[people]` is not applied ([who sees what](ledger.md#who-sees-what)).

One exception stays: a hook the person configured can call the very chat that waits for it. It gets no answer, and is stopped at ten seconds.
