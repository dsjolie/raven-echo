# Raven Echo

Architecture, patterns and field notes from building a personal agent environment on top of Claude Code.

Raven is a personal agent environment built on Claude Code (Anthropic's CLI agent) instead of beside it. It does not build an agent framework. It adds durable layers through the runtime's own extension points — skills, hooks, CLIs and context files — plus a browser workspace, threads that outlive sessions, a wiki, and agents that work unattended overnight, all coordinated through files and git across several machines. When the runtime improves, Raven improves with it.

This repository describes that approach: the architecture, the patterns that carry it, and brief field notes from problems solved along the way. It's written for two audiences:

1. **Developers** building similar systems (AI-assisted tools, coding-agent extensions, local-first workflows).
2. **AI agents** that could use these documents to bootstrap an equivalent system from scratch.

**[Visual overview](https://dsjolie.github.io/raven-echo/overview.html)** — a designed one-page overview with architecture diagram and navigation.

## Screenshots

![Dashboard](screenshots/dashboard-full.jpg)
*Central dashboard — terminals, sessions, tasks, services, and uptime at a glance*

| | | |
|---|---|---|
| ![Visual explainer](screenshots/visual-explainer.jpg) | ![Wiki](screenshots/wiki.jpg) | ![Tasks](screenshots/tasks-overview.jpg) |
| Auto-generated architecture docs | Knowledge base wiki | Task overview with permission indicator |
| ![Hero](screenshots/hero.jpg) | ![Terminal](screenshots/terminal.jpg) | ![Memory](screenshots/memory.jpg) |
| Splash screen | Web terminal building a UE project | Memory monitoring |

## Contents

### Start here

- [architecture.md](architecture.md) — The approach and how the parts connect: extend the runtime, durable layers, files and git as the bus, one environment across machines and runtimes, gates where the risk is
- [principles.md](principles.md) — The working principles, each with one concrete example
- [history.md](history.md) — How the project got here: origins, the pivot to extending the runtime, abandoned approaches, current state

### Extending the runtime

- [patterns/skill-system.md](patterns/skill-system.md) — Teaching a general agent your workflows with markdown skills, and giving it (and every other consumer) one CLI surface
- [patterns/hook-system.md](patterns/hook-system.md) — Hooks as integration points, and the guard: guidance over blocking, rules that read what the shell will execute
- [patterns/cross-agent-support.md](patterns/cross-agent-support.md) — More than one agent runtime in the same workspace: the requirement transfers, the mechanism doesn't

### Working across sessions and machines

- [patterns/threads.md](patterns/threads.md) — Threads as the durable unit of agent work: state files, session links, and events routed to whichever session holds the thread
- [patterns/gitlock.md](patterns/gitlock.md) — A commit lock so concurrent agent sessions in one clone don't ship each other's work
- [patterns/machine-fleet.md](patterns/machine-fleet.md) — One hub on many machines: a git-tracked registry, channels chosen by what's moving, any machine's UI from anywhere
- [patterns/fleet-memory.md](patterns/fleet-memory.md) — One git-mastered memory index projected into each machine, with blind copy in one direction only
- [patterns/knowledge-base.md](patterns/knowledge-base.md) — A wiki compiled nightly and readable from every project

### Working with the human

- [patterns/web-workspace.md](patterns/web-workspace.md) — The browser as the agent's desktop: panels, notifications and phone push, a service registry, a native shell
- [patterns/task-system.md](patterns/task-system.md) — Markdown tasks across projects, agent-filed considerations routed to handlers, and context-primed discussions
- [patterns/decision-desk.md](patterns/decision-desk.md) — One prepared decision a day, answered with a click and executed on yes
- [patterns/interactive-artefacts.md](patterns/interactive-artefacts.md) — Reports that collect their own review, live worklogs, and a project map that reports without steering

### Working unattended

- [patterns/overnight-pipeline.md](patterns/overnight-pipeline.md) — A scheduler that injects prompts into named sessions, and a local/cloud overnight pipeline with git as the trust boundary
- [patterns/instrument-trust.md](patterns/instrument-trust.md) — Making the system's own checks falsifiable: a check that didn't run looks exactly like one that passed

### Capabilities and field notes

- [patterns/capabilities.md](patterns/capabilities.md) — Chat bridge, deploy by push, audio narration, narrated video, figures, clarity pass, GPU tenancy, a spatial client — one design choice worth reusing from each
- [patterns/echo-generation.md](patterns/echo-generation.md) — How this repo is produced from a private one
- [solutions/field-notes.md](solutions/field-notes.md) — Short tips: the tell, the cause and the fix for problems met along the way

### Scripts

Self-contained, reusable scripts copied verbatim from the project.

- [scripts/](scripts/) — Guard hook, notification hook (and its counterpart for a second agent runtime), commit-lock CLI and nudge hook, memory-index sync

### Paper Sources

- [sources/](sources/) — Verbatim, point-in-time snapshots of the private design documents quoted in *"Raven: A Synchronized Environment over a Moving Agent Runtime"*, an academic experience report the system co-wrote about itself. They're here so the paper's citations resolve publicly. The paper is the argued, versioned account; this echo is the living tour — see [sources/README.md](sources/README.md) for the inventory and the two marked deviations from verbatim.

## How to Use This

**As a human:** Start with `architecture.md`, then follow the links into the patterns that interest you. Each explains the problem, the approach and the gotchas.

**As an AI agent:** Read `architecture.md` first for the overall system design, then `principles.md` for the philosophy. Use the patterns as blueprints and the field notes as known-issue references. Together they should be enough to build an equivalent system in your preferred stack.

## About This Repo

This repository is itself an echo — regenerated from a private project by an AI skill that reads the live codebase and writes fresh descriptions. Documentation is written fresh, not copied and filtered. Each document is written by a focused subagent that reads its sources in full; scripts that are self-contained and free of specifics are copied verbatim, and any script with hardcoded specifics is reported rather than auto-sanitized.

The approach is itself a reusable pattern: [patterns/echo-generation.md](patterns/echo-generation.md) describes how it works and how to set it up for your own projects. The short version — an AI agent reads your private repo, writes shareable descriptions into a separate public repo, and you review and commit when satisfied.
