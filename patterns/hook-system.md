# Hook System and the Guard

## Problem

You want to integrate a coding agent into a wider environment: tell a web UI when a session starts, keep the agent away from patterns that cause trouble, enforce a policy during unattended work. You have no access to the agent's source. Instructions in prompts drift and do not survive context changes, so you need an out-of-band mechanism that fires whatever the agent was told.

## Approach

Claude Code runs a shell command at each lifecycle event (session start, before and after each tool call, permission requests, stop) and passes the event as JSON on stdin. The hook answers in two ways. The **exit code** is the coarse signal: `0` allows, `2` blocks with stderr shown to the agent, and on permission events `1` falls through to normal behaviour. **Stdout JSON** carries a richer decision with an explicit allow or deny and a message.

**The message is part of the API.** An agent that only sees "blocked" has to guess. One told why, and what to do instead, adapts and retries.

Hooks sort naturally by weight:

1. **Notification hooks** forward the event to an external system and exit, fire-and-forget with a short timeout. On `PermissionRequest` an observing hook must exit `1`; exit `0` auto-allows, turning a logging hook into a security hole. Inject a terminal id as an environment variable at spawn so events route to the right terminal.
2. **Guidance hooks** (`PreToolUse`) inspect every call and steer the agent away from known-bad patterns. The guard below is this tier.
3. **Hard-boundary hooks** deny anything that does not affirmatively match a policy. The sandbox workflow Raven built this tier for has been retired, but its techniques carry over: find config by walking up from `cwd` as git finds `.git/` (so the hook deactivates itself elsewhere), normalise slashes and case before containment checks, and protect the hook's own files. Subagents inherit hooks, so a boundary covers them too.

`PostToolUse` hooks cannot block, since the tool already ran, but they can inject `additionalContext` into the agent's next turn. That makes them the place for reminders, such as nudging a session to release its commit lock after `git commit` ([gitlock.md](gitlock.md)). Hooks are registered per event with a tool-name matcher (empty matches all) and run in order.

## The guard

The guard is one `PreToolUse` hook plus a `PermissionRequest` companion. It exists for two reasons. Unattended work cannot issue anything that would prompt, and there is prompt fatigue: routine forms like `cd /path && cmd` or `$()` trigger permission prompts mechanically, users learn to approve without reading, and the prompts that matter go by unnoticed.

### Modes in a file, read per call

```
~/.claude/raven-guard    # "away" | "off" | absent (= default)
```

The hook reads this file on every invocation: no daemon, no IPC, and a change takes effect on the next tool call. An environment variable could not do this, because it is fixed when the session starts. Setting default deletes the file, so a fresh machine or a failed write lands in default, and the file's presence always marks a deviation.

- **Default** gives guidance. A call that would prompt for no reason is blocked with a message showing the form that will not prompt, the agent retries, and the user is never interrupted.
- **Away** adds a whitelist for unattended work; anything else that would prompt is blocked, and the permission hook auto-denies whatever still reaches the approval layer.
- **Off** skips everything except the commit lock, which runs in every mode because it is a correctness mechanism, not a guardrail.

### Data-driven rules

Alongside a few hardcoded rules, the guard loads `guidance-db.json`, a list of `{pattern, tool, message}` entries promoted from the failure log during consolidation. A new guardrail becomes a data edit, and past failures become the guard's operational memory.

Rules are also **tagged by purpose**. The runtime passes its permission mode in the hook input. In its auto mode a classifier approves calls and nothing prompts, so prompt-avoidance rules only block legitimate work. Sessions kept turning the whole guard off to get past them, which removed the safety rules too. Prompt-avoidance rules now skip in auto (data rules opt in with `"skip_in": ["auto"]`); safety and correctness rules fire in every mode. `bypassPermissions` skips nothing, since honouring it would make it a second off switch.

### Read what the shell will execute

The Bash tool's `command` field carries prose as well as code (commit messages, task text, `echo` output, heredoc bodies), and token rules kept firing on sentences that mentioned a pattern. Stripping commit bodies fixed only commits. The working rule is to **blank prose for every content scan, following what the shell will run**:

1. Heredoc bodies, unless an interpreter or `ssh` sits at command position on the header line, or the delimiter is unquoted (so `$()` in the body would execute).
2. Quoted values of `-m`, `-F`, `--message`, `--summary`.
3. Quoted arguments of the task CLI, and of `echo`/`printf` when nothing is piped, in the first command only.

A double-quoted value containing `$()` or a backtick is never blanked, because the shell will expand it. Readers of deny-listed paths and the `$()` rule keep reading the raw command, so they stay on the safe side. Where a rule must match code, anchor it to **command position** (line start, or after `;`, `&&`, `||`, `(`): a rule that shipped without this blocked the commit that shipped it, because the commit message described the construction. Every test suite for text rules needs prose among its negative cases.

### Fail-open, deliberately and accidentally

The commit lock and the time-limited web-approve window both fail open. An advisory lock that bricks a repo, or a parse error that cuts off web access mid-task, is worse than an occasional miss. **Fail-open is right for correctness mechanisms and wrong for security checks.**

The catch: the runtime treats any exit other than `0` or `2` as a hook error and lets the call through. **A security hook that throws fails open**, skipping every check after the throw. A guard edit left half-applied once left a call to a removed function, and every commit from a session holding the lock ran without the guard's later checks while the commit lock, placed before the throw, kept working and hid the hole. Three rules followed:

1. Keep every intermediate state valid, or change the file in one write.
2. Build the new version as an unregistered candidate, test it there, install with one copy, re-test the live hook.
3. Probe after each step with a valid JSON tool call and read the exit code. A malformed probe exits `0` through the parse fallback and looks like success.

### Off is sticky and silent

A guard set to off stays off, and nothing reports it. The mode file was once found reading off days after it was set, and the nightly reports for those days recorded "zero guard bounces" as a property of the night. Any report asserting the absence of guard events should carry the live mode beside it ([instrument-trust.md](instrument-trust.md)). The guard also blocks its own disable command, with guidance to retry the original call first.

### Relation to auto mode

Once the runtime's auto mode existed, every call the guard allowed still passed the classifier, so away mode could only subtract, and unattended sessions rarely stalled on prompts. Away is now a manual mode, and the nights run in default. The lasting lesson from its whitelist is general: **match the parsed command, not the text.** A whitelist that tests for an allowed program or host anywhere in the string passes any command that merely mentions one. Check the program in command position and the parsed host, and treat pipes and command substitution like the compound operators already blocked. Without that, a whitelist restrains a cooperative agent and does not contain an injected one.

## Gotchas

- **A malformed settings file disables all hooks silently.** Confirm a new hook fires with a visible side effect.
- **A rule whose advice cannot be followed induces a bypass.** "Use the built-in Grep tool" pointed at nothing in sessions where a feature flag removed that tool, so agents searched with `awk` and `sed`, which no rule covered. Check the alternative exists where the rule fires, and cover the whole class of commands, not the one you noticed.
- **Latency compounds.** Guidance hooks touch only local files; nothing on `PreToolUse` should wait on the network.
- **A fresh clone has no guard until the per-user settings register it**, which is exactly during machine setup when sessions are most likely to collide.
- **Consent in chat does not lift the runtime's classifier.** Guard edits in auto mode were refused after a verbal go-ahead, so a guard change needs a human at a permission prompt.
