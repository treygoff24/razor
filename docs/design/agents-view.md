# The agents view

The terminal's list beside a session, in the instrument-panel look of the full-screen overview: a compact header, each top-level group as a framed panel in its own colour, each agent on two rows with a small gauge of its last hour. The source checkout's `DESIGN.md` holds its colours and shapes. Groups are defined in the server's saved views and resolved by the server; the list resolves nothing of its own.

## Layout and rows

The column is the panel's deep navy with no outer border; its right edge is the drag handle.

- **Header**: four rows in a framed box. Top edge: `RAZOR` and `AGENTS · <view>` tabs at the left, `‹ F2  ⤢ F3` with their effective keys at the right (a click on `‹` closes the list, on `⤢` opens the overview). Inside: the clock, weekday and date, seconds with motion on, the census by state (`◆4 ▲2 ●14 ○10`) and the counts bar; ` ◆ N NEED YOU ` on amber while anything needs the person, a helper's or a resident's question too. Parts that do not fit drop from the right: the bar, the census, then the tag's words.
- Then the servers line, the residents panel (see [A resident's threads](#a-residents-threads)), and `+ New agent`.
- **A top-level group** is a framed panel in its group colour: the number tab (the key 1 to 9 that jumps to it), the name tab, ` ◆ N ` while its agents need the person, its agent count, and an index on its foot. Folded, it is one top line with its census and `N AGENTS ▸`.
- **A subgroup** (depth 1 or 2) is a heading row inside its group's frame: fold mark, name in capitals, a rule, its census. A folded subgroup is its heading alone.
- **An agent** is two rows. Name row: state mark (`◆` asks, `▲` error, `●` working, `○` idle), name, its headline in dim italics, and at the right an `ASKS`, `ERROR` or `REFUSED` chip (`STUCK` on a row of a server before 2.0) (or its folded helpers' marks) and its age. Status row: `↳` and what it is doing (its question, its error, its latest words, else its call or "thinking", or "closing after this turn"), or while idle `↺` and what it waits on, else its last reply, its headline or "No reply yet", with the last eight five-minute bars of its hour of calls at the right. The row's ground follows its state.
- **Helpers** branch under their root, one row each with a state mark (`◐` working, `◆` waiting on the person or for its merge, `▲` failed, `✓` finished) and their state in words. A parent's finished helpers past its newest three fold into `✓ N done`. A folded parent's helper marks take the space after the parent's name, with room for at least one mark even if the name clips.
- **The addressed session** has its name row as a solid cyan bar with `▶`, and a cyan `▶` on the frame's right side. The keyboard selection is a cyan `❯` in the margin, or a cyan fold mark on a heading.
- **The last row** names the bound keys, a pair at a time, each pair drawn whole or not at all. Of two actions for the same thing it names the loop's when bound. While the composer has the keys and a key gives them to the list, it says so (`Shift-Tab or Left to choose an agent`); while the addressed agent is scrolled out of sight it says `▲ talking to <name>` or `▼ talking to <name>`.

Counts include every listed descendant, folded rows too, and exclude settled helpers: roots count as agents, descendants as helpers. A parent group sums its own rows and every child group without counting NEEDS YOU or PINNED copies twice.

NEEDS YOU and PINNED are drawn as panels without a number. Empty groups, including a parent with nothing anywhere below it, are hidden. Loading and unavailable views each get one plain line. The terminal omits Earlier; Go to searches closed conversations by their words.

At wide sizes the list starts at a third of the screen, between 32 and 64 columns. Dragging its edge or `<` and `>` (four columns a step) sets its width, at least 32 and leaving the session 40; the home's `list-width` keeps it. Below 80 columns the list or the session fills the screen, whichever has the keys. Names clip by terminal-cell width; the headline drops before the name.

## The residents section

The server puts a built-in `residents` section before the others. Each home is a depth-zero row; its live helpers and the open threads a person spoke in follow at greater depths, including helpers on a directly paired server. A thread uses its resident as its display parent without changing recorded parentage or routing. Finished runs and helpers leave the section and go into no folder group or Earlier; an active descendant of a completed helper hangs under the next visible ancestor. A fresh run nobody spoke in stays out.

## A resident's threads

A thread is an ordinary session started as a resident ([residents-api.md](residents-api.md)).

```
╭─ RESIDENTS ◤─┴──── 1 RESIDENT · NEXT 03:00 ┴╮
│ ▾ ○ ember                      night 03:00  │
│   + New thread                              │
│ ▌  └ ○ tc-five  idle                        │
╰─╱╱╱╱╱╱──────────────────────────────────────╯
```

- **Rows.** The panel starts folded to its top line. A resident's row folds like a parent's; a folded block hiding the addressed thread tints the resident's row. Under it sit "+ New thread", then its threads as one-line helper-style rows, so selection, click, Enter and the addressed tint work unchanged.
- **Which threads.** A resident's open threads with a person's input in them, live or not, most recently active first. A thread the person closes goes to Earlier; an idle close is not the person's, so its thread stays. A new thread appears once the person's first input lands. A group that names an open thread by its own session id holds it instead, alone like any root; folder and repository matches never move a thread, since a resident's threads span many folders.
- **After a restart.** At start the controller reads, in the background and without starting any session task, the summaries of roots whose records changed in the last twelve hours, of older ones that may still be unread and changed or were looked at in the last seven days, and of each resident's twelve most recently changed threads, whatever their age (`Controller::seed_rows`), plus every pinned root. So the list after a restart holds what the layout shows with no client asking.
- **Starting one.** Enter or a click on "+ New thread", `n` with a resident or anything under it selected (`list.thread`), or `/thread [resident]` aims the composer at a new thread ("New thread with ember"). As with a new agent, the first message makes the session (`POST /v1/sessions` with `resident`, through `?server=` for a paired resident), so an abandoned aim leaves nothing. `/thread` with no name uses the selected row's resident while the list has the keys, else the addressed session's. The server takes the folder from the resident and names the thread `<resident>-<adjective>-<noun>` from the new id's word name; as in any root, the first words of the person's first input and then its headline take that name's place, and a rename outranks them; a fresh run's thread is renamed `<schedule> · <date>` at once.

A voice note as a thread's first message is made on the resident's own server by the same route as typed words.

## Shared groups and filing an agent

One saved `Views` definition belongs to the server named by `[server] shared`. Other servers forward GET and PUT to it once and resolve the definitions against their local and directly paired agents. A device enrolled for a person reads and writes that person's own on the server it is enrolled with, never forwarded. The version check stops one editor overwriting another's save. A stored definition is at most 256 KiB and a layout 8 MiB; layouts publish at most once a second.

Groups nest three levels (depths 0 to 2); a fourth is refused, and stable ids are assigned where missing and must be unique at every level. Depth lives in `Section.depth`, so no group path goes on a session or its record. An empty parent stays while anything below it has agents. Stable ids keep folds through renames; a fold closes the whole subtree.

`/group Venture / Project / Sub-project` files the addressed root into that existing group in the selected view; `/group` alone shows its current group. A helper files its root; a resident's thread, or a helper under one, files the thread, never the resident. The command removes that root's session match elsewhere in the view, adds an exact session match at the destination and saves with the original version. It creates no groups and retries no conflict; an unknown or ambiguous path is refused, pointing to `/views`, the editor for names, colours, matches and order.

Matches rank session, then folder, then repository; ties go to the first group depth-first. NEEDS YOU, PINNED and Everything else keep their partition and order. When Everything else is grouped by state, it has no Asking group: NEEDS YOU, on top, is those agents' one place, with their helpers, where otherwise it is a flat copy of rows listed in their own groups. Readers that skip NEEDS YOU as a copy (the overview, the census, the NEED YOU count, the project order) skip only rows another section lists.

Closed roots go to Earlier at once, except a root closed before anyone spoke in it, which Earlier leaves out; unread deliveries stay in the inbox. Settled children leave and their children become roots.

A helper leaves the list once its report reaches its parent if it is done without a report (its card says "stopped by its parent"), or finished with nothing on a branch to merge; one whose report is partial or blocked stays. Continuing it brings it back; only settlement ends continuation. This reads the parent's recorded report, never git or files. An unsettled helper that would be hidden stays while a helper below it is listed. A finished remote helper with branch work stays listed on its parent's server, which owns those facts.

### Smart sort

In the view named `Auto`, `wake` names a configured resident and opts it into sorting new roots; absent is off, and in any other view it does nothing. A group's `why` (at most 200 bytes, one line) explains it in the layout. The once-a-second resolver hands its snapshot to the residents without waiting: one delivery task batches new depth-zero Everything else rows into a single `smart-sort` program input, and a newer snapshot replaces an admission still waiting for queue space. Only admitted roots count as sorted, remembered for the process's life, so a restart can wake again. A blocked resident never stalls layout publishing. Children, private roots, Earlier roots and residents never wake it, and no model turn polls. How the resident sorts, and keeping the person's edits, are its own instructions in the pack.

## Opening

The right pane shows only the addressed session. A click or Enter on an agent switches to it through the guarded focus path, which saves the old draft and refuses while a note or input is pending; nothing else changes the shown session: hovering or resting the selection on a row does nothing. A click leaves the list open beside it; Enter closes the list. The terminal asks the emulator only for presses, drags and the wheel, not pointer motion.

- **Closing.** F2 opens the list with the keys, and closes an open list from either side, as `/agents` does. The `‹` on the header closes it by click.
- **The arrows.** From the composer, Left at the start of a line opens the list with the composer keeping the keys, and on a helper goes to its parent instead; a second Left opens the overview, as the first does below 80 columns; Right at the end of the draft closes the list. The prefix's `h` gives the list the keys.
- **In the list.** j/k and Up/Down move the selection only. Space folds the selected heading or parent. h/Left moves to the parent or containing heading; l/Right enters a heading or its first child. Enter opens an agent or folds a heading. 1 to 9 select the first agent of that numbered group. Helpers are reached by moving to them, or by Ctrl-N and Ctrl-P in the parent's conversation, which select their cards. Escape gives the keys back to the composer, closing an opened question's options, and never stops an agent.
- **Prefix moves.** The prefix (backtick or Ctrl-B) arms only while the draft is empty, so a backtick among words is typed; pressed twice it sends its own key. It takes one action and disarms; Escape cancels it, and a key with no prefix action is discarded with a line saying `/keys` lists the actions, never sent or typed. Prefix n/p open the next or previous root in the same project, in the list's order across every heading (closed sessions and NEEDS YOU copies excluded), stopping at the ends; j/k the next or previous project's first root; Shift-1..9 the Nth project; 1..9 the Nth root of this project. A project is `AgentView.project`; helpers use their root's. Prefix n/p leave the keys in the composer; prefix h enters the list and prefix l leaves it.

### The keyboard loop

The shipped keys suit Vim, tmux and Herdr habits. A second loop, for staying on the keyboard with the list open, is a set of actions of its own, unbound by default ([Moving between agents](../configuration.md#moving-between-agents) binds them to the keys named here):

- `line_start.choose` (Left at the start of a line): to a helper's parent, else to the list, opened if closed, with the addressed agent selected and the list taking the keys. `composer.switch` (Shift-Tab) does the same from anywhere in a draft and, from the list, gives the keys back to the conversation; it types nothing, and takes its key only while nothing is being browsed, so Shift-Tab still steps back once Tab has started browsing. None of these touches the draft.
- `list.previous_agent` / `list.next_agent` (Up/k, Down/j) stop on top-level agents, residents, threads, headings and the `+` rows, and pass over helpers and `✓ N done` lines; a helper under NEEDS YOU stays a stop.
- `list.beside` (Enter, l/Right) opens the selected agent beside the list with its composer taking the keys, or folds a selected heading.
- `list.overview` (h/Left) opens the overview and does nothing in it, so Left twice from a session still reaches the overview.

## The last reply

The session's summary keeps a bounded first sentence of the latest reply as `AgentView.last_reply`: non-empty lines joined with " · " so a heading does not run into the sentence under it, whitespace collapsed, cut at the first sentence-ending punctuation followed by whitespace or the end, at most 512 bytes. It is a display excerpt, so an abbreviation may end it early. It is folded from the session's lines, and peer streams carry it; no transcript fetch or model call is needed. Questions, interruptions and errors take precedence over it on the status row.

Agents are asked, in the shared profile text, for a headline of five words or fewer at the start and whenever the goal changes. The server keeps it whole.

## Configurable terminal keys

`[ui.keys.<context>]` maps action names to arrays of keys, for example `[ui.keys.global] prefix = ["Ctrl-A"]`. A missing name keeps the shipped default; `[]` unbinds. The catalogue `crates/terminal/src/data/keys.toml` owns names, contexts, defaults and descriptions, and is parsed by the same parser as personal overrides. `/keys` lists every action, its context and its effective keys, unbound ones included.

- Every keyboard command goes through the catalogue; printable text and bracketed paste stay input. A key has an action only where that action is available in the active context, and modal and question precedence stays explicit.
- Bindings compile into native key events once per change of `ui.keys`, never per keypress. An invalid name or chord, or one chord bound to two actions in one context, is a config error shown in the terminal, and the last valid bindings stay. Separate contexts may reuse keys. At most eight keys per action.
- On-screen hints, quit hints included, use effective bindings; no hard-coded F2, Ctrl-S or Enter hint survives a remap.
- An action under the prefix runs only if the draft is still empty at its second key, and only where its own context would take it; a paste or quote into the draft ends browsing, as typing does.
- The person's editor runs from `$VISUAL`, else `$EDITOR`, else `vi`, split by `shlex` into one argv, which decides both the program and vi's `-R`; a shell's own word splitting would hide the program from that check.

## Layout server identity

Layouts need only server identity and the configured resident home ids, so they skip calendars and load: one `identity` derives id, label, machine and realm for layouts and full status alike, and each configured home is added with no wakes or runs. A configured home with no agent row never appears.

