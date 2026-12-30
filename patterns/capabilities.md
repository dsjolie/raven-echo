# Capabilities Built on the Environment

The capabilities below all sit on the same environment as the rest of Raven: skills, threads, the web workspace, the private network and a few self-hosted GPU services. Each one is specific to one owner's needs, but each contains a design choice that carries over to other agent environments. Every section gives the problem in brief, the decision worth reusing with its reason, and a few short tips from building it. The order runs from the most general choices to the most hardware-bound.

## Chat bridge

The owner already drives the agent from a terminal, so a chatbot for the owner adds little. What adds value is the agent in a shared chat, addressed in context like a secretary, where other people can ask it things too. That has two hard edges. The channel is not the owner: whoever holds the owner's chat account, or whatever text is pasted into a channel, reaches whatever the bridge routes it to. And other people must never reach the agent's working context, which holds memory, open threads, private notes and tools.

**Triage is a pure function.** Every inbound message goes through one rule table keyed on four facts: the sender's tier (owner or other, by platform user id), whether the message is an explicit command, whether the owner's trust window is open, and whether the chat is guarded. No model sees a message before its lane is decided, so the routing step has nothing to inject into. Registered commands run as scripts with a per-tier allowlist and no shell. The owner's free-form messages, while the window is open, become events for a persistent full-context session (see [threads.md](threads.md)). With the window closed, the same message raises a decision modal with Send to session, Drop and Trust 5 min (see [web-workspace.md](web-workspace.md)). Unaddressed messages are logged and never acted on.

**The trust window gates the inbound channel.** Opening it means treating the owner's chat account as the owner's keyboard for five minutes. It opens only from the modal, reached over the private network, or from a keyboard session's CLI, and never from the chat itself, because the channel must not vouch for the channel. The residual risk is written down and accepted. A first version that made every outward action wait for a phone tap was judged "not useful, not smooth" after one live hour, so outbound replies now go straight out, with a recorded condition to re-evaluate before any channel beyond trusted colleagues.

**Other people get material that is public by construction.** Their questions go to a small API loop inside the bridge process, not to the agent session. A session can only be instructed not to use its context, while an API loop given a list of files has no other context to leak. Its world is a cached prefix (the public wiki's index and a one-paragraph abstract per article) plus two read-only tools, `get_article` and `search`, under per-question and daily budgets. What counts as public is decided by a `#private` tag for whole categories and a review stamp: a nightly pass has a cheap model judge every article changed since the last stamp, adds `#private` on a yes and never removes one, then moves the stamp. The lane serves only articles older than the stamp, so a failed night publishes nothing new and a missing stamp turns the lane off. A scrub of addresses and local paths at load catches the long tail.

- **Read a platform's developer terms before designing its adapter.** One planned adapter would have kept a channel log and answered from it, which that platform's terms forbid. Add a column for what a third-party app may store and do with messages.
- **A fail-closed gate needs a visible opener.** The stamp shipped before the nightly pass that moves it, and the lane quietly shrank for days. A count of held-back articles was logged at every start, and nothing read it.

## Deploy by push

Several static sites are rendered on personal machines and served by a small edge server. Each had grown its own upload script. The copies drifted, uploaded only the top level so assets went stale, and logged in with the owner's full account key. Every machine already had git and ssh, so those became the transport.

**A push is the deploy.** Each site gets a bare repository on the edge server, and its `post-receive` hook mirrors the pushed `main` into the web root:

```sh
git --work-tree="$WEBROOT" checkout -qf main
git --work-tree="$WEBROOT" clean -qfdx   # delete everything the push did not contain
```

The live directory becomes an exact copy of the push, which clears the stale pages the old scripts left behind. Pushes log in as a deploy user whose login shell is `git-shell`; that user owns each web root and nothing above it. The hook's text is fixed at setup and never runs a script from the pushed tree. Each machine has its own key, restricted at the key line with `from="<private-net-cidr>",restrict`. The `restrict` matters because `git-shell` alone does not block port forwarding. Revoking a machine means deleting one line.

**Git is the transport, not a history.** The client stages an allowlist of source folders into a temp directory, writes one parentless commit into a persistent local "state" repo, and force-pushes it. Both ends keep exactly one commit. The state repo persists because a fresh repo would send the whole site every time, while one that still holds the previous commit lets git send only changed blobs.

**Mirror semantics are deliberate, so the client guards them.** Files outside git, such as a book's media folder, must be in every push or the live copies get deleted. The client therefore refuses to push when a required file is missing, and, unless forced, when any source file is newer than the rendered index. Each site keeps a few lines of config and sources one shared script, which was extracted when the second site arrived.

- **Check every precondition before the first mutation.** The first setup script ran `chown -R` before checking that the deploy user could traverse the web root's parent, and would have stopped halfway.
- **Test the artefact, not a re-declaration of it.** An early hook test ran a `sed`-transformed copy of the hook text rather than the hook the setup script writes, so it exercised nothing.
- **Scan the staged tree before the first push.** With mirror semantics the push is the publication, so check it for addresses, user paths and private-network details there.

## Audio narration

Reports written by agents are written to be read. Raw markdown fed to a text-to-speech engine has its heading markers and link syntax read aloud, its tables recited row by row, and its long sentences become hard to follow by ear.

**The rewrite into spoken prose matters more than the engine.** A weak engine reading spoken prose outperforms a strong engine reading raw markdown. The rewrite lives upstream: the model that authored the document also writes a `.spoken.md` version, with full knowledge of what the document means, collapsing code to a description, expanding acronyms and narrating a table's finding instead of its cells. A rewrite pass inside the pipeline would re-derive with less context what the author already knew. The pipeline then strips what remains and synthesises. A content-hashed cache keyed on model, voice, steering instructions, format and text makes reruns free when nothing changed. Moving the engine to a self-hosted server made rendering free too, so listening versions are made liberally rather than rationed.

**Pin a voice by conditioning, because sampling cannot hold it.** A voice built from a design prompt plus a seed has no speaker embedding; its identity emerges from each generation's first sampled tokens, and over long renders it drifted audibly. A clone mode that conditions every segment on one reference clip holds the voice, and gives every engine that uses the clip the same voice by construction.

- **Loudness-match every segment to the first in one pass, and clamp the gain.** Chained matching compounds over a long render, and an unclamped gain amplifies a quiet passage into noise.
- **Fail loudly on a missing reference clip.** A fallback to another model would ship a different voice under the same name.
- **A mismatched conditioning pair is a correctness bug.** The reference transcript lacked the final sentence its audio contains, which caused runaway clips and leaked reference text into the output. The fix gave one engine its own complete transcript and left the other engine's files untouched. When two consumers disagree about a shared input, give the one that needs the change its own copy.

## Narrated video

Some outputs work better as a short video: a paper explained in four minutes, a trailer, a walkthrough of a web app. An agent cannot watch or listen to what it makes, a hand-timed edit falls apart when a line is reworded, and a spoken summary of a paper tends to drop hedges that nobody then checks.

**One storyboard is the single source, and the audio comes first.** The storyboard is a JavaScript module in which each shot pairs what is said with what is shown. The narration is rendered before anything else. Each shot lasts as long as its lines plus small pauses, and each line's start time is passed to the visual as a cue, so a rewritten line re-times its own shot and moves the later ones without hand-editing. Pictures are either stills moved with an eased camera, or frame sequences rendered from a page whose `window.render(t)` is a pure function of time. Because the page never sees the wall clock, the motion stays smooth however slow the capture machine is.

**The build checks itself, and every check is a hard failure.** A missing source is an error, never a placeholder. Every narration clip is transcribed by a local recogniser and aligned with its line; substitutions pass, since recognisers mishear names, but added words never pass, because that is what stutters, loops and reference leaks look like. The final file's loudness is measured per shot. A check that can be overridden in the moment tends to be overridden. Review happens on a contact sheet of the whole video, which shows at a glance what a watcher misses. Every non-card shot carries a corner tag saying what the viewer is looking at, and the storyboard's header lists the source's hedges before any line is written.

- **Build the narration track by concatenation.** Each clip becomes a slot running from its cue to the next, joined end to end. An earlier mix with ffmpeg's `amix` grew louder as clips ended, a jump the whole-file loudness figure could not see; the per-shot spread check now fails such a build.
- **Check how a clip ends, not only what it says.** A synthesised clip can stop inside its last word, and a transcript check that forgives substitutions passes "sta-" for "status". Reject a clip whose recognised last word is broken off, or that is still loud in its final fraction of a second while the script's last word is missing from the end of the transcript. Re-check cached clips on every build, so old cut clips are re-voiced.
- **Placeholders ship.** Two "final" encodes went out with a "not made yet" card, which only a contact sheet caught.
- **Look where the project keeps its tools before calling one unavailable.** The first trailer skipped the transcript check because no recogniser was on `PATH`, while one sat in the project's virtual environment.

## Figure generation

Papers need structural diagrams and conceptual figures. Prompting an image model and regenerating does not converge, feedback like "add the missing element" has no reliable way to land, and the result is not reproducible when a reviewer asks for a tweak months later. The self-hosted stack also has no inpainting or img2img, so pixels can only be regenerated.

**Two lanes, chosen by figure type, inside one skill.** A published five-agent design (retriever, planner, stylist, visualizer, critic) is collapsed into phases of a single session. Structural figures go to SVG code, where the critic edits code, connectivity is explicit and the editable source lands beside the PNG. Pictorial figures go to structured JSON captions for a caption-trained image model.

**The caption is the artifact, and the image is disposable.** Same caption plus same seed gives the same image, so iteration becomes surgical caption edits at a fixed seed: to fix a missing element, edit one caption field and re-render while the rest of the scene stays roughly in place. The critic is the same session reading the rendered PNG against a checklist. What lands in the paper's figures folder is the PNG, its caption JSON and a provenance note with the seed, accepted deviations and license flags, so later edits start from the real source. Same-seed renders stay spatially aligned, so regional edits can be done by raster compositing within a style family, with the compose script kept beside the figure. The image server unloads after idle minutes, so the loop takes a keep-loaded lease at the start and releases it at the end (see GPU tenancy (below)).

- **Re-check the whole element list after every edit and for every variant.** One seed silently dropped a person from a two-person scene, and single-field edits can still drift other elements.
- **Guard against helpful props.** Asked for a figure climbing up and over, the model added a ladder and broke the metaphor. Write an explicit no-prop clause when a prop would change the meaning.
- **Recognise a losing clause after two or three rounds.** Models render iconic objects in their canonical orientation, and pushing harder deleted neighbouring elements. Accept the deviation and record it in the provenance note.
- **Check the model's license at generation time.** Open-weight image models are often non-commercial; flag it while the fact is in front of you.

## Clarity pass

An agent drafting papers, chapters and posts produces text that is correct and hard to read. Asked to make it clearer, the same agent also changes what it claims: "suggests" becomes "shows", a concession is cut for flow, a number is rounded. One revision pass also does not finish the job, and the agent that made the edits is the worst judge of them.

**Meaning is an invariant.** The pass changes how things are said, never what is said or how strongly. The invariants are listed and split by how they are checked. A script compares citation keys, cross-references, numbers and quoted strings between versions. A read checks claim strength, concessions and scope, attribution of positions, argument structure and the wording of defined terms. When clarity and meaning conflict, meaning wins and the conflict goes in the report. Clarity itself is measured against a competent reader outside the project who reads once, with no access to the notes or the author.

**The pass loops until it converges, with a different instrument each lap.** Metrics are aimed at a band (word count at or below the original, short sentences under a quarter, sentence-length spread kept), because a sweep that only reverses the last fault overshoots into the opposite one. A full read-through catches paragraph-level faults. A fresh-reader subagent on a judgment-tier model, given only the file path, returns a ranked list of stumbles with quotes and reasons and a verdict, and is not allowed to rewrite. The loop stops when the metrics are in band, a read-through changes fewer than about one sentence in fifty, and the reader finds nothing damaging. Needing four laps signals a structural problem for the report.

- **Edit paragraph by paragraph, never regenerate the file.** Name what each paragraph claims and which citation supports what, edit, then read new against old. Whole-file rewrites are how content goes missing unnoticed.
- **Subordinate before you split.** A qualifying interpolation becomes a clause or parenthesis; only a separate claim with its own support gets its own sentence.
- **Keep the author's corrections as dated before/after pairs.** That anti-patterns file has proved worth more than the general principles. Claim-level loss across laps still needs a claim inventory, which is designed and not yet built. No measure of the author's voice works yet either, so passes on a human's draft stay at light-copyediting depth.

## GPU tenancy

Several self-hosted models (image, speech, a local chat runtime) share one spare GPU. Each loads on demand, each needs most of the card's memory while resident, and none knows the others exist, so whichever loads second dies. The speech backend fails silently at its token limit and still returns HTTP 200, so a long render killed by an image request would have shown up only as truncated audio. The requirement became: never run out of memory, always answer, and make the answer honest.

**Arbitrate at a chokepoint rather than by cooperation.** A lease service where every backend asks before loading was rejected, because it works only if every loader asks, and a bypassed lock is worse than none since it looks like protection. A proxy fronts the backends instead, so admission is a queue in one process and no backend needs changing. The backends must bind localhost, because one reachable directly voids the guarantee. The "smaller first step" of a lease would have required the same client migration anyway.

**Break cleanly instead of shimming.** The door listens on a new address, and old per-service addresses are retired, so a stale client gets connection refused rather than a shim that quietly means something different. Retired paths on the door return 404 with the live route list. Speech now speaks an OpenAI-shaped endpoint, so switching engines is an endpoint change, and chunking for the truncating engine lives behind the door once instead of in every client.

**Admit by budget and expose the wait.** Light routes, such as a small embedding model, are admitted freely. A heavy request waits a short, fixed time, then gets `503` naming the current holder with `Retry-After`. Free memory measured by the OS has a veto. One tenant never unloads on its own, so the door supplies idle reaping, reclaim on demand and lease expiry, and never touches a tenant mid-request. Health reports each capability with its own dependency and remedy.

- **Size a tenant from the OS, never from its self-report.** A backend's own log of its reserved memory overstated what the OS measured, and a budget declared from the log made the veto refuse every request for that tenant.
- **Never hold the admission lock across a slow operation.** Starting a tenant takes minutes, and holding the lock makes callers block instead of getting a quick busy answer. The bug is easy to write and was written more than once in the same build.
- **Say in the client contract that `503` means busy.** Otherwise callers treat back-pressure as an outage and retry wrongly or page someone.

## Spatial client

With agent work running on several machines at once, the useful question is ambient: is anything waiting for me, and where? Tabs are a list and the fleet is not. A headset offers unlimited screen area and spatial memory, and the obvious trap is recreating the desktop in a room where every task is harder.

**Decide what the room is for before rendering anything.** It has three verbs: notice that something changed, turn to it, and converse with the session. Anything else stays on the desktop. The third verb began as "answer", meaning small acknowledgement buttons, and was widened because a prompt-length reply steering a session is the primary work of the seat. Each machine holds a fixed angular slot, and selection never moves anything, so spatial memory is the navigation. Ownership is shown by geometry: each machine has a colour and a rail across its arc, and every panel hangs from its machine's rail.

**Reach peers through a verbatim same-origin pipe.** The client opens `wss://<self>/fleet/<machine>`, and the server hands the socket to the existing reverse proxy, so the peer's protocol arrives unmodified and input works by construction. The first design had a relay, a subscription registry and fan-out. Asking why new piping was needed when machine switching already worked on mobile showed the real constraints: the immersive client cannot navigate without ending its session, and cannot dial a peer's port because a different origin's certificate gets no interstitial. That justified about fifteen lines of server code instead of a relay.

**Derive cues from state, never from the event that announced them.** The client dozes whenever the headset comes off, so an edge-triggered cue dies with the socket. The per-terminal list is state, and every reconnect rebuilds every cue. Peripheral vision is motion-sensitive and hue-blind, so anything demanding attention pulses, and spatialised sound is a primary channel because half the room is behind you. The server had broadcast these events all along; the client had been dropping them.

- **On a device without devtools, instrument before the first run.** Captured errors, rejections and socket transitions go into a ring buffer on a panel summoned where you look.
- **Measure before optimising.** Bandwidth and parsing, the assumed blockers, were orders of magnitude from mattering. Texture memory was the real cost.
- **Render and look before declaring a spatial feature correct.** The rails passed every numeric check, yet a hand-placed panel visibly hung from the neighbour's rail. Test cases that are all defaults miss the hand-arranged case.
