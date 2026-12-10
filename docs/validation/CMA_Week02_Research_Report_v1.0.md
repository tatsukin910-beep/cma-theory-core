# CMA 第2週 研究設計報告書

## CMA Week 2 Research Report — Operational Definitions & Falsification Protocol

| 項目 | 内容 |
| :--- | :--- |
| **日本語名** | CMA 第2週 研究設計報告書 |
| **英語名** | CMA Week 2 Research Report — Operational Definitions & Falsification Protocol |
| **バージョン** | v1.0（内部監査反映・確定版） |
| **作成基準日** | 2026-12-10 |
| **保存先基準** | Google Drive `CMA > 02_RESEARCH` / GitHub `cma-theory-core/docs/validation/` |
| **文書種別** | Audit & Research Design Note（第2週研究設計統合報告書・一次資料に未定義） |
| **準拠正本** | Complex Multilayered Abuse (CMA) Theory Definition Version 2.1.1 |
| **正本 DOI / URL** | `10.5281/zenodo.24737914` / https://doi.org/10.5281/zenodo.24737914 |
| **著者** | Tatsuki Nakamura（中村達希） |
| **ORCID** | 0009-0004-9696-7896 |
| **文書状態** | Final v1.0（内部監査反映・確定版／実データ未適用） |
| **実証状態** | Empirical validation not established（Level C 未確立） |
| **正本への影響** | なし（正本の改訂・層追加を伴わない） |

> **位置づけに関する重要注記**：本報告書は、第1週の理論整合性監査（`CMA_Week01_Theoretical_Consistency_Audit_v1.0.md`）を引き継ぎ、固定された理論正本（Theory Definition v2.1.1）を第三者が独立して観察・検証・反証できるように整備した第2週プロトコル群（`v0.1` 作成 → 仮想事例ドライラン → 内部監査 `A-01`〜`A-10` → `v1.0` 統合確定）の総括報告である。ここでの「v1.0」は検証プロトコル設計の確定版を意味し、CMA の科学的・臨床的妥当性の実証や一般化（Level C）の確立を意味しない。

---

## 0. エグゼクティブサマリと一次根拠の固定

### 0.1 第2週（Day 1〜Day 7）の目的と達成総括

第1週では、Complex Multilayered Abuse（CMA / 複合的多層的虐待）の現行3点セットの本文照合を行い、研究水準（Level A / B / C）、5層の機能区分（維持層 L01–04 と帰結層 L05）、双方向の Level B 仮説境界、および非診断・非同一視原則を確定した。

第2週（Day 1〜Day 7）では、正本 v2.1.1 の概念定義を一切変更することなく、提唱者本人以外の第三者分析者でも同じ資料を用いて「支持・不支持・反証・判定不能」を再現可能に判定できる研究手続きを整備し、以下のとおり `v1.0` 確定版へ統合した。

* **Day 1〜Day 4（`v0.1` 初期プロトコル群の構築）**：操作的定義書、コーディング規則書、観察記録票、反証プロトコル、および研究設計報告書（`v0.1`）を作成。
* **Day 5（仮想事例ドライラン：`CASE-DR01`〜`CASE-DR08`）**：模擬事例による試験コーディングを実施し、境界事例・循環論法・交絡・集約粒度に関する 10 件の曖昧さ（`A-01`〜`A-10`）を抽出。
* **Day 6（内部監査の確定：`CMA_Week02_Internal_Audit_v1.0.md`）**：抽出された 10 件を「定義の厳格化」「コーディング規則の統一」「データ構造と独立性の担保」の 3 領域に整理し、すべての改修仕様を確定。
* **Day 7（`v1.0` 統合・確定）**：`A-01`〜`A-10` を全プロトコルへ反映した `v1.0` 確定版を作成し、Zenodo 別レコード公開パッケージ（案A）の構成を確定（`v0.1` 群は履歴保全のため変更せず保持）。

### 0.2 現行 3 点セット（一次根拠）と公式書誌

本報告書の理論的基準は、以下の現行3点セットのみに限定している。外部文献や臨床診断基準（DSM / ICD 等）による補完は行っていない。

| 資料 | バージョン | 確定 DOI / URL | 本報告における役割 |
| :--- | :--- | :--- | :--- |
| **Complex Multilayered Abuse (CMA) Theory Definition（正本）** | v2.1.1 | `10.5281/zenodo.24737914`<br>https://doi.org/10.5281/zenodo.24737914 | 定義・用語・仮説境界の最優先資料 |
| **CMA 5 Core Layers: Official Terminology and Interpretive Notes** | v1.0.1 | `10.5281/zenodo.22205874`<br>https://doi.org/10.5281/zenodo.22205874 | 用語・解釈の補助資料 |
| **CMA Research Architecture** | V2.1 | `10.5281/zenodo.22052937`<br>https://doi.org/10.5281/zenodo.22052937 | 研究方法論の参照資料 |

* **準拠正本引用（APA 7th）**: Nakamura, T. (2026). *Complex Multilayered Abuse (CMA) Theory Definition* (Version 2.1.1). Zenodo. https://doi.org/10.5281/zenodo.24737914

---

## 1. 第2週プロトコル群の構成と設計体系（`v1.0` 確定版）

第2週の確定成果物は、役割と粒度を明確に分けた以下の設計・監査文書群によって構成される。

| No. | ファイル名 | 日本語名称 | 主な確定内容（すべて一次資料に未定義の研究設計案） |
| :--- | :--- | :--- | :--- |
| 01 | `CMA_Operational_Definitions_v1.0.md` | CMA 操作的定義書 | 5層（`L01–L05`）の観察基準、`L03a`/`L03b` 二段階分解、`L01` 行動・環境条件必須、`L04` 3分岐、`L05` 条件付きゲート・時間的先行性要件、および独立構造維持指標（`SM-01`〜`03`）の確定。 |
| 02 | `CMA_Coding_Manual_v1.0.md` | CMA コーディング規則書 | 節・文単位の `1-to-1 Evidence Mapping`、未記述 `U` と否定根拠 `N` の厳格分離、`Uncontacted`/`Access-Blocked` 注記、既往疾患 `X` 除外、`C` 発生時の矛盾保全・再判定プロトコル、および信頼性監査手順の確定。 |
| 03 | `CMA_Observation_Coding_Sheet_v1.0.md` | CMA 観察記録票 | `Window_ID` 単一エピソード粒度、最小意味単位 `Record_ID`、状態遷移コード `P -> N`、維持層不在時 `L05 = X`、`Counter_Evidence` 並記ルールを組み込んだ 16 フィールド仕様・テンプレート。 |
| 04 | `CMA_Falsification_Protocol_v1.0.md` | CMA 反証プロトコル | 双方向 Level B 仮説（`H1a–H2c`）、反証トリガー（`F1a–F2b`）、`P -> N` 反証・介入成立ケース独立カウント基準、時間的先行性欠如の `X` 交絡除外、事前登録仕様、および隣接 6 概念チェック枠組み。 |
| 05 | `CMA_Week02_Internal_Audit_v1.0.md` | CMA 第2週内部監査報告書 | Day 5 ドライラン抽出課題（`A-01`〜`A-10`）の監査マトリクス、循環論法・反証可能性の合格判定、および `v1.0` 改修仕様の確定記録。 |
| 06 | `CMA_Week02_Research_Report_v1.0.md` | CMA 第2週研究設計報告書 | 本書。第2週（Day 1〜Day 7）の達成総括、`v0.1 → v1.0` 変更履歴マトリクス、Level B 固定・Level C 未確立の境界宣言、Zenodo 公開パッケージ構成。 |

---

## 2. `v0.1 → v1.0` 変更履歴マトリクス（`A-01`〜`A-10` 対応表）

`CMA_Week02_Internal_Audit_v1.0.md` で確定した全 10 件の改修仕様と、各 `v1.0` 文書への反映対応は以下のとおりである。

| ログ ID | 監査領域 | 確定改修ルール（`v0.1 → v1.0` 変更内容） | 反映先 `v1.0` 文書 |
| :--- | :--- | :--- | :--- |
| **`A-01`** | 定義の厳格化 | `L03` を `L03a`（環境側の正当化・日常化圧力の反復［観察言動］）と `L03b`（当事者発話の自己帰属・当然視［任意補助］）へ二段階分解し、`L03a` のみで `L03 = P` 可とした。 | `Operational_Definitions`<br>`Coding_Manual` |
| **`A-02`** | データ構造・粒度 | `Window_ID` に「単一エピソード・ウィンドウ（同一関係性・環境文脈の `t_start`〜`t_end`）」粒度を採用し、大きな転換点で分割する規則を定義した。 | `Observation_Coding_Sheet` |
| **`A-03`** | コーディング規則 | 言及が全くない項目は原則すべて `U`（未記述・判定不能）とし、`N` は当該層が成立していない積極的記述（Negating Evidence）がある場合に限定した。 | `Coding_Manual` |
| **`A-04`** | 定義の厳格化 | 維持層（`L01`〜`L04`）のうち 2 層以上が `P` でない場合、CMA 帰結層としての `L05` は `X`（対象外：維持層不在）とし、`Coder_Notes` に単発反応と付記する条件付きゲートを明文化した。 | `Operational_Definitions`<br>`Observation_Coding_Sheet` |
| **`A-05`** | データ構造・独立性 | 発話段落丸ごとの複数層引用を禁止し、節・文単位（Clause / Sentence Unit）で分割して個別 `Record_ID` を割り当てる `1-to-1 Evidence Mapping` を導入した。 | `Coding_Manual`<br>`Observation_Coding_Sheet` |
| **`A-06`** | コーディング規則 | `L04` の 3 分岐ルール（(1) 接触＋対応不全→`P`、(2) 接触＋有効保護→`N`、(3) 接触履歴なし→`U`＋`Uncontacted`、相手方遮断時は `L01`/`L02` 記録＋`Access-Blocked`）を確定した。 | `Operational_Definitions`<br>`Coding_Manual` |
| **`A-07`** | コーディング・反証 | 単一 `Window_ID` 内で成立後に介入等で遮断された状態遷移コード `P -> N` を正式採用し、集計時は「反証・介入成立ケース」として独立カウント（固定化ケースと非合算）とした。 | `Observation_Coding_Sheet`<br>`Falsification_Protocol` |
| **`A-08`** | 定義・交絡統制 | `L05 = P` に時間的先行性要件（後続新規出現または同期増悪）を必須化し、無関係な独立既往経過は決定木 Q3 で `X`（既往疾患・交絡除外）とし `Alternative_Explanation` に記載する基準を確定した。 | `Operational_Definitions`<br>`Falsification_Protocol`<br>`Coding_Manual` |
| **`A-09`** | 定義の厳格化 | 主観的孤独感・疎外感の感情表現のみでは `L01 = P` とせず `U` とし、連絡・外出・外部接点・相談阻害の行動・環境条件を必須とするルールを確定した。 | `Operational_Definitions`<br>`Coding_Manual` |
| **`A-10`** | コーディング・監査 | `C` 付与項目は推測で上書きせず確定記録し、`Counter_Evidence` に双方の `Source_ID` と抜粋を並記。再分類は追加一次資料取得時のみ `Reanalysis Instructions` 手順で実施する規則を確定した。 | `Coding_Manual`<br>`Observation_Coding_Sheet` |

---

## 3. 方法論的工程（Validation Phases VP1–VP4）の確定

Theory Definition v2.1.1 §5 の `Process Phases 1–4`（構造の重なりを示す非時系列の参照図式）との混同を避けるため、第2週プロトコルでは Research Architecture V2.1 §3–§5 に接続する研究実行工程を **`Validation Phase（VP1〜VP4）`** として区別する。

```text
[VP1 資料化・単位分割]（Experience ≠ Data の分離・匿名化・最小意味単位 Pre-Unitization・1-to-1 Evidence Mapping）
        ↓
[VP2 独立コーディング]（優先順位決定木 C > U > X > P/N・盲検ダブルコーディング・信頼性監査）
        ↓
[VP3 パターン抽出・比較]（Episode Window 集約・P -> N 遷移分離・H1/H2 時間順序比較・代替説明点検）
        ↓
[VP4 反証テスト・外部検討]（F1a–F2b 適用・4値判定確定・第三者レビュー・プロトコル改訂）
```

---

## 4. 第2週の進捗状況と境界宣言（Level B 固定・Level C 未確立）

### 4.1 第2週（Day 1〜Day 7）ドキュメント整備・検証状況

* [x] **Day 1**：操作的定義書の初期設計完了（`CMA_Operational_Definitions_v0.1.md`）
* [x] **Day 2–3**：コーディング規則・決定木・記録票の初期設計完了（`CMA_Coding_Manual_v0.1.md` / `CMA_Observation_Coding_Sheet_v0.1.md`）
* [x] **Day 4**：双方向仮説の反証プロトコルおよび研究設計報告書の初期設計完了（`CMA_Falsification_Protocol_v0.1.md` / `CMA_Week02_Research_Report_v0.1.md`）
* [x] **Day 5**：仮想事例（`CASE-DR01`〜`CASE-DR08`）による試験コーディング（Dry Run）の実施と曖昧さログ（`A-01`〜`A-10`）抽出
* [x] **Day 6**：第2週内部監査の実施と改修仕様確定（`CMA_Week02_Internal_Audit_v1.0.md`）
* [x] **Day 7**：改修仕様 `A-01`〜`A-10` を反映した `v1.0` プロトコル群の統合・確定および Zenodo 公開パッケージ（案A）構成の確定

### 4.2 Level B 固定・Level C 未確立の境界宣言

1. **Level B 固定（概念構造・操作化プロトコル水準）**：第2週で確定した全 `v1.0` 文書は、理論正本（`Theory Definition v2.1.1`）の Level B 概念モデルを第三者が検証・反証可能な形式へ操作化した研究設計仕様であり、**正本 v2.1.1 への変更・遡及は一切発生しない**。
2. **Level C 未確立（実データ未適用）**：本プロトコル群 `v1.0` の確定は検証可能性を担保する手続きの完成を意味するが、**実データおよび独立した第三者コーダーによる実証（$\alpha \ge 0.70$ を含む一般化エビデンス：Level C）は未確立**である。
3. **非診断・非スコア化原則の維持**：本プロトコルのコード（`P/N/U/X/C` および `P -> N`）や指標は質的・構造的観察のための研究ツールであり、個人の診断、臨床評価、または虐待重症度のスコア化には一切使用できない。

---

## 5. 保管構成および Zenodo 別レコード公開パッケージ（案A）

### 5.1 リポジトリ・Google Drive 保管構成（`v0.1` 履歴保全＋`v1.0` 確定版）

理論正本（`Theory Definition v2.1.1`）および既存の `*_v0.1.md` 履歴を一切改訂・削除することなく、以下の構成で版管理を行う。

```text
cma-theory-core/（および Google Drive: CMA > 02_RESEARCH）
└── docs/
    ├── CMA_Theory_Definition_v2.1.1.md                       [理論正本・絶対不変]
    ├── audits/
    │   └── CMA_Week01_Theoretical_Consistency_Audit_v1.0.md  [第1週監査・確定版]
    │
    └── validation/
        ├── *_v0.1.md（初期設計版 5 ファイル）                [履歴保全・変更禁止]
        ├── CMA_Week02_Internal_Audit_v1.0.md                 [第2週内部監査・確定版]
        ├── CMA_Operational_Definitions_v1.0.md               [第2週確定版・v1.0]
        ├── CMA_Coding_Manual_v1.0.md                         [第2週確定版・v1.0]
        ├── CMA_Observation_Coding_Sheet_v1.0.md              [第2週確定版・v1.0]
        ├── CMA_Falsification_Protocol_v1.0.md                [第2週確定版・v1.0]
        └── CMA_Week02_Research_Report_v1.0.md                [本書・第2週確定版・v1.0]
```

### 5.2 Zenodo 別レコード公開パッケージ（案A：`CMA Research Validation Protocol v1.0`）収録ファイル構成一覧

理論正本（DOI: `10.5281/zenodo.24737914`）とは独立した新規 Zenodo レコードとして公開・DOI 取得を行うパッケージ（案A）の収録対象は以下の 7 ファイルとし、Zenodo メタデータの `Related works`（`isSupplementTo` / `references`）にて正本と関連づける。

| 収録順 | ファイルパス | 収録文書名 | バージョン | 役割 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `docs/audits/CMA_Week01_Theoretical_Consistency_Audit_v1.0.md` | CMA 第1週理論整合性監査報告書 | `v1.0` | 理論境界・現行3点セット整合確認 |
| 2 | `docs/validation/CMA_Operational_Definitions_v1.0.md` | CMA 操作的定義書 | `v1.0` | 5層操作定義・`SM-IND` 独立指標 |
| 3 | `docs/validation/CMA_Coding_Manual_v1.0.md` | CMA コーディング規則書 | `v1.0` | 単位分割・決定木・信頼性監査手順 |
| 4 | `docs/validation/CMA_Observation_Coding_Sheet_v1.0.md` | CMA 観察記録票 | `v1.0` | 16フィールド記録仕様・単票テンプレート |
| 5 | `docs/validation/CMA_Falsification_Protocol_v1.0.md` | CMA 反証プロトコル | `v1.0` | 双方向仮説分解・反証トリガー・交絡統制 |
| 6 | `docs/validation/CMA_Week02_Internal_Audit_v1.0.md` | CMA 第2週内部監査報告書 | `v1.0` | `A-01`〜`A-10` 監査・改修仕様確定記録 |
| 7 | `docs/validation/CMA_Week02_Research_Report_v1.0.md` | CMA 第2週研究設計報告書 | `v1.0` | 全体総括・変更履歴マトリクス・境界宣言 |

---

## 6. 更新履歴・作成者署名

* **v0.1（2026-12-10）**：初版作成。第2週プロトコル群 4 文書（`v0.1`）の設計統合報告および Zenodo 公開ロードマップ（案A）を整理。
* **v1.0（2026-12-10）**：Day 5 ドライランおよび Day 6 内部監査（`CMA_Week02_Internal_Audit_v1.0.md`）を経て、`v0.1 → v1.0` 変更履歴マトリクス（`A-01`〜`A-10`）、第2週達成総括、Level B 固定・Level C 未確立境界宣言、および Zenodo 別レコード公開パッケージ（案A）収録ファイル一覧を追記し確定版化。

---

中村達希｜当事者研究者 Complex Multilayered Abuse (CMA) © 2026 Tatsuki Nakamura
