# Runaway processes

One agent's command must not take the server down. The case it is built for: a tool that calls itself makes thousands of small processes, memory runs out, and the kernel kills the largest processes it finds, the server and other sessions' harnesses first; or the kernel kills one huge process and its agent, told nothing, runs it again.

On Linux the memory and task guard has three parts, in `crates/engine/src/guard.rs`: a kill order, a task ceiling per session, and telling the session. A Mac has [its own](#the-mac). None is a memory ceiling: heavy work is real here, and a memory number would be wrong for someone every day. The same child launch also lowers `nice` priority (effective for CPU scheduling on Linux; see below for macOS).

## The kill order

At start the server reads its own `oom_score_adj` (200 under a user unit). A marked child writes its own score before it execs: the server's plus 300 for a harness, plus 600 for a command, 1,000 at most. Raising a score needs no privilege and children inherit it. The kernel adds a process's size to its score, so this is a strong lean, not a rule: under a 56 GB limit 300 points weigh as much as 17 GB. The unit's `OOMPolicy=continue` is what lets the server outlive such a kill; without it systemd stops the whole unit at the first one.

The tier follows who chose the code, not its size:

- **Command**: every shell job and watch, plugin hooks, a session's MCP servers, a session's `agy acp` (Antigravity's own tools run in that process), and every git or shell the server runs in a project's repository or a helper's checkout, whatever its arguments, because that repository's hooks and configuration can run code. The exception is the short looks Razor takes at a project's git to record files and commits and to fill a page, which are unmarked.
- **Harness**: the Node bridge every Claude session shares, and the `factory` program the server asks for its board. Each `claude` process is the bridge's child; Claude's commands run through Razor's shell.
- **Unmarked**: what the server runs for itself: git in its own repositories (memory store, skills), a version check, sign-in, a one-shot model call, speech.

## CPU priority

Before exec, command-tier children add 10 to their inherited nice value, up to the OS limit, independently of the Linux memory and task guard. The server and shared Claude bridge keep their priority. Descendants inherit the new value, including local Factory builds and proof stations launched from a job. On Linux this shifts CPU scheduling priority under contention without a quota or core limit. On macOS 27 `nice` sets the POSIX value but does not change CPU share under contention — macOS QoS already schedules interactive app windows far ahead of unclassed agent commands, and dropping builds to `utility` QoS slows compiles by an order of magnitude, so Razor leaves macOS QoS at default. A Mac that a person sits at is the exception: with enough of them, agents' commands still take what its apps and Razor's server need. There `[sessions] background = true` puts each command-tier child in macOS's background class before exec (`setpriority` with `PRIO_DARWIN_BG`), which its descendants inherit and which lowers its disk priority too. A plain loop did a third of its usual work in it on an idle M5 Ultra. Existing processes keep their priority, and work launched by a separate service or on another machine does not inherit it.

## The session's cgroup and ceiling

The unit `razor install` writes has `Delegate=pids memory` and `DelegateSubgroup=razor-server`, so systemd starts the server in `<unit>/razor-server` and leaves the rest of the unit's cgroup to it. Every command-tier process with a known session goes into `<unit>/s-<session id>`; a helper is a session, so it has its own. The shared bridge stays with the server. `memory.max` is never written; the cgroup records each session's memory and peak tasks, which is what a lower ceiling or a memory choice would be set from.

`pids.max` is `[sessions] tasks`: 10,000 by default, 0 for none. That is about five times what a whole server runs normally and fourteen times a full gate run; the runaway passed it in under a minute. The value is read at every placement, so an edit reaches a session at its next command after the server re-reads its settings. At the ceiling the kernel refuses new processes and threads in that session only, and a tool that calls itself and waits fails at the bottom and unwinds by itself.

**The look.** One thread reads `pids.events` and `pids.current` of each `s-*` cgroup every two seconds. When the refused count rose at two looks in a row and the cgroup is still at nine tenths of its ceiling or more, a loop is pushing against it, and the server writes `cgroup.kill`. It counts the stop before the write, so the result the kill wakes always reads it. A burst refused once that backs off is left alone. Polling costs a few hundred small reads at worst; inotify buys nothing.

**Placement.** The parent creates the cgroup and writes its ceiling when it builds the command, where a failure can be logged; the child writes one byte to `cgroup.procs` before exec. Otherwise the command's first children would be born outside. A child that cannot move in runs unplaced with its score raised and the server logs a warning; the guard never refuses a command. A session id is used as a path only if it is a plain local id. A [plain Linux shell](shell.md#starting-a-plain-shell-on-linux) takes the same priority, limits and placement from its parent over a socket; other marked children apply them between fork and exec.

A cgroup is removed when the session's [runner](controller.md#the-runner) leaves, or by the look once the last process in it has gone. The session's next command makes it again.

## Telling the session

The agent is told once, in what it reads next. The guard keeps, per session cgroup, the counts already told. `toll` compares current counts with the kept ones and moves nothing (a lower count means the cgroup was made again, so it counts from zero); `told` keeps the reading only once the words carrying it are on their way, so a failed send leaves them to the next carrier.

The carriers are things the session is sent anyway: the words stand at the end of the next call's result, or of the last message in the next request that brings any, a job's end notice among them. They never start a turn themselves. A result that names pictures carries none, because the pictures are read out of its JSON. The three sentences are `toll_killed`, `toll_refused` and `toll_stopped` in `crates/server/src/record/text/input.toml`.

One kept count per session, not a difference per job: two jobs running together would each report the same kill, a kill between jobs would be reported by no one, and a job taken over after a restart has no starting count. The cost is that a kill is told at the session's next result or message, not when it happens.

## What a machine has left

`crates/engine/src/room/` looks every 15 seconds, on one thread; every reader takes its last look. It starts no program on a Mac, and on Linux only `nvidia-smi` where there is one; while one that hangs has not ended, no other is started.

- **Memory.** On a Mac the free, file-backed and purgeable pages (`vm.page_free_count`, `vm.page_pageable_external_count`, `vm.page_purgeable_count`), never `kern.memorystatus_level`, which counts what programs hold as free for as long as it could be compressed. On Linux, start from `MemTotal` and `MemAvailable`. In cgroup v2, total cannot exceed any visible `memory.max` above the service, and free cannot exceed that group's remaining room (`memory.max` minus `memory.current`, allowing for reclaimable `inactive_file`). A busy sibling can leave less room at an ancestor even when its limit is higher. Start at the delegated unit, not the server's own leaf, because a chat's commands are its siblings. Without delegation start at the process's own cgroup. This reads limits; it never sets them.
- **A process.** On a Mac its `phys_footprint`, which counts what it holds for the GPU; `ps` leaves that out. On Linux its anonymous and shared memory, not the files it maps.
- **GPU.** On a Mac the registry's figures and which processes sent it work in the last minute. Elsewhere `nvidia-smi`; under WSL it does not say what each process holds, so there a process counts by all that is held on the GPU it uses. A Mac's registry answers in Core Foundation's types, for which the engine uses `core-foundation` directly: it owns and releases them, in place of hand-written unsafe code, and `reqwest` already brings it in.
- **Whose it is.** `RAZOR_SESSION` and `RAZOR_HOME`, from the process or the nearest one above it whose marks name a possible chat and a home with an id in its `server.id`; other marks are passed over. Without `RAZOR_HOME` the home is `.razor` in that process's own `HOME`. macOS hides what its own programs were started with, `/bin/bash` among them, so the server also remembers each command it starts. A command that came in over ssh without a terminal may be an agent's or a person's: it is shown as started over ssh, and [the Mac's guard](#the-mac) never ends it.
- **What is the person's.** On a Mac, a program inside an app (`*.app/Contents/`, in capitals or not) wherever that lies, or in `/Applications`, `~/Applications` or `/System`, and everything under one, a terminal's shells included. That spares an app an agent built or a browser it drives too, because nothing tells those apart. It goes by the program the kernel names for each process up to the server, not by the path that started it, and a process with one above it that cannot be read is left alone. There are two exceptions. A Python built as a framework, as Homebrew's is, runs from a `Python.app` inside itself, which is no app of anyone's. And the command line tools inside `/Applications/Xcode*.app/Contents/Developer` (`usr`, `Toolchains`, `Library/Frameworks`) count as an agent's: with Xcode installed, `make`, `git`, `python3` and the compilers an agent runs are those. What Xcode itself starts still has Xcode above it.

A process is large from 1 GB, or a twentieth of a smaller machine's memory, or a twentieth of the memory of a GPU it uses. The list goes to paired servers in the status they read anyway, with the program's name and never its arguments, which may hold a secret. The server that owns the chat decides what is said of it before it leaves: of a private one `a private chat` and the size, with no process number, time or GPU, and no jobs where `[people]` is set (`crates/server/src/room.rs`). Of another home's job, which may be a private chat's there, a server says the size and the id of the server it belongs to. `razor room` drops it when that server answers too, and otherwise shows an agent this Razor cannot name; without a server's id it came in over ssh. `busiest` has one row for each chat that may be named, and one for what came in over ssh. A private chat, or one of another home, is not in it and has no `cores` anywhere, because those would tell when it works. A chat that an agent was started not to see is told to it as a private one is, also where another server named it. Of a server that no longer answers, `busiest` and every `cores` are dropped. A row is every process that kept a tenth of a core busy since the last look, 15 seconds before, or since it began, added up under the one that did most. What ended between two looks is not in it.

**What an agent is told**, by [the same carriers](#telling-the-session), each once: that the machine is tight, that its own process holds a tenth of the memory, that a process of another chat works on the GPU and holds a twentieth of its memory. A machine is tight with less than a fifth of its memory or a twentieth of its disk left, or a load of four per core; the spell ends only when there is clearly room again (a quarter, 7 %, three). A chat that starts a helper on another machine reads in the answer that that one is tight. A restart forgets who was told.

## The Mac

macOS has no kernel that ends one program when memory runs out: the whole Mac stalls until someone restarts it. So the server ends one process just before (`crates/engine/src/room/runaway.rs`). Once a second it reads the memory left, and all sizes every five seconds, or every second below a quarter.

- **Under a fifth for two seconds**, it ends the process of a known chat that grew most in the last two minutes, from however little, if that is a tenth of the Mac's memory or more.
- **Under 8 %**, with none like that, it ends the largest one of a known chat, however slowly it grew, if it is [large](#what-a-machine-has-left) at all.

- **At a tenth of the memory**, with `[sessions] background` on, it ends any one process of a chat of its own server that is in the background class, however much is left (work from before the setting is not in it, nor is what that starts), and reads all sizes every second for that. A search that filled 141 GB in a loop had each time run until 18 % was left, and the person's screen felt it.

After the first two it waits five seconds for the memory to come back. The chat is told which process, how large it was and how little was left; a chat of another Razor home on the Mac is told through that server's own door. Only the server launchd keeps running guards, and of several the one that holds the lock `~/Library/Caches/razor-memory-guard`; another tries for it every five seconds. `[sessions] memory_guard = false` turns it off for one server, and another server on that Mac then takes it over.

For the flows, `RAZOR_ROOM=<bytes>` makes the machine that size, held only by the commands this server started and what runs under them, with a lock of its own and ten seconds in place of two minutes.

## Restart

The unit keeps `KillMode=process`, so a session's jobs outlive the server in their cgroups, with their ceilings. Before its look starts, the next server takes each surviving cgroup's counts as already told and looked at, so nothing from before is told twice or counts as a fresh refusal. What happened while the server was down is not told.

## Traps

**systemd places the server, not the server itself.** A server that moves itself into a leaf works until its first restart: the old run's cgroups still hold processes and controllers, systemd tries to start the new server in the unit's top cgroup, the kernel refuses, and the unit fails with "Failed to spawn executor: Device or resource busy" every time. With `DelegateSubgroup` the restart comes up and finds its leftovers. A server turns the ceiling on only when it is in `razor-server` and the unit offers both controllers; any other server (a test's, one inside a session's job, an old unit, systemd before 254) keeps the kill order alone and says in its log why the ceiling is off.

**Changing the unit's text needs the unit stopped and empty.** A cgroup cannot both hold processes and hand controllers to its children. So the first start under new text cannot turn counting on while an old server's jobs sit in the unit's top cgroup, and a start under text without the directives silently drops the ceilings of jobs still in session cgroups. The server does not paper over either: moving leftovers would put a live runaway in the one cgroup with no ceiling, and turning counting off at every exit would drop every surviving job's ceiling at each restart. The step is: stop the unit, `systemctl --user kill` it, check it is empty, change the text, start. An update does not rewrite the unit; `razor install` does.

## What it does not catch

- **A runaway that runs out of memory before the ceiling.** Ten thousand tasks of a self-calling Node tool hold about 12 GB, of a Python one 25 to 30 GB. With less to spare, the kernel kills the largest commands first, often other sessions' compilers and tests. The server and bridge live, and every session that lost a process is told, with the most its commands ever held. The same holds for a few hundred middling processes.
- **Work that leaves the cgroup**: anything started through `systemd-run` or `ssh`, or a compile cache running as its own service. Through `systemd-run --scope` it keeps its score; as a systemd service it does not.
- **What the Claude harness starts for itself**: harness tier, unplaced. A resident's watch is a command by score but has no session cgroup.
- **A command started into a full session** is moved in anyway, so the count can stand above the ceiling until those commands end.
- A process can lower its own score again, down to the user manager's floor. This catches accidents, not adversaries.
- On kernels before 6.12 a refusal at an outer limit (the unit's `TasksMax`) is counted in the session that asked, which can be told of its ceiling wrongly. The look's kill is not misled: it also requires nine tenths of the session's own ceiling.
- Linux without a delegated unit: the kill order, no ceiling, no notice.
- On a Mac: a loop of many small processes, and memory that apps fill, not agents. A process of another Razor home that shows neither its own environment nor a parent's, as a command made only of Apple's programs, belongs to nobody it can see and is left alone.

Flow 129 covers the server and another session surviving a memory kill and a fork loop in a throwaway `systemd-run --user` unit, 317 what is shown and told of a machine, and 316 the Mac.
