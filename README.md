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
│   ├── project-profile.md
│   ├── rules/
│   │   ├── formatting.md
│   │   └── readme.md
│   └── skills/
│       └── hf-cli/
├── AGENTS.md
└── README.md
```

- `AGENTS.md`: planning, verification, and collaboration rules for AI agents.
- `.agents/project-profile.md`: confirmed project structure, objective, and
  verification conventions.
- `.agents/rules/`: conditional formatting and README authoring rules.
- `.agents/skills/`: optional agent skills, including the `hf-cli` skill.

## 🧰 Tech Stack

- **Language and runtime:** Not configured by design.
- **Package manager:** Not configured by design.
- **Typing, linting, and formatting tools:** Not configured by design; add the
  tools your project needs and record them in `.agents/project-profile.md`.
- **Agent guidance:** Markdown-based rules in `AGENTS.md` and
  `.agents/rules/`.
- **Skills:** Agent Skills (`SKILL.md`), currently including `hf-cli`.

## 🚀 Getting Started

1. Copy or clone this template for a new project.
2. Add the source code, language, package manager, and tooling your project
   needs.
3. Run an AI agent from the repository root. On its first run in a repository
   without a confirmed profile, the agent inspects the repository and asks you
   to confirm or correct the project profile before starting work.
4. Update `.agents/project-profile.md` when your project's structure or tooling
   changes.

The lack of configured tooling in the template itself is intentional; add only
what your project requires.

## 🤝 Contributing

Read `AGENTS.md` before making changes, and follow the relevant rules in
`.agents/rules/`. All contributors and agents should follow the planning,
verification, and scoped-change rules.
