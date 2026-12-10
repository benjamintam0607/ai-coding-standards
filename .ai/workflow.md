# Development Workflow

This file adds harness checks around the project's own skills. Use the skills
named in `docs/agents/` and `AGENTS.md` for grilling, TDD, and triage when they
apply; the steps below are the constraint gates for code changes.

## WORK-001: Understand, locate, plan

1. **Understand:** Identify the requested outcome, observable acceptance
   criteria, and behavior that should stay unchanged. Resolve material scope
   questions that cannot be answered from the repository.
2. **Locate:** Identify the owner of the changed behavior and inspect similar
   implementations, scoped rules, callers, and tests. Identify affected public
   contracts and persisted data before editing.
3. **Plan:** Choose the smallest change that satisfies the acceptance criteria.
   Identify which tests and checks would catch a bad assumption. Account for
   migration or compatibility when existing callers or data are affected.

## WORK-002: Implement, test, review

4. **Implement:** Keep the change within the identified scope and preserve
   unrelated behavior. Add or update tests as required by [testing.md](testing.md).
5. **Test:** Run the checks selected in the plan and expand them where the
   implementation affected a shared contract or boundary.
6. **Review:** Read the final diff against the task and applicable rules.
   Confirm it contains no unrelated changes. Report the outcome, verification
   results, and what remains unresolved.
