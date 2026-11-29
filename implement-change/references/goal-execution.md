# Goal execution contract

Use this protocol with any agent. The host owns scheduling, native Goal commands, context compaction and budgets. Do not emulate a host Goal by creating persistent jobs or recursively invoking agents. No host-specific syntax is required. If a host cannot automatically hand off to another skill, report the next owner and checkpoint rather than claiming completion.

## Inputs and authority

- `spec.md` is normative for product behavior; `plan.md` owns design and verification methods; `issues.md` records unresolved decisions and blockers; `goal.md` defines execution boundaries, not new requirements.
- Confirm the target Change and scope. If inconsistent or ambiguous, route to the owner and stop rather than silently reconciling normative documents.
- Legacy fallback: if no `goal.md` exists, derive a read-only execution contract from the current spec/plan/issues plus this protocol; do not create or revise a normative contract during execution. Record that fallback in `plan.md`. If the inputs are insufficient, route to design.
- Only a user-authorized full Change Goal authorizes implementation and verification within approved scope. A request to verify and repair authorizes only the specified repair scope and a fresh verification pass. A standalone verification skill or verification-only Goal does not authorize production repairs or automatic phase chaining. No push, PR, deployment, destructive operations or expanded access without separate authorization.

## State and ownership

| Current status | Next action under full Change Goal |
|---|---|
| Draft / Ready for Design | Stop; return to owning phase |
| Ready for Implementation / Implementing | implement-change |
| Ready for Verification | verify-change |
| Implemented | Check target identity and evidence freshness; stop successfully only if still valid |

If verification detects an implementation defect, route to `Implementing` and repeat implementation then verification. For insufficient evidence alone, remain `Ready for Verification`; retry only if a concrete, authorized evidence-gathering step exists. Requirement/design gaps must return to their owner and stop. Never skip a phase or change an AC to pass it. If a previously Implemented state becomes stale, have verify-change reopen verification (or route to implementation/design/draft when appropriate) before making any new success claim; do not overwrite a valid completed Change merely to rerun a Goal.

## Bounded iteration and resume

1. Read current artifacts, scope, status and open issues. Identify the current worktree and relevant base/revision; include local changes. Reconcile progress with actual state and do not discard user work.
2. Pick the next unresolved, actionable item within scope; use the smallest meaningful fix or check. Run the focused check, evaluate evidence, then update the checkpoint.
3. In `plan.md`, keep a short Execution Checkpoint: scope/base, last observed revision plus dirty-state context, completed slices, remaining items, failed attempts, next action, blockers and evidence pointers. Store detailed logs under `evidence/` only when useful. Avoid duplicating the plan or retaining raw logs in context.
4. Evidence must identify what was checked, command or observation, result, and relevant current revision/worktree state (a commit alone is insufficient for dirty worktrees). Material edits invalidate affected evidence. Recheck before success; do not claim freshness from a timestamp alone.
5. Stop successfully only at the authorized target: implementation-only = Ready for Verification with implementation gates met; full or verification-only = Implemented with verification gates met. Stop unsuccessfully on a blocking issue, missing access/tools, unsafe operation, budget exhaustion, or no actionable path. If no user/host retry policy exists, stop after two consecutive attempts on the same issue without meaningful new evidence or progress. Record the cause and next action; do not mark the Change Implemented. A host may terminate abruptly; persist checkpoints after each material step.

## Process metadata gate

Keep Change IDs, REQ/AC/ISSUE/slice identifiers and private artifact references in private notes. Project artifacts must use natural domain names and must build, test, deploy and run without `.memo/`. Review all Change-attributable diff content and any new references/dependencies on private notes (including already committed changes, staged/unstaged changes, and new files). Search for actual known IDs and common patterns (`REQ-`, `AC-`, `ISSUE-`, Change ID, `.memo/changes/`), then inspect context, including changed file names. Patterns are candidates, not automatic violations; legitimate domain/external identifiers are allowed. Do not mass-edit unrelated pre-existing occurrences. If scope cannot be established or required artifacts cannot be inspected, record not verified rather than pass. Record the scope, findings and disposition in `plan.md`. No runtime dependency or mandatory repository-wide lint installation is introduced.
