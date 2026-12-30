# Cross-Agent Support: More Than One Runtime in the Same Workspace

## Problem

Raven extends one agent runtime (Claude Code) through its extension points: skills, hooks, context files, memory. When a second runtime (OpenAI's Codex CLI) opens the same repos, it gets none of that. The starting audit found worse than nothing: the global instructions advertised agent CLIs that were not installed, no `AGENTS.md` existed, and no deny rule or hook applied outside the first runtime. The second agent had no orientation and no guardrails while the documentation implied otherwise.

Porting everything is wrong, and so is pointing the second runtime at the first one's files and stopping there.

## Approach

Two rules decide what gets built.

**The requirement transfers; the mechanism does not.** For each thing the first runtime gets, ask what requirement it serves, then meet that requirement with the second runtime's native features.

**Enforce mechanism, instruct judgment.** Where a write lands can be enforced by a hook and should be. When to read memory is judgment, delivered as instruction. A CLI built to "enforce" judgment is an instruction with extra steps.

Applied:

- **Orientation before memory.** The second runtime's global context file (`~/.codex/AGENTS.md`) is generated from sentinel-delimited blocks of the same source documents that feed the first runtime's instructions, plus a runtime-specific security block and a nudge. Its entry point is an orientation document for an agent that does not know the system. A memory index on its own is a page of allusions with no referent.
- **Surface a missing file.** One config line would make the second runtime fall back to `CLAUDE.md` everywhere, and every missing `AGENTS.md` would go unnoticed. Instead the instructions ask the agent to propose a short pointer-style `AGENTS.md` when a project lacks one.
- **Keep native memory.** Telling the second agent to skip its own memory and write into the shared store would fight its harness. Leave it on, and promote what is worth keeping during periodic consolidation, after the native format has been seen.
- **Session identity through its own hooks.** The second runtime has a hook system with the same stdin field names (`session_id`, `transcript_path`, `cwd`, `hook_event_name`). Three hooks register its sessions with the web UI's terminals, tagged `agent: 'codex'`. Registering sessions is all they do.
- **Threads are the handoff unit.** Thread-to-session links carry an agent prefix (`codex:<uuid>`; a bare id still means the first runtime), the session reader parses both transcript formats, and resume routes by agent. Nothing converts one runtime's transcript into the other's.

## Implementation

```
source docs ──(sentinel blocks)──► ~/.codex/AGENTS.md
  principles, rooting, about-raven      + codex-security.md
  (shared with the first runtime)       + codex-nudge.md
```

The hook installer merges its entries around whatever is already in the second runtime's hook config, with `--check` and `--remove`. The server's hook endpoint takes an `agent` field defaulting to the first runtime, so existing hooks needed no change.

Two corrections came from measuring rather than assuming. The context-file size cap was a configurable default, not a ceiling, and raising it took one line. A planned memory CLI was dropped: its `add` verb would have been only an instruction, and its `index` verb would have maintained about 400 bytes of pointers. The design reduced to a document, a hook entry and two lints.

## A third runtime

A third CLI agent (Google's Antigravity CLI) joined later on the same rules, and adding it showed which parts of the second runtime's support were general and which had been written for one runtime.

- **One shared list of context blocks.** Both peers' generated context comes from one list of source blocks, and the security block and nudge are worded for any peer agent rather than for one. Adding a runtime is a new generator, not a new copy of the text.
- **Probe where each runtime actually loads things.** Each one reads skills, rules and hooks from its own set of folders and treats links differently; one followed a directory link that the other ignored. Put throwaway marker files in every candidate location and see what loads before wiring anything. Skills reached the third runtime through a generated manifest that lists the shared skill folder, skips the skills that depend on the first runtime's hooks, and refuses to overwrite entries it did not write.
- **Translate deny rules and test them on decoys.** The same rule can match something else, or nothing, in another runtime's format. Test every translated rule against fake files, through every path a read can take, and have the audit check it.
- **No fallthrough between runtimes.** Code written for two runtimes tends to say "not the second, so the first". Each such branch needed an explicit case, and an unknown agent value is now rejected instead of treated as the default runtime.
- **A sandbox may not run the shell your tools assume.** The third runtime's sandbox could not start the POSIX shell the tools' wrappers use, so its instructions call the tools through their interpreter directly.
- **Read the vendor's terms for the kind of login before the first scripted call.** What a personal subscription allows and what an API key allows often differ, especially for running one vendor's agent from inside another agent or program. The check takes minutes and belongs before the first automated call, not after.

## What the other runtimes are for

Once messages reach any tab on a thread ([threads.md](threads.md)), the other runtimes become outside reviewers for the main session: they did not build the thing, so they see what its builders have stopped seeing. A few days of use on one project suggested how to ask.

- **Review code before compiling it.** A frozen, read-only copy of the patch, what it is meant to do, the places you worry about, and a cap on findings (worst first, each with file, line, the failing case and how sure). One runtime's code reviews were the best value of the arrangement. Each finding is checked against the source, not obeyed.
- **Judge blind.** Name the two versions by lot, burn the labels into the material itself, keep the answer key outside the repository (an agent can read everything on the disk), and ask each reviewer without showing it the other's answer. Ask for the worst things left in the *better* version; that question gave the most.
- **Take an observation as a pointer, not a cause.** What a reviewer saw marks a place to measure; its explanation of why is a guess.
- **Calibrate each runtime's confidence separately.** One said "certain" every time, including when it had swapped the two labels; the other rarely did, so its "certain" meant something.
- **Tell a reviewer what became of its last answer.** It costs a line and keeps the next job in context.

## Gotchas

- **Give every runtime an audit check.** One machine ran the second runtime for a week with no orientation file and no hooks, so its tabs never registered, and nothing noticed, because only the third runtime had a check. Detect "installed" from a file the runtime writes itself, not from `PATH` (a long-lived launcher holds a stale one) and not from files your own sync writes.
- **A shared daemon carries the environment of whoever started it.** One runtime moved its sessions onto a background daemon, which apparently kept the environment of the first tab that launched it, terminal id included, so hooks from other tabs reported the wrong terminal and a session-end cleared another tab's state. Launch without the daemon, and ignore a runtime's hook on a tab where a different runtime is running.
- **Hooks are trust-gated by hash.** The second runtime silently skips hooks a human has not trusted, and editing a hook revokes trust. A test run with the bypass flag proves the hook works, not that it will run. Don't carry one runtime's trust model over to another.
- **Sessions start lazily.** Interactive sessions fire no start hook until the first prompt, so the "this tab runs the second agent" marker comes from the launch banner in the terminal output, while identity still comes from the hook. Scripted runs start at once, which hid the gap in tests.
- **Injected content can look like a user turn.** A large plugin catalogue filed under the user role showed up as every session's opening message until the reader filtered it. Read a real session through a new parser before trusting it.
- **Generated files outside the repo need a setup-checklist line**, or they exist only on machines where someone ran the sync.
- **Resist porting the guard by reflex.** Look first at what the other runtime already enforces, and build only what a concrete need asks for.

## Related

- [skill-system.md](skill-system.md), [hook-system.md](hook-system.md), [threads.md](threads.md)
