# Models and sign-in

A Claude subscription or a ChatGPT subscription is enough to run Razor; no API key is needed. An API key for almost any provider works too, a company's AI gateway included ([Providers](#providers)). Razor reaches Claude through Anthropic's Agent SDK, GPT through OpenAI's Responses API, and every other model through an OpenAI-compatible chat endpoint; a provider says which of the three its models speak. Each session runs on one model at a time: switch with `/model` in the terminal app, start on one with `razor --model <name>`, or set the default with `model` in your settings. With no `model` set, new sessions start on `opus` at `high` effort.

The names in the table are model families. A family name follows that family's newest release as Razor's updates move it, so a session on `opus` uses a new Opus on its next turn after such an update; a full id with a version, such as `claude-opus-5-6`, stays on that release ([Family names](#family-names)).

| Family | Names | Sign-in | What it costs |
| --- | --- | --- | --- |
| Claude | `opus`, `sonnet`, `haiku`, `fable`, or a full `claude-…` id | `/login claude` or `razor login claude` (`razor login console` for a Console account) | Your Claude plan's usage limits; or API prices on an Anthropic Console account or key |
| GPT | `sol`, `terra`, `luna`, `astra`, or an exact GPT id | `razor login` | Your ChatGPT plan's usage limits |
| Gemini | `carbon`, `hydrogen`, `neon`, `helium` | `/login google` or `razor login google`, or Google's API key | Your Google plan's usage limits; or Google's API prices on a key |
| DeepSeek, GLM | `deepseek`, `glm` | The provider's API key | The provider's API prices |
| SubQ Savant | `savant` | SubQ's API key with [Savant access](https://docs.subq.ai/using-the-api/generate-text/) | [SubQ's API prices](https://docs.subq.ai/using-the-api/models/) |
| Abliteration Arlen | `arlen` | Abliteration's API key | [Abliteration's API prices](https://docs.abliteration.ai/pricing) |
| Any provider's model | `<provider>/<id>`, such as `openai/gpt-6.2-sol` or `gateway/my-model` | The provider's API key, or none | Whatever that provider charges; nothing for a model on your own machine |

Ordinary effort, how much work the model puts into each step, is `low`, `medium`, `high`, `xhigh` or `max`, set with `/effort` or `--effort`. Some chat models stop below `max`; asking for more gives them their highest. [Persistent](#persistent), for one piece of work, goes with every model.

If the latest turn stops and shows **Sign in to Claude**, **Sign in to ChatGPT** or **Sign in to Google**, press it and follow the provider's own sign-in page. Keep any sign-in code in the sheet, not the chat. Razor continues the waiting work after sign-in; you don't need to send the message again. If the account isn't yours, the row tells you whom to ask. If you pinned a Google sign-in that's no longer usable, choose another subscription instead.

Cyber mode uses a separate sign-in for Anthropic's trusted cyber access (`sonnet`, `opus` and `mythos`; Haiku has no cyber mode) or OpenAI's Daybreak. Sign in on the server with `razor login claude --cyber` or `razor login chatgpt --cyber`. Your ordinary sign-in still serves turns with cyber mode off.

Only a directly enrolled device can start a cyber session or turn cyber mode on. Use the enrolled phone or Mac app, or enroll a terminal key with `razor devices add` and use `--key-file`. Choose `mythos` or `daybreak` (the best eligible GPT model), or use `/cyber on` in the enrolled terminal; `/cyber off` also works without an enrolled key, except after a provider refusal. Cyber mode is unavailable in channels, meetings, and on servers with configured people.

Helpers start with cyber mode off. A session you put in cyber mode can opt in for a helper with `cyber: true` or a cyber model. Other top-level sessions must ask you first, naming the exact model, project, and reason. A helper reports that need to its parent. The enrolled device's approval starts that helper; it keeps its approved model and cannot pass cyber mode to its own helpers. A paired server needs its own cyber sign-in. If a provider refuses a cyber turn, only your own input from a directly enrolled device can resume the session; this does not prevent a session you started in cyber mode from starting another helper.

When a provider refuses a turn with cyber mode off as a cyber request, in a session or a helper, Razor asks you once whether to re-run exactly that request on a cyber model: Sonnet, Opus or Mythos on the Claude cyber sign-in, a live Daybreak model other than the one that refused, or leave it refused. The recommended choice comes first: the refused model's own Claude tier (Fable goes to Opus, Haiku to Sonnet), or for other models Daybreak, else Opus; Mythos runs only when you pick it. Only an enrolled device's tap approves. The re-run is a one-shot session in the same folder that reports back to the refused session, which stays refused. A refused helper has usually closed by then, so the agent that gave it the work gets a note too: that the re-run began, then how it ended and where its report, folder and commit are. If that agent has closed as well, the note goes on to the one above it. A second refusal is final, and a restart never sends the re-run again.

With one lab signed in, cyber mode uses that lab; with neither, it refuses. GPT models must be eligible for Daybreak, and a different `[responses] base_url` disables Daybreak. Status shows which lab applied cyber mode to the last turn. OpenAI may apply Standard to a Daybreak request; Razor keeps the reply and shows a notice. Check Your eligibility at chatgpt.com/cyber and sign in again with your hardware security key if needed.

## Family names

Choose Fable, Opus, Sonnet, Haiku, Sol, Terra, Luna, Astra, Carbon, Hydrogen, Neon, Helium, DeepSeek, GLM, Savant or Arlen. The model
list offers these families first, followed by configured provider models.
Full ids with a version still work when typed and in settings, but the list does not offer them.
`gemini` still works and means `hydrogen`; existing Gemini sessions move to Hydrogen on their next turn.
To stay on Flash, type `gemini-3.8-flash` or set that exact id in your settings.
`/model Claude Fable`, `/model Fable` and `/model fable` all choose `fable`;
`GPT Sol` and `sol` choose `sol`, but `GPT 6.1 Sol` chooses `gpt-6.1-sol`.
`Sonnet 4.5` is an explicit request for `claude-sonnet-4-5`, not for today's
Sonnet. Names such as `<provider>/<id>` keep the provider's exact ID.

Razor reports a known retirement when you choose or start on that model. If
only the provider knows, you'll see the error when it rejects the request.
Choose one of the alternatives in `/model`, or change the model in settings;
Razor won't pick one for you. To keep running standard-speed Opus 4.8, choose
Standard. The `opus` family follows Opus 5.6, which offers no Fast. For Claude Fast,
choose `fable` or pin `claude-opus-5-5` explicitly.

A session keeps the family it was given, and its status shows the release that actually answered its last turn beside it when the provider reported one, after a restart too. Settings may name a model either way; a `[models]` row under a family name wins over one under the release the family stands for today, and the two rows are never combined.

## Claude

If Claude Code is already signed in on this machine, Razor is too: Razor runs Claude through the copy of Claude Code inside Anthropic's Agent SDK, and a server in the default home, `~/.razor`, takes Claude Code's own sign-in for your user account, under `~/.claude` (in the login keychain on macOS), as its first Claude slot. A server in another home, and each person on a shared server, keeps its own instead. The `Claude:` line of `razor doctor` says whether it found one.

To sign in, type `/login` in the terminal app and choose Claude, or go straight there with `/login claude`. Open the link, then paste the code from Claude's page into the panel and press Enter if the browser does not complete it automatically. Escape cancels. From a shell, run `razor login claude`; usage counts against your Claude plan's limits.

### Several Claude subscriptions

Razor holds up to eight Claude subscriptions for the server, and eight for each person on a shared server, and spreads sessions across them ([When a subscription reaches its limit](#when-a-subscription-reaches-its-limit)). Each sign-in adds one account in the first free slot; signing in an account already held keeps a single copy. `razor login claude --list` shows the slots, each with its number, the account's email and the account id; `razor logout claude <slot>` signs out that one slot and says so only once the slot is empty. A verified slot also takes its account id in place of the number. Slots 2 to 8 can be signed out by number even when Razor cannot verify them and lists them with the email it knows and why (signed out, turned off, could not be verified), except an unreadable slot (such as malformed metadata or a foreign link), which must be repaired before logout; an unverified Slot 1 cannot, so sign it out with `claude auth logout`, in that home's `claude` folder as `CLAUDE_CONFIG_DIR` for any home but the default. If the same account is also signed in on another slot, as when Slot 1 changes outside Razor, signing out one slot leaves the other, and Razor names it: `Slot 1 is signed out. The same account is still signed in on Slot 3; run razor logout claude 3 to sign it out too.` To renew an expired slot, sign in to its account again. Slot 1 of the default home is Claude Code's own sign-in, so signing it out signs Claude Code out too; Razor never deletes its folder or Claude Code's conversations.

Razor uses a slot only once it has verified the account: Claude Code must report a Claude plan sign-in whose email matches the account the slot records. A slot it cannot verify is listed and never used. The email is shown only on this server; it is never how Razor tells accounts apart, and paired servers never see it. Before each message reaches Claude, Razor checks that the account about to serve it is the one it chose; if Claude Code was signed in to another account meanwhile, as can happen to Slot 1 outside Razor, nothing is sent and the session takes another account, or stops with a sentence if it is pinned to that one.

When one of the server's Claude sign-ins will run out within three days, a notice in the terminal's status and the apps names its slot, with the date in UTC and `run razor login claude, or set ANTHROPIC_API_KEY with razor setup`; with several, it names the one ending first. The date is Claude's estimate, not a fact: the sign-in can end up to three days sooner, one revoked early still shows its date, and a date already past means it has probably ended. That slot's warning goes only once a later turn on it reports a date more than three days away, as it does after you sign in again, or once the slot is signed out. On a server several people share, only the server's own sign-in becomes a notice, since notices reach everyone; a person's sign-in that is running out is written to the server log. An API key reports no date.

When Claude refuses one of the stored sign-ins, as after it is revoked, the message goes on with another of your slots, unless you chose that one for the chat. Razor then passes over a sign-in that was revoked until you sign in to its account again, and one whose organization turned off subscription access until the server next reads its sign-ins, as when you open the list of them. Your only usable sign-in stays in use, so that it works again as soon as its subscription does, and so does one that a network turned away or that could not be renewed just then. A chat pinned to a refused sign-in names the refusal without moving to another slot. When no slot is left, the turn ends with Claude's own message; where that says the account's organization turned off subscription access, signing in again to the same account would not help. When no slot holds a sign-in, the turn ends with `Claude is not signed in; run razor login claude, or set ANTHROPIC_API_KEY with razor setup.`, and helper defaults pass over Claude until you sign in. They also pass over it when this machine cannot run Claude: its bridge, the bridge's npm packages or their bundled Claude Code CLI are missing, or Node is missing or older than 22.18.

Choose Anthropic Console in `/login` (or type `/login console`) to bill a Console account at API prices, or run `razor login console`. `razor setup` uses these same sign-ins and skips a working sign-in unless you ask for `--console`. On a device enrolled as a named person, the phone and Mac apps can sign in to your own Claude, ChatGPT or Google AI subscription on the server. See [People on one server](configuration.md#people-on-one-server).

A Claude family name uses your Claude subscriptions, or Anthropic Console's chosen billing when that is the sign-in. With no Claude sign-in at all, it uses `ANTHROPIC_API_KEY` from `keys.toml` ([Keys](#keys)) or the server's environment through the shipped `anthropic` provider. Once any slot holds a sign-in, a family name never uses Console or the key, even when every slot is unverified or at its limit, and neither while Razor has not read every slot, as when Claude Code cannot run. To choose that key explicitly, name `anthropic/opus` or another `anthropic/<id>` ([Providers](#providers)); setup's API key choice for Anthropic does this. Razor starts Claude Code with only the environment it needs, so a key, token or Claude folder set in the server's environment never decides which account pays.

Claude sessions use Claude Code's own file tools, with Razor's shell in place of Claude Code's, beside Razor's own tools ([Concepts](concepts.md#tools)). Claude's own web search and fetch are always there, within your subscription; Razor's `search`, `fetch` and `answer` join them when a provider key is set.

## GPT

Sign in with your ChatGPT account:

```sh
razor login
```

It prints a link and a code: open `https://auth.openai.com/codex/device`, sign in to ChatGPT if asked, enter the code, and Razor saves the sign-in in `~/.razor/auth.json` and refreshes it by itself. Choose ChatGPT in `/login`, or type `/login chatgpt` in the terminal app, to do the same. If the page says your session has ended, open the link again rather than pressing Log in; device-code sign-in must be on in ChatGPT's Settings → Security, or allowed by your workspace admin. This is the sign-in OpenAI's Codex uses, and usage counts against your ChatGPT plan. Signing in to a second ChatGPT account, or a second seat in the same workspace, adds it beside the first, in the first free one of `~/.razor/auth-2.json` to `auth-8.json`, instead of replacing it; signing in to one already there renews it, and deleting its file removes it.

Sol uses a 500,000-token window and hands over at 90%, at 450,000 tokens, in any session ([Concepts](concepts.md#when-the-context-fills)). A window or threshold you set replaces these defaults.

The names `sol`, `terra`, `luna` and `astra` track the latest models of those families. Sol selects GPT-6.2 and Astra selects GPT-6.3; a session retains the family name, and its status shows the ID actually served. If you chose only ChatGPT in setup and your settings named no model, setup set `model = "sol"`.

On the sign-in, GPT runs in code mode by default, as Codex runs these models: it sees an `exec` tool that runs JavaScript against Razor's tools, so it can batch independent reads in one call, and a `wait` tool for a run that is still going. `[profiles.codex] code_mode = false` gives it plain function tools instead.

### Persistent

Choose Persistent for work that is worth hours: the agent keeps going, checks its result and looks for what would improve it most, instead of stopping at the first good answer. It works on every model. In a chat of your own, type `/effort persistent` or press Right past the highest effort in the picker and press Enter. Then send your message. From a shell, `razor --model opus --effort persistent` opens the terminal with that choice ready.

By default it has 4 hours from the moment you send it, and no token limit. The agent is told to use that time fully, so choose the time you want spent on the job: a big one may need more than 4 hours, and a small one less. To change either limit, try `/effort persistent 8h 500k` or `/model astra persistent 8h 500k`. Give the duration first (whole seconds, or `90s`, `30m`, `4h`, `2d`), then an optional total token count (`500000`, `500k`, `2m`). From a shell, add `--persistent-time 4h`, `--persistent-tokens 500k` or both to the command above.

What happens then:

- The agent gets instructions to go on, with its deadline. It gets them again when it goes on in a fresh conversation and after a plan limit. On signed-in Astra in code mode Razor also sets that model's own persistent effort; every other model keeps the effort you chose.
- While it works it hears how much time is left: every ten minutes, or 24 times in all when that is less often.
- If it ends its turn early, Razor asks once what is unfinished and what would improve the result most, and it goes on. After two such checks in a row that led to nothing new, it is done. Something new is a changed file, a commit, or ten more minutes of work.
- While its own command or helper is still at work, or a question to you is open, it is left alone, and whatever comes of those wakes it as always. One exception: a command that goes on for half an hour (a tenth of the time, if that is shorter) with nothing else happening gets the same check, because a server it left running would never wake it.
- In the last tenth of its time it is not asked anything more.
- When the time or the tokens are used up, Razor stops it as your Stop would. A finished answer is kept, and nothing further is sent or run. Commands it left in the background go on.
- Waiting for a plan limit does not use up the time. It moves to another sign-in like any chat, and otherwise goes on by itself when the limit lifts, also where another chat would wait for your word. When the plan does not say when that is, it tries again every half hour.
- An error does not end it. Razor waits ten seconds and lets it carry on, and waits twice as long after each further error with no reply in between, up to half an hour. The time goes on meanwhile. A question to you, a helper at work or a command that goes on is left alone here too, and the agent carries on when that is over.
- A restart of Razor does not end it, begin it again or move its deadline.
- A search or an image that fails is a failed result to the agent, and it works on. When something did not say what it used, the count of tokens is left out, and a token limit counts only what was reported.

What you write meanwhile joins the work. Your answer to a question does too, with the time that is left. A second message with Persistent ends the first one and starts its own time. Press Escape to stop. A refusal by the lab ends it as well. So does a damaged file that lost the last moments of the chat, because your Stop may have been among them, and in cyber mode an answer that was lost on the way, because it may have been a refusal. The last Persistent line says how it ended.

You send it in a chat of your own, not to a helper or a thread of a resident. You can also ask an agent to start a helper or a new session with Persistent, for as long as you say; a helper is then done when it reports. It doesn't work with `--print`, a voice note or a video, for a helper either.

Cached context counts every time the model reads it, so even a short exchange can use up a token limit quickly. Razor counts all reported input and output tokens, not just new text. The last response can exceed the limit, so this isn't a spending cap. Where a service did not say what a request used, the count says so instead of guessing.

How well this works is not settled. The instructions are adapted from the ones OpenAI ships for Astra. In two tests of one hour each with Opus, one run per version, they did clearly better than Razor's earlier text on one job and about the same on the other, for more tokens. The check that sends an agent back never came up in those tests, so nothing shows yet that it improves a result.

### With an OpenAI API key

To bill API use instead of a plan, name the model on the shipped `openai` provider: `openai/gpt-6.2-sol`, or any GPT id after `openai/`. It uses `OPENAI_API_KEY`, saved in `keys.toml` ([Keys](#keys)) or exported, and gets the same default context limits and speeds as the same id on the sign-in. The family names `sol`, `terra`, `luna` and `astra` use the ChatGPT sign-in when configured, otherwise the key through this same provider. On a provider's Responses route GPT uses plain function tools, and turning code mode on there is refused.

A configured sign-in stays selected even when expired, limited or refused: Razor never moves from a subscription to a key by itself. Sign-in presence is checked at server startup, after Razor login and by doctor or model readiness checks; it is not a quota check. A sign-in changed outside Razor is seen after `razor restart`, `razor doctor` or a model readiness check. Helpers use the credentials of the server they run on. Each session's startup text lists the models set up here as that last presence check left them (a sign-in not yet checked counts as present, Claude's as absent), and an `agent` start, `start_top` or `tell` here naming a model whose key is unset or whose sign-in that check found absent is refused with the fix, for example `FIREWORKS_API_KEY is not set; save it with razor setup or in keys.toml.` If you remove a sign-in yourself, the next presence check can select the key, and an existing conversation then goes on from a [page](concepts.md#when-the-context-fills) on the changed route.

## Which models hear a voice note

The words of a voice note always go to the model. A model that hears gets your recording beside them. The sign-ins were tried with a real recording whose words the transcript lacked:

| Model | How it is reached | Hears |
| --- | --- | --- |
| Gemini: neon, carbon, helium, hydrogen | Google sign-in | Yes |
| GPT-6.3 Astra | ChatGPT sign-in | Yes |
| Every other GPT model | ChatGPT sign-in | No, OpenAI refuses audio for them |
| Opus, Sonnet, Haiku and Fable | Claude sign-in | No, Anthropic's API has no audio input |
| Any model | an API key | Gets the words alone. OpenAI and Google document audio for Astra and Gemini, but Razor has not been tried with it there |

On a server with named people, in a channel, in a helper and in cyber mode only the words go.

## When a subscription reaches its limit

[Persistent](#persistent) work follows the same rules, and the time it waits for a limit does not count.

A named person's sign-in cannot borrow the server's subscription. When a plan refuses a request, Razor tries what is left, in this order:

1. **Another sign-in of yours for the same model.** A turn that had done nothing yet starts over there. A turn in the middle of its work goes on there from its last finished step, so no command runs twice; Claude and ChatGPT subscriptions can do this, a Google one cannot. The conversation goes along; reasoning bound to the first account may not.
2. **The fallback model**, where a preset or an always-on agent has one. The session says that it moved and how to go back.
3. **A wait.** With a known reset the session waits, the terminal shows until when, and it goes on by itself. Without one it goes on when you write or press **Try again now** (`/retry` in the terminal).

Each sign-in is tried once in a turn. A session on a sign-in you chose, a session in cyber mode and a model on an API key never move. Two waits stay paused until you try again even when the reset is known: Claude cut in the middle of its work with nothing else to carry it on, and a sign-in you chose that is out for more than an hour.

What you write while a session waits for a reset is kept and goes then; a notice under it says so. A message that names another model, or a command such as `/handover`, tries at once, and so does choosing another subscription while a time is known. Stop ends the wait and the session rests.

**Which sign-in a session starts on.** Among the same person's sign-ins, one with at least 5% left in its windows comes before one nearly spent, then the one whose weekly window resets first, so quota that would expire is used first; one never read yet comes after those with a known reset, and a tie goes to the earlier. On Claude a model with its own weekly limit, such as Fable, goes by that limit, and a request for a general model prefers an account whose model-specific limits are already spent until its weekly reset, so another account's unused Fable capacity stays for Fable. On ChatGPT many sessions at once spread over your sign-ins, five at a time, because each sign-in may ask only so much in a minute: the first five go by this order, the next five to the next sign-in. A reading counts until its window resets, however old; a window past its reset counts as empty. The session then stays on that sign-in, across turns and restarts and even when nearly spent, because moving discards the provider's prompt cache. It moves when the sign-in refuses or is removed, and a fresh conversation keeps it too while it serves.

**To keep one session on one sign-in**, choose it with `/subscription` in the terminal app. The choice holds for that lab's models only: on another lab's model it waits, and the lab's model on an API key stops with a sentence. Choosing another one, or Auto to hand the choice back to Razor, applies from the session's next request; a Google model, whose work cannot be carried to another sign-in, finishes the turn it is in first, along with anything you write to it meanwhile.

**Too many requests at once.** ChatGPT also refuses requests for a moment (HTTP 429) when many chats on one sign-in ask within the same minute. That is no plan limit and ends no turn: every session of this server on that sign-in waits, for as long as the refusal names or else for 5 to 10 seconds at first and up to a minute later, and then they go on one by one. Another server with the same sign-in learns it from its own first refusal, and then waits in the same way. A notice in the chat says so once for each request, with ChatGPT's own answer. Stop ends the wait at once. When ChatGPT still refuses after an hour, asks for a wait past that hour, or says that the plan does not include the model's use, the turn ends and says why.

**Other failures.** When GPT or a chat provider fails, Razor retries the request on the same sign-in within 60 seconds of waits in all: a failed send, a server error, an HTTP 429 on an API key, or a reply that breaks off (up to five times). An HTTP 429 that says the key is out of quota, other HTTP refusals, and a permanent or policy error the provider reports inside its reply, stop at the first try. Stop cancels the wait. A sign-in that cannot run the model, or that the provider refuses, is passed over for another one in the same way as a plan limit.

An always-on agent's own sessions can also move to a configured fallback model after the account options run out ([Always-on agents](always-on-agents.md#hearing-from-it)).

## Every account's usage

The status pane shows the usage windows of the account the session on screen is using. `/usage` in the terminal app lists every subscription Razor is signed in to, on this server and each paired one: Claude, ChatGPT and Google, each Claude subscription by its slot number beside its email, each ChatGPT sign-in numbered beside its email when there are several, and on a shared server each person's own sign-ins beside the server's (a device enrolled as a person sees the server's and that person's). Each has its windows (5-hour, 7-day, and a model's own weekly limit where the plan has one) with the percent used and the reset time, and how long ago they were read. `GET /v1/usage` returns the same list ([Scripting](scripting.md#session-routes)).

Razor checks each Claude slot's sign-in when the server starts, for the server and each person, and again after `razor login claude` or `razor logout claude` and whenever a slot's account no longer matches, so every slot appears at once, with `no reading yet` until it answers. After restart, a Google sign-in may not appear until a readiness check, sign-in or turn confirms it. A credential file alone is not proof of a subscription. Opening `/usage`, or `/subscription` for one session's plans, asks each account for fresh numbers, idle ones too, without spending a model turn; good numbers are reused for five minutes, and Razor asks nothing while nobody is looking. An account that does not answer within ten seconds keeps its last reading, marked `stale` after 20 minutes, until its window resets (a restart drops one with no known reset); a slower answer shows the next time you look. Each window keeps its own observation time. A new 5-hour reading does not erase the last weekly reading or make it fresh again. If a paired server does not answer, Razor names it instead of showing old numbers.

## Keys

`~/.razor/keys.toml`, readable only by you, holds the API keys Razor uses, one line each, under the name of the variable a provider reads:

```toml
# ~/.razor/keys.toml
GATEWAY_API_KEY = "your-gateway-key"
OPENAI_API_KEY = "your-openai-key"
```

Setup's API key choice writes it for you, and an app's model picker saves one after a test request with it is answered. A key saved, changed or removed here applies at the next model request or live call, with no restart; a key you export where the server starts wins, and every name the file lists or listed when the server started, other than one that steers programs, stays out of agents' shells. The programs Razor runs for speech, transcription and notifications get the keys as they are when each starts ([Keys](configuration.md#keys)). A key in this file needs no edit to the background service.

## Providers

A provider is where a group of models is reached: the API it speaks, its address, and the variable holding its key. These ship with Razor:

| Provider | API | Address | Key |
| --- | --- | --- | --- |
| `anthropic` | Anthropic Messages | `https://api.anthropic.com` | `ANTHROPIC_API_KEY` |
| `openai` | OpenAI Responses | `https://api.openai.com/v1` | `OPENAI_API_KEY` |
| `google` | OpenAI-compatible chat | `https://generativelanguage.googleapis.com/v1beta/openai` | `GEMINI_API_KEY` |
| `fireworks` | OpenAI-compatible chat | `https://api.fireworks.ai/inference/v1` | `FIREWORKS_API_KEY` |
| `subq` | OpenAI-compatible chat | `https://api.subq.ai/v1` | `SUBQ_API_KEY` |
| `abliteration` | OpenAI-compatible chat | `https://api.abliteration.ai/v1` | `ABLITERATION_API_KEY` |

The shipped chat models run on these: `carbon` (`gemini-4-carbon`), `hydrogen` (`gemini-4-hydrogen`), `neon` (`gemini-4-neon`) and `helium` (`gemini-helium`) on `google`, `deepseek` (`deepseek-v4p1-flash-1214`) and `glm` (`glm-5.3-flash`) on `fireworks`, `savant` (`subq-savant-1.5`) on `subq`, and `arlen` (`arlen-1`) on `abliteration`.

Carbon, Hydrogen, Neon and Helium accept images and video. Razor uses high effort by default; Carbon accepts low, medium and high, and Hydrogen, Neon and Helium also accept xhigh. Fast requests Google's priority tier.

### Gemini Helium

Helium has a window of 1,048,576 tokens that input, thinking and output share ([Google's model page](https://aistudio.google.com/docs/models/gemini-helium)). On `GEMINI_API_KEY` Razor plans the whole window and hands over at 943,719 tokens; on the Google subscription it works within 500,000 tokens, as every Gemini model does there ([When the context fills](concepts.md#when-the-context-fills)). It takes low, medium, high and xhigh; max goes as xhigh, and Google's `minimal` level is not offered. `google/gemini-helium` always uses the key, even with the subscription signed in, at the same efforts.

On a key, [Google charges](https://aistudio.google.com/docs/pricing#gemini-helium) per million tokens $1.50 for input, $7.50 for output with thinking included and $0.075 for cached input on Standard, and $2.70, $13.50 and $0.135 on Priority, which Fast requests. [Implicit caching](https://aistudio.google.com/docs/caching) requires at least 4,096 input tokens. Google discounts cache hits, but a repeated prefix does not guarantee a hit. The free tier charges nothing, but Google may use its content to improve its products; paid-tier content it does not. Razor shows no per-turn cost. On the subscription Helium draws on the same 5-hour and 7-day Gemini limits as Carbon, Hydrogen and Neon.

### Give a provider model a name

If your provider is `local` and its model ID is `coder-v1`, add this to your settings:

```toml
[models."local/coder-v1"]
alias = "coder"
label = "Local Coder"
```

The picker shows **Local Coder**. Use `/model coder` in the terminal, `razor --model coder` from a shell, or `model = "coder"` in your settings. Agents can pass `coder` as the model when starting a helper. Either setting is optional; `local/coder-v1` still works. See [Models in Configuration](configuration.md#models) for the naming rules.

### DeepSeek on Fireworks

Choose `fireworks` in `razor setup` to save `FIREWORKS_API_KEY` and select `deepseek`. DeepSeek starts in Standard. Use `/fast ultrafast` for the Fireworks Ultra-fast preview on the next message, or `/fast off` to return to Standard. The same choices are in the `/fast` picker. An agent can start a DeepSeek helper with `speed: "ultrafast"` when you ask; if it leaves speed out, the helper starts in Standard. [Fireworks charges more for Ultra-fast](https://docs.fireworks.ai/serverless/pricing) and checks access when you send.

### GLM on Fireworks

GLM 5.3 Flash uses the same `FIREWORKS_API_KEY` as DeepSeek. After saving it in setup or `keys.toml`, choose `glm` in the picker. It runs in Standard only.

### SubQ Savant

Choose `subq` in `razor setup` to save `SUBQ_API_KEY` and pin `subq-savant-1.4`, which every Savant key runs (a default already on SubQ stays), or select `savant` for the newest, Savant 1.5, and to follow the family as Razor updates it. Savant 1.5 is in [early access](https://docs.subq.ai/using-the-api/models/), so if your key does not have it, Razor's error says to choose `subq-savant-1.4`, which joins every model list from then until the server restarts and still runs by its full name, in the same window. A preset or route can name it at any time. Razor sends effort from `low` to `max` as `reasoning_effort`; [SubQ runs `medium` as `high` and `xhigh` as `max`](https://docs.subq.ai/endpoints/chat-completions-api/#reasoning-effort). Savant defaults to SubQ's 4,000,000-token [context window](concepts.md#when-the-context-fills); lower it in [model settings](configuration.md#models) if you want earlier handovers. Savant's reasoning comes as a token only SubQ can read, so Razor shows no thought for it and sends it back unchanged. On a server where `savant` can run, its key set and its route allowed, a session on another model that can start helpers is told to start a Savant helper for bulk reading, in Razor's startup text or, when its startup list leaves that out, beside the record guide.

### Abliteration Arlen

Arlen 1 is Abliteration's model for security work, built on Moonshot's Kimi K3.1 Pro with its refusals removed. Save `ABLITERATION_API_KEY` in `keys.toml` or by choosing Arlen in an app's model list, then pick `arlen` for a session or helper. `razor setup` does not offer it, because setup also makes a model your default and Arlen is for the occasional hard security job. Razor sends effort from `low` to `max`; Abliteration runs `medium` as `high` and `xhigh` as `max`. It takes images, and Abliteration offers it only in its Global region, so use a key from a Global project. [It charges](https://docs.abliteration.ai/pricing) $3 per million tokens of input, $0.30 of cached input and $10 of output. Because it does not refuse, what it is asked to do is your responsibility.

The same key reaches Abliteration's other models as `abliteration/<id>`. DeepSeek Cyber, `abliteration/abliterated-model-large-flash-v2`, costs $1, $0.10 and $2, and in our own tests of finding and fixing flaws it did as well as Arlen.

### Gemini on a Google subscription

Choose Google in `/login`, type `/login google` in the app or terminal panel, or run `razor login google` from a shell. Open the link, sign in on Google's page, and paste its code into Razor. If Google's `agy` (1.5.28 or later) is not available on the server, Razor downloads and verifies its own copy. When an update needs a newer `agy`, a named payer with a saved file token needs no second sign-in: their first Gemini session installs it and says so. You can also install `agy` on the server's `PATH` and run `agy login` by hand for the server's account. `razor doctor` reports that account as `Google sign-in`.

Sign in again to add another Google sign-in, up to eight. Google 1 follows your usual Google sign-in. Google 2 is the extra sign-in you make in Razor. You pick which one to use next. Razor can't tell if you signed in to the same account twice. Sign-ins on one family plan share one limit. If Google 1 is signed out, signing in fills it first.

In a Gemini session, open `/subscription` to see each sign-in's usage and choose one for the next message. Google 1 is the default. A choice survives a restart but doesn't affect another session, a helper or a copy. A choice applies only to its own provider's models: switch the session to Claude or GPT and it runs there as usual, then the choice applies again when the session returns to Gemini. While a sign-in is chosen, a Gemini model on an API key stops with a sentence rather than spend the key. Switching starts a fresh conversation from a [page](concepts.md#when-the-context-fills). It never repeats a failed request. If the chosen sign-in goes away, choose again. Removing an extra sign-in deletes its local copy, not the sign-in at Google.

A plain Gemini name uses the named payer's Google AI subscription on a shared server. Razor uses its verified agy version for named accounts so their sign-ins stay separate. Otherwise Gemini uses the server's Google AI subscription when available, or `GEMINI_API_KEY` only for a new route when every sign-in is out (including a server with no `agy` and no extra sign-ins). If `agy` cannot confirm its sign-in (such as an older `agy` or a headless Linux keyring warning), a plain Gemini name never falls back to the key; choose `google/<id>`, such as `google/gemini-4-neon`, to use the key explicitly.

Razor starts one default `agy` agent per conversation at Google's standard rate and at Antigravity's full auto-approve, so it asks no permission questions. It uses Antigravity's own file, shell and search tools, with Razor's separate tools for work like mail, helpers and delivery; it finds MCP tools with `mcp_search` and calls them through `call_mcp_tool`. Each native step is recorded with its tool, one line of input and its outcome, and its thinking is recorded too; native steps do not go through Razor's tool guards. You can type any Gemini model ID your subscription offers, including IDs beyond Razor’s model shortcuts. If your plan does not offer the model you chose, Razor names the ones it does. Subscription sessions take images and video, have no fast tier, and show the plan's 5-hour and 7-day usage, read from `agy` after a turn and when you open the subscription picker. A person's video stays in a Gemini subscription session's context until its next fresh conversation; on the key route, Razor sends it only for its turn. A message you send while it works cuts the turn once its running Razor tool calls finish, and Gemini takes the message next in the same conversation. A limit or refusal from Google ends the turn with Google's own message. After a server restart the conversation goes on where Google still has it, else from a page, and the session keeps the payer it first used for a plain Gemini name. If the subscription sign-in has expired, Razor asks you to sign in again.

Any other provider is a `[providers.<name>]` table in your settings, and a session names its models `<provider>/<id>`, the id being what the provider calls the model:

```toml
# ~/.razor/config.toml
model = "gateway/my-model"

[providers.gateway]
format = "chat"
base_url = "https://gateway.example.com/v1"
key = "GATEWAY_API_KEY"
models = ["my-model", "my-other-model"]

[models."gateway/my-model"]
window = 200000
```

`format` is the API the provider speaks: `chat` (OpenAI-compatible chat, posting to `<base_url>/chat/completions`), `responses` (OpenAI's Responses API, `<base_url>/responses`) or `anthropic` (Anthropic's Messages API, which Razor runs through Claude Code with that conversation's address and key). Left out, it is `chat`. `key` names the variable holding the key, never the key itself; with none, Razor sends no key, as for a model on your own machine. `models` lists the ids `/model` offers; a session can name any other id too. A table with a shipped provider's name changes only the fields it sets, such as `[providers.google] base_url = "https://your-proxy.example.com/v1beta/openai"`.

You need not write the table yourself. Setup's API key choice, under another endpoint, asks for the API, address, model id, context window and key, and writes it; a client adds one with `POST /v1/providers` once the endpoint answers a test request, and its model runs at once. Either names the table after the address's first host label (`local` for an address such as `127.0.0.1`) and saves the key as `<NAME>_API_KEY` in `keys.toml`. Either refuses an address other than `http://` or `https://` with a host, or one with a user or password; a shipped provider's name; a name whose key variable another provider, a web or voice service or Razor already uses, or that `keys.toml` already holds; and an Anthropic Messages endpoint without a key. A chat or Responses endpoint's key is optional. Adding another model to an endpoint already set up adds it to the same table: leave the key empty, since the table keeps its own.

Set the model's context `window` in tokens under `[models."<provider>/<id>"]`. Razor uses its [family defaults](concepts.md#when-the-context-fills) for current family models on their shipped routes. For other ids it uses a known or reported size, up to 500,000 tokens, or your setting. If it has neither, Razor cannot tell when it is full, so it is never asked for its page on size, and `razor doctor` says so. A model on a chat provider gets plain file and shell tools (`read`, `write`, `edit` and `bash`, with `wait`, `send` and `kill` for running jobs) beside Razor's own; the shipped DeepSeek, GLM and Savant profiles use only the shell for file work. Chat models have no web tools of their own. [Configuration](configuration.md#models) lists a model row's other fields.

## Checking what works

```sh
razor doctor
```

Its `Model:` line names your default model's route: Claude Code's sign-in or Razor's ChatGPT sign-in, or for a provider the provider, its address, the model id, where its key came from (the environment or `keys.toml`, never the key itself) and its context window. On a provider it then sends the model one short test request and says whether it was answered, or what failed (the key, the address, the API) and what to check. The last line is `Razor can run on <model>.` when it can. Before that, three lines list the models: `Ready here`, the ones that run now; `Needs setup`, the rest, grouped by what each lacks with the command or setting that adds it; and `Your own`, each model on a provider of your own with its API and address. These lines check that a sign-in or key is present, the same check the model pickers make, not that it works. Doctor also says whether the web and voice keys are present. It does not check whether a plan has usage left.
