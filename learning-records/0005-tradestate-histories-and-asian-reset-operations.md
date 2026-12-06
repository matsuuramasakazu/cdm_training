# TradeState 4種の履歴更新イベント運用と FX AverageRateOption の Reset / Observation 設計

学習者は Lesson 0001（トップダウン全体鳥瞰図）の復習として、`TradeState -> resetHistory` が更新されるイベント運用、FX `AverageRateOption` における観察期間中の `Reset -> observations` の埋め方と利用される CDM の function、および `TradeState` が持つ 4 種の `*History` 属性の比較について一次ソースを確認・整理した。

## Evidence
- **型定義（`TradeState`, `Reset`, `ResetInstruction`, `ObservationEvent`, `TransferState`, `Valuation` 等）**:
  - `common-domain-model/rosetta-source/src/main/rosetta/event-common-type.rosetta` (L144-L152, L198-L293, L526-L556)
  - `common-domain-model/rosetta-source/src/main/rosetta/observable-event-type.rosetta` (L102-L125)
- **状態遷移・計算・ワークフロー関数**:
  - `common-domain-model/rosetta-source/src/main/rosetta/event-common-func.rosetta` (L120-L147, L202-L287, L579-L672, L956-L962, L1144-L1170, L1254-L1278, L2110-L2250)
  - `common-domain-model/rosetta-source/src/main/rosetta/event-qualification-func.rosetta` (L99-L115, L163-L184, L659-L672, L696-L715, L862-L869)
  - `common-domain-model/rosetta-source/src/main/rosetta/event-workflow-func.rosetta` (L15-L110)
  - `common-domain-model/rosetta-source/src/main/rosetta/observable-event-func.rosetta` (L9-L61)
  - `common-domain-model/rosetta-source/src/main/rosetta/event-instructioncomposition-reset-enum.rosetta` (L1-L12)
  - `common-domain-model/rosetta-source/src/main/rosetta/event-instructioncomposition-reset-type.rosetta` (L1-L44)
  - `common-domain-model/rosetta-source/src/main/rosetta/event-instructioncomposition-reset-func.rosetta` (L1-L227)
- **FpML Ingest・公式ドキュメント・検証済み実データ**:
  - `common-domain-model/rosetta-source/src/main/rosetta/ingest-fpml-confirmation-product-fxoption-func.rosetta` (L143-L192)
  - `common-domain-model/docs/event-model.md` (L40-L45, L230-L275, L586-L628)
  - `common-domain-model/rosetta-source/src/main/resources/ingest/input/fpml-5-13-products-fx-derivatives/fx-ex21-avg-rate-option-parametric-plus-rate-observation.xml` (L59-L103)
  - `common-domain-model/rosetta-source/src/main/resources/ingest/output/fpml-confirmation-to-trade-state/fpml-5-13-products-fx-derivatives/fx-ex21-avg-rate-option-parametric-plus-rate-observation.json` (L38-L74)
  - `common-domain-model/rosetta-source/src/main/resources/functions/sec-lending/create-security-lending-invoice-func-output.json` (L355-L635)

## 一次ソースに基づく整理

### 1. `Reset` と `Observation` の設計原則
- **`Observation` は取引から独立したルート型（`[rootType]`, `[metadata key]`）**：`observable-event-type.rosetta` (L102-L107) および `docs/event-model.md` (L239-L242) の通り、市場データ観測（`observedValue` + `observationIdentifier`）は特定の取引やライフサイクルイベントから独立して生成され、複数の取引で参照・再利用される前提で設計されている。
- **`Reset` は取引固有の確定値と監査証跡の束ね役**：`event-common-type.rosetta` (L223-L233) において、`Reset` は確定済みの `resetValue Price (1..1)` と `resetDate date (1..1)` を必須属性として持ち、算出根拠となった市場データへの参照 `observations Observation (1..*) [metadata reference]` を保持する。また、`observations count > 1` のときはデータルール `condition AveragingMethodologyExists` により `averagingMethodology AveragingCalculation (0..1)` が必須となる。
- **`Trade` の不変性**：`docs/event-model.md` (L40-L45, L588-L592) に記載の通り、Reset イベントは `Trade`（契約条件）を書き換えず、`TradeState -> resetHistory` に新しい `Reset` を追記した新しい `TradeState` を返す。

### 2. FX `AverageRateOption` の観察期間中における `observations` の運用
- **結論**：観察期間中に日々の観測ごとに `TradeState -> resetHistory` 内の既存 `Reset` を逐次書き換えて `observations` を 1 件ずつ埋める運用ではなく、**観察期間中は取引外で `Observation` インスタンスを蓄積し、観察期間終了（Reset 確定）時に全観測を参照・集約した 1 件の `Reset` を `ResetInstruction` 経由で `resetHistory` に一括追記する運用**が一次ソース上の前提となっている。
- **一次ソース上の根拠（4 点）**：
  1. **`Reset` に未確定状態を表現する属性構成がない**：`resetValue` と `resetDate` がいずれも `(1..1)` 必須であり、観察途中で平均値が未確定のまま `Reset` を仮登録して後続イベントで埋める構造になっていない。
  2. **`Create_Reset` と `Qualify_Reset` が「1 イベント = 1 `Reset` 追記」を前提にしている**：`Create_Reset` (`event-common-func.rosetta:L623-L633`) は `add reset -> resetHistory: instruction -> reset` による追記のみを行い、既存要素の更新を行わない。`Qualify_Reset` (`event-qualification-func.rosetta:L659-L671`) も `beforeTradeState -> resetHistory count + 1 = afterTradeState -> resetHistory count` を認定条件としている。
  3. **複数日平均の公式実装・テスト出力が期間終了時の一括追記になっている**：証券貸借の請求計算 `Create_AssetReset` (`observable-event-func.rosetta:L27-L44`) および公式出力 `create-security-lending-invoice-func-output.json` (L355-L635) では、期間終了日（`resetDate`）に日次 `Observation` リスト全体を `observations` へ格納し、算術平均を `resetValue`、`averagingMethodology` に `Arithmetic` を設定した 1 個の `Reset` を `resetHistory` に追記している。
  4. **観察期間途中の FpML 確認書の Ingest 結果**：`fx-ex21-avg-rate-option-parametric-plus-rate-observation.xml` (L59-L103) には 11/1〜11/5 の途中 `<rateObservation>` が含まれるが、`ingest-fpml-confirmation-product-fxoption-func.rosetta` (L143-L192) および変換出力 `fx-ex21-avg-rate-option-parametric-plus-rate-observation.json` (L38-L74) では観察スケジュール・時刻・情報ソースを `OptionPayout -> observationTerms` に格納するのみで、途中観測値は `Trade` にも `resetHistory` にも記録されない。
- **現行 CDM の実装カバレッジと拡張点**：
  - `CalculateReset` (`event-common-func.rosetta:L579-L621`) は現行では `PerformancePayout` と `InterestRatePayout` のみ分岐実装されており、**`OptionPayout`（FX `AverageRateOption`）や `SettlementPayout`（NDF）の自動リセット計算は未実装**。
  - 標準の平均関数 `ResolveObservationAverage` (`observable-event-func.rosetta:L46-L61`) は単純算術平均のみ実装されており、加重平均（`weight` 付き）は未対応。
  - したがって FX `AverageRateOption` では、観察日スケジュールの解釈と加重／算術平均計算・`Reset` 生成をアダプター／外部実装（`ResolveReset` / `ResolveObservation` の実装・拡張）で行い、状態遷移（`Create_Reset` / `Create_BusinessEvent`）に CDM 標準関数を利用する構成になる。

### 3. Reset 処理に関わる CDM Function 一覧
- **状態遷移・イベント生成レイヤー（全商品共通）**：
  - `Create_WorkflowStep` / `Create_AcceptedWorkflowStep` (`event-workflow-func.rosetta:L15-L110`)：`BusinessEvent` を `WorkflowStep` にラップし、タイムスタンプ・イベントID・`previousWorkflowStep`（系譜）を付与。
  - `Create_BusinessEvent` (`event-common-func.rosetta:L2110-L2142`)：`Instruction`（`before` + `primitiveInstruction`）を受け取り、`after` の `TradeState` 群を生成。
  - `Create_TradeState` (`event-common-func.rosetta:L2147-L2250`)：単一 `TradeState` に各プリミティブ命令を所定順で適用。`primitiveInstruction -> reset` は **7 番目**（`transfer` の直後）に `Create_Reset` を呼び出す。
  - `Create_Reset` (`event-common-func.rosetta:L623-L633`)：`ResetInstruction` の `reset` を `TradeState -> resetHistory` に追記（`trade` は不変）。
  - `Qualify_Reset` (`event-qualification-func.rosetta:L659-L671`)：`after` が 1 件・`trade` 不変・`resetHistory` 件数が `+1` であることをもってイベントを `Reset` と認定。
- **Reset 値算出・観測解決レイヤー（補助・拡張点）**：
  - `ResolveReset` (`event-common-func.rosetta:L202-L208`)：`[codeImplementation]`。`TradeState` と `date` から `Reset` を返す外部実装用インターフェース。
  - `CalculateReset` (`event-common-func.rosetta:L579-L621`)：`CalculateResetInstruction` から `Reset` を計算（現行は `PerformancePayout` と `InterestRatePayout` のみ対応）。
  - `ResolveObservation` (`observable-event-type.rosetta:L119-L125`)：`[codeImplementation]`。1 件以上の `ObservationIdentifier` と任意の `AveragingCalculationMethod` から市場データを解決する外部連携インターフェース。
  - `ResolveObservationAverage` (`observable-event-func.rosetta:L46-L61`)：複数 `Observation` の単純算術平均を算出。
  - `Create_AssetReset` / `Create_AssetPayoutTradeStateWithObservations` (`observable-event-func.rosetta:L9-L44`)：証券貸借 Billing 向けの複数日観測・平均算出と `resetHistory` 追記の実装例。
  - （参考）`cdm.event.instructioncomposition.reset`（`ResetInstructionState`, `UpdateResetCompositionState` 等、`event-instructioncomposition-reset-type.rosetta` / `event-instructioncomposition-reset-func.rosetta`）：金利の Floating Rate Reset に向けて、期間決定・営業日調整・観測日生成など複数ステップの中間状態を `TradeState` の外で段階的に積み上げ、最後に `ResetInstruction` を出力するエンジン設計。

### 4. `TradeState` の 4 種の History 運用比較
| 属性名（要素型） | 格納する内容 | 対応 Primitive / Instruction | 更新 Function（`Create_TradeState` 適用順） | 更新方式 | 主な Qualification Function | `CounterpartyPositionState` での有無 |
|---|---|---|---|---|---|---|
| `resetHistory` (`Reset (0..*)`) | リセット値・フィキシング値（変動金利、株価、NDF フィキシング、アジアン平均レート等）＋根拠 `Observation (1..*)` 参照・平均手法 | `reset` (`ResetInstruction`) | `Create_Reset`（7 番目） | 追記のみ（`add`） | `Qualify_Reset` | なし |
| `transferHistory` (`TransferState (0..*)`) | 現金・証券・コモディティの受渡履歴（`ScheduledTransfer` / `UnscheduledTransfer` / `ContingentTransfer`）と決済ステータス | `transfer` (`TransferInstruction`) | `Create_Transfer`（6 番目） | 追記（`add`）。`Create_PartyChange` (`L956-L957`) では新取引側を `EmptyTransferHistory()` でクリア | `Qualify_CashTransfer` / `Qualify_SecurityTransfer` 等 | なし |
| `observationHistory` (`ObservationEvent (0..*)`) | 離散イベントの観測履歴（`creditEvent` または `corporateAction` の `one-of`） | `observation` (`ObservationInstruction`) | `Create_Observation`（9 番目） | 追記のみ（`add`） | `Qualify_CreditEventDetermined` / `Qualify_CorporateActionDetermined` | あり |
| `valuationHistory` (`Valuation (0..*)`) | 時価評価（MtM / Mark-to-Model / CCP 時価、`amount`, `timestamp`, `scope`, `delta` 等） | `valuation` (`ValuationInstruction`) | `Create_Valuation`（10 番目） | 追記（`replace = False`）または全置換（`replace = True`） | `Qualify_ValuationUpdate` | あり |

- **設計上の重要な区別**：
  1. `resetHistory -> observations`（`Observation`：為替レートや金利等の市場数値）と `observationHistory`（`ObservationEvent`：`CreditEvent` / `CorporateAction` 専用）は型も用途も異なる。
  2. `resetHistory` と `transferHistory` は 1 対 1 に対応しないため（`docs/event-model.md:L614-L622`）、独立したプリミティブ・履歴リストとして分離されている。
  3. `Create_Valuation` のみが `replace` フラグによる履歴全置換に対応している。

## Implications
- **Lesson 0001 と用語集への役割分担**：Lesson 0001 は全体の俯瞰ページであるため、L4 `TradeState` の解説内では 4 種の `*History` について 4 行の簡潔な箇条書き（要素型・一言責務・`observationHistory` に数値レートが入らない点）のみに留め、各型・制約（`Reset` / `Observation`、`TransferState`、`ObservationEvent`、`Valuation`）の詳細は `reference/glossary.html` に配置する。イベント運用や `Create_*` / `CalculateReset` 等の関数詳細は本記録を起点に Phase 4（Lesson 0011 / 0013）へ引き継ぐ。
- **Lesson 0011（NDF / NDS ライフサイクル）作成時**：`Observation` → `ResetInstruction` → `Create_Reset` → `Transfer` の基本フローとともに、`CalculateReset` が現行では `SettlementPayout` 未実装である点を明記する。
- **Lesson 0013（アジアン・バリア・マルチフォワードのライフサイクル）作成時**：FX `AverageRateOption` における「観察期間中は取引外の `Observation` 蓄積 → 期間終了時に 1 件の `Reset` を `resetHistory` へ一括追記」の運用、`AveragingMethodologyExists`（`observations count > 1` 時の `averagingMethodology` 必須）、および `CalculateReset`（`OptionPayout` 未対応）と `ResolveObservationAverage`（加重平均未対応）の現行制約を一次ソース準拠で整理する。
