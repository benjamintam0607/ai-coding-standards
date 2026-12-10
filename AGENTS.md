# AI Agent Instructions

This file is the entry point for the AI Coding Harness. Read the rules relevant
to the task; the linked files are the source of truth for rule details.

## Core principles

- Keep related behavior together and dependencies explicit.
- Work through module boundaries and reuse existing capabilities.
- Prefer the smallest design that meets the current requirements.
- Verify changed behavior and report anything you could not verify.

## Required reading

- **Before planning a change:** Read [workflow](.ai/workflow.md) and
  `.ai/project-context.md` if present. Locate the
  responsible module and check instructions scoped to it.
- **Before editing code:** Read `Architect.md` if present (or the project
  architecture document named in project context), [architecture](.ai/architecture.md),
  and [coding standards](.ai/coding-standards.md).
- **Before choosing a pattern or moving a boundary:** Read
  [architecture](.ai/architecture.md) and [design patterns](.ai/design-patterns.md).
- **Before planning tests or completing code changes:** Read [testing](.ai/testing.md).
- **When installing or updating this Harness:** Follow the source repository's
  [README](README.md) when working in the source repo, or the upstream README
  supplied with the install/update request when working in a downstream repo.

## Rule precedence

- `MUST` / `MUST NOT` are requirements. `SHOULD` is the default; explain material
  deviations. `MAY` marks an option.
- Project rules supply concrete module boundaries, tools, and stricter
  requirements. They take precedence over universal defaults where compatible
  with universal requirements. Architecture requirements govern design choices;
  pattern guidance does not override them.
- If an applicable project rule conflicts with a universal requirement, identify
  both rules and resolve the conflict with the maintainer before the affected
  change. Record approved exceptions in the project's chosen decision record or
  `.ai/project-context.md`, with the rule ID, scope, and rationale.

In reviews, cite the violated rule ID, the affected code, and a concrete fix.
