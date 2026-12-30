# Fleet Memory: One Master Index, Projected Per Machine

## Problem

An agent runtime with persistent memory usually keeps it in a per-user runtime directory: an index the agent auto-loads at session start, plus topic files it reads on demand. That works on one machine. On several, lessons learned on one clone never reach the others, shared entries drift into differently worded copies, and machine-specific entries (this box's GPU, that box's ports) mix with fleet-wide ones, so any sync merges things that should be shared with things that must not be. Putting the runtime directory in a file-sync service doesn't fix this. It offers only last-write-wins, misses machines without the client and cloud agent runs entirely, and flattens the shared/local distinction.

## Approach

**Master the index in the repo and project it into the runtime.**

- **Master**: a canonical index file, git-tracked. Git reaches every clone, including ephemeral cloud checkouts.
- **Runtime**: the file the agent auto-loads is the master plus an optional **local section** below a marker line. Entries below the marker never leave the machine.
- **Topic files** stay in the repo, one per fact. Machine-specific ones live under `memory/machines/<name>/` and are referenced only from that machine's local section. They are still versioned and searchable, but only one machine auto-loads them.

```markdown
- [Some fleet-wide fact](memory/some-fact.md) — one-line hook

<!-- LOCAL SECTION — <machine name> — entries below never leave this machine -->
- [GPU service ports](memory/machines/thisbox/gpu-services.md) — hook
```

**Blind copying runs only from master to runtime. Runtime to master needs judgment.** `pull` is mechanical: take the master, append this machine's local section, back up the old file, write. `push` covers only the trivially safe case where the runtime is strictly ahead. Any other drift goes through an agent, which decides per entry whether a fact belongs to the fleet or below the local marker, then pulls to converge. The script is deliberately simple. The intelligence sits on the one edge where a wrong call leaks local detail into shared state or buries a shared lesson on one machine.

It runs in two places, and both are needed. **Nightly consolidation** checks convergence and promotes entries with judgment, so drift doesn't accumulate unnoticed. **New-clone setup** pulls before the first agent run, or the fresh clone starts its own index and becomes one more divergent copy.

## Key decisions

- **Git-tracking the memory directory is a privacy decision**, not a technical one. Topic files that were local now go wherever the repo goes. Make that call knowingly, and exclude bulky derived directories (session archives, mirrors), not content.
- **Derive paths from the script's own location** so one script works on every clone without per-machine config.
- **Name the machine in the marker line**, resolved from the machine registry, so whoever opens the file sees why it has two halves.

## Gotchas

- **Concurrent promotions are an ordinary git merge.** Two machines promoting different entries on the same day resolved as a text merge. Don't build a sync protocol: git is the conflict surface, and the agent-mediated step at consolidation makes multiple writers tolerable.
- **Check where a backup lands.** The pull backup was written inside a directory that a nightly mirror job managed, so the mirror's orphan cleanup deleted it every night. A backup inside another job's managed directory is not a backup.
- **New scripts don't inherit project conventions.** This one crashed on its first Windows run with an encoding error, because it lacked the UTF-8 wrapper every other CLI used. Put load-bearing conventions in a shared helper.
- **Count from the registry, not from memory.** A commit declared the rollout complete fleet-wide when it wasn't, because the count was the machines the author had been thinking about. The third clone onboarded surfaced real gaps and the fourth surfaced none. That is when "portable" became a fair claim, and when further onboardings stopped being evidence.

## Related

- [machine-fleet.md](machine-fleet.md): the registry that names machines.
- [overnight-pipeline.md](overnight-pipeline.md): the nightly consolidation that runs the convergence check.
- [knowledge-base.md](knowledge-base.md): the shared wiki, the other git-carried knowledge store.
