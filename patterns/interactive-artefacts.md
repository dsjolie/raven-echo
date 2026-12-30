# Interactive Artefacts: Reports That Collect Their Own Review

## Problem

An agent that writes HTML reports, such as design docs, research summaries and comparisons, creates a review problem. The human reads the report in a browser, forms decisions and objections, and then has to transcribe them into a chat message or a task, away from the passages they refer to. Feedback arrives incomplete, late or not at all. A long agent task has the mirror problem: while it works for an hour, the human can see progress only by asking.

## Approach

The artefact itself is the interface, and everything it collects persists to plain files beside it. Three mechanisms share that idea.

### Annotation layer

Reports carry small declarative markup at decision points. One script tag, loaded from a relative URL, turns that markup into widgets:

```html
<h2>Storage layout</h2>            <!-- auto-anchored from its text -->
<div data-choice="storage" data-options="sidecar|central-db"></div>
<script src="/artefact.js"></script>  <!-- relative URL, never a host -->
```

Choices render as clickable options, and anchored sections get comment affordances. Each click or comment is saved at once to a sidecar file, `<stem>.annotations.json`, next to the artefact. **The sidecar holds the latest state, not a history of clicks**, because its reader is an agent asking what the reviewer currently wants. Changing a choice overwrites it and deleting a comment removes it.

A **Submit review** button bundles everything unsent into one consideration ([task-system.md](task-system.md)) for an apply-feedback handler. Choices are decisions to propagate, and comments are edits to make or questions to raise. Filing one item per review rather than one per annotation keeps the queue readable and keeps the review together as a unit.

Ownership follows the filesystem. The owning project is found by longest-prefix match of the artefact's path against registered project roots, so feedback lands in the project that produced the document.

Headings are anchored automatically and the server injects the script when it serves any registered HTML document. As a result **old reports become commentable without being regenerated**. Prose review also needs comments on a sentence, so any selected text can be commented on. The selection is stored inside the comment as leading `> ` quote lines and re-attached on load by finding the quote in the page. The quote survives regeneration of the document as long as the sentence does.

### Worklogs

A long task appends events to a JSONL file through a CLI, which works locally with no server running. Events have the shape `{ts, type: meta|step|note|result|error|final, title, md, img}`. A generic viewer polls the file every couple of seconds and renders a live timeline, screenshots included. When the task ends, a finalize step renders the log into a static HTML report with per-step anchors and the annotation script, so a finished worklog is itself an interactive artefact.

**The log is JSONL plus a generic renderer. Never append to HTML.** HTML is a render target and should not be used to store data.

### Project map

The timeline records what happened. A `map` event in the same file records where things stand: the parts the work breaks into, each with a status (`done`, `in_progress`, `not_started`, or `stuck` with what it is waiting on) and the evidence files it is judged by. Evidence is files rather than git, because work in progress often sits in uncommitted or untracked files. Each source is stamped by size and content hash, since sync clients rewrite modification times.

A read-only subagent draws the map. Each call first re-stamps the sources and appends nothing if none have changed, which is the usual case. Between redraws the main session tags its steps with a part and a status, and turns each new request from the user into a part straight away. Otherwise a new request does not show on the map until the next redraw. The viewer turns its header amber after eight untagged events.

**The map reports and never steers.** Its suggested next step and open decisions are only suggestions, and the main session acts within what it was already authorised to do. The design was adapted from a published agent workflow, and that workflow's autonomy rules (follow the map's next step, act on unanswered defaults) were deliberately left out.

## Gotchas

- **Use relative URLs only.** Artefacts are served from the same origin as the API, so the script works unchanged when the workspace is opened from another machine. A hard-coded host breaks exactly that case. Opened as `file://`, the report falls back to static HTML.
- **Write the sidecar atomically, with a short retry.** Sync clients briefly lock freshly written files, so the atomic rename retries on permission errors.
- **The agent pulls reviews in its own time.** Submitting a review files the consideration and stops, and the agent's normal queue cadence picks it up. A conversation about an item right now is a separate mechanism, the Discuss button in [task-system.md](task-system.md).
- **Polling is enough for worklogs.** A two-second poll that stops at the `final` event is simpler than managing a WebSocket and is live enough for a person watching.
- **Run something real through it early.** The first genuine long task and the first real review both showed adjustments that design review had missed.
- **The same answer channel works outside documents.** A notification modal can carry a thread id with a comment field and decision buttons, and a click goes to the thread's event log just as a review would. See [decision-desk.md](decision-desk.md).
- **Review an edit as a diff.** For prose revisions, a sentence-aligned side-by-side diff with Keep, Revert or Discuss on each change works better than comments on the finished text. It is an ordinary interactive report, so the choices persist the same way. See the clarity pass in [capabilities.md](capabilities.md).

## Related

- [task-system.md](task-system.md): considerations and their handlers
- [web-workspace.md](web-workspace.md): the reader and notification modals
- [decision-desk.md](decision-desk.md): one prepared decision a day
