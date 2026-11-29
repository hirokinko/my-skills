# Changelog

## 4.0-alpha.2 — Lightweight Change Protocol

- 4 Skill の責務を Scope、Budget、Contract、Exit Criteria に集約。既存の状態遷移と成果物契約を維持。
- 合意済みの方針を壁打ちから受け取り、既存資料で判断できる質問を省略。根拠が不足する重要な未決事項を確認。
- 固定の再試行回数を、進展、残る手段、Budget、リスクによる停止判断に変更。
- 外部 Skill 固有の手順を外し、任意の委譲条件を明記。Goal の実行制御はホストに任せ、単体実行、旧成果物、チェックポイントによる再開を維持。
- 私的な管理情報の隔離と、現行状態に対する独立検証を維持。既存の機械的検証を優先。

## 4.0-alpha.1 — Phase 1

- Goal contract, bounded iteration, resumable checkpoint, legacy fallback and host-independent execution.
- Preserve four-phase ownership and verify-only final completion; full Goals may route implementation defects for repair.
- Private process metadata isolation and verification gate in implementation and verification.
- No new mandatory Skill, external dependency, or host-specific integration.
- Knowledge, independent quality exploration, and PR description skills deferred to later phases.


## 3.1

v3の4フェーズ構造と成果物契約を維持したinteroperability / execution-discipline update。

### Added

- Superpowers等の外部engineering skillsをsupporting techniqueとして利用する責務境界。
- Change workflow内では`draft-change` / `design-change` / `implement-change` / `verify-change`がnormative ownershipを維持する規則。
- `design-change`のimplementation sliceとverification-first planning。
- `implement-change`のisolated workspace、TDD、systematic debugging、local completion verificationへのoptional delegation。
- `verify-change`のfresh evidence ruleと`not verified`の明示。
- full Change workflowを使う変更と軽量変更のrouting guidance。

### Preserved

- `spec.md` / `plan.md` / `issues.md` / `evidence/` の責務分離。
- `REQ-*` / `AC-*` traceability。
- requirement/design/implementation/verificationのissue routing。
- `Implemented`を`verify-change`のみが確定する原則。
- 入力資料をnormative specificationとして扱わない原則。
- 4 Skill構成。新しいmandatory phaseは追加していない。

### Compatibility note

Superpowersはhard dependencyではない。利用可能な場合にengineering disciplineを委譲し、利用できない場合もChange Skills単体で動作する。
