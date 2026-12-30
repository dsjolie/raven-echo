# Field Notes

Short tips from problems solved while building Raven: a local web workspace that hosts agent terminals, spawns helper processes, runs unattended jobs and shares a repository across machines. Each note gives the tell, the cause and the fix. Most of them apply to anyone who wraps an agent runtime in their own tooling.

## Agent and terminal integration

**Track agent state with a hook and an output match together.**
A UI that shows whether each terminal's agent is idle, running or waiting for permission has no internal API to ask. Use the runtime's lifecycle hooks as the precise signal (the permission hook's payload even names the tool), and a regex over the terminal output as the fallback for events the server missed, for example while it was restarting. Match against a sliding window of ANSI-stripped output, because escape codes interleave with the text and a prompt can arrive split across chunks. For a one-off marker such as a launch banner, scan each whole new chunk plus a short tail of the previous one instead: a resumed session prints its banner and then its whole history in one burst, and the banner has left a fixed window before the test runs. Require two markers at once (the prompt's separator row and its question line) to keep false positives down. Keep the state on the server and broadcast changes; browser tabs are views.

**The stop hook fires every turn, not when the agent exits.**
Don't act on it for UI state; log it for diagnostics. For exit, wait for the host shell's prompt to reappear, which confirms the agent is really gone. Clear a pending-permission flag on user input, since the agent's reply to the decision has no distinctive pattern.

**Submit PTY commands with the shell's submit key.**
Writing `command\r\n` into a PowerShell PTY shows the `>>` continuation prompt and hangs, because the `\n` reads as a request for another line. A PTY is a terminal device, so send the key a user would press: `\r` for PowerShell and cmd, `\n` for bash and zsh. Branch on the shell, not on the OS.

**A server started inside an agent session passes that session to every terminal it spawns.**
The tell is that every agent launched from the web UI behaves as a nested child session. The runtime sets variables that identify the running session, and the server copied them into every child. A self-restart respawned from the same environment, so restarting never cleared it. Delete the session-identifying variables once at the top of the server, before any module loads, so every spawn site and the respawn are covered. Use a fixed list rather than a prefix wildcard, because variables with the same prefix also carry configuration a terminal should inherit.

```javascript
for (const k of INHERITED_SESSION_MARKERS) delete process.env[k];
```

**A restart is not a reset.**
A long-lived process's environment is a snapshot of an ancestor's. If a value differs between a fresh OS terminal and one the server spawned, look up the process tree before touching the variable. The same family includes a stale `PWD` from a POSIX shell: on Windows, strip `PWD` and `OLDPWD` from spawned shells, or tools that trust `PWD` over the real working directory will look for their config in the wrong tree.

**Agent edit tools key files by exact path string.**
Reading `D:/project/file.txt` and then editing `D:\project\file.txt` fails with "file not found" or "unexpectedly modified" even though nothing changed. Use one slash convention for every operation on the same file. A related failure: an exact-string edit cannot find text it just displayed, because the reader stripped the `\r` from CRLF line endings and the editor matches raw bytes. Rewriting the file once in full normalises the endings, and targeted edits work after that.

**Some shell shapes trigger permission prompts regardless of what they do.**
Harnesses flag `cd /path && command` and `$(...)` inside arguments at the syntactic level. Run commands with paths from the current directory, and pass multi-line text through a variable or a literal-text flag. Restructuring the call is more reliable than trying to allowlist each variant.

**Widgets that measure themselves on open need a real layout pass first.**
After a terminal-emulator major upgrade, the scrollbar silently failed to render and reconnect output appeared twice. The new scrollbar initialises from a `ResizeObserver`, which never fires if the first `fit()` runs synchronously after `open()`; defer it to `requestAnimationFrame` (`setTimeout(0)` runs before layout). For the doubled output, register the widget as reachable only after `open()` returns, so data handlers that look it up discard anything that arrives early.
## Processes, ports and restarts

**Launch the server process directly, not through a wrapper.**
If stopping a server leaves its port occupied and the next start fails with `EADDRINUSE`, you probably killed a wrapper (`npm start`, `npx`, a shell script) whose child kept running. On Windows killing a parent does not kill its children. Run `node server.js` directly so the PID you manage is the PID that owns the port, or use a process manager that signals the whole tree.

**Best-effort binds degrade silently on restart.**
A server that binds several addresses and treats the extra ones as optional will, after a quick restart, find a port the old process has not released yet, log once and run with only some of its listeners: alive locally, dead to everyone else. Retry `EADDRINUSE` briefly with a loud log on each try and on giving up, close every listener explicitly before the old process exits, and log a persistent failure (the address no longer exists) without retrying. The primary bind gets the same short retry for the restart race and then crashes, and any other error on it is fatal at once, because there is no server without it.

**Respawn with the interpreter you are running.**
A self-restart that runs bare `node` through a shell depends on the PATH it inherited, which a desktop launcher or a version manager can leave without `node`, and if output is discarded the failed start leaves no trace. Use `process.execPath`, send the replacement's output to a log file, and let the replacement's own bind retries handle the hand-off instead of a shell-and-sleep. Revisit restart code whenever the way an interpreter is installed changes.

**`fs.watch` on a file misses atomic writes.**
A config hot-reload that only acts on `change` events ignores edits from tools that write a temp file and rename it over the target, which most editors and agent editing tools do. The rename arrives as `rename`, and on some platforms the watch stays attached to the replaced file. Watch the directory, filter on the filename, accept any event type and reload after a debounce. Log every reload with what it loaded: a scheduled job that never fires and never logs a miss was never registered.

```javascript
fs.watch(path.dirname(FILE), (_ev, name) => {
  if (name === path.basename(FILE)) debounce(reload, 200);
});
```

**Wait on the worker's end signal, not on its output.**
A subagent can save its file more than once, and a loop that waits for the file to appear will read the first draft. A launched GUI program can be alive for seconds after the launch and then quit at a dialog. Have the writer write a done-marker last, or wait for its report, and compare the size it reports with the file. For a program, read its own log for the point it has reached, and check again at the moment you write down that it is running.

**When a correct fix changes nothing, suspect the serving process.**
A dev server logged a reload and kept serving the old module. Running the edited logic in a fresh interpreter against the same inputs produced the new result, which showed the edit was right and the process was stale.

## Windows and cross-platform

**Call Python from Node by absolute interpreter path, with UTF-8 forced.**
`execFile('python', ...)` resolves through the PATH the server inherited at start, so activating a venv in some terminal later has no effect, and a server launched by a service or launcher gets the system Python. Resolve the interpreter once at startup (active `VIRTUAL_ENV`, then the known venv location, then the system fallback), remembering that venvs use `Scripts\python.exe` on Windows and `bin/python` elsewhere. On Windows, Python's stdio defaults to the console code page, so the first non-ASCII character garbles output or breaks `JSON.parse`. Set the flag on every call.

```javascript
execFile(PYTHON, [script, ...args], { env: { ...process.env, PYTHONUTF8: '1' } }, cb);
```

**`sed -i` is not portable.**
BSD sed on macOS requires a backup-suffix argument, so `sed -i 's/a/b/' file` takes the script as the suffix and errors or damages the file. `sed -i ''` works on BSD; in scripts that must run everywhere, prefer a small Python or write-then-replace step.

**A dismissed Windows firewall prompt creates a silent Block rule.**
The server listens but other devices get no response, which looks exactly like the server being down. The auto-created rule blocks the executable and wins over port-based Allow rules. Find and delete it (`netsh advfirewall firewall show rule name=<program> verbose`), add a port Allow rule scoped to your subnet with `profile=any` so it survives an adapter being reclassified, and expect the prompt again whenever an upgrade moves the binary.

**Link skill folders with junctions on Windows and symlinks elsewhere.**
Junctions need no Developer Mode, and the sync script can dispatch on platform with one shared config. Junctions are not symlinks to Python: `Path.is_symlink()` returns `False` for them, so verification needs its own check.

**Git Bash is not cmd.**
Run batch files as `./script.bat`; the backslash form is parsed as an escape. Redirect to `/dev/null`, because `2>NUL` creates a file called `NUL`.

**Give each machine a stable friendly name.**
Per-machine state files committed to a shared repo need a readable key. Map `hostname` to a short name in a registry file, so paths survive reinstalls and adding an entry becomes the explicit act of joining a machine to the fleet. If hostnames carry identifying detail, gitignore the registry or redact it before publishing. See [machine-fleet.md](../patterns/machine-fleet.md).

**Test setup scripts on a blank clone.**
Sync scripts written for an established machine failed on a fresh clone because they required a gitignored registry file and a global instructions file that did not exist yet. Have setup create minimal versions first.

## Sync folders and git

**Keep git repositories out of cloud-synced folders.**
On Windows a sync client holds handles on files while it uploads them. The tells are intermittent and look unrelated: builds failing with a sharing violation, atomic writes leaving `<name>.tmp.<pid>.<n>` orphans because the rename lost the race, and git failing with `Invalid argument` or `Permission denied` on object writes that succeed on retry. Marking `.git` as sync-ignored did not stop them; moving the clone out of the folder did (no instance in the eight weeks after the move, as of the end of December 2026), which points strongly at the client without fully proving it. Put the clone on a local disk, let git carry tracked files, and back up untracked ones with a one-way copy into the synced folder. If a tree must stay synced, add ignore rules for temp patterns and build output, pause the client for heavy builds, and sweep orphans with a dry-run-by-default script that matches only the orphan pattern and skips files younger than a few minutes.

**Probe before you retry a transient git failure.**
`git hash-object -w <file>` writes a real loose object without touching the index or HEAD. Run it in the window between failure and retry: if it succeeds, the write path is fine and the single operation was unlucky; if it fails, stop. A retry that succeeds first destroys that distinction. Never delete things inside `.git/objects` to tidy up after a failure; hand a second failure to a human. If the failure happens in unattended runs, add the probe to the unattended allowlist in the same change, or it will never run where it is needed.

**Pre-declare what would falsify a suspicion.**
For an intermittent fault, write down before the test what result would convict a suspect and what would acquit it, then honour the result without re-arguing it. Log each instance with what happened in the seconds before, not only the error text; that is what let two plausible profiles be falsified instead of lingering. Before counting a clean streak after an intervention, check where the last failure sits relative to the first clean day: a streak that starts after the problem had already stopped measures the new base rate, not the fix. Keep the count in one place, or have each record name where the other lives. More in [instrument-trust.md](../patterns/instrument-trust.md).

## Prompts, config and models

**A prompt fix is not in force when you commit it.**
When an automated run repeats the exact failure a prompt change targeted, check whether the run received the change before rewriting the rule. The run reads the prompt from its own checkout, which may predate your commit (a branch that missed its merge, a pinned ref, an image built earlier). A miss means the problem is propagation, not wording; a hit makes the run a real test of the rule. Record which run is a fix's first genuine test. A documented guarantee such as "the branch merges main at the start of every run" describes a mechanism; verify it per run if a fix depends on it.

```bash
git show <run-commit>:path/to/prompt.md
```

**A config change tested in a running process tests nothing until it reloads.**
Many tools read their settings once at startup. A permission rule added while a session ran "failed", and the same rule worked after a restart. Find out when the process loads the file and put the restart in the instructions; when a change seems not to work, compare the file's modification time with the process's last load before rewriting the change.

**Retiring a scheduled job means editing the job file.**
An agent that overrides a job's text by hand each night leaves the schedule describing behaviour that no longer happens.

**An identifier that does not resolve may be a different kind of identifier.**
Short commit hashes and session-id prefixes have the same shape, so a failed `git show` on a cited token says only that it is not a commit, not that the citation is wrong. Search the token across the repo and see how other citations frame it before "correcting" it. The mirror case: a number that always resolves, such as an item's position in tonight's list, is not an id. Read it against the list it was written from.

**Redact before you read another session's transcript.**
A secret the user pasted into a session is plain user text in its transcript, and nothing marks it. A filter that prints whole user turns puts the key into the reading session's context and transcript too. Run a redaction pass over the extract first, and count matches before printing turns from a session that handled credentials.

**Serve local models offline-first.**
An image server with fully cached weights started failing every cold load because the loading library sent an online HEAD probe to a gated repo first, and an expired token turned that into a "repository not found" error. Set `HF_HUB_OFFLINE=1` (or your stack's equivalent) in the service environment, and unset it only in the attended workflow that refreshes the token and pulls new weights. The same audit applies to licence checks, update checks on boot and package installs at service start: each makes a local service depend on someone else's server and on your credentials staying fresh.
