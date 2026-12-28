# Quickstart

This takes you from nothing installed to a helper's work merged into one of your repositories. You need git, curl, and a Claude or ChatGPT plan (or an API key), on Linux or a Mac with Apple silicon. On Windows, do [the WSL steps](windows.md) first.

## Choose a Linux server

If you're renting a server, start with **4 GB of RAM** for ordinary coding with one build at a time. Choose **8 GB or more** for parallel builds and tests. Allow more for large compilers, browser work, or many active Claude sessions. Use **2 GB** for light work, and run heavy helper work on a larger [paired machine](machines.md).

In 2 GB Linux tests with a stand-in model and no swap, every message Razor had confirmed receiving was still there after the server recovered. Linux can kill running jobs when memory runs out. A burst of heavy work can also leave you unable to send messages or stop jobs for a minute or more. If a send fails or times out, check the chat before sending it again.

## 1. Install

```sh
curl -fsSL https://github.com/treygoff24/razor/releases/latest/download/install.sh | sh
```

This checks the download, installs it under your home folder without sudo, and starts setup. Where there is no terminal to ask you in, it prints the setup command instead. If it ends by printing a command that puts `razor` on your `PATH`, run that, and add it to your shell's profile.

A bare Debian or Ubuntu needs a few packages before that: `apt-get update && apt-get install curl ca-certificates git`, as an administrator.

## 2. Set up

Setup asks three questions:

1. **Claude, ChatGPT, both, or an API key.** Enter means Claude. For a key, it also asks whose it is, and whether Razor should [contact nothing but that provider](security.md#contacting-only-your-model-provider), which is for work machines.
2. **Whether to run Razor in the background when you log in.** Say yes on a machine that stays on, or if you want agents that wake on a schedule. Otherwise the server starts when you first open Razor, and you can run `razor install` later.
3. **Whether to open Razor now.** Say no for the moment; you'll open it in a project in the next step.

Between those, it signs you in. For Claude, a browser opens, or you open the link it prints and paste the code back. For ChatGPT, you open a link and type in a code.

Then it downloads a browser for your agents to use (unless you asked for nothing but your provider) and prints a long list of checks. The last line is the one that matters. It names your default model, `opus` for Claude or `sol` if you chose ChatGPT alone:

```text
Razor can run on opus.
```

- If it says that, you're done, however many lines above it say `missing`. The web-search and voice keys are optional, and so is every model you didn't sign in to.
- If it says Razor cannot run, do what the `Model:` line above it says, then run `razor setup` again.
- If it asks whether agents can see the screen and control your Mac, no is a fine answer. `razor doctor` asks again whenever you run it.

## 3. Send your first message

Open Razor inside a git repository, so that helpers have branches to work on:

```sh
cd ~/code/your-project
razor
```

Type a message and press Enter:

```text
What does this repository do, and what would you change first? Keep it short.
```

Escape stops the agent. `/help` lists the commands and `/keys` the keys.

The agent can run commands and edit files as you, and it doesn't ask first. If you want to talk something through before it touches anything, say so in the message.

## 4. Ask for a helper

A helper is another agent that yours starts for one task, with a conversation and a branch of its own. Ask in plain words:

```text
Start a helper to add a short usage section to the README. When it reports, review its branch and merge it.
```

A card appears in the conversation with the helper's name and what it's doing. Click it, or press Ctrl-N and then Enter, to go in and watch. Anything you type there goes to the helper. Escape brings you back.

The helper started from your last commit, so it can't see changes you haven't committed yet, and nothing it does touches the files you have open.

## 5. Check what it merged

When the helper reports, your agent reads the branch and merges it into the one you have checked out, or discards it. If the merge conflicts, Razor undoes it and tells the agent why. Look for yourself:

```sh
git log --oneline -3
```

That's all of it, really. Next time, ask for three helpers at once.

## 6. Leave, and come back

Press Ctrl-C twice to quit the terminal app. The agents carry on in the background for as long as the machine is awake. To reopen the newest conversation in a folder:

```sh
razor --continue
```

F2 opens a list of all your agents beside the conversation, and F3 shows them on the whole screen. [Moving between agents](configuration.md#moving-between-agents) has the other keys.

For one question with no app at all:

```sh
razor --print "List the TODO comments in this repository."
```

## Where next

- [Pair another machine](machines.md), and helpers can work there too.
- [Set up an agent that wakes on a schedule](always-on-agents.md).
- `razor keys` saves optional web-search and voice keys. Without them, Claude and GPT still search the web with their own tools.
- [Concepts](concepts.md) explains how conversations, helpers and memory work, and [Configuration](configuration.md) lists every setting.

## Update Razor

Moving from 0.18.1 or earlier? Read [what to do before moving to 2.0](../CHANGELOG.md#to-update). Leave your old server running while you download and check the update; `razor restart` moves the history.

Razor downloads a new release in the background and says so in the terminal app. Run `razor restart` when you want to move to it. To update right away, run `razor update` and then `razor restart`. If a release needs something from you first, Razor waits and tells you what. [Troubleshooting](troubleshooting.md) covers updates that don't go through, and `razor config set release_updates false` turns off the background check.
