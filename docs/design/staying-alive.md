# Continuing after a plan limit, Mac sleep, and setup failures

After a plan refuses, Razor tries another account on the same model, then a fallback model where the settings name one, then waits for a known reset, or for the person. What the core does with each refusal is in [the core](core.md#a-plan-limit); this page has where a refusal comes from, what the person sees and the reasons. It builds on [Claude](claude.md), [Responses](responses.md) and [setup](setup.md). A session pinned to one subscription changes no account ([usage.md](usage.md#choosing-the-subscription-for-one-session)). A Mac server on mains power holds a system-sleep assertion for its whole life ([sleeping-machines.md](sleeping-machines.md)).

## What the person sees

| Situation | Behaviour |
| --- | --- |
| A plan refuses, before the turn did anything | Another account on the same model, then the fallback model, then the reported reset. |
| A plan refuses in the middle of the work | Another account carries the same conversation on from its last finished step, where the route can. Otherwise as above. |
| Claude refused in the middle of the work, with no account or fallback left | NeedsYou, reason Limited, `paused_limit`: paused until the person tries again or stops it, even when a reset is known ([below](#paused-after-progress)). |
| Waiting for a reset | Working, reason Limited, with `retry_at`; a question takes precedence. |
| No reset known and no other account | NeedsYou, reason Limited. The next message goes on, or Try again now. |
| The person writes while it waits | The message is kept, and a notice says until when and how to go on at once. |
| The person wants it tried now | "Try again now" makes one attempt at once with no input ([below](#trying-again-now)). |
| Stop during a wait | The wait is over, no model request is sent, and the chat rests with "stopped" as its last word. |
| Installing a release | Each phase prints to stderr where that is a terminal; stdout is still the installed binary's path. |
| PATH needs changing | The shell's command is repeated at exit, after setup, its failure, or an installer rerun. |
| A requested setup sign-in fails or is cancelled | Setup exits unsuccessfully there, with the cause and the retry command. |

There are four agent states. Clients render its reason and format `retry_at` in their own time zone ("This plan has reached its limit. The agent goes on with Fable at 4:10 pm"). The server never formats a clock time in its own zone. There is no new screen, account store, retry setting or polling service.

## Where a refusal comes from

- **Claude.** Before an incomplete turn's result the bridge sends one typed `limited { retry_at, spoke }` line for the attempt: the latest reset among hard refusals, or null when any refusal's reset is unknown. A rejection takes that event's own reset, unknown included, never an older one's. One whose reset has already passed, by a fast clock or a slow start, counts as a minute from now: tried at once it would be refused again. Warnings and utilization alone are not refusals, and rejected plan telemetry with allowed extra usage is not one even if the turn later stops.
- **ChatGPT.** Only HTTP 429 with `error.type = "usage_limit_reached"` is a subscription limit, with `error.resets_at` in epoch seconds (Codex's own reading of the body). Any other 429 is not, and a chat [waits it out](responses.md#data-flow) inside its attempt. The reset is the later of the body's and the latest one among the exhausted windows in the response's `x-codex` headers. With neither, or when an exhausted window gives no reset, the refusal needs the person. A plan limit is never retried on the same account within the attempt; provider-key requests keep their bounded backoff.
- **Validation.** A reset counts only if it is within seven days of now, before or after. Unknown provider data stays unknown and fails visibly. No credential is saved, and of an error body only what the [notice of a wait](responses.md#data-flow) quotes.
- Schedule only from fresh typed refusals: never parse old time-of-day sentences, and never substitute a model an error suggests.

## Account switching after a refusal

The refused sign-in is kept with the turn, and the next attempt chooses among the others ([Subscription allocator](subscription-allocator.md#the-allocator)). Each is tried once in a turn. A pinned session, cyber mode and keyed routes never move.

- **Nothing was done yet:** the turn starts over on the other account.
- **In the middle of the work:** the conversation goes on there from the last place, with every finished step in it, so no command runs twice. Claude can, because the plan accounts of one payer share their transcripts, and GPT can on a ChatGPT plan, because every request carries the whole input. Reasoning that is bound to the old account may be dropped; the request still succeeds. What the refused request carried goes again. Without a place at the last finished step the turn does not move, because a page might leave a step out and the agent would do it again.
- **The old conversation is kept** until the new account has answered.

There is no switch before a limit: an account near 95% keeps serving until it refuses, because the allocator already prefers roomier ones and a proactive move would break the prompt cache for little gain.

### The fallback model

When every account has refused, the session moves to a model its settings name: a preset's `fallback`, or for a resident its own list, else the person's. It takes the next one after the model in use, so it never goes back and forth, and only one that can run. The session says that it moved, why, and how to go back, and stays there until the person switches back. Another lab's model opens with a page. Cyber mode and a pinned session have none, and the shipped list is empty.

## Waiting for a reset on one account

A `limited` line says until when, on which account, and the `Wait` beside it is what the core goes by. It survives a restart, and the time is the wall clock's, so a machine that slept is not late by all of it.

- **At the reset** the wait ends, and the agent is told in one line that the plan limit has lifted and to carry on. The account it was on is tried first, and another one with room if that refuses again.
- **What is said meanwhile** is kept and goes then: a plain message, mail, a command's end. A message that names another model, or a command such as `/handover`, tries at once.
- **A turn of the clock's own** on another model ends as limited and leaves the chat's own work alone.
- **Taking back** the only message that waited ends the wait, unless work was cut in the middle.
- A helper that waits for a time reports nothing meanwhile. Without a time its parent gets a blocked report.
- The apps push one plan-limit alert, and a schedule or watch that ended this way is told through `notify`.

### Paused after progress

Two limits do not go on by themselves, because what happens next is the person's to say:

- A turn on Claude that had done something, where no other account and no fallback can carry it on. Claude Code edits files with its own tools, and the chat may have been in the middle of that.
- A sign-in the person chose for the chat that is out for more than an hour. The row would read Working for days. A notice names the choice: another subscription, or Stop.

The row says NeedsYou with reason Limited and `paused_limit`. No timer, night, mail or schedule starts a turn. **Try again now**, or a message that names another model, does. **Stop** sets the paused work aside. A helper stays live and tells its parent once, in a note, that it is paused and will report when it finishes; the parent hears nothing more until then. A restart changes nothing about a pause. Work sent with [Persistent](core.md#persistent) is never paused: the person has said already that it may go on, so it waits for the reset, or tries every half hour when none is known.

The terminal shows "This plan has reached its limit. The agent is paused until you type /retry or stop it." and a static amber `◆ PAUSED` line. `--print` says it once and returns with a Limited end instead of waiting.

### Trying again now

`POST /v1/sessions/{id}/retry` asks for one attempt now, with no input. It needs the authority to send input to that session, and is forwarded to a remote session's server as input is. It ends the wait and tells the agent to carry on from where it was. The account it was on is tried first, unless another was chosen meanwhile. When nothing waits for a plan it answers 409 with a sentence. If the plan refuses again, the chat waits again.

The apps offer it while the reason is Limited and either the state is NeedsYou or `retry_at` is still ahead. The terminal always lists `/retry`. Moving a paused session to another subscription is a pin and then Try again now.

## Installation and setup

- The installer prints a phase to stderr, where that is a terminal, before download, checksum, unpack, Node preparation and bridge dependencies, the first before any network I/O; a cached release says so. Stdout stays the binary's path and the failing command's exit status is kept. No percentages or duration guesses.
- If the bin folder is not on PATH and stderr is a terminal, the fish or sh/bash/zsh command is repeated at exit from the cleanup path, after setup, its failure or cancellation, and on a rerun, which also prints the absolute setup command when setup is still needed. Shell profiles are never edited.
- Setup returns an error as soon as a requested sign-in fails or is cancelled. With both providers, a failed first prevents the second; a failed second keeps the first. Saved credentials and settings survive. Browser download, doctor and the offer to open Razor follow only successful sign-ins.

Flow `91-plan-limits` covers waiting out a limit, moving between sign-ins, a restart while paused and what carries the turn on; `razor-sim` plays limits in the middle of the work, waits, early lifts and pins. `337-own-installer` runs the installer and `68-model-choice` runs setup, but no flow checks the phases, the PATH command or a failed sign-in.
