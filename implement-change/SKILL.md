---
name: implement-change
description: >
  Implement a Change that has an approved product specification and technical plan.
  Use when production code changes are requested. Do not use to redefine product
  requirements or to perform the independent final Change verification gate.
---

# Implement Change

## Contract

- Treat `spec.md` as normative and `plan.md` as the intended technical approach.
- Modify production code only within the Change scope.
- Prefer existing structure, naming, dependencies, and abstraction granularity.
- Make the smallest coherent change that satisfies the Change; avoid opportunistic refactors.
- Keep tests proportional to the affected behavior and project conventions while following any stronger test discipline explicitly active in the environment.
- Record material deviations, contradictions, or newly discovered blockers in `issues.md`.
- Do not silently rewrite the Change to match the implementation. Do not weaken ACs, required checks, test assertions, or Goal completion conditions to make progress.
- Keep Change-specific identifiers (`REQ-*`, `AC-*`, Change IDs, issue and slice IDs) and references to private Change artifacts inside `.memo/` (or the explicitly configured private artifact location). Never introduce or require them in project artifacts, including code, comments, tests, test names, fixtures, configuration, logs, schemas, or public documentation. Use domain terms and observable behavior instead. Existing domain or externally mandated identifiers are not Change-specific metadata.
- Record mappings from ACs to implementation paths, symbols, and descriptive test names in `plan.md`, not in code.
- Do not set Status to `Implemented`; final completion belongs to `verify-change`.

## Goal execution

Read `references/goal-execution.md` before execution, including standalone invocations. A Goal is an execution boundary, not an authority to change requirements or permissions. In a standalone invocation, perform implementation only and stop at `Ready for Verification` or a blocker.

- Resume from current artifacts and repository state; check the actual diff and evidence instead of trusting progress flags. Never reset or overwrite unrelated work.
- In a full Change Goal, hand off to `verify-change` at `Ready for Verification`; if verification routes an in-scope implementation defect back, fix it, refresh evidence and hand off again. Do not self-certify `Implemented`.
- Stop on required product/design decisions, missing prerequisites, unsafe operations, execution-budget exhaustion, or repeated attempts with no meaningful progress. Persist a concise checkpoint before stopping where possible. Do not spin or silently relax criteria.

## Supporting engineering skills

Use installed engineering skills when they apply, but keep Change ownership intact.

- For non-trivial feature work that benefits from isolation, prefer an isolated workspace. If Superpowers `using-git-worktrees` is available, use it. Detect an existing host-managed worktree before creating another one.
- When Superpowers `test-driven-development` or an equivalent repository rule applies, follow it rather than weakening it here. Keep the resulting tests traceable to changed behavior and relevant ACs.
- On a bug, test failure, build failure, integration failure, or unexpected behavior, use Superpowers `systematic-debugging` or an equivalent root-cause-first process before speculative fixes.
- Use `verification-before-completion` or equivalent fresh checks before claiming an implementation slice or implementation phase is complete. This is a local completion discipline; it does not replace `verify-change`.

External skills are supporting techniques, not alternate sources of requirements or final Change status.

## Workflow

1. Read `spec.md`, `plan.md`, `goal.md` when present, and open issues. Require `Ready for Implementation` or `Implementing`; otherwise return control to the appropriate owner without changing production code. Confirm the current contract; if a legacy Change has no `goal.md`, use the documented fallback. Record the initial change boundary and relevant pre-existing work. Confirm the Change is implementable without inventing product behavior.
2. Ensure the workspace is appropriate for implementation. Reuse existing isolation when present; create additional isolation only when it materially improves safety or is required by the active execution workflow.
3. Inspect the exact code paths to change and nearby tests/patterns; avoid broad repository archaeology unless a concrete dependency requires it.
4. Set Status to `Implementing` when implementation begins.
5. Implement by planned slice when useful. For each slice, use the planned verification and any active test-first discipline; adapt locally when repository reality requires it.
6. If an unexpected failure occurs, investigate root cause before stacking fixes. Route newly discovered requirement/design defects to their owning phase instead of coding around them.
7. Run focused tests/checks during implementation. Add or update tests that directly protect changed behavior and relevant failure paths.
8. Inspect all Change-attributable modifications (including staged, unstaged, new and already committed files in scope) for private process metadata and unintended `.memo/` dependencies; remove newly introduced leakage or dependency without altering unrelated or legitimate identifiers. Record the scope and result in `plan.md`.
9. Before declaring implementation complete, generate fresh local evidence for the implementation state, then update `plan.md` with material implementation deltas and handoff notes.
10. Set Status to `Ready for Verification` only when implementation work is complete enough for independent verification.

## Deviation policy

A plan deviation is acceptable without returning to design when it is:

- implementation-local;
- behavior-preserving relative to `spec.md`;
- reversible;
- consistent with repository conventions;
- not material to migration, compatibility, security, or external contracts.

Create an issue and stop the affected work when a deviation changes product behavior, invalidates an acceptance criterion, changes an external/data contract materially, or requires an unresolved product/design decision.

Independent unaffected work may continue when doing so does not hide or compound the blocker.

## Test and check scope

- Start with the narrowest relevant test/type/lint/build command unless an active project or external skill explicitly requires a broader command.
- Expand when failures, shared contracts, project conventions, or the active verification discipline justify it.
- Do not treat a single passing check as proof for claims it cannot establish.
- Final evidence sufficiency is decided by `verify-change`, not by implementation confidence.

## Stop conditions

Do not set `Ready for Verification` when:

- required implementation work is intentionally incomplete;
- a blocking Change/design issue is open;
- the implementation knowingly contradicts `spec.md`;
- required migration/compatibility work has not been performed or documented;
- the code cannot be meaningfully exercised by the verification plan;
- the current implementation state has not received fresh implementation-level checks appropriate to the changed paths;
- newly introduced private process metadata or `.memo/` dependencies remain in project artifacts, or the required metadata check is incomplete.

## Completion report

Report changed behavior/components, material plan deviations, fresh focused checks already run, open issues, and status. Avoid a file-by-file narration unless requested.
