# History

How Raven grew from a research spike into a working personal AI environment. This is the one document here about Raven specifically rather than about reusable patterns. It gives the context for why the patterns exist.

## Origins (February 2026)

Raven began in early February 2026 as a research project asking what a personal AI assistant could be. The opening days went to surveying agent frameworks, session-management patterns and the Agent SDK around one question: build an agent, or extend one?

## The pivot: extend the runtime

Two candidates were evaluated and set aside. A custom TypeScript agent framework would have meant reimplementing tool use, file editing and context management that Claude Code already had and would keep improving. The Agent SDK needed an API key and lacked official support for subscription auth. Five days in, the project settled on the decision everything since rests on: **extend Claude Code, don't replace it.** Raven adds capability through the runtime's own extension points (skills, hooks, context files) and lets the engine improve underneath it for free. The first skills and a flat component-per-directory layout appeared the same day.

## How capability grew

### Foundations (February–March)

An experimental web terminal became a panel-based workspace within a week, organised by a metaphor that still holds: the server is the kernel, the browser is the window manager, panels are applications. Alongside the tooling ran a research paper on agent memory. A verification pass on it caught 22 hallucinated bibliography entries, and that one incident produced a claim-and-reference verification skill and hardened the project's stance on reading and checking sources. Research into the "lethal trifecta" (tool access, untrusted input and an exfiltration channel) produced deny rules that still ship.

A cross-project task system established **CLI-as-API**: one Python CLI owns parsing and rules, and every other consumer calls it with `--json`. A persistent coordinator session, browser notifications, and a scheduler that injects prompts into named terminals gave agents a way to act on a timetable and reach the human. The guard grew three modes, and its default mode chose guidance over blocking: teach the agent to avoid a problematic pattern rather than just refuse it.

### Unattended work (March–May)

The guard's away mode plus the scheduler made overnight automation possible. Because local runs could not do web research, the work split: a cloud agent session takes web-facing tasks hourly and commits incrementally to a shared branch, while the local agent prepares before it and reviews and merges after it. **The git repository became the coordination bus**; agents never talk directly.

Per-session working state crystallised into *threads*, the unit of work between a single task and a whole project, with per-machine sidecar files so several clones can log sessions to the same thread without git conflicts. A seventh principle was added: *read fully, directly or by proxy, and log the read*. Audio narration produced a thesis, still held with some humility: rewriting prose for speech matters more than the TTS engine. The wiki became reachable from any project's working directory. Running several sessions in one clone led to an advisory commit lock enforced by the guard hook.

### The fleet (June–July)

Raven went cross-platform, then gained an always-on Linux node. In July the machine list became a registry with a reserved port per machine, and backend switching let any server proxy any other's UI, so a port names a machine from anywhere.
The same month threads became addresses. Scheduled jobs had targeted terminals by name, which broke whenever tabs churned. Now jobs launch sessions on a thread, and one event endpoint lets any process or machine message a thread: append to its durable log, and ring a doorbell if a session is live. The rule is **files carry content, injection carries doorbells.** Machines now talk to each other directly, but narrowly: the control plane is doorbells and liveness pings, and content still rides git.

Memory followed. The runtime kept memory per machine, unsynced, so a lesson learned on one machine was unreachable from the next. The fix was to git-track the memory directory, keep a canonical index in the repo, and project it into each runtime with a per-machine local section. Copying runs blind only from master to runtime; promotion into the master is an agent's judgment at nightly consolidation. A WebXR client then rendered the fleet as a room, deliberately scoped as a watchtower (notice, turn to, converse) rather than a workspace.

### Managing its own output (June–October)

The overnight pipeline created its own problem: agent-filed suggestions had grown to roughly 78% of the task list. The fix separated them out as *considerations* and routed each by category to a handler. The first cut said "always send verification to a human", and running it proved that wrong: the rule became **do the verb with inspectable evidence, surface on doubt.** A "Discuss" button gave stale items a session primed to reconstruct their context. Agent-written HTML reports gained choice widgets and comments that feed back into the same loop, and long tasks gained live worklogs that freeze into commentable reports.

In August the long-running pipeline surfaced a failure family ordinary bugs don't cover: **a check that didn't run is indistinguishable from one that passed.** One case changed how the project assigns blame. Weeks of wrong dates from the cloud agent were diagnosed as confabulation, but the agent had faithfully copied what `git log` returned in a shallow clone. Before filing a recurring error against an agent, check what its tools stand on. The fixes went into prompts and scripts: cite the command that produced a value in the same pass or omit the value, and derive coverage scope from the filesystem instead of declaring it.

When the open pile reached nearly three hundred items, a standing thread began raising **one prepared decision each evening**, answered with a click and executed on yes. It halved the pile within two weeks and was kept as a standing practice. With the pile now steady, it is judged by whether each night's new items get answered.

### Making and publishing (June–December)

Raven drafted an experience-report paper about itself. Every quote traced to a logged read, and every claim was grounded in measured repository statistics. Writing it honestly forced a conceptual shift. The founding bet had been durable layers over a commodity runtime, but the runtime absorbed the layer's cleverest memory mechanism before it shipped. What survives is the **synchronized environment**: the shared, file-based state that person, agent and a moving runtime keep calibrating against each other.

Self-hosted GPU services followed (speech, image generation, a local chat runtime), with a figure-generation skill that iterates on the caption and regenerates the image from it. Three roughly 20 GB tenants on one 24 GB card needed arbitration, and a proxy that fronts the backends made it a property of the **topology**. A clarity-pass skill for publication prose made meaning the invariant. A narrated-video tool treats a storyboard as the single source and transcribes every clip; most of its checks exist because an earlier cut shipped the defect they catch. A chat bridge moved its gates to where the risk is: a rule table for what comes in, and answers to others from reviewed public material only. Static sites moved to deploy by `git push`, and a second agent runtime joined the workspace on the principle of transferring requirements, not mechanisms. A third followed at the end of November.

## Abandoned approaches

1. **A custom agent framework.** It would have duplicated what the runtime already does and keeps improving.
2. **The Agent SDK as the base.** It needed an API key, without official subscription auth.
3. **A spec-driven local sandbox for autonomous work.** Away mode and provider-sandboxed cloud sessions covered the need more lightly; its hook techniques survive in the hook pattern.
4. **Scheduled jobs that target terminals by name.** They were brittle under tab churn and replaced by thread addressing.
5. **A lease service for the GPU.** Anything that reaches a backend directly walks past a cooperative lock; a fronting proxy replaced it.
6. **A voice meter for writing quality.** It tracked register, not author, and its noise floor swallowed the edits it was meant to detect.
7. **A memory CLI for the second runtime.** It would only have been an instruction with extra steps.
8. **Event replay for absent recipients.** It was decided against; threads pull their own logs on wake, and an undelivered event is escalated to a human.
9. **A tap on the owner's phone for every chat-bridge action.** The owner's verdict after an hour was that it killed the feature.
10. **Nights in the guard's away mode.** Under the runtime's auto mode it could only subtract.
11. **Hand-copied upload scripts.** Five drifted copies were replaced by deploy by push.
12. **Keeping the clone in a cloud-synced folder.** Git object writes failed there repeatedly; the clone moved to a local disk with a one-way nightly backup of untracked files, and the nights since have been clean.
13. **Hooks around context compaction.** Built and tested in December, then removed before use: long sessions already survived compaction with a working-state file, and the loss they addressed came to minutes.

## Current state (December 2026)

Ten months from the first commit, Raven has:

- over two dozen skills, from status and threads to verification, guardrails, commit locking, video and the clarity pass;
- a panel-based web workspace for desktop, mobile and a native shell, with phone push when nobody is at the UI;
- an overnight local-cloud pipeline for research, memory maintenance, privacy review and audits;
- threads as the routing unit, with cross-machine events over the VPN and several sessions, in different runtimes, able to share one thread;
- a mixed-OS fleet with a machine registry and backend switching, content still riding git;
- fleet-wide memory from one git-mastered index;
- a considerations-and-handlers loop, a decision desk, and reports that collect their own review;
- self-hosted GPU services behind one arbiter;
- a wiki reachable from every tracked project;
- three agent runtimes sharing orientation and threads;
- a verification regime for its own reports: measured-or-omitted values, derived scopes, and checking what a tool stands on.

Active fronts include the desk's next review in January, a supervisor for the chat bots and the assessment and system papers.

The approach these phases produced is described in [architecture.md](architecture.md); the lessons from problems met along the way are collected in [solutions/field-notes.md](solutions/field-notes.md).
