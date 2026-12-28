# What a stranger gets out of the box

A new install includes a starter pack, desktop notifications for notes and questions, agent-browser and Cua Driver. An agent still needs a model route that can run.

## The starter pack

A person's settings file that names no `pack` gets `packs/starter`, from the install folder (a release) or the source tree the binary was built from, layered beneath the person's file like any pack ([packs.md](packs.md)). A file that names a pack gets that pack alone; removing the name brings the starter back. With neither folder present there is no pack and no error. Relative paths in a pack count from the pack, so `../../scripts/` reaches the bundled programs in a checkout and a release alike, which keeps the source layout. In `ask`, `notify`, `speech`, `transcribe`, `capture` and `play`, a program path containing `/` counts from its file's folder; a bare name is found on `PATH`.

The pack's `config.toml` is also the stranger's settings reference: it has commented examples (ntfy for a phone, `play` and `capture`, model and effort, guards, children, a local chat model, an MCP server, a resident with a schedule, a plugin, the terminal's motion). It also defines the built-in capture router resident.

Startup is `["persona.md", "razor", "about", "project", "rules.md", "code-quality.md"]`:

- `persona.md`: the agent as a collaborator who brings judgment and says when it disagrees, with nothing personal.
- `about`: the person's `$RAZOR_HOME/about.md`, left out when missing. It is a word, not a path, so it resolves against the selected home, not the pack.
- `rules.md`: how the agent talks and reports, apart from what Razor's own prompt says.
- `code-quality.md`: seven rules on writing code. In a blind-reviewed benchmark it brought Razor's code-quality scores from lowest to level with Claude Code's at the same cost.

The skills are the folders under `packs/starter/skills/`, each described in its own `SKILL.md`. Razor's own text names agent-browser and Cua Driver, the programs shipped beside the binary, and points to their skills, because the skill list alone did not make agents aware of them. Managed browser commands get the session id in `AGENT_BROWSER_SESSION`. `impeccable` follows the upstream revision in its `UPSTREAM` file; automatic updates take the whole upstream skill, description included, as a machine override.

Web verbs come from `[web]` (Exa, Parallel, Firecrawl), each live only while one of its keys is set; without keys the model keeps its own web tools. Speech runs `scripts/speech.py`; in local mode without an ElevenLabs key, it asks the person to run `razor keys`.

## Notifications with no configuration

`notify` and `ask` both run `scripts/notify.sh`: a desktop notification titled "Razor" through `osascript` on macOS or `notify-send` on Linux, with `--` before the text so nothing in it reads as an option. With neither program, as on a headless server, it exits 0 silently. It prints nothing, so an ask it carries waits for a client's answer. On macOS the banners come from Script Editor, which the person may have to allow once.

The banner fires always, even while a terminal shows the session. Firing only when no terminal is attached is the tempting refinement and is wrong: "attached" is not "looking", and a terminal left open overnight would silence every question when the person most needs one. A missed question stalls an agent for hours; a duplicate banner costs a glance.

This is configuration, not code: Razor with no `notify` or `ask` still runs nothing, so `notify = []` or `ask = []` turns off that command, and another pack can stay silent. The ntfy example for a phone uses `curl -o /dev/null`, without which curl's reply would become the ask's answer.

Flows run on the starter, as a stranger's install does. A flow that assumes a bare default sets it in its own config.

## Cua Driver's daemon

Cua Driver's command line only talks to its own running daemon, so the server runs one (`residents::desktop`), when the platform and machine's `[desktop]` settings allow it ([configuration](../configuration.md#desktop-control)).

- **Only where it can work, and only Razor's copy.** It starts on macOS when the server has Accessibility, elsewhere when `DISPLAY` is set, and only with the `cua-driver` shipped beside the binary, never one on `PATH`, so a person's own Cua install is never started. Granting Accessibility later needs `razor restart`, which macOS needs anyway since it caches the answer per process.
- **Embedded, as a direct child.** `cua-driver serve --embedded --parent-liveness-stdio --socket <home>/cua-driver.sock --pid-file <home>/cua-driver.pid`. By default Cua re-launches itself as its own app on macOS; `--embedded` keeps it in Razor.app's process chain so macOS answers its permission checks with Razor's, and spawning it directly (never through `open`) keeps it there. The server holds the daemon's stdin pipe, so the daemon exits when the server dies, even when killed.
- **A socket per home.** Cua's default socket is per user, so two homes would share a daemon and a person's own Cua would answer Razor's agents. The CLI reads no socket variable, so agents use `cua-driver call --socket "$CUA_DRIVER_SOCKET" <tool> '<json>'`. Before starting, the server removes a stale socket; it holds `server.lock`, so nothing answers there.
- **Restarts.** An exit after a minute or more starts it again. An exit within a minute leaves desktop control off, logged, until the `[desktop]` settings change or `razor restart`. A spawn failure ends the daemon task. A valid settings change restarts a running daemon.
- **Environment.** `main` sets `CUA_DRIVER_SOCKET`, `CUA_DRIVER_EMBEDDED=1`, `CUA_DRIVER_RS_TELEMETRY_ENABLED=false` and `CUA_DRIVER_RS_UPDATE_CHECK=false` for every command. With the last two unset, the daemon contacted PostHog, cua.ai and GitHub on start; with them set it made no startup contacts, so it stays on under `provider_only`. Its download tools run only when an agent calls them.
- **On Linux an agent can have a daemon of its own**, on a [desktop of its own](desktops.md). This one is for the person's screen.
- **Doctor** runs `cua-driver --socket <home>/cua-driver.sock status`, and on a Mac names a missing signed launcher, a service to install or restart, or a permission that needs a restart.

Idle it holds about 30 MB, near 50 MB after real work; it is a separate process, outside the server's idle memory limit.

**The Mac binary.** `release.sh` thins Cua's universal binary to Apple silicon with `lipo -thin arm64`. Each slice carries its own signature, so the result keeps Cua's Developer ID signature and entitlements and Razor does not re-sign it.

**Linux forms.** On GTK, `set_value` on a text field also fires the field's activate action, which in a dialog presses the default button and submits the form with one field. `type_text` with the field's element token fills it in the background without that.
