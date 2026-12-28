# Razor's documentation

These pages describe the Razor they ship with. In a standard install this index is `~/.local/share/razor/current/docs/README.md`, in the folder of the `razor` program itself (`~/.local/bin/razor` is only a link to it); in the source repository the pages are its `docs` folder. `razor --help` lists the commands, and `razor doctor` says what this machine has and what is missing.

## Start here

New here? The [README](../README.md) says what Razor is for and when not to use it, and the [Quickstart](quickstart.md) takes you from the install to a helper's merged work. [Concepts](concepts.md) explains how conversations, helpers and memory work.

[What Razor can do](capabilities.md) has a line for everything, written for agents, who read it before building their own. The [Changelog](../CHANGELOG.md) lists changes by release.

## Using Razor

- [Models and sign-in](models.md): Claude, ChatGPT, API keys, other model families, and what each costs.
- [Memory](memory.md): what each project keeps across sessions, how your decisions become rulings, tasks, and where the files are.
- [Always-on agents and schedules](always-on-agents.md): agents that run as part of the server, wake on a schedule or watch for changes.
- [More machines](machines.md): pairing the Razor servers on several machines, so each shows and reaches the other's agents.
- [Windows](windows.md): running Razor inside WSL 2, keeping it running after a restart, and running Windows programs from agents.
- [Your own relay](relay.md): running the server that carries traffic between your devices when they cannot connect directly.
- [Browser, voice and search](browser-voice-search.md): the browser and desktop apps agents drive, replies read aloud, voice notes, and the web search providers.
- [Using Razor from scripts](scripting.md): `razor --print` and its JSON and streamed output, keeping a conversation across calls, the local API with its routes, and keys for other programs.

## Reference

[Configuration](configuration.md) lists settings and their defaults, including those for scripts, plugins and MCP tools. [Security](security.md) explains what the server exposes, where it keeps keys and what agents can run.

[Troubleshooting](troubleshooting.md) explains `razor doctor` and common errors. [Uninstall](uninstall.md) explains how to remove the service, program and data.

## Working on Razor

[Contributing](contributing.md) covers the spec, rules, line counts and how to send a change. [The flows](flows-and-tasks.md) lists what the tests cover.

## Published design notes

These pages say how each part works and why. Use the guides above for current commands and settings.

| Topic | Pages |
| --- | --- |
| The core and the ledger | [The core](design/core.md): what may follow what, pages, plan limits. [The ledger](design/ledger.md): where everything is kept, who sees what, copies, search, receipts. |
| Server | [The API server](design/api.md), [Session controller](design/controller.md), [Protocol and types](design/protocol.md), [`/done` and `razor doctor`](design/done.md), [First run](design/setup.md), [Shell and jobs](design/shell.md), [An agent's own desktop](design/desktops.md) |
| Models and tools | [Profiles](design/profiles.md), [Providers, keys and contacting only them](design/providers.md), [The Claude path](design/claude.md), [Responses](design/responses.md), [The generic path: Gemini, DeepSeek and GLM](design/generic.md), [Code mode](design/code-mode.md), [Tool service](design/tools.md), [Web](design/web.md), [Video: a Gemini session sees it, any other gets a watcher](design/video.md) |
| Agents, chats and memory | [Children and mail](design/children.md), [Mail across sessions and machines](design/mail.md), [Memory: Razor's own memory files](design/memory.md), [People on one server](design/people.md), [Residents and schedules](design/residents.md), [Residents for the phone: schedules, runs, notes, Run now and threads](design/residents-api.md), [Channels: people and agents in one chat](design/channels.md), [Channel scenes](design/channel-scenes.md) |
| Apps and paired servers | [The agents view](design/agents-view.md), [Live calls](design/call.md), [Live voice: let the caller finish](design/live-voice.md), [Voice notes: a spoken input, transcribed at admission and heard as audio too where the model can](design/voice-notes.md), [Devices and paired transport](design/devices.md), [Networking on iroh](design/iroh.md), [The network client](design/network.md), [Reports to the makers of Razor](design/reports.md) |
| Settings and extensions | [Extension surface](design/extensions.md), [Project settings and MCP](design/mcp.md), [Deployment packs](design/packs.md), [What a stranger gets out of the box](design/starter.md) |
| Build and release | [Performance budgets](design/perf.md), [Performance experiments](design/performance-harness.md), [Release and install](design/release.md) |
