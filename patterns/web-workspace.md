# Web Workspace: The Browser as the Agent's Desktop

## Problem

An agent runtime lives in a terminal, but a personal agent environment needs more surfaces than that: several agent sessions side by side, tasks, status, a wiki, reports to review, and a way for the agent to reach a human who isn't looking. It also needs to know which local services exist and to work from a phone or another machine. Built as one single-page app, these become a monolith where every feature requires understanding the whole.

Raven treats the browser workspace as a small operating system for the agent: a window manager with independent panels, a notification channel the agent can write to from anywhere, a registry of local services, and a thin native shell around it all.

## Panels: a window manager, not an app

The client shell does three things: the WebSocket connection with reconnect, a panel registry with lifecycle dispatch, and a message bus. It has no domain knowledge and is about 220 lines. Every surface is an independent file:

```javascript
Raven.registerPanel('my-panel', {
  icon: '⊞', label: 'My Panel',
  init({ panelEl, toolbarEl }) { /* build DOM once */ },
  activate()   { /* start polls, fetch fresh data */ },
  deactivate() { /* stop polls, hide own toolbar content */ }
});
```

A new panel is one file and one script tag, with no change to the shell or other panels. Server-pushed and local messages travel the same bus (`Raven.on`, `Raven.dispatch`, `Raven.send`), so a panel never cares where a message came from. On reconnect the shell dispatches `_connected` and `_disconnected` and each panel refreshes or tears down its own state. Visibility is a CSS class only, panels share one toolbar they fill and hide themselves, any panel can put a status dot on its sidebar button, and all colours are CSS custom properties that terminal instances also read. The terminal panel, with its several emulators, PTYs, tabs and mobile key bars, shows how much complexity a panel can hold without any of it reaching the shell.

**Gotchas**

- Never set a panel's `display` inline. It overrides the class rule and switching breaks silently.
- On reconnect the server resends every list at once. Clear before rebuilding or duplicates accumulate.
- With a phone and a desktop both connected, a hidden tab's resize overrides the visible one. Check `document.hidden` and send only real dimension changes.

## Notifications: two durabilities, one endpoint

An agent in a terminal can't reach a human who isn't watching. A nightly briefing or a hook's alert scrolls by unseen. Raven gives agents one HTTP endpoint and a Bash CLI over it, so hooks, scheduled jobs and subagents notify with one shell command:

```bash
raven-ui modal "Morning Briefing" "Research complete." --file docs/reports/today.md
raven-ui toast "Render done" "Video ready" --push
```

**Modals are persistent**: stored on disk, sent to every browser that connects now or later, kept until dismissed, rendered as markdown. A briefing written before dawn is waiting when the browser opens. **Toasts are ephemeral**: broadcast, then forgotten. The server splits on type at the entry point, so toasts never reach the persisting function. A shared function with an internal `if (isModal) persist()` turns "toasts never touch disk" into a condition any odd path can break. Separate paths make it structural.

Queued modals pile up while nobody looks, which is correct because silent drops are worse. If that becomes a problem, add a time-to-live, not a storage cap. If the server is down the CLI fails cleanly but the notification is lost.

### Phone push

The modal/toast split already says what deserves to leave the browser, so push needs no second model. **Modals push by default and toasts only with `--push`.** Unanswered agent permission prompts and questions push after a short grace period, and both detectors (an output scanner and a hook) arm the same delayed check, so one prompt buzzes once.

**Push only when nobody is present.** Presence is a visible client that has seen a click, key, scroll or touch in the last two minutes, or the guard in away mode. A visible tab alone is not presence, since a desktop browser left open is always visible. The first version counted only terminal typing, so reading a report at the desk counted as absence and the phone buzzed. Clients now report any interaction (throttled) and re-report on reconnect.

Subscriptions are per device with per-kind preferences. Turn-finished is off by default, because the stop hook fires every turn. Payloads are encrypted to each device, so the relay sees ciphertext. On a phone the UI is a home-screen web app the OS discards freely, so terminals replay server-side scrollback on reconnect, with the emulator's replies to replayed queries muted so they don't reach the shell as input. The service worker has no cache on purpose: with no build step, a cached shell would serve stale JavaScript.

## Service registry: declare, ping, rewrite

A hub accumulates local services, and none of them work from a phone because the URLs say `localhost`. **Each project declares its server in the central project registry** (a `server` field or `servers` array, optionally with a `start` command the dashboard can run, and `"autostart": true` to start it with the hub). Services don't take part in their own registration. The hub pings each in parallel with a short timeout and counts any status below 500 as running, so no `/health` route is needed. For remote access the browser rewrites `localhost` to the host the dashboard is served from, keeping the port. There is no proxy and no DNS. Static build directories are served by the hub itself under `/s/<slug>/`, refusing paths that escape the directory and never serving dotfiles. Their pages must use relative URLs.

**Gotchas**

- **A register command must merge, not replace.** The first CLI assigned a fresh `{url, label}` over the entry and silently dropped a hand-added `start` command, and its `list` read only the single-`server` shape, so array entries were invisible. When the reader supports a richer shape than the writer, tooling drifts toward the poorer one. Keep one writer for the shape the reader expects.
- A liveness probe should accept self-signed certificates, or every LAN HTTPS service reads as down. Comment that it is not a general TLS opt-out.
- Liveness is shallow and registrations are declarative: a crashed server stays listed and reads as offline.

## A word on security

A browser UI that can open terminals is remote access to the machine, and it deserves to be treated that way even when it only listens locally. Local does not mean trusted, and a private network is one layer, not the whole answer. Put access control in the application as well, reproduce an attack harmlessly before fixing it so the fix is tested against the real thing, and log what a new check would refuse before it starts refusing. How Raven's own instance is protected is deliberately left out of this repository.

## Native shell: a launcher around the same UI

A browser tab has no start or stop, competes with other tabs, and reloads (killing live terminals) when you switch between instances. The web UI is already the right interface, so Raven wraps it in a thin native shell (Wails: Go plus the system WebView) and builds no second frontend. **Each instance gets one persistent iframe, toggled with CSS and never removed**, so switching keeps terminal buffers and WebSockets alive. The launcher starts and stops local servers and pings remote ones, reading the fleet's machine registry (see [machine-fleet.md](machine-fleet.md)). Started servers are detached to outlive the launcher, and their PIDs are saved for re-adoption.

**Gotchas**

- **Re-adopt only if the PID is alive and the port answers.** After a reboot a saved PID can belong to something else.
- Kill the whole process tree on Windows, or the server's PTY children keep the port. On Unix, signal the process group.
- Send server output to a log file and tail it. A pipe kills the server with `EPIPE` when the launcher exits.
- GUI apps on macOS and Linux get a stripped PATH. Resolve `node` through the login shell. On Windows, spawn helpers with no window or each status poll flashes a console.

## Related

- [threads.md](threads.md): terminals carry a thread, and events address threads.
- [overnight-pipeline.md](overnight-pipeline.md): the scheduler in the same server.
- [machine-fleet.md](machine-fleet.md): backend switching across machines.
- [interactive-artefacts.md](interactive-artefacts.md): reports and worklogs shown in the workspace.
