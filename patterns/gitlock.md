# Commit Lock for Shared Git Clones

## Problem

Two agent sessions in one clone share one index and one HEAD, and nothing serialises writers. Session A stages a file, session B stages another, and each commit ships the other's work. A's `git commit --amend` rewrites B's commit because HEAD moved. Two concurrent merges or rebases corrupt each other's state in `.git/`.

## Approach

A session **acquires** a per-clone lock before any index- or HEAD-mutating git command, stages and commits, then **releases** it. A `PreToolUse` hook blocks mutating git commands from any session that does not hold the lock, which both enforces the protocol and teaches it to sessions that have not adopted it yet.

## Key decisions

- **Advisory and cooperative.** The lock is a JSON file, not an OS lock or a server-side git hook. It coordinates agents that want to cooperate; it is not a defence against an adversary.
- **Fail open.** If the session id is missing or the lock file is unreadable, the hook allows the command. An advisory lock that bricks a repository is worse than none.
- **The lock lives in `.git/`.** That directory is per-clone and never tracked, so the lock is invisible to commits and other clones and vanishes with a fresh clone.
- **Only mutating commands are gated:** `add commit merge rebase reset restore stash cherry-pick am rm mv`. Read-only commands and `push` do not touch the local index or HEAD.
- **No expiry.** A TTL could fire mid-sequence and let a second session in while the first is still staging, which is the failure being prevented. Stale locks are cleared by hand.
- **Independent of guard mode.** The gate runs even when the guard is off, because it is a correctness mechanism, and coupling it to a permission toggle would let it be switched off by accident ([hook-system.md](hook-system.md)).

## Implementation

Identity is the runtime's per-session environment variable (`CLAUDE_CODE_SESSION_ID`), which both the CLI and the hook read, so no registration is needed. Both find `<repo-root>/.git/raven-commit.lock` by the same walk up from `cwd`. The file records `owner`, `acquired_at` and `cwd`.

Acquire is a single atomic create-or-fail, with no check-then-create race:

```python
fd = os.open(path, os.O_CREAT | os.O_EXCL | os.O_WRONLY)
```

```
raven-gitlock.py acquire    # idempotent for the holder
raven-gitlock.py release    # owner only; --force clears a stale lock
raven-gitlock.py status     # holder, acquire time, or "free"
```

A `PostToolUse` hook fires after `git commit` or `git push` and, if the session still holds the lock, injects a reminder to release it. It sits in `PostToolUse` so it cannot interfere with the pre-execution gate.

Unattended flows should acquire and release explicitly around their git sequence rather than rely on reacting to a block.

## Gotchas

- **Stale locks after a crash** persist until `release --force`; `status` shows enough to judge staleness.
- **No session id, no lock.** `acquire` refuses to write an ownerless lock, and the hook fails open, so an unidentified process can still run git.
- **Per clone, not per remote.** Separate clones coordinate through push and pull. Pull-before-push remains the caller's job; the lock does not prevent a non-fast-forward rejection.
- **Atomic create is reliable on local disks**; on network shares it is not guaranteed.
- **A fresh install has no gate until its hooks are registered.** On one new clone, two setup sessions committed freely and one rebased over the other's unpushed work.

The general shape applies to any shared mutable state an agent fleet touches: name the critical section, identify agents by session id, use an advisory fail-open lock keyed on that identity, enforce it at the tool boundary, and keep it separate from switchable guardrails.
