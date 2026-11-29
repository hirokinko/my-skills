# Goal contract format

Create or update `goal.md` beside `plan.md` during design. Reference existing requirements and checks. `Ready for Implementation` remains the existing readiness boundary. Reconcile the contract when the spec or material design changes. Revisions during execution require explicit authorization and cannot be used to make a failing result pass.

```markdown
# Goal Contract

## Objective
Implement and verify the current Change.

## References
- spec.md
- plan.md
- issues.md

## Scope and constraints
- In-scope and excluded work
- Applicable project constraints and mandatory checks in plan.md
- Authorized side effects and private metadata boundary

## Budget (when applicable)
- Investigation scope, time or tokens, retries or verification resources,
  and human questions or approvals, as applicable

## Completion criteria
- Required implementation is complete.
- All required ACs and mandatory checks pass with fresh evidence.
- Metadata isolation passes and no blocking issues remain.
- verify-change has set Status to Implemented.

## Iteration and stop conditions
- Route in-scope defects to implementation and verify the repaired state.
- Stop at unresolved blocking decisions, missing prerequisites, unsafe work,
  exhausted limits or lack of a viable next action. Record the checkpoint.
```

Apply the user and host limits that govern execution. Bounds may be qualitative. Leave unavailable metrics unknown. Choose retries based on progress, remaining viable actions, budget and risk. Preserve requirements, ACs, tests and quality gates when resources run short. Existing contracts need no new Budget section. For standalone implementation use `Ready for Verification` as the target. Verification alone grants no repair authority.
