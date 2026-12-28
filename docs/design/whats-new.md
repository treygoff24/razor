# What's new after an update

When a person's servers move to a new Razor release, the full-shape apps show one Home card per person and release. It opens "What's new", an ordinary top-level session of that person's with the release's notes as a Folio visual, with an Ask on each change. A release can offer to do things for the person, each asked as an ordinary question whose answer needs no model. The card leaves once the person presses its ✕, or has looked at that chat since the release was posted and no offer in it is open. No model runs until the person asks: a row's Ask, a typed message, or a yes to an offer.

## The rules

1. One "What's new" session per person per server, created only when an app asks; the server posts its entries, never a model.
2. Only a release briefs: the running version must have its own `## X.Y.Z` section in the installed `CHANGELOG.md`. `## Unreleased` is never posted, and each version is posted at most once per person, so source builds between releases stay quiet. A source build keeps the last release's version, so it posts that release once.
3. The session is ordinary: no pin, no new kind. It is in Needs you while an offer is open, Unread once a release is posted, and rests after. It joins no channel, even on a server with people, since it is one person's briefing.
4. The card's ✕ is one tap and opens nothing. It marks the release's chat read up to its newest entry, on each server that has one, so the card and the unread mark go on all of the person's devices, and nothing said there later brings the card back. The chat stays in the list. ✕ answers no offer: an open one stays in Needs you, and since a server cannot tell ✕ from a look, another device keeps its card until the offer is answered or ✕ is pressed there. The next release shows its own card.
5. The full app shape shows the card; the simple shape and the terminal show nothing unprompted. The terminal prints the sheet through Folio, or for a sheet taller than 300 rows, the changelog section cut at 8 KiB.

## Wire

The status line's server carries `version` (the server's `CARGO_PKG_VERSION`) and, for the caller's person, `whats_new: {session, version, lead}` when their session exists: `version` the newest release posted there, `lead` its first paragraph as plain text. `whats_new` is removed from a peer's server line forwarded in another server's status, since it belongs to the person calling that server.

`POST /v1/whats-new` takes no body and answers `WhatsNew`. The caller's person is the device's enrolled person, or none on a server without `[people]`; an unnamed device on a server with people gets 403, since the session would belong to nobody. No notes for the running version (or no `CHANGELOG.md` beside the binary, as under `cargo run`) is 404, writing nothing. Repeating the request returns the same session and posts nothing new.

A changelog item declares an offer with one HTML comment. Each skill can be offered once per release; the first item naming it wins:

```markdown
- Sorting your rulings. Razor can sort your rulings, goals and tasks once, …
  <!-- offer skill="sort-rulings" ask="Sort your rulings, goals and tasks now?" why="Older rulings carry no kind or reason; the sort proposes each and you approve every change." -->
```

Markdown readers hide the comment, so the offer ships inside the release text it belongs to, reviewed with it, with no second file to keep in step.

## Which server hosts it

The app, not the server at startup, triggers it: only an app sees all of a person's servers and knows its own shape. V is the newest `version` among the person's servers. If one reports `whats_new.version == V`, that session is the card's. Otherwise the app posts to a server on V that it can reach now: the person's home server, else one that already hosts a What's new session, else the one with the lowest status `id`, so devices that see the same servers choose the same host. Devices that see different servers may choose different hosts; each gets an ordinary session the person can close. A look at one of them, or ✕, counts for all that a device sees.

## The server

State lives in `<home>/whats-new.json`, a map from person (`""` for none) to the session, last version, lead and a `posting` marker, written whole under one lock; entries for people no longer in `[people]` are dropped on each write. It is a file rather than a record fact because the route needs it before any session exists. A fixed session id per person does not work: session ids carry their start time, which lists sort by.

**Finding the session.** A session that already holds the running version is returned as it is. Otherwise an existing session is used, even one that closed itself when idle; one the person closed with `/done` or `/end` is replaced by a new one at the next release. A new session is created in `$HOME` (else Razor's home) with the default model, the person as payer, named "What's new", with no input, and its mapping is saved before anything is planned.

**Reading the changelog.** A release's lead is the paragraph before its first `###`; its groups are `### New`, `### Changed`, `### Fixed`, `### Removed`. Each list item is a row: the title is a bold lead or the first sentence; the note is the next sentence. A first sentence over 70 characters is cut at a word with `…` and kept whole as the note, because most items begin with a long sentence and a title must fit one row. Relative links keep only their text.

**Posting.** A new session gets only the running release; an existing one gets each release newer than the last posted, oldest first, each with its offers in changelog order. Each release is posted in two passes:

- **Plan**, while the session still takes other requests: write the release as one `.folio` document and run Folio's check. If Folio refuses it as too tall, split it into one part per group, and a group still too tall into halves, until each part passes or is one row. Halving keeps each part's name fixed by its rows, so a retry finds parts already posted. Folio lays out every disclosure open, and a reader who opens every row would meet the same limit, so the sheet is split rather than Folio's limit raised. A part refused for any other reason becomes a notice. Each checked part is moved out of Folio's single staging folder into its own folder under the session's `.whats-new/`, freeing the staging folder for the next check.
- **Post**, as requests of the session, one at a time: `Session::post_sheet` moves each part into `delivered/<entry>/`, verifying its digest and file list again, and appends `Body::Visual` with no anchor; nothing is checked again, so a busy staging folder or a timeout cannot stop a release halfway. This is the server's own way to append a visual, since the model's `visual` path needs a call to answer.

A passing failure in the plan (staging folder busy, the 10 s deadline, a worker failure, an I/O error) appends nothing, records no version and answers the error. A crash while posting records no version; the next request plans again and reads the session after `posting` to skip parts by file name (`whats-new-<version>[-<group>-<first>-<last>].folio`) or notice text, and offers by version and skill. A content refusal still records the version, so a bad sheet is not retried forever.

**The sheet.** Folio rows: a `<details>` inside a group `<details>` draws as a row with a muted `note`, an accent `tag`, and an Ask as the summary's last link (`ask:Tell me about “TITLE” in Razor X.Y.Z.`). In a whole sheet the first group is open; a part's group is open. Each group's summary carries its count, or `Changed 1–9 of 17` for half a group. Row ids are the group and place, so equal titles never share an open state. The last part ends with two general asks, each its own paragraph, since two adjacent links would merge into one line. An offered row's tag reads "Offer", because the sheet is never revised and "Asks you" would be wrong once answered.

**Visuals speak.** In a top-level session, an original visual sets `spoke_at` and the reply line from its text, an agent's mid-turn visual included, so the row lights Unread. A helper's visuals change nothing, so a helper's headline never comes from a visual. A session that closed itself when idle reopens when a release or offer is appended.

## Offers

Each offer is one question, asked once: its options are the yeses the comment names and `Not now`, the first is recommended, its `why` comes from the offer, and the ask is marked `offer`. Two more words in the comment are optional:

- `yes="All of them|Let me choose"` names the yeses; without it there is one, `Run it`.
- `needs="residents pictures"` says what must hold here for the offer to be made: `residents`, that the person has a resident of their own on this server, not one that only the starter pack brings; `pictures`, that this server's own sign-ins can make pictures. A person's sign-in does not count: a resident's home never works on it ([People](people.md)). All must hold, and a word this version does not know never does. Where one does not, nothing is asked and the row has no "Offer" tag, but the row and its Ask stay.

It sends no push alert: the Home card is the notice, and after ✕, Needs you alone. The app shows the first open offer, then the next when answered. A session with an open offer does not close itself when idle; closing the session as the person closes every open offer so the session leaves Needs you. An option answer is appended and the turn ends Done, waking nothing:

- **A yes** looks for the skill among those a session in `$HOME` paid by the person would see, then among the starter pack's skills Razor ships, since a release's offer names a skill it ships and a server on another pack does not see them. Found, it starts a new top-level session there, named after the item, and posts a notice naming it; not found, a notice says so. The person's input there invokes the skill and says which yes it was, the offer's `why`, and, for an offer that needs residents, the names of the person's own. The offered work is the person's, not a project's, hence home.
- **Not now** does nothing more, and the offer never comes back. The person can still ask for it from the row, whose Ask stays.

A question from a version before 2.0 also had a `Later`. The next release posted there withdraws one that is still open.

A typed answer starts an ordinary turn. A row's Ask sends "Tell me about “TITLE” in Razor X.Y.Z." as the person's message. Server-posted release sheets are held as unread session facts without running the model; on the next turn—whether the conversation opens fresh, resumes natively, or opens from a page—Razor supplies the unseen sheet text once (newest sheets claiming the 24 KiB budget first, in part order) along with the installed `docs/` path, so the model can answer Ask and general questions directly without grepping `CHANGELOG.md` first.
