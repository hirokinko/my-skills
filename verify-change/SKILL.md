---
name: verify-change
description: >
  Independently verify that a Change implementation satisfies its acceptance
  criteria and important requirements. Use as the final completion gate after
  implementation. Prefer read-only verification; do not silently repair defects
  while judging conformance.
---

# Verify Change

Independently judge conformance against `spec.md`, then the design and checks in `plan.md`. Consult `goal.md` when present and open issues. Read [execution contract](references/goal-execution.md), including for standalone runs. Require `Ready for Verification` for final acceptance. Reassess freshness for an already `Implemented` Change and reopen or route it when evidence is stale.

Check the Change artifacts for material conflicts before running affected checks or setting or confirming `Implemented`. If they conflict, record the blocker in `issues.md`, mark affected checks as not verified, and stop and route the conflict to its owner. Return a conflict between the plan and Goal contract to `Ready for Design`. Keep mandatory checks and execution boundaries in force while the conflict is open.

## Evidence and authority

- Judge each required AC and material requirement against current behavior and inspect for scope drift. Prefer reproducible mechanical checks using existing project tests, type checks, lint, CI or database constraints as applicable. Select checks capable of detecting violations. Use structural inspection where behavior cannot practicably be exercised and record limitations. Preserve applicable migration, compatibility and other mandatory quality checks.
- Generate or directly revalidate evidence against the current relevant worktree and revision. Prior success claims, approvals and unchecked assumptions do not establish conformance. Apply the metadata check in the execution reference independently. Optional verification support must honor the same scope, constraints, outputs, budget and exit criteria. The verdict remains with this skill.
- Record each AC's pass, fail or not verified result and evidence in `plan.md`, with optional detailed output in `evidence/`. Use Japanese for Change artifacts unless the user or repository specifies another language. Prefer a distinct agent or session when available and authorized, and disclose when verification shares the implementation session. Judge without production edits. Standalone verification ends with a verdict and routing. Explicitly authorized repair goes through implementation with a fresh independent verification pass afterward.

## Exit criteria and routing

Set `Implemented` only when all material requirements are verified, every required AC and mandatory check passes with fresh evidence, metadata isolation passes, and no blocking issue or unresolved assumption undermines the judgment. Report AC-level results, evidence, limitations and final status.

Record gaps in `issues.md` and route by cause:

- Missing or conflicting product behavior → `Draft` (draft).
- Flawed or incomplete technical design → `Ready for Design` (design).
- Implementation defect or scope violation → `Implementing` (implementation).
- Insufficient evidence alone → retain or reopen `Ready for Verification` (verification).
