# Machine Fleet: One Hub, Many Machines

## Problem

The same agent hub (repo clone, workspace server, agent sessions) ends up running on several machines: an always-on desktop, a laptop that is off overnight, a Mac or two, a small edge server. That raises fleet questions. Which machines exist and what can each do? Which are up? How do you drive machine B's UI while sitting at machine A? The aim is to answer them without building a distributed system, and without the machine list drifting apart across the places that need it.

## Approach

### One git-tracked registry

One JSON file at the repo root maps OS hostname to everything fleet-level: friendly name, platform, role (`hub`, `spoke`, `edge`), VPN address, availability (with a structured off-hours window for machines that are off on a schedule), capabilities, and a reserved proxy port.

```json
"HOSTNAME": {
  "name": "studio", "platform": "macos", "role": "spoke",
  "availability": "always-on", "capabilities": ["tts-server:8000"], "proxyPort": 3012
}
```

**Git-tracked means it propagates on pull, and every reader uses this one file**: the fleet status card, the reverse proxies, the desktop launcher. Before unification the launcher kept its own list, and the two drifted. Every reader falls back to the raw hostname if the registry is missing or unparseable, so a new machine works immediately. Schema changes stay additive, because readers ignore fields they don't know.

Liveness folds a quick HEAD ping with availability into `up`, `down` (should be up and isn't), `scheduled-off` (inside its off-hours window), `expected-off` or `unknown`. **A machine that is off on schedule renders grey, not red.** Red for expected states trains people to ignore red.

### Channels chosen by what's moving

For each piece of cross-machine state, ask whether it is shared truth or per-machine, and how hot it is.

- **Git** carries durable shared truth: the registry, threads, docs, memory.
- **Direct HTTP over the VPN** carries control: liveness pings, event doorbells, dispatch signals. Control should be pushed, not polled from an inbox. A build dispatch wants sub-second latency even if the build takes minutes, so don't confuse a task's duration with its signal's latency.
- **A shared folder** carries bulk data such as build artifacts, and nothing that steers behaviour.

**Keep the fleet on a private network and publish nothing by default.** Network placement is a first layer and should not be the only one. Let trust follow keys rather than addresses, and keep the list of what is trusted out of the repository that every clone can push to.

### Backend switching: port per machine

To use machine B's UI from A, A reverse-proxies to B, and **the port scheme does the routing**. Every machine has a globally unique proxy port, and every server binds every machine's port. So `<any-host>:3012` always means the same machine, whichever host you connect through, and links compose through switched views with no special cases. A machine's own port redirects to its real UI instead of proxying to itself.

**The proxy serves the remote machine's own frontend.** A local frontend talking to a remote data plane reopens version skew and needs backend selection in every fetch and WebSocket. Whole-UI proxying keeps client and server paired by construction. A stale spoke shows its stale UI, which makes staleness visible.

**Proxied clients can't edit.** The proxy marks each request with the machine it came through, and the backend rejects mutations that would land in its working tree while the human is actually working in another machine's tree. The client mirrors this with a persistent "via <machine>" badge. The server enforces the block; the client only displays it.

## Gotchas

- **A field that describes the backend lies through a proxy.** A backend without certificates said "my links are HTTP", but a switched view connects to the proxying host's TLS listeners. The proxy now stamps its own scheme on every response and the client prefers it. A backend-served UI reasoning about the host it is viewed through will be wrong whenever the two differ.
- **The registry is read per request, but proxy ports bind at startup.** A new machine appears in the card at once, but its port needs a restart. Report the actually-bound set and link only to live ports.
- **The firewall rule's shape decides rollout cost.** A program-scoped allow rule covers new ports automatically, but it is keyed to the binary's path and breaks when a runtime upgrade moves the binary. Per-port rules mean an edit on every machine for each added one.
- **Spokes take server changes on pull plus restart**, while CLIs take them on the next run.
- **Model availability from the start.** Dispatch, retries and status all consume it. A retry scheduled at a machine's known boot time doubles as its liveness probe.
- **Devices outside the private network** (a headset, for example) should get a deliberate, temporary opening that is gone again at the next start.
- **A fix to a shared file on one clone can break the others.** One machine's commit added a missing entry to a shared configuration mapping, and the same entry made another clone's sync refuse to write anything. When another machine's fix touches a file this one also reads, run the incident's own check here before writing it up.

## Related

- [fleet-memory.md](fleet-memory.md): the memory index across machines.
- [threads.md](threads.md): per-machine sidecars and cross-machine events.
- [web-workspace.md](web-workspace.md): the desktop launcher that reads this registry.
