# CMA 観察記録票

## CMA Observation Coding Sheet (Data Dictionary, Recording Form & Demo Examples)

| 項目 | 内容 |
| :--- | :--- |
| **日本語名** | CMA 観察記録票 |
| **英語名** | CMA Observation Coding Sheet |
| **バージョン** | v1.0（内部監査反映・確定版） |
| **作成基準日** | 2026-12-10 |
| **保存先基準** | Google Drive `CMA > 02_RESEARCH` / GitHub `cma-theory-core/docs/validation/` |
| **文書種別** | Research Validation Protocol — Observation Coding Sheet（一次資料に未定義の研究設計案） |
| **準拠正本** | Complex Multilayered Abuse (CMA) Theory Definition Version 2.1.1 |
| **正本 DOI / URL** | `10.5281/zenodo.24737914` / https://doi.org/10.5281/zenodo.24737914 |
| **著者** | Tatsuki Nakamura（中村達希） |
| **ORCID** | 0009-0004-9696-7896 |
| **文書状態** | Final v1.0（内部監査反映・確定版／実データ未適用） |
| **実証状態** | Empirical validation not established（Level C 未確立） |
| **正本への影響** | なし（正本の改訂・層追加を伴わない） |

> **位置づけ・利用制限に関する重要注記**：本記録票は、準拠正本（Theory Definition v2.1.1）、`CMA_Operational_Definitions_v1.0.md`、および `CMA_Coding_Manual_v1.0.md` に基づいて質的資料・制度応答ログを記録するための「研究用確定テンプレート（一次資料に未定義の研究設計案）」である。**個人の臨床診断、心理評価、または虐待重症度の判定・スコア化には使用しない。**

---

## 0. 記録票設計の 4 原則

1. **Experience $\neq$ Data $\neq$ Concept（Research Architecture V2.1 §5）**
   資料上の観察事実（`Raw_Observation`）と、分析者の解釈・根拠（`Coder_Notes`）、代替説明（`Alternative_Explanation`）を物理的に別のフィールドへ分離する。
2. **匿名化と出典追跡性の両立**
   個人情報・固有名詞を直接記録欄に残さず、匿名化 ID（`Case_ID`, `Source_ID`, `Coder_ID`）と位置情報（`Source_Location`）によって元資料へ追跡可能な状態を保つ。
3. **反証可能性の組み込み（反対証拠・代替説明の必須化）**
   `Coding_Result` が `P`（観察あり）であっても、必ず `Alternative_Explanation`（代替説明）と `Counter_Evidence`（反対証拠）を記入する空欄を設けない（該当なしの場合も `None observed` と明記する）。`C`（証拠不一致）発生時は `Counter_Evidence` に矛盾する双方の `Source_ID` と抜粋を並記する。
4. **循環論法・当事者帰責・二重計上の防止**
   環境構造の維持そのものの観察（`Structural_Maintenance_Proxy`）と、L05 記述に対する環境側の応答（`Env_Response_Link`）を独立フィールドで管理し、最小意味単位での `1-to-1 Evidence Mapping`（`A-05`）を徹底して単なる「5層の合計点」による判定を行わない。

---

## 1. データ辞書（フィールド仕様一覧）

1 レコードにつき 1 つの「最小意味単位（節／文）または出来事単位 × 単一の `Target_Domain`（1-to-1 Evidence Mapping）」を記録する。全 16 フィールドで構成される。

| No. | フィールド名 | 日本語名 | 入力形式・許容値 | 必須区分 | 記入ルール・目的 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | `Record_ID` | 記録 ID | `OBS-[事例略号]-[連番]` | **必須** | 記録単位を一意に識別する ID（例：`OBS-DR04-01`, `OBS-DR04-02`）。発話段落を丸ごと複数層に引用せず、**節（Clause）または文（Sentence）単位**で分割採番し、**1 `Record_ID` ＝原則 1 `Target_Domain`（1-to-1 Evidence Mapping／`A-05`）** とする。 |
| 02 | `Case_ID` | 事例 ID | `CASE-[匿名番号]` | **必須** | 個人名を伏せた事例識別子。 |
| 03 | `Source_ID` | 元資料 ID | `SRC-[資料種別]-[番号]` | **必須** | 日誌・メール・相談ログ等の出典識別子。 |
| 04 | `Source_Location` | 出典該当箇所 | ページ、行、日時、タイムスタンプ等 | **必須** | 第三者が元資料の該当部分を再確認できる位置情報。 |
| 05 | `Observation_Date` | 観察日時・期間 | `YYYY-MM-DD` / 期間 / `U` | **必須** | 出来事の発生日または対象期間。不明時は `U` とする。 |
| 06 | `Window_ID` | 観察期間区分 | `T0` / `W01` / `W02` 等 | 推奨 | **単一エピソード・ウィンドウ（Episode Window／`A-02`）**：同一の関係性・環境文脈における連続した観察期間（開始時点 `t_start` 〜 終了・現在時点 `t_end`）を 1 単位とする。環境や関係性が大きく転換した場合（例：別職場への異動完了、緊急保護による分離完了）は `Window_ID` を区切り、次フェーズは別レコード群として記録する。 |
| 07 | `Analysis_Unit` | 分析単位 | `記述` / `出来事` / `関係` / `制度応答` / `期間` | **必須** | `CMA_Coding_Manual_v1.0.md` §1 に基づく単位区分。 |
| 08 | `Target_Domain` | 対象領域・層 | `L01` / `L02` / `L03` / `L04` / `L05` / `SM-IND` | **必須** | 5 層（`L01`〜`L05`）または独立構造維持指標（`SM-IND`）。1 `Record_ID` につき原則 1 領域。 |
| 09 | `Criterion_ID` | 観察基準 ID | `L01-A`〜`L05-C` / `L03a`, `L03b` / `SM-01`〜`03` / `N/A` | **必須** | `CMA_Operational_Definitions_v1.0.md` の該当基準 ID。 |
| 10 | `Raw_Observation` | 観察された事実 | 客観的記述・原文抜粋（解釈禁止） | **必須** | 「誰が・何を・どうしたか／どう記述されているか」の事実のみ。 |
| 11 | `Coding_Result` | 判定コード | `P` / `N` / `U` / `X` / `C` / `P -> N` | **必須** | 優先順位決定木（`C ＞ U ＞ X ＞ P / N`）に従った判定結果。<br>・**`P -> N`（`A-07`）**：単一 `Window_ID` 内で構造要素が成立した後に介入等で遮断された状態遷移コード（集計時は「反証・介入成立ケース」として独立カウントし、固定化ケースと非合算）。<br>・**維持層不在時の `L05 = X`（`A-04`）**：`L01`〜`L04` のうち 2 層以上が `P` でない場合、CMA 帰結層としての `L05` は `X`（対象外：維持層不在）とし、`Coder_Notes` に単発反応である旨を付記する。 |
| 12 | `Env_Response_Link` | 環境応答・関連参照 | 関連する `Record_ID` または `None` | 条件必須 | L05 記述に対する周囲・制度の反応（H2 検証用）がある場合、相手側レコード ID を記載。 |
| 13 | `Alternative_Explanation` | 代替説明候補 | テキスト記述（空欄禁止） | **必須** | CMA 以外の説明（一時的対立、手続上の正当理由、時間的先行性を欠く既往疾患等）を必ず検討して記載。 |
| 14 | `Counter_Evidence` | 反対証拠 | テキスト記述（ない場合は `None observed`） | **必須** | 同一期間内に観察された反対方向の事実・資料の有無。**`Coding_Result = C`（`A-10`）の場合は、推測で上書きせず、矛盾する双方の `Source_ID` と該当抜粋を必ず並記する。** |
| 15 | `Coder_ID` | 分析者 ID | `CODER-A` / `CODER-B` 等 | **必須** | 独立コーディングを行った分析者の識別子。 |
| 16 | `Coder_Notes` | 判定根拠・留保 | テキスト記述 | **必須** | 決定木（Q1〜Q4）の適用理由、除外（`維持層不在` / `既往交絡`）・判定不能（`Uncontacted` / `Access-Blocked`）・調停・再判定メモ。 |

* **注記（`Target_Domain = SM-IND` について）**：循環論法を防ぐため、各層（`L01`〜`L05`）とは別に「離脱選択肢の実質的変化（`SM-01`）」「外部介入の到達度（`SM-02`）」「是正フィードバックの遮断（`SM-03`）」を記録する際は `SM-IND` を使用する。

---

## 2. 標準コーディング記録票（コピー用テンプレート）

1 件の分析単位を記録する際は、以下のフォームを複製して記入する。

```markdown
### 観察記録レコード（CMA Observation Coding Sheet v1.0）

| フィールド | 記入内容 |
| :--- | :--- |
| **01. Record_ID** | OBS-____-___ （※節・文単位で分割、1-to-1 Evidence Mapping） |
| **02. Case_ID** | CASE-____ |
| **03. Source_ID** | SRC-____-___ |
| **04. Source_Location** | |
| **05. Observation_Date** | |
| **06. Window_ID** | （※単一エピソード・ウィンドウ：t_start〜t_end、環境転換時は分割） |
| **07. Analysis_Unit** | [ ] 記述 / [ ] 出来事 / [ ] 関係 / [ ] 制度応答 / [ ] 期間 |
| **08. Target_Domain** | [ ] L01 / [ ] L02 / [ ] L03 / [ ] L04 / [ ] L05 / [ ] SM-IND |
| **09. Criterion_ID** | |
| **10. Raw_Observation** | （※解釈を交えず、資料上の事実・原文のみを記載） |
| **11. Coding_Result** | [ ] P（観察あり） / [ ] N（観察なし） / [ ] U（判定不能） / [ ] X（対象外） / [ ] C（証拠不一致） / [ ] P -> N（状態遷移：介入遮断） |
| **12. Env_Response_Link** | None |
| **13. Alternative_Explanation** | （※空欄禁止：他の解釈や背景事情・既往交絡を必ず記載） |
| **14. Counter_Evidence** | None observed （※C 発生時は矛盾する双方の Source_ID と抜粋を並記） |
| **15. Coder_ID** | CODER-__ |
| **16. Coder_Notes** | （※決定木 Q1〜Q4 の判定根拠、Uncontacted / Access-Blocked / 単発反応等の注記） |
```

---

## 3. 表形式一括記録シート（CSV / スプレッドシート連携用）

複数レコードを一覧管理・集計する場合は、以下の列順（全 16 列）を使用する。

```csv
Record_ID,Case_ID,Source_ID,Source_Location,Observation_Date,Window_ID,Analysis_Unit,Target_Domain,Criterion_ID,Raw_Observation,Coding_Result,Env_Response_Link,Alternative_Explanation,Counter_Evidence,Coder_ID,Coder_Notes
```

---

## 4. 仮想サンプル入力例（Virtual Demo Examples）

以下は**コーディング手順を確認するための仮想例（Virtual Demo）**であり、実在の事例や Level A の当事者経験ではない。

### 例 1：維持層（L01-B）の観察あり（`P`）の記録例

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
| **13. Alternative_Explanation** | 一時的な個人情報保護や手続き上の連絡一本化を意図した指示である可能性。 |
| **14. Counter_Evidence** | 同週（`W01`）内に別の親族との電話連絡が制限なく行われていた通話履歴が存在する。 |
| **15. Coder_ID** | `CODER-A` |
| **16. Coder_Notes** | Q1(矛盾なし)→Q2(主体・文脈明確、行動・環境条件あり)→Q3(正当な安全管理等の除外条件に非該当)→Q4(`L01-B`包含条件に合致)のため `P`。単独事象であり持続的孤立の確定は行わない。 |

### 例 2：帰結層（L05-B）と記録欠損の切り分け（`U`：判定不能）の記録例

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
| **13. Alternative_Explanation** | 端末故障、記録習慣の中断、または繁忙による未記入など、資料媒体側の欠損。 |
| **14. Counter_Evidence** | 4月1日付のメモには「3月中は端末が壊れて書けなかった」との記載がある。 |
| **15. Coder_ID** | `CODER-A` |
| **16. Coder_Notes** | Q2（資料欠損と記憶不連続性の区別不能／むしろ媒体欠損の示唆あり）に該当するため `U`。記録の不在を `L05-B`（`P`）と判定してはならない。 |

### 例 3：逆向き仮説（H2）検証のための分離記録例（当事者記述 `L05-B` と環境応答 `L03-C`）

* **レコード A（当事者記述の観察：`OBS-DEMO-003`）**
  * `Target_Domain`: `L05` / `Criterion_ID`: `L05-B` / `Coding_Result`: `P`
  * `Raw_Observation`: 当事者本人の相談メモに「面談時のやり取りの順序がうまく思い出せず、途中で時間が飛んだ感覚がある」と記述されている。
  * `Env_Response_Link`: `OBS-DEMO-004`
  * `Coder_Notes`: 第 1 段階として `L05-B` の本人記述（`P`）のみを記録（同一 `Window_ID` で維持層 2 層以上 `P`・時間的先行性確認済みの前提）。因果帰属は行わない。

* **レコード B（環境側の応答過程：`OBS-DEMO-004`）**
  * `Target_Domain`: `L03` / `Criterion_ID`: `L03-C` / `Coding_Result`: `P`
  * `Raw_Observation`: 上記相談メモの共有後、相手側担当者の記録に「本人は記憶が曖昧で話が一貫していないため、過去の不満の申し立て自体が本人の思い込みである」と記載されている。
  * `Env_Response_Link`: `OBS-DEMO-003`
  * `Coder_Notes`: 当事者の状態そのものではなく、記憶の不連続性に対する環境側の否定・再定義の応答（`L03a`）を独立レコードとして記録（H2b 検討用）。

---

## 5. 更新履歴・作成者署名

* **v0.1（2026-12-10）**：初版作成。16 フィールドのデータ辞書、コピー用単票テンプレート、CSV ヘッダー仕様、および仮想サンプル入力例（`OBS-DEMO-001`〜`004`）を整備。
* **v1.0（2026-12-10）**：第 2 週内部監査（`CMA_Week02_Internal_Audit_v1.0.md`）に基づき改修ルール `A-02`（単一エピソード・ウィンドウ `Window_ID` 粒度定義）、`A-04`（維持層不在時の `L05 = X` 記録規則）、`A-05`（`Record_ID` の最小意味単位分割・`1-to-1 Evidence Mapping`）、`A-07`（状態遷移コード `P -> N` の記録・集計分離）、`A-10`（`Counter_Evidence` 欄への矛盾資料並記ルール）を反映し確定版化。

---

中村達希｜当事者研究者 Complex Multilayered Abuse (CMA) © 2026 Tatsuki Nakamura
