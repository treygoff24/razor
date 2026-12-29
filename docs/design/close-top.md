# Agents close top-level sessions

A person ends a top-level session with `/done` (a closing turn, then it closes) or `/end` (it closes now). `agent stop` and `settle` reach only the caller's own helpers, and a session started with `start_top` is nobody's helper, so the `agent` tool has a `close` action: the person's two closings, for top-level agents and residents, with a guard and a record of who closed what and why.

## The rule

1. A top-level agent or a resident's thread may close any other top-level session, here or on a paired server, when the person asked or the session's work is done.
2. It may close its own session by naming its own bare local id. That choice is not `asked`.
3. Helpers cannot close top-level sessions; a helper ends itself with `agent finish`.
4. Wrap up is the default; `now` (close at once) is for when the person asks or the session does not get on.
5. A one-line reason is required. It goes into both records with who closed it and how.
6. Without the person's word (`asked`), a session with open work is refused.

`child` is the target's session id, `<id>@<server>` on a paired server; display names are not taken. `asked` is the caller's claim. Code cannot verify the person's word either way, so the record is the safeguard: both sessions show the claim and who made it.

## Closing another session

The caller's server refuses a caller with a parent and a reason that is not one line. A paired target gets `CloseTop`; the receiving server writes the caller as `by@peer` from its authenticated peer name, so a peer speaks only for its own sessions. Either way `close_top` runs on the target's server and writes the line "NAME (SESSION) asked this session to wrap up: REASON" or "NAME (SESSION) closed this session: REASON", plus " The person asked." when `asked`.

The check runs just before the closing. Asked on the same server, the notice is saved first and the closing after it, so a closing that then fails leaves the notice behind; asked by a paired server, the two are one save. Always refused, even when asked: a helper, a resident's home (it stays open), a resident's run that no person wrote in (it closes itself; one a person joined does not, and is closed like any other session), a channel thread (`/kick` it), a closed session, and a second wrap-up while one waits (it would replace the first; `now` still closes). Unless `asked`, the refusal names the first open thing: an open question to the person, a live call or recording meeting, an unsettled helper, a running job, a person's message to answer, or, for a wrap up, a turn under way. An unread note from an agent or a program is no such thing: the turn that wraps up reads it.

Wrap up admits the standard closing input with the line on top, so the target's model reads why; that text does not say the person asked, since an agent may have. Close now stops the turn as `/end` does. Either way the line is appended as a notice, and the caller's result is the line. Neither touches the person's draft.

Programs use the same protection for a resident's home and a run that closes itself through [the `/done` reason form and `/close`](done.md#programs). They cannot use `asked` or the agent's `now` override.

## Closing itself

An agent closes its own session the same way, with the same guard and the same line. Its own turn under way is no reason to refuse. A person's newer unread message refuses it ("Answer the new message before closing this session."), even when asked. Without `asked`, waiting input refuses it too. The person's unread input is checked in the save that closes or asks for wrap-up. A wrap up waits until the calling turn ends and then has a turn of its own. Close now stops the calling turn, with no further model call.

## Traps

- **The person's later message wins.** A newer person message or answer defeats a wrap up, whoever asked for it, whether it waits or joins the closing turn at a tool boundary: the turn ends without closing and the message is answered ([one rule](done.md#one-rule-decides-every-close)).
- **Live calls fail closed.** The fold keeps ids of calls started and not ended, at most 64; past that the oldest is forgotten and no longer refuses. A start whose end a crash lost refuses closing until the person asks.
- **Running jobs** are all commands with no recorded end, a turn's own foreground command and one a Folio control started among them.
- **Trust across servers** is attribution, not isolation: a paired server's operator can already end sessions there.

