# Decision Desk: One Prepared Decision a Day

> **Status as of 2026-12-02 (third review):** a standing practice, judged by whether each night's new items get answered, either taken or closed with a reason. If they start going unanswered, the practice has failed. Next review in early January.

## Problem

An agent system that runs every day produces a backlog faster than a person can work through it: human tasks, agent-filed considerations ([task-system.md](task-system.md)), open questions from past sessions and standing asks. After a few months the pile here held nearly three hundred items. A diagnosis of why it cost so much attention found four causes:

1. One list holds four kinds of item.
2. Asks reach the human as histories ("here is what happened, what do you think?") rather than as finished recommendations.
3. Silence has no meaning. An unanswered ask might be a no, a not-now, or unseen.
4. Answers do not reliably come back as action.

Restructuring the task system would address only the first cause, and it is expensive to undo.

## Approach

Before changing any structure, run a cheap experiment: a standing thread that turns the pile into **one well-prepared decision per evening**, answered with a click.

**The suggestion is completed staff work.** It says what happens on yes, why this is the recommendation, which items it retires and whether it can be undone. The human should not need to open anything to decide.

**One suggestion bundles a class.** The pile grows every night, so settling one item a day never catches up. A suggestion may cover many items of the same kind, such as "apply these 28 wiki-drift fixes", if a single yes settles all of them. Recommending that stale items be abandoned is also legitimate, and it lets the record tell stopping apart from finishing.

**There are two buttons and a third answer.**

- **Do it.** Execute the suggestion, adjusted by an optional comment, then commit exactly the files that decision touched. Nothing is pushed.
- **Drop it.** Reject the suggestion. The items it bundled stay where they are, and the framing goes on a list of dropped framings that is not offered again in that form.
- **Silence.** Not today. The suggestion may come back later, and on its third showing it has to say that it is a repeat.

Every so often the desk offers something that is the human's to shape, such as a design choice, so the channel does not become chores only. **A judgment on the human's own writing is one decision per showing, never a bundle**, and the popup quotes the passage as it reads now so the yes applies to exact text.

## The outcome so far

The first review, after two weeks, kept the desk: it had halved the pile, was answered ten times in twelve, and made the contemplated restructuring of the task system unnecessary. A second review kept it but changed the measure to the status line's, because the classes one yes can sweep had been used up and much of what remained was the human's own work.

A third review kept it as it runs and found one class piling up: decisions that only the agents are waiting on. The evenings had gone to other kinds of item, and no suggestion had offered to settle decisions by their defaults for over a month. **Once a week the suggestion is a default-answer sweep**: agent-facing decisions listed with each one's default stated, settled by one yes. The human's own writing, credential rotations and real design choices stay out of it.

## Implementation

A scheduled job starts the desk session each evening and has it raise a decision modal. A click is appended to the thread's event log ([threads.md](threads.md)) before delivery is attempted, so an answer given after the session has ended is handled first by the next run. Because that channel is unauthenticated inside the private network, the thread acts only on its own suggestion, matched by id, and only as that suggestion described.

## Gotchas

- **Re-check every premise at execution time.** In the first batch about a quarter of the items had wrong premises: already satisfied, partly done, or claiming something existed nowhere when it did. The desk's own wording counts too. Read each executing agent's changes against the popup and revert anything it did not describe.
- **An existence check tells you little about a web-sourced claim.** Of 21 agent-written wiki claims checked in one run, every source existed. The errors were in the reading, such as a mechanism stated backwards, and only reading the source against the sentence found them.
- **A tool's success message is a claim.** The task CLI occasionally printed success without saving, and since one verb is a toggle a blind retry could re-open an item. Re-list and retry only what is missing; the CLI now reads each save back before reporting success.
- **Accepted does not mean executable.** The agent runtime's safety classifier refused edits to the guard hook ([hook-system.md](hook-system.md)) and a bulk deletion when no one was present to approve them, although a click had authorised both. Such changes are now framed as "prepare and test tonight; the human installs or runs one script".
- **Spell out the value and the cost.** A code suggestion that went unanswered was taken when shown again with each item's gain stated in the human's terms. A later comment added the other half: say what each change costs in complexity and how often the failure it guards against has actually happened.
- **Before reading a silence as a no, check that there was a run.** Each run first checks that yesterday's suggestion file exists.

## Related

- [task-system.md](task-system.md): the pile and its handlers
- [interactive-artefacts.md](interactive-artefacts.md): the same answer channel used inside reports
- [threads.md](threads.md): standing threads and durable events
