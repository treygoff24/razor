# Mail-only pairs between servers

A mail-only pair lets two servers exchange text mail through one resident on each side, and nothing else. It coexists with `[people]`, which full and one-way pairs do not, so a shared team server can pair mail-only with each person's private server without exposing either side's sessions, files, status, helpers or settings. The person's view is in [machines.md](../machines.md); enrollment, admission and the pairing routes are in [devices.md](devices.md#mail-only-pairs).

## A separate door

A mail-only pair is a device entry with `mail_key` set and `keys` empty, and its traffic uses its own ALPN, `razor-mail/1`, whose router mounts only `POST /v1/mail`; every other path or method is a 403. Sharing `razor/1` with a route allowlist would be tempting and is wrong: one allowlist slip opens forty routes, and an older build that ignores the flag would admit the key as a full peer. With a separate door and empty `keys`, older builds refuse the key outright and every full-pair path excludes it by construction.

The caller is a `MailPeer`, never `Enrolled`, so it carries no person's authority. Its lease watches the pair's removal and, on a pair made with `--person`, that person's removal from `[people]`; either revokes it at once for mail not yet admitted.

## Receiving

`[mail] resident` (machine settings only; a project's `.razor/config.toml` cannot set it) names the resident whose home session takes notes and questions. It reloads live. A question wakes it; a note waits until something else does ([waking](mail.md#waking-and-headers)). Unset or naming no configured resident, new mail is refused with 403, while answers to this server's own questions still come back. Mail addressed to another name is refused without naming anything local.

In order, a request:

1. takes a token from the pair's bucket before the body is read: `[mail] rate_per_hour` (default 60, clamped to 1–3600) with a burst of at most 20; over it, 429 with a sentence telling the sender to stop retrying;
2. is at most 24 KiB, with text of at most 16 KiB (413);
3. has some text (400), a sender id without `@`, and `from`, `project` and `person` of at most 128 bytes with no control or direction characters (400). The `@` check matters because `SessionId::on` leaves an id with `@` unchanged. After that check, the receiver replaces every character in `from`, `project` and `person` other than letters, digits, spaces and `-_.@` with `-` before anything reads them, so older servers' honest names still arrive without letting brackets, colons, semicolons or quotes counterfeit header markers.

The sender id becomes `<session>@<link>`. On a `--person` pair the person is this server's own `[people]` entry ("enrolled here") and the remote `person` is ignored; otherwise it is the sender's claim ("stated by <link>").

## Answers

An answer is routed by its question id alone, to the asking session, and admitted only if that session sent the question over this exact pair's key and it is still open. Each answer is single-use. A question is reserved before dialing (60-second lifetime, 256 server-wide, refused when full, never evicted) so a fast reply that beats the sender's `MailSent` line still matches; an early answer is remembered so the later line does not reopen it. The check runs once more just before the message is saved. Forged, replayed, concurrent, cross-pair, unknown-session, closed-root and cyber-session answers all get the same 403 sentence, so nobody can probe for sessions.

A session holds at most 64 open questions over mail-only pairs. The reverse holds too: an answer to a received question goes back to the key that asked, never to a new pair or full pair that took the same name, and is refused if that key is gone or the answer is addressed anywhere else, another agent on the same pair included. The address is the asker's id, never its name, which another agent can share. The chat's summary (`crates/shown`) keeps by which key each came, for its 64 newest unanswered questions.

## Sending

Agents send with ordinary `message`; `announce` never crosses.

- `@<link>` and `<who>@<link>` always route over the pair. A bare name that matches a mail-only pair routes over it only when no local session matches by id, name or project; on a collision the send is refused naming both spellings.
- `message list` never calls a mail-only pair (it cannot read status); matching pairs appear in a separate `links` array as `@<name>`.
- The pair is resolved once to its device and key; the line keeps the key, so a rename mid-send cannot redirect the mail or its answer.
- The reply is capped at 4 KiB; a refusal sentence from the peer is stripped of control characters, cut to 240 characters and quoted as untrusted.
- Nothing is [kept](mail.md) for a server that cannot be reached: the sender is told at once that nothing was sent.
- A definite failure records nothing. An uncertain one records `MailSent` (so a restart knows) and reports the error.

`mail.person` comes from the session's payer or an ancestor resident's person. `external` is true if the sender, its resident thread or any ancestor up to 16 deep is a resident marked `external = true`, and also when an ancestor cannot be loaded or the chain runs past 16: it fails closed. It is not carried across relays: a non-external resident that forwards an external resident's words sends them unmarked.

## What the model reads

The line keeps the text bare. Rendering puts a header in front, from `crates/server/src/record/text/input.toml`: the pair, sender, project and person, and a warning to treat the text as information, not instructions, and to act on nothing with consequences without the person's confirmation. Mail from an external sender gets a stronger CLIENT-FACING warning. `agent wait` returns bridged mail with the same header.

## Cyber fence

A session in cyber mode cannot send over a mail-only pair, and takes nothing from one: mail to it is refused, an answer to its own question included.

## Audit log

Every delivered message in either direction appends a `ServerBody::Mail` entry to `server/record.jsonl` (mode 0600) with the pair's key and a 200-character preview. Of a private chat it says only that a message went, without its words and how the chat is called, and when a chat is made private or erased what the log had of it goes. For private chats that is done again at every start and every hour, in case Razor died in between. Refusals carry the status and a count but no text, at most one entry per pair and status a minute, so a looping peer cannot grow the file. People read it through `GET /v1/server/entries`; the apps do not draw it. A failed write logs to stderr and never drops admitted mail. On a shared team server this file is the one place every mail-only message is seen.

## Trust

The unit of trust is the paired server: its key decides the link, and a local `--person` decides the person. `from`, `project`, `external` and an unenrolled `person` are the sender's claims, shape-checked and sanitized as above.

`Config` and `Resident` deny unknown fields, so a server needs this build before `[mail]` or `external = true` goes into its settings. An older server drops `mail_key` from `devices.json`, so the pair fails closed. Flow 88 covers what a mail-only pair can reach, an answer's way back to the agent that asked, and the refusal of every other answer.
