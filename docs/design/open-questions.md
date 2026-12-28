# A question stays open while they talk about it

Built in the server. The Apple apps draw it (`docs/design/` in their own repository); the terminal shows the open question as before and has no Undo.

People rarely answer a question with one of its options. They ask what it means, change half of it, and say yes three messages later. So nothing a person writes takes an agent's question away. It leaves by a tap on one of its options, by the agent settling, changing or [withdrawing](withdraw-question.md) it, or when the session is closed.

## What a message does

`Session::say` stamps a person's message with the `message` questions open at that moment (`Input.beside`). The row's ask then says `talked`, and the agent reads one line under the message: which question is still open, and not to ask it again. An alert never repeats for a question that was talked about.

**Words typed on the question itself** (`{"text": …}` on its route) are talk about it too. "Wait, what? Elaborate" picks nothing, and a card that vanished on it left nothing to tap. `Session::answer` saves them as the person's message with the question as its `quote`, so they reach the agent at once like any other. The agent reads that they were typed on that question and that no option was tapped, that it is still open, and the three ways to close it. The receipt says `"open": true`, and that is how a screen knows to keep the question. They are talk also when they spell out an option: only the tap is a yes.

Typed words are still the answer, and close the question, where nothing else could be:

- it has no options;
- a program waits for it: it has `bind`, or Razor asked it itself (a gate, a sign-in, a tool server's form, an offer);
- it has a page, because a page's own send button posts what was chosen in it as words on this route;
- they are the words the agent put beside a Yes (below), which is how a screen sends that Yes when they match no option;
- they are what the [`ask` command](../configuration.md#notifications) printed.

Since 2.0 a fact says when a question opens and closes, and only facts do it. In a record from before 2.0 no fact says so, and there a person's message still closes the unbound questions above it: reading an old chat again brings no dead question back.

In a channel, words that tag a thread with an open question are talk too, and the line's act says `steer`. Only a mark on the question's line, or a tap on the question itself, answers it.

## What needs a tap

`calls::tap` decides, once, from what the agent sent; the reason is `tap` on the ask. A tap is needed when any of these holds:

- `decides` is `spend`, `publish`, `message`, `destroy`, `security` or `start`;
- it has `bind`, `about` or a `plan`, or Razor asked it itself (a gate, a cyber question, an offer);
- the question or an option has a word for paying, publishing, sending, deleting, access or starting agents, even if the agent said `direction`;
- the agent said neither `direction` nor `internal`.

A false alarm costs one tap; a miss could spend money on "sounds good", so not sure means a tap. The core keeps `tap` on the open question and refuses to settle one that needs it (403), so no path through the server gets around it. A [resident](channel-scenes.md#a-resident-answering-for-its-person) may not answer such a question for its person either.

## Settling it from words

```json
{"type":"settle","to":"parent","question":["session",42],"ref":57,"text":"Dark, with a bit of green"}
```

`ref` is a message of the person, sent after the question and not taken back; 0 is the latest. If the question is for one person, that person must have said it. `text` is the answer in the person's words, or one option copied exactly.

- **A choice of direction** is settled: one `ask` entry with `settled`, holding the message, the words and the option. It is the agent's reading and is never shown as the person's own answer, so it is no [yes](bound-question-approvals.md) to anything. The ask moves from the row's `asks` to `settled_asks`, until the person's next message.
- **One that needs a tap** stays open and gets the words beside a Yes (`ready`; `worded` on the open ask). The agent is told to wait. With `bind`, `about` or a `plan` only one of its own options can be made ready. Yes is an ordinary answer. The person's next message takes the words away, because they may no longer hold.

## Undo

A person's message with `reopens: <entry>` opens a settled question again and tells the agent to stop the work it started, undo what it can and say what it could not. It works until the person says something else; then it gets 409 and the thing to do is to tell the agent. A question for one person is reopened by that person alone; anyone else gets 403 with the name of the one who can. A refused turn takes its own questions with it, also settled ones.

## Changing it

A new question with `question` naming the old one takes its place in one save (`changes` on the ask). It has a new id, so a tap meant for the old wording gets 409 and can never count for the new one. No withdrawal line is written.

## The table

The state says which questions are open, and `state` in the [`questions` table](ledger.md) comes from there: `open` while it is, else how it closed. `answered` is the person's own answer, with `answer`, `answered_by` and, for a tap, `chose`. `settled` is the agent's reading of his words, in `answer`, and has neither of the others. `withdrawn` is one taken back, changed, or gone with its session or a refused turn. Undo makes it `open` again.

## What holds it

Flow `331-talk-keeps-it-open` holds talk, words typed on the question, settling, the tap, Undo, a restart and a change, and that the `questions` table agrees with each. The simulator plays them in any order with crashes and refused turns.
