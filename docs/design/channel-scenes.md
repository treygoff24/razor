# Channel scenes

Built, except the `quiet` mark, which waits on milestones (not built).

Seven things people do in a channel beyond talking and tagging: hand over who agents ask first, go away, mark a line so it becomes a ruling or a task, ask every agent where it is, look over another person's shoulder, let a resident answer overnight, and bring in a copy of a session. Each is built from parts [Channels](channels.md) defines: log lines, one mark route, presence, asides and questions. This page owns the lines and routes only these scenes use. The log's rules and crash recovery are in [Channels](channels.md); what is per person is in [People](people.md).

## Who gets asked first

The channel sets who its agents ask first. The setting is kept in `room.toml` as `[conn]` (`holder`, and `from`/`until` for a timed holding) with an optional `[conn.offer]` (`line`, `to`, `by`, `until`, `expires`). It changes only by a `setting` line carrying its whole new `conn` value.

`POST /v1/channels/{id}/conn {"request", "op", "to"?, "until"?, "offer"?}` answers `{"line"}`:

| `op` | Who may | Effect |
| --- | --- | --- |
| `offer` | The holder, unless they hold it until a time; anyone when nobody holds it | Sets the offer. The person asked first has not changed. The person offered is alerted. |
| `accept` | The person offered | They hold it, with the offer's `from` and `until`. The giver is alerted. |
| `withdraw` | Whoever made the offer | Clears the offer; the person offered is alerted. |
| `take` | Anyone | They hold it at once, with no end time. Any offer is cleared. An away taker is back. The previous holder is alerted. |

Accept and withdraw send `offer`, the line number of the offer shown; a different or lapsed offer gives 409 with the current `conn` value and writes nothing. Other refusals are 409 with a sentence ("That offer is off.", "Ann takes questions here. Take the questions yourself before offering them."). On a server with no people the route answers 409, "This server has no people."

**Deadlines need no timer.** The effective holder and pending offer are computed on read: an offer lapses at its `until`, or twelve hours after it was made; a holding past `until` returns to `from`, or to nobody if `from` is no longer configured. Faces draw the return without waiting for a line. The worker persists the computed change in a `setting` line with no `by` at its next wake.

**Where new questions go.** A new question from a thread in the channel is for the holder unless the agent named a person; with no holder it is for the thread's payer ([People](people.md#who-a-question-is-for)). The choice is fixed when the question is asked, so a question stays with the person it was for after a take-back.

**Anyone may still answer**, [with few exceptions](people.md#who-a-question-is-for); the first answer wins. The apps can hide the answer options for a question asked of someone else until the person opens the question. Changing who gets asked first does not move a question already asked.

The terminal header names the person asked first and points to `/questions`. That command uses the thread's channel when run from a thread. Its card shows who takes questions and any offer for you. Accept sends the offer shown on the card; if that offer goes away while the card is open, it cannot take the questions instead.

The history in the Apple apps’ question sheet is drawn from `setting` lines carrying `conn`, open questions on rows and the [`answered`](channels.md#reply) entries of `reply` lines; the server keeps no separate list.

## Away

Away belongs to a person on this server and lives in [their file](people.md#the-person-file); no channel line sets or clears it. Faces draw `away` from that person's entry in the status feed's `server` line and stop drawing it when `until` passes.

**Going away.** `/away [until T] [@person] [note]` is sent to the channel, never to a thread's input. Outside a channel, the same command without `@person` goes to `PUT /v1/person` as `{"away":{"request","text"}}`. `T` is read on the server's clock with the schedule's daylight-saving rules: a bare hour from 1 to 11 means its next morning or evening occurrence, `6pm` fixes it, minutes need 24-hour form (`18:30`; `6:30pm` is refused). The note takes up to 280 characters and no control characters. With no `until`, Away lasts until the person returns. An unreadable time is refused: "Say a time, like /away until 6pm."

**Offering the questions.** Only an explicit `@person` offers them, and only from someone who takes them without an end time. The holder does not change until the offer is accepted. If the holding changed by the time the offer is written, the answer is "Away saved; offer not sent."

**Announcement.** After the file is saved (and the offer, if any), the server tries once to append an `away` line in the channel. A repeated request id changes nothing: the person file keeps the newest `/away` request id.

**Coming back.** A new human channel message or aside, a session instruction or answer, or taking the questions brings the person back. Preview, a refusal, a replayed receipt, a program's input, presence and bookmarks do not. Only the Away seen when the act arrived is cleared, so a later Away wins. Return and lapse write no lines.

To clear without a message, a face sends bare `/away` with command intent `state:false`, or `"away":null` to `PUT /v1/person`, each with the `away_revision` it saw; a missing revision is refused and an older one gives 409. Bare `/away` without that intent sets Away; the server never toggles.

Pushes are not muted while away.

## Marks

A mark is a person's one-tap act on a line. `POST /v1/channels/{id}/marks {"request", "on", "mark", "emoji"?, "for"?, "off"?}` writes one `marked` line and answers its number, with the ruling id for `agreed`.

`on` is `{"line"}` or `{"session","entry","step"?}`; a thread's card is marked by its `born` or `shared` line, and `{"session"}` alone gets 400. A session must be an active thread of this channel, else 404 "No agent with id {id} in #crm." Where several people share the server, a line about a standalone board gets 400, because everybody in the channel would read it. An aside cannot be marked. On a server with people an unnamed device gets 403; on one without, `agreed` gets 409 and the other marks work.

| Mark | Allowed on | Effect |
| --- | --- | --- |
| `agreed` | A `message` line by a different person | Writes a ruling. Below. |
| `go`, `not_this` | An open plan | Answers it with Go or Not this; first answer wins. A `go` on an answered plan is stored and drawn as a second Go. |
| `go`, `not_this` | Any other agent line or entry | Steers that thread with fixed words citing the line, starting a turn. |
| `file` | A `message`, `reply` or `milestone` line, a thread entry, or a plan step | Files a task for `for`, else the marker. An agent's thread is told as a notice, not interrupted. |
| `react` | Any line | One symbol. Drawn only; never reaches a model. `off` takes it back. |

The steering words are in `crates/server/src/record/text/input.toml` (`mark_go`, `mark_not_this`, `mark_filed`), with the marked text cut at 240 characters. A steering mark is delivered as a line addressed to the thread: the `marked` line is that line, the input's `room` names it with `mark`, and the effect rechecks membership when it runs, so a thread kicked meanwhile starts no turn.

### Agreed

A ruling takes two people: one says it, the other marks it. A `marked` line promises a ruling, so every check that could stop the ruling is made before the line is written. Nothing is read from disk under the channel's lock, so the checks come in two parts.

**Before the lock**, the server reads the line and the project's memory and builds the ruling's file exactly as memory will write it, then checks it against memory's own limits: file size (17 KiB, which a line of about 8 KiB already reaches because the words are stored twice), one-line text, and the secret check. It also learns whether a standing ruling already cites the line.

**Under the lock** it checks the line is a `message` by another person and is not among the agreements still being written (at most 64; a 65th gets 503). It picks the ruling id and `told` (the channel's threads with a row), appends the `marked` line, writes the ruling, then tells each thread still in the channel. The ruling's number is one more than the project's saved high-water number, reserved under the memory lock; retired numbers are never reused.

| Refused when | Status | Sentence |
| --- | --- | --- |
| The line is the marker's own | 409 | A ruling takes two people. Ask {person} to mark your line. |
| The line is an agent's | 409 | Rulings come from people. Mark what a person said. |
| A ruling already cites it | 409 | Already ruling {n}. |
| Its ruling is still being written | 409 | That line is already agreed. |
| `#agreed` found no line in the newest 64 | 400 | Nothing here to agree to. Mark the line itself. |
| Too long for memory | 400 | That line is too long to be a ruling. |
| It holds a line break | 400 | A ruling is one line. Mark a line that says it in one. |
| Memory sees a secret | 400 | That line looks like it holds a secret, so it cannot be a ruling. |

Typing exactly `#agreed` marks the newest `message` by another person without a ruling, among the newest 64 lines; extra words make it ordinary talk. It needs the target act from preview, or the server returns the act for confirmation without writing.

### Tasks from a line

`#action [@person] text` is a line, not a mark: the `message` line carries a `task` act and the task cites it. `file` is the mark: the task's title is the filed text's first line. Each task records who filed it and whom it is for by person id, and cites one channel line. `room.toml` counts tasks and file marks as `actions`, which the [Channel object](channels.md#the-channel-object) carries.

`GET /v1/channels/{id}/actions?limit=&before=` lists the project's tasks that cite a line of this channel, newest line first (`limit` 1–100, `before` a line number), as the project's ordinary task rows plus `line` and, for a filed mark, its `on`; `open` counts those not closed. No line carries a task number, because the task exists only after a later write; a face draws the number once the list holds a task citing that line, and rereads when `actions` moves.

### The rulings list

`GET /v1/channels/{id}/rulings?limit=&before=` lists the project's standing rulings newest first, each with `said`, `marked`, `at`, `line` and `number` where known. A ruling agreed in another channel omits `line`. A ruling written outside channel marks has no `line`, `marked` or `number`. With `id` in place of `limit` it returns that one ruling, retired ones included with `"retired":true`, so a face can draw a ruling a resident's answer names.

"Told at birth" is drawn from each thread's `born` line, which stores how many standing rulings the project held then.

## What memory gains

- **A channel citation.** A ruling from a mark cites `channel:<id>@<server-id>:l-<line>`, and the file carries the line's words as its quotation. The server copies the words from the log line, so no model text can become a quotation.
- **Headers.** The file carries `speaker-id:`, `marked-id:` and `number:`. Readers show the configured name, or the id if that person is gone. Older `person:` headers hold display names only; Razor never infers an id from a name.
- **Tasks for a person.** A task's `for` also accepts a configured person id.

The citation makes each write safe to repeat: a ruling or task is written unless one citing that line exists.

## Standup

`/standup` asks every agent in the channel where it is. Razor reads each agent's record and a small model writes one line; the agent is never interrupted and nothing is added to its record.

The `standup` line comes first and is the waiting state; it lists `subjects`: the channel's threads with a row, newest activity first, at most 50. Helpers are never subjects; a resident's thread is one only if it is working or has a question open. With no subjects the request answers 409, "No agents here to ask." While an earlier standup still owes items, the request returns that wait line.

No model runs on the channel's effects task. While items are owed, `room.toml` records `[standup] line, owed`. For each subject, Razor gives a writer a bounded digest of its recent record and up to eight open tasks it claims, read once from the local board. Everybody in the channel reads the line, so where several people share the server the digest has no words from standalone boards. The writer is Haiku on the subject payer's Claude sign-in, else Terra on that payer's ChatGPT sign-in (the server's sign-ins for a thread with no payer); high effort, no tools, no session. The prompt is `crates/server/src/rooms/standup.md`. Razor keeps one cleaned line of at most 240 characters; an open question is shown instead.

The board read and writers share 16 slots. The deadline is four minutes from runner start; the last five seconds are kept for appending items. Each item is a `standup_item` line with `group`, decided by the server: `needs_you` (open question), else `blocked` (interrupted, stuck or gone), else `doing` (working), else `done`. Missing evidence, a failed call or the cutoff make the server write the item from the subject's row, marked `written: "row"`. After a restart no model call resumes: owed items are written from rows.

Lines are never edited, so a face regroups items from the live rows: a subject whose question is answered moves from Needs you to Doing.

## Looking over a shoulder

A [canvas cursor](people.md#canvas-presence) is separate: a thread-follow grant never shares a canvas viewport. A spotlight suggests where to look without changing anyone’s view.

Following a person shows where they are in a shared thread and what they are typing. It is presence at a higher rate, sent to one person, never stored.

1. **Ask.** The follower's presence adds `asks_follow`. Until granted, the asker sees only the ordinary `here` line. An unanswered request lapses two minutes after the server first saw it.
2. **Grant.** `PUT /v1/presence/grants/{person}` with `{"until"}` or `{}` for one hour, at most 24 hours; `DELETE` declines or stops. Grants live in memory; a restart ends them. At most 64 are open; another is refused, never evicting one.
3. **Follow.** While granted and the follower's presence says `following`, the granter's device adds `view` (top entry, step, option, up to 16 open entries, the point under the pointer as a place in the thread, and a draft of at most 2 KiB), at most ten times a second, relayed to the follower's devices only.
4. **Stop.** The follower drops `following`, or the granter deletes the grant.

A `follow` feed line (`granted`, `declined`, `lapsed`, `stopped`) goes to the two people only. Each whole `agents` snapshot resets follow state on the device. A grant covers every shared thread on the server and only threads: never a window or anything else on screen. While following, the follower's one field sends an [aside](channels.md#asides) to the granter, which no agent sees.

`PUT /v1/sessions/{id}/follow` is unrelated: it asks for alerts about a session.

## A resident answering for its person

A person who is away can let their resident answer agents' questions under rulings that person already made. The server makes every check when the answer is given; the resident makes none for itself.

**Whose resident and when.** A resident's `person` setting names whom it answers for; at most one resident per person. Answering is on when the person file's `answering.on` is set and the person is away or the clock is inside `answering.from`–`to`.

A plan is never handed over; the person answers it. For other questions asked `for` a person whose answering is on, by a thread in a channel or by one of that person's own sessions in no channel:

1. **Declared internal.** Without `internal: true` the question is held at once: the resident is not called and the row's ask gains `held` with the reason "The agent did not say this stays inside the project and can be undone." One that [needs a tap](open-questions.md#what-needs-a-tap) is held the same way.
2. **Hand-over.** The server gives the question to one of the resident's own threads (job `answering`, the person as payer, in no channel, unreachable by `@name`), one per channel and one per project folder for sessions in no channel, until answering turns off or the server restarts. At most 16 reuse entries per person; threads are listed in `answering.threads`. The thread is given the question, options, the agent's reason, the asking thread's title, the newest 4 KiB of its dialogue and the project's rulings.
3. **Reply.** The resident calls `message` with `{"type":"answer","question","option","ruling"}` or `{"type":"answer","question","hold"}`. It supplies no words of its own.
4. **Origin check.** The call is accepted only from the answering thread, for a question handed to it and still waiting. The thread's summary keeps the newest 64 pending pairs, so this survives a restart. From anywhere else it is refused and nothing is written.
5. **Every check again.** A failure turns the reply into a hold with the server's reason.

| Check | Passes when |
| --- | --- |
| Question | Still open, not held, `internal: true`, needs no tap |
| Whose | Its `for` is this resident's person |
| Asking session | Active thread of a channel, or in no channel with this person as payer |
| On | Answering is on now |
| Option | Names one of the options |
| Ruling | Standing and not set aside by a newer one. A `channel:` quote's speaker or marker is the person; any other quote's speaker is the person. A legacy `person:` header or an entry in `answering.not` disqualifies it. |

A passing answer goes through [first answer wins](people.md#first-answer-wins) with the option's own words as text and `Origin::Answer { resident: Some(Delegated { name, for, ruling }) }`. The asking agent is told it is the resident's answer and that the person may replace it (`resident_answer` in `input.toml`). A hold writes the `Held` fact and tells the agent nothing.

**A resident's answer is never a person's words.** Citing it in a ruling or task is refused; the newest person entry skips it; search, digests and pages label it with the resident and whom it answered for.

**The morning review.** The answering thread's record is the night's list. Rows carry `held` on an ask (`thread` absent when Razor held it in step 1) and `delegated`: up to eight unreviewed resident answers, with question and ruling text cut at 240 characters. `GET /v1/person` lists answering threads. On the question's route the person either:

- **Keeps** it (`{"request","keep":true}`): a `Kept` fact, and it leaves `delegated`.
- **Overturns** it (`{"request","option","replaces":true,"keep_ruling"?}`): the one exception to first answer wins, allowed only to the person it was for and only against a resident's answer. The agent gets `answer_replaces` and starts a turn. `"keep_ruling":false` adds the ruling to `answering.not` (at most 64; a 65th is refused).

Both write `Body::Reviewed` in the answering thread after the asking session's write; a retry with the same `request` fills a missing `Reviewed`.

A resident answers only on the server where it lives; Home merges each server's review.

## A session from another server

Dragging a session into a channel always starts a copy; the original keeps running. The app reads the pack from the source, which leaves out what a standalone board's lines say if that person may not see the board, and posts it to the channel's server through direct device enrollment; the servers never talk to each other. Both must advertise `copies: true`; otherwise the app refuses the action, never falling back to a transcript read or a plain start.

`GET /v1/sessions/{id}/pack` returns `{session, through, name, model, text, clipped}`: the newest attributed history first, up to 2 KiB reserved for the first instruction, omissions marked, at most 32 KiB, shown in order without remote entry numbers. Direct devices and the local operator may read it; pairs and forwarded hops may not. A helper, a resident home or an addressed id gets 409.

`POST /v1/sessions {"channel","request","server_name","model"?,"pack"}` creates an idle thread in the channel's folder. `server_name` is a display label, never an address. The destination rechecks the bound and refuses the context-closing marker. With people, the directly enrolled named device is the payer. Start stores only `source:{server_name,session,through}`; the text goes in local entry 2 (`kind:"pack"`), framed as unverified supplied context. The `born` line carries `copy`. A repeat of the same request returns the original copy. No turn starts until the thread is addressed.

Copies use a pack, not a fork, because a fork would walk into a remote source; and not pasted text, because the history would read as the sender's instruction and lose provenance.

The confirm sheet says: "A copy starts in #crm with this much of the conversation." "The original keeps running on {server}." "Files and uncommitted work do not come with it." "People in #crm see only what is shown here, and your plan on this server pays for the copy."

A session steered live from another server's channel is out of scope; nothing relays input, rows or questions between servers.

## Not decided here

- **The review's summaries.** "What it will redo" has no writer.
- **Ruling use counts.** "Used twice before, you kept both" needs a count kept per ruling.
- **A ruling by one person** in a channel: the mark always takes two.
- **These scenes with no people.** Taking or offering questions, Agreed, following and a resident answering name people, so they answer 409 "This server has no people."; Away needs a named device (403). Other marks, standup and copies work with no `by`.
- **Clearing a block by talk.** A subject blocked on a person changes group only when its next turn starts.
