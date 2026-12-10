# AI Coding Harness

A reusable set of coding-agent instructions. It ships one entry point and five
universal rule files. Each project keeps its own architecture, tooling, and
local conventions; installing the harness does not add a runtime or change CI.

## Install in another project

1. Open the **target repository** in your coding agent.
2. Copy and paste this prompt as-is:

   > Install the AI Coding Harness in my current repository. Read the README at
   > https://github.com/benjamintam0607/ai-coding-standards and follow its
   > installation steps. Preserve my project's existing rules, flag conflicts
   > before overwriting anything, and show me the final diff.

3. Review the diff. A fresh install adds `AGENTS.md` and the five rule files
   under `.ai/`; it does not install packages or change your code or CI. For
   future sessions, point the agent to `AGENTS.md` if it does not load it
   automatically.

The source repo is public; no GitHub sign-in is required to read it.

### Installation steps for the agent

1. **Identify both repos.** Work in the target project's root. Resolve the
   upstream source to a single commit (use the requested ref, or the upstream
   default branch if none was requested). Read this README and the six core
   files below at that same commit. Read the source separately; do not clone
   it into the target project.
2. **Inspect the target.** Read its existing agent instructions, project
   architecture (including `Architect.md` if present), and any `.ai/` files
   that overlap with the core paths. Identify existing project-only rules
   and which agent entry point the project already uses.
3. **Check for collisions before writing.** Reuse identical core files. For an
   existing `AGENTS.md`, preserve its content and merge in the missing
   reading triggers and precedence rules; do not replace it wholesale. If an
   existing `.ai/` core file differs from upstream, or a target instruction
   conflicts with a universal requirement, show the conflict and resolve it
   with the maintainer before applying the install. On update, use the
   recorded upstream commit to distinguish clean upstream copies from local
   edits; a clean copy can be replaced with the new upstream version. Apply
   the upstream `AGENTS.md` changes to the harness guidance while preserving
   local sections. If the previous source cannot be verified or an edit
   overlaps local guidance, treat it as a collision.
4. **Install the six core paths.** Copy the five `.ai/` rule files unchanged.
   Copy `AGENTS.md` if absent, or apply the merge from step 3. Record the
   source URL and exact commit in the target `AGENTS.md` as one provenance
   line: `<!-- AI Coding Harness: <repo-url>@<commit-sha> -->`.
   Keep project-specific rules in their existing authoritative files. Where
   useful, create or update `.ai/project-context.md` with verified project
   facts and pointers. Do not copy this README over the target README.
5. **Verify and report.** Confirm all five rule files are reachable from the
   target `AGENTS.md`, existing guidance is preserved, and the diff is
   limited to harness documentation. Report the source commit, changed
   files, and any unresolved conflicts. Reinstalling the same commit with no
   local changes should produce no diff.

### Core paths

- [`AGENTS.md`](AGENTS.md) — task-specific reading triggers and rule precedence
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
