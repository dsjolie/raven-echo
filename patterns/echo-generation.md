# Echo Generation: Publishing Knowledge from a Private Repo

## Problem

Private projects accumulate useful knowledge: decisions with real rationale, fixes that took hours, patterns that work for non-obvious reasons. Copying the repo and redacting it is error-prone, since one missed reference leaks and the copy diverges at once. Filtering requires knowing exactly what is private, and that knowledge is usually implicit, so a sanitizer guesses and guesses leak.

## Approach

**Generate, don't filter.** The generator reads the live project and writes new prose about what exists and why into a separate public repository. No private text is copied, and the private repo's history and working state are never exposed.

Two files steer it:

- **A source map** lists, for each output document, the project files to read and the key ideas to extract. It keeps context pressure manageable and stops the generator wandering.
- **An output guide** sets voice and privacy rules. It names what to exclude: personal names and usernames, project names other than Raven, absolute paths, content from memory or task files, and credentials. It names what to include: relative repo paths, technical detail, short illustrative code. Vague rules ("no personal information") give inconsistent results; named ones are checkable.

The guide also sets scope. The echo's value is the general approach someone could reuse when building their own agent environment, and breadth hides it. Tips from problems solved along the way belong in, briefly: the tell and the fix, not the investigation, written as a general trick without the figures and machine details of the incident it came from. A new lesson goes into an existing doc before it gets a file of its own.

```
## patterns/hook-system.md
- web-ui/hooks/raven-guard.js    # complex hook with mode-based gating
- web-ui/hooks/gitlock-nudge.js  # advisory PostToolUse example
Key ideas: exit-code API, state read at invocation time, guidance messages to the model.
```

### Scripts: copy clean or report dirty

Scripts are the only verbatim content. Each candidate is checked for specifics: absolute paths, usernames, machine identifiers, unparameterised project values. A clean script is copied unchanged. A dirty one is not copied, and the generator reports the failing lines. **Auto-sanitizing is prohibited**, because it hides the fact that the script was not written portably; the fix belongs at the source.

## Implementation

The skill runs in four phases:

1. **Survey** the source map and read just enough to model the project.
2. **Generate** in dependency order: README and architecture, then principles, then patterns and solutions. Read only each document's listed sources, write it, move on.
3. **Update the visual overview**, a standalone HTML landing page that can be served from the output repo.
4. **Verify scripts** against the specifics rules.

```
echo-repo/
  README.md  architecture.md  principles.md  history.md
  patterns/            # one file per general pattern
  solutions/field-notes.md
  scripts/             # verbatim clean scripts
  overview.html
```

This document is itself an echo output, generated from the skill's `SKILL.md`, source map and output guide.

## Gotchas

- **Large projects exceed one session.** Split the run: architecture and principles first, then patterns and solutions.
- **Phrasing varies between runs.** The output is a snapshot of current understanding, and the output repo's git log is its history.
- **Scope needs judgment, not just a map.** Routine endpoints, boilerplate and one-machine specifics do not belong. The test is whether a builder of a different agent extension would recognise a pattern worth knowing.
- **The echo is not documentation.** Internal docs explain the what for maintainers; the echo explains the why in terms that generalise.

The echo sits next to spec-driven development. A spec repo shares intent so others can regenerate an implementation; an echo shares understanding so others can recognise and adapt patterns. An agent reading [hook-system.md](hook-system.md) should have enough to build an equivalent in a different project without the source.
