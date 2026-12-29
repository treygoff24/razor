# People on one server

The words these pages use are in [Channels](channels.md#words).

People on a server share its sessions and authority. A device's authenticated enrollment supplies the name on its inputs and answers. A server with no configured people has no names, payers or per-person rules; [what channels do there](channels.md#a-server-with-no-people) is in one section, and each rule below falls back to one unnamed reader: a question has no `for`, an alert goes to every device, a session and a channel keep one bookmark, and no `here` line is sent. Calls stay one-person: one phone records a meeting and only it offers Stop and Mute.

## Names and shared authority

Only home and pack settings define people:

```toml
[people]
ann = "Ann"
ben = "Ben"
```

The key is a `protocol::valid_name`; the display name is one nonempty line of at most 64 characters.

**Enrollment.** `razor devices add ann-phone --person ann` ties an offer to a person; the joining exchange cannot change it, and a server joining on a person's code is refused. The local administration key may enroll or revoke anyone; a named device only direct devices for its own person; an unnamed direct device only unnamed direct devices. The local administration key itself cannot be enrolled with a person. A named enrollment works only while its person is configured: removing the person refuses its requests, ends its streams and stops its pushes; adding them back restores it. Nothing is deleted.

The server publishes a changed roster under an exclusive lock. Canvas admissions share its read side, separately from the permits that serialize person settings and answering decisions. A settings refresh that cannot publish keeps the prior reading for the next refresh.

**No pairs.** A server with people has no pair with another server, so a person on a shared server cannot reach another server's sessions through it. Pairing is refused on either side while `[people]` is set, and `[people]` is not loaded while a pair exists.

**Attribution.** Input and answer routes resolve the caller's person before admission and stamp both id and display name on the entry. A body cannot choose a person; agent mail, schedules and child operations never carry one. A program's input sent to `/v1/sessions/{id}/input` with `from` records the caller's device and person as who sent it, while remaining a program's input: it carries no client, does not clear Away or the draft, cannot be cited as a person's words, and always renders with the program line rather than a person prefix (including in copy history). Every `from` must be a session id or a `protocol::valid_name`, and only the local key may send `razor`, `post` or `smart-sort` (compared without case). The name is a snapshot so attribution survives a rename, a new page and a person's removal. The model sees `{name}: ` before a person's words and `({name}, one of the people on this server, answers #{entry}.)` before an answer (`crates/server/src/record/text/input.toml`).

When people are configured, the profile adds `crates/engine/src/profiles/data/people.md`: the list of people, shared authority over rulings, and conflicts taken to each of them. It is part of the profile, not a prefix on each input.

**What stays its writer's.** Only the person who wrote a waiting message takes it back, because that takes the words out of everybody's view; anyone else gets 403 with the writer's name. Words of a person no longer configured, and words with no name on them, anyone may take back.

**Memory.** A ruling is labelled with the stamped name of the input it cites, whoever said it, and any person may ask an agent to retire it, which keeps the file. Deleting one in an app is permanent, so a memory with a `speaker-id` is deleted only by a device of the one person it names. One that cites several people cannot be deleted in an app at all, only retired. One with no `speaker-id` can be deleted by anyone, and that includes old rulings that carry a display name alone. The git author still authors the commit. Old unstamped rulings keep their labels; Razor never guesses a person. The nightly pass omits its single-person line and never sends questions or messages.

**Which app a message came from.** Each client names itself in `User-Agent`: a product token, one space, then exactly `(mac)`, `(iphone)`, `(ipad)`, `(android)` or `(terminal)`. Anything else counts as no client. A person's input, answer, handed task or Folio tap stores it as `client`, and the model reads a line such as `(From the Mac app.)` before the words, so agents stop guessing the phone. It is display only, never authority. A paired server forwards only `razor (<word>)`. It is a single-person feature: a server with `[people]` never records or forwards it. Adding `[people]` to an existing personal home shares its earlier sessions as they are, so a shared server should start from a clean home.

## The local terminal and session drafts

`--key-file <path>` lets a terminal or `--print` connect with an enrolled device key, giving each person on a shared machine their own name. A bad file or rejected key fails; it never falls back to the local key.

Session drafts are per person: `chats/<id>/drafts/<person>.json`, with `draft.json` for unnamed callers, each draft up to 1 MiB. `GET`/`PUT /v1/sessions/{id}/draft` act on the caller's own. Sending clears only the sender's draft; an instruction from a channel line clears none.

One person's devices may each hold words the others have not seen, so a chat keeps a draft for each instead of writing one over the other. A device calls itself something of its own, the same each time, and says it in every request:

- `GET …/draft?of=<device>` gives its own draft, or else the newest of another device that it has not put aside. So a draft begun on the phone opens on the Mac.
- `PUT …/draft?of=<device>` replaces only its own; empty text clears it. A draft it was shown of another device is put aside when he saves something else there, or empties the box: it does not come back on that device, and stays on the one that wrote it. One that an older Razor kept has no known device: the first that saves something over it, or empties the box, takes it over.
- An input with `draft_of: "<device>"` clears that device's draft once it is admitted. It clears another's too when it was shown there and the message holds all of it, sign for sign and not within a longer word, and any draft of exactly the words sent. The input decides this, not a clear after it, so nothing comes back when the sender goes away at once. One he reworded before he sent it stays on the device that wrote it: that the two are alike does not show it was sent, and words he did not send must not be lost.
- `draft_of: ""` clears none: it is for words written anywhere but in the box.

A caller that does not say is the device it is enrolled as. The device goes in the address and the body because a paired server passes both on unread. The drafts are one JSON list, the one saved last at the end, of at most 20: `draft.json`, or `drafts/<person>.json`. The file an older Razor kept beside it, with the only draft it knew, is read as one of them and emptied at the first change. The apps empty a box that is open and holds just the words another device sent; the terminal does so when the chat is opened again.

An app that takes words for a chat anywhere but in its composer, such as in the bar on a live site, sends them to `POST /v1/sessions/{id}/input/beside`. It is the same input with the same `request`, but the draft is neither read nor changed. An app cannot do that itself by reading the draft before an ordinary send and putting it back after: what another device wrote in between would be lost. The body also names the `person` the app takes its key to stand for, because one key can be enrolled again for somebody else while the app is open. If that is no longer who it is, the answer is 412 and nothing is sent; leaving `person` out says nobody. A paired server passes the body on as it is, and that holds there too, since a server with people has no pairs. An older server has no such route and answers 405, so the app keeps the words and never falls back to `input`.

[Program keys](../scripting.md#give-a-local-program-access-to-one-projects-tasks) are not people: they may read a session's state and move tasks, stamped as themselves, and never send a person's input or answer.

## Who a question is for

A question goes to one named person, and the first answer closes it. Anyone may answer, except where a yes counts as that person's own: a plan, a question with `about` or `bind`, and one Razor asks before it runs a call take only their answer, from an enrolled device (403 for anyone else). It is a line in the asking agent's session, shown on its row with these extra fields:

| Field | Meaning |
| --- | --- |
| `for` | Whose question it is. Absent with no people or none of the choices below; then it is everyone's. A `for` naming someone no longer configured reads as absent on the open row. |
| `internal` | The agent declared every option stays inside the project and can be undone. Used only by [a resident answering for its person](channel-scenes.md#a-resident-answering-for-its-person). |
| `plan` | Steps of a plan waiting for Go; its options are Go and Not this. |
| `held` | A resident declined to answer it, with its reason. |
| `notes` | Up to four [notes](#first-answer-wins), each cut at 240 characters for display. |

The row also keeps the tool's `why`, `recommended`, `meanwhile`, `if_unanswered`, `urgent` and `page`. An option is named by its index from 0; a plan's `step` counts the same way.

**Choosing the person**, once, when the question is asked: the `person` the agent named on `message`; else the recorder of the meeting whose spoken request the turn is working on; else [the person who takes questions](channel-scenes.md#who-gets-asked-first) in the thread's channel; else the session's payer. It never moves afterwards. A helper's question goes to its parent agent and has no `for`. An unknown `person` is refused as bad input.

`for` is saved on the question's Call line beside the model's input, never inside it, so row and alerts read one saved recipient with no second write. An old call with no `for` means everybody; a read never fills it from today's question routing or payer. An MCP question or sign-in (`Body::Question`) gets `for` from the channel’s question setting or the payer when written.

The recorder is chosen by the server from the meeting's own record, so it does not rest on the agent. It applies while the newest request that the turn has read is the meeting's; once somebody else's words come, or in a later turn, the channel's question setting or the payer applies as usual. It never applies to a question that only its person may answer (a plan, `about`, `bind`) or that a resident may answer (`internal`), so it changes who is alerted and not who may answer.

Later facts about a question (a note, a resident's hold, a kept review) are `Body::Ask` entries.

## First answer wins

The first answer closes a question; a second gets 409 with the winner (`"Ann answered first: Wait for the 5 PM backup."` plus the winning answer). The losing device keeps the person's text. Answers to one session pass through its one writer in order, so no lock is needed. Resending with the same `request` returns the original entry.

**Who answered** is one type everywhere: a Person; `{"resident","for"}` when a resident answered for a person; or absent for a key with no person.

A message to the session [leaves its question open](open-questions.md), and so do words typed on a question that has options to tap. One the agent withdrew, settled or changed takes no late answer. A session remembers the winners of its newest 16 closed questions; an answer to an older one, or to one that closed without a winner, gets 409 "That question is no longer open."

The one exception is a person's `"replaces":true` against an answer their resident gave for them ([Channel scenes](channel-scenes.md#a-resident-answering-for-its-person)).

**An answer from the channel.** A mark on a question's line is its answer and goes through the same check; if it loses, the server writes a `refused` line under it. A line that tags the thread is talk and leaves an agent's question open; a sign-in or MCP question, which holds the turn, it still answers. What is sent to the question itself (an option, or words typed on it or in the thread's view while it is open) writes no channel line: the row's `steered` and the next `reply` line's `answered` show it.

**Notes.** Someone not answering can add a note: `POST /v1/sessions/{id}/asks/{entry}/notes {"request","text"}`. At most four notes per question, each up to 1 KiB. A note starts no turn; the agent reads every note together with the winning answer, and only then. A note after the question closed is refused, "That question was already answered. If the agent should still hear this, send it as a message."; the face offers that and never does it unasked, since a late note turned instruction could contradict the answer that won.

Presence never locks a question. When two people's presence names the same question, faces show the one with the newer `answering.at` as answering.

## Push by person

Named targets are filtered first; device preferences and mutes apply after. No alert about a channel goes to a person while one of their devices shows that channel.

| Event | Who is alerted |
| --- | --- |
| A question with `for` | That person |
| A question with no `for` | Every device |
| A thread failed or is out of its limit | Its payer |
| A thread finishes | The devices that sent it input and are not showing it, and every device set to `all` |
| A line tags a person | That person |
| A task is filed for a person other than the filer | That person |
| Questions are offered, the offer is accepted or withdrawn, or someone takes over | The other person in the exchange |
| Someone stops a thread another person pays for | Its payer |
| A resident is called into a channel by someone else | The person the resident answers for |

A note, a delivery, a watch addressed to `person` and a scheduled failure mean everyone. The `notify` and `ask` commands get `RAZOR_PERSON=<id>`, empty for everyone. Inbox receipts and voice-note routing stay shared.

## Bookmarks and seen

A bookmark is how far one person has read and when: the one source of the "New" divider, Home's new counts, and "Ben saw it 3:39p".

**In a thread**, `chats/<id>/looks.json` holds one entry per person, beside the unnamed `look.json`. `PUT /v1/sessions/{id}/seen?entry=N` moves the caller's own; the row's `looked_at`, `seen` and pins belong to that reader. A person with no entry starts without marks, not with the unnamed reader's marks. Only a missing file starts empty. If a file is damaged, the session stays available and writes to that file fail without affecting the other file. A named person's recap also fails if Razor cannot read `looks.json`.

Other people's places are not on the row, because a row goes whole to every device and one person scrolling would resend it each second. They travel as `seen` lines on the status feed, to devices showing that thread or channel and to every device of the person whose place moved.

**In a channel**, `rooms/<id>/looks.json` holds every person's `{line, at}`. `PUT /v1/channels/{id}/seen {"line"}` only moves forward and never past the log's end. The Channel object carries the caller's as `seen` and others' as `seen_by`.

**New** means [talk](channels.md#words) after the bookmark, nothing else. A bookmark moves when a line is drawn on one of the person's devices, never because a push or background stream delivered it, at most once a second per device. A person with presence off is in nobody's `seen_by` and sends no `seen` lines; their own bookmark still works.

**Pins.** A person pins up to three session entries, kept beside their bookmark, oldest first; a fourth pushes the oldest off. `PUT`/`DELETE /v1/sessions/{id}/pins/{entry}`. A session pin names a message, the agent's text, a note to the person or a visual; a visual is pinned by its anchor so the pin follows later revisions. Other kinds are refused with 400, and a refused turn's pins come off. Only the caller's own pins are sent. Pins move nobody's unread state.

## Presence

Presence is who is here, watching, answering or typing. It lives in server memory only and is forgotten on purpose: never in a log, record, crash report or push, and a restart empties it.

`PUT /v1/presence` takes `stream`, `channels` and `threads` (at most four each, the first being where the person is), `lists`, `answering`, `typing`, and the [follow fields](channel-scenes.md#looking-over-a-shoulder). Each request replaces all of that device's presence. A device sends on every change and repeats every 15 seconds, under 6 while typing or answering. The server drops a device silent for 30 seconds and clears `typing`/`answering` after 6.

**Feed choice is separate.** `stream`, `channels`, `threads` and `lists` choose what the status stream of that id is sent ([Channels](channels.md#what-a-device-is-sent)). They last as long as the stream, not 30 seconds, and only the enrollment that opened a stream can choose its feed. A key with no person may send them and nothing it sends is shown.

Each change reaches ticking devices as a `here` line: `channel` and `thread` (where the person is; the rest of their screen is relayed to nobody), `since`, `active` (newest changed request; an unchanged renewal does not move it, and a move of `active` alone is sent at most once a minute), `answering` with `at`, and `typing`. `{}` means present with no public location; `null` means no device is here. The server keeps no history of presence.

**Presence off** is stored in [the person file](#the-person-file). The server then relays no `here` line for them, though it still reads their screen choices to pick their feed.

The status feed's `server` line carries `person` (the caller) and `people`, each with `away` when set.

### Canvas presence

Each open canvas window has its own connection on the room's server. The canvas feed is separate from status selection and from the committed canvas edit stream: moving a cursor cannot change what a device sees in status or create an edit. On a server without People, directly enrolled devices can still share cursors; their rows carry no person. On a shared server, only a directly enrolled device for a configured person with presence on can publish. With presence off, a person can still receive room events. Turning it off withdraws their samples and invalidates their existing publication leases; after turning it back on they open a fresh connection to publish.

The server keeps only the newest sample per connection, removes it on disconnect or revocation, and stops showing it after 30 seconds without a newer sample. A closed connection cannot be revived by a delayed request. A viewport is visible only on the same person's own connections, including their devices on a single-owner server. Existing shoulder-follow grants are for thread views and do not grant canvas viewport access. Agent spotlights briefly highlight a room node or coordinate for current listeners, without moving their cameras. Neither presence nor spotlights are written to the canvas or replayed on reconnect. See the [Canvas API](api.md#canvas) for the wire.

## The person file

`people/<person>/person.toml` holds what a person has set for themselves, beside their sign-ins, replaced whole. It is read at startup or first use and kept in memory until restart; an unreadable file is reported, not treated as empty. Stop the server before editing it by hand, or the next save overwrites the edit.

| Key | Meaning |
| --- | --- |
| `presence` | False turns presence off; true when absent. |
| `request` | The newest `/away` request id, so [a repeat changes nothing](channel-scenes.md#away). |
| `away` | `until` and `note`. Lapses without a write. |
| `away_revision` | Sent with an active Away; a clear must send it back, and a different one gets 409. |
| `answering.on`, `.from`, `.to` | Their resident may [answer for them](channel-scenes.md#a-resident-answering-for-its-person) while away, or within these server-local hours. |
| `answering.not` | Up to 64 ruling ids their resident may not answer under. |
| `answering.threads` | The resident's answering threads, at most 16, so the morning review finds them after a restart. |

`GET`/`PUT /v1/person` act on the caller's own file; a key with no person gets 403. `GET` omits a lapsed Away and adds the answering `resident`. `PUT` changes only the keys it names; `{"away":{"request","text"}}` sets [Away](channel-scenes.md#away) and `{"away":null,"away_revision":N}` clears it. `resident` and `threads` cannot be set.

## Payer and sign-ins

A named person's start records them as the session's payer; a local child or an agent-started top-level session inherits it, and later steering never transfers it. Resident homes and their own threads, scheduled runs, agent starts on a paired server and unnamed starts (including `--print`) use the server's sign-ins. A resident called into a channel with `@name` is a thread there and is paid for by whoever called it.

Every call made for a session uses its payer: turns, recaps, Codex search, image generation, Claude's built-in web search. With no session, calls use the server's sign-ins; a picker or sign-in uses the caller's. ChatGPT uses `people/<id>/auth.json` and `auth-2.json` to `auth-8.json`; Claude uses `people/<id>/claude/` and `claude-2/` to `claude-8/` for the person's own subscription slots and conversation files, so a named person always signs in to Claude themselves. Named sessions refuse a missing or exhausted sign-in rather than falling back to an API key; an explicit provider model or key-backed web tool uses the server's keys. `TurnEnd.account` records the account actually used, separate from the payer.

A payer removed from `[people]` lets a running turn finish, but new turns and recaps refuse; re-add them or continue in a copy.

Trap: on macOS the Keychain keeps a separate Claude item per config directory, and over plain SSH the CLI reports signed out even when the user is signed in, so an SSH check proves nothing.

## Not decided here

- SPEC.md's statement of who Razor is for still needs wording that covers people on one server.
