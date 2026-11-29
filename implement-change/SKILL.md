---
name: implement-change
description: >
  Implement a Change that has an approved product specification and technical plan.
  Use when production code changes are requested. Do not use to redefine product
  requirements or to perform the independent final Change verification gate.
---

# Implement Change

Implement an approved Change in `Ready for Implementation` or `Implementing` within the scope and constraints of `spec.md` (normative behavior), `plan.md` (design and checks), `goal.md` when present, and open issues. Read [execution contract](references/goal-execution.md), including for standalone runs. Resolve inconsistent or insufficient inputs with their owner before affected work. Set `Implementing` when work begins. Preserve unrelated work.

## Contract

- Make the smallest coherent change that meets the specification and plan. Local deviations must be reversible, behavior-preserving, and immaterial to security, compatibility, migration and external contracts. Record material deviations or blockers in `issues.md`. Route product gaps to `Draft` and design gaps to `Ready for Design`. Continue independent work only when it cannot compound or conceal a blocker.
- Choose working methods appropriate to the project and risk. Optional engineering support operates within the same scope, constraints, outputs, budget and exit criteria. Follow applicable project checks and protect changed behavior and relevant failure paths. Preserve requirements, ACs, test assertions and mandatory quality checks under execution pressure.
- Run fresh implementation checks appropriate to the change, including applicable migration and compatibility work. Apply the metadata check in the execution reference. Keep AC mappings to paths, symbols and behavior-based tests in private `plan.md`. Record material changes, checkpoint and evidence there in Japanese unless the user or repository specifies another language.

## Exit criteria

Set `Ready for Verification` only when required implementation and applicable migration or compatibility work are complete, the implementation conforms to the specification and can be exercised by the verification plan, fresh implementation checks pass, metadata isolation is verified, and no blocking issue remains. Report changes, checks, deviations, blockers and status. A standalone implementation ends here or at a documented blocker. In authorized full execution, hand off to verification and accept routed, in-scope defects for repair and fresh checks. Final acceptance belongs to verification.
