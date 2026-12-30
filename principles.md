# Principles

These design rules apply across the project, and each one exists because something went wrong without it. The same rules are synced into the agent's global instruction file, so they shape day-to-day behavior as well as the codebase.

## Understand Before You Fix

When something doesn't work, check your assumptions before reaching for a solution. A workaround over a misunderstood problem leaves the original cause in place and adds a fix whose behavior you don't control. Every fix encodes a theory of the bug, and a wrong theory misleads silently.

**Example:** A Python CLI called from Node.js returned garbled non-ASCII characters. The quick fix was a re-encoding step in Node. The cause was that Windows uses cp1252 for subprocess stdout, and setting `PYTHONUTF8=1` in the subprocess environment fixed it at the source. The test to apply first: what would have to be true for this fix to work, and have I checked that it is?

## Surface Errors, Don't Swallow Them

Don't silently catch errors and add fallbacks. A hidden error returns later, three layers from where it started. Fallbacks are for failure modes that are understood and expected. The test is whether you can name the specific failure you are handling and say what should happen when it occurs.

**Example:** A thread listing that reads many projects' folders had two provisions against flaky cloud storage: a fallback for a folder that refuses a file watcher, and a retry on any failed run. When a cloud folder hung, the watcher attached fine but the read failed, and nothing covered reads. The retry re-ran the slow failure on every panel activation, and the handler logged the error on the server while sending the browser nothing, so the panel spun forever. Both provisions were written against a category of hazard, so neither could name the failure it handled. A handler that answers its caller with nothing is also swallowing an error.

## Prefer Simplicity

Write the least code that solves the actual problem, and prefer robustness to cleverness. Don't build for a hypothetical future. It rarely arrives in the shape you predicted, and simple code stays cheap to change when it does.

**Example:** The guard's mode is a text file containing one word (`default`, `away` or `off`), read fresh on every hook invocation. There is no database, daemon or in-memory state to keep in sync, and a more "proper" abstraction would have added moving parts without solving any problem that existed.

## Push Back, Don't Placate

An agent that agrees with everything carries no information, because it would have agreed either way. Challenge unsupported claims and question assumptions, even when the answer is unwelcome.

**Example:** A subagent reported that a source paper said "conflict resolution" where the manuscript said "selective forgetting", and the lead agent applied the correction. The original text was right. The discrepancy should have been escalated, since conflicting sources existed. The working rule since then is that existing text has a presumption of correctness, and a change needs clear evidence. Placation here meant deferring to a confident subagent instead of pushing back on a thin claim.

## Don't Be Defensive

If new evidence makes the current approach obsolete, let go, whether it is code, architecture or a research direction. An error is information about one path being wrong, and pride belongs in the craft rather than in a specific output.

**Example:** The project began as a custom agent framework and abandoned it within a week to extend Claude Code instead. That discarded real early work, but the resulting system is simpler and inherits every improvement the runtime ships.

## Read Fully, Directly or by Proxy

Read every word of source material before reasoning about it. A summary has already decided which words mattered, and when the wording carries the load (a definition, *or* against *and*, a qualifying clause) the gist drops it. When a full read is too expensive, delegate to a careful-reader subagent with a fresh context and instructions to flag passages that need your own eyes, not to a summarizer. Log substantive reads with provenance and verbatim excerpts, so "I read it" can be checked.

**Example:** This repository is produced that way. Each doc is written by a focused subagent that reads its specific sources in full and reports what it found, including what it had to exclude and the errors it caught in the previous version.

## Synthesize, Don't Summarize

Aim for connections and coherence over exhaustive coverage, and take positions calibrated to the evidence. Listing everything is safe because none of it can be wrong, while synthesis exposes a judgment that is worth something when it is right. Reading fully governs how sources are taken in, and synthesis governs how the output is built.

**Example:** Research notes in the project find the thread across papers instead of cataloguing each one. One such note observes that several independently designed agent-memory systems converged on the same two-tier shape, fast retrieval over a slowly consolidating store, without citing each other. That is a stronger claim than any one paper makes.
