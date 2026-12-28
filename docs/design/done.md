# `/done` and `razor doctor`

`/done` is a session's last turn: the agent closes out its work, then the session closes. `razor doctor` is described with first run in [setup.md](setup.md) (its `Model:` line and checks).

## `/done`

The person's `POST /v1/sessions/{id}/done` (no body or `{}`) admits Razor's closing input (`crates/core/src/closing.md`, from `Origin::Razor`) and answers `{entry}` at once; the closeout runs on in the server. The input is harness text the person asked for, not the person's words, so it waits for a running turn to end and opens a turn of its own rather than joining between two steps. Withdrawing it before it is taken cancels the close. Once the input is saved the request has succeeded, and a draft that cannot be cleared afterwards is logged, not returned as a failure.

`/quit` and `/end` are not inputs: they are `Move::Close`, which ends the session at once ([closing](controller.md#closing)).

### Programs

`{"reason":"…"}` asks a top-level session to wrap up. The reason must be one nonblank line of at most 64 KiB. Razor refuses what [the guard for programs](close-top.md#closing-another-session) refuses and admits the normal closing input under one hold of the session. A refusal is 400 with the guard's sentence, without the `asked: true` hint, and saves nothing. A program can close at once only a chat no person ever wrote or answered in and with nothing open (`POST /v1/sessions/{id}/close`): the factory ends the chats of its readers so. All of that is looked at under the same hold, so a person's first message either keeps the chat or comes after the close and opens it again. A program cannot claim the person asked, or clear the person's draft. The input and a notice name the enrolled device, or `A program with this server's key` for the local key. When relayed, the name is the sending server's enrolled peer name. A later person message defeats the wrap-up.

Treat `Already wrapping up.` or `Already closed.` on a repeat as done. That refusal lasts only while the session is still wrapping up or stays closed; if the person defeated the wrap-up or reopened the session, a repeat is a new request.

The bare form and Make It (`idea`) accept a named enrolled device, including an enrolled relay peer. Enrollment identifies the device even when its app sends no recognized User-Agent. Project program keys cannot reach this route. The server's own key has no device name and takes these forms only with a recognized Razor client User-Agent. That header is attribution, not authentication; the check keeps a local script from forcing closure by accident. The relaying server checks its own caller first; an older build on the relaying server does not run that first-hop check. A body is either `{}`, `{"reason":"…"}`, or `{"idea":{…}}`; null, unknown fields and mixed forms are refused.

### A folder that is gone

Claude's program opens no conversation in a folder that is gone, so asking a top-level Claude chat to wrap up then closes it at once, with no model turn and no cards. While its conversation is still open, or on another model, which needs no folder to answer, the chat wraps up as usual. A chat with a turn under way, a helper not yet settled or a message still unread is asked as usual, since closing takes an unread message back; a chat in which only a program ever wrote closes all the same. When an agent on a paired server asks, none of this is looked at: the chat is asked for a turn, which cannot start. The next input reopens it, as after any close.

### The closing turn

The closing turn has no budget, deadline or turn cap. The prompt asks the agent to settle its tasks (close with evidence, comment on and release open claims, review tasks it created, file follow-ups), save facts, notes and rulings, wait for and settle helpers, clean up what the session made, and write its state last (`done-state.md`: a project closing entry or a resident home's own state). A helper sends the result to its parent as its report (`done-helper.md`); a resident thread sends it to its home in one note (`done-home.md`). Closing entries hold up to 16 KiB; startup shows up to 400 bytes of each, or 1,500 bytes of a resident's state note.

During the closeout, inputs follow the usual rules: a person's words, mail and reports join between two steps, and a waiting `agent wait` takes mail and reports. A new conversation carries the closing input like any other that is not settled, so an admitted `/done` survives a handover, a crash or a restart, and the turn still closes the session.

The turn that has read the closing input is the session's last, unless a person has written since or a program's message, a schedule's or a watch's is still unread. It closes the session in the save of its end: commands are killed, helpers that are not settled are discarded, and the row reads done. A turn the lab refused closes nothing.

### Why inputs are still taken

- Refusing inputs during the closeout would cut it off from its own children (a `finish` report refused, `agent wait` never returning) and bounce a person's correction.
- So the closeout takes inputs as any turn does. A person's words that come after `/done` keep the session open, because they may be a correction. Mail or a report that comes after the last step stays in the session and wakes nobody.

### One rule decides every close

`State::closes_on` in the [core](core.md) asks, at the end of every turn, whether that end is the session's last: the turn read the closing input, no person has written after it, and no message of a program, a schedule or a watch is unread. The same rule closes a fresh run's thread when its messages are answered and nothing it started is still at work, and a Capture, Share or Siri thread at its first answer. No separate flag exists that could drift from the lines. `shown::Summary` keeps which inputs ask for a closeout (`closeouts`), for the rows and for the guard.

### Reopening

A root closed by `/done` reopens on its next input, which goes on in the same conversation; `--resume` and `--continue` reopen it too. Holding that input would lose the person's first words, since `razor --continue` lands on the newest session in the folder. A closed child keeps its rule: only its parent's `tell` releases it.

## In the terminal

`/done` sends the route through the draft-ordered write queue and clears the command. The transcript shows the closing turn as it runs. Once the session's row reads done, the app leaves, or a split goes back to the root; with the agents list open, a closed helper moves focus to its parent and a closed root to the next open top-level row below, else above, never another tree's helper. This happens only if the person is still on that session with an empty composer: typed words or images keep the closed session and its draft on screen, and sending them reopens it. Leaving only after the closing turn ends matters: leaving at admission left a blank pane mid-closeout.

## Closing cards and improvement ideas

The prompt asks for a fixed Markdown reply: `**Finished:**`, `**Left open:**`, `**Cleaned:**`, `**Kept:**`, then optionally `**Improvement ideas**` with up to three `N. **Title** (kind, Target): Description` lines numbered from one. The kind is `skill`, `add`, `change`, `remove` or `refactor`; a target names the tool or skill and takes 1–60 bytes after trimming. When a successful closing reply follows that format, the core adds a `closeout` object to the saved `turn_end`:

```json
{"closeout":{"reply":31,"finished":"Published the report.","left_open":"None.","cleaned":"Removed temporary files.","kept":"Kept the report.","ideas":[{"index":1,"kind":"change","target":"Factory","title":"Wait for a free slot","description":"Build stopped when all slots were taken; wait instead of making agents retry."}]}}
```

`reply` is the text entry's id. The `ideas` array is required, even when empty. Each idea has `index`, `kind`, `target`, `title` and `description`. Apps may show cards in place of the text entry; without the object they show the text. Stopped turns and replies that miss the format have no object. Raw replay can still carry an older closeout object without `ideas`: decoders drop the optional card metadata, not the turn end, and show the original reply.

Saving the card writes nothing else: no task, no network call and no setting, so writing the idea card waits on no ledger remote; the closing turn still waits on its own model and tool calls. The cards stay in the line they were parsed into, and a reader that wants them later queries for `turn_end` lines. A shared task ledger filed at close was the other way: it made closing depend on a network write and still lost any idea whose write failed.

Make It posts `{"idea":{"turn":32,"index":1}}` to the same `/done` route, where `turn` is the `turn_end` carrying the idea. The server looks the idea up in that line and admits one input (`done-idea.md`) whose turn makes that idea and closes the session with a plain reply and no new cards. Repeating the same idea from the same device returns the earlier entry and starts nothing, also after an attempt that stopped or failed. Not Now sends nothing.

Flow 11 covers a closed parent keeping an unsettled helper's ignored files.
