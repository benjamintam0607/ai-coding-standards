# AI Agent Instructions

See the [README](README.md) to install or update the harness in another project.

## AI Coding Harness

The project's `Agent skills` section governs skill configuration, including
the tracker, triage labels, and domain docs. The harness adds engineering
constraints; read the rules that apply to the task.

### Required reading

- **Before planning a change:** Read [workflow](docs/agents/workflow.md)
  and `docs/agents/project-context.md` if present. Check instructions scoped
  to the responsible module.
- **Before editing code:** Read `Architect.md` if present (or the project
  architecture document named in project context),
  [architecture](docs/agents/architecture.md), and
  [coding standards](docs/agents/coding-standards.md).
- **Before choosing a pattern or moving a boundary:** Read
  [architecture](docs/agents/architecture.md) and
  [design patterns](docs/agents/design-patterns.md).
- **Before planning tests or completing code changes:** Read
  [testing](docs/agents/testing.md).

### Rule precedence

- `MUST` / `MUST NOT` are requirements. `SHOULD` is the default; explain material
  deviations. `MAY` marks an option.
- Project rules supply concrete module boundaries, tools, and stricter
  requirements. They take precedence over universal defaults where compatible
  with universal requirements. Architecture requirements govern design choices;
  pattern guidance does not override them.
- If an applicable project rule conflicts with a universal requirement, identify
  both rules and resolve the conflict with the maintainer before the affected
  change. Record approved exceptions in the project's ADR location or in
  `docs/agents/project-context.md`, with the rule ID, scope, and rationale.

In reviews, cite the violated rule ID, the affected code, and a concrete fix.
