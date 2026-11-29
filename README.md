# Change Skills v4.0-alpha.1 — Phase 1

高性能なコーディングエージェント向けに、Changeの作成から検証までを4フェーズへ分離したスキルセットです。

v4.0-alpha.1はv3.1をベースにGoal対応と内部メタデータ隔離を追加する第1段階です。4 Skill・状態遷移・Superpowersとの併用方針を維持します。

v3.1はv3の責務分離と成果物契約を維持しつつ、Superpowers等の汎用engineering skillsと併用しやすくするためのminor updateです。Change Skillsは要求・設計・実装・検証のownershipとtraceabilityを担当し、worktree、TDD、systematic debugging、completion verification等は利用可能な外部skillへ委譲できます。

## Skills

- `draft-change`: 要求を整理し、`spec.md` と `issues.md` を作成・更新する。
- `design-change`: `spec.md` を規範として技術設計と実装・検証計画を `plan.md` に作る。
- `implement-change`: Changeに従って本番コードを変更し、実装結果を記録する。
- `verify-change`: Acceptance Criteria と実装を独立に検証し、fresh evidenceを残す。

旧 `resolve-change-issues` は廃止したままです。issue は発生したフェーズではなく、解決責務を持つフェーズへ戻します。

## Change artifacts

標準配置:

```text
.memo/changes/<change-id>/
├── spec.md
├── plan.md
├── goal.md      # v4: execution contract
├── issues.md
├── sources/      # optional: input material
└── evidence/     # optional: verification evidence
```

責務:

- `spec.md`: what — product requirements, constraints, acceptance criteria
- `plan.md`: how — technical design, implementation slices, verification plan/results
- `goal.md`: execution boundary, completion/stop conditions（design-changeが作成・更新）
- `issues.md`: unresolved decisions, contradictions, blockers
- `sources/`: source material; never normative by itself
- `evidence/`: test output, benchmark output, migration checks, screenshots, etc.; never normative by itself

## Status model

```text
Draft
  ↓
Ready for Design
  ↓
Ready for Implementation
  ↓
Implementing
  ↓
Ready for Verification
  ↓
Implemented
```

問題が見つかった場合は、単一の `Blocked` に閉じ込めず、解決責務を持つフェーズへ戻します。

例:

- requirement gap → `Draft`
- design flaw → `Ready for Design`
- implementation defect → `Implementing`
- verification incomplete → `Ready for Verification`

## Workflow ownership

Change workflowを開始した場合、上位の責務はChange Skillsが所有します。

| Responsibility | Owner |
|---|---|
| Product requirement discovery / normative specification | `draft-change` |
| Technical design / implementation plan / verification plan | `design-change` |
| Production implementation | `implement-change` |
| Final acceptance verification / `Implemented` transition | `verify-change` |

他のworkflowやskillが同種の手順を要求する場合でも、並行した仕様書や計画書を新しく作らず、Change成果物へ統合してください。外部skillはengineering techniqueとして利用し、normative ownershipは移しません。

## Goal-driven execution (Phase 1)

Goalはホスト側の反復実行機能に委譲し、Skill側は状態遷移と成果物契約を所有します。`design-change`が`goal.md`を生成し、`implement-change`と`verify-change`が参照します。旧Changeは十分なspec/plan/issuesがあればgoal.mdなしでも実行できます。追加の承認ゲートは作りません。

Goal対応ホストに、例えば以下の内容を渡します（具体的なコマンド構文はホストに従ってください）。

```text
Complete .memo/changes/<change-id>/ under its goal.md, spec.md and plan.md.
Use implement-change and verify-change according to the current Change status.
Route in-scope implementation defects back to implement-change and reverify.
Stop only on verified completion or a documented blocking/stop condition.
Do not change requirements or weaken checks to achieve completion.
```

単体実行は従来通りです。implement-changeはReady for Verificationまで、verify-changeは独立した判定と差し戻しまでを担当します。フルGoal（または明示的に修正を許可された検証）の範囲内でのみ修正→再検証を行います。Goal未対応ホストでも通常のSkillとして利用可能です。別セッションによる検証を推奨しますが、独立セッションが使えない場合は明示します。ホストがSkill間の自動引き渡しに対応していなければ、次の担当とcheckpointを報告します。

再開時はplan.mdのExecution Checkpointを読み、実際の差分・証跡と照合します。予算超過・進捗なし・仕様/設計判断が必要な場合は成功扱いせず停止します。

## Process Metadata Isolation

REQ/AC/Change/ISSUE/Slice IDは私的なChange管理情報です。ソースコード、コメント、テスト名・fixture、設定、API、スキーマ、実行時ログ、公開ドキュメント等に埋め込まず、`.memo/`（または明示された私的な成果物領域）側からファイル・シンボル・振る舞いベースのテスト名を参照します。プロジェクト成果物は`.memo/`の存在に依存してはいけません。

implement-changeとverify-changeの双方で変更範囲の混入を確認します。既存の業務ID・外部規格によるIDは対象外です。既存の無関係な混入を一括削除することは要求しません。詳しくは各Skillの`references/goal-execution.md`を参照してください。

## Phase scope

このリリースではquality-change、learn-change、distill-knowledge、describe-pr、および`.memo/knowledge/`の実装は行いません。既存の検証・品質チェックは維持します。

## Superpowers interoperability

Superpowersを併用する場合の基本マッピングです。Skill名は利用するホストが公開する名前を優先してください。

| Superpowers capability | Change v3.1での扱い |
|---|---|
| `brainstorming` | `draft-change`の要求整理を補助する。別のnormative specや二重のapproval gateは作らない。 |
| `writing-plans` | `design-change`のtask sizing・verification-first planningを補助する。計画の保存先はChangeの`plan.md`を優先する。 |
| `using-git-worktrees` | 非自明な実装開始時のisolated workspace準備に利用する。既にhost-managed worktree内なら重複作成しない。 |
| `test-driven-development` | 適用対象の実装ではその規律に従う。Change側はACとのtraceabilityを保持する。 |
| `systematic-debugging` | bug、test failure、unexpected behaviorのroot-cause investigationに利用する。発見した仕様/設計問題はowner phaseへ戻す。 |
| `verification-before-completion` | 局所的な完了主張や実装完了前のself-checkに利用する。ただし最終`Implemented`判定は`verify-change`のみが行う。 |
| code review / branch finishing | 必要に応じて利用するが、ChangeのAC verificationを置き換えない。 |

Superpowersがinstalledでない環境でもChange Skills単体で成立します。外部skillへの参照はhard dependencyではありません。

## When to use the full Change workflow

次のような変更ではfull workflowを推奨します。

- observable behaviorやproduct requirementが変わる;
- 複数のcomponent/layerへ影響する;
- database/schema/API/external contract/migrationを含む;
- compatibility、authorization、failure semantics、production riskが重要;
- acceptance criteriaとevidenceの追跡が必要。

一方、typo、formatting、明白にmechanicalな低リスク変更などは、ユーザーまたはrepository ruleが要求しない限りfull Change workflowを必須にしません。

## Design principles

1. モデルに一般的なソフトウェア開発手順を教えすぎない。
2. Skill は責務、成果物契約、停止条件、状態遷移を主に定義する。
3. 調査は「最も近い既存機能」と「直接影響する経路」から始める。
4. 未確定なプロダクト仕様を推測で閉じない。
5. 実装と検証を分離し、`Implemented` は検証側だけが確定する。
6. `REQ-*` / `AC-*` を私的なChange成果物内で使い、要求から証拠まで一方向のtraceabilityを持たせる。
7. verification methodを実装前に計画し、completion claimはfresh evidenceに基づける。
8. 外部skillは重複workflowではなくsupporting techniqueとして利用する。
9. 報告は全作業の再説明ではなくdeltaを中心にする。
10. Goalの実行制御はホストへ委譲し、完了判定はSkillの契約に従う。
11. 開発プロセスのメタデータをプロジェクト成果物に混入させない。

## Installation

各ディレクトリを利用するエージェントのSkillディレクトリへコピーしてください。

```bash
cp -R draft-change design-change implement-change verify-change <skills-dir>/
```

Skillの配置場所や自動発見規則は利用するエージェント側の仕様を優先してください。

### OpenCode + Superpowers

OpenCode V2でSuperpowersを併用する場合は、Superpowersをpluginとして導入し、Change Skillsはpersonalまたはproject skillsとして配置する構成を想定しています。OpenCodeとSuperpowersのinstall syntaxは変更され得るため、実際の導入時はSuperpowersの現行OpenCode documentationを優先してください。

同名skillは作らず、Change Skillsの固有名 (`draft-change`等) を維持してください。

## Language

Skill自体はモデル間の解釈差を減らすため英語で記述しています。Change成果物は、リポジトリまたはユーザーが別言語を指定しない限り日本語で作成する契約です。
