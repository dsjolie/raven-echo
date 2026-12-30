# Threads: The Durable Unit of Agent Work

## Problem

Agent sessions start with no memory of the last one, and much real work outlives a session. A refactor, a design or an investigation spans many sessions, sometimes weeks and several machines. A task is too small to hold it and a project too coarse, so without a home for this middle unit its history scatters and every resume means re-explaining. Scheduled jobs and other machines also need something stable to message, and sessions and terminal tabs are not stable.

Raven makes the unit explicit as a **thread**: a labeled markdown file (`in_progress/<label>.md`) holding durable working state. Sessions save into it and restore from it, session history is recorded against it, and messages are addressed to it.

## Save and restore

Two skills bracket every session. **Reflect** writes or updates the thread at the end: what's in progress, decisions, files touched, next steps, open questions. **Continue** finds the most recent thread at the start (or shows a digest if nothing is recent), records the resume, and presents the state.

**The key is a human-chosen label** such as `memory-architecture`, suggested by the agent and overridable. A label is readable in a directory listing and stable across machines, which a session ID is not. Two rules keep it honest. **Update, don't duplicate**, so there is one canonical record per topic. **Present, don't execute**, because time has passed and the planned next step may be stale. Bookkeeping must be its own numbered step ahead of the payoff: an early version made session-linking the last sub-point of writing, and it got skipped.

**Record whose words a reason is.** Reflect writes from the whole session, the agent's own replies included, and the most quotable account of why the human decided something is often the agent's synthesis. Written into a thread or memory line as the human's reason, it becomes a fact about the human that every later trim preserves. Quote the human's words, or mark an interpretation as one. The same holds for approval: "approved" covers only what the human was shown, so before writing it, put the time of the act beside the human's turn and check that the approved text was on screen. A rule recorded stricter than the decision ("never" where the human said "generally not") is the same slip.

## Session records across machines

Recording "which sessions worked on this" in the thread file turns every session start into a git conflict once the repo is cloned on several machines. Content and records have different writers: content is edited deliberately, records are appended mechanically by whichever machine ran the session. **Separate them by writer.** Records go in per-machine sidecars, `in_progress/machines/<clone>/<label>.md`, each clone appending only to its own, which removes the conflict class without locking:

```
## Sessions
- `<full-uuid>` — 2026-05-28 — fixed the lock race, added the nudge hook
- `<full-uuid>` — 2026-05-24 — _resumed_
```

A checked-in map gives each hostname a durable clone name, falling back to the raw hostname so a new machine works at once. A CLI links sessions idempotently (a bare link writes `_resumed_`, which reflect later upgrades), aggregates every machine's sidecar into one fleet-wide overview, and backfills older threads from transcripts, marking those entries `_backfill_` so a reconstruction is never mistaken for a summary the agent wrote. **Every write re-sorts the block newest-first**, because auto-resume reads the first entry and an out-of-order date would make it resume the wrong session.

## Long-running threads: head and log

A coordinator thread, the standing state of a persistent scheduled session, never closes. It grows until it exceeds what the agent's read tool takes in one pass, and then resuming means reading a novel. **Split it into a head and a log.** The head (`## Standing carries`, `## Open decisions`) is maintained in place and never archived. The log is dated, append-only entries between HTML-comment fences. An `archive` command rolls the oldest increments out when the file exceeds a character budget, always keeping a few recent ones. It is **self-deciding and idempotent**, so the end-of-session routine calls it every time and nobody decides when archiving is due. With no fences it refuses to guess structure from headings, because a wrong guess would destroy operational state.

## Routing: messages go to threads

A cron job prompting tonight's pipeline or a session on another machine handing over a finding can't address a tab name, which breaks when the tab is renamed, closed or not yet started. **The thread is the routing unit.** Tabs carry a `thread` property, the scheduler targets threads, and a `launch-thread` action starts a session bound to one. A thread is not tied to one agent runtime: links carry an agent prefix, and a new terminal opened from a tab can continue that tab's thread in whichever runtime is picked ([cross-agent-support.md](cross-agent-support.md)).

**Files carry content; injection carries doorbells.** An event is appended to a durable per-thread log, and only if a session is live there is a short doorbell injected: "you have an event, read the log at <absolute path>". The message survives whether or not anyone is home.

```
POST /api/event {thread, source, ...}  →  append, doorbell if live, return {ok, delivered}
raven-ui event --thread <label> --message "..." [--host <peer>] [--file <path>]
```

Cross-machine messaging is the same endpoint on the peer's VPN address, with no broker. An endpoint like this belongs on a private network only. The server checks a few seconds later that the whole injected prompt appears in the submission log, and logs misses for review without filing them as tasks. Scheduled launches skip a thread that already has a live session, and manual launches don't.

**Several sessions can share a thread**, often in different runtimes, and talk to each other through it. The router drops the sender's own tab, can be told which runtime to ring (`--to-agent`), and logs every route with sender, recipient and whether it was delivered. A session alone on its thread that messages the thread now gets `delivered: false` instead of a doorbell to itself.

**Never type into a tab that is waiting at a prompt.** A doorbell is keystrokes, and keystrokes mean different things in different states. Typed into an approval prompt, they can answer it. The router holds the doorbell (`delivered: false`, `held`) when the tab is known to be at a prompt, and neither queues nor retries. Prompt state comes from the runtime's own signal where it gives one (an escape sequence, a window-title marker), and a flag set by a signal is cleared only by the signal, because an arrow key inside a dialog is not an answer and a focus report is not input. The cost of that rule is an open one: when a runtime repeats its "waiting" title after the prompt has closed, the flag sticks and doorbells are held for nothing. For the added runtimes, delivery is confirmed from the tab's own transcript, compared with whitespace collapsed and non-ASCII characters removed, since one of them drops characters such as dashes. A route record says the keys were sent; only the receiver's transcript says what they did.

**Events are requests, not authorizations.** A thread says in its file how it handles events, and the receiving session verifies claims and makes its own decision before changing anything real. Across machines, the sender's context and the receiver's reality can differ.

## Gotchas

- **No live session is the normal case across machines**, so "deliver if live" quietly becomes "deliver never" unless something drains the log. Raven chose **pull-on-wake**: threads that expect answers read their own event log at start. Replaying events into the next session was considered and rejected. For senders, `delivered: false` means the event is read only if the receiver pulls, so anything that matters goes to a human in the same turn.
- **Log before delivering**, so a crash mid-delivery loses nothing.
- **Each TUI submits injected text its own way.** One runtime left a typed doorbell sitting in its composer unless the carriage return came seconds later; wrapping the text in bracketed paste made it submit at once.
- **Doorbell paths must be absolute.** A relative path sent to a session in another repo made it conclude the event didn't exist.
- **Discoverability is the adoption barrier.** A session that wanted to message a thread tried three other messaging-shaped facilities first. Document the verb wherever an agent might look, and say in the other facilities' docs what they are not for.
- **Don't merge sidecars back** into the thread file, and let threads accumulate. Closing one is a deliberate act.

## Related

- [overnight-pipeline.md](overnight-pipeline.md): the scheduler and the nightly thread.
- [machine-fleet.md](machine-fleet.md): clone identity and the VPN channel events use.
- [decision-desk.md](decision-desk.md): a thread that pulls late answers from its event log.
- [web-workspace.md](web-workspace.md): the terminals that carry thread bindings.
