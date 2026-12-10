# Architecture

These are universal rules. The target project's architecture and project context
define what its boundaries are. A folder does not become a module just because
it exists.

## ARCH-001: Cohesion and ownership

- Related business behavior and the invariants it protects SHOULD live together
  under one clear owner.
- A module MUST keep its implementation details private to callers. When adding
  behavior, extend the responsible module before creating a new one.

## ARCH-002: Dependency direction

- Business logic MUST NOT depend directly on frameworks, transport, persistence,
  or third-party SDKs. Keep these at the edges; inject dependencies through
  narrow contracts at boundaries that need them.
- Infrastructure SHOULD implement the contracts needed by business logic.
  Compose concrete implementations at the application's wiring point.

## ARCH-003: Acyclic dependencies

- Dependencies between modules MUST NOT form cycles. Moving an import to
  runtime does not fix a logical cycle.
- Resolve a cycle by reconsidering ownership, moving orchestration to a caller,
  or reversing a dependency through a contract owned by its consumer.

## ARCH-004: Public contracts

- Cross-module interactions MUST use an owning module's documented public
  contract, such as a service interface, supported entry point, or event.
- Callers MUST NOT import another module's internals or directly read or write
  its private tables. Expose a query or a published read model when another
  module needs the data.
- Before changing a public contract, identify its callers and decide whether
  the change is compatible or requires a migration.
