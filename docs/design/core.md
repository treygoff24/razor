# The core

Which facts make a request true, and what should be going on in a chat. The code is `crates/core`; the types it shares with every other part are in `crates/facts`. It has no clock, disk, network or randomness, so a test can crash it millions of times. [The ledger](ledger.md) keeps the facts, [the controller](controller.md) carries out what the core wants, and nothing else decides what may follow what.

| Crate | What it is |
| --- | --- |
| `facts` | Types only: `Fact`, `Line` and `Did`, `Attempt`, `Can`, `Ending`, `Act`, `Address` |
| `core` | The rules: `step`, `fold`, `wanted`, `glance` |
| `ledger` | Saves facts, answers queries. Calls `step` and `fold` inside its one writer |
| `shown` | What lists show of a chat, folded from the same facts in the same save. Never asked when something is decided |
| `sim` | Random histories against the real core |
| `server` | Runners, routes, tools and the API |

## What it answers

- **`step(chats, ask, at)`** gives the facts that make the ask true, or a refusal in one sentence with a status. It is pure: it reads the states of the chats the ask touches and the time it is given.
- **`fold(state, fact)`** gives the new state of one chat, and the rows for looking things up. `step` folds each fact as it adds it, so what comes after is decided on what is already true.
- **`wanted(state, now)`** says what should be going on (`Effect`) and when to look again. It describes and never orders: the same state gives the same list, however often it is asked.
- **`glance(state, now)`** gives the state a row shows: needs you, working or done, and why. An open question goes first, and `unasked` is what it would say without it. `State::busy` asks the same for a heartbeat. `State::holds_news` says when a watch keeps its news: while a turn has its last still to read, or until a plan limit or the next try, whose time is known.
- **`touches(ask)`** names the other chats an ask is about, so the ledger loads exactly those, and **`open(state)`** says whether anything is unfinished.

An **ask** is a `Move`, the chat it is for, and who asks (`Writer`). The server stamps the writer from the connection; nothing in a request can choose it, and only a `device:` credential can mean yes. Everything that can happen to a chat is a `Move`: his words, a Stop, an answer, a tool's result, what a route said, a command's end, another server's request, a start of the server, a time that has come.

What a save adds is of two kinds:

- **A line** (`What::Line`) was said or done. It has the next number in its chat, with no gaps, and it is what the apps and scripts read as an entry.
- **A `Did`** is what Razor is doing: a turn, an attempt, a send, a wait, an act asked of a server, a commit seen. It has no number and is never shown as an entry.

`State` holds only what is open or current, never the history, so loading it costs the same for ten lines and for a hundred thousand. Everything in it can be worked out from the facts. `VERSION` goes up when `fold` changes what it makes, and a state from another version is folded again before it is used. A fact this build cannot follow rests its own chat, with the reason, and no other.

- What it cost: a request that touches two chats has to name them before it is decided, so an act between chats is asked, sent with a key and answered, also when both are on one server. In return there is one set of rules for a helper here and one on another machine.

## A turn

A **turn** begins when a message wakes the chat, and its end is a line. Inside it are **attempts**, each one try on one model and one sign-in. An attempt opens from a page, from the chat's own conversation, or from a copy of another chat's. It makes numbered **sends**, each naming the messages and results Razor gives the route.

An attempt is at one of three stages:

- **Ready:** nothing has left.
- **With the lab:** saved before a send leaves. It may have gone, and may be acting.
- **With us:** the reply is complete and the lab cannot move until Razor answers.

A request leaves only from the save that has just recorded it, once. After a start nothing is sent because it is on the disk.

The route adds its own results, such as a script's. A reply settles the results Razor sent, but need not say which results the route added. A saved place settles all results through its send, even when an update cut the reply short. Only the calls left over can go with a copy or become due again after a failure.

A call has `Started` saved before it runs, in the save of the reply that asked for it or of the result that let it go. Calls of one reply run side by side, and each waits only for those before it that its kind has to come after ([`Runs`](tools.md)). A call without `Started` never ran. One with it and no result is unknown, and is never run again.

### After a crash

`Move::Woke` is the first thing an open chat hears after a start. It says which of its commands still run and when the server last saved anything.

Only a job started with a pid can answer its call after a restart, from the surviving command or its output file. A [tool job](shell.md#tool-jobs) has no pid. If its call still needs a result, the call gets one unknown outcome instead of a job notice, even for a lookup that would otherwise run again.

| It was | Then |
| --- | --- |
| Ready | It goes |
| With us | The agent carries on. Calls that had not started run now, a running command is followed to its end, a wait waits again, and any other call that had started is unknown |
| With the lab, `acts_itself`, and none of its program's own calls had been let go | Its reply [broke off](#when-an-attempt-ends): each of those calls is a line before it runs, so it had only been thinking |
| With the lab, `acts_itself` with such a call open, or `waits_if_lost` | The turn ends and says so. It waits for him or its parent |
| With the lab, any other route | One new attempt within an hour, told which messages may have been seen. Lost again before any reply, the turn ends. Never in cyber mode, and never for the first request after a handover |

- A route that `waits_if_lost` counts as with the lab even while it waits for Razor, because its program may be at work beside the call.
- After more than an hour away nothing goes on by itself, except work sent with Persistent. Each open turn ends and says why.
- A runner that stops on an error, as when the ledger cannot be read, leaves its chat in the same place: what it had begun may be done or not. The next runner, which the next save in the chat starts, begins with `Woke`, so no call that was out is made again.
- A planned stop asks each agent's route for its place and gives it up to eight seconds, so most agents carry on in their own conversation. One that had no time to say it, as on a busy machine, is treated as after a crash.

### When an attempt ends

A route returns one `Ending`; no other code reads an error's words.

| Ending | What follows |
| --- | --- |
| `Done` | The turn ends |
| `Stopped` by a person | The turn ends and the chat rests. By an update, it carries on from its place, but in cyber mode the turn ends if a reply was still on its way; for a handover, from the page |
| `NeverLeft` | The same messages again, once. A conversation that could not be opened twice is given up for a page |
| `Limited` | Another sign-in, then the fallback model, then a wait ([below](#a-plan-limit)) |
| `WrongSignIn`, `SignInFailed`, also when another chat has just removed the dead sign-in | Another sign-in, unless he chose this one or it is in cyber mode |
| `TooLarge`, turned down before doing anything | One new page. If the page itself was too large, back to the conversation before it |
| `Refused` | Final, and so is any other end of an attempt whose reply was already told as refused, a crash included. The turn's own lines and what it carried are taken back, and its conversation and page are dropped. A cyber refusal can offer him one re-run |
| `Unknown` | As after a crash. One that `broke_off` is asked for again |
| `ModelUnavailable`, `Failed` | The turn ends and says why. One that is `spoiled` drops the conversation, because the lab turned down what is in it, and the next turn opens with a page |

A reply **broke off** when it never came whole and none of its calls ran: the lab's program says so itself, or the server went down before it had let one go. So the route's `acts_itself` does not matter: there are up to three new attempts in a turn, from the place before that reply where the route names one, and the agent is told where its words ended. The first request after a handover is asked for again only from such a place: without one, a new attempt would open with Razor's page and put the agent's own away. Never in cyber mode or in a chat for one request. After that the turn ends and says why.

### A plan limit

The sign-ins already tried are kept with the turn, so it cannot go round. A turn that has done nothing can start over on another account. A turn in the middle of its work moves only when its route `moves` and its last finished step has a place, so another account carries on the same conversation and no step is repeated. In cyber mode, or on a sign-in he chose, it does not move.

With no account left, the fallback model takes over where his settings name one. A turn that the clock began on another model or effort just ends, because the chat's own may have room. Otherwise the turn ends as limited, and the chat has a `Wait`:

- `WaitOn::PlanReset` with a time: it goes on by itself then.
- `WaitOn::PlanReset` without one: it waits for his word. This is a limit in the middle of work Claude's own program was doing, or a sign-in he chose that is out for more than an hour. A helper's parent is told once.
- `WaitOn::Person`: the lab named no time.

While it waits for a reset, what anybody says is kept and goes when the wait is over. Only a message that names another model, a command, or `Move::Retry` tries at once, and another subscription does while a time is known. A chat that waits for a person's word goes on with his next words. A Stop ends any wait and the chat rests.

## Messages

A message is waiting, sent, read, or settled with the turn that read it. After a lost answer it is marked as maybe seen and shown that way, never as a fresh order. A message handed over inside a call's result goes wherever that result goes. One the lab was already given stays with the send it went in, whatever a later call hands over. What it was answered on the side is taken back when the message is withdrawn, by him or because the chat closed before it was read, or when a refused turn read it. An answer on the side that comes after that is not saved.

Who sent it decides what it does to an idle chat:

| It | Comes from |
| --- | --- |
| Starts a turn, even in a chat that rests | A person, a program he lets write, a schedule, watch or heartbeat; the chat's parent, or the agent that started it as a chat of its own; the end of a wait. Another resident's watch opens no closed chat |
| Starts a turn, but not in a chat that rests | A question or an answer from another agent, a helper's report, the end of a command |
| Waits for the next turn, or in a turn at work for something from the rows above that joins it, and ends no `agent wait` | A note from any other agent to a chat that has helpers and is nobody's helper |
| Starts no turn, but joins one at work | A note from any other agent to any other chat, a report of a helper he stopped himself, Razor's upkeep, the end of a command that a Stop or a close killed |

A chat **rests** after a Stop, a refusal, an error or a loss, until someone says something new. A watch's news that no turn has begun with is taken as said just after it, and news whose own turn failed goes along with the next turn, whatever begins that. The Razor before 2.0 went on after some stops without a line that says so. So how it left a chat (`Came`) decides: one that was not resting there rests here only if it was closed, or its last turn failed and it was not at work again. What comes by the clock with another model or effort than the chat's own has a turn to itself, but a watch's news joins the turn it finds at work on the chat's own.

#### His words in the clock's turn

Such a turn stops being apart when somebody who may set the chat to work writes in it: he, the chat's parent, or the agent that started it as a chat of its own (`State::called_back`). A program's note waits for the next turn. From then on the chat's own model and effort are what goes next asks for. Mail, reports and the ends of commands join the turn as they do any other and change nothing.

- **Only the effort differs.** It can change between two sends of an attempt, so the next send takes his words, with the results, on the chat's own effort.
- **The model differs.** An attempt has one model. Once every call it began has its result, it is stopped for its place, as a planned stop would: Claude's program is given the results it still waits for before it leaves. The same turn then begins a new attempt from that place, or from a page where the chat's own model cannot read that conversation, and his words go with its first send. The clock's model is sent nothing more, but for a result that its own program needs to end a call. Nor is it asked for a side reply: a command that he would wait for goes on by itself instead, and its call comes back at once (`Chat::give_up_waiting`).

What Razor falls back to after that is the chat's, no longer the clock's. Mail that a wait had handed over counts as read once the program that leaves was given every result (`Turn.gave_all`), so it does not come twice.

`Move::Wakes` changes what a command's end does. An agent gives `wakes` with a command in the background: `never`, and the end waits for its next turn; any other word, and one turn begins when every command given that word has ended. Without it each end wakes.

## Acts

What a chat asks of a server, its own included, is an `Act` with a key: start, tell, stop, settle or erase a helper, end its cyber mode, report, send mail, start or close a chat that is nobody's helper. It is saved as `Asked` before it is sent, and ends once: done, refused, never arrived, or void because the server was unpaired. When no answer comes, Razor asks what became of the key and never sends the act again under another. A server that has not seen the key closes it before it says no, so a late arrival can do nothing. Only then is a stop, a settlement or a report asked afresh. [Helpers](children.md) has the rules for each.

## Pages

A new conversation opens with the startup text and a **page** (`crates/server/src/run/page.rs`). An agent writes one with the `handover` tool when it is asked or chooses to; without one Razor makes a standard page.

- **It is asked** when its conversation passes the threshold, by `/handover`, and once nobody has used the chat for `[sessions] handover_minutes`, if it holds at least `handover_tokens` and the lab still has it at hand (an hour). The threshold and the window are those that hold when a reply comes, so one changed in the middle of a turn counts from the next reply (`Limits`). A conversation that was asked because it is full and goes on without a page changes over halfway between what it held then and its window, with Razor's own. One asked for another reason is asked again at the threshold. A turn he stopped is asked nothing, though its last reply comes after that.
- **One that opens past the threshold** is not asked at once, because the next would open the same. It is asked halfway from there to its window, however full it opened. A threshold that is raised above what it opened with, or above what it held when it was asked, starts afresh: it is asked there. A copy did not open with a page, so it is asked at its first reply.
- **None goes past its window** (`room_left`). The window is Razor's and often far smaller than what the lab takes, so the lab would not stop it. A reply that fills it, whatever was asked before, is the last of its conversation: Razor writes its own page, the calls of that reply come to their end, and the turn goes on from the page. On a route that `cuts`, whose program goes from step to step without coming back to Razor, the step in hand is cut for it. That never ends the turn, not even one that was only to write its page. A page that fills the window by itself is the one exception, or every reply would start another: it is replaced once the conversation has grown a quarter of the window past what it opened with.
- **What it can bring in.** A line of its own that begins with `@file path`, `@lines path 10-40` or `@records SELECT …` is filled in. One inside a code block is text. `@records` reads what the agent may read.
- **Filled twice.** `handover` fills the page at once and refuses one with something missing or over 40,000 tokens (160,000 characters), with the size of each part, while the agent is there to mend it. It is filled again just before it is sent. By then nobody may be there, so what is missing is named and what is too long is cut. The filled text is a fact and never changes.
- **What Razor always adds:** his latest four asks and the agent's last answer word for word, where the page does not have them; a helper's assignment; messages not settled; open questions; calls whose outcome is unknown; commands still running, each with what its call said it is for; helpers not settled; files changed on disk; corrections to anything on the page; and how many of his words are not on it, with the query for the rest. They are counted only where he has written or answered at all, which the chat's summary knows, because the count reads the whole chat. When a busy machine cannot count them in time, it says so and gives the query for all of them; the turn goes on.
- **Without a page from the agent** it also has its last report, its latest twelve calls with their outcomes, and how the last turn ended.

People see where a page of the agent's stands from [three lines](protocol.md#entries): it is ready, the agent starts afresh from it, it went on. The second is written as soon as it is certain that a turn goes on from the page: with the page itself in the middle of work, else with the turn that the next words begin. Emptying the old conversation and filling the page can take half a minute, and without that line nothing on the screen would move. A turn that ends in between says again that the page is ready.

A turn that Razor began only for a page ends with it, and the page waits for the next words. It goes on from the page at once if something that wakes the chat is waiting or was sent in this turn: the reply that writes the page can already have marked that as read.

The conversation before the page is kept until the new one has answered. Lists show the skills it had read as worn off from then on, or from where the new one was saved with its first answer cut. Its outstanding results count as part of the page's first send, not as extra tool outputs beside it. If that request never leaves or the lab rejects the page as too large, the old conversation gets those results back without running the calls again. Once the page has an answer, a length rejection is about the new conversation and calls for a fresh page.

A helper's shared page works the same way, with `@records` filled where it is sent and `@file` and `@lines` from the commit the helper starts on.

- What it cost: an agent's page leaves things out. The count of what it left out, and the four asks, are what keeps his words from being lost.

## Copies

A copy of a chat (`source` at its start) goes on in the other chat's own conversation, from the last place that one had when the copy was made. A lab's cache matches from the front, so everything the source sent stays as it was, byte for byte, and whatever is new for the copy comes behind it:

- **What stays.** The instructions and the tool list at the top are the ones the conversation was opened with, also in another project and for a helper. So is the name a lab files its cache under ([GPT](responses.md#whose-cache-it-is) has one). On the same model a copy also has the source's effort and speed unless others were asked for, because a lab may cache each apart.
- **What comes after.** The copy's first send begins with a note: whose words it goes on from, that the other agent goes on by itself and keeps what it had under way, and then this chat's own facts. Of its startup files, memory and skills it gets the parts that are not in the source's `startup.md`, so in the same project it hears next to nothing twice, and in another it gets that project's rules. Tools that are new there are added like any others ([tools](tools.md#tools-added-mid-conversation)).
- **It owes the source nothing.** Its first place holds the whole conversation, and pictures are linked into its own folder, so nothing the source does later changes it. The source itself can be erased only after its copies, because until its first reply a copy reads from it. A call that still ran in the source is answered with a line that says so. A result the source had and had not sent yet goes to the copy too, and one its lab was already given is not sent again.
- **What it is.** Always an ordinary chat or a helper. A copy of an always-on agent has none of its schedules, watches or name, and works in its folder unless given another. A copy of a helper with a checkout of its own works in the folder that was made from, because the checkout goes with the helper. Where the folder is gone, it works in the checkout that was around it, or in the project's when that went too.

What each lab made of it, measured on live accounts: Claude read all of a 16,000-token prefix from its cache, in the same folder and in another; GPT found its prefix 8 times in 8 with the source's name on both the header and the body, and never without; Google's `agy` read a forked conversation in full once, as it does two new ones with the same words.

With another model family or another version of Razor's instructions the conversation cannot go on, and the copy opens with a page about the other chat.

### Onto another server

A lab knows nothing of servers: the same bytes on the same account are the same cache. So a copy on a paired server gets the conversation itself (`run/carried.rs`).

- **Whoever is asked gathers it.** The server that a person or an agent asks takes the conversation from where the source is (`GET /v1/sessions/{id}/carried`), or has it, and hands it over with the start (`POST /v1/sessions`, or the act). So a pair in which only one side may call is enough, and a copy can go from one paired server to another when somebody on this one asks for it.
- **Who is given it.** Only a paired server, and only a conversation of the server it asks. A paired server that names a chat of a third is refused, whether it asks for the conversation, for a session or for a helper, because the third is not paired with it. So is a request that a server passes on for one of its devices.
- **What goes over:** the last place whole, the pictures it shows, Claude's own transcript as the bytes it is, the source's `startup.md`, the results its last calls still owe and their pictures, and a page about it in case the conversation cannot go on there. All of it together, as it is sent, is at most 256 MiB; a larger one goes as the page alone. The copy's own ledger keeps the place as the copy's (`Did::Copies` names itself). The pictures are in its folder, as in any copy's. The transcript is there too, under `carried/`, and stays as long as the chat: a copy of this copy, made before it has said anything, goes on from the same one.
- **Which folder.** Unless one was named: the folder of the same name below the home folder when that is the same repository, or else the same folder in the checkout of the repository that was worked in last, or that checkout's top when it has no such folder. Without one it is refused, and says to name a folder. Outside git it is the same folder, or the home folder.
- **Which account.** The sign-in the source used when the other server has it too, because a lab keeps a cache for each account; else another, and the lab reads the conversation once in full.
- **Claude's transcript** is written under a new name in `projects/razor-carried` and resumed from there. Measured live: all of a 30,000-token prefix read from the cache, none of it written again.
- **Google** keeps a conversation in agy's own database, so there the copy opens from the page.
- A private chat stays on its server, and so does its conversation. Whoever may not know of it is told that there is no such session. A copy that is made private keeps the pictures and the transcript that came over for it, as any private chat keeps what its lab needs to go on.

### Carried whole

With `carry_switches = true` under `[residents.<name>]`, a page made because the conversation cannot go on (`Trigger::Change`: another lab's model, or a turn that left no place) is that conversation itself, as text (`crates/server/src/run/carry.rs`). It covers the resident's home and its top-level personal chats; never a thread with a job, a fresh run, a channel or a helper. Every other page is the ordinary one: near the threshold, idle, the night, one the agent wrote.

- **When it fits.** The conversation is under 250,000 tokens by its last reading, or by the size of the text where there is none. Zero is no reading, and a turn that ended without one leaves the last as it was. The text and the unread messages, at five tokens for fourteen bytes, the startup text, the tools and 32,000 spare must be under the threshold of the model this turn runs on, which a check may have chosen for itself. Where they are not, Razor makes the ordinary page.
- **When it may not.** A person who asks for a handover with the switch gets the ordinary page. So does a chat whose lab turned the carried text down as too large, in the same turn. Both last until a conversation has answered.
- **What is in it.** What the conversation before opened with, the messages that went beside that page with what each was answered on the side, and each line since: his words, other senders' with their names, replies under the model that wrote them (`unknown` where an old turn's end does not say), the model's own calls and their results, visuals, voice calls, native steps, and how a turn ended that was stopped or failed. What is owed goes above it, as its last line says that the newest words follow. Left out: thoughts, narration, taken-back messages, a refused turn and what it read, what a skill he named says, calls a script or a program made, and what Razor said of a handover or of an offer to go on.
- **Carried again.** `State::base` names the page the conversation stands on and does not move to a carried page, so a second switch renders everything once more from the lines and no carry sits inside another. `PageFilled` keeps where the chat's own part `begins` and which unread messages were `beside` it. A 2.0 chat whose page was filled before that was kept, and a copy, get the ordinary page once. A chat from before 2.0 starts from its last ordinary page there, or from its first line: a carried one is made anew from the lines too, since it may quote what was taken back later.
- **Marks.** Each turn has a marker with a tag made for this carry alone, and a backslash goes before any line that looks like a marker, so nothing in the conversation can pass for one.
- **Gaps it names to the model:** media are paths, a call that did not run lacks the reason, native steps have no output, a result may not have reached the model, and saved order can differ from the order read. A result that was cut stays the preview and the path.

While the new model has not answered, the chat's row has `switch`: the message that chose, `from`, `to`, and `carry` or `handover`. It is worked out from the state and not saved.

## Going in circles

Razor compares each full page with the one before it: the commit of the folder, a digest of what is changed and not committed, and the agent's note. Equal in all three, with no words from anybody in between, is a circle (`Did::Circle`). A page written because the chat was idle or for the night does not count, and neither does a folder outside git, where what was done cannot be seen.

The check runs alongside the startup page. It has two seconds, because the result can change the words the next conversation opens with or stop it from opening. Git lists names, not patches: up to 8 MiB each of changed tracked names and unignored new names. A longer list, a changed submodule or nested repository, or a check that does not finish in time gives no count for this page. A link counts by its target, a file by its contents if it fits in the 4 MiB left to read across the whole folder. Larger files and anything unreadable count by name, mode, size and times of modification and status change. Rewriting a small note with the same words can still be a circle, but touching a large file counts as work.

With `[sessions] stop_circles` on, the fourth such page tells the agent what it repeats, and the eighth pauses the chat, its work kept, until a person or its parent writes. It is off by default, and then the circle is only recorded: `SELECT * FROM circles WHERE seen > 3`.

- What it cost: the same call with the same answer is not a sign, because that is what waiting for a job looks like. An agent that goes round and changes a file each time is not caught.

## Persistent

A message he sends with Persistent has a length of time and perhaps a number of tokens ([what he sees](../models.md#persistent)). It is the same agent and the same turns, with some words added and another turn where it stopped early (`persistent.rs`). His line starts it and one `persistent_end` line ends it; the rest is worked out from those.

- It is looked at after every save, inside the save, so a crash cannot make a check or an end happen twice.
- Time spent waiting for a plan limit is not counted, and the deadline moves with it.
- After an error it goes on by itself: ten seconds later, doubled for each error in a row, half an hour at most. A limit, a crash or an hour away does not pause it.
- An agent that stops early is asked what is left, but not in the last tenth of the time: then the work ends. Two checks in a row that led to no commit, no changed file and less than ten more minutes of work end it.
- His Stop, the time, the tokens, a refusal, a report or having nothing more to do end it. So do a damaged file that may have lost his Stop, and a lost answer in cyber mode, which may have been a refusal.

## What a route can do

`Can` is saved with each attempt. The core reads the rules for a crash, a limit and a message from it and never asks which lab it is.

| Field | The rule that reads it | [Claude](claude.md) | [GPT](responses.md) and [chat routes](generic.md) | [Gemini](antigravity.md) |
| --- | --- | --- | --- | --- |
| `acts_itself` | Its own program may have been acting, so a reply lost while one of its calls ran waits for a person, and calls run in the order it makes them | yes | no | no |
| `waits_if_lost` | A lost reply waits for a person all the same | no | no | yes |
| `mid_turn` | Messages join between two steps. What still waits meanwhile, and for what, is `queued` on the chat's row | yes | yes | yes |
| `cuts` | His words cut what it is saying | no | no | yes |
| `moves` | Another account can carry the conversation on | yes | on a ChatGPT plan | no |
| `hears` | A recording goes beside its words | no | where the model hears | where the model hears |
| `page_tokens` | The size the agent is told to keep its page under, at most 40,000 | 180,000 | 180,000 | 180,000 |
| `window`, `threshold` | When it is asked for its page. `Limits` changes them while the attempt runs | from settings | from settings | from settings |

A field is added only with a rule that needs it. A **place** is where a lab can carry on from. The lab's own data for it is in the ledger's `lab_memory` table under the place's fact, in whatever form the route gave it, and nothing but that route reads it.

## What lists show

`shown::Summary` is folded beside the state in the same save, so no list reads a history and every screen, the API and the tools show the same thing. It holds what the lines say: title, model, last reply, questions, helpers, what is running. A chat that waits for another agent's answer says so only when no helper or command of its own is at work. What only the core knows (`glance`, Persistent, unread notes, private) is put in when it is read. A chat with a note nobody has read says so on its row.

The name taken from a person's first message skips Folio form submissions, whose words may be for a board the reader cannot see.

`shown::VERSION` goes up when its fold changes, and older summaries are worked out again in the background, newest chats first. Nothing is decided from one.

## Trying the rules

`razor-sim` plays random chats through random trouble against the real core: crashes, Stops, limits, refusals, lost and repeated answers, unpairing, private and erased chats, and an agent with helpers on two servers. The ledger is a list in memory, and the labs, the commands and the clock are made up.

```sh
cargo run --release -p razor-sim -- 20000 1       # how many histories, and the first seed
cargo run --release -p razor-sim -- --play 3,0,7  # one again, step by step
```

`crates/sim/src/main.rs` lists what it holds the core to: no words lost, nothing done twice, nothing stranded, a Stop is a cutoff, a refused turn is over, and the state can be worked out again from the facts. It prints the shortest history it can find for each broken rule and how to play it again. `cases.txt` keeps every history that ever broke one, and those are tried first. It says nothing about the runner, which it does not contain. Reads of the folder are not in it either, so no history goes in circles; `faults.rs` plays the pause and its end.
