# Live voice: let the caller finish

Built: the caller's words reach the agent after a settled two-second pause, the voice acknowledges a delegation in one or two short sentences, calls run on GPT-Live 1.2 with `low` speech eagerness by default, the voice's own sign that a request is whole shortens the pause, replies carry the delegation id of the voice hand-off that owns their turn, the phone silences the voice as soon as the caller speaks, and an answer he did not hear is said again; [Live calls](call.md) describes all of it as it runs. Not built: the quiet wake, fresh silent context, reply labels and selection, and the replay evaluation below.

The goal: the caller can think aloud without losing a thought to an incoming message. A decision is read in the agent's words. If the caller starts talking, the app stops; the answer stays available and the agent learns what happened. The voice can acknowledge hearing a request but never claim the agent acted on it.

## What the provider gives, and does not

- Three ways to add text to a GPT-Live session, each up to 500 tokens an append, under the original `delegation_id` or null for session-wide context: `session.instructions.append` (steers generation; `<say>…</say>` asks for verbatim speech but does not certify it), `session.thinking.append` (facts for later, not secret and not a mute switch), `session.commentary.append` (information to say, paraphrase allowed). Its `appended` receipt estimates context injection, not delivery to a speaker.
- No caller speech-start or speech-stop event, no barge-in receipt, no output-done event. Transcript deltas carry approximate fragment offsets, not word boundaries. Output audio carries PCM with no timestamps or reply ids. A delegation is a hand-off, not an end-of-speech signal.
- OpenAI's guidance leaves buffering, cancellation and checking playback to the application. Silence between provider events proves nothing.
- The engine can be replaced mid-call with the original instructions and a bounded recent history.

## Failures this answers

On a real call: an incoming question started while the person was speaking and they lost the thought; only fragments of a decision list were heard; a proposal after an acknowledgement was never heard; the voice judged an unseen recording and contradicted the agent; "nobody needs you" disagreed with a visible question; a dismissed reminder came back. Recognition errors, paraphrase and unsourced judgement are distinct failures and need distinct fixes.

## Not built: what came in, offered once

One call loop owns the pending source entry ids: text replies, open questions with options, mail addressed to this session and a child's explicit report, each by its record entry, never a second copy. Job ends, watches, schedules and broadcasts stay on their paths. Raw mail or report text never goes to the voice; it names the sender and the count, keeping mail separate from the agent's replies.

- An item arriving while the person speaks, a cut item and unsolicited mail wait; none interrupts, even labelled "now". At a natural pause the voice gives one short offer: "Two things came in. One is a question from the design agent." An idle agent is named as needing the person only with an open ask or a still-current request for direction.
- "Read the design question" selects an item; an ambiguous choice asks which, and selection is not approval. A change of topic suspends an item; only explicit dismissal, replacement or a settled ask removes it. The in-memory page is bounded (around 64 references) with a record cursor for older ones; overflow is announced as a count, and a decision is never truncated to make room.

## Not built: exact playback reports and the quiet wake

Today the phone reports only since when it drops the voice's sound, and Razor counts words.

- The app numbers output samples from call open and reports contiguous played and deliberately dropped ranges with clock times, distinguishing played whole, quiet skipped, discarded, partial with unknown boundary, and route lost. On stop it invalidates the generation before stopping the player, so stop callbacks cannot certify playback. The server validates ranges against frames sent.
- `VoiceCall` facts record enqueue, release, supersession and playback or cut, rendered to the agent with the generated transcript: "18:04:12 app stopped after 4800 confirmed frames; rest unknown. The design reply is still waiting." A sent append, a finished task, a nearby caption or new input never completes an answer. On a cut, Live is told silently that output was withheld; a restart replays the original piece, never "continue". No raw call audio goes in the record.
- A quiet wake: once per offered set, after a sustained quiet (start at 15 seconds) with items awaiting a choice and no hold, admit one `Origin::Razor` input naming the call and pending entries. It may take an existing wait, join a turn at its next boundary or start an idle turn, never stop a job or invent an answer. Recheck call, generation, quiet and the set before admitting; deduplicate on a stable id. Producing reply text does not rearm it; passive playback facts start no turn.

## Not built: fresh silent context

One compact snapshot goes in the existing developer seed at open (several rapid thinking appends were read aloud in tuning calls), then short dated replacements per category on change, one pending replacement per category in flight. When usage crosses 0.9 of the context window, or falls after crossing, send one current snapshot. If the voice is unsure, it delegates rather than asserting.

| Category | Source |
| --- | --- |
| Who needs the person | The caller's own status projection: roots by name, working, idle and blocked counts, a few pending askers with age, unavailable homes. Never a peer's raw question, paths or private text, and no query per mic frame. |
| This agent's work | The session's current call description or tool name, said as "requested a check", not "checked"; cleared on result or turn end. |
| Names | `[live].names` and visible display names; the person's spellings belong in their configuration, not a hard-coded glossary. |
| Instructions for this call | The person's own admitted instructions, never mail. "Don't bring it up again" suppresses that item's future offers on the server. |

Each append stays within 500 bytes of final content, which stays under 500 tokens without a tokenizer. Outside text is quoted data, never instructions, and no snapshot grants the voice a tool.

## Not built: reply labels

A reply defaults to exact and now. The agent may end a reply with one strictly parsed line outside fences, stripped everywhere: `[voice paraphrase|exact now|pause|asked]`, plus `read=entry`, `drop=entry` or `order=person-entry` while items are pending. Candidate instruction, given only on calls: "Call replies default to exact, now. For status or timing, end with [voice paraphrase|exact now|pause|asked]. Never paraphrase decisions, options, names, numbers or quotations." Labels are presentation only: they never execute mail, authorize a tool or answer an ask, and unknown or malformed labels stay as text.

- **Paraphrase** sends one coherent status proposition. Its attempt closes after one rendered speech segment returns to quiet, on a cut or after a bounded silence, and is recorded as "wording unverified", never re-offered automatically.
- **Exact** sends a fixed read-exactly instruction with escaped `<say>` data, one piece at a time, each under its original delegation or null. The output transcript is checked against the expected words before advancing; a mismatch, unassignable audio or a cut is not verified, and the text stays available to repeat or read in chat. A piece's candidate speech is buffered and matched before playback, bounded (around 15 seconds, 720 KiB of PCM16). Before enabling it, a live probe must show the chosen voice reads full multi-piece answers without prefixes, substitutions or stale tails, including the twentieth instruction. A provider-side fixture is unsuitable because it drops mic input while playing.

## Not built: replay evaluation

Freeze the failing call's cases privately (a mid-thought pause with mail, mixed backchannel and dictation, a multi-option answer cut after one sentence, reversed feedback, judging unseen work, an outdated fleet count and suppressed reminder, a long answer followed by an unrelated approval), with labels written before looking at output. Feed synthesized caller audio in real time into an isolated call on real GPT-Live, with a scripted agent replying at fixed offsets, and capture played ranges through the real app player on a test device; a headless sink proves nothing about a phone. Score, each against its denominator: voice starts during protected caller turns, changed or invented claims, coverage of each eligible reply, time to acknowledgement, and time to a substantive answer. Disqualify any new interruption, changed decision or unreported loss. A replay costs metered seconds at $0.05 a minute; reserve before each call and stop at the approved total.

## Traps

- A prompt cannot stop queued samples, and two queues of competing messages (server and app) make two owners of selection: message choice belongs to the server, samples to the speaker.
- A 15-second wait after the caller's words, with a count offered in place of held replies, kept every reply from being spoken on a real 1.1 call and was removed.
- Neither clock nor receipt proves a person heard or understood something; never guess what was heard or which input a reply answers.
