# Instrument Trust: Making an Agent's Own Checks Falsifiable

## Problem

A system that runs unattended reports on itself. The nightly pipeline says the merge was clean, the audit says settings are unchanged, the coverage script says 16 of 17 screens pass. Those reports are all that stands between an autonomous loop and silent drift, and they have a failure mode that ordinary bugs do not.

**A check that did not run is indistinguishable from one that passed.** Both produce a clean report. Nothing in the output separates "I verified this and it is fine" from "the instrument was off, the scope was empty, or the command never ran".

## Approach

Treat every self-report as a claim that carries its evidence, and design each instrument so that not running produces a visibly different artefact from running and passing. The portable check, before writing any clean result:

> **About to report a clean result or an absence of problems: ask what would look different if the check had not run at all.** If the answer is "nothing", the result is not evidence, and the first job is to establish that the instrument was live.

Its companion for stated values:

> **About to state a date, version, count or size: name the command that produced it in this pass, or leave the value out.** The omission clause matters most, because a rule that only says "use git for dates" still allows fabrication whenever the command is skipped.

Make the evidence marker mandatory on every value. When it is optional, an unmarked value cannot be told apart from a measured one.

**Naming the command is necessary but not sufficient.** A cloud agent kept stating wiki "last edited" dates that did not match the local `git log`, and the wrong dates on a given night shared one value. It was first diagnosed as fabrication. In fact the agent's checkout was a shallow clone, where `git log -1 -- <path>` returns the graft boundary's date for every file not touched inside the window. The agent ran the right command and copied its output faithfully, so requiring pasted command output would only have given the wrong dates stronger provenance. A marker shows that something was measured. Whether the measurement could be right depends on what it ran against.

## The family

Each member gives the tell and the rule.

- **Disabled instrument.** A guardrail hook was switched off for days, and nightly reports recorded "zero guard bounces" as a property of the night. A check that can be disabled must put its live mode in the report header.
- **Incomplete scope.** A coverage script reported 16/17 against a hand-written list that had never gained the newest screens. A permissions audit read settings files but missed an environment variable, set by a launcher, that changed the session's tools. Derive scope from the ground truth, read live environment as well as declared config, and print which items were covered rather than how many.
- **Searches that cannot find the thing.** A glob for a git log came back empty because the walk skips hidden `.git` directories, and Python's `Path.glob` enumerated a folder that hung on read as empty. A known-positive control catches the first kind. Where an absence is load-bearing in code, enumerate with a call that raises (`iterdir`, `scandir`).
- **Checking the wrong artefact.** An agent rebuilding a document died before writing anything, and the previous version passed every exists-and-looks-right check. A morning check confirmed last night's notes contained the night's work, while the commit that should have followed had died. Assert on a string the new output would contain, and when the property is "durably recorded", check the commit or the push.
- **Cache key tied to the subject.** A screenshot cache-buster keyed on file mtime could not re-shoot an unchanged file to confirm a fix, so two landed fixes were reported as outstanding. Key cache-busters on the clock.
- **Faulty substrate.** Before filing a recurring error against an agent's reliability, check what its tools stand on. The shallow clone also gave old files a shared date, and one report reasoned from that false co-edit. The inference outlives the corrected date, so check both timestamps when an argument rests on two artefacts sharing one. The fix was a precondition in the run's prompt: test `git rev-parse --is-shallow-repository`, fetch full history, and state no dates if that fails.
- **Whole-file averages.** A narrated video passed integrated-loudness and true-peak checks while the narration jumped about 12 dB for two seconds. Measure per section and fail on spread ([capabilities.md](capabilities.md)).
- **Shared computation, different questions.** A capability check that reused a residency probe showed an idle, healthy backend as "not answering". A health timeout tuned for the request path was kept after the probes moved to a background refresher, and it reported a slow-loading backend as down. Before sharing a computation or threshold, confirm both callers want the same answer.
- **Test cases drawn from your own picture of the problem.** A guard rule written after an incident passed every case its author made up, then missed most of the incident's real commands, which had wrappers in front of the program the cases never used. A dry run checks that a pattern matches what you wrote, so it passes at once and looks like evidence. Run the incident's own inputs through the rule, count hits against what they actually did, and judge each case by the rule's own message rather than the exit code, because a case that another rule stops first tells you nothing about this one.
- **Template fixes.** An audit corrected a weakened deny-rule template in a setup document, and nobody asked who had already copied it. List a template's consumers when you fix it.
- **Counts kept in two records.** A failure family tallied in two places diverged until the two records each named a different "fourth instance". Give the count one home, and write claims about a moving family with their tense visible ("as of tonight").

## Where the fix belongs

A **tool-boundary rule** (a hook, CLI validation, a gate) suits an action you want to block, and it fires everywhere. A **prompt-layer constraint** suits a legitimate action done carelessly. No hook can tell a measured date from an invented one, so that rule goes in the prompt that drives the run, where it protects only the runs that consume that prompt.

**A behavioural note is not a mitigation.** The same invented CLI flag recurred three times across seven weeks despite two logged lessons, and what changed the outcome was CLI validation. The second time you log "remember not to do X", enforce it somewhere that does not depend on remembering.

## Gotchas

- **A prompt fix is in force when the consuming run's checkout contains it**, not when it is committed. If a fixed failure recurs, first confirm the run received the fix ([field-notes.md](../solutions/field-notes.md)).
- **Add an unattended failure's diagnostic to the unattended allowlist in the same change**, or it cannot run when the failure happens.
- **Close a watch with a falsifiable window and a named verdict**, for example: four clean weeks convicts the suspect, one more instance acquits it. Criteria written in advance are honoured without deliberation.

## Related

- [hook-system.md](hook-system.md): tool-boundary enforcement and the guard
- [overnight-pipeline.md](overnight-pipeline.md): the unattended runs these checks report on
- [decision-desk.md](decision-desk.md): premise re-checks at execution time
