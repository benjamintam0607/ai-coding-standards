# Coding Standards

Follow the target project's language conventions and configured formatter,
linter, and type checker. Discover their commands from project configuration
rather than assuming a toolchain.

## CODE-001: Readability and typing

- Use names from the project domain. Keep functions focused on one job and
  flatten nested conditions where it makes the normal path easier to follow.
- Use the project's supported type system to express public contracts and
  important invariants. Narrow untrusted inputs at their boundary instead of
  bypassing type checks with unchecked casts.
- Prefer composition when behavior can be shared without introducing an
  inheritance hierarchy.

## CODE-002: Error handling

- Handle expected failures explicitly at the layer that can recover or report
  them. Preserve the underlying cause when translating an error.
- Keep error behavior consistent with the public contract. Do not silently drop
  failures or put secrets or sensitive input into diagnostics.

## CODE-003: Necessary abstractions

- Introduce an abstraction only to solve a problem that exists now or to protect
  a clearly identified boundary.
- Search for an existing implementation before adding a helper. Keep one-off
  logic local when moving it would hide its purpose.
- When replacing behavior, remove the old implementation only after checking
  for callers that still need it. Keep unrelated cleanup out of the change.
