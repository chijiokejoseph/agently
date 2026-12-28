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
│   └── rules/
│       ├── arc/
│       │   ├── repo-profile.md
│       │   ├── repo-skills.md
│       │   └── search-skills.md
│       ├── formatting.md
│       └── readme.md
├── AGENTS.md
├── LICENSE
└── README.md
```

- `AGENTS.md`: planning, verification, and collaboration rules for AI agents.
- `.agents/artifacts/repo-profile.md`: confirmed project structure, objective,
  stack, tooling, and verification conventions.
- `.agents/artifacts/repo-skills.md`: record of skills installed through ARC
  skill commands.
- `.agents/rules/`: conditional formatting, README authoring, and ARC command
  rules.

## 🧰 Tech Stack

- **Language and runtime:** Not configured by design.
- **Package manager:** Not configured by design.
- **Typing, linting, and formatting tools:** Not configured by design; add the
  tools your project needs and record them in
  `.agents/artifacts/repo-profile.md`.
- **Agent guidance:** Markdown-based rules in `AGENTS.md` and
  `.agents/rules/`, including ARC command rules.
- **Skills:** Optional Agent Skills (`SKILL.md`); successfully installed skills
  are recorded in `.agents/artifacts/repo-skills.md`.

## ⚙️ Agent Run Commands (ARC)

ARC means "Agent Run Command". These equivalent flags are recognized in user
prompts:

- `/arc:repo-profile` (aliases: `/arc-repo-profile`, `/arc/repo-profile`,
  `/repo-profile`): re-inspect the repository and update
  `.agents/artifacts/repo-profile.md` only after explicit confirmation.
- `/arc:repo-skills` (aliases: `/arc-repo-skills`, `/arc/repo-skills`,
  `/repo-skills`): recommend skills for confirmed languages and frameworks,
  install selected skills, and record them in
  `.agents/artifacts/repo-skills.md`.
- `/arc:search-skills <skill or list>` (aliases: `/arc-search-skills`,
  `/arc/search-skills`, `/search-skills`): search for the requested skill or
  list of skills, recommend matches, install selected skills, and record them
  in `.agents/artifacts/repo-skills.md`.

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
6. Run `/search-skills <skill or list>` to find and install skills for a
   specific need.

The lack of configured tooling in the template itself is intentional; add only
what your project requires.

## 📥 Installing into an Existing Project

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
2. Install the template's `.agents/rules/` files under `.agents/rules/` and
   install `AGENTS.md` at the project root.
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
`.agents/rules/`. All contributors and agents should follow the planning,
verification, and scoped-change rules.
