# Residents for the phone: schedules, runs, notes, Run now and threads

What the apps read and do with a resident. Three rules carry it, and
none adds a store:

- **A model run is one heartbeat, schedule or watch input, or one night's
  page, followed to the closure that answers it**: the `TurnEnd` or
  `Withdrawn` that names its entry. The session's summary fold sees
  every entry once, so it keeps recent runs in memory with no scan on
  read. A direct schedule's `ScheduleNote` opens and closes its run
  at the same entry, without starting a turn.
- **A note to the person is a delivery with neither file nor url.**
  The deliveries index, its list, the status stream, paired servers,
  read receipts and push carry notes unchanged; each reader shows one
  with neither as a note.
- **A thread is an ordinary session started as a resident.** Its
  `Start` names the resident, so it opens with that resident's
  identity record, startup files, folder and memory, but has its own
  lines and a fresh context. A schedule marked `fresh` runs in a new
  thread of its own.

## Runs

**Where runs come from.** Folded into the session's summary, in memory.
Folding on read would reparse a day of every resident's lines on each
poll (RULES 10); recording runs as their own entries would say each
turn end twice; an index file per resident could disagree with the
ledger after a crash. An idle home unloads like any session; its
summary stays available from a saved fold, so listing residents never
reads a home session's lines.

- **What closes a model run.** A turn end or withdrawal naming its
  entry, except in a schedule's or watch's own thread: a turn that ends
  there with a job or helper still at work, or ends well with an input
  unanswered, leaves the run open, and the first later end without them
  closes it with that end's state and line. A stopped or refused turn
  closes it at once. A handover's intermediate turn end leaves it open. A turn
  answering several runs closes them all. A turn abandoned on
  error fails every unanswered input, so a waiting schedule can fail
  without having run.
- **When a run starts.** The controller takes held inputs in arrival
  order and runs a heartbeat or schedule alone, so a run starts at the
  first work entry of a turn while its entry is the oldest unanswered
  input. A night starts at its own page; a conversation that opens from a
  page after a restart starts every open run. A run is `running` only while its turn is in progress
  or, in a job thread, while it waits as above, and a schedule that waited behind a conversation never
  shows that conversation as its work.
- **Retention.** Runs opened in the last 24 hours, at most 128 per
  resident, plus the newest run of each name whatever its age, so
  `latest` survives for a weekly job. At most 130 names are kept: the
  heartbeat, the night, 64 schedules and 64 watches. A new name at
  capacity evicts the oldest kept run.

## Fresh runs

A schedule takes `fresh = true` (default false) with its own `model`
and `effort`. The heartbeat always stays home: it wakes the resident's
continuing context, and its skip-when-busy rule only means something in
one session. Fresh periodic work is a schedule.

At the due time, or on Run now, the residents task:

1. creates a thread with `Thread { resident, job: Some(name) }` on
   the schedule's model and effort;
2. names it for the job and due time ("morning · Nov 1, 09:00"), an
   automatic name;
3. appends `Fresh { schedule, due, session }` to the home session,
   synced to disk, which advances the missed-run marker;
4. admits the schedule's input in the thread.

The home's fact comes before the admission, so a crash between them
loses the run rather than repeating it, the scheduler's promise.
Between steps 3 and 4 the row is `starting`; if the input never
arrives, the row is `failed`, "The run's input never reached its
thread.", with `entry` 0.

- **The thread closes when a turn ends with every input answered and
  no background job or working helper left**, not before: closing stops
  both, and the tools tell the agent to end its turn and wait for them.
  Their endings open the next turn as in any session. A failed turn
  waits for them too. A person's Stop, also between turns, or an
  explicit close ends the thread and them at once. Over an answer of
  the person's that no turn has read, Stop ends the run, its jobs
  and its helpers but leaves the thread open, holding the answer. A job that never ends keeps the thread open and the run
  `running`; every `[children] job_wait` the thread gets a turn naming
  the job, to stop it or wait on. An open question to another agent does
  not hold the thread. It stays open no longer than that: on the Claude
  route an open thread keeps a process warm until `sessions.idle` evicts
  it, and job threads, always the newest, would push the person's own
  sessions out. A run that ends by asking a question also closes; the
  answer reopens it. A run resumed after a crash still closes, and a job
  lost or ended while the server was down opens a turn too. Threads from
  Capture, Share and Siri are job threads but no fresh runs: one closes
  at its first answer, over anything it started, unless a question to
  the person is open.
- **What keeps a fresh run's thread open.** Once a person writes to it,
  other than to answer a question, it is an ordinary conversation. A turn
  ended by a plan limit or a refusal does not close it either.
- **Job threads stay out of the plain session list**, so a daily job
  does not bury the person's threads. `GET /v1/sessions?resident=<name>`
  lists them with `job`.
- A job thread sends no finished or failed alert, as its home session
  sends none, and is attributed to its resident in a failed-run notice.
- A closed fresh run's row is read once from its thread and cached
  while the home's runs or `latest` still name it.

## Notes

A top-level session's note to the person is kept as a delivery, then
sent through the `notify` command when one is configured. `notify` runs
detached under a bound of 16 commands shared with `ask`; a failure or
a full bound is logged, and a note never fails for want of a notify
command, since it has reached the inbox. The terminal opens a note by
copying its line. A direct watch or schedule delivery keeps line breaks
within its 2,000-character budget. The push only names the entry; clients
fetch its text with their existing delivery access.

## Run now

`POST /v1/residents/{name}/run/{schedule}` runs the schedule as when
due, through the same function the timer uses, with `due` set to now.
A home schedule waits behind a busy turn; a fresh one starts its
thread. It runs while the resident is paused, since pausing stops
timers, not inputs. It advances the latest-due marker, so an older
overdue occurrence is subsumed; a timer firing at the same moment can
admit both.

## Threads

- **Identity.** The identity file is the home session's, so an edit
  from any thread is the resident's own. The folder is the resident's,
  so memory is the same project's.
- **State note.** The memory module refuses a `state` write from a
  thread: the home session keeps it. At `/done` the thread instead
  sends its home session a note of what happened and what to keep.
- **Names.** A `Name` entry from the rename route pins the name;
  without one, an agent headline that passes the same check names it.
  Schedule names are `automatic` fallbacks. Mail matches the display
  or launch name and refuses ambiguous matches.
- A person's thread gets finished and failed alerts and Live Activities
  like any top-level session.

## Field contract

Times are milliseconds since the epoch, drawn in the device's own
zone. `HH:MM` strings are the server's local time, for labels only.

**`GET /v1/residents`**: one object per configured resident.

- `session`: the resident's name, also its home session's id.
- `person`: the person it belongs to, when set.
- `builtin`: true only for a resident from the shipped starter pack
  with no table in the person's own config.
- `stopped`: true while paused.
- `display_name`, `role`: from its `identity.toml`; empty when absent
  or unparseable.
- `heartbeat`: null, or a timetable entry.
- `schedules`: timetable entries keyed by schedule name. A direct
  schedule has `to: "person"`; `urgent` is present when true.
- `night`: `"HH:MM"`.
- `next`: null, or `[what, at]`, the soonest due time within a week.
- `upcoming`: `[[what, at], …]`, every due time in the next 24 hours,
  soonest first; empty while stopped. Planned times, not promises: a
  busy heartbeat is skipped, times missed while the server was down
  collapse into one run, and a night can wait behind work.
- `runs`: runs opened in the last 24 hours, newest first, at most 128.
- `watches`: the resident's watches ([scripting](../scripting.md)).
- `sky`: present only when the resident's config names a `sky` file:
  `[{day, n}, …]`, oldest first, the commitments closed each day; the
  phone draws a star per day. The file is the resident's own JSON,
  read at most 64 KiB per poll. A missing, oversized or malformed file
  leaves `sky` out silently, since a resident's config has no place for
  warnings. `day` is not checked as a date.

A **timetable entry**: `at` (`["HH:MM", …]`), `days` (`["mon", …]`,
empty for every day), `deliver` (`"none"`, `"ask"` or `"notify"`),
`does` (the first sentence of its text, at most 200 characters),
`fresh` (always false for the heartbeat), `latest` (null or its newest
run, whatever its age).

A **run**:

- `session`: the home session or a fresh run's thread.
- `entry`: the entry that opened it.
- `start`: the first work entry of the turn that took it; null until
  it starts, and for a run that never ran.
- `closed`: the turn end or withdrawal; null while open. For a direct
  schedule, it is the same as `entry`.
- `at`: when it was admitted, not when work started.
- `what`: `"heartbeat"`, the schedule's name or `"night"`, as in
  `next` and `upcoming`, or a watch's name.
- `due`: the schedule's due time (for Run now, when asked); `at` for
  the others.
- `state`: `starting`, `waiting`, `running`, `interrupted` (open while
  its session's interrupted flag is set), `ok`, `failed` or `stopped`
  (a withdrawal).
- `ended`: when its closing entry was recorded; minus `at`, it
  includes any wait.
- `line`: the first line, at most 200 characters, of the last note or
  question it sent, else of its last reply; empty while open.
- `error`: a failed run's turn-end sentence.

To show what a run did, read
`GET /v1/sessions/{session}/entries?before={closed+1}&limit={closed-start+1}`,
paging back when the range exceeds a page, plus `entry` alone when it
precedes `start`. While a run is open, read back from the newest entry
or attach to the stream.

**`POST /v1/residents/{name}/run/{schedule}`** returns `{"entry": n}`:
the input admitted at home, the `Fresh` entry for a fresh schedule,
or the `ScheduleNote` entry for a direct schedule.
404 for an unknown resident; 400, "Resident <name> has no schedule
<name>.", for an unknown schedule.

**Notes** are `GET /v1/deliveries` rows with neither `file` nor `url`.
`line` is the note's first non-empty line, at most 2,000 characters;
the whole text is the `text` of the `message` call at the row's entry.
A note's push has the kind `notify`, any other delivery's `delivery`.

**Threads.**

- Create: `POST /v1/sessions {"resident", "model"?, "effort"?,
  "request"?}` returns `{session, name}`; an unknown resident is 404.
- List: `GET /v1/sessions` rows carry `resident` on a thread and
  `resident_project` on a thread in a project. Job threads are left
  out; `?resident=<name>` lists that resident's threads with its job
  threads, each carrying `job`; `&jobs=false` leaves them out, and
  `limit` counts only what is returned.
- Rename: `PUT /v1/sessions/{id}/name`, the name as the body text,
  returns `{}`. Top-level sessions only; one line of 1 to 64
  characters. A paired server forwards it like any session route.
