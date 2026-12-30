# Task System

## Problem

An agent that coordinates work across many projects fragments task visibility. What is overdue anywhere? What is queued for overnight work? What came in yesterday and has not been routed? A database answers these questions, but it brings migrations, IDs and a query layer before it has earned them, and it is something the human cannot open in a text editor to fix.

Once the agent also runs unattended, a second problem appears. It files suggestions of its own faster than anyone reads them, and the human's real backlog disappears under them. In this project agent-filed items reached around 78% of the list.

## Approach

**Plain markdown files hold the tasks, and one CLI is the only parser.** Every other consumer (the web UI, a morning briefing, an agent) calls the CLI with `--json` and uses its output. No consumer reimplements deadline logic or tag parsing, so changing how tasks are read means changing one file.

```markdown
# Project Name

## Tasks
- [ ] Open task with no deadline #next
- [ ] Task with deadline (Apr 15)
- [ ] Task eligible for autonomous work #auto
- [ ] A suggestion the agent filed #agent #wiki-drift
- [x] Completed task ✓
```

Checkbox lines are the only structured data; everything else in the file is ignored. Deadlines sit in a trailing parenthesis, and tags are inline hashtags that the CLI preserves when it rewrites a line. A central registry maps project shorthands to paths, and an inbox file holds captured items until they are routed to a project.

Urgency is never stored. Overdue, today, this week and so on are computed from the deadline and today's date on every read, so there is nothing to keep in sync. Mutations find tasks by case-insensitive substring match rather than by ID. That keeps the CLI quick to use, but it means descriptions within a project need to be distinct.

## Considerations: the agent's pile

An agent-filed item is a **consideration**. It carries a provenance tag (`#agent`), no priority lane and no deadline. It lives in the same file and goes through the same parser as human tasks, but it is computed as a separate set and excluded from the count of items the human is asked to triage:

```python
consideration = bool(tags & {"agent", "consideration"}) and not has_lane and deadline is None
untriaged = not has_lane and not dropped and not consideration and deadline is None
```

That one exclusion took the "you have N things to triage" banner from dozens to a couple. A `promote` command strips `#agent` and turns a consideration into committed work; `drop` dismisses it.

Separating the pile is not enough on its own, because it regenerates every night and an undrained pile is a second graveyard. So each consideration also carries a **category tag**, and the category selects a **handler** that does the work:

| category | handler | runs unattended? |
|---|---|---|
| wiki-drift, optional-cleanup | safe-edit | yes, safe-list only |
| verification | verify | yes, with a trust bar |
| decision, status | decide, surface | no, the human's call |
| investigation | investigate | no, handed to a research agent |
| code | prepare-diff | no, the human reviews the diff |
| uncategorised | review | no, shown to the human |

The map is defined once, in the parser, with a fixed priority when an item has several category tags. The UI only presents the resolved handler and never re-derives it, so a consideration cannot route two ways depending on who is looking. Unknown categories fall back to `review`, which is never run automatically.

### Where the danger is

The first design sent all verification items to a human to be safe. That was too coarse. **The danger is marking something done without doing it, and acting is not dangerous in itself.** A handler may run unattended if and only if it does the verb with inspectable evidence and stops when in doubt. The verify handler finds the primary source and tries to refute the claim, resolves most items itself, and surfaces only the inconclusive ones.

The project's existing `#auto` tag was not reused for this. The overnight worker behind it researches and writes reports, so tagging drift `#auto` would have produced reports about drift instead of fixes.

### The handler contract

1. **Check the premise first.** Before any edit, confirm that what the consideration describes is still true of the current file. If it is not, skip and flag. On the first live drain this caught two items that other work had already made stale.
2. **Safe-list only.** Prose in wiki and docs and additive notes may be edited unattended. Skill code, settings, permissions and anything touching security are surfaced.
3. **One commit per file**, so any change reverts with one command.
4. **Log every action** (edited, verified, skipped, routed) as one JSON line. The UI's review surface reads the same log, and each row shows a copyable revert command. The UI never runs git itself.
5. **Local executes, cloud proposes.** Edits run locally behind the commit lock ([gitlock.md](gitlock.md)). A web-exposed cloud agent runs the same handler as a dry run.

## Discussing a stale item

Backlog items lose their context before their content. A task filed three weeks ago still reads clearly, but nobody remembers why it was filed, what files it points at or whether its premise still holds. Reconstructing that is tedious, so the item sits.

Each item therefore has a **Discuss** button. It opens a fresh agent session in a modal, primed with the item. Before the human types anything, the agent finds the commit that added the line (`git log -S` on a distinctive phrase), opens the files it names and checks whether its premise is still true. It opens with a reorientation, for example: "this was filed by the nightly pass; the file has since been rewritten and the citation is already correct, so the premise is stale."

The conversation should end in a disposition: promote, dismiss, edit, file a follow-up, or record that no change is needed. The agent offers the moves that fit and performs the one chosen. Reconstruction is kept proportionate, so a one-line task gets one `git log` and one file read.

Each discussion is a JSON file in a gitignored directory, and that file is both the pile entry and the priming input. Discussions are deliberately not threads ([threads.md](threads.md)). They are short-lived and scoped to one item, though they can be resumed or moved into a full terminal tab if they grow into real work. They have no archiving or expiry, because nobody knew how they would be used.

## Gotchas

- **Substring matching acts on the first hit.** If two tasks share a word, be more specific in the match string.
- **The registry is gitignored.** Cloud clones and fresh checkouts see only the hub project's own tasks. This is a privacy boundary.
- **A task file in two places is a warning, not a block.** The CLI uses the project-local file and reports `conflict: true`, which the UI shows as a badge.
- **Keep the triage set and the consideration set disjoint in one expression.** If a refactor lets considerations leak back into the untriaged count, the agent's noise refills the human's banner.

## Related

- [decision-desk.md](decision-desk.md): one prepared decision a day, drawn from this pile
- [interactive-artefacts.md](interactive-artefacts.md): reviews of reports arrive as considerations
- [overnight-pipeline.md](overnight-pipeline.md): where considerations are filed and drained
