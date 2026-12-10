# AI Agent Instructions

This file is the entry point for the AI Coding Harness. It adds project
constraints on top of the skills set up by `setup-matt-pocock-skills`. Read the
rules relevant to the task; the linked files are the source of truth for rule
details.

## Prerequisite

The project must already have the `## Agent skills` section in this file and the
`docs/agents/` directory, both created by `setup-matt-pocock-skills`. If either
is missing, stop and ask the maintainer to run that setup first.

## Core principles

1. Maintain high cohesion and low coupling.
2. Follow modular architecture.
3. Respect module boundaries.
4. Prefer simplicity over unnecessary abstractions.
5. Write testable and maintainable code.
6. Avoid duplicating existing functionality.

## Required reading

- **Before planning a change:** Read [workflow](.ai/workflow.md),
  `docs/agents/issue-tracker.md`, and `.ai/project-context.md` if present.
  Locate the responsible module and check instructions scoped to it.
- **Before editing code:** Read `Architect.md` if present (or the project
  architecture document named in project context),
  [architecture](.ai/architecture.md), [coding standards](.ai/coding-standards.md),
  and `GLOSSARY.md` for domain terms.
- **Before choosing a pattern or moving a boundary:** Read
  [architecture](.ai/architecture.md) and [design patterns](.ai/design-patterns.md).
- **Before planning tests or completing code changes:** Read [testing](.ai/testing.md).
- **When installing or updating this Harness:** Follow the source repository's
  [README](README.md) when working in the source repo, or the upstream README
  supplied with the install/update request when working in a downstream repo.

## Rule precedence

- Process comes from the project's skills (`docs/agents/*` and the skill the
  request names). Harness rules add constraints on architecture, code, tests,
  and review; they do not replace those skills.
- `MUST` / `MUST NOT` are requirements. `SHOULD` is the default; explain material
  deviations. `MAY` marks an option.
- Project rules supply concrete module boundaries, tools, and stricter
  requirements. They take precedence over universal defaults where compatible
  with universal requirements. Architecture requirements govern design choices;
  pattern guidance does not override them.
- If an applicable project rule conflicts with a universal requirement, identify
  both rules and resolve the conflict with the maintainer before the affected
  change. Record approved exceptions in an ADR under `docs/adr/` or in
  `.ai/project-context.md`, with the rule ID, scope, and rationale.

In reviews, cite the violated rule ID, the affected code, and a concrete fix.
