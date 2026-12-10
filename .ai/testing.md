# Testing

## TEST-001: Verify business behavior

- New business logic MUST have unit tests that exercise observable behavior,
  including meaningful failure paths and edge cases.
- Bug fixes SHOULD add a regression test that fails before the fix and passes
  after it.
- Unit tests SHOULD substitute external services, time, or storage at the
  boundary. Use integration tests for assumptions about real adapters, schemas,
  serialization, and wiring.

## TEST-002: Verify boundaries and compatibility

- Changes that touch module boundaries MUST validate the relevant architecture
  rules. Run existing checks; if none exist, verify affected dependency paths
  and public entry points in the diff and report how you checked them.
- Existing relevant checks MUST continue to pass. When a contract changes
  intentionally, update its tests and cover compatibility or migration as
  appropriate. Do not remove coverage to make a check green.

## TEST-003: Report verification honestly

- Run the target project's configured checks. Start with focused tests and
  broaden coverage when changing shared contracts or wiring.
- In CI, a useful default order is lint, type check, unit tests, architecture
  checks, and integration tests. Use only checks applicable to the project;
  prefer automating boundary rules that can be checked reliably.
- Report the commands run and their outcomes. Mark checks you could not run as
  unverified and explain why. Distinguish known baseline failures from failures
  introduced by the change; do not claim a clean run without evidence.
