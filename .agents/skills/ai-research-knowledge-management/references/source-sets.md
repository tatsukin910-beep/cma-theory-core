# CMA Google AI Source Sets（分類・境界定義・Drive構造）

Google AI（Gemini / NotebookLM / Gems / Gemini API）へ CMA 関連資料を投入・照会する際の **Source sets (A〜G)** 区分、Google Drive ホームツリー構造、プロダクト別容量ルール、および除外条件を定める。

本資料は `ai-research-knowledge-management`（v2.8）における2本柱体制（**Gemini Pro ＋ Antigravity**）および **4AI役割分担・独立監査AI（限定投入）** の運用境界に基づく参照正本であり、理論定義そのものの改稿は行わない。

---

## Hard Rule（基本境界）

- `CMA/` フォルダ全体を単一の Gemini プロジェクト、Gem、または NotebookLM に丸ごと投入しない。
- 旧版、事例資料、ロゴ、公開稿、Webサイト HTML を混在させると、下書きやアーカイブが `Theory Definition v2.1.1` と同等に扱われてしまうため厳禁とする。
- Google Drive 上のツリー（完全な保管庫）と Google AI へ渡す Source set（現行正本のみの薄いスライス）は別物として管理する。

---

## Home Tree（Google Drive 構成・参照用）

CMA ホームフォルダ ID: `<PRIVATE_DRIVE_FOLDER_ID>`（個人 Google Drive 管理・ID非公開）

```text
CMA/
├── 00_MASTER
├── 01_CORE_FRAMEWORK
├── 02_RESEARCH
├── 03_PUBLICATIONS
├── 04_CMA_OS
├── 05_CASE_RESEARCH
├── 06_WEBSITE
├── 07_X
├── 99_ARCHIVE
└── Logo_v1.0
```

---

## Product Roles（プロダクト別ロール・容量ルール）

| プロダクト | 役割 | 容量・運用ルール |
| :--- | :--- | :--- |
| **Gemini Gem** | 安定した現行正本定義 ＋ 短いシステム指示 | ナレッジファイルは最大10件まで。3〜6件の現行正本（CURRENT masters）を推奨。 |
| **Gemini Notebook / NotebookLM** | 出典付きのタスク別コーパス | 1ノートブック＝1タスクを原則とする。アーカイブやロゴ類は読み込まない。 |
| **Gemini in Drive / チャット** | アドホックなファイル単位の照会 | 特定の現行ファイル名を直接指定する。親フォルダ丸ごとの添付は行わない。 |
| **Gemini API / Google AI Studio / Antigravity** | 一次資料照会・定義整合チェック | [gemini-api-handoff.md](./gemini-api-handoff.md) の `# Gemini API handoff` 形式で **Source set A〜G から1つだけ** を指定する。 |

---

## Source sets (A〜G) 分類・境界定義

API 照会、Google AI プロジェクト投入、および独立監査AIへの抜粋提供時は、以下の A〜G 区分から目的に合う1つを指定し、混在・汚染を防ぐ。

| Source set | 区分名 | 対象ドキュメント・範囲 | 主な用途・タスク | 参照禁止対象 |
| :--- | :--- | :--- | :--- | :--- |
| **A** | **理論コア・定義** | `Theory Definition v2.1.1` (DOI: `10.5281/zenodo.24737914` / Concept DOI: `10.5281/zenodo.21876468`)<br>`Research Validation Protocol v1.0` (DOI: `10.5281/zenodo.25122758`)<br>`Official Terminology v1.0.1` (DOI: `10.5281/zenodo.22205874`)<br>`Research Architecture V2.1` (DOI: `10.5281/zenodo.22052937`) | 定義確認、層分類の照合、概念境界・Level B 仮説境界の確認 | 個人の未検証経験、旧版（v2.0 等）・アーカイブ、未公開ドラフトの混同 |
| **B** | **学術論文・原稿** | 査読論文ドラフト、APA 7th 準拠原稿、学術背景資料 | 原稿チェック、先行研究引用照合、論理構成 | 未査読の私的ノート、SNS文体 |
| **C** | **当事者事例・質的データ** | 匿名化された当事者手記、質的観察記録、インタビューログ | 事例検討、現場現象の分析（*Experience ≠ Theory*） | 理論正本としての扱い（一般化の禁止） |
| **D** | **Web・公開データ** | `tatsuki-nakamura.com` ソース、JSON-LD、構造化データ | サイト改修、スキーマ検証、公開メタデータ確認 | 非公開ドラフト、未確定仮説 |
| **E** | **対外発信・初見向け** | X（旧Twitter）ポスト原案、noteエッセイ、研修スライド骨子 | X/note/スライド作成、初見向け平易化 | 学術論文の直接転用、難解な圧縮語 |
| **F** | **制度・法規・公的資料** | 障害福祉サービス関係法令、自治体通報・指導指針、公的統計 | 制度的無応答の事実確認、法令根拠照合 | 私的解釈のみによる断定 |
| **G** | **開発・実装・運用** | Antigravity 設定、gcloud/GitHub 運用スクリプト、API環境コード | OS・インフラ設定、自動化スクリプト、CLI操作 | 理論定義・学術判断 |

---

## 現行正本（CURRENT Masters）として含める対象

- `Theory Definition v2.1.1`（DOI: `10.5281/zenodo.24737914`）
- `Research Validation Protocol v1.0`（DOI: `10.5281/zenodo.25122758`）
- `Official Terminology v1.0.1`（DOI: `10.5281/zenodo.22205874`）
- `Research Architecture V2.1`（DOI: `10.5281/zenodo.22052937`）
- 最新日付の公式5層用語ノート
- 最新日付の Webサイト埋め込み用テキスト（Webコピー作成タスク時のみ）
- 日付および「作業コンテキスト（working context）」であることが明記された研究ステータスノート（`Theory Definition v2.1.1` の代替にはしない）

※ **Experience ≠ Theory**：当事者経験のメモや事例ベースの層整理は理論正本（theory masters）に含めない。

---

## 除外条件・禁止事項（Exclude & What Not to Do）

### 定義・論文用ノートブック／Gem からの除外対象
- `99_ARCHIVE` 全体
- `Logo_v1.0` 全体
- 旧版アーキテクチャ（V2.0 等）・旧版定義（v2.0 等）および日付なしの重複 HTML
- 事例研究資料（事例専用ノートブックを除く）
- X の投稿スケジュールや返信ドラフト（X専用ノートブックを除く）
- `CMA/` フォルダ外の個人ファイル

### 禁止事項
- `Theory Definition v2.1.1` と `Research Architecture V2.1` 等をラベルなしで1ファイルに結合しない。
- 定義確認用の Gem に当事者事例の根拠データを混入させない。
- ロゴ画像（PNG）やブランドキットを理論ソースとして投入しない。
- 空の番号付きフォルダをエラーとして扱わない。
- ソースセットの整理中に論文の論旨を勝手に書き換えない。
- Google AI プロジェクトを「簡略化」するために Google Drive 上の原本を削除しない。
- 独立監査AI（GPT等）を限定投入する場合は、本人の許可のもと必要な抜粋または `git diff` のみを渡し、フォルダ全体の共有や書き込み権限の付与を行わない。
