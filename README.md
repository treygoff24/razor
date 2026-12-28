# Razor

Razor runs a crew of coding agents on the Claude or ChatGPT plan you already pay for. You talk to one of them. It can start helpers, each on a git branch of its own, then read what they bring back and merge it or throw it away. They all live in a small server in the background, so you can close the terminal and go to lunch, and they'll keep at it.

![Razor's terminal app: on the left, every agent with its helpers under it; on the right, a conversation in which one agent has just started a tree of nine](docs/razor.png)

*Me, asking my agents to look busy for a screenshot.*

Before you install it: agents run commands as you, in no sandbox, and Razor doesn't stop to ask. That's how several of them can work while you're at lunch, and it's also a good reason to start on a machine you wouldn't mind a new colleague using.

Renting a Linux server? [Choose how much memory you need](docs/quickstart.md#choose-a-linux-server).

```sh
curl -fsSL https://github.com/treygoff24/razor/releases/latest/download/install.sh | sh
```

That's for Linux (x86_64 or arm64) and Macs with Apple silicon; on Windows, [run it in WSL 2](docs/windows.md). You need git, and a Claude or ChatGPT plan or [an API key](docs/models.md#providers). It installs without sudo: the program goes in `~/.local/share/razor` and your conversations in `~/.razor`. [Removing it](docs/uninstall.md) is a few commands.

Already using Razor? Read [what to do before moving to 2.0](CHANGELOG.md#to-update).

## An example

Say you want to know what's wrong with a project before you change anything. Open Razor there and ask:

```sh
cd ~/code/your-project
razor
```

```text
Start three helpers: one to find our slowest tests, one to find code nothing calls,
and one to check the README against what the code does. Nobody edits anything yet.
When all three have reported, tell me what you'd fix first.
```

Three cards appear in the conversation, each with a name and what that helper is doing right now. Click one to watch it work, or to tell it that it's looking in the wrong place. Press Ctrl-C twice and the terminal is yours again. `razor --continue` reopens the conversation, with whatever came in while you were gone.

When you do want edits, each helper works in a separate checkout and commits to its own branch, so nobody edits a file while somebody else is in it. They can still disagree, and then the merge conflicts: Razor undoes it and your agent has to sort it out. The [quickstart](docs/quickstart.md) takes you from the install to a merged branch.

## Why use it

- Claude and GPT work in the same crew. A Claude agent can hand its branch to a GPT reviewer, and [Gemini, DeepSeek, GLM or a model on your own machine](docs/models.md) can join too.
- A conversation doesn't end when the model's context fills up. The agent writes itself a page on the work in hand and carries on from it.
- Everything said and done stays in a database on your disk. An agent can look up what its page left out, and so can you, in SQL, with [`razor query`](docs/scripting.md#asking-the-ledger).
- Your machines share the crew. [Pair two with a code](docs/machines.md), no VPN needed, and an agent on your laptop can start a helper on the big Linux machine and get its branch back.
- Some agents don't wait to be asked. Give one a folder and [a schedule, or something to watch](docs/always-on-agents.md), and it wakes up by itself.
- It remembers what you decide. [Memory](docs/memory.md) keeps your decisions in your own words, and each new conversation in that project starts with them.
- `razor --print "question"` answers in a script, and [the HTTP API](docs/scripting.md) the terminal app uses is open to your own programs.

## Why not to use it

**You run one agent at a time.** Claude Code and Codex are excellent, and the people who make them also make the models. Razor runs Claude through Anthropic's Agent SDK, which is Claude Code underneath, and borrows a good deal from Codex. What it adds is the crew.

**You want to approve each command.** There's no such mode. You can name [commands it must ask you about first](docs/configuration.md#every-setting), but that catches accidents; it isn't a wall. [Security](docs/security.md) says what is protected and what isn't.

**You want to read the source first.** You can't at the moment. The GitHub repository has the downloads, the documentation and the issues, and the source is private. The downloads are under the MIT or Apache 2.0 license, and I know that isn't the same thing.

**You want something settled.** The first commit was in October 2026, and 2.0 is already a rewrite. A new release may ask you to change a setting; when it does, the automatic update waits and tells you what to do.

A few smaller things to expect:

- A sleeping laptop puts the whole crew to sleep. Long work belongs on a machine that stays on.
- Five agents use up a plan about five times as fast as one does.
- Razor's server is small, but every Claude conversation at work runs a Claude Code process of about 140 MB, and Razor keeps a few resting ones open so that they answer quickly.
- Razor is on TestFlight by invitation for iPhone and iPad, and for internal testers on Mac. [Pair it with your server](docs/machines.md#2-the-phone-and-mac-apps).

## How it's made

I decide what Razor does and how it should feel, and agents running in Razor write it. [SPEC.md](SPEC.md) is what I asked for, and [RULES.md](RULES.md) is how I keep them from building a cathedral.

The server and the terminal app are Rust. There are few unit tests. Instead, about 200 scripts run the real program the way a person or another program would, and only the outside services, such as the models, are stand-ins. Each release is measured against [five limits](docs/design/perf.md), such as 15 ms from launch to the terminal app's first frame and 26 MiB for the server at rest.

## If you get stuck

Run `razor doctor`. It says what's missing and gives you the command that fixes it, and [Troubleshooting](docs/troubleshooting.md) covers the rest. If it's Razor's fault, [tell me](https://github.com/treygoff24/razor/issues).

All the guides are in [the docs](docs/README.md), and a copy comes with every install, so your agents can read them too. Ask one how something works; it's often quicker than looking.

The downloads are licensed under [MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE), whichever you prefer. Some of Razor's code and prompts come from OpenAI's Codex under Apache 2.0; [NOTICE](NOTICE) lists them.
