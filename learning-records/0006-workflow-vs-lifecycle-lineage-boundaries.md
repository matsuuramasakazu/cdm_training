# ワークフロー遷移と取引ライフサイクル遷移の直交構造と各要素の責務境界

学習者は Lesson 0001（トップダウン全体鳥瞰図）の復習として、CDM における「業務手続きの前後関係（ワークフロー軸）」と「取引状態の前後関係（ライフサイクル軸）」という直交する 2 本の Lineage の仕組みと、構成要素ごとの責務範囲・責務外境界を一次ソースで確認し、為替フォワードの一部解約提案の訂正・承認シナリオにおいて両軸の参照先と `action` を正確に判別できることを確認した。

## Evidence
- **一次ソース検証箇所**:
  - `common-domain-model/rosetta-source/src/main/rosetta/event-workflow-type.rosetta` (L1, L29-L97, L121-L130): `WorkflowStep`, `Workflow`, `EventInstruction`, `WorkflowStepApproval`, `EventTimestamp`, `WorkflowState`, `MessageInformation`, `condition WorkflowStepStatus`, `condition CounterpartyPositionBusinessEventOrBusinessEventOrProposedEventChoice`
  - `common-domain-model/rosetta-source/src/main/rosetta/event-workflow-func.rosetta` (L15-L228): `Create_WorkflowStep`, `Create_AcceptedWorkflowStep`, `Create_AcceptedWorkflowStepFromInstruction`, `Create_ProposedWorkflowStep`, `Create_RejectedWorkflowStep`, `Create_Workflow`
  - `common-domain-model/rosetta-source/src/main/rosetta/event-workflow-enum.rosetta` (L12-L48): `EventTimestampQualificationEnum`, `WorkflowStatusEnum`
  - `common-domain-model/rosetta-source/src/main/rosetta/event-common-type.rosetta` (L31-L68, L188-L206, L235-L241): `Instruction`, `PrimitiveInstruction`, `BusinessEvent`, `SplitInstruction`, `TradeState`, `State`
  - `common-domain-model/rosetta-source/src/main/rosetta/event-common-enum.rosetta` (L19-L22, L175-L182): `ActionEnum`, `ClosedStateEnum`
  - `common-domain-model/rosetta-source/src/main/rosetta/event-common-func.rosetta` (L1151-L1170, L2110-L2250): `Create_BusinessEvent`, `Create_TradeState`, `Create_Observation`, `Create_Valuation`
  - `common-domain-model/rosetta-source/src/main/rosetta/base-staticdata-identifier-type.rosetta` (L8-L26): `AssignedIdentifier`, `Identifier`
  - `common-domain-model/docs/event-model.md` (L878-L1114): Lineage・Workflow 解説
- **学習者の理解確認（為替フォワード一部解約の提案訂正シナリオ）**:
  - 約定確定（`WS#1` → `TradeState #1`）→ 一部解約提案の誤入力（`WS#2`）→ 承認前の訂正提案（`WS#3`）→ 承認確定（`WS#4`）のケースに対し、以下を全問正確に回答した。
    1. `WS#3` の `action` = `Correct`、`previousWorkflowStep` = `WS#2`
    2. `WS#3` の `proposedEvent -> instruction -> before` = `TradeState #1`
    3. `WS#4` の `previousWorkflowStep` = `WS#3`、`businessEvent -> instruction -> before` = `TradeState #1`

## 一次ソースに基づく整理

### 1. 直交する 2 本の Lineage の全体構造
- `event-workflow-type.rosetta:L1` に `Workflow concepts (orthogonal to business event)` と明記されている通り、CDM では業務プロセスと取引状態遷移を独立した 2 軸で管理する。
  - **軸 1（ワークフロー軸 / Workflow Lineage）**: `WorkflowStep -> previousWorkflowStep [metadata reference]` による業務手続き・監査証跡の後方参照リンク。
  - **軸 2（ライフサイクル軸 / Trade State Lineage）**: `BusinessEvent -> instruction -> before [metadata reference]` と `BusinessEvent -> after` による取引スナップショット間の因果リンク。
- **橋渡し役としての `EventInstruction`**（`event-workflow-type.rosetta:L72-L85`）:
  - 提案段階の `WorkflowStep -> proposedEvent` が `EventInstruction` 型であり、確定後の `BusinessEvent` も `EventInstruction` を継承（`extends`）する。
  - これにより `Create_AcceptedWorkflowStepFromInstruction`（`event-workflow-func.rosetta:L111-L145`）では、提案された `EventInstruction` の `instruction` / `intent` / `eventDate` / `effectiveDate` をそのまま `Create_BusinessEvent`（`event-common-func.rosetta:L2110-L2142`）へ渡して確定イベントへ昇格させられる。

### 2. 軸 1（ワークフロー遷移）の要素別責務範囲
| 要素（型・属性） | 責務の範囲 | 責務の範囲外 | 根拠 |
|---|---|---|---|
| `WorkflowStep` / `Workflow` | 1 回の業務アクション（提案・訂正・承認・却下・取消・確定通知）を表す `[metadata key]` 付きノードと、その配列コンテナ（`Workflow -> steps`）。 | 取引の金額計算や契約状態の更新そのもの。 | `event-workflow-type.rosetta:L37-L70` |
| `previousWorkflowStep` (`[metadata reference]`) | 直前の `WorkflowStep` を `as-key` で参照し、①同一イベント内の手続き履歴（提案→訂正→承認/却下）と ②連続する別イベント間の業務連鎖（例：約定→契約成立）を繋ぐ。 | 変更対象の取引状態（`TradeState`）の指定。 | `event-workflow-type.rosetta:L46-L47`, `event-workflow-func.rosetta:L24, L62-L63, L105-L106, L187-L188, L217-L218` |
| `proposedEvent` / `businessEvent` / `rejected` | ステップが「提案中（`EventInstruction`）」「確定済（`BusinessEvent`）」「却下（`rejected = True`）」のいずれにあるかを排他的に表す（`condition WorkflowStepStatus`）。ポジション単位では `counterpartyPositionBusinessEvent` を用いる。 | `proposedEvent` や `rejected` は取引状態（`TradeState`）を進めない。 | `event-workflow-type.rosetta:L41-L44, L58-L66`, `event-workflow-func.rosetta:L195-L221` |
| `action` (`ActionEnum`: `New` / `Correct` / `Cancel`) | 事務・電文起票レベルの新規・訂正・取消を表し、関数内の制約で許可遷移を統制する（先行なしは `New` のみ、提案中の修正は `Correct`、`Cancel` 済ステップの後続は作成不可）。 | 当事者間の再交渉による契約条件変更（Amendment）や中途解約（Termination）。これらは `action = New` の新規 `BusinessEvent` で表現する（`docs/event-model.md:L1001-L1003`）。 | `event-common-enum.rosetta:L19-L22`, `event-workflow-func.rosetta:L29-L42, L84-L88, L161-L167` |
| `approval` (`WorkflowStepApproval`) | 複数当事者が関わるステップにおける各当事者（`party`）単位の承認／否認（`approved`）・却下理由（`rejectedReason`）・時刻（`timestamp`）の記録。 | ステップ全体の確定（`businessEvent` 格納）そのもの。 | `event-workflow-type.rosetta:L29-L35, L45` |
| `nextEvent` (`EventInstruction`) | 現ステップ完了後に実行予定の後続イベントの事前合意（前方への意図表明。例：約定時の Clearing 提出予定）。 | すでに実行された履歴のリンク（Lineage）。 | `event-workflow-type.rosetta:L48, L59-L62` |
| `eventIdentifier` / `timestamp` / `workflowState` / `messageInformation` | イベント ID と版番号（`AssignedIdentifier -> version`：`New`=1、`Correct`/`Cancel`>1）、複数時点の ISO 8601 日時と区分（`EventTimestampQualificationEnum`）、外部インフラ（DTCC TIW・CME 等）向けステータス（`WorkflowStatusEnum`）・コメント、電文ヘッダ。 | 取引自体の ID（`Trade -> tradeIdentifier`）とは別責務。`workflowState` は補助表示であり、構造的遷移の代替ではない。 | `event-workflow-type.rosetta:L49-L51, L56, L87-L97, L121-L130`, `base-staticdata-identifier-type.rosetta:L8-L26` |

### 3. 軸 2（取引ライフサイクル遷移）の要素別責務範囲
| 要素（型・属性） | 責務の範囲 | 責務の範囲外 | 根拠 |
|---|---|---|---|
| `BusinessEvent` (`extends EventInstruction`) | 確定した 1 つの不可分（アトミック）なライフサイクルイベント。`instruction (0..*)`（入力群）と `after TradeState (0..*)`（出力結果群）を対で保持し、`eventDate` 必須制約と自動分類 `eventQualifier` を持つ。 | 承認・却下・電文時刻等の業務手続き情報。 | `event-common-type.rosetta:L60-L68`, `event-common-func.rosetta:L2110-L2142` |
| `Instruction` と `before` (`[metadata reference]`) | 1 取引単位の「変更前スナップショットへのキー参照（`before`）＋ 操作命令（`primitiveInstruction`）」のペア。`condition NewTrade` により `execution` 存在と `before` 不在が同値（鎖の始点）。 | 複数取引をまたぐ統合処理（親の `BusinessEvent -> instruction (0..*)` リストの責務）。`before` の実体コピーは行わない。 | `event-common-type.rosetta:L31-L43` |
| `PrimitiveInstruction` | `before` へ適用する基本操作（`execution`, `quantityChange`, `termsChange`, `partyChange`, `split`, `exercise`, `reset`, `transfer` 等）。`Create_TradeState` が固定順序で適用し、1 対 N 分岐は `condition ExclusiveSplitPrimitive` により `split -> breakdown` 内へ閉じ込める。 | イベント種別名の直接宣言（命令・結果・`intent` から `Qualify_*` が判定）。 | `event-common-type.rosetta:L37-L39, L45-L58, L188-L190`, `event-common-func.rosetta:L2147-L2250` |
| `BusinessEvent -> after` (`TradeState`) | イベント実行結果として新規生成される取引スナップショットの完全実体（`[metadata key]` を持ち、後続イベントの `before` から参照される）。 | 既存 `TradeState` の破壊的上書きは行わない。 | `event-common-type.rosetta:L65, L198-L206` |
| `TradeState -> state` (`positionState`, `closedState`) | そのスナップショット時点のポジション段階（`Executed`, `Formed`, `Settled`, `Closed`）と閉鎖理由（`Terminated`, `Novated`, `Exercised` 等）。鎖の終端を示す。 | ワークフロー承認状態（Pending / Rejected 等）。 | `event-common-type.rosetta:L202, L235-L241`, `event-common-enum.rosetta:L175-L182` |
| `TradeState` 配下の 4 履歴（`resetHistory` 等） | 単一取引に蓄積された Fixing・決済・離散観測・時価評価の実績ログ（`before` から引き継いで追記）。 | イベント間の前後リンクそのもの（リンクは `before` と `after` の組）。 | `event-common-type.rosetta:L203-L206`, `event-common-func.rosetta:L1151-L1170` |

### 4. 一次ソース内の仕様上の注意点（`WorkflowStep` 制約間の干渉）
- `event-workflow-type.rosetta:L58-L63` の `condition WorkflowStepStatus`、`Create_RejectedWorkflowStep`（`event-workflow-func.rosetta:L195-L221`）、および `Create_WorkflowStep` の `Cancel` 仕様コメント（`L25`）では、却下ステップ（`rejected = True`）や取消ステップ（`action = Cancel`）は `businessEvent` も `proposedEvent` も持たない前提となっている。
- 一方、直後の `condition CounterpartyPositionBusinessEventOrBusinessEventOrProposedEventChoice`（`event-workflow-type.rosetta:L65-L66`）は `required choice counterpartyPositionBusinessEvent, businessEvent, proposedEvent`（3 属性のいずれか 1 つ必須）となっており、却下・取消ステップのバリデーション時に両制約が干渉しうる不整合が現行 `.rosetta` 内に存在する。

## Implications
- **ドキュメント間の役割分担（反映済）**:
  - `lessons/0001-cdm-top-down-overview.html`（全体鳥瞰図）：L1 `WorkflowStep` 解説への 1 項目補足、Section 3 末尾へのコンパクトな 3 行比較表と詳細先リンク、および Section 6 の記憶定着クイズ Q4（一部解約の提案訂正シナリオ）に凝縮。
  - `lessons/0009-lifecycle-foundation-and-cross-product-events.html`（Phase 4 共通基盤）：Section 6（`#workflow-lineage`）に「全体像：直交する 2 本の前後関係（Lineage）の図」（共有 SVG コンポーネント）、`EventInstruction` 橋渡しと補助要素の要点、および `Cancel` に加え `rejected = True` も `required choice` と干渉する一次ソース注意点を反映（Lesson 0014 からも参照リンクを接続）。
  - `reference/workflow-lifecycle-lineage-guide.html`（独立した常時参照リファレンス・`REFERENCE 04`）：直交する 2 本の Lineage 全体図、3 つの責務境界線、ワークフロー軸・橋渡し・ライフサイクル軸の全要素別「責務の範囲／責務外」早見表、および `Create_*WorkflowStep` 関数群一覧を収載（`lifecycle-create-functions-guide.html` は `Create_*` 関数群の実装構造に特化させたまま分離維持）。
  - `reference/glossary.html`（用語集）：`直交する 2 本の前後関係（Lineage）とイベント命令の橋渡し` エントリを追加し、既存 `WorkflowStep` 遷移エントリにも `rejected = True` の制約干渉を補足。
- **今後のセッションへの影響**:
  - 学習者はワークフロー上の `Correct` / `Cancel` / `rejected` と取引ライフサイクル上の `TermsChange` / `QuantityChange` / `ClosedState`、ならびに `previousWorkflowStep` と `Instruction -> before` の参照先の違いを正確に区別できているため、以降のレッスンではこの前提を土台に具体的なイベント設計・マッピングへ進める。
