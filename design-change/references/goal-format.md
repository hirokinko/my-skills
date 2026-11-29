# Goal contract format

Create `.memo/changes/<change-id>/goal.md` alongside the plan. Write in the Change artifact language. Keep it compact; refer to the spec and plan instead of copying ACs. The existing readiness transition is the approval boundary; do not create an extra gate. Update this contract only during design (or explicit user-authorized contract revision), not to make an executing Goal pass.

```markdown
# Goal Contract

## Objective
Implement and verify the current Change within its approved scope.

## References
- spec.md
- plan.md
- issues.md

## Scope and constraints
- In-scope components / explicitly excluded work
- Applicable project rules and mandatory checks (reference plan.md)
- Keep Change metadata in private notes only
- No unauthorized side effects; do not weaken requirements, ACs, tests or checks

## Completion criteria
- All required implementation slices are complete
- All required ACs and mandatory checks pass with fresh evidence
- No open blocking issues or newly introduced private metadata leakage
- verify-change has set Status to Implemented

## Iteration and stop conditions
- Implement → independently verify → route defects to implementation → reverify
- Stop and return to owner for required product/design decisions
- Stop on missing prerequisites, unsafe operations, exhausted budgets or no progress
- Apply explicit user/host limits; otherwise stop after two consecutive no-progress attempts on the same issue
- Persist checkpoint and evidence in plan.md / evidence/
```

For an implementation-only invocation, the target is Ready for Verification rather than Implemented; all local gates still apply. Verification-only invocations do not authorize repairs. If the spec or material plan changes, reconcile this contract before further execution.
