# Agently Design Notes

This document records the reasoning behind the ARC (Agent Run Command) rule
system and the related conventions established in this repository.

## Purpose

The agent needs stable global behavior (planning, timing, conflict safety,
formatting) while keeping specialized workflows available on demand. The design
aims for:

- A small, predictable root instruction file.
- One authoritative index for all agent rules.
- Explicit invocation and suppression flags.
- Safe behavior when flags collide with other skills.
- Low context cost for tasks that do not need every workflow.

## Layout

- `AGENTS.md`: root entry point loaded for every task. It holds broad rules and
  pointers, not copies of ARC rule bodies.
- `.agents/rules/arc/`: all ARC rule files.
- `.agents/rules/arc/arc.md`: index containing trigger flags, ignore flags,
  loading tiers, conflict pointer, and validation guidance.
- `.agents/rules/arc/readme.md`: meta-rules for adding or changing ARC rules.
- `.agents/artifacts/`: confirmed repo profile, installed skills, and other
  per-repository artifacts.
- `.agents/scripts/validate-arc.sh`: automated checks for ARC structure.

## Rule File Anatomy

Each ARC rule file has:

- A `## Trigger` section listing `/arc:<name>`, `/arc-<name>`, `/arc/<name>`,
  and the bare `/<name>` convenience alias (except special index or meta
  files).
- Either an `## Ignore Flag` section or, for always-active rules like
  `conflict.md`, an `## Always Active` section.
- The rule body, scoped where relevant with `Applies to:`.

Exceptions:

- `arc.md` uses the plural `## Ignore Flags` section and table for the shared
  ignore flags.
- `readme.md` has no trigger or ignore flag because it documents the system.
- `conflict.md` has trigger flags but no ignore flag because it must remain
  active to adjudicate conflicts.

## Flag Design

### Trigger flags

- `/arc`-prefixed flags are canonical: `/arc:name`, `/arc-name`, and
  `/arc/name` are equivalent.
- Bare `/<name>` flags are best-effort convenience aliases. They are kept for
  familiarity, but they are the main source of collisions with other skills and
  commands, so the `/arc`-prefixed forms should be preferred.
- `arc.md` has whole-folder triggers `/arc`, `/arc:all`, `/arc/all`,
  `/arc-all` (plus best-effort `/all`).

### Ignore flags

- Ignoring requires the `/noarc` prefix; an unprefixed name never disables a
  rule.
- Canonical forms are `/noarc/<name>` per rule and `/noarc/all` for the whole
  folder. Separator variants `/noarc:<name>`, `/noarc-<name>`, `/noarc:all`,
  and `/noarc-all` are accepted and documented once in `arc.md` rather than
  repeated in every rule file.
- `/noarc/arc` ignores the index's all-rules expansion instructions.
- `readme.md` has no ignore flag.
- `conflict.md` cannot be ignored, even with `/noarc/all`.

## Loading Strategy

Loading every ARC file on every task is expensive and dilutes attention. The
system uses tiers instead, verified against the `Load` column in `arc.md`:

- Always: `arc.md`, `plan.md`, `timer.md`, `conflict.md` (unless explicitly
  ignored; exception: `conflict.md` is never ignored).
- Code edits: `formatting.md` is loaded before editing code, notebooks, or
  code blocks.
- On trigger or matching topic: `repo-profile.md`, `repo-skills.md`,
  `search-skills.md`, `repo-readme.md`.
- Editing ARC rules: `readme.md`.
- `/noarc/all` reduces the required set to `conflict.md`.

`AGENTS.md` requires the agent to verify that the files required for the task
are in context and to report that check.

## Planning and Approval

`plan.md` is globally active. Every task starts with a proposed plan and waits
for user approval; only the exact keyword `NO PLAN` skips this. This prevents
unapproved or overly broad changes and keeps work scoped to what was agreed.

## Timer and Command Timeouts

`timer.md` is globally active and requires a `Time estimate:` line first in
every response plus tracking of actual elapsed time. Its main operational
purpose is not ceremony: it exists to stop long-running agent commands that
overrun their time limit. The estimate acts as a runtime budget, long commands
must be run with explicit timeouts, and overrunning commands must be stopped
rather than left running. If the timer expires before completion, changed files
are re-read to surface unfinished or newly introduced problems. Actual elapsed
time is reported at completion.

## Conflict Resolution

`conflict.md` protects other skills and commands from being hijacked by ARC:

- Conflicts are checked by both flag name and instruction content.
- Flag-name collisions are most likely with bare aliases (for example another
  `/repo-profile` or another `formatting` flag versus ARC `/formatting`).
- Instruction conflicts can involve any flag form (for example an ARC command
  alongside `/terminal`).
- On any conflict, the agent defaults to the other skill or rule, pauses, and
  asks the user to confirm before continuing.
- `conflict.md` is always loaded and applied, including under `/noarc/all`,
  because ignoring other ARC rules must not disable conflict safety.

## AGENTS.md Debloating

ARC rule bodies and flag lists live in `.agents/rules/arc/`, not in `AGENTS.md`.
`AGENTS.md` only points to the index, states the loading/verification
requirement, and preserves non-ARC sections. Duplicating rules would drift out
of date and make the root instructions harder to maintain.

## Repository-Specific Workflows

On-demand ARC workflows support project discovery and skill management:

- `repo-profile.md`: inspects the repository and proposes field-level profile
  updates in `.agents/artifacts/repo-profile.md`; nothing is written without
  explicit item-level confirmation.
- `repo-skills.md` and `search-skills.md`: recommend and install skills for the
  confirmed stack or user-requested targets, track installed skills in
  `.agents/artifacts/repo-skills.md`, use temporary workspaces outside the
  project, never overwrite `AGENTS.md`, and roll back partial copies on error.
- `repo-readme.md`: governs README content, layout, visual presentation, and
  verification.

## Validation

`bash .agents/scripts/validate-arc.sh` checks that:

- Every `.md` file in `.agents/rules/arc/` is listed in the `arc.md` table and
  every listed file exists.
- Every rule file except `readme.md` has a trigger section.
- Every rule file except `readme.md` and `conflict.md` has `## Ignore Flag` and
  its canonical `/noarc/<name>` bullet.
- `conflict.md` has `## Always Active` and no ignore flag.
- `arc.md` documents the shared ignore forms and the always-active exception.
- No invalid `/noarc` flags for `readme.md` or `conflict.md` exist.

## History of Decisions

- Existing `.agents/rules/formatting.md` and `.agents/rules/readme.md` moved
  into `.agents/rules/arc/` with ARC trigger flags.
- The README rule was renamed to `repo-readme.md` so the meta ARC readme could
  own `readme.md`.
- Planning, timer, and conflict rules were extracted from `AGENTS.md` into
  dedicated ARC files while staying globally referenced.
- `arc.md` was added as the all-rules entry point, and the old duplicate ARC
  flag list was removed from `AGENTS.md`.
- `/noarc` flags were added for per-rule and whole-folder suppression, with
  the `/noarc` prefix required.
- Bare trigger aliases were downgraded to best-effort after collision risks
  were identified, and conflict handling was expanded to compare names and
  instructions.
- Whole-folder loading was replaced with tiered loading, ignore aliases were
  centralized in `arc.md`, the timer was tied to real command timeouts, and
  automated validation was added.
