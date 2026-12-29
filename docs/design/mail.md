# Mail across sessions and machines

Any agent can send a note, question or answer to any other agent, on this server or a paired one, with the `message` tool: parent, children, siblings and other trees alike. Mail is information, never orders, and is always labelled with its sender. `announce` sends a notice that wakes no one. Shared channels are their own design ([channels.md](channels.md)); pairing is in [More machines](../machines.md). Code: `crates/server/src/tools/mail.rs` for the tool, `children/message.rs` for finding the agent that is meant, `run/acts.rs` between servers.

## Addressing

`to` is `parent`, or any agent by session id, name or project, with `@<server>` for a paired server under the name it was paired as. The sender's own children are looked up first, so a parent's child name never collides with another tree's. Otherwise an exact session id or name wins, and a project counts only when nothing matches exactly; a project names only sessions that are not children, so "the agent in repo C" is one session even while it has five children. A name two agents share is refused, naming both by id (up to ten). Mail to an agent that has ended is refused. Without `@<server>` the lookup is local, with no network. A second Razor on the same machine is addressed as another machine is, by its pairing name, so one form covers machines and realms. An address that ends in this server's own name (`[server]` `name` or `label`, or the machine's name) means an agent here, because agents on other servers write it that way and it gets passed on. It never means more than that: a pair that has either name comes first, and `all@` and `parent@` this server are refused.

An id takes its own row, even when the chat has ended. For a name, the server picks possible matches and suggestions from the status list and any local chats in the sender's tree missing there. It checks which of those the sender may see before deciding who matches. Checking every chat for each address would trace the sender's family across paired records once for every unrelated chat.

`message list` answers every agent not done but the caller, here and on each paired server, newest activity first, with `tree` marking the caller's own tree. `query` filters on id, name, project, repository or headline, ignoring case. Each server gives at most 100 agents, with `more` counting the rest; a server that does not answer in time is named in `silent`.

`announce` goes to `all` from a top-level session, or to up to 16 named session ids (`id@server` for a paired one) from any agent; it starts no turn.

## Names

A root Razor starts is named for its project and its own id: `<project>-<two words>` (`razor-brisk-otter`), unless its start gives a title; its headline then replaces that on screen. The two words come from the id's last four hex digits (`SessionId::name`, `crates/protocol/src/names.txt`). Runs of characters other than ASCII letters, digits and `_` in the project become one `-`. A resident's thread is `<resident>-<two words>`. Children keep the name their parent gives, a resident's id is its name, and a record with no stored name shows the two words alone. The names exist so a person can tell agents apart at a glance.

**Why no list of taken names.** Giving out the lowest free number would mean reading every past session under one lock at each start. A name made from the id needs no list and no lock. Two sessions of one project share a name about once in 65,536 pairs. A lookup by a shared name is refused naming both, so mail never reaches the wrong one.

**Why the name is stored in Start.** Later releases may change the word list or the rule, and a stored name keeps an agent's name steady under its correspondents.

## Waking and headers

A **question** and an **answer** start a turn in the chat they are for, unless it rests after a Stop or an error. An answer to a question that was [taken back](withdraw-question.md) is refused and wakes nobody. A **note** starts none: it is read when something else wakes that chat, or at the next step of one that is at work. A chat that **has helpers** is not broken into either: the note waits for whatever else reaches that chat, a question, a report, the end of a command or the person's words, and goes along with it, in the turn at work or the next. The exceptions are a note from the chat's own parent, and one from the agent that started it with `start_top`: those are its work, join its turn and wake it even when it rests. The whole table is in [the core](core.md#messages).

- The sender of a note that waits is told so: "It reads this with whatever reaches it next. A question reaches it at once." Over a [mail-only pair](mail-only.md) it is told what holds if the reader has helpers, because the other server does not say whether it has. The row of that agent shows how many notes wait.
- One that a Stop, an error or a refusal ended is woken by no mail but its parent's or its starter's, so the sender of a question, an answer or a note is told that instead: "It was stopped or ended in an error, so no mail wakes it, a question included. It reads this once a person or its parent writes to it." The core is asked after it has taken the message, so a message that did wake it brings no such words. This holds for agents on the same server; a paired server's answer does not say it.
- A chat has helpers from the start of one until it is settled, or has finished with nothing to settle. A helper that has helpers of its own still reads a note at its next step, because it reports as the turn ends and would never read it. The same holds for a run that a schedule or watch started, which closes with its turn, and for a turn that is about to close its chat (`/done`).
- There is no urgent note, because every sender would tick it. An agent that needs something asks a question.
- Other mail joins a turn that is under way between two steps. An `agent wait` ends on it, and gives it as its result. A note that waits ends no wait.
- Notes that waited are read together, under one heading, oldest first (`words::notes`). Each is whole up to 600 characters and cut there with the number of its line, where the whole note is. A short one is whole because looking it up is a step, which costs a long conversation more than the words. Other notes that go in one request and come to more than 64 KiB are read the same way. What a parent says is always handed over as it is.

**Why a note waits there.** An agent that coordinates sixty others got thirty notes in an hour, nearly all only good to know, and each cost it a step or ended its wait. The kind of the mail already says what the sender needs: a question says "I need you", a note does not. It goes along with the next thing, not only with the next turn, so that a question is never read before the note that explains it, and an agent that works or waits for hours still hears.

The line keeps the sender's words alone, with `from` on the origin; the header is added when a request is made (`record::render_input`, words in `crates/server/src/record/text/input.toml`), and the terminal draws its own row from `from`:

```
haiku-whimsy (your child): the parser fix is on its branch; flows 13 and 15 pass.
haiku-whimsy (your child, task 12) reports finished at 3f9c2a1d7: the parser fix is on its branch, ready to merge.
copper-heron (your parent) answers #41: copper-heron.
amber-otter@laptop in razor: I take the GPU from 14:00 to 16:00.
```

A sender outside the tree reads as `<name> in <project>`, with `@<server>` from a paired server. Direct mail arrives whole; it is capped at 64 KiB. A brief renders bare. The sender records `MailSent` with the recipient and the message's first line, at most 200 characters cut on a character boundary, only after the recipient admitted the mail, so a refused send leaves no entry.

## Who may answer

The chat that asked decides (`may_answer_by_mail`, `crates/core/src/helpers.rs`), and by the same rule for mail within one server and between two:

- An answer is taken from the agent that was asked, once. Another agent is refused, and so is an answer to a question this chat did not ask. A second one hears that the question is no longer open.
- A question for the person is never answered by mail, whoever sends it: the card is his. The refusal says what works instead: a question to the chat that asked, which says the decision and asks it to [take its own back](withdraw-question.md). A question, because a note would leave a resting chat asleep and the card where it is.
- [A resident that may answer for him](channel-scenes.md#a-resident-answering-for-its-person) does so through Razor, which checks the ruling it rests on. That is no mail, and none of this applies to it.

A chat's summary closes a question by the same lines as the core does, so no card stays when the question is settled. Lines from before this rule, where such mail did settle a question of his, close the card too. The record from before 2.0 (`crates/record`) does not: it stands for what 0.18.1 remembers, and `razor back` withdraws what that still shows.

If a provider refuses the turn that took a question from an agent on this server or a fully paired one, Razor answers once on the recipient's behalf. The answer contains a fixed refusal notice, not the provider's words or any part of the work. It settles the question and waits for a sleeping server just as a refused helper's report does. It does not retry the work.

## Across machines: the servers call each other

A message to an agent on another server is an act with a key (`Act::Mail`, `run/acts.rs`), saved in the sender's chat before it goes to `POST /v1/acts` and saved by the other side in the same save as the message. So a lost answer is asked after with the key: the sender then hears that it arrived, or that it never did and now cannot, and may be sent again. Starting a chat of its own there (`Act::StartTop`) and closing one (`Act::CloseTop`) go the same way, and the new chat and its first note are one save.

- **A note is kept for a server that is away.** Its sender hears so at once, and its call ends with that. Razor asks after the note when that server is back, at least every 30 seconds, and sends it afresh under a new key once the old one is closed there, so it arrives once, also after a restart here. The act in the sender's chat is all there is to keep: no queue and no relay.
  - Its sender hears what came of it, that it arrived or why it did not, and always quietly: it reads this with whatever reaches it next, and no turn begins for it.
  - Of a chat that was deleted meanwhile it is not sent any more, which that chat reads if it is restored. One restored before that server is back sends it all the same.
  - A note that goes more than a minute after it was written says when that was, after the sender's name: `amber-otter@laptop in razor, written 26 Dec at 09:40 (UTC-06:00): …`. The time is the sender's.
  - One that is more than a day old is given up at the next try, whether that server answers by then or this one was off itself. Its sender is told that it most likely never arrived.
  - A chat that only waits for this counts as resting: it is asked for its page when it is idle, and its conversation is closed as any other's.
- Everything else goes at once or not at all: a question, because its sender would wait for an answer and can do something else instead; an answer; and a start or a close, because a late close could end what the person has begun since. A note to a helper that rests after an error is new work for it, so it is no exception.
- When that server took one of those and is gone for longer than a restart takes, a minute, the call is given back as not known. What became of it follows as a message: quietly when a message had arrived, otherwise it wakes the sender. A chat that rests is not woken.
- An id goes as it is. A name is looked up first in that server's own list, over a new connection, whatever is known of that server here. When that server cannot be reached, nothing is kept for a name, because it may be another chat's by then and nobody here can know. The sender is told which id had the name when that server last answered (`Peers::last`, in memory only), and that a note to that id is kept. An always-on agent's name is its id, so a note to it is kept at once.
- An answer to a question may come before it is known here that the question arrived. It is taken from the agent that was asked, and once. A helper that has reported, was stopped, settled or erased answers nothing more, so whoever asked it waits no longer. When a server is unpaired, what was asked of agents there is taken back, and the one that asked is told that no answer comes. Any other agent may still answer, so a question to one that has closed or ignores it stays open until the one that asked [withdraws it](withdraw-question.md).
- **A server from before 2.0** has no such door and answers 404, which proves that nothing was done. It gets the message, the start or the close the old way (`run/older.rs`), and then a lost answer means what it did before: nobody can say. What such a server sends comes in through `POST /v1/mail` and `/v1/children`, which stay for that. A mail-only pair uses `/v1/mail` too.
- **Uploads** have no key. A file that arrived and whose answer was lost lies unused, and sending it again does no harm.

**Why a note is kept, and a day.** Laptops sleep and servers restart, and an agent that was told "nothing was sent" had to remember to try again, which it mostly did not. A late note can mislead a chat that has moved on, so it says when it was written, and after a day it is worth less than that. A shared mailbox with a relay would also carry notes between two machines that are never on together, at the cost of a relay on every machine, queues that can admit twice or never, and stale listings.

The sender reads one sentence per failure: no such agent, or several (named); no paired server by that name; that the server cannot be reached now, or did not say who has that name, so nothing was sent; for a note, that it is kept, or which id had that name last, and later that it was given up; that it never arrived and now cannot; or that it is not known yet. A note to several goes to all of them at once, except that four at most are on their way to one server, since a server takes only eight connections from another. Sixteen agents on a server that is off are answered for after about twenty seconds.

**Trust.** Mail carries words, never authority or a sign-in; it runs under the receiving server's settings. There is no contact step and no block list. A full pairing gives the other server the person's full API authority, not mail alone. A mail-only pair ([mail-only.md](mail-only.md)) carries only text to the other server's `[mail] resident` and answers to questions sent over that pair.

## Residents

A resident's address is its name: `scribe` here, `scribe@workstation` elsewhere. It is always listed, unless it was stopped for good. A note to it waits like one to any agent, so a program that wants a resident to act sends it a question, or posts to a [watch](watches.md).
