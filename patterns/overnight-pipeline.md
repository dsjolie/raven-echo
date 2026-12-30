# Overnight Pipeline: Scheduled Agents, Local and Cloud

## Problem

An agent working unattended overnight can read queued URLs, maintain memory and prepare a morning briefing. Scheduling is usually bolted on from outside, with cron shelling out to scripts, which gives scheduled and interactive work separate pipelines and a silent seam. Unattended operation also concentrates risk: an agent that fetches from the web and writes local state is one bad response away from injection or exfiltration, and blocking the web at night is safe and useless. Cloud runs with web access last roughly 15 minutes, so long work must span many runs.

The scheduler is the mechanism: scheduled work is a prompt delivered the way typed input is. The pipeline is the use: a local and a cloud agent split by trust, coordinating through git, with a review gate in front of main.

## The scheduler

**Scheduled and interactive work share one channel.** The workspace server owns the scheduler. When a job fires, the server writes its prompt into a named terminal's PTY, the same path keyboard input takes. The standing target is a persistent coordinator terminal (Munin) that the server creates at startup and that resumes its newest recorded session. Jobs can also target a thread, or launch a fresh session bound to one (see [threads.md](threads.md)).

**Jobs are data**, a JSON file edited like any text:

```json
[
  { "id": "snapshot-sessions", "maxAge": "20h", "action": "snapshot-sessions", "enabled": true },
  { "id": "memory-consolidate", "cron": "0 4 * * *", "terminal": "Munin",
    "prompt": "/raven-consolidate", "enabled": true }
]
```

Prompt jobs inject a slash command or a pointer to a versioned prompt file. Action jobs call a server function for work that needs no reasoning, such as backups.

**Watch the directory, not the file.** Jobs reload on change with a short debounce. Most editors and agent edit tools write a temp file and rename it over the target, which a file watch reports as `rename` at best. The first version listened only for `change`, so such edits did nothing and a removed job kept firing, without any error.

**Key upkeep on age, not the hour.** A cron slot assumes the machine is on, and a sleeping laptop misses every slot with no catch-up. A job can carry `"maxAge": "20h"` instead, and runs whenever its last recorded success on that machine is older. Node's timers stop during sleep and fire soon after waking, so no wake detection is needed. Failures raise a modal and back off, and a throwing action counts as a failure instead of taking down the server.

**Gotchas**

- **Write the prompt and the carriage return as two PTY writes** with a short delay. Joined, the TUI treats `\r` as cursor movement and drops the prompt.
- **Don't skip injection when the agent looks idle.** Idle at its input prompt is the right state. Skip only when the terminal is missing.
- **The scheduler fires and forgets.** The morning briefing, which reviews what ran, is the feedback.
- **Keep jobs out of the daylight-saving window.** A job between 02:00 and 03:00 has been lost to a spring-forward change.

## The pipeline

**The local agent** is the persistent session, behind a hook-enforced guard plus the runtime's permission classifier (see [hook-system.md](hook-system.md)). It does everything that needs no open web: committing queued work, pre-fetching JavaScript-heavy pages with a local headless browser, consolidating memory, reviewing cloud output and writing the briefing. **The cloud agent** runs from an external hourly trigger with web search and fetch, works only on a shared branch, and does one thing per run.

Through the night: night-push (local: pre-fetch, commit and push), hourly cloud runs, memory consolidation, night-pull early in the morning (review the cloud branch and merge if clean), a security audit, and the morning briefing as a modal.

### Git as the bus, the branch as the boundary

**The agents never talk directly.** They share state through files in git: lock files claim tasks, reports hold results, plan files decompose heavy work. An agent that fetches untrusted content, runs tools and can push holds two legs of the "lethal trifecta", so **the cloud agent never touches main.** Each run first merges `origin/main` into the shared branch. Main receives cloud work only through night-pull, which reads the diff, checks for suspicious content, stuck locks and plan quality, and merges with `--no-ff` if clean or writes notes and aborts. Conflicts are never auto-resolved, because a missed night costs less than a bad merge.

### One decision per cloud run

Each run takes the first that applies: **execute** an unlocked task that fits one run, **review** a plan whose sub-tasks are done, **decompose** a heavy task into bounded sub-tasks, or **exit**. **One action per run keeps a failure's scope to one task.** Eligible `#auto` tasks must be bounded. The prompt skips "exhaustive" or "survey" tasks, tasks with five or more sources, and unbounded deliverables, since those return timeouts or unlabeled stubs. A later run reviews a finished plan against the parent's intent, and after two "needs more work" verdicts in a row with no human intervention the parent closes with "human review suggested".

A run commits its lock before anything else and removes it in the commit that finalizes the result. **A crashed run leaves its lock**, so failure is visible. After an hour the lock becomes retryable and the next run continues from the stalled run's `wip:` commits, which is the pipeline's only automatic recovery. The cloud agent can't render JavaScript, so it reads night-push's pre-rendered text first and falls back to a server-side rendering proxy.

### What the gate is for

The gate turned out to decide **which claims may become durable** more than whether a diff is safe. Two rules grew out of it and now live in the cloud prompt. **Report-only**: anything sourced from the open web stays in its report and never reaches a knowledge article. **Measured or omitted**: any date, count or version stated about a repository artefact cites the command that produced it in the same pass, or is left out (see [instrument-trust.md](instrument-trust.md)). These belong in the prompt, not a hook, because a hook cannot tell a measured date from a fabricated one. The cost is that they protect only runs consuming that prompt.

The gate's cheapest move is one verification command per claim. A single `git log` each stopped all but one of more than a dozen wrong "last edited" dates, which came from a shallow cloud checkout ([instrument-trust.md](instrument-trust.md)). Have each run unshallow at start and state no dates if that fails.

### Which mode nights run in

A job once switched the guard to its away-mode whitelist on idle nights. It was retired: under the runtime's auto permission mode every call the guard allows still passes the runtime's classifier, so away mode could only subtract, and its whitelist matched text, not commands, restraining a cooperative agent without containing an injected one. Nights now run in guard default plus auto mode. Removing web tools per stage (night-pull needs none) is filed, not built.

### Pipeline gotchas

- **The gate catches structure, not subtlety.** A same-family model reviewing another's output misses things. Human reading of the briefing covers content.
- **A prompt fix is in force when the run's checkout contains it.** One night the branch skipped its merge of main and a run broke a rule committed hours earlier. Check with `git show <run-commit>:<prompt-path>` before calling the rule weak (see [../solutions/field-notes.md](../solutions/field-notes.md)).
- **Reports are instruments that can be dead.** Have each run state the mode of every check it reports on ([instrument-trust.md](instrument-trust.md)).

## Related

- [threads.md](threads.md): the nightly thread and event routing. A manager session checks the night from durable state in the morning but never relays messages.
- [hook-system.md](hook-system.md): the guard and its modes.
- [knowledge-base.md](knowledge-base.md): what consolidation does with the night's inputs.
- [instrument-trust.md](instrument-trust.md): making the pipeline's own checks falsifiable.
