# More machines

Pairing connects the Razor servers on two machines, each knowing the other's key, so that the terminal app on either shows the sessions, questions and deliveries of both, and an agent on one can start a helper on the other or send it mail. Each server keeps its own sessions and records; pairing lets them reach each other, or, [paired one way](#pair-one-way), lets one reach the other.

Paired servers reach each other by key, over connections encrypted end to end between the two servers. They connect directly when the networks between them allow it and through a relay, which forwards packets it cannot read, when they do not. No VPN, address or open port is needed. Without a setting Razor uses the public relays run by iroh's developers; [Running your own relay](relay.md) says how to use yours.

## 1. Pair two servers

On one machine, name the other and show a code:

```sh
razor devices add laptop
```

Before showing the code, it waits up to five seconds for a relay connection or a relay error. If this server is not connected, it warns that a device elsewhere may not reach it; the code still works for a device that can connect directly. It prints the code as a QR code and as one line of text, and waits up to ten minutes. On the other machine, name the first and paste the line when asked:

```sh
razor devices join desk
```

The first command then says `laptop joined` and both servers list each other. The code works once; anyone who has it before it is used or expires can pair, so show it only where you would show a password. Ctrl-C withdraws it, and a second `razor devices add` replaces it.

A name is 1 to 32 lowercase letters, digits and hyphens. `razor devices` lists every paired server and enrolled program by name, and `razor devices remove <name>` removes one: it stops working at once. A machine has one name here: to pair one that is paired already under the name of a lost one, remove its own pairing first.

Setup names this server from the system hostname and prints the name and where to change it: `name` under `[server]` in `~/.razor/config.toml`. The display label follows it unless you set a separate `label`.

To use only relays you name, list them on each server:

```toml
[network]
relays = ["https://relay.example.net"]
```

Set it before pairing: a code carries the relays of the server that made it, and pairing refuses a server whose relays are outside the list. A relay you run yourself can admit only your people, each by a password in the address ([Running your own relay](relay.md)). `razor doctor` reports the relay connection and, for each paired server, whether it is reached directly or through a relay.

### Pair one way

Use a one-way pair when your laptop needs to reach a build machine, but the build machine should not be able to call back. **Neither server may have people configured.** On a server with `[people]`, enroll a person's app instead. A one-way pair still grants a server key, not a person's enrollment.

On the build machine, run `razor devices add laptop`. On your laptop, run this command and paste the code:

```sh
razor devices join build --one-way
```

`razor devices` shows the direction on each machine. Your laptop can use the build server's sessions, receive its status, questions and deliveries, start helpers there, send mail and search its conversations. The build server's key is refused on your laptop, including after a restart. The build server does not list the laptop or call it for mail, broadcasts, search, nightly memory or shared settings.

A helper on the build server cannot send mail to its parent on your laptop. It puts its report or question in its finish report; the laptop reads the report and the parent can continue the helper. Recovery runs when the helper's row stops showing work and on status heartbeats while connected, not on a guaranteed delivery deadline. If a helper finishes before reading instructions its parent already sent, its report says it is continuing and those instructions start its next task, even across restart. Otherwise continue a finished helper from its parent, not by typing on the build server: the build server cannot ask the laptop for a new task.

The pair keeps its direction. To change it, first finish or stop and settle its helpers. Run `razor devices remove <name>` on both machines, using each machine's name for the other, then pair again. To restore a two-way pair, omit `--one-way` on the new join. Both servers must support one-way pairing. Before downgrading either server, remove the pair: a version that does not understand the direction can accept a key you intended to refuse. See [Security](security.md#what-the-server-exposes) for what each side can do.

### Pair a worker with a vault

Use a vault to keep API keys off the machines that run your agents. Start with a fresh Razor home under a separate OS user that no worker can become, or use a separate machine. Do not reuse an agent's home. Set [`vault = true` and its upstreams](configuration.md#a-vault) there and put the keys only in that home's `keys.toml`. Use trusted destinations that neither return keys nor issue new ones.

On the vault, run `razor devices add build --vault`. On the worker, run `razor devices join vault --vault` and paste the code. Both ends must use `--vault`. If either end sets [`network.relays`](configuration.md), give the other the same relays first, or the join is refused. A worker has one vault. Neither side gets access to the other's sessions. A person's phone pairs directly with the vault in the usual way, including on a vault with named people.

Name an upstream after its provider. For example, an `openai` upstream at `https://api.openai.com` serves the worker's `openai/<model>` requests. The worker keeps the provider's path, including `/v1`. An offered upstream wins over a local provider or web search key. The provider's key brings its shipped models with it; a nickname or a model of your own still goes in the worker's `[models]`. Run `razor doctor` with the worker running: it says whether the vault is connected, what it offers, or why nothing goes through it, and finds local keys to remove. On the vault, doctor names each upstream, whether its key is in `keys.toml`, the workers it serves and those that are paired. Claude, ChatGPT and Google subscription sign-ins stay local.

To use speech without copying a key to the worker, add the [ElevenLabs upstream](configuration.md#a-vault) on the vault and name the worker in `workers`. Leave the worker’s bundled speech program enabled. List voices or read a reply aloud on the worker. Even when another server owns voice settings, voice listing can use this vault. A denied or disconnected vault stops speech, including after restart; only removing the local pair or a live vault reporting no such upstream permits local keys again. `provider_only` still turns off speech. This is not transcription: the private pack’s `transcribe` program still needs a local key.

The enrollment limit of 64 is shared with devices and other pairs. It is not a stream count. The [stream limits](configuration.md#a-vault) were tried with four workers on one machine, holding eight streams each; nothing larger was.

An agent's shell, MCP programs and hooks get `RAZOR_VAULT_URL` and `RAZOR_VAULT_TOKEN`. Use the address followed by `/<upstream>/<path>`, with the token in `Authorization: Bearer <token>` or `x-api-key: <token>`. The address and token change when the worker restarts. Anyone running commands on the worker can use its upstreams, subject to their limits.

A program on the worker that Razor does not start, such as a daemon, reads the same address with this machine's local key, in the style of [the local API](scripting.md#the-local-api):

```sh
curl -sS --unix-socket ~/.razor/server.sock -H "Authorization: Bearer $(cat ~/.razor/device.key)" http://localhost/v1/vault
```

While the worker's link to the vault is up the answer is `{"url": "http://127.0.0.1:<port>", "token": "<token>", "upstreams": ["<name>", ...]}`; keep it in memory only. Any other key, from a paired device, a person's device, a paired server or a program, gets 403. If the socket does not answer, Razor is not running: try again later. On 503 the worker is connecting to the vault or the vault refused its key: try again with backoff. On 404 this server has no vault pair: stop. At the address itself, 502 means the vault or the upstream did not answer: keep the address. A refused connection or 401 means the address was retired by a restart or a new pair: read it again.

To cut off a worker, run `razor devices remove build` on the vault. This ends open streams too. Remove the old entry on the worker before pairing again.

### Keep a copy of each other's chats

Razor 2.0 can keep a copy of a paired server's chats on this one, and let that one keep a copy of these, for the times one of the two is asleep: search and `razor query` then still find what was said there, and say how old the copy is. You can read the lines around a find; to open the chat, answer in it or fetch a big file, the machine has to be awake. On both machines run `razor devices set <name> copies=on`, each with its own name for the other; nothing is copied before both have. The pair has to be a full one, so a server that several people use has no copies.

Private chats, erased ones, and anything you withdrew are never copied, and what you make private or erase later is removed from the copy the next time the two servers reach each other; until then the private chat says that its removal is pending there. A copy takes about as much disk as the chats do on their own machine, and does not begin when there is no room; `razor doctor` shows the size, the age, and what is in the way. The other server also remembers what you made private or erased here, and says so if this one was put back from a backup; Razor then does it again. That means a server you copy with can hide and erase chats here, so turn copies on only with one you trust with that. `copies=off`, or `razor devices remove`, deletes both copies, and says so if the other server could not be asked.

### Put a server back when its disk is gone

If one of two servers that keep copies of each other loses its disk, run `razor restore <name>` on the other one, with its name for the server that is gone. It shows a pairing code. Install Razor on the new machine, run `razor devices join <name>` there and paste the code; the rest goes by itself and can take a while for a long history. Use a server nobody has used yet: nothing is put back over chats that are there.

Razor first asks your other servers what they know of the lost one, so that nothing you made private or erased is open again. If one of them has a newer copy or cannot say, it stops and names it. Wake that server, or let it speak with `razor devices set <its name for this one> copies=on` there, and run the command again; `--older` goes on without it, which is also the way past a server that is paired [one way](#pair-one-way) and may not be asked from here. If you did that, run `razor restore <name>` on that server too once it is awake: it puts nothing back twice and only tells the new machine what it knows.

Every chat comes back under the same name and rests, and those that were at work go on when you write in them. The status says how far the copy goes. These are in no copy: private chats, messages you took back, refused turns, sign-ins, settings, channels, pictures and long outputs. Sign in again, and pair your phone and any other server with the new machine again. If the disk is not gone after all, `razor devices remove <name>` on the server you ran this on gives the attempt up and deletes the copy.

### Servers and apps paired by an earlier version

Earlier versions reached paired servers and the apps at an address on a private network, with a shared key on every request. Those pairs reach nothing now. Pair each one again once by code, under the name `razor devices` already lists for it: the entry is upgraded where it is, so a phone keeps its notification settings and the sessions it follows, and the old key and address are dropped. This version refuses settings that still hold `address` under `[server]`, or `address` or `key` under `[remote]`, and the server will not start; remove them, keeping `[remote] server` (pair the intended server first if it has no name), then run `razor doctor`.

## 2. The phone and Mac apps

Razor is on TestFlight by invitation for iPhone and iPad, and for internal testers on Mac. If you are updating, move the server to 2.0 first, then update the app. The app connects by key, encrypted end to end, with no VPN. On each computer the app should reach, name the device and show a code:

```sh
razor devices add phone
```

In the app, open Settings and choose Pair a Machine, then scan the QR code or paste the line. Pair the Mac app as `mac-app`. If `razor devices` already lists the phone or the Mac app from an earlier version, use that name, so it keeps its notification settings.

On a server shared by configured people, associate each app with its person while making the code:

```sh
razor devices add sam-phone --person sam
```

The offer keeps that association; the joining app cannot change it. Pair the app directly with the shared server. Existing unnamed devices remain unnamed until paired again with a person. On a named device, use `/login claude`, `/login chatgpt` or `/login google` to sign in to that person's subscription. On a shared server, people and agents also work together in [channels](design/channels.md); apps from before channels cannot open them, so update the app first.

A server with people has no full or one-way pair with another server, so nobody on a shared server reaches a person's own server through it. Besides a vault pair, a mail-only pair is an exception: `razor devices add <name> --mail-only [--person <id>]` on one server and `razor devices join <name> --mail-only [--person <id>]` on the other pair them for text mail between their `[mail] resident`s and nothing else. On each side, `[mail] resident = "<resident>"` in `~/.razor/config.toml` names the resident that takes the other server's notes and questions; agents send with `message` to `@<name>`. An answer cannot be sent back over such a pair yet: the resident can only send a note, which reaches the other server's `[mail] resident`, not the agent that asked. Mark a resident that talks to people outside the server with `external = true`, and its mail and its helpers' mail carry a client-facing warning. Every mail-only message, and each refusal at most once a minute, is kept in the server's record (`GET /v1/server/entries`). While `[people]` is set, a full or one-way pair with another server is refused on either side, whichever made the code; mail-only and vault pairs, apps and programs still pair. While a full or one-way pair exists, `[people]` is not loaded: a server holding both refuses to start, and a reload that adds people keeps the last good settings and shows the refusal as it does for any bad setting. Each refusal names the two ways out: remove the pair with `razor devices remove <name>`, or remove `[people]`. A full or one-way pair is also refused while the settings do not read, because the server cannot then tell whether it has people.

A device enrolled for a person works only while that person is in `[people]`. Remove someone, or remove `[people]` altogether, and their devices and `--key-file` keys are refused from their next request and their open streams and calls end; put them back and the same devices work again. To use such a device without that person, enroll it again: `razor devices` lists the enrollments, and `razor devices remove <name>` removes one.

To use an enrolled key from a terminal on the server's machine, enroll a program key with `razor devices add sam-terminal --key <key> --person sam`, then open `razor --key-file <path>` or `razor --print --key-file <path> "message"`. The file contains the bearer key as UTF-8 text; a relative path counts from the terminal's working directory. A bad file or rejected key fails without falling back to the local administration key. Without the option the terminal uses that local key as before. Each named person has their own saved session draft; sending clears only the sender's draft.

## What pairing gives you

| What | How it works |
| --- | --- |
| One list | Each machine's terminal app lists the other's sessions, questions and inbox beside its own, and opens, steers and stops them as if they were local. |
| Helpers on another machine | One that names no server starts [where there is room](#where-a-helper-starts). To choose, use `agent start` with the paired `server`. Omit `task` and describe the work in `brief`. Omit `cwd` to use the other server's home, use `~/…` for a folder under that home, or name an absolute path there. An explicit relative path is relative to the parent's folder, not the other server's home. With no model named, the parent picks from its own list; name a model if the other server cannot run that choice. |
| Servers on different versions | A Razor from before 2.0 and Razor 2.0 stay paired, and everything in this table works between them but helpers: starting, telling, stopping or settling one is refused with the server to update. A helper that was at work when one of the two was updated goes on, and reports once. |
| Mail across machines | Any agent can mail any other on a paired server, by name or session id. |
| Closing sessions across machines | A top-level agent can close a top-level session on a paired server with `agent` `close`. The other server checks it as its own and records the caller as that server's session; the caller's name and `asked` are the pairing's word, as the person's quit there already is. |
| One nightly pass | For a project whose memory is shared, one of your paired servers runs the night's pass and reads your sessions from all of them ([Memory](memory.md#several-machines)). |
| Shared settings | One server can keep the saved arrangements of the agents list (`/views`) and the voice settings for all of them: set `[server] shared` on the others to its id, the contents of `server.id` in its Razor home. |

A server that stops answering keeps its last rows in the list, marked with how long since it was heard from. A cached paired connection that must be re-established has five seconds to connect; a dead path fails without sending the request. A request that may have reached the other server is never replayed automatically. A Mac's server says it is going to sleep a second before the Mac sleeps, so the servers paired with it mark it at once instead of when their reads time out, and they list it answering again when it wakes. A paired server can read and steer sessions and start agents under this server's sign-ins, but it cannot manage devices or edit machine settings. Pair only machines you trust as you trust this one, or [pair one way](#pair-one-way) with a server you trust less. In a one-way pair every row of the table holds for the server that joined and none for the other. A paired server never carries a person. Each pairing is direct: a server shows the servers it has paired, not their pairs. Pairing B with C lets any agent on B, including one started from A, start work on C under C's sign-ins.

Stopping a helper on a machine that is off, or asking to land or drop its work, stays asked. The list says `stop asked`, `merge asked` or `discard asked`, also after a restart here, and it happens within seconds of that machine's return. Only then does it say that it is done. If the machine never comes back, unpairing it ends what was asked. Settling a helper settles its own helpers first: when one of those is on a machine that is off, the settlement is refused after two minutes and names it, and the merge can be asked for again once that machine is back.

### Where a helper starts

When this machine is busy, a helper that gets a checkout of its own and names no server starts on the paired machine with the most room that has the same repository, at its parent's newest commit, pushed or not. Its commits come back to a branch in the parent's repository with its report, and settling it merges them there, so its parent works with it as with one beside it. It stays here when no other machine has clearly more room, when one does not answer, when its brief names a file that only this machine has, and when it was given a task, a video or a copy of a chat. `server: "here"` keeps one here. It may go to a machine of the same kind. From a Mac it may also go to Linux when under one file in twenty of the repository is Swift, and from Linux to a Mac when any is; a brief that speaks only of its own kind of machine (a Mac, the Simulator, an iPhone; or Linux, systemd) keeps it on that kind. Set `[children] one_way` to a list of repositories and a machine [paired one way](#pair-one-way), which may not call this one, is offered only the helpers of those, so it sees no other work. It gets no commits either: a helper starts there only when that machine already has every commit it needs. Without a list it is offered every repository's, but any Swift at all keeps one on a Mac. A machine somebody is using counts as fuller than it is, so it is used last. Work that Linux can do as well goes to a Linux machine with room before a Mac with a little more, for only a Mac can build and try the apps. On a Mac you sit at, `[sessions] background = true` sends every helper that may go elsewhere away, also when this Mac has room. `[children] place = false` turns this off, or with `background` on, only what other machines would send here ([Configuration](configuration.md)).

Use `/broadcast your message` in the terminal to leave a quiet notice for open sessions here and on directly paired servers. An agent can use `message announce` for the same audience or name up to 16 sessions. A notice joins the next step or input without opening a turn, and does not travel through a third server.

## See which machine has room

```sh
razor room
```

It prints this machine and every paired one: the load per core and how much of the processor is idle, free memory, GPU and disk, and each large process an agent started there, with its chat, program, size and how long it has run. Then it names each chat whose programs keep the processor busy, and how many cores they take. A large process that came in over ssh without a terminal shows by its size alone, because it may be an agent's or a person's. On a Mac the size includes what the process holds for the GPU, which `ps` leaves out. Another server's figures are at most half a minute old; one that does not answer shows its last, with their age.

On Linux, when the system caps a Razor service's memory, the memory figures reflect the limits Razor can see, not just the host's memory. The free figure is an estimate, including file cache Linux can usually reclaim. Other processes shown can be outside that service.

A [private chat](concepts.md#private-sessions) shows as `a private chat` with the size, and nothing else. On a server that several people share, only the load shows, on that server too.

Agents can run it as well, and are told by themselves only when it matters: that the machine they work on is short of memory, disk or processor, that a process of theirs holds a tenth of its memory, or that another chat is using its GPU. Each is one line, once. Razor queues and slows nothing because of it.

**On a Mac you sit at, agents' work can give way to yours.** `razor config set sessions.background true` runs their commands in macOS's background class, behind your apps and Razor itself, ends one that takes a tenth of the memory, and starts their helpers on your other machines ([what it costs](configuration.md)).

**On a Mac, Razor also ends a runaway process.** When an agent's process is about to use up the memory, which freezes the whole Mac, the server ends that one and tells its chat what happened. It never touches an app or what runs in one, anything you run in a terminal of your own, or a command that came in over ssh. Turn it off with `razor config set sessions.memory_guard false` ([how it decides](design/runaway.md#the-mac)).

## Start sessions on a paired server

Pair the two servers by code, then name the pair in the terminal machine's `~/.razor/config.toml`:

```toml
[remote]
server = "desk"
# folder = "/home/me/project"  # Optional path on desk.
```

Plain `razor`, `--continue`, `--resume` and `--print` use the local server's forwarding
routes to reach `desk`. New sessions and `--continue` use `folder` when set, otherwise
the path of the directory where you launched Razor; that path must exist on the
paired server. An unqualified `--resume` id addresses `desk`; an id already written
as `<id>@<server>` keeps its server. The new-agent chooser can select another folder
or server.
Configure `play` and `capture` on the terminal machine so its speakers and microphone
are used; the session's owner supplies speech and transcription.

## More than one Razor on one machine

Each Razor home runs its own server, with its own settings, keys, ChatGPT sign-in and sessions. Only the default Razor home (`~/.razor`) can reuse your Claude Code sign-in; [sign in to Claude](models.md#claude) separately in any other home.

To open a second Razor home, point `RAZOR_HOME` at another folder:

```sh
RAZOR_HOME=~/.razor-second razor
```

Each home has its own network key, so other machines pair with each one separately. `razor install` registers each home's background service under its own name, the home's folder without its leading dot (`razor` for `~/.razor`, `razor-second` for `~/.razor-second`), so each home can run as a service; it never replaces a service of the same name that runs another home.
