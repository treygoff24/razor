# Deployment packs

A pack is a directory that configures one deployment (SPEC section 2). Razor reads two things in it by fixed name: `config.toml`, which sits beneath the person's file, and `skills/`. Everything else (personas, residents' folders, data) is reached through a key in that file. The core never knows which tenant, role or brand it runs. The layering, path, skill-order and timing rules people rely on are in [Configuration](../configuration.md#where-settings-live); this page holds the reasons.

## How the pack and the person's file compose

The person's file is laid over the pack's, one level deep. Each top-level table merges key by key, and the value under each key comes whole from one file. TOML's shape already separates a setting from an entry, so one rule covers both:

| Kind | Examples | Both files name it |
| --- | --- | --- |
| Setting | `guards.delete`, `children.max`, `server.label` | The person's value replaces the pack's; the rest of the pack's table stays. |
| Entry | `mcp.crm`, `residents.helper`, `web.exa`, `brand.colours`, `brand.model_avatars` | The person's entry replaces the pack's whole; nothing is blended. |
| List or top-level value | `web.fetch`, `startup`, `model` | The person's replaces the pack's; lists are never joined. |

The cost: to change one field of a pack's entry the person copies the whole entry, later pack updates to it no longer reach him, and there is no general tombstone for a pack's entry. A feature can provide its own disable marker, as [MCP does](mcp.md#settings-files). Deep merge is the tempting alternative and is wrong: an entry both files name becomes a blend neither shows, so `[mcp.crm] command = "crm-v2"` would keep the pack's `args` and `env`, meant for the old command.

Only the person's file names a pack; a `pack` key inside a pack never chooses another one. Relative paths are made absolute against the folder of the file that holds them before layering, so a pack's paths keep pointing into the pack.

Residents and the brand are tables in the pack's `config.toml`, not folders or files of their own, so they are read, bounded, kept live and layered by the code every other key goes through. A `residents/` folder would be a second resident format with a second reader.

`Projects` reuses a folder's settings while the base settings, checkout and project files still match. It clears the cache when it fills at 64 folders. Otherwise it reads the project files afresh over the base. If the combined settings fail validation, the base stays in effect and the next lookup tries the files again.

## Skills

Updater overrides come first if enabled. A pack's skills come before the project's, and the person's own folders and the `skills` key's folders come after the project's ([order](../configuration.md#the-system-prompt-and-skills)). The first folder holding a skill under a name wins, so a project never replaces the pack's skill, and a repository's own copy beats the person's library, since it is the tailored one. Because the opening's list (up to 100 skills, 200 characters of each description) fills in that order, a large personal library never pushes the project's skills out of it. Extra folders named in `skills` are searched by the tool but not listed at opening.

The list goes in each new conversation's opening page, never in the `skill` tool's declaration, so a changed skill never changes the cached prefix.

## Brand

The starter pack's `agent-avatar` skill checks the poses and makes a portrait PNG and preview from a painted master. It reduces the whole grid with alpha-weighted colours so the figures stay aligned and invisible pixels don't tint the edges. Built-in portraits ship with apps. A custom portrait is installed beside a small four-pose sheet. If no small sheet is supplied, the skill makes one from the Working pose.

`[brand]` gives the product's name, colours, avatars and chat view (`full` or `simple`) to every client. Every `agents` status snapshot carries the brand of the last good config, and the server sends `agents` again when a read changes the brand. A status stream's first line is always `agents`.

```json
{"kind":"agents", "brand":{"name":"Acme","colours":{"violet":"#336699"},"avatars":{},"chat":"full"}}
```

A client draws each named theme colour, keeps its own for every name left out, ignores what it cannot use, derives blends from the result and shows `name` wherever it names the product (default "Razor"). The small sheets travel in the brand as base64 PNG. For the larger sheets the brand carries only digests; a single shared table for the loaded settings holds the validated PNG bytes by digest (at most 16 sheets). `GET /v1/portraits/{digest}` serves a loaded sheet. No client can name a file path or fetch a no-longer-loaded digest. See [the status contract](../scripting.md#avatars-on-the-status-stream).

`[brand.model_avatars]` stays config-only in the engine. After `[brand.avatars]` loads, entries are grouped by canonical family or normalized model id, conflicting raw keys drop their whole group with a notice, unavailable or resident-only targets drop with a notice, and the surviving map feeds the server's single avatar projection. The avatar format and selection rules are in [Configuration](../configuration.md#the-terminal-app).

`chat` lives in the brand, not in a home shape, because it is a choice about the people a server serves: the brand reaches every device on every server, while a shape line reaches only a server's own devices and only when it has a personal home. An app takes the brand of the first server it paired with and applies its chat view to every conversation, as it does the name and colours; a later-paired server's brand does not change it. The apps draw the simplified chat when that brand says `simple` or the home shape is personal, or while the app waits for the home shape. A setting of `full` never overrides a personal shape. The terminal app ignores it.

## Notices

`agents.config` carries settings and service errors. `agents.notices` carries nonblocking notices, including ignored avatar pictures, conflicting `[brand.model_avatars]` entries, notification errors and the retired `key` file. Doctor prints the settings notices; the controller logs changes, and the terminal draws notices in amber.

## The settings API

`/v1/settings` draws its schema, values, sources and inheritance only from tables exposed on purpose; `desktop` is the only one. The schema is derived from the Rust types with schemars, so labels, descriptions and options follow the code and clients keep no copies. A table must define its redaction before it can be exposed. GET lists the paths the caller may edit; PATCH checks current authority and saves the whole batch or none.
