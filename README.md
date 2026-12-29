# 🧭 agently

`agently` is a starter template for building projects with AI coding agents.
It is initially designed for personal use and shared for other developers who
may find it useful.

The template is intentionally minimal. Source code, a language, package
manager, typing, linting, formatting, verification tooling, and tests are not
configured by design; add the tools and structure that fit your project.

## 🗂️ Project Structure

```text
agently/
├── .agents/
│   ├── artifacts/
│   │   ├── repo-profile.md
│   │   └── repo-skills.md
│   ├── rules/
│   │   └── arc/
│   │       ├── arc.md
│   │       ├── conflict.md
│   │       ├── formatting.md
│   │       ├── plan.md
│   │       ├── readme.md
│   │       ├── repo-profile.md
│   │       ├── repo-readme.md
│   │       ├── repo-skills.md
│   │       ├── search-skills.md
│   │       └── timer.md
│   └── scripts/
│       └── validate-arc.sh
├── docs/
│   └── agently.md
├── AGENTS.md
├── LICENSE
└── README.md
```

- `AGENTS.md`: thin root entry point with global rules and ARC loading
  requirements.
- `.agents/artifacts/repo-profile.md`: confirmed project structure, objective,
  stack, tooling, and verification conventions.
- `.agents/artifacts/repo-skills.md`: record of skills installed through ARC
  skill commands.
- `.agents/rules/arc/`: indexed ARC rules for planning, timing, conflicts,
  formatting, README authoring, project profiles, and skill workflows.
- `.agents/scripts/validate-arc.sh`: validates ARC rule structure and flag
  invariants.
- `docs/agently.md`: design notes and rationale for the ARC rule system.

## 🧰 Tech Stack

- **Language and runtime:** Not configured by design.
- **Package manager:** Not configured by design.
- **Typing, linting, and formatting tools:** Not configured by design; add the
  tools your project needs and record them in
  `.agents/artifacts/repo-profile.md`.
- **Agent guidance:** Markdown-based rules in `AGENTS.md` and
  `.agents/rules/arc/`, indexed by `.agents/rules/arc/arc.md`.
- **ARC validation:** `bash .agents/scripts/validate-arc.sh` checks ARC rule
  structure and flag invariants.
- **Skills:** Optional Agent Skills (`SKILL.md`); successfully installed skills
  are recorded in `.agents/artifacts/repo-skills.md`.

## ⚙️ Agent Run Commands (ARC)

ARC means "Agent Run Command". Rules live in `.agents/rules/arc/` and are
indexed by `.agents/rules/arc/arc.md`. The agent loads rules by task tier
instead of reading every workflow for every task:

- **Always:** `arc.md`, `plan.md`, `timer.md`, and `conflict.md` (unless
  explicitly ignored by `/noarc`; `conflict.md` is always active).
- **Code edits:** `formatting.md` before editing code, notebooks, or code
  blocks.
- **On trigger or matching topic:** `repo-profile.md`, `repo-skills.md`,
  `search-skills.md`, and `repo-readme.md`.
- **Editing ARC rules:** `readme.md`.

Canonical trigger flags use the `/arc` prefix, for example `/arc:repo-profile`,
`/arc-repo-profile`, and `/arc/repo-profile`. Bare aliases such as
`/repo-profile` are best-effort convenience forms and yield to conflicts with
other skills under `conflict.md`.

Suppression flags require the `/noarc` prefix: `/noarc/<name>` ignores one rule
file, while `/noarc`, `/noarc/all`, `/noarc:all`, and `/noarc-all` ignore all
ARC rules except the always-active `conflict.md`. Separator variants such as
`/noarc:plan` and `/noarc-plan` are also accepted.

Key commands:

- `/arc` (aliases: `/arc:all`, `/arc/all`, `/arc-all`, `/all`): load all
  non-ignored ARC rules.
- `/arc:repo-profile` (aliases: `/arc-repo-profile`, `/arc/repo-profile`,
  `/repo-profile`): re-inspect the repository and update
  `.agents/artifacts/repo-profile.md` only after explicit confirmation.
- `/arc:repo-skills` (aliases: `/arc-repo-skills`, `/arc/repo-skills`,
  `/repo-skills`): recommend skills for confirmed languages and frameworks,
  install selected skills, and record them in
  `.agents/artifacts/repo-skills.md`.
- `/arc:search-skills <skill or list>` (aliases: `/arc-search-skills`,
  `/arc/search-skills`, `/search-skills`): search for requested skills,
  recommend matches, install selected skills, and record them in
  `.agents/artifacts/repo-skills.md`.

## 🧠 Design Decisions

The template keeps agent instructions small, explicit, and maintainable:

- **Single index, thin root:** `AGENTS.md` keeps global rules and points to
  `.agents/rules/arc/arc.md`; detailed ARC rules are not duplicated there.
- **Tiered context loading:** core rules load for every task, formatting loads
  for code edits, and workflow rules load only on trigger or matching topic.
- **Explicit flag system:** `/arc` flags are canonical, bare aliases are
  best-effort convenience forms, and suppression requires the `/noarc` prefix.
- **Conflict safety:** `conflict.md` compares both flag names and instructions,
  defaults to the competing skill or rule, asks for confirmation, and cannot be
  disabled by `/noarc` flags.
- **Operational timer:** `timer.md` ties time estimates to command timeouts so
  overrunning agent commands are stopped rather than left running.
- **Approval-first workflows:** planning and repository/skill update workflows
  require user confirmation before changing files.
- **Automated invariant checks:** `.agents/scripts/validate-arc.sh` verifies
  that rule files, index entries, trigger flags, and ignore flags stay in sync.

See [`docs/agently.md`](docs/agently.md) for the full reasoning and decision
history.

## 🚀 Getting Started

1. Copy or clone this template for a new project.
2. Add the source code, language, package manager, and tooling your project
   needs.
3. Run an AI agent from the repository root. On its first run in a repository
   without a confirmed profile, the agent inspects the repository and asks you
   to confirm or correct the project profile before starting work.
4. Update `.agents/artifacts/repo-profile.md` when your project's structure or
   tooling changes, or run `/arc:repo-profile` to refresh it with confirmation.
5. Run `/arc:repo-skills` to review and install recommended agent skills for
   your confirmed stack.
6. Run `/arc:search-skills <skill or list>` to find and install skills for a
   specific need.
7. Run `bash .agents/scripts/validate-arc.sh` after changing ARC rule files.

The lack of configured tooling in the template itself is intentional; add only
what your project requires.

## 📥 Installing into a New/Existing Project

If your project does not already contain `.agents/rules` or `AGENTS.md`, run
these commands from the project root to install the template:

```bash
git clone https://github.com/chijiokejoseph/agently.git
rm -rf agently/.agents/artifacts
cp -r agently/.agents .
cp -r agently/AGENTS.md .
rm -rf agently
```

> **⚠️ Warning:** These commands copy the template's `.agents` folder and
> `AGENTS.md` into the current directory. This will overwrite or merge with
> similarly named rules in `.agents` and overwrite an existing `AGENTS.md` if
> they exist.

If your project already has `.agents/rules` or an `AGENTS.md` file, do not run
the commands above. Instead, copy and merge the files from `.agents` and
`AGENTS.md` manually so you preserve your existing rules.

## 🤖 Alternative: Agent-Assisted Installation

If you prefer to let an AI agent handle the installation, run the agent from
your project root and give it this prompt:

```text
Install the rules from https://github.com/chijiokejoseph/agently.git into the
current project.

1. Clone the repository into a temporary directory outside this project, then
   inspect the current project's `.agents/` directory and `AGENTS.md`.
2. Install the template's `.agents/rules/` files under `.agents/rules/`, the
   validation script at `.agents/scripts/validate-arc.sh`, and `AGENTS.md` at
   the project root.
3. Do not copy the template's `.agents/artifacts/` directory. Preserve any
   existing `.agents/artifacts/` and `.agents/skills/` files in this project.
4. If `.agents/rules/` or `AGENTS.md` already exists, merge the template files
   with the existing content. Preserve project-specific rules and instructions,
   and show me the proposed merges before modifying existing files.
5. Follow the planning and approval rules in `AGENTS.md` while making changes.
   Do not modify dependencies, make unrelated edits, or create commits unless
   I ask.
6. Remove the temporary clone after installation, then report which files were
   created, updated, skipped, or left unresolved.
```

> **Note:** Review the agent's proposed changes before approving any merges to
> existing rules or `AGENTS.md`.

## 🤝 Contributing

Read `AGENTS.md` before making changes, and follow the relevant rules in
`.agents/rules/arc/`. All contributors and agents should follow the planning,
verification, and scoped-change rules. Run
`bash .agents/scripts/validate-arc.sh` after editing ARC rules.
