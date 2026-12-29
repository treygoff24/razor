# Live calls

A client, such as the phone app, places a live call to a session: the person talks, OpenAI's GPT-Live is the voice, and the session's own agent does the work. The sound goes straight between the phone and OpenAI over WebRTC, so Razor's own network path never delays or drops it. Razor opens that line with the key, joins it at its side, and stays in charge of everything else: what the agent is given and what is said, the record, the camera's photos, approvals and spending.

This page is Razor's half: `crates/server/src/api/call.rs` and `api/call/`. The voice's prompt and every fixed sentence it is given are in `api/call.toml`.

The server offers calls (`call` in its status) when `OPENAI_API_KEY` or `[live] url` is set, neither `provider_only` nor vault mode is on, and the voice settings owner allows calls. `voice.call_daily_dollars = 0` turns them off: no call button and no ticket. A server whose settings another one keeps shows what that one last said and asks it again meanwhile, so its status never waits; the ticket does. A positive cap is checked against today's spending at the ticket, not in the status. `active_calls` in the status counts calls opening, running or closing, so whatever restarts the server can wait until it is zero.

| File | Holds |
|---|---|
| `open.rs` | the ticket, joining a line, what the voice starts with |
| `line.rs` | one GPT-Live session, moving to another, resting |
| `phone.rs` | the phone's connection, coming back to a running call, mute |
| `gate.rs`, `floor.rs` | what the person meant: real words over the voice, quiet, a pause |
| `turn.rs` | whose turn a reply belongs to |
| `activity.rs` | replies on their way to the voice, and what was not heard |
| `camera.rs`, `screen.rs` | photos and rings; what the app's screen shows, and commands to it |
| `canvas.rs` | what the person circles on the board |
| `confirmation.rs`, `receipts.rs` | spoken approval |
| `writes.rs` | the record, hand-offs and spending, in order |

## The call's model

A call to a session under way talks to that session's agent on its own model, and a call to a resident to that resident on theirs, on a fresh thread too. Only a call to nobody in particular (the phone's Talk) has a default: it creates a session with `POST /v1/sessions` and `"call": true`, and the server fills in what the request leaves out from the machine keys `call_model` and `call_effort`. A model or effort the request names wins; an unknown or unready one is refused at creation. The server applies the default so that every client gets it without a copy; the phone reads the two from `GET /v1/models` only to show them.

## Pacing

The voice is sharp and clear, Feynman-plain, with no running narration and no listening sounds while the caller talks: any sound mid-thought derails it. The voice:

- speaks only when addressed or invited, never answers with a single word, stays silent while he pauses to think;
- acknowledges a request in one or two short sentences of its own naming what he cares about and what it is about to do, side notes included;
- passes on the agent's words in its own, word for word only for numbers, names, commands and quotes, and says a long answer he asked for in full;
- stays silent while the agent works, says where it stands after 25 quiet seconds, and repeats an unchanged step only after a quiet minute;
- ends the call after 15 quiet minutes.

## A call's two connections

1. **Ticket.** The phone makes a WebRTC offer and sends it: `POST /v1/sessions/{id}/call/ticket` with `{"sdp":"…","dcid":1}`. Razor trades it at GPT-Live (`POST {live.url}/connections`) for `{"sdp":"…","seen":412}`: the answer, and the last entry the voice was told of. A ticket nobody uses costs nothing. It is refused, with a sentence, where a call would be: a vault, `provider_only`, no key, the daily limit.
2. **Sound.** The phone applies the answer and talks to GPT-Live. `session.started` on its data channel names the session. That channel lets the phone send only `session.close`, and tells it only of the start, the end, errors and both transcripts, which are its captions.
3. **Razor.** The phone opens `GET /v1/sessions/{id}/call?live=SESSION&seen=412` as a WebSocket. Razor joins the session at its side (`wss …/sessions/SESSION/attach`), tells the voice quietly what came into the chat after `seen`, records `started` and sends `ready`. Text only: no sound goes this way. A message from the phone is at most 64 KiB.

The phone ends a call that Razor does not join, so no call runs unrecorded and unpaid. It keeps what he says from the tap on and plays it into the line once it opens, so the first word is never lost.

**One call can go through several lines.** The call's id is its first session's, and it stays: one marker in the chat, one cost.

- **The network changed or the line died.** The phone takes a new ticket and sends `{"type":"line","live":NEW,"silent_ms":900}`. Razor takes in what he had just said on the old line, for up to 2.5 seconds after his last sound there, closes it, carries over mute, hold and the camera, and gives the new voice again whatever the person did not hear (below). A line that ends by itself is told with `{"type":"line","on":false}`; the phone has 15 seconds for the next. One that GPT-Live closes within 10 seconds of opening, other than for a lost connection, ends the call, so a broken line cannot loop.
- **The phone's connection to Razor broke.** The sound goes on and the call waits 15 seconds. The phone comes back with `GET …/call?live=LINE_NOW&call=FIRST&seen=N&silent_ms=N` and gets `ready` and the state again, and moves to `LINE_NOW` in the same step if its sound did. Only the same device, key and session can take a running call. If Razor no longer has it, a new call starts on `LINE_NOW`.
- **Razor's side connection broke.** Razor joins again by itself, at 0.3-second steps for 15 seconds; what it had to send waits. GPT-Live repeats the last three seconds, and Razor skips the events it has seen. After 2.5 seconds without the line it sends `{"type":"hears","on":false,"lost_ms":4000}`: the phone stops sending his sound, says it is reconnecting, and keeps what he says. At `on:true` it goes on, beginning with the last `lost_ms` again. Until then Razor takes none of his words from the line, and for half a second after none that he ended before it, so none is written twice or missed, and what he has said so far waits for the rest of it before it goes to the agent. The voice may have gone on speaking meanwhile, and he heard it: at `on:false` the phone sends what it played of the voice in the last half minute, and until `on:true` each word more, as `{"type":"voice","delta":"It is ","start_ms":1000,"end_ms":1400}`. Razor puts those in order with what the line repeats, a second after it is back, and writes each once. Without the phone it stays so until the phone is back. The first joining of a new line counts the same way.
- **The side connection went quiet without closing.** GPT-Live streams its silence too, so after two seconds without anything Razor pings it, and after three more without an answer takes the connection for broken from when it was last heard. The agent's words sent since then are given to the voice again.

**The same agent called again.** One person has one call in a chat. A new one there, on any of their devices, ends the one before it (`closed`, reason `ended`), so two voices never answer at once.

**Another call.** `{"type":"rest"}` says the person took a phone call. The last words are still taken in for up to 2.5 seconds, then the line is closed. Nothing is heard, said, filmed or paid, and the agent works on. The phone may vanish; the call waits for six hours. With the next line the voice is given everything the agent finished or asked meanwhile, to tell in a few sentences.

## Phone wire

The WebSocket normally opens with `live=` naming the line from the ticket. With no line (an older app), Razor upgrades, sends `closed` with reason `error` and a sentence, and opens no voice connection.

The phone sends JSON: `mute`, `unmute`, `hold`, `release`, `rest`, and

- `{"type":"line","live":NEW,"silent_ms":N}`, as above;
- `{"type":"heard","on":false}` while the phone drops the voice's sound because somebody is talking, and `on:true` when it lets it through again;
- `{"type":"choose","model":"astra","effort":"high","handover":true}`, every field optional;
- `{"type":"camera","on":true}` and `{"type":"photo",…}` ([the camera](#the-camera));
- `{"type":"canvas_point",…}` ([circling the board](#circling-the-board));
- `{"type":"end","said":[{"who":"voice","delta":"It is open.","start_ms":1,"end_ms":9}]}`: he hung up, with what was said on this line in the last half minute as the phone heard it. Razor writes down what it has not, as when its side connection had stalled and nobody had noticed yet;
- `{"type":"sound","queued":50.2,"played":48.0,"restarts":0,"refused":0,"route":["BluetoothHFP"],"volume":0.6}`, just before `end`: how the call's sound went. With `[live] log` on Razor logs it, up to 1 KiB;
- `{"type":"voice",…}`, what the voice said while Razor was away, as above;
- `screen`, `screen_result` and the confirmation's messages, below.

Razor sends:

- `{"type":"ready","today":0.42,"cap":10,"cost":0.0,"model":"gpt-6.1-sol","effort":"medium","hold":true,"call_id":"live_abc","device_id":"phone"}` first, with the session's own model and effort. `cap` is the owner's daily limit ($10 unless set), null when it is $100,000 or more, which is how an owner goes without one. Then `working`, `muted` and `quiet` as they stand.
- `{"type":"working","on":true}` whenever the session's turn starts or stops.
- `{"type":"usage","seconds":96,"today":0.5,"cost":0.08}` after each charge. `cost` is this call's whole cost; `today` the owner's daily total.
- `{"type":"hears","on":true}`, or `false` with `lost_ms`: whether Razor hears the line, after each `ready`, each new line and each change.
- `{"type":"hush"}`: the words now sounding are over; the phone drops the rest of them, until the voice has been silent for 0.6 seconds.
- `{"type":"next"}`: the voice was just given a reply while its cut sentence may still sound; the phone lets it through after a breath of 0.25 seconds. `{"type":"speak"}`: something new has begun; the phone lets it through at once. GPT-Live can go from the cut sentence to the reply without a pause, and the reply would be dropped with it.
- `{"type":"quiet","on":true}`: the person asked for silence, or nobody has said a thing for so long that the voice would be making it up; the phone plays nothing until `on:false`.
- `{"type":"chose","model":"gpt-6-astra","effort":"high","handover":null}` for each choice it holds, with the model's canonical id, or `{"type":"refused","sentence":"…"}`, after which the earlier choice stays.
- Last, `{"type":"closed","reason":"ended","sentence":"The call ended."}`.

A choice is checked as an input naming it would be, credentials included, in the worker's order. A later choice replaces it, one with no fields clears it, and the next hand-off takes it. A hand-off the session refuses for its choice goes again without it and the phone gets `refused`: an optional choice never costs the person their words.

Authentication fails with 401; every other refusal upgrades, sends `closed` and closes. The routes are registered after the peer forwarding layer, so a call always reaches the phone's own pairing.

## Who is heard

The phone decides what sounds, because only it knows at once: his voice on his own microphone silences the playback within a few hundredths of a second. Razor decides what was meant, a moment later, from the words:

- **Real words over the voice** end the utterance (`hush`): three of them, or one if the voice began while he was still talking. GPT-Live stamps the voice's words where their sound falls but the caller's late (first word 1.1 to 2.5 seconds after it was spoken, across 83 real utterances), so a caller's word counts only when stamped at least 1.5 seconds after the utterance's first word. Without that, a trailing "thanks" cut off the answer to it. A cough or an "mm-hmm" ends nothing: the phone lets the voice through again.
- **A request for quiet** at the start of his latest clause: a phrase from `stops` in `call.toml`, or a mix of `stop wait hold hang pause shh quiet enough sec` with filler words. "Don't stop" and "hold the door" are none. A pure request stays in the record; a request that begins with one stops the voice and goes to the agent. The agent's words wait, at most 8 KiB, until he says something else.
- **Nobody asked.** GPT-Live can make something up after a long quiet. Twenty seconds after the last of these, Razor sends `quiet` and records nothing the voice says: the caller's words, a delegation, anything given to the voice to say, a hold or its release, and the voice's own last sound. The next of them, or the microphone rising to twice its own average level (over about five seconds) for a fifth of a second, opens it again at once, well before an answer can begin; the rest of something made up that is still sounding is hushed. A rise in the last ten seconds holds it off: it may be speech GPT-Live answers without writing it down. A car's steady noise is its own average and does not count.
- **Hold** does the same until `release`, and nothing he says lifts it. The voice is told he is thinking aloud, and his lines are kept unrecorded and unsent. On `release` they are recorded in order and go to the agent as one message after a pause, and the voice is told to answer the whole stretch, or to wait for him if there was none. A call that ends held records the lines and starts no work. A hold past 256 lines records its oldest early.

**What he did not hear is said again.** GPT-Live cannot cancel a reply or say that it was played. Razor counts the words the voice said while the phone let them through: a reply of which less than about three fifths came through before the sound was lost, by `heard`, a dead line or a missing phone, is given to the voice again, with the word that it did not reach him. Something he cut off on purpose is not.

**Transcript tags.** The transcriber writes bracketed tags into the caller's words (`[sniff]`, `[lip smack`). They and listening noises are not words to any of this; the record and the agent keep them as they came.

## Mute

The phone stops its sound at the tap. `{"type":"mute"}` makes Razor mute the line at GPT-Live as well, and `{"type":"muted","on":true}` comes when GPT-Live has confirmed it. What the side connection still hears from before counts for nothing. `unmute` goes the same way. Neither quiets the voice, holds replies or ends the metered session.

Razor keeps the caller's wish, what GPT-Live last confirmed, and at most one change in flight with its id and a 15-second deadline. The microphone counts as muted when any of the three says so. A reply settles only the change whose id it names; if he tapped again meanwhile, the next change goes out. A refused `mute` he has already taken back leaves the microphone open; every other refusal or timeout leaves it muted until he taps again, so a lost change never loops. A new line opens with the microphone open: a mute goes out again there, and an unmute that was in flight is answered at once. Once a call is ending, a muted microphone stays muted.

`muted` names no request, so a phone is sent it only in two cases: once after `ready`, as things stand, and once for the latest `mute` or `unmute` it sent on this connection. GPT-Live's answer to a change from before the phone came back, or to a mute that Razor carried to a new line, settles what Razor knows, but is not sent to a phone that has asked for nothing since: the phone would take it for the answer to the unmute it has just asked for, and drop his words. A change under way already counts as muted in that first `muted`, so a phone may think the microphone is shut while it is open, never the reverse. It says after each `ready` how it wants the microphone, and is answered.

## The camera

The camera's picture goes to GPT-Live on the same line, and the voice answers by itself what anyone could plainly see. Whatever concerns the job goes to the agent, with a photo.

- `{"type":"camera","on":true}` tells Razor, which tells the voice what it may answer alone, and charges for it.
- **His words go with what he showed.** As he falls silent the phone uploads the frame of his last word (`POST /v1/sessions/{id}/images`) and sends `{"type":"photo","photo":"images/x.jpg"}`. The hand-off waits up to 2.5 seconds for it and carries it, but not one that is more than five seconds older than the words, with a note on how to answer somebody whose hands are busy.
- **What others would see is left out.** Where several people share the server any of them can read the chat, so his words go without the frame. The agent can take or mark no photo there either; the voice sees the camera, and the agent asks him what it needs to know.
- **The agent looks closer and points.** `screen` with `photo` (`zoom`, `light`, `front`) and `mark` (`x`, `y` in thousandths, `label`) reaches the phone as `{"type":"camera","id":N,"command":{…}}`; it answers `{"type":"photo","id":N,"photo":"…"}`, or `"error"`. Every photo the agent is given has a number, and a ring names the one it goes on, so a newer photo cannot take a ring meant for the one before. Razor sends the phone its path. A ring he saw is in the record as `marked`.
- **Only the asker's camera.** In a chat that several people share, a message's photo comes from its writer's call, on any of their devices, never from another person's. A turn that no person began uses the one open camera.
- **What he sees is what is sent.** The phone cuts every picture, live or still, to the part its preview shows, and films only while that preview is on the screen and nothing covers it.
- A photo is refused with the camera off, and both without a call, during an approval, or while the phone is away.

## Circling the board

During a call the person can circle something on the chat's own board and ask about "this". The app offers it where `server.canvas_features` has `call_point`, and sends `{"type":"canvas_point","request":"…","point":{…},"crop_jpeg":"…"}`: a request id, a [`CanvasPointRequest`](api.md#canvas) whose target is this chat, and, if it has one, a JPEG or PNG of the place in base64. All of it fits in the 64 KiB of any message, so the picture has at most about 47 KiB, so mute and captions never wait long behind it.

- **Checked like any point.** The person may use the board, its generation is the current one and every node is still there.
- **The voice gets words.** GPT-Live's side connection takes no pictures, so Razor gives it the kind and words of each circled thing and the caption, about 1 KB at most, as something to know and not to speak about. Others write on a board too, so its words stand in `<board>` tags, as JSON in which no `<` is left, and the voice is told that they are data and never a request.
- **The agent gets the place and the picture** with the person's next words, once: node ids and viewport in the context, the picture after any camera photo. A circle by itself starts no turn. Words said just after it wait for the voice's answer, 5 seconds at most. The picture is held in memory until those words go, so a call that ends first leaves no file. It goes to the agent on a shared server too, because whoever can read the chat can open its board.
- **The answer** is `{"type":"canvas_point","request":"…","accepted":true}` once GPT-Live has confirmed it, or `accepted:false` with a `sentence`: the check failed, an approval is under way, the line is away, GPT-Live refused it or did not answer in 5 seconds. A circle that was not accepted reaches nobody's next words.
- **One at a time.** A newer circle takes the place of the one before, whether that was still waiting for the voice or for the person's words, and even if the newer one then fails: "this" no longer means the older one. A new line's voice is not told again of an earlier circle; the agent still gets it.

## Screen reports and commands

The call holds an attachment for its authenticated device and session. Send `{"type":"screen","state":{…}}` to report [screen state](screen.md) or set `state` to `null` to clear it. A malformed or oversized report clears it and yields `refused` without closing the call. On a hand-off, the worker adds the reported context within the remaining input budget. GPT-Live never gets it.

Razor forwards `{"type":"screen","command":{…}}` only to a call on the command's exact authenticated device and only outside confirmation. The app sends `{"type":"screen_result","id":42,"result":{…}}`; an already-acknowledged or expired command is ignored. When also attached over HTTP, the app executes a command id only once across the two streams.

Entering readback fails any earlier pending screen command for that device. An unexpected screen report or result cancels a confirmation, so the phone holds reports until it ends, then sends a fresh one.

## Spoken approval

An enrolled device connected directly can confirm one action revision at a time. The operator key, a device named `local` and a forwarded call cannot. An attempt cannot start while the microphone is muted or a mute change is in effect, a hold is active or another confirmation is running. The phone sends no sound to GPT-Live and plays none of it for this exchange. Playback and the final recognition are local, because GPT-Live has neither a reliable end of playback nor a timely onset of speech. Razor relies on the enrolled phone for those, not on an agent, a caption's delay or an after-hook.

1. Send `{"type":"confirm","action_revision":"r1","speech_preview":"Set the timer."}` (nonblank strings up to 256 and 4,096 bytes). Razor sends `hush`, then `{"type":"confirmation","phase":"readback","call_id":"live_abc","device_id":"phone","action_revision":"r1","speech_preview":"Set the timer.","attempt":"…","countdown_secs":10}`. Every phase repeats this binding, except a refused start, which may send just `type` and `phase`.
2. Play exactly the preview. Only after full uninterrupted playback send `{"type":"preview_played","attempt":"…","text":"Set the timer."}` with the actual played line within 90 seconds. Razor requires equality except for whitespace, records the exact text and sends phase `listening`.
3. Capture one unambiguous final utterance and send `{"type":"spoken","attempt":"…","text":"Yes!"}` within 15 seconds. Only “yes” or “confirm” (ASCII case-insensitive, optional final period or exclamation mark) counts. Both texts are at most 4,096 bytes. After recording the exact utterance Razor sends phase `countdown`. These are ordinary `voice_call` lines, not hand-offs to the agent.
4. On speech onset during the countdown or clearance, **before transcription**, send `{"type":"hold"}` (needs `release`) or `{"type":"cancel"}`. Cancel also on interruption, uncertainty or loss of the audio route at any step. Any other command except `heard`, a loud microphone on the line after the first second, a caller caption, a new line, or a lost phone or side connection cancels the attempt. Committed replies wait. After ten seconds Razor pings the provider and requires a matching pong within five seconds before sending phase `clearance` with a fresh `nonce`. Only after all audio has settled, with no interruption, reply within five seconds: `{"type":"clear","attempt":"…","nonce":"…","settled":true}`.
5. Only phase `confirmed` includes the exact `readback` and `utterance` and permits the phone to submit the call and attempt IDs immediately to the service. A timeout, `canceled`, lost connection or restart never grants clearance. Do not retry or recover approval from the conversation.

The service must [redeem the receipt](../scripting.md#session-routes) locally, not trust a copy of a phone message. Verify the returned call, device, attempt, current action revision and actual readback against the frozen preview before acting. The receipt's `device_key` is the authenticated public key of the call connection, null on the local socket; a [pinned service](../configuration.md#local-services) checks it as well as the submitting request's key.

The call holds one receipt for up to 15 seconds. Ending the call, losing the phone, starting another attempt or receiving `hold` or `cancel` drops an unspent receipt. The server keeps only weak references, at most 64, in memory. Redemption removes the reference under one lock and checks expiry, server shutdown, device revocation and enrollment. No room, no receipt, no confirmation.

## Entries

`{"kind":"voice_call","call":"live_abc","event":"started"}` with the `device` and the `person` in the call, where Razor knows them, then:

- one `line` per utterance with `who` (`person` or `voice`), `text`, `start_ms` and `end_ms`;
- `{"event":"marked","photo":"images/x.jpg","x":412,"y":530,"label":"Oil cap"}` for a ring he saw;
- `{"event":"ended","reason":"ended"}`. Reasons: `ended`, `idle`, `cap`, `key`, `lost`, `error`.

Call facts never start a turn, and are not notes that wait. A hand-off is an ordinary person input with `"voice_call":{"id":"live_abc","lines":[12]}`, its photo in `images` and any held choice; it settles open message questions as any person message does. Its sender is the person whose device is in the call, so where several people share the server their words settle only what that person could answer. Each line of a person Razor knows carries their `name`.

Phone meetings reuse these facts with `source: "meeting"`, a `room` speaker with a name, a `named` event and the reason `canceled`.

**Lines.** Each speaker has an open line of their own, so an "mm-hmm" over the other's sentence cuts neither. A line ends after two seconds without a new word, after one second once the other has said three words over it, or at 4 KiB. Only what the person could hear of the voice is recorded.

## Data flow

One loop owns both connections and every clock, and one worker task does every write in order, so a slow save or charge never holds up the call. The work and report queues hold 64 items each; when the work queue is full the loop takes in reports while it waits, so the two cannot block each other.

**What the voice starts with.** The ticket carries `gpt-live-1.2`, the prompt, `[live] speech_eagerness` (`low` unless set), client delegation with an 800 ms acknowledgement delay (the most GPT-Live allows), a developer line naming the agent and its headline (else its title), and the newest person inputs, replies and open questions as typed messages, at most 128 and 8,192 bytes. Names to listen for go in when `[live] names` lists any.

**Hand-off.** The person's words go to the agent once, after a settled pause, idle or working. Two seconds are a pause; GPT-Live's own sign that a request is whole (a delegation) shortens that to 0.4 seconds without another word or sound. Words that follow are a request of their own. Microphone sound alone holds the floor for at most three seconds, so steady noise cannot hold it forever.

Lines that stay in the call record: greetings, listening noises, requests for quiet, and thanks or apologies on their own. Such a line must consist wholly of those phrases with no question mark, so "yes, thanks", "sorry?" and "thanks, now run the tests" go whole. A bare "yes", "okay" and the like goes when a question is open or the voice delegated it. A question is open when one is recorded and unanswered, or when the last thing Razor gave the voice ended in a question mark and the person has given the agent nothing since.

A delegation carries an offset, not the words it is for. It is matched to the pending words when it falls between the first of them and two seconds past the last, and to nothing at or before what was already handed off: a timing heuristic, not an ownership token. While the call is held or quiet, or a confirmation runs, each delegation gets an empty `session.thinking.append` at once, so GPT-Live does not acknowledge it aloud.

**Whose reply it is.** A reply carries a `delegation_id` only when one voice hand-off owns the turn it answers; everything else sends null. `TurnTrack` binds an admitted input to its id by request key, then follows the turn: a second taken input, a typed input, any Razor notice other than upkeep or a job notice for a call made in this turn, a plan-limit wait, an open wait at call start or a reattach makes the turn mixed until a `TurnEnd` after it. An id belongs to one line, so a reply on a new line goes without it.

**A hand-off that could not be saved.** The worker keys each one, and a chosen-model refusal retries once under the same key, so a retry that finds the input recorded does not admit it twice. After a final error the worker asks the session whether the key was saved, which also closes it. Saved: the words are consumed. Absent: they go with the next hand-off, with their photo. Unknown: they are dropped and the phone hears one `refused` saying the request may not have reached the agent.

**The agent's words to the voice.** When the floor is clear, the agent's text and questions are made speakable (Markdown marks, link targets and raw HTML dropped, table cells joined into lines, a one-line code block kept and a longer one said to be on screen) and sent as commentary in pieces of at most 500 bytes cut at sentence or line ends. Structured context makes the voice invent more. A reply of more than one piece is preceded by the `whole` instruction; without it the voice cut long replies short in most trials. A short one that answers no delegation is preceded by `now`; without it the voice often said nothing. A question answered or withdrawn meanwhile is left out.

**Progress updates.** Each tool call sets the current step to its description, else its name. After 25 quiet seconds of work the voice gets elapsed time and the step; an update naming the same step waits for a quiet minute. One quiet clock serves updates and the idle close; it resets on speech, words given to the voice, each streamed piece of the agent's answer, a hand-off, a request taken, and a turn's end. No tool heartbeat goes to the voice: tool descriptions sent as thinking got read aloud.

**Working and halts come from the live `working` line, never from saved ones.** The phone's signal, the updates and the idle close all follow it, and it is off during a plan-limit wait. The call reads it from `attached` before telling the phone anything, and again when it falls 1,024 lines behind and reattaches. A turn ending in an error, a refusal or a plan limit with no known reset is said once, as the fixed sentence from `call.toml`, never the error's own words. Each change to a plan-limit wait is said once with about how long is left. When `context_window.usage_ratio` falls below 0.9 after reaching it, GPT-Live has replaced the voice's context with its instructions and a summary, so hold and the camera's instructions are sent again and its old delegations are forgotten.

**What the model sees.** Unread call lines reach the model as one text ahead of the messages they came with, and a hand-off's words are read once, as the input. The model is told when a call begins and ends, not each start: once that the person is on a call and how to talk there, once that they read replies again. A conversation that opens from a page is told again.

**Spending.** $0.05 a minute, and $0.02 more while the camera is on, through the owner's reserve. The worker charges the most seconds GPT-Live has reported, over all the call's lines, beyond those already paid; a failed charge waits for the next report, and the call's end waits for two more tries a second apart. After Razor was started again under a running call, the first figure is what was paid before. A charge whose answer was lost may be paid twice: the count is a cap, and over is the safe direction. A line GPT-Live never metered is charged its length by the clock. At the cap the voice gets one sentence if the floor is clear, five seconds pass, and the call closes.

**Ending.** A call ends on `end`, the phone closing its connection, 15 minutes with no speech and no turn running, the cap, revocation, or 15 seconds without its phone or its line. Razor sends `session.close` (only the cap waits its five seconds), waits up to 15 seconds for `session.closed` and its usage, writes the last lines, hands them to the agent unless the person ended the call, it was revoked, held or the server is stopping, records `ended`, sends `closed`, and reads the phone to its own close so it gets the reason. The agent's work goes on. A connection that takes nothing for five seconds (GPT-Live) or 25 seconds (the phone), or leaves 256 messages unsent, is lost. The server's stop ends every call `lost` and exits once they end or 20 seconds pass. Nothing ends a call that a crash or a kill left open: its session goes on counting it as running.

**Logs.** No speech is logged. `razor: call ended:` has the session, the call, the cause and how long ago each side was last heard. `razor: call turn:` has, for each hand-off, the milliseconds to the agent taking it, its first output, its first text, the first reply given to the voice and the first words heard after it. With `[live] log` on (the default):

- `razor: call live:` at the end: the model and `speech_eagerness` GPT-Live echoed, the peak `max_context_ratio` and the delegation counts.
- `razor: call told:` for each thing the voice is given: its kind and size. `razor: call sound:` as the phone reports it.
- `razor: call reply:` for each reply (`entry` zero for a status): `queued`, `sent`, then one of `played` or `dropped`, with a reason. `played` means the voice said something the person could hear after it was sent. GPT-Live names no reply, so words of its own take that credit, and the log does not certify the wording.

## Known limits

- A person who pauses longer than 1.5 seconds can hear the voice begin.
- Words lost with a dead line are gone from GPT-Live; the phone's own tape plays the last of them into the next one.
- `speech_eagerness` is server-wide, not per owner like `call_voice`, and the delegation window and caller-stamp lag were measured at `low` only.
- A mid-task spoken correction joins a mixed turn and carries null.
- A `choose` still in flight can take a `refused` meant for an unrelated hand-off.
- The model is compiled in; a project without access to `gpt-live-1.2` gets no ticket.
- `62-live-call` covers an everyday call, two speakers at once, mute, hold, the daily limit, lost lines, one that goes quiet without closing, words said while Razor cannot hear them, another person's camera, whose words settle a question put to one of two people, a phone that comes back, mute replies that come after the phone or line they were for, another call, the camera and a ring, a circle on the board, and a confirmation. Timed-out mute replies, the farewell, the log lines and the bounds on waiting work are checked by reading the source only.

## Why one loop

An earlier relay ran three tasks sharing mutex-guarded socket halves and an event channel. The loop owns every piece of call state without locks, and one computed deadline replaces polling. The worker's end is the call's end, so final usage needs no separate drain.

## Stand-in

`flows/live.py` stands in for GPT-Live: `python3 flows/live.py --port N [--script events.json] [--capture DIR] [--refuse STATUS]`. It trades an offer for an answer whose `sdp` names the session, and refuses a ticket or a command GPT-Live would refuse, so a flow that sends one fails. No sound goes through it: a script plays what was said, and the caller's microphone where it matters, in order (`after`, `wait`, `delay`, `drop`, `stall`). It captures each command, takes an `answer(command, n)` hook to refuse, delay or withhold a reply, and answers `session.close` with the latest usage.
