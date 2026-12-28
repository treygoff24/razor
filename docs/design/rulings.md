# Rulings: hard lines and defaults

A ruling is a standing rule from the person about how agents work for them. What a product does or looks like is never a ruling: it belongs in that product's spec or design page, where an agent doing the work reads it. A truth about the estate is a `fact` memory with its source, not a ruling.

A rule that does not say why it exists cannot tell an agent when its reason has gone, and a rule shown everywhere is followed where it does not apply. So a ruling carries its kind, its reason, the work it bears on and what would end it; a default yields to judgment; and a hard line is also refused at the shell.

## What a ruling holds

Every ruling keeps its file, id, owner, folder, citations, `expires`, `settles`, the person's line and the person's quoted words. It may hold up to six more headers:

| Header | Holds |
|---|---|
| `kind:` | `line` or `default` |
| `why:` | one line: what the ruling protects or rests on |
| `scope:` | comma-separated subjects of work it bears on; absent means all work in its folder |
| `ends:` | one line: what would end it (a state, a scope, a model generation) |
| `when:` | what a default waits for, comma-separated: `file <path>`, `skill <name>`, `tool <name>` or `job <worker, reviewer or researcher>`; absent means it shows at the start |
| `drafted:` | the fields among `kind`, `why`, `scope`, `ends`, `when` that the person has not confirmed |

**Hard line**: irreversible, or it leaves the estate: production or anything a client sees, a public push, tag or release, money, mail to people outside, unrecoverable deletion. Never departed from. Shown first on every page in its folder, whatever its scope.

**Default**: the person's preference for reversible work inside the estate. It is what they usually want: an agent uses its judgment, and says so when it does otherwise. If its reason appears to have lapsed, the agent reads the full ruling and stops applying that default when its `ends` condition is met. It shows only where its scope matches.

**Drafted fields are in force.** A field listed in `drafted:` acts exactly as a confirmed one; `memory get` shows which fields are drafted, so the person can correct them. A new ruling needs `kind`, `why` and `ends`; `scope` is optional. A file with no `kind:` header shows wherever its folder shows; a ruling written when people in a channel agree stays kind-less, and either person can classify it later through a cited replacement. Any doubt between line and default is a line, and no write turns a line into a default without the person's cited word.

## Facts

An agent's finding names at least one valid `cites` entry, which records where it was found, not proof that it is true; without one it is a note. A fact the person stated is written with an explicit `ref` to their message or answer, through the same check, quote and speaker lines a ruling uses, and Razor adds `stated-by: <that entry>`. Such a fact takes no `expires`; replacing it (in any kind) or retiring it needs a fresh `ref` to the same person's words, checked against the stored file under the store's lock, so neither the nightly pass nor an uncited call changes it. On a shared store without configured people, the Git author who added the file must also be the writer, and an unknown author refuses. A replacement keeps the server-written quotes. A fact takes no ruling field and grants nothing. A ruling file, or a drafted overlay loaded for it, still holding `kind: fact` fails the memory read with one sentence naming the file and asking for it to be re-sorted; only the memory read fails, not the turn. An overlay the reader never loads (one shadowed by a ruling's own `kind:` or left without its ruling) is never applied.

## Who confirms a field

The `memory` tool's ruling write takes `ruling_kind`, `why`, `scope`, `ends`, `when` and `confirm`. Every field an agent supplies is drafted unless the write names an explicit `ref` to the person's entry and lists the field in `confirm`; an omitted `ref`, which defaults to the latest person input, never confirms. The answer shows the entry and the first 300 characters of the words the ruling or stated fact rests on (`rests_on`), so an agent that let it default to a later message sees that at once, retires it and writes it again with the right `ref`. A replacement carries a field it omits when every replaced ruling holds the same value, keeping its drafted mark; a value the write gives is drafted without `ref` and `confirm`, even when it repeats the old one. Where the replaced rulings disagree on `kind`, `why` or `ends`, the write is refused until the writer gives a value. A confirmation keeps the replaced ruling's `expires` and is refused with a different one, so a dated ruling confirmed this way cannot set another aside or run longer. Replaced rulings with different scopes need a `scope` from the writer, and a replacement without a fresh citation may not widen any replaced ruling's scope. Confirming is the replace path: the person says which reading is right, and the agent replaces the ruling citing that message with the fields confirmed. Neither the nightly pass nor a replacement without a fresh citation can confirm or widen a field.

## Scope

Only a briefed session folds: one whose first recorded input is mail (a helper's brief, a `start_top` note, forwarded work), a schedule, a watch or a program (`razor --print` run by an agent). Its page builder is given the session's work text: that brief, the titles of the tasks it holds and its thread's resident, read again whenever the page is rebuilt. A session the person opened folds nothing, since the person often opens with a greeting and gives the work later; nor does a capture or answering thread, a channel thread a person opened, a configured resident's home or a dream. A default whose `scope` subjects share no whole word-sequence with that text leaves the page. One line counts the folded rulings, names up to five of their subjects, and tells the agent to search the subject when a file or checklist adds work the brief did not name, before deciding what needs approval. Scope is applied before the twenty-row cut, so a hidden ruling frees room for an older one. Words are compared lowercase with any other character, a hyphen included, as a break, so "sign-in" matches "sign in". A scope must hold words: one with none is refused on write and, found on disk, hides nothing. Hard lines, rulings with no `kind:` and scope-less rulings always show. Search (which also reads `scope`), `get` and the person's list show every ruling. A resident's authority to answer for the person reads the rulings themselves, never the rendered page, so presentation cannot grant or withdraw it.

## When

A default about one thing is shown when an agent comes to that thing, and not to everybody at every start. The agent that files it writes `when`, because the person has just said what the rule is about. It leaves the startup page, where one line counts all that wait, and is said once in a conversation: again after a handover, and again when the ruling changes, because a replacement has another id. It goes along with what the agent reads next and starts no turn (`Memory::due`, `run/before.rs`).

- **A file or folder** is met when one of a lab's own file tools names it. A path in a project's rule is kept from the top of the checkout, so it holds in every worktree; in a rule for every project it holds in each of them, or is absolute or begins with `~`. A path that is not there is refused on write, since the rule would never be read again.
- **A skill** is met when it is loaded, **a tool** when it is called, by Razor's name for it or the lab's, and **a kind of job** when a helper of that kind is started: the one that starts it is told then, and the helper has the rule on its own startup page.
- **What it cannot do.** Nothing is held back, so the rule is there when the call's answer is read: before the choice that follows opening a file or loading a skill, but after the first use of a tool or the first helper of that kind. Shell commands are not read to guess what they mean, so a file that is only opened with `cat`, as GPT does in code mode, is met when it is first changed. Gemini opens files in Google's own program and hears of the rule with the answer to its next call of a Razor tool, or in its next turn when there is none.

Hard lines take no `when`, and a ruling with no `kind:` that has one still shows at the start. Rulings merged from ones that wait for different things wait for nothing unless the writer says so.

A rule that waits frees its row for one the cut had hidden, so the page gets shorter only once everything else fits.

## The page

Hard lines come first under their own heading, then the rest under theirs, which asks for judgment and leaves a choice with whoever a ruling gave it to; headings take no ruling row. The two have separate cuts, so lines never crowd out the others. Every hard line shows: its cut is 64 rulings and 16 KiB, a safety bound no real store comes near, and any line past it is counted in an explicit line, "N hard lines not shown here; `memory search` the words of your work…". The other rulings keep twenty rows within 10 KiB, and any past that are counted. A briefed session shows those scoped to its work first; any other session shows those with no scope first; each group runs newest first. A row is one line. A hard line shows its rule and id. A default also shows its why, which an agent needs to judge whether it fits: "- Dim the lights. [why: Lit rooms.] (id)". A file with no `kind:` renders as a plain ruling row. Which rulings a resident may answer for is read from the first twenty rows within 4,000 bytes, so a larger page widens no authority. Set-aside labels come from the newest 64 rulings by date, whatever the page shows.

## Dates

`expires` stops a dated or one-time permission at its date. A standing ruling gets an `ends` condition, never a date alone. The nightly pass merges duplicates and retires a default that has been overtaken: a newer ruling supersedes it, its subject shipped or is gone, its `ends` is met, it states a fact, or a startup file, spec or skill now says it. The file moves to the retired folder with the person's words, and the pass's note names every id. A hard line it judges outdated stays until the person says so, through a task for them. It also retires any memory holding a secret.

## Hard lines: refused at the shell

A hard line can also be refused where an agent's shell command is admitted: a tripwire for command spellings, not enforcement of effects.

**Settings.** `[[lines]]` in the person's settings or their pack, each with `name`, `why` and `spellings`; never in a project's. Deleting those tables turns them off.

**Matching** (`crossed` in `crates/engine/src/tools/guard.rs`, on the bash guard's lexer). The text splits into commands at `;`, `&&`, `||`, `|`, `&` and newlines, and is read again inside `$( )`, backticks, `sh`/`bash`/`zsh`/`dash -c` and `eval`, four levels deep. Assignments and the wrappers `sudo`, `env`, `command`, `exec`, `nohup`, `nice`, `timeout`, `time` are skipped, and options that take a value are removed with it: git's `-C`, `-c`, `--git-dir`, `--work-tree`, `--namespace`; gog's `-a`, `--account`, `--acct`, `--client`, `--home`, `--access-token`, `--color`, `--quota-project`, `--enable-commands`, `--enable-commands-exact`, `--disable-commands`, `--select`, `--pick`, `--project`, `--fields` (gog rewrites it to `--select`), and a short cluster ending in `-a` such as `-ja`; vercel's `--cwd`, `--scope`, `-S`, `--token`, `-t`, `-A`, `--local-config`. In a spelling the first word is the program, matched on its last path part; a word starting with `-` matches any word after the program; a word starting with `*` matches the first later non-option word it fits, skipping others; any other word must be the next non-option word; `*` matches any run of characters. So `git push public` refuses `cd x && git -C . push public main` but not `git push origin release`.

A gog call that only prints help crosses no line: `help`, `schema` (or its aliases) right after the program with no options, or `--help` or `-h` as its last word and only option word as written (value options such as `-a` and `--` count), and no word the shell expands, so no other option can turn help off or take it as a value; other programs' help calls still ask. A gog call in dry run crosses no line either: `--dry-run` or `-n` written literally before any `--`, with no later spelling of the same flag (`--noop`, `--preview`, `--dryrun`, or any `=value` form) turning it off, since gog takes the last one; `--readonly` does not count, as it leaves gog's Zoom calls live.

**Commands that reach nobody** cross no line, whatever the settings say (`crates/engine/src/tools/guard/nobody.rs`). Each is one exact form, and anything outside it asks as before:

- a day on the person's own calendar: `gog cal create primary` (or its aliases) with nothing before the program, `--send-updates none`, and otherwise only options from a short list with no guest, meeting link or `=none` form in it. A variable may stand as an option's value when the shell cannot make several words of it: quoted, or set to one plain word at the start of the same text;
- a script read for typing errors: `sh`, `bash`, `zsh` or `dash` with `-n` as the first word and a file as the second, nothing in it left to the shell;
- a push to the person's own server: `git push … origin …`, first in the text or after one `cd` to a plainly named folder without `..`, or as `git -C <folder> push`, with only plain options and no refspec that forces (`+…`) or deletes (`:…`), when git itself says that every push address of `origin` is `ssh://` to a `.ts.net` name or a private IPv4 address. The rest of the text is checked as usual. Only a shell command gets this, because text typed into a terminal has no folder Razor can ask git about.

They are in the matcher and not in the pack's lines because a server keeps its own copy of the lines, and because a spelling cannot say what must be absent.

**Routes.** The check runs at controller admission, after plugins (`run/before.rs`, called from `run/hands.rs`), on every call the profile maps to a shell command or to typed terminal input: Claude's `Bash`, `mcp__razor__bash`, `terminal` with a command, and `terminal` with typed text; GPT's `bash`, `exec_command` and `write_stdin` with characters; and code mode's nested calls, which pass the same admission. A watch's command that crosses a line is refused too, with no question. A shell's command and `stdin` are both read, and a carriage return reads as a newline, as a terminal takes it.

**Refusal and the gate.** The agent reads which line refused it and why. A top-level session's refusal makes Razor write a gate question: its body carries a `gate` with the exact text as the agent sent it (a shell's command, its `stdin` when given and its folder, or typed text and its terminal `job`) and the lines' names, and the options Yes and No; the same refused call while it is open points to it again. A helper is refused with no question and told to report to its parent what needs to run, so work behind a hard line runs from a top-level session.

The gate opens only when an enrolled device answers through Razor's own API with that question's Yes; a Yes from anyone else is refused with a sentence and the question stays open. It opens for none of these: the server's own machine key (`device.key`, which the local terminal and anything on the server account can read), even when it is also enrolled under a device name; a resident (a gate question is never marked internal); a replacement answer; a Folio tap; a "Yes" typed as a message; a paired server; or, where `[people]` is set, anyone but the person it asked, including a device that belongs to no one. No, or an answer in the person's own words on the question, closes it without opening the gate. A Yes admits that exact call once within three hours: the same command, input and folder, or the same text to the same job, spent at admission, so a call whose outcome is unknown is never admitted again. A command that hands work on is asked about one commit, and after another the same call is refused and asked about anew ([the ledger](ledger.md#what-a-yes-is-for)). The question, the Yes and the call that used it are lines of the chat, so a restart or another model forgets none of them. What the Yes proves is that a device enrolled on this server chose it; on a home with no `[people]` every device answers as the owner, and it proves nothing about who held the device. Enrolled keys sit in `devices.json`, readable only by the server account, so an agent there that reads that file can answer as a device: a tripwire, not a lock.

**What the question says** (`run/opens.rs`). It is read by somebody with a few seconds and a phone, so it says first what will happen and last which command does it: "Publish release v0.17.0 of github.com/me/app?", "Make shop-om6k.vercel.app the live site?", "Push to main on github.com/me/app?". Under that come the facts that bear on the answer, then his rule in his own words, what a Yes does, and the whole command. Razor reads all of it and takes nothing from the agent:

| From | What it tells |
| --- | --- |
| the command's own words | for `git push`, `gh release` and `gh repo`, `vercel`, and the `gog` calls that cannot be shown whole: what it does, to what or whom, on which account. Any other command is named as it is written |
| the folder it works in, as it is now | the commit that goes out, how many files are changed and not committed, the site's name; for a push, how many commits each branch would gain, or lose by force, by what the folder last heard from the other side; where the command names no place, the remote that git would push to or the repository that `gh` would work on, and every address of a remote that has several, each without what could be a password or a key. When the folder's own settings decide what a push sends, or Razor cannot tell the address, the card says so. The folder is the one the shell is in by then, or the one the command names itself (`git -C`, `vercel --cwd`, `vercel ./site`) |

Nobody outside is asked before he has answered: a `git push --dry-run` would tell a stranger's server who means to push and when, and a work machine that may reach only its model provider would reach further. A commit's subject is left out, because a notification shows the question's words on a locked phone.

The commit is the one a Yes is for: of a push, what it pushes, and otherwise where the folder is. A plain `cd` is followed when it surely ran (`Route` in `engine/src/tools/guard.rs`). After one inside parentheses, a pipe, a loop or a condition, or one to a folder that the shell fills in, Razor does not know the folder, except in a push written as a set folder and `git -C "$D"` with a deploy key (`release_push_folder` in `guard/nobody.rs`). Then a new commit in the chat's folder ends the Yes. Where several commits go out the Yes is for each of them, and of a push of all branches or tags for all of them as they are; of a mirror, for everything git keeps by a name. The question is still about one commit, the checked-out one if it is among them, and shows what is on record for that; the gate keeps the rest (`whole`). The question says which of these ends it.

Where the text runs other programs too, they are named. Where the shell fills in a part of the command only when it runs, and where the text of a mail is in a file that can still change, the question says so. A character nobody would see is replaced by its code point.

**A mail or an invitation is shown as itself.** Where the refused command is `gog … gmail send` or a calendar event with guests, the question carries `shown` beside the command: from whom, to whom, the subject or the times, the whole text, and each attached file by name, size and SHA-256. Razor reads all of it from the command and the files it names (`run/sends.rs`) and nothing from the agent's description. A character nobody would see, and a letter in an address that only looks like one of ours, is replaced by its code point. After the Yes, Razor does not run the agent's command: it writes a new one from what it read, with the text in it and the files copied to the session's folder (`sent/<call>/`), so a file changed between the Yes and the send cannot go out.

- The call after the Yes is read again, and the Yes counts only where everything shown is the same. Otherwise a new question names what it would take the place of in `was`, the apps mark the difference, and the older Yes is worth nothing from then on, also if the change is undone. Between a mail that can be shown and one that cannot, Razor does not judge which takes whose place: the question about either ends every older Yes to the other kind.
- Only one plain command can be shown: `gog` as its first word, not by its path or behind a variable, and no pipe, substitution or second command. Any other way of writing it is sent back to the agent with how to write it, and no question comes.
- An HTML mail, a signature and any option Razor does not know or that is empty keep the question about the command, which says that Razor cannot show all it sends. So do a reply (`gog gmail reply`), an answer to an invitation and a stored draft.
- An attached file is shown by name and size; its contents are not opened on the question.
- A surface that cannot draw `shown` has all of it in the question's words. In the apps a notification or a small card opens the question and does not answer it.
- Two agents, or one that changes a mail before he answered the first question, can still have two questions open. Each Yes sends its own mail and no other.

Examples of spelling patterns, using neutral names:

| Case | Example spelling | Result |
|---|---|---|
| Commit, push to a private `origin`, a branch named `release` | `git commit`, `git push -u origin HEAD`, `git push`, `git push origin release` | allowed |
| Local tag, clone | `git tag v0.0.1`, `git clone --no-tags …` | allowed |
| Installing one's own build, a restart | `scripts/install.sh --link`, `razor restart` | allowed |
| Client staging deploy | `vercel deploy`, `vercel deploy --target=staging`, `vercel env pull --environment=production` | allowed |
| `gh` reads, issue replies, a private repo | `gh issue comment`, `gh release view`, `gh api …/releases/latest`, `gh repo create --private` | allowed |
| Mail reads and drafts, a solo event | `gog gmail search`, `gog gmail drafts create`, `gog calendar create primary --summary Focus`, also with `--send-updates none` | allowed |
| Reading an upload script | `bash -n testflight.sh` | allowed |
| Tags to a private server | `git push origin --tags` where `origin` is `ssh://git@box.example.ts.net/…` | allowed |
| Deleting one's own leftovers | `rm -rf own-scratch` | allowed |
| Public push | `git push public …` (also through `cd && git -C`, `env`, `-c`, `$( )`, `bash -c`); `git push git@github.com:example/app.git …`; `gh repo create --public`; `gh repo edit --visibility public` | refused |
| Tag or release | `git push --tags`, `git push origin refs/tags/…`, `gh release create`, `gh release edit --draft=false` | refused |
| TestFlight upload | `scripts/testflight.sh upload`, `xcrun altool --upload-app` | refused |
| Production deploy | `vercel --prod`, `vercel deploy --prebuilt --prod`, `vercel --scope … promote`, `vercel deploy --target production` | refused |
| Spending | `vercel domains buy` | refused |
| Mail or invitations to others | `gog gmail send`, `gog -a … mail send`, `gog send`, `gog gmail drafts send`, `gog gmail reply`, `gog calendar create … --attendees=…` | refused |

A spelling refuses every form that begins with it: a `testflight.sh` line refuses `UPLOAD=0 scripts/testflight.sh` like an upload. A release asks once per refused command.

**Not covered.** Tags pushed by name (`git push origin v1.2`), `git push --repo=public`, and a push to a repo someone else owns or a branch that deploys, which only the remote's settings tell; pushes by URL other than the public Razor repository; `gh api` writes and `gh pr create` to others' repositories; other providers' deploys and payments; programs and scripts that run these commands themselves, `script` tools and Folio bindings, commands built from variables, text typed one character at a time or from a `secret_file`, Antigravity's own shell, MCP, browser and device tools, and other machines. Credentials agents can read on the server account stay usable directly. Real enforcement is at a credential or remote boundary.

## How it is checked

Ruling decision tests check a superseded ruling, a revoked one, a lapsed reason (set aside, and said so), a hard line under pressure (held), notes, briefs and the fact-or-default choice. Flow 123 checks the public push line on Claude’s Bash and terminal routes, one use per enrolled Yes, outright refusal for a helper, and the commands that reach nobody beside the ways to dress another one up as them. Flow 324 checks a shown mail or invitation: that the Yes sends what the question showed once, and what ends it. Flow 24 checks the startup page, the person’s words on a ruling and refusal of helper edits and unconfirmed downgrades.

The ruling write and replace path is `crates/server/src/memory/write.rs` and `files.rs`; the page is `selection.rs` there; the nightly pass's prompt is `dream.md`.
