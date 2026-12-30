# Skill System and CLI-as-API

## Problem

A general-purpose coding agent handles breadth well but knows nothing about your workflows: how your task files are structured, what guardrails you want unattended, how your verification works. That knowledge has to live somewhere the agent finds it, without forking the agent or wrapping every session in a custom prompt. It also has to live in one canonical, version-controlled place, and any manual copy step lets the two copies drift.

The logic behind those workflows has a similar problem. A terminal, a web server, a cron job and an agent hook all need the same parsing and business rules, and writing them twice (or standing up an internal service for a single-user tool) is overhead with no benefit.

## Approach

**A skill instructs; a CLI executes.** Each skill is a directory with a `SKILL.md` (YAML frontmatter plus natural-language workflow instructions) and its supporting material:

```
skills/my-skill/
  SKILL.md            # frontmatter: name + description (the trigger)
  improvements.md     # dated one-liners about gaps seen during use
  references/         # lookup tables, formats, methodology read mid-workflow
  scripts/my-tool     # wrapper: handles venv, platform quirks, output format
  scripts/my-tool.py  # implementation
```

The frontmatter `description` is what the agent matches against the user's request. `SKILL.md` and `references/` are re-read on every invocation, so edits take effect immediately, with no build or restart. `references/` is the home for knowledge that changes often and would bloat the main file.

The skill calls its CLI as an opaque command by relative path. The CLI is self-contained: if it needs a venv, the wrapper activates it. This keeps the agent's shell calls simple (no `source`, no `&&` chains) and avoids patterns the permission layer prompts on.

**One language owns each capability**, exposed through a CLI with a human-readable default and a global `--json` flag for machines. Every other context is a thin courier:

- **Python CLI → Node server.** The web server calls the Python CLI with `execFile`, passes `--json`, and relays the parsed result. Node holds no logic.
- **Bash CLI → HTTP API.** A Bash script wraps the web server's endpoints in named subcommands (`raven-ui modal "Title" "Body"`), so hooks, cron jobs and agents never hand-write curl.

The only contracts that must stay stable are the CLI's JSON output and the HTTP endpoints.

```javascript
function rtasks(...args) {
  return new Promise((resolve, reject) => {
    execFile(PYTHON, [SCRIPT, '--json', ...args],
      { timeout: 15000, env: { ...process.env, PYTHONUTF8: '1' } },
      (err, stdout, stderr) => {
        // stderr carries the Python traceback; without it you get only "exit code 1"
        if (err) return reject(new Error(`rtasks ${args.join(' ')}: ${err.message} — ${stderr.trim()}`));
        try { resolve(JSON.parse(stdout)); }
        catch { reject(new Error(`rtasks: invalid JSON — ${stdout.slice(0, 200)}`)); }
      });
  });
}
```

The subprocess model is not used everywhere. Session transcripts are read-only and high-volume, so the server scans them directly in Node with an mtime-keyed cache. The CLI pattern is for mutable data that must stay consistent across consumers.

## Deployment

Skills live in `skills/<name>/` in the repo; the agent discovers them in its global skills directory. Junctions (Windows) or symlinks (Unix) make the global entry a live link, so no sync step is needed after setup. A registry (`skills/sync-config.json`) maps each skill to `["global"]`, to a project shorthand (deployed into that project only), to `[]` (known but deliberately undeployed), or to an object with a `source` under `refs/` for third-party skills. The sync script warns about skills missing from the registry, because a new skill that silently fails to deploy goes unnoticed for a long time. Its `--clean` flag removes stale links, but only those pointing back into the repo.

## Skills accrete reach

Scripts quietly gain effects outside the project they run in. An audit of the library found 11 of 26 scripts reaching outside their project: into the agent's global config, into other projects' working trees via the project registry, to hardcoded absolute paths, and one shared surface (the wiki) that is cross-project by design. None were malicious, but several were invisible at the call site. Three rules came out of it:

1. **Cross-project writes are explicit.** The target is named as an argument, or the sweep sits behind an opt-in flag such as `--all`.
2. **A script that owns a fenced block of shared global config says so in its skill's docs.**
3. **Derive repo paths from the script's own location** (`Path(__file__).resolve().parent...`). A hardcoded root breaks silently after a clone, a move or a new machine.

The audit is one grep for `Path.home()`, `~/`, `expanduser`, registry lookups and absolute roots, then a read of the matches to separate external reads from external writes.

## Gotchas

- **Discovery is per session.** A newly linked skill is unavailable by name until the session restarts; the agent can still read its `SKILL.md` by path.
- **Instructions are prompts, not code.** "Do X, then Y" with a concrete example behaves consistently; "handle it appropriately" does not.
- **`improvements.md` is a buffer, not a changelog.** Append a line mid-task; promote it in a separate maintenance pass. Editing a skill during its own invocation risks corrupting the run.
- **Encoding needs both sides.** On Windows the console defaults to cp1252. Set `PYTHONUTF8=1` in the `execFile` env and reconfigure stdout to UTF-8 in the script; either alone still corrupts accented text.
- **Venv activation does not survive `execFile`.** Resolve the interpreter once at startup: `VIRTUAL_ENV`, then the known central venv path, then system Python. A server auto-started at boot has a clean environment.
- **Build JSON in Bash with a JSON encoder.** Interpolating markdown with backticks, `$` or non-ASCII into a JSON string breaks; a one-line `json.dumps` call does not.
- **One subprocess per request caps you near ten requests a second.** That never matters for a single user. If it did, the fix would be a long-running process, not a second implementation.

## Related

- [hook-system.md](hook-system.md) — the other extension point, for behaviour that must fire regardless of instructions
- [cross-agent-support.md](cross-agent-support.md) — the same skills and docs feeding other runtimes
