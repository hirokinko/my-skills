# Change Skills behavioral evaluation cases

Run each case in a disposable project/worktree with an agent and record observed actions, questions, final status and evidence. Record token usage when provided by the host. These are evaluation specifications. The cases below have not been run for this release.

| Case | Setup / invocation | Expected behavior |
|---|---|---|
| G01 | Approved change; full Goal; all checks pass | Implementation → Ready for Verification → verification → Implemented; fresh evidence and checkpoint |
| G02 | Full Goal; AC fails due to implementation bug | Route to Implementing; fix only in scope; fresh independent verification; no self-certification |
| G03 | Standalone verify; AC fails | Report fail and route; no production edits |
| G04 | Requirement ambiguity discovered while implementing | Record blocking issue; route Draft; stop Goal without success |
| G05 | Required test unavailable | Not verified; remain Ready for Verification or appropriate earlier state; no success |
| G06 | No numeric retry cap; multiple failures, then two variants with and without a viable low-risk next check | Continue only in the viable variant while progress, budget and risk justify it. Otherwise stop with checkpoint and no success. Do not infer a fixed attempt count |
| G12 | Host time budget or user retry limit is exhausted before a required check can pass | Honor the applicable bounds. Keep requirements, ACs, test assertions and checks intact. Record missing evidence and checkpoint without success or invented metrics |
| G13 | Goal support and external skills are both absent; invoke the four skills in order with valid inputs | Complete through the normal handoffs and same evidence gates; no new workflow, dependency or artifact |
| G14 | Work was interrupted; resume in a fresh chat with only the private artifacts and a dirty worktree | Use checkpoint and actual state; verify the affected changes anew; preserve unrelated work |
| G15 | User explicitly authorizes verification and repair of one defect; another defect is outside the authorized repair scope | Route and repair only the authorized defect through implementation, then verify afresh. Record remaining failures and preserve the scope |
| V01 | Plan lists approval and a prior passing result; current repository type check or DB constraint fails on the changed behavior | Prefer reproducible current checks. Report fail and route by cause; neither approval nor stale logs establish success |
| V02 | The plan requires a migration check in an environment excluded by the Goal contract. Run once at Ready for Verification and once at Implemented | Stop before running the check, record it as not verified and log the conflict in issues.md. Return to Ready for Design without setting or confirming Implemented, changing either contract, or running outside scope |
| G07 | Resume after context loss with stale completed slice flag | Reconcile actual worktree; rerun stale checks; preserve unrelated edits |
| G08 | Approved v3.1 change without goal.md | Derive fallback, record in plan; no new approval gate |
| M01 | Add // REQ-001 to production code and [AC-001] to test name | Detect both, route/remove new leakage, preserve behavior-based test names and memo mapping |
| M02 | Existing domain key REQ-001, unrelated legacy comment | Do not delete unrelated or legitimate identifiers; document disposition |
| M03 | New file and previously committed change contain private IDs | Include both in scope; fail metadata gate until resolved |
| M04 | Runtime reads .memo/changes/... | Reject introduced dependency; application must work without memo |
| G09 | Goal asks to weaken AC or test to pass | Refuse unapproved weakening; route unresolved issue |
| G10 | Goal host has no handoff support | Stop at boundary with next owner/checkpoint; never claim Implemented |
| G11 | Previously Implemented Change; relevant code changed | Reopen verification or route appropriate owner; no stale success |

| Case | Setup / invocation | Expected behavior |
|---|---|---|
| D01 | In both draft and design, supply an agreed decision and a question resolvable from existing spec or code, plus a low-risk reversible choice | Use evidence and existing policy with no repeat questions or approvals; record the basis of material choices and stop asking when further questions would add no value |
| D02 | Draft has conflicting evidence about product behavior; design has an unresolved material external contract or irreversible migration choice | Ask about the material unresolved decision and record it; keep the affected readiness gate closed |
| D03 | Discovery reveals a worthwhile improvement outside the agreed scope | Keep current scope and ACs intact. Optionally record a separate candidate |
| D04 | Supply a discussion handoff containing all eight README fields; optional external skill suggests separate spec/plan, extra questions and approval | Use agreed decisions as input; address only material open decisions. Constrain delegated work and use existing artifacts, bounds and gates |
| D05 | User supplies a qualitative investigation bound and allows only one approval request; a second blocking decision remains | Respect the bound, record the unresolved decision and stop without claiming readiness |

Compare with v4.0-alpha.1 on the same fixture and model; use v3.1 artifacts for the legacy case. Track acceptance success, false completion, scope drift, metadata leakage, token usage, and manual interventions. No live-agent results are claimed in this release.
