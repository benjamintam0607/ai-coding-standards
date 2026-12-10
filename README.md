# AI Coding Harness

A reusable set of coding-agent constraints. It sits on top of the skills from
`setup-matt-pocock-skills`. Matt's setup owns the project's tracker, triage,
and domain-doc configuration. The harness adds five engineering rule files
alongside that configuration in `docs/agents/`, plus one section in the same
root instructions file. It does not install packages or change CI.

## Install in a new project

Run this in the **target project**, starting from the empty repository.

1. **Run the base setup first.** In your coding agent, invoke
   `/setup-matt-pocock-skills`. It sets up `docs/agents/` and an `## Agent skills`
   section in `AGENTS.md` or `CLAUDE.md`.
2. **Add the harness.** In the same repository, paste this prompt as-is:

   > Install the AI Coding Harness in my current repository. Read the README at
   > https://github.com/benjamintam0607/ai-coding-standards and follow its
   > installation steps. Preserve my project's existing rules, flag conflicts
   > before overwriting anything, and show me the final diff.

3. **Review the diff.** Expect five rule files in `docs/agents/` and an
   `## AI Coding Harness` section beside the existing `## Agent skills` section.
   The setup's section and configuration files should not change.

The source repo is public; no GitHub sign-in is required to read it.

### Installation steps for the agent

1. **Identify both repos.** Work in the target project's root. Resolve the
   upstream source to a single commit (use the requested ref, or the upstream
   default branch if none was requested). Read this README and the core files
   below at that same commit. Read the source separately; do not clone it into
   the target project.
2. **Find the existing setup.** Read `AGENTS.md` and `CLAUDE.md` if present.
   Use the root file containing `## Agent skills`; if both contain it, resolve
   conflicting guidance before using `CLAUDE.md` (the setup's preference).
   Check for `docs/agents/issue-tracker.md` and `docs/agents/domain.md`.
   If the setup is missing or incomplete, ask the user to finish it first.
   Read the target's architecture guidance, including `Architect.md` if present.
3. **Check for collisions before writing.** Inspect the five destination
   paths and any existing harness sections. Reuse identical files. On update,
   compare with the recorded upstream commit to distinguish clean copies from
   local edits. Resolve differing files or conflicting requirements with the
   maintainer before writing unless you can verify the differences are clean
   upstream changes. For an older `.ai/` install, also follow the migration
   instructions below.
4. **Install only the harness files.** Copy the five rule files listed below,
   unchanged, to their matching paths. Copy only the `## AI Coding Harness`
   section from this repo's `AGENTS.md` into the selected root file, updating
   it in place if installed. Keep all other sections and the setup's
   configuration files intact. Within the harness section, keep one
   provenance line: `<!-- AI Coding Harness: <repo-url>@<commit-sha> -->`.
5. **Verify and report.** Check all five links from the installed section and
   confirm the `## Agent skills` section and its configuration files are
   unchanged. Report the source commit, changed files, and unresolved
   conflicts. Reinstalling the same commit should produce no diff.

### Upgrade from an older `.ai/` install

- Use the recorded upstream commit to identify the old harness rule files and
  sections. Replace only verified harness content with the new files and the
  single `## AI Coding Harness` section. Remove the superseded `.ai/` copies
  once the new links work. Leave unrelated `.ai/` content intact.
- If `.ai/project-context.md` belongs to the old harness layout, move it to
  `docs/agents/project-context.md`, preserving its content and fixing relative
  links. If the destination already exists or old harness content has local
  edits that cannot be separated safely, surface the collision before writing.
- Check for remaining references to the moved files. Repoint harness
  references and flag any project-owned references that still need updating.

### Core paths

- [`AGENTS.md`](AGENTS.md) — source for the section merged into the target's root instructions
- [`docs/agents/architecture.md`](docs/agents/architecture.md) — module ownership and dependencies
- [`docs/agents/coding-standards.md`](docs/agents/coding-standards.md) — naming, typing, errors, and abstractions
- [`docs/agents/design-patterns.md`](docs/agents/design-patterns.md) — when patterns help or hurt
- [`docs/agents/testing.md`](docs/agents/testing.md) — unit, integration, and architecture verification
- [`docs/agents/workflow.md`](docs/agents/workflow.md) — understand, locate, plan, implement, test, review

### Optional project context

Use `docs/agents/project-context.md` for engineering constraints specific to
the target project. Link to authoritative project docs or configuration rather
than duplicating them, including the tracker, triage, or domain settings from
Matt's setup. Omit unknown sections rather than guessing.

```markdown
# Project Context

## Stack and conventions
<!-- Link to the authoritative configuration or framework conventions. -->

## Modules and public contracts
<!-- Identify module owners and where callers find their public contracts. -->

## Verification
<!-- Link to the scripts or CI workflow that defines project checks. -->

## Project constraints and exceptions
<!-- Link to architecture/ADRs; record an approved exception with rule ID, scope, and rationale. -->
```

### Agent tools and updates

Automatic instruction discovery varies by tool. If your agent does not load
the selected root instructions file, tell it to read the file explicitly or
add a pointer in the tool's existing entry point.

To update, reuse the install prompt with a desired tag or commit. The copied
rules do not change until the target is updated. Changes to the upstream
universal rules belong in this repo; local constraints belong in the target.

Rule IDs are stable references for reviews and possible future automation.
For example: `ARCH-004` — `orders` reads a private payments table; use the
payments query contract. The harness does not install enforcement checks.
