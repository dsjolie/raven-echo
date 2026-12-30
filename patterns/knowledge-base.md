# Knowledge Base: A Wiki Compiled Nightly, Readable From Anywhere

## Problem

Knowledge piles up faster than it comes together. Overnight agents write research reports, skills log improvement notes, and conversations produce insights that never leave the transcript. You end up with many individually correct files and no compiled view or cross-references. Locality makes it worse: if the store lives in one repo, sessions in every other project can't reach it, and you re-derive things you already know.

## Approach

A three-layer wiki, compiled by a nightly librarian and reachable from any project through a thin CLI.

1. **Index** (`knowledge/index.md`): a hand-curated entry point that groups articles by theme with `[[wikilinks]]`.
2. **Topic articles** (`knowledge/topics/<slug>.md`): one per subject, updated in place.
3. **Daily narratives** (`knowledge/daily/YYYY-MM-DD.md`): a reflective entry written nightly that links the day's events to the topic graph.

**Living documents over append-only logs.** An article should read as the current understanding of its subject, not as a list of "learned X on date Y". Git keeps the history. Append-only growth produces a notes file. Updating in place produces knowledge.

**Structure emerges from content.** Articles carry inline `#tags` and there is no folder taxonomy. An article is created when a subject has earned one, not on first mention. Backlinks are computed on demand by scanning files for `[[slug]]`, so there is no graph database or maintained link index. At personal scale the scan costs nothing.

## The nightly librarian

Consolidation runs as a scheduled skill (see [overnight-pipeline.md](overnight-pipeline.md)) and works as a librarian, not a logger:

1. **Gather** the night's cloud outputs and prefetched content, reports written since yesterday, the morning briefing, yesterday's git log, and each skill's improvement notes.
2. **Update topic articles in place.** Enriching existing articles is the default. A new one is created only when a subject stands alone and fits nowhere.
3. **Write the daily narrative** in a diary tone ("what does today mean in the arc of this project", not a changelog), linking liberally to topics.
4. **Promote actionable open threads to tasks.** The narrative carries the context and the task makes it trackable.

**Compile before maintaining**: knowledge growth comes before memory trimming. Future runs read both topics and narratives, so the daily entries connect conversation to durable knowledge, and topic articles are where it settles.

## Access from any project

```bash
rwiki search "delegation"         # full-text search across topics
rwiki get <slug>
rwiki list --tag memory
rwiki add <slug> --tags a,b       # stub; refuses to overwrite
rwiki edit <slug>                 # print absolute path for the native editor
rwiki edit <slug> --append "..."
```

The CLI works from any working directory. A discovery note in the agent's global configuration tells every session it exists, and a narrow allow rule covers `knowledge/**`. For non-trivial edits, get the path from `rwiki edit` and use the runtime's native edit tool. Authorship isn't written into articles. The originating project can be recovered from session transcripts, and an audit scanner flags wiki writes from other projects. The workspace also has a wiki panel with index, page-plus-backlinks and search, rendered in an iframe for style isolation, with wikilinks turned into in-panel navigation.

## Gotchas

- **In-place updates need editorial judgment.** The librarian sometimes drops a nuance or over-synthesizes. `git diff` on the article shows what changed, and the history is the safety net.
- **Wikilinks are flat.** `[[slug]]` maps straight to a file, with no aliases or redirects, so a rename breaks links. Use the backlinks to find them first.
- **Route cross-project writes through the CLI.** Direct edits are possible under the allow rule but bypass slug validation and stub conventions. The audit scanner catches them.
- **Keep the discovery note in sync.** If the CLI moves or its interface changes, sessions stop knowing to use it. An idempotent sync script regenerates the note and should run after any interface change.
- Backlinks are a full scan per page view. That costs nothing at a few dozen articles. Thousands would need a precomputed index.

## Related

- [overnight-pipeline.md](overnight-pipeline.md): when consolidation runs and where its inputs come from.
- [fleet-memory.md](fleet-memory.md): the agent's memory index, the other git-carried store.
- [skill-system.md](skill-system.md): CLIs as the interface agents call.
- [web-workspace.md](web-workspace.md): the panel the wiki is browsed in.
