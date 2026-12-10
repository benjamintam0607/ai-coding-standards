# Design Patterns

## PAT-001: Choose a pattern for a concrete problem

Prefer direct code unless a pattern reduces complexity for a current use case
or isolates a real boundary. Name the problem the pattern solves and what it
costs callers. Add an interface where the caller needs a stable contract, not
one for every concrete implementation.

- **Strategy:** Use when multiple behaviors already need to be interchangeable
  under one contract. Avoid when a small conditional is clearer.
- **Adapter:** Wrap an external API, SDK, or incompatible interface to translate
  data and errors at the boundary. Avoid wrappers that only mirror each call
  without protecting callers from anything.
- **Factory:** Centralize construction when choosing variants or enforcing
  construction invariants is complex. Use a constructor or function for
  straightforward creation.
- **Dependency injection:** Pass dependencies explicitly to isolate effects or
  vary implementations. Use ordinary parameters or constructors unless the
  project benefits from an existing container.
- **Repository:** Isolate persistence behind a domain-meaningful contract when
  callers must be independent of storage. Avoid generic CRUD layers that simply
  restate a framework's API.
- **Observer:** Publish notifications when independent consumers need to react
  without the producer knowing about them. Use a direct call when ordering,
  failure, or delivery semantics should stay explicit.
- **Facade:** Offer a small public interface to a complex subsystem. Avoid a
  pass-through layer that leaves callers with the same complexity.
