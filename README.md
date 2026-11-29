# Change Skills v4.0-alpha.2 — Lightweight Change Protocol

合意された方針を検証可能な変更にするための、4つの独立した Skill です。変更範囲（Scope）、リソースの制約（Budget）、要求・制約・成果物の契約（Contract）、完了・停止条件（Exit Criteria）を管理します。

## 設計原則

| 原則 | 適用 |
|---|---|
| Minimal Change Protocol | Scope、Budget、Contract、Exit Criteria と担当フェーズを定める。作業方法はリポジトリの規約と実行者の判断に委ねる。 |
| Ejectability | Skill や私的な変更管理ノートを撤去しても、開発、ビルド、テスト、実行、デプロイを続けられる。恒久的な仕様や知見は通常のプロジェクト資産へ移せる形で記録する。 |
| Agent Independence | 各 Skill は単体で利用できる。モデルやホストを変更しても仕様・テストの書き直しは不要。仕様、設計判断、検証結果は人間が確認でき、成果物と現在の作業状態から再開できる。 |
| Process Metadata Isolation | Change ID や要求・受入条件・Issue・Slice の管理用 ID は私的なノート内に置く。コード、コメント、テスト名、設定、公開文書などは業務用の表現を使い、追跡は私的なノートからプロジェクト成果物への一方向とする。既存の業務 ID や外部規格の ID は通常どおり扱う。 |
| Evidence-based Completion | 現在の変更に対する証跡で受入条件を判定する。既存のテスト、型検査、Lint、CI、DB 制約など、再現できる機械的検証を優先する。承認は進行の根拠、検証は品質判定の根拠とする。 |
| Bounded Execution | ユーザーとホストが指定した上限の範囲で調査・実装・検証を行う。停止は進展、残る手段、Budget、リスクで判断する。上限に達しても要求、受入条件、テスト、品質基準を維持する。 |
| Human Attention as a Finite Resource | 既存資料から判断できる事項を調べ、低リスクで可逆的な判断は既存方針の範囲内で行う。重要な判断は根拠を残し、製品仕様、外部契約、重大なリスク、不可逆的変更に関わる未決事項を確認する。質問で仕様や設計が実質的に改善する間だけ続ける。 |
| Optional Delegation | 外部 Skill は任意の作業手段として使える。委譲時は作業範囲、要求・制約、成果物、Budget、終了条件を引き継ぎ、結果は既存の Change 成果物へ反映する。 |

## Skill と状態遷移

| Skill | 責務 | 到達状態 |
|---|---|---|
| `draft-change` | 合意された方針を検証可能な要求と受入条件にする。 | `Draft` → `Ready for Design` |
| `design-change` | 技術設計、実装範囲、検証方法、実行契約を定める。 | `Ready for Design` → `Ready for Implementation` |
| `implement-change` | 合意された範囲と制約に沿って実装し、引き渡しに必要な証跡を残す。 | `Ready for Implementation` → `Implementing` → `Ready for Verification` |
| `verify-change` | 仕様適合性と必要な品質基準を独立に検証する。 | `Ready for Verification` → `Implemented` |

差し戻し先は原因で決めます。要求の不足は `Draft`、設計の不備は `Ready for Design`、実装の不備は `Implementing`、証跡不足は `Ready for Verification` に戻します。最終完了を判定するのは `verify-change` です。

## 成果物

標準配置は `.memo/changes/<change-id>/` です。リポジトリで指定した私的な領域も使えます。

| 成果物 | 内容 |
|---|---|
| `spec.md` | 規範となる要求、制約、受入条件と Change の状態 |
| `plan.md` | 技術設計、実装スライス、検証計画と結果、Execution Checkpoint |
| `goal.md` | 設計時に定める実行範囲、制約、必要に応じた Budget、完了・停止条件 |
| `issues.md` | 未決事項、矛盾、ブロッカー |
| `sources/`、`evidence/`（任意） | 判断に用いる入力資料と、詳細な検証証跡 |

外部での壁打ちからは Background、Objective、Scope、Out of Scope、Agreed Decisions、Open Decisions、Assumptions、References を `draft-change` の入力として受け取れます。受け渡しの形式と対話環境は任意です。合意済みの判断はそのまま使い、範囲外の論点は必要に応じて別の変更候補にします。入力資料は判断の根拠として扱い、規範は `spec.md` に記録します。

外部 Skill を使う場合も、仕様、計画、承認、検証は既存の成果物と状態遷移に沿って扱います。Superpowers、Matt Pocock Skills、pstack などは調査、計画、実装、検証の補助に利用できます。用途に応じて実行手段を選べます。

## 実行と再開

Goal 対応ホストでは、反復実行やコンテキスト管理をホストに任せます。Goal 非対応でも同じ契約で各 Skill を実行できます。単体の実装は `Ready for Verification` まで、単体の検証は判定と差し戻しまでを担当します。変更全体の実行または検証と修正が許可されている場合は、許可範囲の実装不備を修正してから、改めて独立に検証します。自動で引き渡せない場合は次の担当とチェックポイントを報告します。

Budget は調査範囲、時間やトークン、再試行や検証、人間への質問や承認要求に適用できます。定性的な制約も使えます。取得できない数値は不明のまま扱います。ブロッカー、上限到達、安全に進められる手段の枯渇などで停止する場合は、完了扱いにせず、`plan.md` に現在の作業状態、証跡、残作業、次の行動を残します。再開時は実際の差分と証跡に照らし合わせ、影響を受けた検証は更新します。

既存の Change はそのまま利用できます。`goal.md` がない場合は、十分な `spec.md`、`plan.md`、`issues.md` から実行範囲と終了条件を導いて `plan.md` に記録します。状態遷移が既存の進行条件となります。

観察可能な振る舞いが変わる変更、複数コンポーネントをまたぐ変更、互換性や移行の検証が必要な変更には一連の Skill が適しています。機械的で低リスクな変更は、ユーザーやリポジトリの規約に応じた進め方を選べます。

## インストール

利用したい Skill のディレクトリを、ホストの Skill ディレクトリへコピーします。4つをまとめて導入する例です。

```bash
cp -R draft-change design-change implement-change verify-change <skills-dir>/
```

Skill 本文は英語、Change 成果物は原則日本語です。成果物の言語はユーザーやリポジトリの指定を優先します。
