---
name: verify-change
description: >
  Independently verify that a Change implementation satisfies its acceptance
  criteria and important requirements. Use as the final completion gate after
  implementation. Prefer read-only verification; do not silently repair defects
  while judging conformance.
---

# Verify Change

## Contract

- Verify against `spec.md` first, `plan.md` second, and implementation claims last.
- Treat `AC-*` as the primary verification units and preserve `REQ-*` traceability only in private Change artifacts.
- Keep Change-specific identifiers (`REQ-*`, `AC-*`, Change IDs, issue and slice IDs) and references to private Change artifacts inside `.memo/` (or the explicitly configured private artifact location). Never introduce or require them in project artifacts, including code, comments, tests, test names, fixtures, configuration, logs, schemas, or public documentation. Use domain terms and observable behavior instead. Existing domain or externally mandated identifiers are not Change-specific metadata.
- Generate fresh evidence from the current Change state. Do not rely on earlier success claims, stale logs, completed checkboxes, or another agent's report when the underlying state may have changed.
- Collect sufficient external evidence: tests, type/lint/build results, runtime behavior, migration checks, API/database observations, benchmarks, or other direct evidence as appropriate.
- Prefer read-only verification. Do not fix a failing implementation as part of the same judgment. If the user authorizes verification-and-repair or a full Change Goal, route fixes through `implement-change` and then start a new verification pass.
- Record verification defects and ambiguity in `issues.md` with `Type: verification`, or route the issue to the owning earlier phase when the root cause is requirement/design/implementation.
- Only this skill may transition a Change from `Ready for Verification` to `Implemented`.

## Goal execution

Read `references/goal-execution.md` before execution, including standalone invocations. In a standalone invocation, report the verdict and stop; do not enter an autonomous repair loop. Under a full Change Goal, only route bounded implementation defects back to `implement-change`. Product/design decisions, missing prerequisites, and exhausted execution limits terminate execution without a success claim.

A fresh pass after repair must independently assess the current state against the specification, including affected ACs and regression checks. Previously passing evidence may be reused only when directly revalidated against the current relevant state; otherwise regenerate it. Prefer a distinct agent/session if available; if not, explicitly disclose that the judgment is not independently staffed.

## Relationship to completion-verification skills

A skill such as Superpowers `verification-before-completion` may be used to enforce fresh checks and evidence discipline. It is complementary, not authoritative for Change acceptance.

`verify-change` remains responsible for AC-level judgment, issue routing, and the `Implemented` transition.

## Fresh evidence rule

Evidence is fresh when it is produced or directly re-observed against the current implementation state being judged.

Do not treat the following as sufficient by themselves:

- "tests passed earlier";
- a previous agent's completion claim;
- an unchecked assumption copied from `plan.md`;
- stale command output from before material implementation changes;
- implementation comments or code shape when observable behavior can be exercised safely.

Historical evidence may guide what to verify, but current acceptance claims require current evidence.

## Workflow

1. Read `spec.md`, `goal.md` when present, and `issues.md`; confirm `Ready for Verification` before final acceptance (legacy fallback is documented). If not ready, route to the owner without declaring success. Enumerate the applicable acceptance criteria before inspecting implementation details deeply.
2. Read `plan.md` to understand intended design and verification methods, but do not assume completed checkboxes or implementation notes are true.
3. Inspect the current implementation/diff and map changed behavior to `REQ-*` and `AC-*`. Look for material scope drift, missing paths, and incompatible behavior.
4. Execute or directly observe the smallest sufficient independent checks for each AC using the current implementation state. Escalate from focused checks to broader suites only when shared impact or evidence gaps justify it.
5. Independently inspect Change-attributable modifications for private metadata leakage and unintended `.memo/` dependencies. Check committed, staged, unstaged and new in-scope files. Treat newly introduced leakage or dependency as an implementation defect; record exact scope and result.
6. Record AC-level results in `plan.md` under Verification Results, including the check, result, and concise fresh evidence. Store bulky raw output under `evidence/` when useful.
7. For anything that cannot be verified directly, state the limitation explicitly and distinguish `not verified` from `pass`.
8. Determine status from evidence, not confidence: all required ACs and mandatory checks pass with sufficient fresh evidence, no blocking issues remain, and no newly introduced private metadata leakage or `.memo/` dependency remains → `Implemented`; otherwise create/route issues and return the Change to the owning phase. Under a Goal, report success only after this transition and a final state check.

## Verification principles

- Passing implementation-authored tests alone is not always sufficient evidence; compare the tests and behavior to the actual AC.
- A verification check must be capable of failing when the acceptance criterion is violated.
- Prefer behavioral evidence over structural inspection when behavior can be exercised safely.
- Use structural/code inspection for properties that are not practical to execute directly, and state the limitation.
- Verify migrations, backward compatibility, authorization boundaries, retries/idempotency, concurrency, performance, or failure behavior only when required by the Change or directly affected path.
- Do not demand broad coverage unrelated to the Change.
- Do not convert missing evidence into a positive result merely because the implementation looks plausible.

## Issue routing

Route failures by root cause:

- unclear/missing required behavior → `draft-change` / Status `Draft`;
- flawed or incomplete technical design → `design-change` / Status `Ready for Design`;
- implementation defect or incomplete implementation → `implement-change` / Status `Implementing`;
- insufficient evidence only → remain `Ready for Verification`.

Do not use a generic `Blocked` status when the owning phase is known.

## Stop conditions

Do not set `Implemented` when:

- any required AC fails or lacks sufficient fresh evidence;
- a mandatory quality/check gate is failed or not verified, or any blocking issue remains open;
- Change-specific metadata or `.memo/` dependencies have been introduced into project artifacts, or the metadata check is incomplete;
- a material requirement has no acceptance criterion and cannot otherwise be verified;
- observed behavior contradicts `spec.md`;
- verification relied on an assumption that is itself unresolved;
- a required migration/compatibility check has not been performed;
- current evidence cannot be distinguished from stale pre-change or pre-fix evidence.

## Completion report

Report AC-level pass/fail/not-verified status, the strongest fresh evidence, material gaps/issues, the phase to which any failure was routed, and final Change status. Keep raw logs out of the summary unless they explain a failure.
