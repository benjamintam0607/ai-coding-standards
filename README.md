# AI Coding Harness

A reusable set of coding-agent constraints. It sits on top of the skills from
`setup-matt-pocock-skills`: that setup
creates the project's issue tracker, triage labels, and glossary/ADR docs; this
harness adds architecture, code, test, and workflow rules on top. It ships one
entry point and five rule files. It does not install packages or change CI.

## Install in a new project

Run this in the **target project**, starting from the empty repository.

1. **Run the base setup first.** In your coding agent, invoke
   `/setup-matt-pocock-skills`. It creates `AGENTS.md` with an `## Agent skills`
   section and `docs/agents/`.
2. **Add the harness.** In the same repository, paste this prompt as-is:

   > Install the AI Coding Harness in my current repository. Read the README at
   > https://github.com/benjamintam0607/ai-coding-standards and follow its
   > installation steps. Preserve my project's existing rules, flag conflicts
   > before overwriting anything, and show me the final diff.

3. **Review the diff.** Expect the five rule files under `.ai/` and new harness
   sections in `AGENTS.md`. The `## Agent skills` section and `docs/agents/`
   from step 1 should not change.

The source repo is public; no GitHub sign-in is required to read it.

### Installation steps for the agent

1. **Identify both repos.** Work in the target project's root. Resolve the
   upstream source to a single commit (use the requested ref, or the upstream
   default branch if none was requested). Read this README and the core files
   below at that same commit. Read the source separately; do not clone it into
   the target project.
2. **Check the prerequisite.** The target must have a `## Agent skills` section
   in `AGENTS.md` and a `docs/agents/` directory from `setup-matt-pocock-skills`.
   If either is missing, stop and tell the user to run that setup first. Then
   inspect the target's existing agent instructions, project architecture
   (including `Architect.md` if present), and any `.ai/` files that overlap with
   the core paths.
3. **Check for collisions before writing.** Reuse identical core files. For an
   existing `AGENTS.md`, preserve the `## Agent skills` section and all project
   content; add the harness sections only. If an existing `.ai/` core file
   differs from upstream, or a target instruction conflicts with a universal
   requirement, show the conflict and resolve it with the maintainer before
   applying the install. On update, use the recorded upstream commit to
   distinguish clean upstream copies from local edits; a clean copy can be
   replaced with the new upstream version. Apply the upstream `AGENTS.md`
   changes to the harness sections while preserving local sections. If the
   previous source cannot be verified or an edit overlaps local guidance,
   treat it as a collision.
4. **Install the core paths.** Copy the five `.ai/` rule files unchanged. Merge
   this repo's `AGENTS.md` harness sections (Core principles, Prerequisite,
   Required reading, Rule precedence) into the target `AGENTS.md`, keeping its
   `## Agent skills` section. Record the source URL and exact commit in the
   target `AGENTS.md` as one provenance line:
   `<!-- AI Coding Harness: <repo-url>@<commit-sha> -->`. Keep project-specific
   rules in their existing authoritative files. Where useful, create or update
   `.ai/project-context.md` with verified project facts and pointers. Do not
   copy `docs/agents/`, this README, or the `Agent skills` section into the
   target.
5. **Verify and report.** Confirm all five rule files are reachable from the
   target `AGENTS.md`, the `## Agent skills` section and `docs/agents/` are
   unchanged, existing guidance is preserved, and the diff is limited to
   `AGENTS.md` and `.ai/`. Report the source commit, changed files, and any
   unresolved conflicts. Reinstalling the same commit with no local changes
   should produce no diff.

### Core paths

- [`AGENTS.md`](AGENTS.md) — entry point, prerequisite, reading triggers, and rule precedence
- [`.ai/architecture.md`](.ai/architecture.md) — module ownership and dependencies
- [`.ai/coding-standards.md`](.ai/coding-standards.md) — naming, typing, errors, and abstractions
- [`.ai/design-patterns.md`](.ai/design-patterns.md) — when patterns help or hurt
- [`.ai/testing.md`](.ai/testing.md) — unit, integration, and architecture verification
- [`.ai/workflow.md`](.ai/workflow.md) — understand, locate, plan, implement, test, review

### Optional project context

Use `.ai/project-context.md` for information that is specific to the target
project. Prefer links to authoritative project docs or configuration over
duplicating them. Omit unknown sections rather than guessing.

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

Automatic instruction discovery varies by tool. If the target agent does not
load root `AGENTS.md`, tell it to read the file explicitly, or add a short
pointer in the tool's documented entry point. Preserve existing tool-specific
instructions and link to `AGENTS.md` instead of duplicating universal rules.

To update, reuse the install prompt with a desired tag or commit. The copied
rules do not change until the target is updated. Changes to the upstream
universal rules belong in this repo; local constraints belong in the target.

Rule IDs are stable references for reviews and possible future automation.
For example: `ARCH-004` — `orders` reads a private payments table; use the
payments query contract. The harness does not install enforcement checks.
