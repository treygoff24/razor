# Machines that sleep

A Mac's server says on its own server line that it is going to sleep, and its paired servers pass that on, so the phone and other servers stop calling it at once instead of waiting for a read to time out.

## The server (macOS)

`crates/server/src/api/power.rs` registers for system power notices with IOKit, on a thread running its own run loop:

- "Can sleep" is allowed at once.
- "Will sleep" sets `asleep` to now, logs "going to sleep", waits one second for the status streams to send the line, then allows sleep. Nothing waits for the streams to confirm a write: a socket write proves nothing about delivery across the network.
- "Powered on" clears `asleep` and logs "awake".

Every status stream watches `asleep` and sends the home's server line when it changes. The line's `silent` takes the time from it.

### Keeping a Mac on mains power awake

The server starts `/usr/bin/caffeinate -s -w <its own pid>`, which holds the system-sleep assertion until the server exits, however it exits. A server people's phones call is no use asleep. The assertion is held by `caffeinate`, not taken in the server's own process, because Apple marks that assertion type unsupported for other callers. macOS ignores it on battery, so a Mac in a bag still sleeps and says so. If `caffeinate` fails to start or is killed, nothing else changes.

### A sleep notice that is not followed by sleep

A lid closed on mains power while something holds a sleep-preventing assertion (a `caffeinate`, a backup) leaves the Mac in dark wake: working, reachable, and never sent a power-on notice. Without a check the server would say `silent` for hours while the phone was refused. So after the notice a thread sleeps a minute at a time until the flag changes. A minute in which the wall clock moved no more than 65 seconds means the machine ran, so the thread clears the flag and logs "awake; the machine did not sleep". A thread's sleep does not count time the machine is asleep, so real sleep shows as a gap and changes nothing.

### Brief wakes

macOS wakes itself while asleep (Power Nap, maintenance). A short dark wake delivers neither notice, so the Mac stays announced asleep through it and nobody is told to dial it. A dark wake that runs a full minute reads as awake by the rule above; the sleep after it is not announced, and peers learn of it from the read timeout. So does a server started during a dark wake.

## `silent` and `asleep`

`silent` on a server line ("last contact, when unavailable") decides whether to call, and already drives every client's offline display; sleep reuses it. `asleep` says why: true only when the machine itself said it was going to sleep, on its own line and on a paired server's listing of it. It is omitted when false. Without it the apps called every silent machine asleep, including one that crashed or lost its network.

A paired server keeps what a peer says of itself: only a new snapshot or server line from that peer changes it. An agent row the Mac sends in its last second does not mark it answering again.

When the lid closes, every status stream from the Mac, the phone's own and each paired server's, carries the line with `silent`; the paired server re-snapshots its clients, so the phone's stream from it lists the Mac silent too. On waking, a paired server's reader reconnects within its five-second retry and the Mac's first line has `silent` unset.

## The phone

A machine whose own line says it is going to sleep, or that a live home lists silent, shows asleep at once: its status stream stops, it skips the reconnect burst, and a live call on it ends with "The computer went to sleep, so the call ended." It tries again when a live home lists it answering, and on the other triggers in [iroh.md](iroh.md) ("Reconnecting stops"). Being shown asleep gates nothing: any request the person makes still goes out. A peer's word about a machine the phone hears directly is ignored; when the app goes to the background each live home drops back to connecting, so a home's word counts again on return.
