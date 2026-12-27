# agently

`agently` is an agent starter template, initially built for personal use and
shared for other developers who may find it useful.

The repository is intentionally minimal. Source code, a programming language,
package manager, typing, linting, formatting, verification tooling, and tests
are not configured yet because those choices depend on the project being
started. Add the tools and structure that fit your project.

## Repository Contents

- `AGENTS.md`: planning, verification, and collaboration rules for AI agents
  working in this repository.
- `.agents/`: agent support files, including rules, skills, and the confirmed
  project profile.
- `.agents/project-profile.md`: the confirmed project structure, objective, and
  verification conventions.
- `README.md`: human-facing project documentation.

## Getting Started

1. Copy or clone this template for a new project.
2. Add the source code, language, package manager, and tooling your project
   needs.
3. Run an AI agent from the repository root. On its first run in a repository
   without a confirmed profile, the agent will inspect the repository and ask
   you to confirm or correct the project profile before starting work.
4. Update `.agents/project-profile.md` when your project's structure or tooling
   changes.

The lack of configured tooling in the template itself is intentional; add only
what your project requires.

## Contributing

Read `AGENTS.md` before making changes. All contributors and agents should
follow its planning, verification, and scoped-change rules.
