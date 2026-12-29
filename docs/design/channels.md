# Channels

Built, except milestones and `/quiet`: no `milestone` line is written, the row has no `quiet` or `archived` field, `/quiet` is not in the command table, and a `message` `announce` to `channel` is refused with "This server does not post milestones yet."

A channel is a group chat for one project. People talk in it, tag agents to start or steer them, and see each agent's work as one card. This page is the contract for the server and its three faces (phone, Mac, terminal): where each fact lives, every line of the channel log, every route, how a send is resolved, what an agent is told, and what happens when a step fails.

Two pages hold the rest. [People on one server](people.md) owns everything per person: who a question is for, first answer wins, push, bookmarks, presence and away. [Channel scenes](channel-scenes.md) owns who is asked first, marks, standup, looking over a shoulder, a resident answering for its person, and copying a session into a channel.

There is one implementation. A server with no configured people has channels too, with fewer rules; [what differs there](#a-server-with-no-people) is in one section.

A [canvas](canvas.md) belongs to the channel ID, independently of its talk and current roster. Shown to is still not permission. Archive freezes writes and kick removes the departed agent’s access under the channel writer. A spatial point names one active target; its structured attachment is for that agent only. The real channel line supplies delivery order, repeat detection and kick withdrawal, never the canvas sequence.

## Words

| Word | Meaning | Where it is kept |
| --- | --- | --- |
| Channel | One ordered log of lines for one project folder, plus a few settings: the topic, who gets asked first, which people it lists. | `rooms/<id>/` in the home |
| Thread | An agent session that is in a channel. It stays an ordinary session with its own record, queue, Stop and payer. | The line that brought it in, and the channel's table of threads |
| Handle | The one word a person types after `@` to reach a thread, a resident, a model or a person. For a thread it is also the name of its creature, the small animated figure a face draws on its card. | The channel's table of threads; a session's own copy is in its record |
| Talk | The lines people read as the conversation: a `message`, a `milestone`, and a `reply` whose `answers` is not empty. Only talk is drawn as a line, counts as new, alerts anyone, is a channel's `preview` and is given to an agent as context. | The channel log |
| Card | How a thread is drawn in the channel. It is never stored. | Drawn by the device |
| Who-will-act line | The line above the composer that says, before a send, what the send will do: which agent it starts, steers or answers, or who is alerted. | Drawn by the device |
| Agent row | The live facts about one session, sent to every face as they change. | The status feed |
| Question | An agent asking a person. | The asking session's record |
| Mark | A person's one-tap act on a line. | A `marked` line |
| Aside | A line only people see. | A second log file that is never given to a model |
| Presence | Who is here, watching, answering or typing right now. | Server memory only |
| Bookmark | How far one person had read, per channel and per thread, and when. | One small map keyed by person per channel and per session |

Three things do not exist. There is no member list that anyone edits: a thread is in a channel because a line of the log brought it in, and the table of threads is worked out from the log alone. There is no card table: a card is drawn from lines the device already holds. There is no question table: the asking session's record orders and owns its questions.

A helper is never a thread. It has no handle and no card; its row carries its parent's `channel` so a face can fold it under the parent's card.

"Plan" means the steps an agent lists and waits for Go on. A resident can neither answer nor hold a plan; it stays open for the person or their configured `ask` command.

## Where each fact lives

Each fact has one home. "Device" means a face works it out from what it was sent.

| Fact | Its one home | Who changes it |
| --- | --- | --- |
| A line of talk and its position | The channel log, numbered by its one writer | The server, for an enrolled person. Never edited. |
| That a session is in a channel, its handle there and where its card sits | The `born` or `shared` line, undone and redone by `archived` lines; `room.toml` keeps the resulting table of threads. The session's record holds its own copy: its Start for a thread born there, a `Body::Channel` entry otherwise. | The server, for a person's line or for a thread idle 14 days |
| A thread's starter and payer | The session's Start entry; the table of threads keeps a copy of the payer, which never changes | Set once at start |
| A thread's state, title and live line | The session; sent on its row | The agent's own run |
| A thread's answer | The `reply` line: the agent's closing words when a turn ends normally | The server, at turn end |
| The work itself | The session record, never the channel | The agent's run |
| A question, who it is for, its answer and notes | The asking session's record | Any person on the server; the first answer wins |
| Topic, who gets asked first, listed people, archived | `setting` lines; `room.toml` holds the current values | Any person |
| That a thread is kicked or retired | One entry in the thread's record, written from a channel line | Any person; the server for a thread idle 14 days |
| A ruling, a task | Project memory and the task tree | The server on a mark; agents as usual |
| That a line was marked | A `marked` line pointing at it | The server, for a person |
| What is new for me, and when I saw it | My bookmark | My devices only |
| Who is here | Server memory, with a time limit | Each person's own device |
| An aside | The aside log | The server, for a person |
| The commands and their help | One table in the server (`crates/server/src/rooms/commands.toml`) | A server release |
| The who-will-act line | Device, from the channels' tables of threads, rows, the people the status feed sends, and the command table | Nobody; it is computed |
| Counts on Home | Device, from rows across all servers | Nobody; it is computed |

## On disk and in memory

A channel's own talk is in plain line files; the sessions in it are in the [ledger](ledger.md). One small file per channel, `room.toml`, holds what the log's lines add up to, so nothing has to read the log to know it.

```text
rooms/<id>/open.jsonl         the channel log
rooms/<id>/room.toml          the channel's settings and threads, and `through`
rooms/<id>/looks.json         each person's bookmark in this channel
private/rooms/<id>.jsonl      the aside log
chats/<id>/looks.json         thread bookmarks keyed by person
people/<person>/person.toml   one person's away state, answering hours and presence preference
```

The folder and the code's module (`crates/server/src/rooms/`) are named `rooms`; routes, log lines and feed lines say `channel`. In the ledger a session's Start carries its channel, handle and request, and its input and heard lines name the channel in a `room` field.

A channel id passes `protocol::valid_name`: a lowercase letter, then at most 31 lowercase letters, digits or hyphens. `room.toml` is replaced whole through `record::replace`:

```toml
cwd = "/srv/crm"
through = 4838
preview = 4830
topic = "Ship the import by Friday."
topic_by = "ann"
topic_at = 1795680000000
people = ["ben", "ann"]

[conn]
holder = "ann"

[threads]
forge = { session = "20261126-141002-9a1f", line = 4702, payer = "ann", at = 1795680123456, end = 498 }
kite = { session = "20261126-141205-77c0", line = 4814, payer = "ben", at = 1795683700000, end = 212 }
harvey = { session = "20261126-150000-0b3d", line = 4840, payer = "ben", at = 1795683900000 }
```

`through` is the newest log line whose effects are all done, and it is exact. The rest of the file is the channel as it stood in memory when the file was written. **There is one table of threads, the one in memory.** A line changes it when the line is appended, under the channel's lock, so the file may already hold what lines after `through` did (above, `harvey` was born at line 4840). That is safe because applying a line gives the same table however often it is done, and [a load](#loading-a-channel) applies every line after `through` again, in order: a `born` or `shared` line sets an entry; a line that names a thread raises its `at`, and a `reply` or `interrupted` line its `end`, neither ever lowered; an `archived` line removes an entry and its `asked` receipts; an `asked` line records its question's line; a `setting` line carries a whole value; a line about an entry that is not there changes nothing. `preview` is the newest line of [talk](#words) when the file was written, absent when there is none; it lets a load rebuild the channel's `preview` with one positional read, however far back the last talk was.

A `room.toml` that cannot be read or parsed stops the server's start and names the file. It is never treated as a missing channel, because the next write would replace it with an empty one.

**When the file is replaced.** [Creating the channel](#creating-a-channel) writes it first. After that only the channel's one effects task replaces it ([When a step fails](#when-a-step-fails)); a send only wakes the task. It replaces the file when it has finished every queued line and at least one had an effect, and whenever 64 or more lines lie between `through` and the oldest line whose effects are unfinished. So plain talk costs one replace in 64 lines, a slow effect never holds `through` more than 64 finished lines behind, and a load reads a burst of lines, never a history. A replace also waits while the channel is owed the other half of a reply copied into it from another channel's thread ([Replies, stops and milestones](#replies-stops-and-milestones)).

`asked` maps each placed session to its `asked` lines, as pairs of question entry and line; a `born` or `shared` line that places the session anew empties its pairs. It reaches faces only as `line` on the row's open asks ([asked](#asked)).

`people` is a listing, not a permission: when it is absent every configured person is listed, and anyone on this trusted server may open any channel. The `conn` table is in [Channel scenes](channel-scenes.md#who-gets-asked-first).

**The table of threads.** `threads` maps each handle in the channel to one entry:

| Key | Type | Meaning |
| --- | --- | --- |
| `session` | session id | The thread |
| `line` | line number | Where its card sits: its `born` or `shared` line |
| `payer` | person id, optional | A copy of the payer on the session's Start; absent when the session has none. It lets the server and a face name the payer of a thread that has no row. |
| `resident` | boolean, optional | True when the handle is the resident's name, scoped to this channel. Copied from `born` or `shared`. |
| `at` | milliseconds | The latest `at` among this channel's lines that name the session: its `born` or `shared` line, a `message` with an act on it, its `reply`, `interrupted` and `milestone` lines. It is the one fact kept for idleness: a thread is idle 14 days when `at` is 14 days old, and the oldest `at` is the thread idle longest, both compared in memory. A line in another channel never moves it. Not sent to faces. |
| `end` | entry number, optional | The record entry of the latest turn end posted here or included when the thread joined by `shared`. It sets the floor for [which turn ends still owe a line](#replies-stops-and-milestones). Not sent to faces. |
| `projected` | owner entry number, optional | The last visual entry projected from this placement. Leaves with the thread on retirement; not sent to faces. |

`born` and `shared` add an entry; `archived` removes it. Nothing else does and no route edits the table, so it can always be rebuilt from the log. (A line that starts or calls a thread holds the thread's place in memory until its `born` or `refused` line; that place is [never in the file](#handles).) A resident's thread is entered under the resident's name; a fresh thread of a resident that already has one, [sent with `fresh`](#sending-a-line), gets a generated handle and `resident` false, so the resident's name keeps reaching its first thread. A finished or closed thread stays in `threads`, because tagging it picks the work back up; it leaves only when kicked or [retired after 14 idle days](#kicked-and-retired).

**A channel exists for a project folder.** A person creates one with `POST /v1/channels`. A session that [joins by default](#which-sessions-are-threads) joins the first live channel by id whose `cwd` is its project root (its own `cwd` when it records none). When none is live there, the server creates one named after the folder, under [the server-wide lock](#handles), so two sessions started at once in a new folder join one channel. The name is the folder's last part, lowercased, each run of other characters turned into one hyphen, cut to start at its first letter and at 32 characters, trailing hyphens dropped; `channel` when nothing is left; and `-2`, `-3` and up on a taken id, cut further to fit (`protocol::channels::available_id`, archived ids still taken).

**Every table has a cap**, and each cap says what happens at it.

| What | Cap | At the cap |
| --- | --- | --- |
| Channels on a server | 256 | `POST /v1/channels` answers 409, "This server already has 256 channels, archived ones included." A session that would have a channel made for it by default starts in no channel. |
| `threads` in one channel, places held for threads being made included | 1,024 | The request that would add a thread first [retires the thread idle longest](#at-a-cap), in the same hold of the lock. When none can be retired it is refused before anything is written: 409, "#crm has 1,024 agents at work. Wait for one to finish." A session joining by default starts in no channel. |
| Lines waiting in one channel's effects queue | 256 | Later lines are not queued; the task reads them from the log when it reaches them. |
| Lines after `through` in one channel, and so the receipts held for them | 4,096 | The one case where a send is held back: every route that writes a channel line answers 503, "#crm is behind on its deliveries. Try again in a minute.", and writes nothing until `through` moves. A face keeps the text in its send box. Lines the server writes for itself still land. Most failed effects end in a refusal after about 3 minutes; a kick waits for durable retirement or proof that the session is gone. |
| Sessions in one channel's set to look at | 1,024 | A session is put in at the next read of its summary ([Loading a channel](#loading-a-channel)). |
| Lines searched for an earlier copy of a send | 4,096, or 256 for a request with no `seen` | An older send retried is treated as new ([A send repeated](#a-send-repeated)). |
| Request ids a channel holds in memory, for its open log and for its aside log | 64 each | The log is searched ([A send repeated](#a-send-repeated)). |
| Lines in a `reply` line's `answers` | 64 | The newest 64 are kept. |
| Other channels a thread's record remembers a delivery from | 256 | One for each channel the server can hold ([The heard line](#the-heard-line-and-the-order-of-writes)). |
| Visual hints per channel | 256 revised anchors | See [visual](#visual). |

**In server memory.** Every channel is loaded at start and stays loaded. A loaded channel is its settings, its table of threads, the open log's end position, its newest 64 request ids, its effects queue, its set of sessions to look at, the receipts among the lines after `through` (about 40 bytes for each `born`, `refused`, `reply` and `interrupted` line) and the count of copied replies it is owed: a few KiB for an ordinary channel, about 310 KiB at every cap. The server also holds the dictionary of handles, presence and, per working agent, the newest fast fields waiting for the next tick. The worst case is large: 256 channels of 1,024 threads come to about 78 MiB of channels and 25 MiB of dictionary (worked out, not measured), four times the [idle budget](#speed-and-cost); a server reaches it only by holding 256 channels that each had a thousand threads touched in the last 14 days. No session is held open by a channel.

**On the device.** The newest page of each channel, the last status snapshot and a box of unsent sends, each with its request id. All of it can be thrown away without losing anything the server accepted.

### Reading the log by position

Every read of the channel log is from the end or by jumping to a line number; no read scans the file. One writer numbers the lines and every line starts with `{"id":`, so line N is found by halving over the file's bytes: about log₂ of the file size in probes, 26 at 24 MB (100,000 lines). The reader trusts ids to increase strictly and checks the id of every probe and every selected line: an id out of order, or a line that does not start with `{"id":` and a number, is an error. It does not assume no id is missing: a missing id stands for where its line would be. It parses nothing else of a line. A read that finds the file shorter than when it began treats the cut as the end.

A line damaged after its id costs that line only: raw reads serve its bytes unchanged, typed reads skip it, log the channel and line once per server run, and give it no effect. Opening the log reads the last line for the last id and truncates a torn tail from there; it does not validate the whole file, so the server starts on a log with a damaged middle line.

### Loading a channel

Every channel is loaded before the server reads any session, from its own files only: `room.toml`, the log's last line, the lines after `through`, and the one line `preview` names. The load applies each line after `through` to the table and the preview (changing nothing the file already holds), remakes [the place](#handles) of each thread a line is still starting or calling, notes the receipts among them, and queues their effects again in order, which [finishes what a crash interrupted](#when-a-step-fails). Three receipts are noted: a `born` or `refused` line by its `line` and `session`; a `reply` or `interrupted` line by its `session` and `end`; and, for the newest 64 lines that carry a `request`, the person and the id. A folder under `rooms/` with no `room.toml` and an empty or missing log is [a creation that did not finish](#creating-a-channel) and is no channel. A nonempty log with no checkpoint is damage: startup stops and names the missing file.

**The order at startup:**

1. Every channel loads, in `Controller::start`. No session is read. Each channel's effects task reaches sessions only through the controller.
2. The pass that seeds the lists starts, and nothing waits for it but retirement.
3. The server listens.
4. Each channel's effects task does, in order: the effects of the lines after `through`; the conversion of [an old chat's members](#chats-made-before-this-design), when the file still has them; one look at each thread in its table; the sessions in its set; and, only once step 2's pass has finished, the [retirement](#kicked-and-retired) of threads idle 14 days. So every row retirement reads exists, and a thread whose `born` line was lost is back in the table before anything is retired.

**What is owed is found by comparing a session's summary with the table.** Wherever the server reads the summary of a session that names a channel (the task's look at start, after each save in it, when it is opened), it makes the comparison (`Channels::notice`), and when a repair is due puts the session's id in **the channel's set of sessions to look at** (not the effects queue, which holds only lines). The effects task takes one id between lines, reads that summary again and does whichever repair is still due:

1. **A lost `born` line** is due when the table has no entry for the session, no line still starting or calling it [holds its place](#handles), and the session has no placement receipt for this channel. The task writes the line from the Start ([Starting](#starting)).
2. **A lost turn end** is due when the summary's newest turn end is later than the entry's `end`. The session posts what each turn end after it owes ([Replies, stops and milestones](#replies-stops-and-milestones)).
3. **A lost `asked` line** is due when the thread is in the table and an open question has no [`asked`](#asked) line there. The session writes it from its own lines.

The limit: a session with no entry in any table is looked at when something is saved in it or it is opened. Until then a thread whose `born` line was lost has no card. Nothing is lost for good: the Start and the turn ends are in the ledger.

**The create request.** A create with a `request` saves it as the key of the Start, in the same save, so a repeat gets the session the first try made, after a restart too. The id counts for the whole server: a Start stores the payer, who is not always the sender, so there is no person to key by (a channel's [repeat check](#a-send-repeated) is keyed by person and id, because every channel line stores its sender). A copy and an ordinary start cannot share an id, nor can two people's copies: the second is refused.

### Creating a channel

`POST /v1/channels` and a default creation take the same steps; `room.toml` is what says the channel exists.

1. Under [the server-wide lock](#handles) the id is checked and reserved. For a person's request, an existing id is answered with that channel when the request resolves to its project root (so a retried create is safe) and refused when it is another folder's; a default creation takes the next free name. The cap of 256 counts reservations.
2. Off the lock the server makes `rooms/<id>/`, opens the empty log, writes `room.toml` with the `cwd` and `through = 0`, and syncs the `rooms` folder.
3. Under the server-wide lock the channel is entered in the list, loaded and empty. Only then is the request answered and the `channel` feed line sent.

A request that needs a channel still being made waits for step 3 off the lock. If step 2 fails, the reservation is dropped, the error logged and the request fails with 500; a session that was to join by default is not started. A folder a failed creation left has no `room.toml`; the next creation of that id can use its empty log.

## Handles

Every thread, resident, model and person on a server has one handle, and in any one channel a handle names one thing. Resolving `@forge` is a dictionary lookup on any face: no longest match, no names with spaces, no "the one that last answered".

A person's handle is their configured id (`ann`). A resident's is its name. A model's is a family name, the first word of each row of `FAMILY` in `crates/protocol/src/models.rs`. The model list's `provider/id` names cannot be mentioned (a mention cannot hold `/`), so those models start from a face's new-session sheet.

A session's handle is assigned by the server when a person starts it on a server with people, and on [a server with no people](#a-server-with-no-people) when it is born into a channel: one word drawn from the 1,024 friendly names in `crates/server/src/rooms/handles.txt` (3 to 8 lowercase letters, none a model's name, a command word, or a resident's or person's id). The server takes the first free name from a position derived from the session id, and when every name is taken appends the smallest number that frees one (`forge2`), so 256 channels of 1,024 threads can all be named.

**The dictionary** is in memory, made of the configured people, the configured residents, the model list, every channel's `threads` table, and the handles on rows of sessions in no channel. A name is free when none of them holds it. A thread keeps its handle until its entry is [removed](#kicked-and-retired).

**A handle is taken when its line is appended.** Under the channel's lock, a send with a `start` or `call` act puts the new thread's entry into the table and the dictionary before it answers, with the calling line as its `line`. The `born` line moves the entry to its own number; a `refused` line for that `start` or `call` removes it and frees the name. The place counts toward [the cap](#at-a-cap). A second line tagging the name in between is a steer of the thread being made, and reaches it after its birth because effects run in line order. So a second `@harvey` a millisecond after the first steers the thread the first is calling in; it never calls a second one. Such a place is left out of `room.toml`; a load remakes it from the act of any calling line after `through` that has no receipt.

A session started with no calling line has its handle reserved in the dictionary before its Start is written, since the Start carries it. The reservation is memory only and no table entry, though the channel counts it toward its cap; until the `born` line, a mention of the name has no act. A resident being invited is reserved under its name for that channel, so a tag of it then is talk, never a second call. If the server dies before the `born` line, [the repair](#starting) keeps the Start's handle when it is still free and gives a new one when not.

**Two kinds of lock.** Each channel has its own, and one server-wide lock guards the list of channels and the dictionary. The channel's lock is taken first and the server-wide lock inside it, never the reverse; a cross-channel reply copy takes the two channel locks in id order. Reserving a channel id and reserving a handle happen under the server-wide lock, so two requests can never make two channels for one new folder or give one name to two threads. Neither lock is held while waiting for a session or a model run. A send reads what it needs from disk before taking the channel's lock and holds it through [the append of one line](#a-send-is-acknowledged-after-one-log-write). During [visual repair](#visual), the owner syncs its record and reads the one owed entry under the channel's lock so repair cannot race retirement.

**Where a face looks one up.** Each [Channel object](#the-channel-object) carries its `threads` with each payer, the status feed carries the people, and the face holds the residents, the model list and the rows of sessions in no channel. A face needs no row to resolve a thread's handle or name its payer.

**A resident's name is resolved per channel.** Where the channel's table has an entry under the resident's name, `@harvey` is that thread; elsewhere it calls the resident in. A resident can have one thread in each of several channels, and a line in one never reaches its thread in another. List names are unique across the server, which is what lets a line in one channel steer a thread in another.

A mention is `@` followed by letters, digits and inner hyphens, matched without regard to case, at the start of the text or after whitespace or one of `( [ { < " ' “ ‘ « ‹ „ ‚ （ ［ ｛ 「 『 【 〔 〈 《`. Text inside backticks is skipped. There is no `@me`. A person's handle is the id, never the display name: a face's menu inserts `@ab` and draws it as "A.B.", and completes a typed `@A.B.` to `@ab` before sending. Sent as typed, `@A.B.` ends at the full stop, the server reads `@A`, and [a name nobody holds is talk](#how-the-server-reads-a-line).

If a person, resident or model configured later takes a name a thread holds, the name goes to the person or the model everywhere, and to the resident everywhere but in the thread's own channel; the thread stays reachable from its card.

The handle is not the title. The row's `name` is the title a card shows: `/name` if set, else the headline, else the first seven words of the first message. A thread started by a channel line takes those words with mentions removed, or its handle if none remain; the same title goes in its Start and on its birth. Each line that carries handle and name stores them as they were when written.

## The channel log

One JSON object per line. Every line has `id` (its number) and `at` (milliseconds), then `kind` and that kind's fields. Lines are never edited: a later line amends an earlier one, and a device reading from the newest line backward already holds the later line when it reaches the earlier one. It matches them by session and line number, and that one step draws the finished card, the chip on a marked line and "archived", with no index on the server.

A person is always `{"id":"ann","name":"Ann"}`, the stamp the server takes from the enrolled device. No request body can supply one.

Recurring fields mean the same on every kind:

| Field | On | Meaning |
| --- | --- | --- |
| `request` | The first line a person's request writes, whatever its kind | The id the device made for that request: 1 to 64 ASCII letters, digits or hyphens. It is how [a repeat is recognised](#a-send-repeated). |
| `line` | A line the server writes as the effect of an earlier line | The number of the line that caused it |
| `session` | Every line about one thread | The thread |
| `handle` | `born`, `shared`, `reply`, `interrupted`, `milestone`, `archived` | The handle when the line was written. A handle can be reused after a retirement, so a face draws an old line from its own `handle`, never from today's table. |
| `name` | `born`, `shared`, `reply`, `interrupted`, `milestone`, `standup_item` | The thread's title when the line was written, also when a repair writes it later |

Each kind's section lists all its fields; a field is on a line only where that section names it.

**One effect, one receipt.** An effect is what one act of one line does to one session, and that pair is its identity. Every act with an effect names a session in its stored form (`start` and `call` store the session the server made), and two acts of one line never name the same session. A line the server writes as an effect carries both `line` and `session`, so the server can tell which act of a line is done. [When a step fails](#when-a-step-fails) says what each effect's receipt is.

An id a line carries is made before the line is appended, under the channel's lock: the session id and handle of a thread it starts, the id of a ruling it makes. A line never carries a number only a later write can give. A task's number is one of those, so no line stores it; a face finds the task by the line it cites.

| Kind | Written when | Shape owned by |
| --- | --- | --- |
| `message` | A person sends a line | This page |
| `born` | A thread starts in the channel | This page |
| `reply` | A thread's turn ends normally | This page |
| `visual` | A checked visual or revision is shared by its owner | This page |
| `asked` | A thread placed here has a question or plan open | This page |
| `interrupted` | A thread's turn is stopped, fails or runs out of its limit | This page |
| `milestone` (not built) | A thread announces major progress | This page |
| `setting` | The topic, listed people, archive state or who gets asked first changes | This page; who gets asked first in [Channel scenes](channel-scenes.md#who-gets-asked-first) |
| `archived` | A thread is kicked or retired | This page |
| `refused` | A delivery, thread start, ruling or task write was refused | This page |
| `marked` | A person marks a line | [Channel scenes](channel-scenes.md#marks) |
| `away` | A person goes away or comes back | [Channel scenes](channel-scenes.md#away) |
| `standup`, `standup_item` | A standup is asked and each agent's part lands | [Channel scenes](channel-scenes.md#standup) |
| `shared` | An old chat's member joins its channel, or a retired thread returns | [Old chat conversion](#chats-made-before-this-design), [Back](#back) |

Older line kinds are read and never written: `joined`, `removed` and `unaddressed` draw nothing, and an `interrupted` line with no `how` is drawn from its `text`.

### message

```json
{"id":4812,"at":1795680123456,"kind":"message","from":{"id":"ben","name":"Ben"},
 "text":"@forge why are batches 17 and 23 failing?","request":"7f3c2a9e",
 "acts":[{"act":"steer","session":"20261126-141002-9a1f","payer":"ann"}]}
```

`acts` records what the server did with the line, in the shapes under [Acts](#acts); an empty list is plain talk. `from` is absent for a key with no person. `device` is the enrolled device the line was written on, kept because some questions are answered only from a person's own device. `canvas_point` is on a line that [points at a canvas](canvas.md); reads of the log leave it out. Older lines carry `to`, `members` and `reason` instead of `acts`; they are drawn as talk.

### born

```json
{"id":4814,"at":1795680125000,"kind":"born","session":"20261126-141205-77c0","handle":"kite",
 "name":"Find the contacts with no email","model":"sol","payer":"ben",
 "by":{"id":"ben","name":"Ben"},"line":4813,
 "told":{"topic":"Ship the import by Friday.","rulings":8}}
```

The card sits at this line.

| Field | Type | Meaning |
| --- | --- | --- |
| `line` | line number, optional | The `message` line that called the thread. Absent on a direct start or a copy. |
| `request` | string, optional | On a `born` line with no `line`: the `request` of what started the thread, copied from the Start |
| `name` | string | The title at birth: for a thread a line started, the calling line without mentions, cut to its first seven words by `first_words`, or the handle when nothing is left |
| `model` | string | The model, as the model list names it |
| `payer` | person id, optional | Absent when the session has none |
| `by` | person, optional | Who started it. Absent for a key with no person and on a repaired `born` line. |
| `resident` | string, optional | The resident's name when the thread is a resident's; `handle` is then that name, except on a [fresh](#sending-a-line) call |
| `told` | object | What the thread is given at birth, so the card can show it: `topic`, absent when the channel had none; `rulings`, how many standing rulings the project held |
| `copy` | object, optional | On a dragged-in copy, in [Channel scenes](channel-scenes.md#a-session-from-another-server) |

### reply

```json
{"id":4830,"at":1795683700000,"kind":"reply","session":"20261126-141205-77c0","handle":"kite",
 "name":"Find the contacts with no email","text":"419 contacts have no email. The list is in out/no-email.csv.",
 "end":212,"answers":[4813],"worked":true,"ms":3541000,
 "files":[{"entry":209,"name":"no-email.csv","line":"419 contacts with no email","bytes":18342}],
 "answered":[{"ask":96,"asked":1795681880000,"for":"ann",
              "by":{"id":"ann","name":"Ann"},"text":"Leave out the archived contacts","at":1795682000000}]}
```

Every turn of a thread that ends normally with closing words writes one reply line in the thread's channel, whoever started the turn and from where, because the feed, the thread's `end` and turn repair read it ([the exact rule](#replies-stops-and-milestones)).

A steer cut writes no channel line. The next ordinary end uses the continuation's own closing words and also carries the cut turn's channel answers, delivered files and question answers; if the continuation is stopped, its interruption carries the combined channel answers.

| Field | Type | Meaning |
| --- | --- | --- |
| `text` | string | The turn's closing words |
| `end` | entry number | The record entry of the turn's end. With `session` it identifies the reply. |
| `answers` | line numbers, at most 64 | The lines of this channel whose input the turn took, oldest first; the newest 64 when more. Empty when it took none: a turn started from the thread's own view, a helper's report, a schedule or mail. |
| `worked` | bool | The turn used tools |
| `ms` | number | How long the turn ran |
| `files` | list, at most 8 | What the turn delivered: `entry`, `name`, `line` (the agent's one line about it) and `bytes`, absent for a URL. A face draws the size from `bytes` and any other description only from `line`. A file opens through `GET /v1/sessions/{id}/deliveries/{entry}`. |
| `answered` | list, at most 4 | Answers the thread's questions received since its previous turn end, newest last: `ask` (the question's entry), `asked` (its time), `for` ([the person it was for](people.md#who-a-question-is-for), absent for nobody), `by` ([whoever answered](people.md#first-answer-wins), absent for a key with no person), `text` cut at 240 characters, and `at` |

`files` and `answered` let a finished card show its files, "Ann answered", what was asked and how long the answer took without asking the session.

**A reply is drawn once, and only when it answers a line.** The feed is in write order, and a later turn never redraws a line above it. The birth's own answer (the reply whose `answers` holds the calling line) is drawn in the thread's card when the device holds the `born` line, otherwise at its own line ([Cards](#cards)). Every other reply with non-empty `answers` is drawn at its own line as a full answer card: the whole text, its files, the questions it answered, its marks and a way to open the thread, all from the reply's own fields. It counts as new, may alert and can be the `preview`. An `interrupted` line that answers lines is drawn the same way.

A reply with empty `answers` draws nothing in the feed: no line, no change to the card, no arrival in the jump bar, no alert, no "New" divider; never the `preview` and never context for another agent. The person who started that turn reads it in the thread's own view. The server still writes it, for the thread's `end`, its idleness and turn repair. That keeps the promise that an agent speaks unaddressed only for a milestone.

**A thread steered from another channel** answers there too: its reply is written in its own channel with only its own channel's lines in `answers`, and one copy in each other channel a line came from, with that channel's lines. The copies are equal but for `id` and `at`. No line cites another channel's line number, and a copy adds no table entry and moves no `at` or `end` anywhere.

### visual

```json
{"id":4834,"at":1795683850000,"kind":"visual","session":"20261126-141205-77c0","anchor":214,"revision":218}
```

| Field | Type | Meaning |
| --- | --- | --- |
| `session` | session id | The owner of the visual and its immutable checked files |
| `anchor` | owner entry number, optional | The owner's first entry for this visual. Omitted on that first notice, where `revision` is also the anchor. |
| `revision` | owner entry number | The exact owner entry shared in this channel |

The channel log keeps only this numbered notice, not the fallback text, manifest path, digest or file bytes. Normal pages and events add `text`, `file` and `digest` from that owner entry, and the anchor may carry `latest: {id, text, file, digest}` for the channel's newest notice on it. Raw reads and cursors stay as written. If an owner entry cannot be read, the notice stays in the stream without the details. A revision updates the anchor's row rather than adding one, and is neither talk nor a turn reply.

The owner entry is saved before its notice. A thread can owe one notice: another shared publication must repair it first or fail before saving another owner entry. Repair reads the exact owed entry only in the same active, non-retiring placement. A later owner-only edit does not reach an old channel, even if the owner rejoins it. Readers get checked files through the owner's files route.

The channel keeps display hints for 256 revised anchors, including ones whose owners left; unedited anchors take no slot. A new pair at the cap evicts the one whose newest revision has the oldest line, without touching thread receipts; a sparse read of an evicted anchor draws the revision its own line names. Live and resumed streams still carry every revision. The hints are one in-memory table changed under the channel's lock as each notice is appended. The checkpoint saves it with its own `through`, which can be ahead of the file's; a load takes into the hints only notices after that, since an older one could bring back an evicted pair, and refuses a file with more than 256 hints or hints ahead of the log. A thread's `projected` receipt is saved with its placement and can be ahead of `through`; after restart a notice can only raise it, on a matching thread, after that placement's line.

### asked

```json
{"id":4836,"at":1795683900000,"kind":"asked","session":"20261126-141205-77c0","handle":"kite","entry":231}
```

| Field | Type | Meaning |
| --- | --- | --- |
| `session` | session id | The thread that asks |
| `handle` | string | Its handle in this channel when it asked |
| `entry` | owner entry number | The question's entry; with `session` it is the question's id |

While a thread is placed in a channel (born or shared there, not kicked or retiring), each open question, a plan waiting for Go included, has exactly one `asked` line there, so a face draws it in the talk where it was asked. The session writes it from its own lines, under the channel's lock: when the question opens, when the session acknowledges a placement, share or return, and when the placement is repaired (on load, turn end and input). A summary read that finds an open question without its line [puts the session in its channel's set](#loading-a-channel). A question open when its thread is shared again gets a line at the new placement, after the `shared` line. A question opened while the thread is kicked gets none until it is brought back. A helper's question to its parent gets none.

The line holds no text, options or answer: the record stays the only authority. A row's open ask carries `line`, its `asked` line in the channel the thread is placed in. A face draws the question from that ask at that line, with [its reason and recommended option](people.md#who-a-question-is-for). After the answer, no ask names the line and a face draws nothing there unless it holds the reply whose `answered` names that entry.

A question can have more than one `asked` line (shared again, or an older server dropped the table of lines). A face draws it only at the line its row's `line` names. A face that does not hold that line fetches `…/open/entries?after=<line − 1>` and draws it only when the first line returned has that number. An ask with no `line` is drawn at no line, never on its card. Tab in a channel goes to the oldest open question of its placed threads: to its `asked` line when the face holds it, else to a card of its own thread the face holds, else it opens the thread. A needs-you list or alert follows the same order and never lands on another thread's card.

An `asked` line is not talk: never the `preview`, no "New" divider, not new past `seen.line`, never context for another agent, and it alerts nobody, because the question's own push already went out.

### interrupted

```json
{"id":4841,"at":1795684000000,"kind":"interrupted","session":"20261126-141002-9a1f","handle":"forge","name":"Import contacts",
 "how":"stopped","text":"The turn was stopped.","end":530,"answers":[4812],"by":{"id":"ben","name":"Ben"}}
```

`how` is `stopped`, `failed` or `limited`, the three ways a turn ends unfinished, with the server's sentence in `text`. `end` and `answers` mean what they mean on a reply, and the line goes in the same channels a reply would. `by` is the person who pressed Stop: it is read from the Stop in the thread's own record, so a line [restored after a crash](#when-a-step-fails) has it too, and it is absent for a key with no person.

### milestone

Not built. The planned shape:

```json
{"id":4850,"at":1795685000000,"kind":"milestone","session":"20261126-120000-41aa","handle":"wren","name":"Onboarding build",
 "text":"All 7 tasks are merged and the final gate is running."}
```

### setting

```json
{"id":4860,"at":1795686000000,"kind":"setting","by":{"id":"ann","name":"Ann"},"request":"t41c","topic":"Ship the import by Friday. Invoice tests stay green."}
{"id":4861,"at":1795686001000,"kind":"setting","by":{"id":"ben","name":"Ben"},"request":"i7d2","people":["ben","ann","sam"]}
```

A setting line carries the whole new value of exactly one of `topic`, `people`, `conn` or `archived`. A `people` change replaces the list, `null` meaning everyone; `left: true` records `/leave` by the caller. `by` is absent when the server applied a deadline. A line a person's request wrote carries its `request`; one written as another line's effect carries `line`. See [Managing channels](#managing-channels).

### archived

```json
{"id":4870,"at":1795687000000,"kind":"archived","by":{"id":"ben","name":"Ben"},"request":"k3f0","session":"20261126-141002-9a1f","handle":"forge"}
{"id":5210,"at":1796900000000,"kind":"archived","session":"20261125-090000-11aa","handle":"ledger","idle":true,"end":77}
```

Both remove the thread's entry and release its handle. A `/kick` carries its author and request; a kick written by `/archive` carries only its author, the setting after it holding the request. The server's own retirement carries `"idle":true` and neither. Either can carry the entry's last posted `end`. [Kicked and retired](#kicked-and-retired) says what happens to the work.

### refused

```json
{"id":4880,"at":1795688000000,"kind":"refused","line":4879,"session":"20261126-141002-9a1f","text":"Ann answered first: Wait for the 5 PM backup."}
```

Written when a session refuses what line `line` handed it, when a thread that line was to start could not be started, or when the server [gave up on an effect](#when-a-step-fails) of that line. For a thread delivery, `session` names the thread, even one never made. A final refusal to write a ruling or file a task has no `session` and does not block the next line. A recorded refusal is final; the act is never tried again. A face draws it under the calling line. It is never shown to a model.

## Sending a line

A line acts on an agent only if it tags it or names its thread in `to`. The line above the composer says what a send will do, the send carries that promise, and the server refuses a send whose promise it cannot keep. Nothing is written when it refuses.

```http
POST /v1/channels/crm/messages
{"request":"7f3c2a9e","seen":4811,"text":"@forge why are batches 17 and 23 failing?",
 "intent":[{"act":"steer","session":"20261126-141002-9a1f","payer":"ann"}]}

200 {"line":4812,"acts":[{"act":"steer","session":"20261126-141002-9a1f","payer":"ann"}]}
```

A send that starts a thread is answered with the session and handle the server made:

```http
POST /v1/channels/crm/messages
{"request":"9b1e44d0","seen":4812,"text":"@sol find the contacts with no email",
 "intent":[{"act":"start","model":"sol","payer":"ben"}]}

200 {"line":4813,"acts":[{"act":"start","model":"sol","payer":"ben","session":"20261126-141205-77c0","handle":"kite"}]}
```

| Field | Type | Meaning |
| --- | --- | --- |
| `request` | string | An id the device makes before its first try and keeps across retries |
| `seen` | number, optional | The newest channel line the device held when it first tried this send. The send box keeps it, so every retry carries the same value. It bounds the search for an earlier copy. |
| `text` | string, 1 byte to 1 MiB | The line |
| `to` | session id, optional | Steer one member thread without parsing mentions. Like any person's message, it leaves an open question open. Cannot be combined with a command, channel hashtag or preview. |
| `intent` | list of acts, optional | What the who-will-act line showed. Required for a command with targets or confirmation; optional otherwise. |
| `fresh` | list of resident ids, optional | Mentioned residents that get a new thread with fresh context and its own card, under a generated handle, even when they already have a thread here. Each must be a configured resident the text mentions, not a person's name, listed once. Cannot be combined with `to`, a command, hashtag or preview. A face offers it only when the resident already has a thread here. |

### Acts

An act is one thing a line does. The same shapes are used in `intent`, the response and the stored `acts`; in the response and stored line, `start` and `call` also carry the `session` and `handle` the server made.

| Act | Shape | Effect |
| --- | --- | --- |
| start | `{"act":"start","model":"sol","payer":"ben"}` | A new thread of that model, born in the channel, with the line as its first instruction |
| call | `{"act":"call","resident":"harvey","payer":"ben"}` | A new thread of that resident in the channel; whoever calls it in pays |
| steer | `{"act":"steer","session":"…","payer":"ann"}` | The line is that thread's next instruction |
| answer | `{"act":"answer","session":"…","ask":188,"payer":"ann"}` | The line's text answers that thread's oldest open question, as a typed answer |
| tell | `{"act":"tell","person":"ann"}` | That person's devices are alerted; no agent acts |
| task | `{"act":"task","for":"ann"}` | A task for that person, citing the line |
| agreed | `{"act":"agreed","on":4810}` | Marks line 4810 as agreed |
| command | [Command act](#commands) | Runs a command and names its target and resulting state when applicable |

`payer` is whose sign-in the resulting turn runs on: the sender for `start` and `call`; for `steer` and `answer`, the payer in the thread's table entry, which the server and every face hold with or without a row. It is absent for a thread with no payer and on [a server with no people](#a-server-with-no-people); in the check an absent `payer` equals only an absent one. Steering never moves it.

### How the server reads a line

Under the channel's lock the server reads `to` as one `steer` without parsing mentions. Without `to` it works the acts out from the text. A face does the same lookup on each keystroke from what it already holds, with no request.

1. A line that starts with `/`, then letters, then a space or the end, is a command. A word in the [command table](#commands) runs; any other is refused with 400. `/srv/crm is full` is not a command, because a `/` follows the word.
2. A line whose first word is `#action` is a `task` for the person named right after it, else for the sender. A line that is only `#agreed` is `agreed` on the newest `message` by a different person that has no ruling, among the newest 64 lines.
3. Otherwise each distinct mention, in order of first appearance, gives at most one act:

| The handle names | Act |
| --- | --- |
| A model, by one of the family names | `start` |
| A resident with no entry in this channel's table | `call` |
| A thread in this channel's table (a resident's included) whose row has a question a program is waiting for | `answer` |
| A thread in this channel's table otherwise, one an earlier line is still starting included | `steer` |
| A thread in another channel's table | `steer` |
| A person | `tell` |
| Anything else: a name nobody holds, a retired thread's old handle, a name [reserved](#handles) for a session whose `born` line is not written yet | none |

A resident listed in `fresh` gives `call` whatever this channel's table holds, and its thread is never entered under the resident's name.

4. A mention naming a session an earlier mention of the line already named gives no second act. A line with no mention has no acts. A line with more than eight acts is refused.

Rules 1 and 2 leave no other acts: a mention in a command or `#action`/`#agreed` line is the command's or task's argument. An unknown name is never a refusal; it is talk.

Whether a thread has a question a program is waiting for is read from its row in memory, never from its record, so reading a line costs no disk. `ask` is the oldest of those questions on that row, not one the agent asked with `message`. A thread with no row (idle longer than the lists keep it across a restart) is steered. The terminal and the server use the same choice from the row.

**In a thread's own view** a line is one of two things. A line with a mention, or that begins with a channel command name, `#action` or `#agreed`, is a channel line: the face sends it to the thread's channel and the rules above apply, so `/aside wait for the demo` typed there is an aside, never an instruction. Any other ordinary line is the thread's own: the terminal uses the same choice of question as a mention, and the line above the composer says what will happen. An answer goes through [the question's own route](people.md#first-answer-wins); if no program is waiting for an answer, it is input on `POST /v1/sessions/{id}/input` and the agent's questions [stay open](open-questions.md). An explicit answer is for the selected question. For a thread, the input route and the typed answer's route refuse a line that begins with a slash name in the command table, and the input route a skill whose whole name is a command's in any ASCII case, with 409 "That is a channel command. Send it in #crm." In a session in no channel every line is input, and a mention does nothing.

### The check

After checking the caller's authority, the server looks for [an earlier copy of the request](#a-send-repeated) and answers a repeat as it answered the first time: a retry of an accepted send is never refused because the channel moved on. For a new request it compares the acts it read with `intent`, in order, ignoring `session` and `handle` on `start` and `call`. Equal, it appends the line. Different (a thread finished or was archived, or a handle changed hands since the device last heard), nothing is written:

```http
409 {"error":"That would do something else now. Check the line above the box and send again.",
     "acts":[{"act":"steer","session":"20261126-141002-9a1f","payer":"ann"}]}
```

The face puts the text back and redraws the who-will-act line from `acts`. If a face's lookup and the server's ever disagree, the result is this refusal, never a silent wrong act.

Other refusals use `{"error": sentence}`: 400 for empty text or over 1 MiB, an invalid `request`, an unknown command, `#agreed` with no line to mark, or more than eight acts; 422 for a missing required `request`; 403 for a write that needs a named person ("Only a person's own device starts an agent." for a start or call); 404 for a missing channel; 409 when a `start` or `call` finds the channel [full](#on-disk-and-in-memory); 503 when it is [behind on its deliveries](#on-disk-and-in-memory).

A send with `to` gets 400 for a command, hashtag or preview ("Send a plain message to the thread, without a command, hashtag or preview."), or a session that is not a member thread ("Choose a thread that already belongs to this channel."). A send with `fresh` gets 400 for `to`, a command, hashtag or preview ("Start fresh in a plain message, without a thread, command, hashtag or preview."), or a listed id that is not a resident the line calls, or is listed twice ("Start fresh only with residents named once each in the line.").

**Checked before the line is written:** only what memory answers: the model is a family name, the resident is configured, the sender is a named person for every act that makes them a payer, and the table has room. A sign-in is not checked; that would put a network call on the sender's wait.

**What can still fail afterwards.** The effects task makes the session before the `born` line ([Starting](#starting)), preparing what the Start needs: the channel's folder can be read, the project's settings load, the model's profile, default effort and speed resolve, and a called resident can start a thread. A failure that would recur (the folder is gone, not a folder or closed to the server; the settings do not parse; the resident is no longer configured) is the act's outcome: a `refused` line under the calling line, the handle freed, no card. A disk or system error is logged and [tried again, eight times at most](#when-a-step-fails), while `through` waits; if the last try fails, the act is refused too. If the payer has no usable sign-in for the model, the thread is born and its first turn fails with the usual sentence: the card shows it stuck and an `interrupted` line records it.

### A send is acknowledged after one log write

The server answers a send as soon as its line is appended and synced. Nothing a session does is on the sender's wait. Under the channel's lock the server reads the line, checks the intent, makes the session id and handle a `start` or `call` needs and [takes the handle](#handles), appends and syncs the line, queues it on the effects queue if it has an effect, and answers. One task per channel carries out queued effects in line order. A send with `start` or `call` into a channel [at its cap](#at-a-cap) first checks there are enough seats or retirees for every birth, then appends one retirement per seat it needs.

Delivering into each thread's record before answering, as the old chats did, made acknowledgement grow with the number of members (58 ms with 50); one write keeps it flat.

### A send repeated

A request whose `request` id the channel has seen from the same person is answered as it was the first time and writes nothing. If the id belongs to a different write, 409 "That request id was already used for another write". Keys with no person count as one sender, as does every device on a server with no people. This holds for every route that writes a channel line (send, command, mark, `conn`, copy), because the first line each writes stores the id, and for an aside in the aside log. Each takes the optional `seen` with the same meaning; for an aside it is the newest aside held, and the search is over the aside log with its own 64 ids. The answer is rebuilt from the stored line, which holds every field any of these routes answers with.

The server looks in three places, only the last under the channel's lock:

1. The newest 64 ids this channel has written since it loaded, each with its person and line.
2. The log, read from the end: the lines after `seen`, at most the newest 4,096; without `seen`, the newest 256. A `seen` past the last line is treated as absent.
3. Under the lock, the ids in memory again, which now hold whatever was appended since step 2. If more than 64 lines were appended meanwhile, the server lets go of the lock and reads those as in step 2, at most three times; a channel that outruns it a fourth time has the request treated as new.

A caught-up device reads a line or two. A device that was offline pays once for the lines it missed, up to 4,096; the search finds the id in the raw bytes and parses only a line that holds it. On ZFS that read dominates (about 5 ms per 1,000 lines); nobody else waits for it because it holds no lock.

The limit: a request whose first copy landed more than 4,096 lines before its retry, or 256 without `seen`, is written a second time. Within that, a phone that lost the answer and reconnects a day later gets its own line back.

## What an agent is told

An agent is told channel talk only at the moments below. A line addressed to nobody or another agent reaches it only as context, marked as not an instruction. Asides, presence and another thread's work never reach it.

| Moment | What it is given | Starts a turn |
| --- | --- | --- |
| It is born from a line in a channel | The project's rulings (memory's opening), the topic, the open log's path, the calling line as a person's instruction, and the newest 10 lines of talk from the 15 minutes before it, 4 KiB in all | Yes |
| It joins with no calling line: started outside or converted from an old chat | The project's rulings, the topic and the open log's path. No context lines. | No |
| A retired thread returns with [Back](#back) | The `channel_joined` notice with the restored handle at its next model message, if still placed there | No |
| A line in its own channel is addressed to it, as an instruction or an answer | That line, stamped with the person, and the talk after [its heard line](#the-heard-line-and-the-order-of-writes): the newest 20 lines, 4 KiB in all. With no heard line yet, what a newborn is given. | Yes |
| A line in another channel is addressed to it | That line only, stamped with the person and worded with that channel's name | Yes |
| A turn opens a conversation, or starts after a new page or the last turn's end, on input from its own view, mail, a timer or a job ending | If it has a heard line, the newest 20 lines of talk after it, through the channel's done line, 4 KiB in all, before the input | Already starting |
| A question it asked is answered on the question itself, or a mark lands on one of its lines | The answer with every note written on the question before it, or the mark, each stamped with its person | An answer, Go and Not this do; a filed step does not |
| A ruling is agreed in its channel | The ruling, as a notice | No |
| It goes and looks | Whatever it reads in the open log with its own tools | No |

Context lines are [talk](#words) only. The thread's own lines are left out, and each line's text is cut at 1 KiB with a pointer to the whole line. Context is saved in the session as `Heard` lines before the instruction, oldest first; a `Heard` line carries no instruction and starts no turn. Older talk is not written; the thread knows the log's path. A thread catches up at a turn's opening only in a live channel, only when every input opening the turn comes from outside any channel, only if a message fits the facts, and not while retiring; refused input writes none, and the heard line moves so no talk is given twice. The usual limit and count for omitted facts (`heard_left_out`) apply. A ruling notice is read at the next model message; at most the newest three ride along with a count of the rest.

### The heard line and the order of writes

Context before a delivery is worked out from the thread's heard line, never matched against what was written before. A thread has one **heard line** for its own channel: the highest line of that channel it holds as the `line` of a `Message` or `Reply` heard or of an input's `room`. Nothing else moves it (not a `Ruling` or `Filed` notice, a `Joined`, a `Body::Channel` line, or another channel's line), and it only rises.

Since a channel's effects run in line order, **the delivery of line L from the thread's own channel is done when its heard line is L or more.** There is no request key beside it and no window of remembered ids to fall out of. Catch-up stops at the **done line**, which the effects task publishes in memory under the channel's lock as each line's effects finish (a delivery or its `refused` line), so catch-up cannot move the heard line past a delivery still in progress. `through` can trail it by many lines. (A `refused` line for the act [is looked for first](#when-a-step-fails): a refused delivery never moved the heard line and is not tried again.)

A delivery of line L from the thread's own channel, to a thread whose heard line is C:

1. If C is L or more, it is done and nothing is written.
2. The context is chosen: the talk lines after C and before L that are not the thread's own, newest first, until 20 are chosen or their cut texts come to 4 KiB. A thread with no heard line yet (born from L, or joined with no calling line and addressed for the first time) instead gets the newest 10 talk lines before L whose `at` is within the 15 minutes before L's, under the same 4 KiB.
3. The chosen lines are written oldest first, in one save, each as a `Heard` line carrying its line number.
4. The input is saved, carrying L.

The choice reads only lines before L, which never change, so it is the same whenever it is made.

Steps 3 and 4 are two saves on the session's front (`controller/in_channel.rs`), so a message sent from the thread's own view can land between them. An input the session refuses (an answer to a question no longer open, or anything it would refuse from its own view) leaves the context in place, which starts nothing, and the effects task writes the `refused` line.

A crash between the two leaves the heard line at the newest line of context. The repeat starts at step 1 with it, finds nothing newer before L, and saves the input alone. An input is never written twice, because its own line moves the heard line to L.

**A line from another channel** is delivered alone: steps 2 and 3 are skipped and the heard line does not move. Its receipt is a smaller mark: for each other channel that has delivered to it, the session's summary keeps the newest line of that channel it holds as an input's `room` (at most one per channel, 256). The delivery of line L from channel B is done when the mark for B is L or more. The mark never chooses context.

A save is on disk when it returns, so a line is never behind `through` while its delivery could be lost.

### What is saved

What a thread was given is saved with it, never recomputed:

- An input from a channel line carries `room` (the channel), `line`, `born` on the input that starts a thread, the `topic` it was told at birth, and the mark that steered it.
- `Heard` lines: `Message` (`from`, `text`), `Reply` (`name`, `text`), `Joined` (in the same save as the Start of a session started in a channel with no calling line, with its `topic`), `Ruling` and `Filed`.
- An answer from a channel line is an input like any answer, with `Origin::Answer { ask, option }` and the channel and line in its `room`, so every input a channel line caused names its channel and line in one field, and the lines a turn answered [come from the session alone](#replies-stops-and-milestones). An answer on the question's own route has no `room`.

Every added field is optional when read and left out when empty or false.

The model's words live in `crates/server/src/record/text/input.toml` (`channel_born`, `channel_joined`, `channel_cross`, `channel_answer`, `channel_block`, `channel_heard`, `channel_reply`, `channel_read`, `channel_ruling` and friends), rendered from the saved fields; the words for marks are in [Channel scenes](channel-scenes.md#marks). An input with `born` gets `channel_born`; an explicit answer gets `channel_answer`. Other instructions read `Name: text` in the thread's own channel, as do direct inputs from a named person, and `Name in #channel: text` from another channel; an unnamed sender is "the person". Heard talk is quoted with `> ` and a blank line before the instruction. A `Joined` line or `Shared` entry gets `channel_joined`. A new page gives the active channel's facts as `channel_joined` and carries a birth prompt without its header.

Only a person's words carry a person's authority; context lines identify agents as agents. Every input carries the person the server authenticated.

## A thread in its channel

### Which sessions are threads

On a server with people:

| The session | In a channel | Handle |
| --- | --- | --- |
| Started by a line in a channel (`start`, `call`) | That channel | From the list; a resident's name for a resident, except a [fresh](#sending-a-line) call's |
| Started by a named person any other way, a copy made with `/new from here` included | Its project's channel, by default | From the list |
| A top-level session an agent starts on the same server | As its starter: none if the starter is in no channel, else its own project's channel | From the list |
| A helper | Never a thread; its row carries its parent's `channel` | None |
| A resident's home, a resident's own threads, a scheduled or watch run, the nightly pass | None | None |
| Started by a key with no person | None; listed for everyone | None |

On [a server with no people](#a-server-with-no-people) only the first row and the helper's apply, plus a session started with `channel` on `POST /v1/sessions` and each member of [an old chat](#chats-made-before-this-design). No session joins by default there.

A session in no channel is drawn in the lists and belongs to no card.

### Starting

The session's Start entry carries `channel`, `handle` and `request` (the request that started a thread with no calling line; its `born` line carries it too).

**A session is made when its Start is saved.** That one save opens it, with its request key and its `Joined` line when it has them, so there is no half-made session. A calling act names the session id it will have; if that id nevertheless has a Start whose channel and handle are not the act's, the act is [refused](#when-a-step-fails) ("The server could not start this agent. Send it again."), never delivered into the unrelated session.

**The Start is written before the `born` line, always.** No card is ever drawn for a session that was never made.

**With a calling line** (`start`, `call`), every step after the first is the effects task's:

1. The `message` line, its act naming the session id and handle.
2. The Start, by a create with that fixed id, from the channel and the line: the folder, the model or resident, the sender as payer, the model's default effort and speed, `channel` and `handle`.
3. The `born` line, citing the calling line and the session.
4. The thread's context, then its [first input](#the-heard-line-and-the-order-of-writes).

A start that fails at step 2 for a recurring reason writes only a [`refused`](#refused) line, final. A refusal at step 4 leaves the card idle and the refusal under the calling line.

**Without a calling line** (`POST /v1/sessions` or a dragged-in copy), the steps are on the request's own path, answered after the last:

1. The channel is chosen under [the server-wide lock](#handles), or [made](#creating-a-channel) when the session joins by default and its folder has none. Under the channel's lock [the cap is checked](#at-a-cap) and a place counted; inside it, under the server-wide lock, the handle is reserved. If step 2 fails, both are let go and the request fails.
2. The Start is written with `channel`, `handle` and `request`, and the thread's `Joined` line in the same save, so they exist together or not at all. The Start goes first here because it holds what a line cannot: the person's chosen effort, speed and folder, and a copy's source. **From here the request succeeds:** [the create request](#loading-a-channel) names the session, and the answer is `{"session","name"}` whatever becomes of step 3.
3. The `born` line is appended under the channel's lock, from the Start: no `line`, and the Start's `request`. The thread starts idle. A failed append is logged and puts the session in [the channel's set](#loading-a-channel); it does not fail the request.

If step 3 fails or the server dies before it, the session has no card until [the repair](#loading-a-channel) writes its `born` line. The task writes nothing if the table now has an entry for the session, a line holds its place, or the session no longer names this channel (retired meanwhile). If the Start's handle is still free the line uses it; if not, the thread gets a new handle on the `born` line. The last check and the append are one hold of the channel's lock, by the repair and step 3 alike, so the two never both write the line.

**The effect of a `born` line with no calling line** is one comparison, safe to repeat at load: if the line's handle differs from the session's, the session gains a `Body::Channel` `Shared` entry with no `by`, carrying the line's handle and telling the session ([Kicked and retired](#kicked-and-retired)).

`payer` is the person who started it. A resident called in records the caller as its payer; a resident with a thread in the channel is steered there, on that payer's sign-in, whoever tags it next.

`POST /v1/sessions` takes `channel` and an optional `request`. On a server with people a session that names no `channel` joins by default. It answers `{"session","name"}` and refuses with:

| Status | When | Sentence |
| --- | --- | --- |
| 404 | The channel does not exist | No channel #crm on this server. |
| 400 | The channel's folder is not the session's project root | #crm is for /srv/crm. Start there, or leave the channel out. |
| 400 | `channel` together with `resident` | A resident is called into a channel with @name. |
| 403 | `channel`, from a key with no person on a server with people | Only a person's own device starts a session in a channel. |
| 409 | The channel is [full](#on-disk-and-in-memory) | #crm has 1,024 agents at work. Wait for one to finish. |

A retried `POST /v1/sessions` is recognised by its [`request`](#loading-a-channel). A copy and `/invite` of a resident are recognised the same way when the channel's log has no matching line. A retry runs step 3 again when the table has no entry for the session yet.

### Replies, stops and milestones

A turn end of a thread posts at most one line in its channel, plus one copy in each other channel the turn took a line from.

| The turn ended | Line |
| --- | --- |
| Normally, with closing words and without a handover, whatever started it | `reply` |
| Normally with no closing words, as a handover, or as a close with no model turn | None |
| Any way, on a server with people, when every input it took came from a [standalone board](canvas.md) | None |
| Stopped, failed or out of its limit | `interrupted` |

The closing words are what the agent wrote after its last tool call: the turn's `Text` entries, trimmed, each call or new page discarding those before it, joined with a blank line (`record::closing_text`). The turn is a handover when any of its calls is the `handover` tool.

**What the line is made from.** It is read from the session's lines, so it can be written again from them alone: `end` (the end entry), `text` (the closing words), `answers` (each consumed input's `room` line in this channel, newest 64), `worked`, `ms` (from the first consumed input to the end entry; 0 with none), `name` (from the summary when written), `files` (the turn's `deliver` calls, newest 8) and `answered` (answers taken since the previous turn end, newest 4, with `asked` from the question entry and its saved [`for`](people.md#who-a-question-is-for)).

**How it is posted.** When a save ends a turn, the controller's follower has the session's front post it (`channel_repair`), beside whatever the session does next: posting holds up no turn. It posts every turn end after the entry's `end`, in order, skipping the turn Razor itself opened to have the session write its page. For a turn end at line E:

1. If the thread's entry has `end` of E or more, it is posted already.
2. For each other channel B a consumed input names: mark B as owed, then under B's lock append the copy, unless B already holds a line with this session and `end` after its `through`.
3. Under its own channel's lock, append the line; the entry takes `end` E and `at` that line.
4. Clear the marks.

The thread's own line is written last, so its `end` means every copy exists. An owed channel does not replace its `room.toml`, so the copy stays after its `through` until the thread's own line exists, and a repeat of step 2 finds it. The mark is set before the copy is appended, so a replace already under way cannot pass it. Each append is synced before the next step.

If an append fails, it is logged and tried again at [the effect waits](#when-a-step-fails), eight times at most. After that the marks are cleared and the line is owed until the session's summary is next read; a later turn end that does post moves `end` past it, and the earlier closing words are then only in the session. A copy the failed tries wrote can be written again by that repair once its channel's `through` has passed it. The effects task never holds a channel's lock while waiting for a session, so these appends cannot deadlock with a delivery.

**After a crash.** A turn end whose line was not written is found wherever the thread's summary is read ([Loading a channel](#loading-a-channel)): if the summary's newest turn end is later than the entry's `end`, the session goes into its channel's set and the four steps run again. A session with no entry owes its `born` line first, or is [being retired](#kicked-and-retired), and retirement posts what it owes. One case is found from the channels' files alone: a copy, among a channel's lines after `through`, whose thread's own channel holds neither a later `end` nor the line after its own `through`. That copy's channel is marked owed (no replace) and the thread goes into its own channel's set; the mark clears when the task has looked.

**A kicked thread** posts nothing while out of the channel, not even the interrupted line of the turn the kick stops. Committed copies stay. Each uncommitted copy checks the home channel's eligibility under both writer locks, in id order; after [Back](#back), the same check rejects copies at or below the returned thread's `end`.

These are the only ways an agent's work reaches the channel unasked, except a milestone.

**Milestones (not built).** An agent will announce one with the `message` tool: `{"type":"announce","to":"channel","text":…}`. The server, not the model, decides: it refuses a milestone from a session not in a channel's `threads` (a helper, a kicked or retired thread), from a quiet thread, a second within five minutes of the thread's last, or one over 240 characters; each refusal is the tool's result. Any other message type to `channel` is refused. The tool's description will say a milestone is for major progress only; that sentence ships with milestones, since a model should not be told of a feature no face draws.

### Kicked and retired

The Start names a session's first channel and handle. A later `Body::Channel` entry changes them: `Shared { handle }` sets the place, `Retired` clears it, each citing the channel and the line that caused it. Only a session that still names this channel is stopped or retired; for any other the effect is already done.

```json
{"id":531,"at":1795687000000,"kind":"channel","channel":"crm","line":4870,"change":"retired"}
```

**Kicked.** `/kick @agent` removes an active thread, the last one included; a thread whose card is still starting is refused with 409. The authored `archived` line removes the card and frees the handle as soon as it commits. Prior messages stay. A generated handle no longer names the session; a resident's name can make a fresh call, not steer the departed session.

The effect takes back the kicking channel's unanswered inputs that no request has carried yet, stops the turn or the wait under way (`Move::Stop`), and saves `Retired`. A same-channel line that arrives after the archive starts no turn. What the model has already been given cannot be taken back. Other inputs and the payer stay; ordinary work can continue from the session's own view. A mention already resolved in another channel can still reach the session while retirement is in flight; it is refused once the placement is removed.

A repaired birth checks the session's receipt and the channel's lines after `through` for an archive before it publishes, and never reads an unreadable line as proof of absence. A transient failure applying a kick leaves the line unfinished for retry; a permanent one writes a refusal and lets later effects proceed.

**Retired.** A thread nobody has touched for 14 days leaves the table by itself, so a channel's table holds the threads people still tag. Idle means its entry's `at` is 14 days old, compared in memory, and it is retired only if the session has no row or its row is neither working nor asking. The effects task retires idle threads [at startup](#loading-a-channel) and after finishing each `born` or `shared` line's effects, so a channel sheds threads as it gains them; [at a cap](#at-a-cap) the thread idle longest is retired whatever its age. There is no timer.

A retirement is one [`archived` line](#archived) with `"idle":true`, carrying the entry's `end` when it held one. The entry leaves `threads` and the handle is free. Its effect has two steps: if the session's newest turn end is later than the line's `end`, the session posts what it [owes](#replies-stops-and-milestones) (copies first, each skipped if already present after its channel's `through`); then it gains `Retired` and the row loses `channel` and `handle`. So a thread is never retired out from under a reply it owed. The card stays in history, drawn from its lines. Tagging a retired handle does nothing. A retired session is an ordinary session in no channel: it takes input from its own view and its turn ends post nothing.

A `shared` line carries the session's newest `end` when it joins, so nothing it did before joining is posted.

### Back

From a named device, **Bring back** on the old card or `/invite @handle` in the channel returns the same session to that channel with its existing payer. Neither starts a turn, reopens closed work nor makes a copy. A live or still-starting thread cannot be brought back, nor one whose kick is still being applied.

The card sends the session id, even for an old or idle-retired card. Typed `/invite` looks only for the newest authored archive of that free handle in the last 256 lines, within the page byte limit; use the card when the handle is in use or outside that window. A card restores the old handle if free and takes a free one otherwise.

The session's current `Retired` entry must point to the exact readable `archived` line for it in this channel. After rechecking the request and target under the channel's lock, the session's front takes a place and writes one authored `shared` line with `by` and `request`. Its `end` is the session's newest turn end at the append, not the archive's. The line installs the card, and the session then saves its own `Shared` line. Only later turn ends post here or are copied elsewhere.

### At a cap

A channel is full when its `threads` and held places come to 1,024. A send that starts, calls or brings back a thread, or step 1 of [a start with no calling line](#starting), checks for a place in one hold of the channel's lock:

1. It picks the retirable entry (no row, or a row neither working nor asking) with the oldest `at`, from memory. A send that starts a resident fresh never retires the thread under that resident's name.
2. With too few for every birth on the line, nothing is written: a send gets 409, and a session joining by default starts in no channel.
3. Otherwise it appends and syncs that thread's retirement line, then takes the place.

Two requests at the cap never count on the same retirement: the second finds the entry gone.

## Rows, ticks and the status feed

The status feed gains four line kinds here and a fifth, `follow`, in [Channel scenes](channel-scenes.md#looking-over-a-shoulder). A whole row is sent only when a slow field changes, and a device is sent only what it is showing.

### New fields on a row

| Field | Type | Meaning |
| --- | --- | --- |
| `channel` | string, optional | The thread's channel. A helper carries its parent's. |
| `handle` | string, optional | What a person types after `@` |
| `payer` | person id, optional | Whose sign-in its turns run on |
| `state_at` | milliseconds | When `state` last changed; a card's timer starts here. A parent changing its helper's state supplies the parent's record time, never earlier than the helper's last transition. A restart seeds the time from the session's newest entry; a remote stand-in without its owner's row has zero. |
| `steered` | object, optional | The newest instruction or answer a person gave it: `{"by":Answerer,"at":…,"text":…,"taken":bool,"channel":"desk","line":4812,"ask":188}`. `by` is [whoever gave it](people.md#first-answer-wins), absent for a key with no person; `text` is cut at 160 characters; `board` is true when the words were pressed or pointed at on a [standalone board](canvas.md), and where people share the server `text` is then empty for everybody; `channel` and `line` name the channel line it came from, possibly another channel's; `ask` is present for an answer. |
| `quiet`, `archived` (not built) | bool | The thread is quiet; the thread is kicked |

`steered` is set when the session admits an input whose origin is a person or an answer (own view, channel line or mark); `taken` turns true when a turn consumes it. The next replaces it. When the message is taken back, or the turn that read it is refused, it goes, and the one before it does not come back. Each change sends the row.

In the [morning review](channel-scenes.md#a-resident-answering-for-its-person), the answering thread's record has a separate `answered` entry keyed by the asking `session` and `ask`, its `entry` pointing to the answer input. A resident's answer carries `source` (its message call) and no `by`; a person's answer to a held question carries `by` and no `source`. A question Razor itself holds names no thread and has no receipt there; review surfaces have only `steered`.

`name` stays the title. `looked_at` and `seen` are the caller's own; other people's bookmarks arrive as [`seen` lines](people.md#bookmarks-and-seen). `asks` carry the fields in [People](people.md#who-a-question-is-for) and `line`, the question's [`asked`](#asked) line; a row carries `delegated` for [a resident's answers not yet reviewed](channel-scenes.md#a-resident-answering-for-its-person).

**Which rows a device is sent.** A row is sent when the session is in the set the saved views retain, or is live, not a resident's, and its parent (if any) is in that set (`visible` in `crates/server/src/api/status.rs`, with `live` and `rank` in `api/views/layout.rs`). Once sent on a stream, every later change to it is forwarded there. In addition, a session with an entry in a channel's `threads`, and each of its helpers, is always sent while the server holds a row for it, a resident's thread included.

### tick, channel, seen and here

A device opts in with `ticks=true` on `GET /v1/status` and names the stream with an id it makes, `stream`. Without `ticks=true` the feed sends a whole row whenever a field other than `last_activity` or `saying` changes, along with the saved-views lines and none of the four kinds below.

The first line is the `agents` snapshot, whose `server` object, each `servers[]` entry and every later `server` line carry `person` and `people` ([People](people.md#presence)). With `ticks=true` the snapshot is followed by one `channel` line per channel the caller is sent. When the server sends the snapshot again (the saved views' retained set changed, or the stream fell behind), it is followed by whole `channel` lines and a whole tick for every session in the stream's tick scope, so a stream that lost lines is made whole by the snapshot alone.

```json
{"kind":"tick","session":"20261126-141002-9a1f","doing":["Bash","cargo test --locked",1795680123000],"calls":[529],"calls_made":212,"last_activity":1795680123400}
{"kind":"channel","id":"crm","cwd":"/srv/crm","topic":"Ship the import by Friday.","topic_by":"ann","topic_at":1795680000000,
 "conn":{"holder":"ann"},"people":["ben","ann"],"rulings":8,"actions":3,"last":4812,
 "preview":{"line":4812,"from":{"id":"ann","name":"Ann"},"text":"three demos tomorrow. i'll take the morning ones"},
 "seen":{"line":4790,"at":1795679000000},"seen_by":{"ann":{"line":4812,"at":1795680200000}}}
{"kind":"channel","id":"crm","last":4814,"threads":{"kite":{"session":"20261126-141205-77c0","line":4814,"payer":"ben"}}}
{"kind":"seen","person":"ann","channel":"crm","line":4812,"at":1795680200000}
{"kind":"here","person":"ann","here":{"channel":"crm","thread":"20261126-141002-9a1f","typing":true}}
```

**`tick`** carries one session's fast fields, only those that changed: `doing`, `calls`, `calls_made`, `failed`, `context`, `last_activity`, `hour` and `cache`, typed as on the row, plus `saying`, which only a tick carries. Absent means unchanged; `null` means cleared (`"doing":null` when a tool finishes). With `ticks=true` a change to these fields alone no longer sends the row.

`saying` is the row's preview of the newest text the agent wrote in its running turn, cut at 160 characters; `null` from the turn's end until the next turn writes text; memory only, so after a restart no session has one. On a ticking stream a change to `last_reply` and `spoke_at` alone does not send the row either: `saying` carries the words while the turn runs, and the turn's end sends the final row. The server keeps only the newest values per session and sends a device at most four ticks a second per session and six paced ticks a second in all, oldest unsent change first. A slow reader gets fewer ticks, never a queue.

A tick cannot fill a gap, since absent means unchanged. So whenever a session enters a device's tick scope (its [shown set](#what-a-device-is-sent) changed, or the session was born or brought back), the server first sends one tick with every fast field, cleared ones as `null`.

After a whole `agent` row, that agent's next tick is whole, so a client that replaces its row and one that draws the latest tick over it both stay current.

**`channel`** carries a [Channel object](#the-channel-object), sent for each channel that lists the caller or is open on the stream, and every channel to a key with no person or on a server with no people. On attach it is whole. After that it is sent when a setting or the table changes or a line lands, at most twice a second per channel, holding `id`, `last` and only what changed: a changed setting or `preview` (`null` when cleared) and only changed `threads` entries (a removed one as `null`). A patch with `topic` replaces all three topic fields; an absent `topic_by` there clears the old author. A reconnecting device gets every object whole again.

**`seen`** carries one person's bookmark when it moves, and **`here`** one person's presence; both are in [People](people.md#bookmarks-and-seen).

### The Channel object

One shape describes a channel wherever it is sent: the `channel` feed line, `GET /v1/channels`, and the answer to `POST /v1/channels`.

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | string | The channel's id |
| `cwd` | string | Its project folder |
| `topic` | string, optional | Absent when none is set |
| `topic_by` | person id, optional | Who set the topic |
| `topic_at` | milliseconds, optional | When |
| `conn` | object, optional | [Who currently gets asked first, plus any offer](channel-scenes.md#who-gets-asked-first); `null` in a patch clears it |
| `people` | list of person ids | The people it lists: every configured person when `room.toml` has no `people`; empty on a server with no people |
| `archived` | object, optional | `{"by","at"}`; absent when live, `null` in a patch that restores it |
| `threads` | object | The table of threads, each entry `"forge":{"session":"…","line":4702,"payer":"ann"}`, `payer` left out when none, `resident: true` only for a resident's per-channel name. `at` and `end` are not sent. |
| `rulings` | number | How many standing rulings the project holds |
| `actions` | number | How many tasks were [filed from this channel](channel-scenes.md#tasks-from-a-line). It moves when the task's write finishes; a face showing the tasks reads them again then. |
| `last` | number | The newest log line; 0 for an empty log |
| `preview` | object, optional | The newest line of [talk](#words): `{"line","from"?,"handle"?,"text"}`, `text` cut at 120 characters |
| `seen` | object, optional | The caller's own [bookmark](people.md#bookmarks-and-seen); absent for a key with no person or a person who has not opened it |
| `seen_by` | object, optional | Everyone else's bookmarks, absent when there are none; later moves arrive as `seen` lines |

`GET /v1/channels` returns every channel, listed or not, whole, unpaged; the caps bound it. At every cap the thread tables alone could be about 42 MiB, so the server encodes one channel at a time.

### What a device is sent

A device tells the server what it shows with `PUT /v1/presence`, naming its status stream by `stream`, and that stream's feed follows it, even when the person has presence turned off (then it is shown to nobody). The fields are in [People](people.md#presence); `channels`, `threads` and `lists` choose the feed. A device shows a set (a Mac shows a channel, a thread beside it and a sidebar): up to four channels and four threads, and the feed sends the union. The selection lives with the open stream and goes when it closes.

| The device's latest presence | Rows | Ticks | Saved-views lines |
| --- | --- | --- | --- |
| `channels` | [The rows it is sent](#new-fields-on-a-row), on slow changes | The threads of each named channel and their helpers | None |
| `threads` | The same | Each named thread and its helpers | None |
| Both | The same | The union | None |
| `lists` true | The same | Every row it is sent, at most 1 a second each | Yes |
| A request naming none of the three | The same | None | None |
| None sent yet on this stream | Whole rows on every change | None | Yes |

`lists` adds to whichever row applies, and a session in a shown channel or a shown thread keeps the faster limit. The six-a-second limit holds for the whole set. A newly shown row's first tick skips the spacing if the stream sent no tick for it in the past second, and still counts toward later spacing. The selection lasts as long as the stream: presence lapsing after 30 seconds only hides the person from others. Rows are sent on slow changes everywhere because Home's "needs you" count comes from every row's questions. Saved-views lines go only to a device whose latest presence says `"lists":true`, sent once when it starts to; this matters more than ticks, because a changed view is resent whole and on a home with thousands of recent sessions they were 95 percent of a phone's feed.

A stream without `ticks=true` is never changed by presence.

## Cards

A card is drawn, never stored, from lines and rows the device already holds.

**A live card** is the thread's row, drawn at its `born` or `shared` line, which it never leaves. A tick redraws its live line and nothing else. Its text is only its birth's answer, when the device holds both lines; a later turn's answer is drawn at its own line. An open question is drawn at its [`asked`](#asked) line. The card's line can be older than the page held; the row alone serves wherever a live off-screen thread is shown (the pinned strip, who is here), and the device fetches the one line (`…/open/entries?after=4701&limit=1`) when the person jumps to the card.

**A finished card** is the `born` line plus the reply answering its calling line. Holding only the `born` line, it is drawn without an answer until the reply is read; holding only the reply, the answer is drawn at its own line ([reply](#reply)). No request is made, however many finished threads a channel holds: asking each session for its facts would cost a whole-record read each. An answered question comes from the reply's `answered`, who asked for the work from the `born` line's `by` and `at`.

**A thread being started** has a card before it has a row or `born` line: every device draws it from the stored `start` or `call` act (session, handle, model; a `call` says "resident" until born), titled from the line without mentions, first seven words, paid by the sender. The `born` line or row replaces it. A refusal removes it only if its birth did not land.

**A kicked thread has no active card.** Its authored `archived` line stays in the talk; [Bring back](#back) places the card at the new `shared` line.

**A failed card** shows why: the row's `error` (the provider's or server's sentence), else the interrupted line's text when that line ended the latest turn, else nothing. Its "Try again" sends "Try again." on the composer's route; there is no separate retry.

**The creature** is the one every list draws for that session: the row's `avatar` (`[brand.avatars]` or a resident's `avatar` setting), else one picked from the session id, never from the handle, which can change at a share.

**Jumping into old history from a link** shows the bare line and fetches the thread's facts from `GET /v1/sessions/{id}/agent`.

Talk is drawn inline and work is folded:

1. A thread's birth answer is drawn in its birth slot when the device holds the `born` line, otherwise at its own line: as a chat line if `worked` is false and the text is at most 240 characters, otherwise as a card.
2. A line that steers or answers a thread has, directly under it, a compact live line for that thread with a way to open it. It is live only while the row's `steered` names this channel and line: "sent" until `taken`, then working or asking as the row is. It retires when a reply or `interrupted` line answers that line. A turn running for any other reason never lights it, so a face never reads it from the row's state alone.
3. Any other reply that answers a line is drawn at its own line as a full answer card ([reply](#reply)); the thread's card does not change.
4. A steer never makes a second card. A plan waiting for Go is a question, drawn at its `asked` line.

The card's live line is `saying` when the thread has one, else `doing` (the tool and its target). A face draws a count with a bar only when `saying` holds exactly one "212 of 340" or "212 / 340" (digits, thousands separators allowed); anything else is words. The duration counts from `state_at`; a finished card shows `ms`.

The terminal draws no row for a `setting`, `archived`, `marked`, `away` or standup line.

## What a face works out

Some things a screen shows are sent by nobody; each face works them out from what it holds, by these rules, so the three faces agree. Servers are merged on Home, each item keeping its server and the name the app gives it.

The terminal's who-will-act line says what a send does ("Goes to Kite", "Tells Ann · no agent will answer", "Agree to line 12"). It and the `@` menu do not say whose sign-in pays. The iPhone and Mac apps omit the line in a thread's own composer.

A face keeps working against a newer server. A log line of an unknown kind is skipped, draws nothing and moves the cursor on; an unknown field is ignored; and an unknown feed line or field never costs a known line or the channel list. Each face's decode check is the opposite: it fails on any kind or field it was not taught in lines recorded from its server, so a change to these pages is caught when a face is built.

| Shown | How a face works it out |
| --- | --- |
| "Needs you" and its count | One per open question, by id, on a row the face is sent whose `for` is the caller or absent; one per row failed or out of its limit whose `payer` is the caller (on a server with no people, each such row with no parent that is not a resident's home); and one per question [a resident held](channel-scenes.md#a-resident-answering-for-its-person) for the caller and per `delegated` answer for the caller not yet reviewed. |
| The order of Home's groups, a sidebar's rows, a list of threads | What needs you first, longest waiting on top (a question's `at`, a failed row's `state_at`); then working threads, newest `last_activity` first; then the rest, newest `state_at` first. |
| "5 agents working" | Working rows with no parent that are not a resident's home. A thread being started counts; helpers do not. |
| "Yours" | Rows in no channel whose `payer` is the caller (every row in no channel on a server with no people), newest activity first, each with its `project` and a finished one's `last_reply`. |
| The one thread a channel's sidebar row names | The thread with the oldest open question for the caller; else the working thread with the newest `last_activity`, with its live line; else the thread of the newest `reply` line held; else "Quiet". |
| A channel's mark in a tab or list | The first that holds: a question for the caller on one of its threads; a question for someone else; a `reply` past the caller's `seen.line`; new talk past `seen.line`. |
| "Ben saw it 3:39p" under a question | The thread's [`seen` line](people.md#bookmarks-and-seen) for that person, when its `entry` is at or past the question's. A channel bookmark past the `asked` line says nothing here. |
| "Ann answered Patch" as a channel's newest line | The row's `steered`, when newer than the channel's `preview`: an answer on the question writes no channel line. |
| "Answered by Ann in 2 min" | On a finished card, `at` less `asked` in the reply's `answered`. While working, `steered.at` less the question's `at` when the face held the question open; otherwise no time until the reply lands. |
| The `@` menu, `/kick`'s menu, who is here | Residents from `GET /v1/residents`, the channel's threads from its table, models from `GET /v1/models` in order, people from the `server` object, in that order. A thread with a row is drawn from it; one without, with its handle and payer and no state. A resident with no thread here is drawn asleep. |
| An aside in a thread's own view | Drawn there when its `thread` names that thread, placed among the entries by `at`. "Aside about this" writes an aside quoting the line. |
| "Copy link" on a line | The face's own form from the server, channel id and line number; the server makes and reads no link. |
| "Ben was told" after a Stop | Drawn by the face that stopped a thread whose `payer` is another person, since [that payer is alerted](people.md#push-by-person). |
| "Left 1 min ago", "quiet for 1m" | The face's memory of when that person's `here` last changed; [`here.active`](people.md#presence). |
| A delivered file's second line | Size from `bytes`, "Delivered" and its time from the `reply`, anything else from the file's `line`. |
| "Reply" and "Mention" in a line's menu | Put the author's handle in the composer. A line does not cite the line it replies to. |
| A jump palette | Channels, threads the face holds rows for, and people, in the face's own order. |

## Commands

One table in the server (`crates/server/src/rooms/commands.toml`, served by `GET /v1/commands`) holds every channel command: name, argument, help and who-will-act sentences. Each face draws its menu and line from it; the server parses and obeys, and no face implements a channel command. The table supplies words only; the catalog lists only commands with live writers. A command typed in a thread's own view goes to its channel like any [channel line](#how-the-server-reads-a-line). If one slash word names both a channel command and a skill, a thread's composer selects the command; that skill is refused in a channel thread, even from a menu, and works in every other session. Face-only commands (`/keys`, `/view`, the terminal's `/join`, `/answer`, `/help`) stay with their face. `/away` works from any view, because [away belongs to the person](channel-scenes.md#away).

Command names are ASCII letters after a slash, followed by ASCII whitespace or the end. Leading whitespace is skipped when reading a command, `#action` or `#agreed` and its argument, while talk is stored as sent; a leading zero-width character (U+200B, U+2060, U+FEFF) is not whitespace, so such a line is talk.

| Command | What the server does | Line it writes | Who-will-act sentence |
| --- | --- | --- | --- |
| `/topic text` | Sets the line told to agents born from now on. Running agents are not told. | `setting` | Sets the topic · agents started here are told it |
| `/show everyone`, `/show nobody` or `/show @person …` | Replaces the list that has this channel in its lists. | `setting` | Changes whose lists show this channel · anyone can still open it |
| `/leave` | Takes the caller off the channel's list. | `setting` | Takes this channel out of your lists |
| `/archive` | Kicks the confirmed threads and archives the channel. | Authored `archived` lines, then `setting` | Archives this channel · anyone can restore it |
| `/restore` | Makes the channel live without bringing back its threads. | `setting` if archived | Restores this channel · its threads stay retired |
| `/kick @agent` | Removes the active thread and stops its turn. | Authored `archived` | Removes the thread from this channel and stops its turn |
| `/aside text` | Writes the text to the aside log. | An aside line | Only people see this · no agent reads it |
| `/invite @handle` / Bring back | [Returns the same retired thread](#back). | Authored `shared` | Brings the same thread back to this channel without starting a turn |
| `/standup` | [Asks every agent here where it is](channel-scenes.md#standup). | `standup` | Each of the {n} agents here answers in one line. None of them stops work. |
| `/away [until T] [@person] [note]` | [Marks the sender away](channel-scenes.md#away) and, with `@person`, offers the questions they take here. Bare, with `state:false` and an `away_revision`, it brings them back. | `setting` for an offer; `away` announcement | Marks you away · add @name to offer them the questions you take here |
| `/quiet @agent` (not built) | Flips the thread's quiet fact. | `marked` with `mark` `quiet` | Quiets {handle} · it speaks only when addressed, even for milestones |

`/topic` takes nonblank text up to 4 KiB after trimming; a topic can be replaced, not removed. It is a single `setting` line, so mentions in it call or alert nobody. A called thread is told the topic saved on its `born` line; a direct start keeps the topic as it was when its placement was admitted. Existing threads get no new instruction. On a server with no people the topic has no author.

**What a command writes and answers.** A command uses its own writer, not a `message` line, and answers with that writer's line number: `/aside` with an aside number. `/away` answers with the command act and no number. A non-writing preview goes through the same send route. A missing required argument gets 400 with the command and its argument hint. `/away` has a `preview_undo`: "Brings you back · agents ask you first where you take the questions".

**Who can write.** Commands need a named device, as do person-owned writes such as asides. The operator's terminal key names no person: "Only a person's own device writes to channels; type /enroll in the terminal once, so that it counts as yours." A server with people has no pair with another server ([People](people.md)).

`preview:true` on a kick returns its command act with target kind `thread` and the stable session id; the send must match it in `intent`, else 409 with the current acts. A repeat returns the original line and act while the receipt is in range, even after the handle has gone. Back uses the same route with argument `invitable` and target kind `back`, keyed by session id so a reused handle cannot change the target.

**Two words that are not commands.** `#action` and `#agreed` are ordinary sends whose act the server works out ([How the server reads a line](#how-the-server-reads-a-line)); each face draws their sentence from the act.

| Line | What the server does | Line it writes | Who-will-act sentence |
| --- | --- | --- | --- |
| `#action [@person] text` | Files a task for that person, or for the sender. | `message` with a `task` act | Makes a task for {person} · no agent will act |
| `#agreed` | Marks the other person's newest line as agreed. | `marked`, and no `message` line | Marks {person}'s last line as agreed · it becomes a ruling |

Pressing Stop on someone else's thread asks the person first and names its starter; the `interrupted` line records who stopped it and the payer's devices are alerted.

## Asides

An aside is a line only people see. The promise is exact and limited: Razor never puts an aside into anything it hands a model, the aside file lives outside every project folder, and an aside cannot be marked, quoted, filed or agreed, because it lives in a different file with its own numbers. It is not a wall against an agent that searches the disk: agents run shells as the same user and the file is plain text.

```http
POST /v1/channels/crm/asides
{"request":"b1d0","text":"he is about to steer forge, wait","for":"ann","thread":"20261126-141002-9a1f"}
200 {"aside":78}
```

```json
{"id":78,"at":1795680200000,"from":{"id":"ben","name":"Ben"},"text":"he is about to steer forge, wait","request":"b1d0",
 "after":4812,"for":"ann","thread":"20261126-141002-9a1f"}
```

`after` is the newest open line when the aside was written. Both logs are written under the channel's lock, so a face weaves asides between open lines exactly, without comparing clocks. `thread` is a drawing hint. `for` makes the aside private to its author and that person: both aside reads leave it out for everyone else, so "Only Ann sees this" is true of what Razor sends. Another person's reads simply skip that number; the aside page does not report the log's byte length. An aside without `for` is read by every named person.

Reading or writing asides needs a named person: a key with no person gets 403, "Only people's own devices read or write a channel's asides.", and [a server with no people](#a-server-with-no-people) has no asides. Session search, `query`, digests, memory, tasks, the channel list, deliveries and every model rendering stay free of aside text; their fixed roots do not enumerate the aside folder.

## Routes

All routes use device authorization. Success is 200. A refusal is `{"error": sentence}`: 400 for an invalid request, 403 where a named person is required, 404 for a missing channel or session, 409 and 503 where stated, 500 for a failure.

| Route | Request → response |
| --- | --- |
| `GET /v1/channels` | → `{"channels":[Channel]}`, every channel, whole |
| `POST /v1/channels` | `{"id","cwd"}`, `cwd` an existing absolute folder → the Channel: 201 when made, 200 when the id and resolved project root already match. The channel uses the resolved project root even for a subfolder or worktree. 400 for an invalid id or folder, an unresolved root, or an id used for another project; 409 at [the cap](#on-disk-and-in-memory) |
| `POST /v1/channels/{id}/messages` | [A send](#sending-a-line) → `{"line","acts"}`; 409 with `acts` on a failed check |
| `GET /v1/channels/{id}/open/entries` | `before` or `after`, `limit` → raw log lines, oldest first. Below. |
| `GET /v1/channels/{id}/open/events` | `after` or `tail`, `heartbeat` → the attach line, then lines as written. Below. |
| `POST /v1/channels/{id}/asides` | `{"request","seen"?,"text","for"?,"thread"?}` → `{"aside"}` |
| `GET /v1/channels/{id}/asides/entries`, `…/asides/events` | The same two reads over the aside log, in aside numbers |
| `PUT /v1/channels/{id}/seen` | `{"line"}` → `{}`; [bookmarks](people.md#bookmarks-and-seen) |
| `GET /v1/commands` | → the command table |
| `GET /v1/status` | `ticks=true` and `stream`: [rows, ticks and what a device is sent](#rows-ticks-and-the-status-feed) |
| `POST /v1/sessions` | `channel`: [starting](#starting) |
| `POST /v1/sessions/{id}/input` | For a thread, refuses [a channel command](#how-the-server-reads-a-line) |
| `POST /v1/sessions/{id}/stop` | Passes the enrolled person to the session, for [`by` on the `interrupted` line](#interrupted) |
| `GET /v1/sessions/{id}/agent` | The session's row with its children, `changed_files`, `copyable`, and `copies_to`, the folder a copy of it starts in; used for [a card in old history](#cards) |
| `PUT /v1/presence` | [Presence](people.md#presence) and what the device shows → `{}` |
| `PUT`, `DELETE /v1/presence/grants/{person}` | [Letting a person follow you](channel-scenes.md#looking-over-a-shoulder) → `{}` |
| `POST /v1/channels/{id}/marks`, `…/conn`, `GET …/rulings`, `GET …/actions`, `GET /v1/sessions/{id}/pack` (a copy is then `POST /v1/sessions` with `pack`) | [Channel scenes](channel-scenes.md) |
| `GET /v1/sessions/{id}/entries`, `…/events` | A thread's own view is the session's transcript, read and followed like any session's |
| `GET /v1/sessions/{id}/deliveries/{entry}`, `GET /v1/sessions/{id}/files/{*name}`, `GET /v1/deliveries` | How [a delivered file](#reply) opens and how the tray of deliveries is read |
| `GET /v1/models`, `GET /v1/residents`, `GET /v1/sessions/{id}/tasks` | The model list, the residents (each with `person` when it [answers for someone](channel-scenes.md#a-resident-answering-for-its-person)) and a project's tasks. A face reads models and residents again when it opens a menu that draws them. |
| `POST /v1/sessions/{id}/asks/{entry}`, `…/asks/{entry}/notes`, `PUT /v1/sessions/{id}/seen`, `GET`/`PUT /v1/person` | [People](people.md) |
| `PUT /v1/person` | `{"away":{"request","text"}}` sets Away from a view in no channel; `{"away":null,"away_revision":N}` clears it → `{}`; [Away](channel-scenes.md#away) |

A new channel has no topic and lists everyone. `/kick` and `/invite` change the active threads, not the list of people.

**Who may call what.** Every enrolled device may read every channel and ordinary session. On a server with people these rules narrow that; on [a server with no people](#a-server-with-no-people) nothing does.

| Caller, on a server with people | Rule |
| --- | --- |
| An unnamed network enrollment | May read shared sessions and channels (not asides), create a channel, send plain talk and lines that steer, answer or tell, start a session in no channel, answer a question on its own route, move a session's `seen`, and send what its device shows on `PUT /v1/presence`. Everything that records a person or makes one a payer answers 403: a line that starts or calls, `POST /v1/sessions` with `channel`, commands, marks, taking or offering questions, copies, asides, a channel's `seen`, notes and `/v1/person`. |
| Local administration key over the socket | The same channel actions as an unnamed key, with operator access to diagnostics |
| A named person | Everything on these pages. Being listed in a channel changes what the feed sends, not what is allowed. |

**A page of the log.** `GET …/open/entries` answers like the record routes: the stored lines, oldest first, one per line, `content-type: application/x-ndjson`, with headers `record-bytes` (the log's length when read) and `server-id`. `before=N` gives older lines, `after=N` newer ones, neither the newest; both together is 400 "Choose before or after, not both." `limit` is 1 to 256 (default 256, out-of-range values clamped); a page is also cut at 8 MiB. An empty page is an empty body.

**Opening a channel is one request.** A face sizes its pages by drawable items, not raw lines. `GET …/open/events?tail=50` sends the attach line, the newest 50 lines oldest first, then every later line; `tail` is at most 256. `after=N` sends the lines after N instead, at most the newest 256. With neither, the stream sends the attach line and only new lines; both is 400. The attach line's `from` is the first line the stream will send (one past `last` when it replays none), so a device that asked for `after=4000` and reads `"from":4557` knows it has a gap and pages back through `…/open/entries`.

```json
{"type":"channel_attached","channel":"crm","last":4812,"from":4763}
```

The aside log's reads answer in the same shapes with aside numbers; its page omits `record-bytes`. An aside page counts only lines the reader can see toward its limits, scanning within the requested bounds and, at worst, the whole aside log.

With `heartbeat=true` the stream sends `{"kind":"heartbeat"}` after 15 seconds with no line. A reader that falls behind is attached again from the last line sent: a second attach line, then at most the newest 256 lines after it, with a gap handled the same way.

Channels are not forwarded to another server: a face talks to the server that owns the channel.

## A server with no people

A server whose settings name no people runs the same implementation. What differs is all here.

| On a server with no people | |
| --- | --- |
| Who a caller is | Every enrolled device is the owner. A line may start or call, and anyone can create a channel. The asides and every command but `/topic` and `/standup` still need a named person and answer 403, so a channel there cannot be archived and a thread cannot be kicked. |
| Stamps and asides | No line has `from` or `by`. There are no asides: both aside routes and `/aside` answer 403. |
| Payers | No session has one. `payer` is absent from every act, `born` line and table entry; turns run on the server's sign-ins. |
| Which sessions are threads | None by default. A session is a thread when a line started or called it, when `POST /v1/sessions` named a `channel`, or when it was a member of [an old chat](#chats-made-before-this-design). |
| Which channels exist | Those created with `POST /v1/channels`, and each old chat. None is made by default. |
| Handles | Given when a session is born into a channel, not otherwise. The dictionary holds residents, models and threads. |
| The feed | `people` is empty and `channel` lines go to every device that asked for ticks. The `server` object has no `person` and an empty `people`. |

Everything else is the same: the log, the table of threads, `@` addressing, the intent check, receipts and repair, replies, retirement and the routes. What per-person scenes do here is listed with each and is [not all decided](channel-scenes.md#not-decided-here).

## When a step fails

Nothing a person sent is lost or doubled, except [a send retried](#a-send-repeated) more than 4,096 lines later, and every race resolves the same way for everyone. One pattern does it: **an effect is finished when one keyed write exists, and everything written before that write is worked out again from the thread's heard line, never matched.** No effect needs two writes that must both exist.

The channel's lock orders lines. The effects task carries out each line's effects in order and then moves `through` past them, so after a crash the lines whose effects may be unfinished are exactly those after `through`; the load queues them again. For each act it first looks for a `refused` line with that `line` and `session`, which ends the act (a ruling or task refusal is matched by its effect line alone). Otherwise the act resumes from its first write whose receipt is missing. An effect checks the state it acts on when it runs, never as it was when the line was written: a steer of a thread kicked meanwhile is dropped, and an offer to hand over questions by someone who no longer takes them is skipped. Plain talk has no effects.

| Operation | The writes, in order | The receipt | If the server dies between them |
| --- | --- | --- | --- |
| A line that starts or calls a thread | The `message` line, after a retirement when [at the cap](#at-a-cap); the Start; the `born` line; the context; the first input | The Start: the session has one. The `born` line: one with that `line` and `session`. The input: the heard line at or past the line. Done at the third. | Each missing write is made in order: a session with no Start is created under the id the act names; a session with no `born` line citing the act gets one; the input is delivered by [the heard line's rule](#the-heard-line-and-the-order-of-writes). |
| A thread that cannot be started | The `message` line; a `refused` line | The `refused` line | The start is tried again; it fails the same way and the line is written, or it succeeds. Once refused, never tried again. |
| A thread started without a calling line | The Start with its `Joined` line and `request` (the request succeeds here); the `born` line with that `request`; when the line needed a new handle, the `Shared` entry that tells the session | The session's Start; the table entry; its newest `Body::Channel` at or past the `born` line | A failed append, or [the next summary read](#loading-a-channel), puts the session in the set and the task writes the line. A retry is answered from the [create request](#loading-a-channel), across a restart too. |
| A channel is created | The folder and empty log; `room.toml`; the `rooms` folder synced | `room.toml` | A folder without `room.toml` is no channel. A request never answered [creates the channel](#creating-a-channel) there on retry; one whose answer was lost gets the channel. |
| A line that steers or answers a thread of its own channel | The `message` line; the context, one save; the input | The heard line at or past the line | Repeated from the heard line: the context if none was saved, then the input. Nothing is written twice. |
| A line that steers a thread of another channel | The `message` line; the input | The thread's mark for that channel at or past the line | Handed over again unless the mark has passed it. |
| A delivery the session refuses | The `message` line; a `refused` line | The `refused` line | Repeated, refused again, and the line written. |
| `tell` | The `message` line; the alert | None | Not repeated. The line is in the log and on the feed. |
| A turn ends | The end, saved; a copy in each other channel the turn answered; the thread's own line | `end` in the table entry at or past that entry | [Posted](#replies-stops-and-milestones) at the next summary read. A written copy is found after its channel's `through`, which that channel holds until the thread's own line exists. |
| A topic, people, archive or `conn` change | The `setting` line; `room.toml` | `through` | Lines after `through` are applied at load. |
| A kick or an idle retirement | The `archived` line; for a kick, withdrawal and a stopped turn when needed; for a retirement, an owed reply; then `Retired` | The session's receipt for this channel | Unfinished retirement is retried; one whose receipt is at or past the line is skipped. |
| Back | One authored `shared` line; the session's `Shared` line | The channel line for send retries; the session's receipt for application | Before a committed `shared`, the thread stays out. Replay applies the line once, then checks for a due turn end after its `end`. The checkpoint waits for application while the session exists. |
| Agreed | The `marked` line with the ruling's id; the ruling under that id; the notice to each thread in `told` | A ruling file with that id; for each notice, the thread's newest notice line | The ruling is written unless its file exists, and each notice unless its receipt exists. |
| `#action`, File | The line; the task, citing the line | A task citing the line | Written unless one citing the line exists. |
| Going away | The person's file; the offer, a `setting` line, when a person was named; one `away` line in this channel | The request's id in the person's file | The person is away. A missing offer or announcement is not written later: a retry answers "Away saved; offer not sent" or "Away saved; announcement not sent". |
| Coming back | The person's file | The write | Nothing to repair: [no line says it](channel-scenes.md#away) |
| Standup | The `standup` line; `room.toml` naming it owed; one `standup_item` line per subject | An item line for the subject | [Subjects with no item](channel-scenes.md#standup) are written by the server at load, marked as not model-written. |
| An aside, a bookmark | One write | The write | Nothing to repair |

**Errors have two endings.** An effect whose target cannot exist or cannot be read as data (the session is gone, a called resident is no longer configured, a folder is missing) is an outcome at once: a `refused` line with a sentence naming why, final. A disk or system error is logged and retried after 1, 2, 4, 8, 16, 32, 60 and 60 seconds, about 3 minutes, while `through` waits. If the eighth fails, that ends as a `refused` line too, "The server could not deliver this: {reason}. Send it again.", and the task moves on. From then each later effect in that channel gets one try and is refused at once on such an error, so a backlog drains instead of costing 3 minutes a line; the first success restores the full waits. That state is in memory, so a restart begins with full waits. A `start` or `call` given up after its Start was written leaves the session idle and its instruction undelivered; if its birth was synced the card stays, otherwise the lost-`born` repair gives it one. If the `refused` line itself cannot be appended, the log is failing and every send with it; the task tries that effect again after a second, or when a line is next appended. A kick, a Bring back and a point on a canvas are never given up on a disk or system error: they are tried again every second, and the lines after them wait.

| Event | What happens |
| --- | --- |
| The server restarts | Every log line was synced before its send was acknowledged. Presence starts empty. Unfinished effects are repeated at load; sends are accepted at once. |
| An app is killed mid-send | Its send box keeps the send with its request id and `seen`, and sends it again at launch; the server recognises it. |
| A phone was offline for a day | It opens from its saved page, asks for the newest, and reads backward only as far as the person scrolls. Its bookmark still marks where "New" begins. A send in its box is recognised if its first copy landed within the newest 4,096 lines. |
| Two people answer at once | The core decides each in turn: the first is in; the second gets 409 naming the winner. |
| Two people tag at once | The channel's lock orders the lines. Two `@sol` lines start two threads, as each asked. Two calls of the same resident do not: the second reads as a `steer` of the thread being made, which is not the `call` its device showed, so it gets the 409 with the server's acts, the line redraws, and one more tap sends. |

## Chats made before this design

A `room.toml` that still has `members` is an old chat, and `members` being in the file drives the conversion: each member becomes a thread, in four steps a crash at any point repeats safely.

1. The load: if the file has no `through`, it is replaced with `through` set to the log's last line, `preview` set to the newest `message` or `reply` among the newest 256 lines (absent when none), and everything else as it was. Old lines have no effects to finish.
2. The effects task, [after the lines after `through`](#loading-a-channel): for each member in order that still exists and has no table entry, it reads the summary, takes a handle and appends a `shared` line:

```json
{"id":9120,"at":1795680000000,"kind":"shared","session":"20261101-101500-4c2e","handle":"wren","name":"Onboarding build","model":"opus","payer":"ben","end":1204}
```

   The first member from each resident, in listed order, takes the resident's name with `resident: true`; later members from it get generated handles. The line has no `by`, `request` or `told`; `payer` is absent when the session has none, `end` when it has had no turn. A member that is gone is dropped. Until its line is written a member is no thread, and a tag of it is talk.
3. As each line's effect the session gains a `Body::Channel` `Shared` entry with the handle and no topic, read at the next model message as `channel_joined`. Each member's change has its own receipts: its table entry for the line, [the session's](#kicked-and-retired) for its own.
4. `members` leaves the file in the replace after the last member's line and effect. An earlier replace keeps it beside the table, so a load goes on with the members that have no entry. An old chat's `unaddressed` is ignored.

This is the one time a channel reads sessions nothing addressed: at most 16 per chat, once.

## Speed and cost

No check in the repository measures these budgets for channels; `perf/` measures single sessions and crowds of them ([Performance](perf.md)).

| Moment a person feels | Budget |
| --- | --- |
| The who-will-act line after a keystroke | Same frame, network off |
| Your line appears after Send | Same frame |
| The server has your line | Server part 1.5 ms at any log length and thread count, from a caught-up device. One that was offline pays once for up to 4,096 missed lines: the same plus the storage's read time (about 5 to 20 ms on ZFS, 3 ms on memory-backed storage). |
| A channel opens | First frame under 50 ms from the saved page; fresh lines one request later, server part 2 ms |
| A page of history | Server part 2 ms at any depth and length |
| The first send after a restart | 5 ms at any length and number of sessions; a send waits only for its own channel, loaded before the server listens |
| A card's live line | A newly shown row's first tick at once if none was sent for it in the past second; then at most 4 a second per card and 6 per device |
| "Ann is answering" | Under 300 ms |
| An answer or a mark is confirmed | One request, server part 1.5 ms |
| A standup's waiting state | One request, server part 1.5 ms: the `standup` line is the waiting state |
| A standup's first line | 20 seconds at the median |
| A standup, every line | 4 minutes from runner start, resumption included; the final 5 seconds are reserved for item appends |
| The terminal draws a channel | 40 ms to the first whole frame, the transcript's gate |

| Server cost | Budget | What channels add |
| --- | --- | --- |
| Idle memory | 26 MiB anonymous | Settings, the table of threads and 64 ids per channel, and a presence table of a few KiB. No history. |
| Per tool call | 2.5 ms | One write into the tick table. No disk, no socket. |
| Per agent turn | 4 ms | Nothing while the turn runs; after its end one synced line is appended beside the session's next work. |
| Per channel line | 1.5 ms | One synced append, whatever the number of threads; `room.toml` is replaced off the sender's wait. |
| The status feed, channel open, 20 agents working | 1 kB a second after the first ticks, no saved-views bytes | At most 6 ticks a second, 100 to 150 bytes each and more with `saying`; rows only on slow changes; changed table entries, not the table; saved-views lines only to a device showing the lists |
| Channel growth | Flat | Reads by position; about 24 MB of disk per 100,000 lines. The table of threads is capped and shrinks by retirement. |

**Idle memory trap.** Opening many sessions while the server is still discovering recent sessions at startup leaves allocator pages resident (41 MiB with 16.6 MiB in use, when it was measured), so a load opens no session.

The 1 kB a second feed budget was set for ticks of 100 to 150 bytes. A tick with `saying` can be 200 bytes larger, and a device showing four channels is sent no more ticks than one showing one.

## Managing channels

Channel ids are permanent. Archive keeps the id, folder, topic, bookmarks, open log and asides; there is no delete, rename, mute or saved folder default. Any named person can archive or restore, whether or not the channel is shown to them. Archive removes the channel from ordinary lists, not from the catalog or from the feed for the people it lists. An archived channel takes no new line from a person except `/restore`: "#crm is archived. Restore it to talk here." Old lines and asides can still be read, bookmarks can move, and work already committed can still write its receipts. A retired thread's conversation remains a session.

**Create and choose.** Faces pick the folder from Start's sources (`GET /v1/repos`, recent folders, a typed path), create the channel, then write the topic and Shown to separately through the messages route, so if one fails the channel still exists. Start offers the folder's live channels in id order through `POST /v1/sessions`'s `channel`. A Start that names no channel uses the first-by-id rule, skipping archives, and with none live makes a channel with a free id.

**Archive and restore.** The `setting` line writes `archived: true` or `false`; the Channel object and `room.toml` hold `"archived":{"by","at"}` from the archive line's author and time, absent when live. A live patch omits it when unchanged and sends `null` to restore. Archive appends one authored kick per confirmed target and then the setting, all under the channel's lock, as seat retirement does; each kick removes its thread with the usual stop effect, receipt and Bring back proof. A crash before the setting can leave some kicks and the channel live; those kicks still take effect, and retrying with the old intent gets 409 and the acts left to confirm. Restore clears the setting and neither undoes a kick nor returns threads; restoring a live channel succeeds without writing. Undo is restore; the Archive toast uses the count of working targets the server confirmed.

**The `/archive` preview** returns a command act for the channel and one `/kick` act per target (target kind `thread`, keyed by session id, `state` saying whether it is working), bounded, in handle order. The send recomputes the list under the writer and requires the exact list in `intent`, even for an empty channel; a stale confirmation gets the current acts, never a partial archive. The setting owns the request id; the kicks carry none. A repeat answers the setting line with the `/archive` act alone, before checking current admission. The face can say which live channel Start would use next for the folder, or that it will make one; that is not a reservation.

**Admission races.** Every writer checks the archive stamp at its actual write under the channel's lock, not only in the HTTP handler; restore checks only the backlog, and a batch of kicks plus the setting must fit under the backlog cap before its first write. Asides, marks, moves on `conn`, copies, and command writers that branch early (Away, Bring back) all check before changing the channel; the aside writer does so under the lock it already holds, and a repeat still gets its receipt. The Away handler checks its origin channel before changing the person's Away; an archive landing during that write can still refuse the announcement or offer to hand over questions without undoing the person's Away, which applies server-wide, and Away announces only in the origin channel.

- **A birth commits first:** the archive recomputes its acts with that thread and refuses an older confirmation. Like kick, archive refuses with 409 while a thread is pending or being called, a handle is reserved for the channel (a Start repair included), the startup row seed is unfinished, a repair is queued or under way, or older members are being converted.
- **Archive commits first:** the channel refuses an explicit placement, a call or Bring back. Selection for a default start reads the archive stamp under the registry lock without taking the channel's lock, and placement rechecks under the channel's lock. Archive refuses with its own error, distinct from the conflict that sends a default start into no channel, so a default start that lost the race reselects and a named start gets the archive refusal. The birth writer and repair check the stamp too. An old stranded Start opened while archived can show its channel in the record without a card until a repair after restore. A channel lock is never taken under the registry lock or held while waiting for a session.
- **A send commits first:** it gets its receipt, and its effects follow the kick rules: delivery may already have reached the thread, but retirement withdraws undelivered channel work and a kicked thread starts no turn from it. If archive commits first, the send writes nothing; a retry returns an existing receipt. A late effect of an earlier line is not a new send. Direct input to a thread remains the session's input and is not appended to the archived channel.

**Shown to.** Absent `people` on disk means everyone, people configured later included; the Channel object always carries the effective list. `/show everyone` selects everyone, `/show nobody` an explicit empty list, and `/show @id …` replaces the list, validated against the roster; the terminal draws a checklist. An explicit empty list puts the channel under Not shown to you for every named person; a key with no person still sees it. `/leave` removes the caller even if that leaves nobody. History reads "Ben left #willis." or "Ben shows #crm to Sam." This is only a list setting: it changes no read, send, steer or restore authority and no targeted alert. All Channels groups Shown to you, Not shown to you and Archived from the unfiltered `GET /v1/channels`, and an unlisted channel stays openable by id. The terminal lists its own server only.

**The feed.** On a ticking stream the `agents` snapshot carries `channels`: the complete ordered ids for that caller on that server, because the channel lists them or the stream shows it by presence, archives included, possibly empty; an unnamed key gets all ids. The feed subscribes before computing this set and uses the same revision for its whole-channel pass. A newly shown device gets the whole object; a device that already had it keeps getting patches until its next snapshot, including the `people` patch that drops it from its list. A hidden id is remembered per stream so ordinary patches cause no lookup; a `people` patch or presence change can make it visible. A server-wide roster change sends a new `agents` snapshot. Reconnects and lagged readers converge by the snapshot; there is no `channel_gone` line. Non-ticking streams keep their old `agents` line.

**Clients.** A client prunes its cached channels for that server to the snapshot's ids, keeping an explicitly open channel and its patches, and filters lists by `people` and `archived` when drawing; it keeps the object even when the list hides it. Row-only readers keep no channel list and none synthesizes one.

## Not decided here

- Whether the status feed is compressed.
- The saved views' cost on a home with thousands of recent sessions, beyond not sending them to a device that does not show them.
