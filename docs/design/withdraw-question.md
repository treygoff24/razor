# Withdrawing a question

Built in the server and terminal. The Apple app's drawing lives in the app's own repository.

When a question no longer matters, the agent that asked it can take it back. If what the person wrote decides it, it [settles](open-questions.md) the question instead; if the plan changed, it asks the new question in its place. The question leaves the person's board and answer controls on the next live update; its words and the withdrawal stay in the conversation. A withdrawal never speaks for the person.

## The call

The agent passes the id its question returned:

```json
{"type":"withdraw","to":"parent","question":["session",42]}
```

The id must name one of the caller's own open `message` questions; `to` does not matter. Everything else is refused with "This is not your open question.": another session's id, a closed or already withdrawn question, and a waited sign-in or MCP question (withdrawing it would strand its waiter). A missing id never means "the last question". A copy of the session cannot close its source's questions.

The core checks the question is open and appends one `question_withdrawn` entry, whose only field is `ask`, in a single step, so two withdrawals, or a withdrawal and an answer, cannot both succeed. The fold closes that one question and keeps every other open id; replay after a restart closes it again. Closing a session withdraws every question still open in it the same way.

**A question to another agent**, a helper's to its parent included, is taken back the same way, since an agent that never answers would leave it open for good. The one that was asked is not told and keeps the message; an answer it still sends is refused with "That question is no longer open.", so nothing wakes the one that asked, however late it comes and also when that one is a helper that has finished since.

**Why a separate entry.** Closing on the withdraw call's Result would race: the Result is written after the action, so an answer could land between check and Result. `Withdrawn` takes a queued *input* out of delivery and the thought stream's `void` drops live thinking; neither can close a tool call that already happened. Never infer a withdrawal from a later reply, silence or matching text.

## Answer and withdrawal crossing

The core orders them. Answer first: it closes the question and the withdrawal is refused. Withdrawal first: a late answer is refused with 409, "That question is no longer open.", and the agent never sees it. A configured `ask` command keeps running, and what it prints is dropped in the same way.

## What people see

- **Terminal:** a gray line, "Question withdrawn: " and the question's first line, at the withdrawal's place. The question band moves to the next open question or disappears; unsent words stay as a draft.
- **Apple apps:** the board and chat dock move to the next ask. The transcript shows one quiet line, "Question withdrawn: …", or just "Question withdrawn" when the call is not loaded. A view that only sees an id disappear says "Question closed", never "Answered elsewhere": it does not know who answered. An open question page stops accepting answers once the id is gone and never sends its text to the next ask; losing contact alone is not a close.
- **Lock screen:** opening a question pushes; withdrawing one sends no recall push. Delivered alerts are reconciled when the app next gets the complete owner list, so an old alert can show until then. On known closure, the notification says "Question closed" with no answer actions; an action already taken still addresses the original id.
- **Rebuilds:** a rebuild carries incoming asks, not the agent's outgoing questions, so it adds no line for a withdrawal.

Flow `160-session-operations` covers a program withdrawing a question and its refusal once answered. No flow covers the agent's call, a restart or copies.
