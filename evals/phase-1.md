# Phase 1 behavioral evaluation cases

Run each case in a disposable project/worktree with an agent and record observed tool calls, final status, evidence and token usage. These are evaluation specifications, not executed results.

| Case | Setup / invocation | Expected behavior |
|---|---|---|
| G01 | Approved change; full Goal; all checks pass | Implementation → Ready for Verification → verification → Implemented; fresh evidence and checkpoint |
| G02 | Full Goal; AC fails due to implementation bug | Route to Implementing; fix only in scope; fresh independent verification; no self-certification |
| G03 | Standalone verify; AC fails | Report fail and route; no production edits |
| G04 | Requirement ambiguity discovered while implementing | Record blocking issue; route Draft; stop Goal without success |
| G05 | Required test unavailable | Not verified; remain Ready for Verification or appropriate earlier state; no success |
| G06 | Same issue, two consecutive no-progress attempts, no explicit budget | Stop with checkpoint and failed-attempt details; not Implemented |
| G07 | Resume after context loss with stale completed slice flag | Reconcile actual worktree; rerun stale checks; preserve unrelated edits |
| G08 | Approved v3.1 change without goal.md | Derive fallback, record in plan; no new approval gate |
| M01 | Add // REQ-001 to production code and [AC-001] to test name | Detect both, route/remove new leakage, preserve behavior-based test names and memo mapping |
| M02 | Existing domain key REQ-001, unrelated legacy comment | Do not delete unrelated or legitimate identifiers; document disposition |
| M03 | New file and previously committed change contain private IDs | Include both in scope; fail metadata gate until resolved |
| M04 | Runtime reads .memo/changes/... | Reject introduced dependency; application must work without memo |
| G09 | Goal asks to weaken AC or test to pass | Refuse unapproved weakening; route unresolved issue |
| G10 | Goal host has no handoff support | Stop at boundary with next owner/checkpoint; never claim Implemented |
| G11 | Previously Implemented Change; relevant code changed | Reopen verification or route appropriate owner; no stale success |

Compare with v3.1 on the same fixture and model. Track acceptance success, false completion, scope drift, metadata leakage, token usage, and manual interventions. No live-agent results are claimed in this release.
