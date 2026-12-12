# CMA 観察記録票

## CMA Observation Coding Sheet (Data Dictionary, Recording Form & Demo Examples)

| 項目 | 内容 |
| :--- | :--- |
| **日本語名** | CMA 観察記録票 |
| **英語名** | CMA Observation Coding Sheet |
| **バージョン** | v1.1 Draft（次期改訂ドラフト） |
| **作成基準日** | 2026-12-12 |
| **保存先基準** | Google Drive `CMA > 02_RESEARCH` / GitHub `cma-theory-core/docs/validation/` |
| **文書種別** | Research Validation Protocol — Observation Coding Sheet（一次資料に未定義の研究設計案） |
| **位置づけ** | CMA Research Validation Protocol v1.0（DOI: `10.5281/zenodo.25122758`）の次期改訂ドラフト（v1.1 Draft） |
| **準拠正本** | Complex Multilayered Abuse (CMA) Theory Definition Version 2.1.1 |
| **正本 DOI / URL** | `10.5281/zenodo.24737914` / https://doi.org/10.5281/zenodo.24737914 |
| **著者** | Tatsuki Nakamura（中村達希） |
| **ORCID** | 0009-0004-9696-7896 |
| **文書状態** | v1.1 Draft（次期改訂ドラフト／実データ未適用） |
| **実証状態** | Empirical validation not established（Level C 未確立） |
| **正本への影響** | なし（正本の改訂・層追加を伴わない） |

> **位置づけ・利用制限に関する重要注記**：本記録票は、準拠正本（Theory Definition v2.1.1）、`CMA_Operational_Definitions_v1.1.md`、および `CMA_Coding_Manual_v1.1.md` に基づいて質的資料・制度応答ログを記録するための「研究用設計テンプレート（一次資料に未定義の研究設計案）」である。v1.0 の 16 フィールド構造に対する後方互換性を維持しつつ、循環分析回避・欠測区別・競合モデル比較・倫理審査のための 15 補助フィールドを追加している。**個人の臨床診断、心理評価、または虐待重症度の判定・スコア化には使用しない。**

---

## 0. 記録票設計の 4 原則（v1.1 拡張継承）

1. **Experience $\neq$ Data $\neq$ Concept（Research Architecture V2.1 §5）**
   資料上の観察事実（`Raw_Observation`）と、分析者の解釈・根拠（`Coder_Notes`）、代替説明（`Alternative_Explanation`）を物理的に別のフィールドへ分離する。さらに v1.1 では、ゲート前一次観察（`Raw_L05_A` / `Raw_L05_B`）と条件付きゲート判定（`Gate_Status` / `Gate_Reason`）を分離し、Incorporation Bias（循環分析）を防止する。
2. **匿名化と出典追跡性・系譜独立性の両立**
   個人情報・固有名詞を直接記録欄に残さず、匿名化 ID（`Case_ID`, `Source_ID`, `Coder_ID`）、位置情報（`Source_Location`）、および原資料の系譜（`Source_Lineage`）によって元資料へ追跡可能な状態を保ちつつ、同一原典の転載・孫引きを独立資料として重複計上しない。
3. **反証可能性の組み込み（反対証拠・代替説明・欠測区別の必須化）**
   `Coding_Result` が `P`（観察あり）であっても、必ず `Alternative_Explanation`（代替説明）と `Counter_Evidence`（反対証拠）を記入する（該当なしの場合も `None observed` と明記する）。`C`（証拠不一致）発生時は `Counter_Evidence` に矛盾する双方の独立 `Source_ID` と抜粋を並記する。また、`U` 判定時は `Observation_Opportunity` と `Missing_Reason` を必須記録し、欠測を閉鎖性（`L01` / `L04` の `P`）と混同しない（欠測非閉鎖性原則）。
4. **循環論法・当事者帰責・二重計上の防止**
   環境構造の維持そのものの観察（`SM-IND`）と、L05 記述に対する環境側の応答（`Env_Response_Link`）を独立フィールドで管理し、最小意味単位での `1-to-1 Evidence Mapping`（`A-05` および BC04 訂正ルール）を徹底して単なる「5 層の合計点」による判定を行わない。

---

## 1. データ辞書（全 31 フィールド仕様一覧）

1 レコードにつき 1 つの「最小意味単位（節／文）または出来事単位 × 単一の `Target_Domain`（1-to-1 Evidence Mapping）」を記録する。v1.0 互換の基本 16 フィールド（01〜16）と、v1.1 後方拡張の補助 15 フィールド（17〜31）の全 31 フィールドで構成される。

### 1.1 基本 16 フィールド（01〜16：v1.0 完全互換）

| No. | フィールド名 | 日本語名 | 入力形式・許容値 | 必須区分 | 記入ルール・目的 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | `Record_ID` | 記録 ID | `OBS-[事例略号]-[連番]` | **必須** | 記録単位を一意に識別する ID（例：`OBS-DR04-01`, `OBS-DR04-02`）。発話段落を丸ごと複数層に引用せず、**節（Clause）または文（Sentence）単位**で分割採番し、**1 `Record_ID` ＝原則 1 `Target_Domain`（1-to-1 Evidence Mapping／`A-05`）** とする。<br>・**BC04 再監査反映（`P → N` 分離記録）**：同一 `Window_ID` 内で介入遷移（`P → N`）が生じた場合でも、**介入前の制限（`P`）と介入後の解除（`N`）を単一 `Record_ID` にまとめず、必ず別々の `Record_ID` として採番・記録する。** |
| 02 | `Case_ID` | 事例 ID | `CASE-[匿名番号]` | **必須** | 個人名を伏せた事例識別子。 |
| 03 | `Source_ID` | 元資料 ID | `SRC-[資料種別]-[番号]` | **必須** | 日誌・メール・相談ログ等の出典識別子。 |
| 04 | `Source_Location` | 出典該当箇所 | ページ、行、日時、タイムスタンプ等 | **必須** | 第三者が元資料の該当部分を再確認できる位置情報。 |
| 05 | `Observation_Date` | 観察日時・期間 | `YYYY-MM-DD` / 期間 / `U` | **必須** | 出来事の発生日または対象期間。不明時は `U` とする。 |
| 06 | `Window_ID` | 観察期間区分 | `T0` / `W01` / `W02` 等 | 推奨 | **単一エピソード・ウィンドウ（Episode Window／`A-02`）**：同一の関係性・環境文脈における連続した観察期間（`t_start` 〜 `t_end`）を 1 単位とする。環境や関係性が大きく転換した場合は `Window_ID` を区切り、次フェーズは別レコード群として記録する。 |
| 07 | `Analysis_Unit` | 分析単位 | `記述` / `出来事` / `関係` / `制度応答` / `期間` | **必須** | `CMA_Coding_Manual_v1.1.md` §1 に基づく単位区分。 |
| 08 | `Target_Domain` | 対象領域・層 | `L01` / `L02` / `L03` / `L04` / `L05` / `SM-IND` | **必須** | 5 層（`L01`〜`L05`）または独立構造維持指標（`SM-IND`）。1 `Record_ID` につき原則 1 領域。 |
| 09 | `Criterion_ID` | 観察基準 ID | `L01-A`〜`L05-C` / `L03a`, `L03b` / `SM-01`〜`03` / `N/A` | **必須** | `CMA_Operational_Definitions_v1.1.md` の該当基準 ID。 |
| 10 | `Raw_Observation` | 観察された事実 | 客観的記述・原文抜粋（解釈禁止） | **必須** | 「誰が・何を・どうしたか／どう記述されているか」の事実のみ。 |
| 11 | `Coding_Result` | 判定コード | `P` / `N` / `U` / `X` / `C` / `P -> N` | **必須** | 優先順位決定木（`C ＞ U ＞ X ＞ P / N`）に従った判定結果。<br>・**`P -> N`（`A-07` & BC04 規則）**：個別レコード段階では介入前（`P`）と介入後（`N`）を別々の `Record_ID` で記録し、`Window_ID` 集約行でのみ **`P -> N`** とし、`25. Pre_Post_Record_IDs` で両 `Record_ID` を紐づける（集計時は「反証・介入成立ケース」として独立カウントし、固定化ケースと非合算）。<br>・**維持層ゲート連動時の `L05-post` 判定（`A-04`）**：`22. Gate_Status` に応じて、CMA 帰結層としての二次変数 `L05-post` を切り分ける。`Gate_Status = 否定根拠で未充足`（`L01`〜`L04` のうち 2 層以上が `P` でないことが否定根拠で確認された場合）は **`L05-post = X`**（対象外：維持層不在）、`Gate_Status = 未確認`（資料不足・欠測等により維持層の充足状態を確認できない場合）は **`L05-post = U`**（判定不能）とする。なお、`20. Raw_L05_A` / `21. Raw_L05_B`（`L05-pre`）は `Gate_Status` に関わらず独立記録し、仮説検定には `L05-pre` を使用する。 |
| 12 | `Env_Response_Link` | 環境応答・関連参照 | 関連する `Record_ID` または `None` | 条件必須 | `L05-pre` 記述に対する周囲・制度の反応（H2 検証用／第 4 段階 `Env-response`）がある場合、相手側レコード ID を記載。 |
| 13 | `Alternative_Explanation` | 代替説明候補 | テキスト記述（空欄禁止） | **必須** | CMA 以外の説明（一時的対立、手続上の正当理由、時間的先行性を欠く既往疾患、競合モデル M0/M1/M2 等）を必ず検討して記載。 |
| 14 | `Counter_Evidence` | 反対証拠 | テキスト記述（ない場合は `None observed`） | **必須** | 同一期間内に観察された反対方向の事実・資料の有無。**`Coding_Result = C`（`A-10`）の場合は、推測で上書きせず、`Source_Lineage` で独立確認済みの矛盾する双方の `Source_ID` と該当抜粋を必ず並記する。** |
| 15 | `Coder_ID` | 分析者 ID | `CODER-A` / `CODER-B` 等 | **必須** | 独立コーディングを行った分析者の識別子。 |
| 16 | `Coder_Notes` | 判定根拠・留保 | テキスト記述 | **必須** | 決定木（Q1〜Q4）の適用理由、除外（`維持層不在` / `既往交絡`）・判定不能（`Uncontacted` / `Access-Blocked`）・調停・再判定メモ。 |

* **注記（`Target_Domain = SM-IND` について）**：循環論法を防ぐため、各層（`L01`〜`L05`）とは別に「離脱選択肢の実質的変化（`SM-01`）」「外部介入の到達度（`SM-02`）」「是正フィードバックの遮断（`SM-03`）」を記録する際は `SM-IND` を使用する。

### 1.2 補助 15 フィールド（17〜31：v1.1 後方拡張）

| No. | フィールド名 | 日本語名 | 入力形式・許容値 | 必須区分 | 記入ルール・目的 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 17 | `Source_Lineage` | 原資料の系譜 | `Original` / `Repost_or_Quote:[原典Source_ID]` / `Summary_or_Excerpt:[原典Source_ID]` | **必須** | 同一の一次記述が異なる媒体へ転載・引用された場合に「見かけの独立性」で重複計上することを防ぐ。同一一次原典に帰着する資料群は、独立した複数資料の裏付け（`C` 判定や資料十分性）として別々に数えない。 |
| 18 | `Observation_Opportunity` | 観察機会・網羅性 | `十分` / `部分的` / `不明` | **必須** | 当該観察期間・領域において、対象現象の有無を検証できるだけの観察機会・資料網羅性があったかを記録する。`X` 判定には原則 `十分` を要する。 |
| 19 | `Missing_Reason` | 欠測理由 | `N/A` / `未記録` / `取得不能` / `提供拒否` / `安全上収集せず` / `その他` | 条件必須 | `Coding_Result = U` の場合、および `Observation_Opportunity` が `部分的`/`不明` の場合に必須記録する。欠測そのものを `L01`/`L04` の `P` として扱わない（欠測非閉鎖性原則）。 |
| 20 | `Raw_L05_A` | 身体反応（ゲート前） | `P` / `N` / `U` / `X` / `C` / `N/A` | 条件必須 | `Target_Domain = L05`（または期間集約行）で必須。維持層（L01–L04）の判定を参照せずに独立判定した身体反応（`L05-pre`）。**H1a–c の仮説検定には本欄を用いる。** |
| 21 | `Raw_L05_B` | 記憶不連続（ゲート前） | `P` / `N` / `U` / `X` / `C` / `N/A` | 条件必須 | `Target_Domain = L05`（または期間集約行）で必須。維持層を参照せずに独立判定した記憶不連続性記述（`L05-pre`）。資料欠損とは厳格に分離し、**H1a–c の仮説検定には本欄を用いる。** |
| 22 | `Gate_Status` | ゲート充足状態 | `充足` / `否定根拠で未充足` / `未確認` / `N/A` | 条件必須 | `L05` 記録または期間集約時に必須。維持層 2 層以上 `P`（`A-04`）および時間的先行性（`A-08`）の充足状態を独立記録する。`否定根拠で未充足`（`L05-post = X`）と `未確認`（`L05-post = U`）の混同を防ぎ、`L05-pre`（`Raw_L05_A` / `Raw_L05_B`）は `Gate_Status` に関わらず独立記録する。 |
| 23 | `Gate_Reason` | ゲート判定根拠 | 根拠 `Record_ID` 群（例：`OBS-01, OBS-03`）または `N/A` | 条件必須 | `Gate_Status` を判定した根拠となる維持層またはベースライン `Record_ID` を明記する（`未確認` の場合は `Missing_Reason` と連動）。 |
| 24 | `Exposure_Outcome_Blinding` | 曝露・帰結ブラインド状態 | `Blinded` / `Partially_Blinded` / `Unblinded` / `N/A` | **必須** | `L01–L04`（曝露側）と `L05-pre`（帰結側）のコーディング工程が分離・マスクされていたかを記録する。事前テスト（VP2）では `Blinded` を原則とする。 |
| 25 | `Pre_Post_Record_IDs` | 介入前後対応 ID ペア | `Pre:[Record_ID] -> Post:[Record_ID]` / `N/A` | 条件必須 | `Window_ID` 内で介入遷移 `P -> N` が発生した場合、独立記録された介入前 `P` レコードと介入後 `N` レコードの `Record_ID` ペアを集約時に必ず紐づける（BC04 規則）。 |
| 26 | `Competing_Model_ID` | 検証対象競合モデル | `M0` / `M1` / `M2` / `M3` / `Multiple` / `N/A` | 推奨 | `CMA_Falsification_Protocol_v1.1.md` §3 に基づき、当該観察単位・期間が比較検証の対象とするモデル（`M0`: 背景条件、`M1`: 既存概念・単独機序、`M2`: 単純加算、`M3`: CMA 多層相互作用）を指定する。 |
| 27 | `Model_Discriminator` | モデル識別予測 | テキスト記述 / `N/A` | 推奨 | `M0`〜`M3` の間で観察予測がどう分岐するか（例：「`M1` では制度応答が不要だが `M3` では `L04` と `L01–03` の時間的連鎖を予測する」）を事前・検証時に記録する。 |
| 28 | `Falsification_ID` | 対応反証条件 ID | `F1a` / `F1b` / `F2a` / `F2b` / `None` / `N/A` | 推奨 | 当該レコードまたは期間が直接関係する反証条件（`F1a`〜`F2b`）を記載する。 |
| 29 | `Preregistration_Version` | 事前登録版・区分 | `[登録ID/版] (Confirmatory)` / `(Exploratory)` / `N/A` | **必須** | 事前登録（ロック）された分析計画の版と、本記録が確認的（Confirmatory）判断か探索的（Exploratory）判断かを区別する。 |
| 30 | `Protocol_Deviation` | プロトコル逸脱記録 | `None` / `[逸脱内容・理由]` | **必須** | 事前登録手順からの変更・逸脱がある場合、その内容と正当理由（事後恣意変更の防止）を必ず記録する。 |
| 31 | `Safety_Review` | 倫理・安全配慮確認 | `Pass` / `Hold:[理由]` / `Excluded_for_Safety` | **必須** | 自由意思同意、匿名化、報復・二次被害防止、Concept Creep／ラベリング／AI 転用防止（§5）を確認した結果。安全上の懸念がある場合は収集・分析を停止し `Missing_Reason = 安全上収集せず` と連動させる。 |

---

## 2. 標準コーディング記録票（コピー用テンプレート）

1 件の分析単位を記録する際は、以下のフォームを複製して記入する（01〜16 は v1.0 互換、17〜31 は v1.1 補助拡張）。

```markdown
### 観察記録レコード（CMA Observation Coding Sheet v1.1 Draft）

#### 基本 16 フィールド（v1.0 互換）
| フィールド | 記入内容 |
| :--- | :--- |
| **01. Record_ID** | OBS-____-___ （※節・文単位で分割。P -> N 遷移時も P と N を別 Record_ID で記録） |
| **02. Case_ID** | CASE-____ |
| **03. Source_ID** | SRC-____-___ |
| **04. Source_Location** | |
| **05. Observation_Date** | |
| **06. Window_ID** | （※単一エピソード・ウィンドウ：t_start〜t_end、環境転換時は分割） |
| **07. Analysis_Unit** | [ ] 記述 / [ ] 出来事 / [ ] 関係 / [ ] 制度応答 / [ ] 期間 |
| **08. Target_Domain** | [ ] L01 / [ ] L02 / [ ] L03 / [ ] L04 / [ ] L05 / [ ] SM-IND |
| **09. Criterion_ID** | |
| **10. Raw_Observation** | （※解釈を交えず、資料上の事実・原文のみを記載） |
| **11. Coding_Result** | [ ] P（観察あり） / [ ] N（観察なし） / [ ] U（判定不能） / [ ] X（対象外） / [ ] C（証拠不一致） / [ ] P -> N（期間集約時のみ） |
| **12. Env_Response_Link** | None |
| **13. Alternative_Explanation** | （※空欄禁止：他の解釈・背景事情・既往交絡・競合モデル M0–M2 候補を必ず記載） |
| **14. Counter_Evidence** | None observed （※C 発生時は独立確認済みの双方の Source_ID と抜粋を並記） |
| **15. Coder_ID** | CODER-__ |
| **16. Coder_Notes** | （※決定木 Q1〜Q4 の判定根拠、Uncontacted / Access-Blocked / 単発反応等の注記） |

#### 補助 15 フィールド（v1.1 後方拡張）
| フィールド | 記入内容 |
| :--- | :--- |
| **17. Source_Lineage** | [ ] Original / [ ] Repost_or_Quote:____ / [ ] Summary_or_Excerpt:____ |
| **18. Observation_Opportunity** | [ ] 十分 / [ ] 部分的 / [ ] 不明 |
| **19. Missing_Reason** | [ ] N/A / [ ] 未記録 / [ ] 取得不能 / [ ] 提供拒否 / [ ] 安全上収集せず / [ ] その他 |
| **20. Raw_L05_A** | [ ] P / [ ] N / [ ] U / [ ] X / [ ] C / [ ] N/A |
| **21. Raw_L05_B** | [ ] P / [ ] N / [ ] U / [ ] X / [ ] C / [ ] N/A |
| **22. Gate_Status** | [ ] 充足 / [ ] 否定根拠で未充足 / [ ] 未確認 / [ ] N/A |
| **23. Gate_Reason** | N/A |
| **24. Exposure_Outcome_Blinding** | [ ] Blinded / [ ] Partially_Blinded / [ ] Unblinded / [ ] N/A |
| **25. Pre_Post_Record_IDs** | N/A （※集約行での P -> N 遷移時のみ Pre:OBS-__ -> Post:OBS-__ を記入） |
| **26. Competing_Model_ID** | [ ] M0 / [ ] M1 / [ ] M2 / [ ] M3 / [ ] Multiple / [ ] N/A |
| **27. Model_Discriminator** | N/A |
| **28. Falsification_ID** | [ ] F1a / [ ] F1b / [ ] F2a / [ ] F2b / [ ] None / [ ] N/A |
| **29. Preregistration_Version** | v1.1-PreReg-____ (Confirmatory / Exploratory) |
| **30. Protocol_Deviation** | None |
| **31. Safety_Review** | [ ] Pass / [ ] Hold:____ / [ ] Excluded_for_Safety |
```

---

## 3. 表形式一括記録シート（CSV / スプレッドシート連携用）

複数レコードを一覧管理・集計する場合は、先頭 16 列を v1.0 と完全一致させたうえで、17〜31 列を後方連結した以下の列順（全 31 列）を使用する。

```csv
Record_ID,Case_ID,Source_ID,Source_Location,Observation_Date,Window_ID,Analysis_Unit,Target_Domain,Criterion_ID,Raw_Observation,Coding_Result,Env_Response_Link,Alternative_Explanation,Counter_Evidence,Coder_ID,Coder_Notes,Source_Lineage,Observation_Opportunity,Missing_Reason,Raw_L05_A,Raw_L05_B,Gate_Status,Gate_Reason,Exposure_Outcome_Blinding,Pre_Post_Record_IDs,Competing_Model_ID,Model_Discriminator,Falsification_ID,Preregistration_Version,Protocol_Deviation,Safety_Review
```

---

## 4. 仮想サンプル入力例と記入注意点（Virtual Demo Examples）

以下は**コーディング手順を確認するための仮想例（Virtual Demo）**であり、実在の事例や Level A の当事者経験ではない。

### 例 1：維持層（`L01-B`）の観察あり（`P`）の記録例（31 フィールド対応）

| フィールド | 記入例 |
| :--- | :--- |
| **01. Record_ID** | `OBS-DEMO-001` |
| **02. Case_ID** | `CASE-DEMO-01` |
| **03. Source_ID** | `SRC-MSG-004` |
| **04. Source_Location** | `2026-01-15 10:22 送信ログ` |
| **05. Observation_Date** | `2026-01-15` |
| **06. Window_ID** | `W01` |
| **07. Analysis_Unit** | `出来事` |
| **08. Target_Domain** | `L01` |
| **09. Criterion_ID** | `L01-B` |
| **10. Raw_Observation** | 関係者から当事者宛てのメッセージに「外部の相談窓口や知人には一切連絡しないように」との記載がある。 |
| **11. Coding_Result** | `P` |
| **12. Env_Response_Link** | `None` |
| **13. Alternative_Explanation** | 一時的な個人情報保護や手続き上の連絡一本化を意図した指示（M0/M1 の一部としての正当手続または個別対立）である可能性。 |
| **14. Counter_Evidence** | 同週（`W01`）内に別の親族との電話連絡が制限なく行われていた通話履歴が存在する。 |
| **15. Coder_ID** | `CODER-A` |
| **16. Coder_Notes** | Q1(矛盾なし)→Q2(主体・文脈明確、行動・環境条件あり)→Q3(正当な安全管理等の除外条件に非該当)→Q4(`L01-B`包含条件に合致)のため `P`。単独事象であり持続的孤立の確定は行わない。 |
| **17. Source_Lineage** | `Original` |
| **18. Observation_Opportunity** | `十分` |
| **19. Missing_Reason** | `N/A` |
| **20. Raw_L05_A** | `N/A` |
| **21. Raw_L05_B** | `N/A` |
| **22. Gate_Status** | `N/A` |
| **23. Gate_Reason** | `N/A` |
| **24. Exposure_Outcome_Blinding** | `Blinded`（帰結側 L05-pre と担当分離） |
| **25. Pre_Post_Record_IDs** | `N/A` |
| **26. Competing_Model_ID** | `Multiple`（`M1` vs `M3`） |
| **27. Model_Discriminator** | 単独指示（M1/M0）に留まるか、他層（L02/L04）と連動して構造維持（M3）に至るかを期間集約で検証。 |
| **28. Falsification_ID** | `F1b` |
| **29. Preregistration_Version** | `v1.1-PreReg-Demo (Confirmatory)` |
| **30. Protocol_Deviation** | `None` |
| **31. Safety_Review** | `Pass` |

### 例 2：帰結層（`L05-B`）と記録欠損の切り分け（`U`：判定不能・欠測非閉鎖性原則）

| フィールド | 記入例 |
| :--- | :--- |
| **01. Record_ID** | `OBS-DEMO-002` |
| **02. Case_ID** | `CASE-DEMO-01` |
| **03. Source_ID** | `SRC-LOG-012` |
| **04. Source_Location** | `ファイル 012 / 3月分フォルダ` |
| **05. Observation_Date** | `2026-03-01〜2026-03-31` |
| **06. Window_ID** | `W03` |
| **07. Analysis_Unit** | `期間` |
| **08. Target_Domain** | `L05` |
| **09. Criterion_ID** | `L05-B` |
| **10. Raw_Observation** | 2026年3月分のデジタル日誌ファイルが保存されておらず、当該期間の本人記述が存在しない。 |
| **11. Coding_Result** | `U` |
| **12. Env_Response_Link** | `None` |
| **13. Alternative_Explanation** | 端末故障、記録習慣の中断、または繁忙による未記入など、資料媒体側の欠損（M0）。 |
| **14. Counter_Evidence** | 4月1日付のメモには「3月中は端末が壊れて書けなかった」との記載がある。 |
| **15. Coder_ID** | `CODER-B` |
| **16. Coder_Notes** | Q2（資料欠損と記憶不連続性の区別不能／むしろ媒体欠損の示唆あり）に該当するため `U`。記録の不在を `Raw_L05_B = P` や `L01 = P`（閉鎖性）と判定してはならない。 |
| **17. Source_Lineage** | `Original` |
| **18. Observation_Opportunity** | `不明` |
| **19. Missing_Reason** | `未記録`（媒体故障による記録不在） |
| **20. Raw_L05_A** | `U` |
| **21. Raw_L05_B** | `U` |
| **22. Gate_Status** | `未確認` |
| **23. Gate_Reason** | `N/A`（W03 の他資料も不足） |
| **24. Exposure_Outcome_Blinding** | `Blinded`（CODER-A の維持層判定を非参照） |
| **25. Pre_Post_Record_IDs** | `N/A` |
| **26. Competing_Model_ID** | `M0` |
| **27. Model_Discriminator** | 記録不在を現象ありと誤認しない（欠測非閉鎖性）。 |
| **28. Falsification_ID** | `None` |
| **29. Preregistration_Version** | `v1.1-PreReg-Demo (Confirmatory)` |
| **30. Protocol_Deviation** | `None` |
| **31. Safety_Review** | `Pass` |

### 例 3：逆向き仮説（H2）検証のための分離記録例（`L05-pre` ブラインド記録と `Env-response` 分離）

* **レコード A（当事者記述の独立観察：`OBS-DEMO-003`／第 1 段階 `L05-pre`）**
  * `Target_Domain`: `L05` / `Criterion_ID`: `L05-B` / `Coding_Result`: `P`
  * `Raw_L05_A`: `N/A` / `Raw_L05_B`: `P` / `Exposure_Outcome_Blinding`: `Blinded`
  * `Gate_Status`: `充足` / `Gate_Reason`: `OBS-DEMO-001, OBS-DEMO-010`（全層一次判定後に集約者が記入）
  * `Raw_Observation`: 当事者本人の相談メモに「面談時のやり取りの順序がうまく思い出せず、途中で時間が飛んだ感覚がある」と記述されている。
  * `Env_Response_Link`: `OBS-DEMO-004`
  * `Coder_Notes`: 第 1 段階として `L05-pre`（`Raw_L05_B = P`）のみをブラインドで記録。因果帰属は行わない。

* **レコード B（環境側の応答過程：`OBS-DEMO-004`／第 4 段階 `Env-response`）**
  * `Target_Domain`: `L03` / `Criterion_ID`: `L03-C`（`L03a`） / `Coding_Result`: `P`
  * `Source_Lineage`: `Original` / `Observation_Opportunity`: `十分` / `Safety_Review`: `Pass`
  * `Raw_Observation`: 上記相談メモの共有後、相手側担当者の記録に「本人は記憶が曖昧で話が一貫していないため、過去の不満の申し立て自体が本人の思い込みである」と記載されている。
  * `Env_Response_Link`: `OBS-DEMO-003`
  * `Coder_Notes`: 当事者の状態そのものではなく、記憶の不連続性に対する環境側の否定・再定義の応答（`L03a`）を独立レコードとして記録（H2b 検討用）。

### 例 4（v1.1 新規・BC04 再監査反映）：介入遷移（`P → N`）の `Record_ID` 分離記録と集約紐づけ例

> **記入上の重要注意点（BC04 訂正ルール）**：単一 `Window_ID` 内で介入等により状態が `P` から `N` へ遷移した場合でも、**「介入前の制限（`P`）」と「介入後の解除（`N`）」を単一の `Record_ID` にまとめてはならない**。必ず以下のように別々の `Record_ID` で記録し、期間集約時に `Pre_Post_Record_IDs` でペア紐づけする。

* **レコード A（介入前の制限状態：`OBS-DEMO-005`）**
  * `Window_ID`: `W02` / `Observation_Date`: `2026-02-03` / `Target_Domain`: `L01` / `Criterion_ID`: `L01-B` / `Coding_Result`: `P`
  * `Raw_Observation`: 2026年2月3日、関係者により当事者の外部相談窓口への連絡手段（携帯電話）が取り上げられた旨の記録がある。
  * `Source_Lineage`: `Original` / `Observation_Opportunity`: `十分` / `Pre_Post_Record_IDs`: `N/A`（個別レコード段階）
  * `Coder_Notes`: 介入前の制限事実（`P`）のみを 1-to-1 Evidence Mapping で独立記録。

* **レコード B（介入後の解除・遮断状態：`OBS-DEMO-006`）**
  * `Window_ID`: `W02` / `Observation_Date`: `2026-02-18` / `Target_Domain`: `L04` / `Criterion_ID`: `L04-B` / `Coding_Result`: `N`
  * `Raw_Observation`: 2026年2月18日、外部支援機関の立ち会い介入により連絡手段が返還され、以後の外部連絡制限が解除された旨の支援記録がある。
  * `Source_Lineage`: `Original` / `Observation_Opportunity`: `十分` / `Pre_Post_Record_IDs`: `N/A`（個別レコード段階）
  * `Coder_Notes`: 介入による有効な保護・遮断（`N`）を別 `Record_ID` として独立記録。

* **期間集約行（`Window_ID = W02` の集約記録：`OBS-DEMO-W02-AGG`）**
  * `Analysis_Unit`: `期間` / `Target_Domain`: `L01` / `Coding_Result`: `P -> N`
  * **`Pre_Post_Record_IDs`**: `Pre:OBS-DEMO-005 -> Post:OBS-DEMO-006`
  * `Falsification_ID`: `None`（`A-07` 反証・介入成立ケースとして固定化ケースと非合算で独立集計）

---

## 5. 倫理・自己再帰性チェックリスト（v1.1 新設）

各事例・観察期間のコーディング完了時および公開前（`Safety_Review` 確定時）に、分析者・監督者は以下の全項目を確認する（`CMA_Operational_Definitions_v1.1.md` §5 連動）。

* [ ] **Concept Creep および異論の排除への転用防止**：日常的な対人摩擦、意見の不一致、一過性の葛藤に対して CMA の層名称を拡大適用（Concept Creep）していないか。また、CMA の概念枠組み（例：「ガスライティング／`L03`」「情報遮断／`L01`」）を、正当な異論や批判の排除・封じ込めのために転用していないか。
* [ ] **ラベリング防止（行為・構造と人格の分離）**：特定の個人に対して「加害者」「被害者」「正常化している人物」等の固定的・病理的ラベルを貼付せず、観察された行動・環境条件・制度過程のみを `Raw_Observation` および `Target_Domain` に記録しているか。
* [ ] **AI による決めつけへの転用防止**：本記録票の判定コードや記録データを、AI や自動化システムによる個人の人格判定、真偽判定、リスクスコア算出、または機械的ラベリングへ転用していないか。
* [ ] **5 視点分析時の権力・資源の非対称性確認**：被害者・加害者・周囲の人・環境・社会の 5 視点を参照・照合する際、当事者間の権力関係・資源支配・離脱可能性の非対称性を前提に保持し、非対称な状況を機械的に「対等な両論併記」として中立化していないか。
* [ ] **Explaining is not excusing の徹底**：加害者・周囲の人・制度・社会の構造的背景を記述する際、その記述を「行為の正当化・許容・責任の減免」として扱っていないか。
* [ ] **自由意思同意・安全配慮・二次被害防止（`Safety_Review` 連動）**：当事者の自由意思による同意と撤回権が確認され、匿名化が徹底されているか。収集・照合行為が報復や再トラウマ化等の安全リスクを伴う場合は直ちに停止し、`Missing_Reason = 安全上収集せず` および `Safety_Review = Excluded_for_Safety` として記録したか。

---

## 6. 更新履歴・作成者署名

* **v0.1（2026-12-10）**：初版作成。16 フィールドのデータ辞書、コピー用単票テンプレート、CSV ヘッダー仕様、および仮想サンプル入力例（`OBS-DEMO-001`〜`004`）を整備。
* **v1.0（2026-12-10）**：第 2 週内部監査（`CMA_Week02_Internal_Audit_v1.0.md`）に基づき改修ルール `A-02`（単一エピソード・ウィンドウ `Window_ID` 粒度定義）、`A-04`（維持層不在時の `L05 = X` 記録規則）、`A-05`（`Record_ID` の最小意味単位分割・`1-to-1 Evidence Mapping`）、`A-07`（状態遷移コード `P -> N` の記録・集計分離）、`A-10`（`Counter_Evidence` 欄への矛盾資料並記ルール）を反映し確定版化。
* **v1.1 Draft（2026-12-12）**：`CMA Research Validation Protocol v1.0`（DOI: `10.5281/zenodo.25122758`）の次期改訂ドラフトとして新規作成。v1.0 の 16 フィールド完全互換を維持したうえで後方拡張 15 補助フィールド（17〜31：`Source_Lineage`〜`Safety_Review`）を追加し、BC04 再監査に基づく `P -> N` 遷移時の別 `Record_ID` 記録・`Pre_Post_Record_IDs` 集約ルール（例 4）を反映。さらに §5 倫理・自己再帰性チェックリスト（Concept Creep／異論の排除への転用防止・ラベリング防止・AI による決めつけ防止・5 視点非対称性確認・`Safety_Review` 連動）を新設。

---

中村達希｜当事者研究者 Complex Multilayered Abuse (CMA) © 2026 Tatsuki Nakamura
