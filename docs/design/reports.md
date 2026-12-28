# Reports to the makers of Razor

Built in the server. The place in each app lives with that app.

Someone who uses Razor can say "this is broken, tell them" to their agent, or write it in an app. It reaches the people who make Razor, and what came of it shows up where it was said. There is no account and no form.

`crates/server/src/api/reports.rs` holds all of it: the routes, `razor report`, and the one loop that sends and asks.

## What leaves, and who lets it

**The person's Send lets a report out, and it is on the words themselves.** An agent's report is a question in a chat of its own, the same kind that a program's sign-in uses, with the whole text first, so that a folded question and a notification show it too, and the version and system under it. Each of its lines is a code span, because Apple's reader of a question knows no fences: it would show the fence's language as a word of the report and run its lines together. Only an enrolled device can answer it. An agent holds the server's own key, so a Send that this key could press would be the agent's.

**What was shown is what goes.** Characters a person cannot see, such as those that turn text around, are written out before the text is kept, so the question, the list and what is sent are the same bytes. Version, system and address are kept with the report when it is written, not read again when it goes: a new `[reports] to` holds for new reports, and an empty one, or `provider_only`, stops them all. Once the person makes the chat of its question private, or deletes it, only their own devices see the report in the list, and whatever is asked about it later, after a restart too, is asked in a chat that is private from its first line.

**An app's own Send is that same yes**, so a person's report from an app goes at once. The app names the address it showed them, because a report can wait in the app until it reaches the server, and by then the server may send to another; it refuses such a one. An agent cannot add a picture or answer in words, because the question would not show them. An agent in a private chat cannot write a report at all.

A restart takes the question back, as it does every question that somebody in the server waits on, and asks it again. Don't Send deletes the report here and erases the chat that asked. Any words instead of a button delete the report too, and the chat stays, since those words are the person's. So does closing its chat. The agent that wrote it sees it gone from `razor report --list`.

## The other side

`[reports] to` names an address that takes three calls, `https://reports.treygoff.com` unless a server names another or none:

| Call | Body | Answer |
| --- | --- | --- |
| `POST /v1/reports` | `app`, `version`, `platform`, `text`, `secret`, `picture` | `id` |
| `GET /v1/reports/<id>` | | `state`, `says`, `version`, `asks` |
| `POST /v1/reports/<id>` | `works`, `text` | the same as `GET` |

The last two carry the report's own `secret` as the bearer key. Razor makes it, 32 random bytes, before the first try. The other side takes the same secret twice as one report, so Razor can send again after a lost answer or a restart without a second report arriving. An id alone opens nothing.

An app with no server can make the same calls itself.

## Hearing back

The loop wakes when something changes here. It asks about an open report every hour on its first day, then less and less often, down to once a day, since an idea can stay open for months and every server asks the same small address. Opening the list in an app asks at once, at most every ten seconds. It asks about eight at a time, fifteen seconds apart, so one server never looks like a flood. A server with no open report never calls out. Only `closed` ends a report: after a Still Broken it stays `mended` until our side has read that and takes it up again. What could not be sent is tried again every five minutes. An answer that a retry cannot change (400, 404, 409, 410, 413 or 422, with a sentence) closes the report with that sentence.

`asks` becomes a question to the person, with their own words under it so that they know which report it is. Once it is `mended` the question has two buttons, It Works and Still Broken; before that it asks for words, which only the person can write. Their answer goes back once and the question closes, wherever they gave it: in the chat, in the app's list or through `razor report --works`. Each question has a number, which an app sends back with the answer, so of two answers at once the first counts and the second is refused, and words written for one question never answer the next. What the other side says is kept short, its unseen characters are written out, and it goes to the person, not into an agent's conversation.

On a server with `[people]` everyone can read every chat, so there no report ever stands in one: a coworker would read it before its writer pressed Send. Its agents cannot write a report, and are told that the person can, in the app. Each person's list there holds only their own; no agent sees them, and a device enrolled for nobody neither sees nor sends one. What the other side asks waits in that list. Once `[people]` is set, every report that still waits for Send is withdrawn: its draft and the chat that asked are erased at once. The agent's own chat stays, open like every other from before, as [Configuration](../configuration.md#people-on-one-server) says where people are added.

`~/.razor/reports.json` holds the last hundred; a new one takes the place of the oldest closed one, or else of the oldest that waits for nothing here. A picture stays beside it only until it is sent.
