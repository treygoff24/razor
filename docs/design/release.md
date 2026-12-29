# Release and install

```text
/// Build this checkout's archive and install it; --link also selects it.
scripts/install.sh [--link]
/// Build the current platform's archive, checksum, and versioned installer in DIR.
scripts/release.sh VERSION DIR BASE
/// RAZOR_ACTION="MAJOR.MINOR.PATCH One sentence saying what to do." marks a release needing action.
/// Install the release named in the script; environment overrides select a different one.
/// On creating ~/.local/bin/razor in a terminal, run setup; otherwise print its next command.
/// Preserve stdout's installed binary path for callers that capture it.
curl -fsSL BASE/install.sh | RAZOR_BASE_URL=BASE RAZOR_VERSION=VERSION sh
```

1. Release builds use Debian 12 for Linux x86_64 and aarch64, and the Mac for arm64. The release build remaps Rust’s source and build paths to neutral diagnostic paths, not the builder’s folders. A packaged Razor reads shipped files beside its binary, never from the builder’s checkout; source builds keep their checkout fallback.
2. Each archive holds the binary, pinned native agent-browser with every skill its npm package ships, pinned Cua Driver, pinned ripgrep and jq in `tools/` (which `serve` puts last on its agents' `PATH`, so the person's own copies win), and at their source paths the files `scripts/release-files.txt` lists: the bridge, two scripts, the starter pack, the licences and the pages, so agents can read the installed version's docs, and follow their links, offline; a missing file fails the build. A published archive is built from the scanned export of the gated source commit, so it carries that commit's docs. Everything in the archive is staged in one folder, and every archive has the same modes: 0755 for folders and programs, 0644 for other files, whatever umask the builder or its checkout has. A person other than the one who unpacked it, as root into `/opt/razor`, can then read and run it, and nobody else can write to it. The modes are set before macOS signing, so nothing changes in a signed bundle. Publishing also checks the finished archives and installer for private strings, including what compiled dependencies put in the programs. Text uses whole-word matching. In compiled binaries, short words count only in readable text, not arbitrary instruction bytes. A refusal gives the matching list line numbers and the member name only when the name itself does not match.
3. The release script records checksums for the archives and generates the installer with the chosen base and version.
4. The installer detects the platform, verifies the archive, and extracts it into a new version folder under the user's data directory.
5. It uses Node 22.18+ from PATH when available; otherwise it verifies and installs a pinned official Node archive inside that version folder.
6. It installs the bridge's npm dependencies at install time and selects the version only after those steps succeed.
7. It links `razor` from `~/.local/bin`, retains the selected and previous versions, folders modified within 24 hours, the older program that a home's `update.json` names, and any bundle a process owned by the installing user executes from; reruns skip the download and npm for an installed version. Only folders containing both an executable `razor` file and a `bridge` directory can be pruned. Executable paths come from that user's `/proc` entries on Linux and `/usr/sbin/lsof -a -u <uid> -d txt -Fn` on macOS, so a server or bundled Node started through `current` keeps its real bundle. A process-listing failure skips pruning with a sentence on stderr; unreadable executable links are ignored. Other users executing private home bundles, and servers run as system units with `User=`, are outside this promise.
8. `scripts/install.sh` builds the local archive and invokes the same installer from a file URL; an option preserves the evaluation's unselected candidate. On macOS it first signs the binary ad hoc as `com.treygoff.razor.preview`: Local Network access is keyed to the signing identifier, and the linker's own (`razor-<hash>`) changes between builds, and each new one is asked again. Accessibility and Screen Recording are not keyed to it; they go to Razor.app, the stable launcher.
9. Razor resolves its binary's folder once before starting the runtime, using it for the bridge and private Node; only `serve` adds it to PATH, and `install` writes the stable current/razor path for a release.
10. Only the install that creates `~/.local/bin/razor` enters setup. Show progress when stderr is a terminal; at exit, print needed PATH advice there once the link exists, including on reruns and after setup fails. Run setup when stdout/stderr are terminals and `/dev/tty` opens; redirect only stdin there, preserving terminal output. Under `curl … | sh`, stdin is the script and answers come from the controlling terminal. When setup is skipped or fails on that run, print the exact shell-quoted `setup` command; omit "in a terminal" if already running there. A rerun skips setup without guessing whether it finished before. Updates print `Run razor restart to use the new version.` An unselected install does neither. Stdout remains one binary path; setup's nonzero exit propagates, leaving the completed install available to rerun. Source `scripts/install.sh --link` follows the same first-link rule.
11. The binary names the commit it was built from as the status line's `build`, through `RAZOR_COMMIT` at compile time: `scripts/install.sh` passes `HEAD`, after refusing changes to tracked files (untracked files do not stop it); `scripts/release.sh` passes the `Source-commit:` of the export it builds, into Docker too, so a build outside an export names none; and `scripts/flows.sh` passes `HEAD` even over uncommitted edits, for the flows to check against, a binary that is never installed. Any other build names none. Only the binary's own small `main.rs` reads it, so a new commit does not compile the server again.

**Decision: print a PATH command without changing shell files.** If `~/.local/bin` is absent from PATH, print `export PATH="$HOME/.local/bin:$PATH"` for sh/bash/zsh, or `fish_add_path "$HOME/.local/bin"` for fish. For an unrecognized shell, label the sh command and retain the exact executable path. Appending to a profile requires choosing among login and interactive files and cannot update the calling shell. Setup needs no PATH change: serve already prepends its binary's folder. Requiring terminal output keeps captured installer calls noninteractive.

Check the HTTP installer in a clean Linux container and a scratch Mac home, including doctor and agent-browser in an agent shell. Exercise a piped script with a controlling terminal, no controlling terminal, captured stdout, interruption, updates, source installs and unselected installs.

Node on PATH avoids downloading a runtime for most developers; automatically installing pinned Node otherwise removes a first-run barrier at the cost of a roughly 40 MB download and maintaining the pinned checksum. Private Node is used only for the bridge, so it cannot shadow the user's Node in agent shells. Browser installation itself belongs to `razor setup`.

A source build without `--link` requests an unselected candidate from the common installer; installation must not remove existing versions in that mode.

**Mac privacy prompts.** macOS attributes requests from the service's tools to the launcher that launchd started. The Developer ID build packages Razor.app with the reasons for accessing Reminders, Calendar, Contacts and other apps. Only that bundle gets the [hardened runtime entitlements](https://developer.apple.com/documentation/xcode/configuring-the-hardened-runtime) for Calendar, Contacts and Apple Events. The person still grants access. A source install reuses the signed launcher if present; it cannot update those prompts.

**The local network on a Mac.** Since macOS 15 a program needs a person's Allow to reach the local network. macOS keeps the answer by the program's signing name, whichever version or folder it came with, so a source build is signed as `com.treygoff.razor.preview` each time and one Allow lasts across updates. So does a Don't Allow. Where a name had both, the newest answer was the one that counted on every Mac measured, though Settings shows a switch for each version and one that is off may not stay on. Since macOS 27.2 the minus button in that list forgets an answer, so that macOS asks again ([Apple TN3179](https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy)); before that nothing does. A question can also wait on the screen unseen. While Razor is refused, macOS drops much of what the server's UDP socket sends, so a pair's open connections work and new ones hang or fail, most visibly after a restart. Nothing tells the program, except that a packet sent to the local network itself comes back as `No route to host`; `razor doctor` sends one and says so.

**Held pins.** A release ships the agent-browser, Cua Driver and Claude Agent SDK that were the latest when it was committed; `publish.py` refuses it otherwise, except in a patch release that keeps the pins of the release before it. When the latest one is worse for people, a line in `scripts/release.sh` holds it back: `browser_hold=`, `cua_hold=` or `sdk_hold=` with that release as its publisher names it, and the reason after a `#` on the same line. It covers that one release, so the next one is looked at again. One that comes out after the release was committed waits for the next release. A hold without a reason, for a release that is not the latest, or for one that is already pinned stops the publishing, so none outlives its reason.

**What GitHub shows.** The public repository holds the pages in `scripts/public-pages.txt` and no source: one README, with the docs it links to, the same in an install and on GitHub. A release copies them from its export, and `scripts/publish.py` refuses when one differs. They are in every public archive already, so this shows nothing new; it makes the README's links and the address in `razor --help` work.

## Updating an installed release

A retired setting is refused by name at startup, with what to do about it, never loaded
ignored: `retired()` in `crates/engine/src/config/parse.rs` holds the sentences. A setting
that silently stopped working could leave a home on an account or route the person
did not choose. Such a release, like any change that code cannot carry over, is
marked as needing action and called out in the changelog's "To update" steps, so a
background update holds it until the person updates and edits the file. Set `RAZOR_ACTION="0.7.0 One sentence saying what
to do."` when running `scripts/release.sh`; it writes that literal line in `install.sh`.
A mark is never dropped, only superseded; publishing refuses an unmarked installer
when the latest release has a mark. Its version is when the newest need began,
so servers that already acted on an older mark still hold the new release.
Each need stays in the changelog's “To update” section under the version that
introduced it. The sentence explains the current action and sends older
installations to the changelog for the steps they skipped. The mark is at most
200 characters on one line, without double quotes, backslashes, dollar signs or
backticks.
Razor never rewrites a person's settings during an update: it tells them what
changed and what to do.

```rust
/// Install a newer stable release; a background caller supplies its controller for notifications.
/// Background updates wait for their rollout and hold releases needing action; a typed update skips both waits.
/// Source installations and concurrent updates are refused without changing the installation.
pub(crate) async fn update_release(server: Option<&Controller>) -> Result<String, Error>;
/// The newer selected release awaiting this process's restart; absent on source installs.
pub(crate) async fn release_ready() -> Option<String>;
/// A pending action and update commands, read from the install root.
pub(crate) async fn release_action() -> Option<String>;
/// The selected release binary for starting a server; source installs keep their own binary.
pub(crate) async fn selected_executable() -> std::io::Result<PathBuf>;
```

A release lives directly under the canonical data directory as `MAJOR.MINOR.PATCH`,
with `current/razor` present; source builds use git SHA folders or live outside this root.
A release check believes only what [the maker's key signed](#signed-releases). Only a version newer than both the running and selected
versions is installed, so an old release offered again changes nothing.
The installed binary embeds the installer and runs it under one per-install lock.
A server's own check leaves a selected source build alone: it stops before downloading,
and its installer (`RAZOR_KEEP_SOURCE=1`) reads `current` again just before switching it,
exits 115 instead if a source build is selected, and never prunes a source folder. A source
build selected in the microseconds between that read and the switch is still replaced.
Versions compare numerically as three unsigned numbers; leading zeroes, prereleases
and build suffixes are not stable release versions. The action begins with a stable version
and a nonempty sentence. A malformed mark holds the release and shows its text as it is; it
never permits automatic selection.
When the newer of the running and selected versions predates the mark, a background
check neither downloads nor selects the release. It saves the mark in one small
`release-action` file under the install root. `current` stays unchanged: a restart,
reboot or crash still starts the selected old version. A typed `razor update` downloads
and selects the latest release, then prints the action, and `Run razor restart to use
the new version.` after it; the installer leaves both sentences to it. After that
successful install it removes the file. A check that finds the latest release already
installed also removes the file, even if its mark is malformed; status hides a met mark
meanwhile.
Installer improvements reach an existing installation one release later; `razor update` never
runs downloaded shell code. Every release archive must install correctly with the previous
release's installer.
Its checksum, dependency installation, atomic selection and retention stay authoritative.
A failed check or install leaves the running server and selected version available.
The residents loop starts checks on its first wake and daily, using its existing clock.
`release_updates = false` prevents future automatic checks; a running check finishes.
The server status line keeps `release_ready` for a selected version awaiting restart.
An optional `release_action` carries the pending action's full sentence; older clients
ignore it. The terminal announces a new sentence and retains it with the machine's
name in the status pane; doctor reads the same sentence from the file, even offline.
The notify command gets it when the file is first written or its sentence changes,
without a session's environment. Daily checks and server restarts reuse the file
without another notification. No release bundles accumulate while action is pending.

The hard decision is selecting `current` while a server runs. The server already freezes its
canonical install folder before starting its runtime, and the installer retains folders with
live executable paths. Reusing its selection preserves those guarantees and lets the existing
service start the new release at the person's next `razor restart`. Detached servers also
start the selected binary. No automatic restart interrupts a session.

## Rolling out an update

Starting with the updates 2.0 takes, an ordinary release's signed list gives `rollout.start`
as UTC Unix seconds and `rollout.days` as the spread. An automatic check takes the latest version
only after both the action and rollout rules let it. Its default position comes from the first two
bytes of SHA-256 of its local `release-slot` seed and the version (`protocol::release`). The seed is saved beside `current`
on first use, under the update lock. Using the version keeps frequent releases from always leaving
the same installations waiting. Nothing sends the seed or counts installations. Early starts at the
signed time, late waits the entire spread. A signed zero
spread is eligible on the next check, regardless of clock or slot. A list without rollout metadata
does not schedule a background update. A typed `razor update` does not use the clock or slot.

A zero-day release names its version in `urgent_since`. The publisher carries the mark from the
previous signed latest release into ordinary releases. An installation with neither the urgent version
nor a newer one running or selected skips the spread, even on late. The action mark holds it as usual.

A machine that was off for weeks sees just the latest release and can take it when its allotted
time has passed. A wrong clock can make the wait too short or too long; it never changes which key
or archive Razor trusts. The spread is not an expiry date or a guarantee that any number of machines
has tried the release.

To stop a release, move GitHub's latest pointer back to the known-good predecessor or publish a
replacement. The updater checks for the same already-verified signed list again after download and
home preflight, just before the atomic `current` switch. A changed or unreachable latest leaves the
old selection and a complete cached bundle. GitHub can delay the new answer (or serve a stale one),
and withdrawal cannot recall selections that have already switched. Keep a way back for those installations.

## Signed releases

GitHub decides who can put a file on a release, and several people and programs can. So an
installed Razor does not take GitHub's word for an update: it takes a release only when a key
that its maker alone holds has signed it.

**What is signed.** `scripts/publish.py` writes `release.json` beside the archives: the version,
the action and urgent marks, the rollout schedule, the SHA-256 of each archive and the public halves of the keys this release
knows. `scripts/release-key.py` signs it in the form `ssh-keygen -Y sign -n razor-release`
writes, because 1Password lets a key sign in that form without ever giving it out, and puts the
signature and then the list into `release.signed`. They are one file because GitHub's address of
the latest release can change between two downloads: a list with another release's signature would
look like a forgery. `updates.rs` reads that file, 64 KiB at most, checks the signature before it
reads a word of the list,
and hands the archive's checksum to the installer it carries, as `RAZOR_SHA256`; the `.sha256`
beside the archive is then not even fetched. `razor back` fetches 0.18.1, which came before the signatures, by checksums
built into the program.

**The keys.** `crates/server/src/residents/release-keys` holds two public keys, compiled in, and
a release signed by either is taken. The first is in 1Password, in the maker's own vault, which no
service account can be let into, and signs through 1Password's SSH agent after a touch. The
second is the spare, on a stick that lies somewhere else. `scripts/release-key.py make` makes both,
and `sign` signs a release; no agent sees or holds a private half. With no keys in the file
nothing can be published, and nothing is installed.

**A release that is not signed right**, or has no `release.signed` at all, is not installed. A typed `razor update` says so and exits
1. The daily check keeps the sentence in `release-action`, shows it and notifies once, as it does
an action, and looks again the next day.

What to do when something goes wrong. None of these loosens the check:

| What happened | The way on |
| --- | --- |
| The key in 1Password is lost | Sign with the spare: `release-key.py sign FOLDER --spare FILE`. That release already names the next pair: the spare, moved into 1Password, and a new spare. A machine that slept through it still knows who signed the ones after. |
| Both are lost | There is none. Everybody runs the install line once by hand, and has to be told so somewhere other than GitHub. The check of `publish.py` against the previous release's keys comes out for that one release. |
| A key is stolen | It is no use without a way to change a release too. The next release is signed with the other key and no longer names the stolen one. A machine trusts the stolen key until it has taken that release. |
| The signature of a good release is wrong | `release-key.py` checks what it made, `publish.py` checks it again with this release's keys and the previous release's, and compares the draft on GitHub with the files here. If one gets out all the same, machines keep what they run; it takes a new version, because a published release cannot be changed. |
| An older Razor, without the check, meets a signed release | It updates as it always did: `install.sh` and the `.sha256` files stay on every release. That step is its last unchecked one. |
| A machine slept through several releases | It takes the newest only, and the action mark carries what the ones between asked for. It has to know the newest one's key, so of two keys at least one stays from each release to the next. If it slept through the change of both, it needs the install line. |
| A release has to go out while the maker is away | Any Mac with his 1Password and its SSH agent turned on can sign, or the spare. If he can reach neither, the release waits. |

**What it does not cover.** The first install believes GitHub and HTTPS. A release that is held
back is not noticed: a machine that is offered nothing new says it is up to date. And the
signature says that he signed these archives, not that what was built into them is right.

Releases on GitHub are immutable: once published, nobody can change a release's files or move its
tag, and its version number is spent even if it is deleted. The notes and which release is the
latest can still change.

## Rehearsing a server move

The server-move rehearsal is for a Linux x64 cell whose Razor runs as a user service from that user's home. The host operator reads the owner's consent to copy chats, sign-ins and keys and run Razor on the copy. The host reads only the Razor paths from a read-only snapshot and never enters the source cell. The new cell has no network and gets an offline packet made from the checked Linux archive, its stock installer and the bridge's locked npm dependencies. The packet stages the program beside the old one. The rehearsal checks the service, chat messages and results, and the named identity and settings files after going forward, restoring the stopped copy, and going forward again. It does not verify tasks, memory or always-on agents. The host removes the run's own cell, mount and snapshot, even after an interrupted run; objects it cannot prove it owns are reported, not removed. A private receipt stays. Practice cells and their source snapshots must not enter the offsite backup.

## Outside constraints

- `scripts/link-arm64.sh`: goes when stable Rust can select bundled LLD on ARM Linux.
- `scripts/release.sh`: Folio comes from a private repository, so for the Linux container build every crate is vendored on the host, where git can sign in, and the container builds offline.
- `scripts/settings-errors.sh` `first_frame`: curl runs apart so the read ends at the first line; an idle stream's curl exits by itself within 10 s.
- macOS may stamp a file with the program that opens it to write (`com.apple.provenance`), which moves the file's ctime. 0.18.1 takes that for another writer and refuses the first message in a chat, so whenever 2.0 becomes 0.18.1, after `razor back`, a move that failed or any start before the move, it stamps every old record first. The stamp is the one on 0.18.1's program, or that of the 2.0 process it goes on in when macOS tracks that one. An agent's own shell is tracked and hides the fault: to see it, start flow 266 from launchd.
