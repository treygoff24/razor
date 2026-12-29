# The terminal app

`crates/terminal/src/` is an authenticated API client, never a controller or a second record. `crates/razor` builds its client from the CLI's socket-bound HTTP client, URL and device key, and gives `server::cli::main` a callback that runs the terminal. The server does not depend on the terminal, so a terminal change rebuilds only the terminal and the program; `run` boxes its future to keep it out of the program's compile. Requests to paired servers go through the local server. See [the agents view](agents-view.md) and [voice](terminal-voice.md).

## Starting

- `/new from here` shows the folder the copy will work in, and its skills, while the copy is being written. Like `razor fork` without a folder, it lets the server place the copy, preserving an ordinary session's working folder even inside a linked Git worktree.
- `razor --agents` opens with the agents list showing and the top-level session across paired servers, residents excluded, with the newest person input; with none, the blank start. Opening creates no session. Plain `razor` keeps the blank start.
- Non-empty initial text is admitted at once, creating the session. A model or effort chosen with empty text is staged and rides on the first Enter, so a bare launch creates no session before an explicit input.
- For a root, the app reads its first entry (the `Start` naming folder and model, which a long session's newest page does not reach), the newest bounded history page, then the stream after its last entry. It retries a transient failure of that page once. A failed draft read does not discard the page or stop the stream. A newest page holding only metadata is backfilled until visible content shows, so a resumed transcript is never blank because a turn end followed a large reply.
- One `GET /v1/status` stream supplies agent rows. The main and addressed chats have entry streams, as do up to eight other working children whose cards are visible. Streams share a bounded channel and an 8 MiB byte budget; a single larger line takes the whole budget. A dropped stream reconnects after a second unless the server refused it.
- Deltas append to one provisional text block per attached session; a completed `Text` replaces it, and reattaching clears it.

## Joining

The key in `<home>/device.key` is shared with local programs; it cannot approve a question or open a private chat. `/enroll` joins the terminal like a phone. It makes a key of its own, shows a four-digit number, and asks for confirmation on an enrolled device. Without one the terminal joins at once on a server with no named people; otherwise a phone must join first.

- The question is an ordinary one in a small chat of its own. It is taken back after ten minutes or when the panel closes.
- The key is in `~/.config/razor/terminals/<server id>` (under `$XDG_CONFIG_HOME` instead of `~/.config` if set to an absolute path), mode 0600. It is staged beside that file until confirmation. The server keeps its digest in `devices.json`. A program running as the same user can still read the key.
- The key takes effect on confirmation and is picked up on later starts. `--print` does not pick it up, and a terminal started with `RAZOR_SESSION` set neither picks it up nor can join.
- On a server with people the terminal belongs to whoever confirmed it. Use `razor devices remove <name>` to revoke it; it is named `terminal`, or `terminal-2` and so on if that name is taken.
- It joins this machine's server only. A question on a paired server still needs a device enrolled there.

An answer refused for want of a yes that counts says to type `/enroll`. A row says `private` after its name, `1 unread note` before its last reply, and `stop asked` for a helper whose server has not stopped it yet. A question that came with a receipt has one line under it: the version, how many files changed, and what a program or a reviewer checked, or that no check is recorded. A command the agent ran itself is not named there.

## The loop

One loop selects over terminal events, stream lines, finished API work and the wake deadline. A key or an attach's first history page can redraw at once. The frame clock otherwise starts at 83 ms between draws, or 33 ms for scrolling or a moving frame, and slows after costly draws. API work runs beside the loop and returns a closure the loop applies between draws. File reads and HTTP never run while drawing. A click target is its drawn area; the last drawn wins. A timeout or cached text never decides an agent's state.

**Input backend trap.** Crossterm's mio reader intermittently loses input after a resize: its signal branch returns before handling every readiness token, leaving an Escape or Ctrl-C unread in the PTY. The `use-dev-tty` feature selects its level-triggered poll reader instead. That reader's zero-time poll skips buffered events ([crossterm#839](https://github.com/crossterm-rs/crossterm/issues/839)), so the loop cannot drain pending input before drawing: a wheel report or page key marks the frame dirty but not immediate, so the first scroll after idle draws at once and further reports share the next frame.

## Drafts and sending

Drafts are text only, and words leave the editor only once the server holds them.

- **One FIFO.** Draft saves, admissions and session opens go through one writer queue, in order. A save keeps its place until the server answers or the connection fails, with no deadline: a save given up on could still land after a newer one and put older words back. The server takes one lock for every draft write and holds it until the file is renamed, for the same reason.
- **Leaving a session** for another, its parent or a new agent saves its words first; the editor and addressed session stay put until the server answers (`App.parting`). Words the server already holds need no save (`App.kept`). While that wait lasts only editing keys, pastes and Ctrl-C reach the app; anything that would send, answer, record, move or change the list is refused with a sentence, so nothing acts for the session being left. A refused save keeps the person there with the words and the reason.
- **A composer is saved as a session's draft only after that session's open has read the draft into it**, or created the session with it (`App.drafted`). Words typed meanwhile go after the draft when it arrives; until then leaving is refused, each attempt reading the draft again.
- **The terminal's drafts are its own** (`Api::device`, from its key), so [another device's draft](people.md#the-local-terminal-and-session-drafts) stays beside them. A send outside the editor restores the draft if the server cleared it (`Api::put_back`).
- **Only the session being edited takes its draft.** A channel can cover a chat without taking its words; leaving the channel reads the chat's draft again. Up and Down preview past inputs without saving them. Until an edit or send, autosave, switching and quitting keep the draft from before Up. Down can still bring it back after an edit or clear.
- **An answer in words stays with one question.** Enter on the question starts answer mode; `/answer` takes the card shown when its leading slash is typed or pasted. A number alone, or with exactly that option's words behind it, picks the option; anything else is talk. That is how an option too long for the band is picked: its number key or a click puts `/answer 2` and the whole option in the editor, which wraps and scrolls. If that card closes, Enter leaves the slash draft editable without sending it anywhere. Drafts read back from the server have only text: start `/answer` again to pick a card.
- **Sending** saves the draft and posts behind it; the editor and addressed session stay fixed until admission answers, and refused words come back ahead of anything typed since. A typed input carries a request id and keeps its id and words until its outcome is known: an unanswered admission stays out of the editor (`App.held`), the band shows its failure, and Enter posts the same request, which the server answers with the input it already admitted. Nothing is saved while a send is held, and nothing sends unanswered words as a new request.
- **New agents' words** wait in the app under their destination (server, folder, resident, source chat or channel as applicable), at most eight drafts of 1 MiB each. Aiming back at a destination restores its draft. One slot could lose words or send them to the wrong agent. Leaving a draft that would pass either bound is refused.
- **Images** are not part of drafts: leaving a session with images in the editor drops them, and says so.
- Typed or pasted text caps at 1 MiB, up to 2 MiB when a saved draft or returned words join typed ones; the server refuses to save over 1 MiB, so such words stay in the editor until shortened. Pasted text has CRLF and bare CR normalized and terminal escapes cleaned. Undo and redo together cap at 8 MiB.
- Pasted or dropped image paths attach images (over SSH, a path readable where the client runs) as numbered `[Image #N]` chips; JPEG, PNG or WebP, at most 20 per input. A picture too large to send goes as a smaller copy if it can, otherwise as a pointer to the original. The server reads the media type from the bytes. A failed load keeps the path and says why.

## Quitting and stopping

A first Ctrl-C with nothing to clear arms the quit prompt; the second leaves the session running by default. With `[ui] quit = "end"`, it asks to close the addressed session; `/background` leaves it running. Esc disarms without stopping or backing out. There is no timer. Quitting waits up to 30 seconds for the last text save, including the words of a held send. Send them again only if the transcript lacks them. The prompt names unsent channel and new-agent drafts, which live only in the app.

Ctrl-X stops the addressed turn, asking again if the channel's rules require it. Esc leaves the current card, answer, split, pane or pin, and stops only when there is nothing to leave.

## Memory

- Each transcript keeps up to 2,000 entries. It mounts the newest 240 items, extending by 80 on PageUp within the cache or by 256 when paging at its edge. An item is an entry the reader sees (input, reply, call, rebuild, failed turn end); entries between items, such as a meeting's lines, ride along uncounted.
- When the cache is full, call and meeting lines nothing reads go first, from the end farthest from the reading, never the newest entry, which marks the window as holding the record's end.
- A history page admits 8 MiB or one larger entry alone (the record's line cap is 64 MiB). The cache keeps one entry over 8 MiB plus up to 8 MiB of ordinary ones: otherwise a tiny turn end evicts the reply it completes and the transcript goes blank. A capped head with an id marker was rejected because every entry kind would need a second representation and a separate full-read path.
- One permit owns an in-flight or ready history page until its fold finishes; previews and input-history scans share it.
- Markdown counts logical rows but owns only the viewport's strings.
- Drafts belong to the server; scroll, focus, hit regions, clocks and unsaved editing copies are disposable.

## The reader's place

The view stays where the reader put it; at the bottom it follows; sending or answering always brings it down; typing and pasting never move it; Ctrl-End jumps down; one wheel event moves one row (the status pane keeps three); there is no "N new" marker.

The position is `Transcript.held: Option<(EntryId, isize)>`: `None` follows, otherwise the entry holding the top line and the offset below its first row (negative while PageUp waits for an older page). Only the reader's moves write it; layout only reads it, so nothing that changes a row count (a card opening, a fold, a reply completing) can drift it. A width change rescales the offset by the held entry's rows, keeping prose within a row or two; the Markdown renderer carries no source positions to be exact. While held, appends widen the mounted window so its first entry stays. PageDown reaching the last row of a window holding the newest entry follows again; short of the newest it asks for the next page. The one edge: when the 2,000-entry budget evicts the held entry, the view holds at the next retained entry and moves by the evicted rows.

## Transcript rows

- **Labels.** Direct inputs and answers say `YOU` or name the other person. A child's report is one line, `name finished · first line`; a child's mail instead says `says`, `asks` or `answers`. Other mail is `MAIL`, Razor's own inputs `RAZOR`, heartbeats and schedules `TIMER`, a program its name in capitals. The regular labels are cut to five cells to keep the text in its column. A report or child-mail row opens as Markdown where a tool card opens; Tab or Ctrl-N select it, and Enter on an empty composer or a click opens it.
- **Side replies.** Once a recorded side reply is shown, the queued input it names moves from the composer band to its place in the transcript. Its waiting line offers Take Back until the main turn takes it. The reply lands in entry order and leaves the main turn's streaming words in place.
- **A failed shell command's card** shows how the job ended from its recorded end (`✗ exit 1`, `✗ signal 9`, `? unknown`; `✗ error` for a failure with no job) and the job's last two lines with content, which the shell's supervisor records on `JobEvent::Ended` (`tail`, at most 1 KiB each, read once from the saved file's last 64 KiB). Recording them is right on replay, on older pages and in every client; the result's own words are the spill wording the model reads, whose last lines are `</persisted-output>`. A lost job has no tail and the card draws its head alone.
- **Opened job output** reads `files/job-N` (bound to the recorded `JobEvent::Started` id, never a path parsed from a preview) in 64 KiB ranges, keeping retained and incoming text under 8 MiB. Paging forward resumes at a complete-line checkpoint; paging back outside the window rescans from zero, avoiding an unbounded line index. The title says `output saved` until a finished file has been counted.
- **The rail** beside a turn's calls is green while the turn runs and cools to grey over 2,260 ms after it ends. A finished call's tick flashes, then rests in the rail's colour at that instant, so a live turn's rail never turns grey at each finished row.
- **A call after a reply in the same turn** starts with a blank row (`Place.after_reply`), so the line resumes a row below the reply's bar. The call adds it, not the reply, because a reply cannot know what follows and its cached row count would change. Only a reply sets it: mail held for the turn's end sits between calls in the record but draws in the band.
- **A reopened long turn** whose calls are not all mounted (`Ended.whole` false) closes with its end and tokens only, `╰─ done · ~2k tokens`, never a count, failures or marks taken from the mounted part. `took`'s absence is not the sign, since a turn ended for a handover records no inputs.
- **Child cards** say when the child last rebuilt (`AgentView.rebuilt`) after the context percent, wide card only. A child with no `headline` call takes the first line of its newest reply as headline until it sets one (in the record summary, so the status tool shows it too); an idle child's second row shows it, falling back to `waiting for its parent`.
- Code-mode `exec` draws as a cell call, its inner actions as ordinary tool rows with their recorded ids; a cell's source is never parsed to invent actions.

The transcript and Status identify an idle rebuild without printing a duration: the record carries the reason, not the timeout in effect at the time.

## Markdown

`pulldown-cmark` alone parses Markdown. In a tight list an item's words have no paragraph, so a block that starts after them (a nested list, quote, fence, heading, rule, table or HTML block) first draws the pending words as their own row (`State.markers` counts the pending item markers, which open a row rather than fill it). A block that is an item's first content (`- > quote`, `- - foo`) still shares its marker's row. Nested items indent two columns a level; wrapped rows start at the text's left edge. Whether a line starting `- ` under prose is a list is CommonMark's call, and the renderer follows the parser rather than inventing a rule other renderers disagree with.

## Top bar

Four rows: cyan top and bottom edges and two interior rows, with the two-row local clock against the right edge. The headline on the first row and `agent · repo · branch · N changed` on the second share one left edge. The name and change count come before the place, which is cut from its end and left out under six columns. A name already shown as the headline is omitted below.

The identity is the addressed session's: name and repository from its row, branch and change count refreshed by `GET /v1/sessions/{id}/project` on focus changes and turn ends. Before a session exists, the selected folder shows with an unset headline.

In the agents view the context gauge stands three columns left of the clock, a quarter of the remaining width (20 to 32 columns; 14 between 44 and 59; none below): two rows filling left to right, green below 70%, amber to the session's rebuild threshold, red past it, with the percentage and `used/window`; unmeasured shows `—`. Outside the agents view the frame's vertical tape at the left carries the reading instead, and the full-screen child split keeps its own tape or one-row gauge. Nothing runs a file read, process or model call while drawing.

The usage panel shows the focused conversation's 5-hour window when reported, then 7-day, then model windows by name; `not measured yet` when missing, `awaiting a reading` when a reset has passed. Bars are green below 80%, amber from 80%, red at 100% or `rejected`; only `rejected` adds an alert.

## Keyboard focus and the delivery reader

One `keys::Pane` owns the keys: agents, conversation or status; moving it changes only the cyan edge and name tab. Tab and Shift-Tab (and prefix h/l) move round the three; Tab with an empty draft keeps the click-target ring. Ctrl-T selects the status pane's inbox and a second press returns. Below 80 columns the status pane with the keys fills the width. A floating pane shows while it has the keys or while an action explicitly opened it (Ctrl-N/P selecting a child card); a pane opened only by taking the keys hides when they leave, and a docked pane stays. Clicking STATUS, or `-` while it has the keys, toggles whether it stays open.

`Panel::Delivery` reads a delivery in the conversation card, the inbox beside it where room allows; opening it with no addressed session is refused. The source arrives through 64 KiB ranges, capped at 256 KiB with the cut named; Markdown renders each draw, other UTF-8 verbatim, HTML, PDF and other files get a hint to open them in the phone or Mac app. A voice-note delivery plays instead. Link deliveries keep terminal hyperlinks even when wrapped. In a split the pane takes its width only while it has the keys.

## Search and channels

`/search <words>` queries the session's search route (words in any order, each may be a word's start) and holds one list of at most 50 results until the addressed session changes; `/search` alone reopens it, `/` refines it. A full list asks for another word rather than a page. No match is distinct from an error, and a missing route asks for a server update. A result opens through the ordinary transcript jump; tool hits name their call.

`/channels` lists this server's channels, marking those not shown to you and putting archived ones last: Enter opens, `s` shows a hidden one, `a` archives, `u` restores, `n` makes one. `/join #name` opens a channel or offers to make it, its name following the folder until edited; Ctrl-S makes it. `/show everyone|nobody|@a @b` changes lists, not access; `/leave` removes yourself. `/archive` names working threads and where new sessions will go, and asks again if those effects change before `y`; restoring does not return stopped threads.

## Other commands

`/login` chooses Claude, ChatGPT, Google or Anthropic Console and runs the server's sign-in stream (Claude's masked code field stays out of the draft). `/handover` asks the server to hand over; `{}` means one is already under way. `/done` admits the closeout and the app leaves once the row reads closed ([done.md](done.md)). `/broadcast <text>` sends to the terminal's server and reports how many open sessions accepted it. `/model` and `/effort` open the picker built from `GET /v1/models` ([model-picker.md](model-picker.md)); while it is open nothing underneath takes keys. A command whose server operation is absent is never sent to the model as text.

## Program status (OSC 7501)

The app reports each session's state to terminals that keep [Program Status](https://www.superlogical.com/rex/docs/build/program-status) records (libghostty does), so a terminal's tab or inbox can show it.

- At start the app writes the query `ESC ] 7501 ; ? ESC \`. A terminal that never answers is never written to again; nothing waits for it.
- **The answer arrives as keys.** Crossterm has no OSC parser: it reads the answer as Alt-`]`, one Char per byte, then Alt-`\` or Ctrl-G. `ProgramStatus::answer` takes those keys before any key handling, so nothing reaches the composer. Only an unmodified or Shift-only Char continues a reading; any other key, Ctrl-C included, ends it and is the app's. If a future crossterm parses or drops OSCs, this fails quietly. Reading `/dev/tty` before crossterm starts would need a timeout, a new dependency, and would lose keys typed before the answer.
- Once answered, each draw writes changed records inside the frame's synchronized update: at most 64 records including the attached session (`app=razor`, no id) and its live descendants, oldest child first at each level. A descendant's `id` joins the session ids from the root's child down with `/`; a paired child's id is shortened with a digest that includes its server. A path over 128 bytes leaves that subtree out. `title` and `msg` are base64; the message is the first non-blank line, stripped of control characters and cut to 512 characters. Settling retires a subtree. Normal exit clears records if any were sent.
- The root is always the attached session, never the split's: switching splits would otherwise rewrite every record and hide the main session's ask.

| Row | `state` | `msg` |
| --- | --- | --- |
| Working | `working` | headline |
| Done | `done` | headline |
| Stuck | `error` | headline |
| NeedsYou with an open ask | `blocked`, `kind=question` | the first ask's first line |
| NeedsYou, the root's turn ended live and well, before a key clears the result | `done` | headline |
| NeedsYou, the root's turn ended live with an error, limit or refusal, before a key clears the result | `error` | headline |
| NeedsYou otherwise | `idle` | headline |

A child's question to its parent is mail, not an ask, so that child is `idle`: `blocked` means waiting on the person. An Escape stop ends in NeedsYou and reports `idle`, as the protocol asks of a cancelled program.

## Pack branding

Each status snapshot's `Brand` replaces the label and colour overrides: at most a 64-column label and the theme tokens this surface uses. Known tokens replace their canonical colours once, after rendering, without cascading. Unknown tokens and invalid hex are ignored; removing a pack restores the default palette.

## Outside constraints

- tmux's width table may not know octants, so `auto` means half blocks there.

