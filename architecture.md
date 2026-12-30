# Architecture

Raven is a personal AI environment built on top of Claude Code, Anthropic's CLI agent. This document describes the general approach first, because the approach is what transfers to someone building their own environment. A compact map of the components follows, with one paragraph per area and a link to the pattern doc that covers it.

## The approach

### Extend the runtime instead of building a framework

Claude Code already handles tool use, file editing, subagents and conversation management, and a well-resourced team improves it continuously. A competing harness would mean reimplementing all of that and then racing to keep up. Raven adds capability only through the runtime's own extension points: **skills** (markdown instructions the agent re-reads on each invocation), **hooks** (scripts that fire on lifecycle events such as every tool call), and **context files** (instructions and memory loaded into every session). The agent core is the runtime itself, so every gain in models, tools and context handling arrives for free.

### Durable layers around a commodity runtime

What Raven supplies is the environment around the agent: skills and their CLI tools, hooks, threads of work, memory, a task system, and a browser workspace. Each top-level component is independent. The web workspace works without skills, skills work without the workspace, and tasks are usable from either. The coupling that exists runs through shared data (a project registry, task files, the git repo) and never through code dependencies.

The runtime has absorbed some of what the layers once provided, including a memory mechanism. What has lasted is the shared, file-based state that the person, the agent and a changing runtime all read and write. Raven treats keeping that state in agreement as the durable work, more than any particular layer.

### Files and git as the coordination bus

Agents, machines and the person coordinate through files in a repo. Tasks are markdown lines, threads are markdown files, memory is git-tracked, and the overnight cloud agent hands work back on a branch. There is no agent-to-agent channel for content. Where something must happen now, a short HTTP doorbell points at a file. **Files carry content and injection carries doorbells**, so a message survives whether or not anyone is there to receive it, and git is the conflict surface instead of a bespoke sync protocol.

### One environment, several machines and several runtimes

The same repo is cloned on a small mixed-OS fleet, and two more agent runtimes work in it beside the first. Shared state is designed for that from the start: per-machine sidecar files so clones never conflict, one git-mastered memory index projected into each machine, a machine registry that every roster reads, and generated context files so every runtime gets the same orientation. Across runtimes, **the requirement transfers but the mechanism does not**: each runtime keeps its own sandbox, hooks and memory.

### Agents act unattended, with gates where the risk is

Scheduled jobs start sessions at night, and agents file their own suggestions. Gates sit at the points of real risk instead of on every action. Web access is split into a separately sandboxed cloud agent, because untrusted content plus tools plus an exfiltration path is the dangerous combination. A guard hook blocks risky commands, a commit lock protects shared git state, and a nightly merge acts as a quality gate. Agent-filed items go to their own pile so they cannot bury the human's backlog, and decisions reach the person as one prepared recommendation a day.

### The system checks its own reports

Running an autonomous pipeline for months exposed a failure family that ordinary testing misses: **a check that didn't run is indistinguishable from one that passed.** A guard that had been switched off still produced nightly reports of zero bounces, and a cloud agent's wrong dates turned out to be faithful copies of `git log` output from a shallow clone. Raven's answer is to make its own checks falsifiable, and before blaming an agent for a recurring error, to check what its tools stand on.

## Component map

```
Claude Code (the engine)          other runtimes (same repo, own mechanisms)
  │
  ├── skills/        SKILL.md + references/ + scripts/ (CLI tools), linked into
  │                  the runtime's skills directory
  ├── web-ui/        server (PTYs, scheduler, notifications, events) + panels
  │     └── hooks/   notify, guard, commit-lock nudge, session registration
  ├── desktop-app/   native shell over local and remote web-ui instances
  ├── in_progress/   threads + per-machine session sidecars + event logs
  ├── tasks/         one markdown task file per project
  ├── knowledge/     wiki: index, topic articles, daily narratives
  ├── memory/        git-mastered memory index and topic files
  ├── docs/          research, design notes, reports, worklogs
  ├── projects.json  project registry (paths, shorthands, services)
  └── machine registry  hostname → name, role, VPN address, proxy port
```

## Areas

**Skills and CLI tools.** A skill is a markdown file the agent reads when invoked, with optional reference docs and scripts. Skills live in the repo for version control and are linked into the runtime's discovery path with junctions or symlinks, so edits are live with no build step. The CLI tool is the implementation and everything else calls it: one Python parser with a `--json` flag serves the terminal, the web server and other agents identically. See [patterns/skill-system.md](patterns/skill-system.md).

**Hooks and the guard.** Hooks are how Raven integrates with the agent without modifying it. A notification hook posts session and permission events to the workspace. A guard hook on every tool call reads a mode file and returns guidance for commands that would cause trouble, and it reads the runtime's own permission mode so that prompt-avoidance rules skip under auto-approval while safety rules always fire. Exit codes are the API: `2` blocks and shows the agent a reason it can act on, while any other nonzero exit is treated as a hook error and the call goes through. See [patterns/hook-system.md](patterns/hook-system.md).

**Commit lock.** Several sessions in one clone share a working tree, index and HEAD, so concurrent `git add` cross-contaminates the stage and `--amend` can rewrite the wrong commit. An advisory lock keyed on session id serializes the stage-to-commit section, enforced by the guard. Reads and `push` are never gated, and the lock fails open so it cannot brick the repo. See [patterns/gitlock.md](patterns/gitlock.md).

**Further agent runtimes.** Two more CLI agents work in the same repos. Each one's context is generated from the same shared source blocks and its sessions register through its own hook system. The second runtime's native memory stays on, with anything worth keeping promoted at consolidation. The first runtime's guard is not ported, because each runtime keeps its own sandbox; for the third, the credential deny rules were also translated into its permission format and added to the audit. Mechanism is enforced (where a write may land) and judgment is instructed. See [patterns/cross-agent-support.md](patterns/cross-agent-support.md).

**The web workspace.** The browser workspace is organized like an operating system. The server is the kernel (PTYs, WebSockets, scheduler, notifications) and the client shell is a window manager with a message bus, into which each panel plugs as one JavaScript file. Agents push persistent modals or ephemeral toasts, with phone push when nobody is present. Projects register services and static sites for the dashboard, and a native shell embeds several local or remote instances. See [patterns/web-workspace.md](patterns/web-workspace.md).

**Threads.** A thread is the unit of work between a task and a project, kept as `in_progress/<label>.md`. Reflect saves working state at session end and continue offers it back at the next start. Session bookkeeping goes to per-machine sidecars so clones never conflict. External processes message threads, not sessions: one endpoint appends to a durable per-thread log and rings a doorbell if a session is live. Events are requests, not authorizations, and a thread that expects answers reads its own log on wake. See [patterns/threads.md](patterns/threads.md).

**Scheduler and overnight pipeline.** A server-side cron reads jobs from a watched JSON file and either injects a prompt into a thread's live session or launches a fresh one, skipping if one is already running. Upkeep jobs key on the age of the last success instead of the clock, so a machine that slept catches up. At night a local agent commits and consolidates, an hourly cloud agent does one web task per run on a shared branch, and a local merge reviews the branch. See [patterns/overnight-pipeline.md](patterns/overnight-pipeline.md).

**Machine fleet.** A git-tracked machine registry feeds every roster, including availability-aware liveness, so a machine that is off on schedule shows grey instead of red. Every server reverse-proxies every other machine's UI on that machine's unique port, so the port identifies the machine from anywhere, and mutations from a proxied view are blocked. Git carries durable state and VPN HTTP carries control. The workspace has no authentication, so its bind list is its security model. See [patterns/machine-fleet.md](patterns/machine-fleet.md).

**Fleet memory.** Memory is mastered in the repo and projected into each runtime. The auto-loaded index is the master plus an optional per-machine section that never leaves its machine. The sync copies blindly only from master to runtime. Promoting a local entry into the master is an agent's judgment at consolidation, because that is the one edge where a mistake leaks local detail or buries a shared lesson. See [patterns/fleet-memory.md](patterns/fleet-memory.md).

**Knowledge base.** The wiki is plain markdown: an index, topic articles with wikilinks, and daily narratives. Backlinks are computed on demand, so there is no link database. A nightly consolidation pass updates articles in place and writes a reflective daily narrative, and git holds the history. A CLI reads and writes the wiki from any project's working directory, so knowledge is not trapped in one repo. See [patterns/knowledge-base.md](patterns/knowledge-base.md).

**Tasks, considerations and discussions.** Tasks are markdown lines (`- [ ] text #tags (deadline)`) parsed by a single CLI. Agent-filed items become considerations, a derived set excluded from the human's triage count, and each is routed by category to a handler. A handler acts alone only when it can do its verb with inspectable evidence and surface on doubt. A per-item Discuss button opens a context-primed session that reconstructs why a stale item was filed. See [patterns/task-system.md](patterns/task-system.md).

**Decision desk.** Each evening a standing thread reads the open pile and raises one prepared decision, written as completed staff work: what happens on yes, why, which items it retires, and whether it can be undone. The person answers Do it or Drop it in a modal that posts an event back to the thread, and silence means not today. On yes the thread executes and commits exactly the files it touched. See [patterns/decision-desk.md](patterns/decision-desk.md).

**Interactive artefacts and worklogs.** HTML reports collect their own review. Choice widgets and comments on derived heading anchors persist to a sidecar file, and Submit bundles the review into one consideration. The annotation script is injected when any registered document is served, so old reports are commentable without regeneration. Long tasks append JSONL worklog events, rendered live and finalized into a commentable report. See [patterns/interactive-artefacts.md](patterns/interactive-artefacts.md).

**Instrument trust.** Each reported value is either measured in the same pass or omitted, and the omission clause does the work, because stating a value is something no hook can gate. Scopes are derived from the filesystem and the report prints what was covered, not a count. Cache-busters key on the clock rather than the subject. A prompt fix counts as in force only when the consuming run's checkout contains it. See [patterns/instrument-trust.md](patterns/instrument-trust.md).

**Capabilities.** Several capabilities sit on top of this base, each built as a skill or a small service. They include audio narration where the spoken rewrite matters more than the engine, narrated video timed by its narration and checked by transcribing every clip, figure generation where the caption is the artifact under iteration, and self-hosted GPU services behind one admission proxy. The rest are a spatial client that shows the fleet as a room, a chat bridge gated by a rule table and an owner trust window, static sites deployed by `git push`, and a clarity pass that holds meaning fixed while revising prose. See [patterns/capabilities.md](patterns/capabilities.md).

**Echo generation.** This repository is generated from the private repo by a skill. Focused subagents each read their sources in full and write fresh descriptions, never copying and filtering. A script with hardcoded specifics is reported, not auto-sanitized. The owner reviews and commits. See [patterns/echo-generation.md](patterns/echo-generation.md).

Brief fixes for problems met along the way are collected in [solutions/field-notes.md](solutions/field-notes.md).
