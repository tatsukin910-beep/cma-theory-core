---
name: cma-google-ai-source-sets
description: Use when the user asks how to load CMA folders into Google AI — Gemini, NotebookLM, Gemini Notebook, Gems, フォルダをどう入れるか, プロジェクト投入, ソースセット, GoogleAI向けファイル整理. Do not dump CMA/ as one project. Do not rewrite Theory Definition or manuscripts here.
metadata:
  type: workflow
  version: "1.0"
---

# CMA Google AI Source Sets

Select CURRENT files for Gemini / NotebookLM / Gems. This is packaging, not theory editing and not Drive hygiene.

Google AI cannot run this skill. Grok designs the source set. The user copies or links CURRENT files in the Google product.

Do not use `cma-academic-manuscript-preparation` for source packing. Use `cma-drive-hygiene` first if CURRENT vs PRIOR on Drive is unclear. Use `cma-theory-memory-updater` only if the user also asks to refresh theory memory after CURRENT files are confirmed.

## Hard rule

Do not place the entire `CMA/` tree into one Gemini project, one Gem, or one notebook.

Mixing 旧版, 事例, ロゴ, 公開稿, and website HTML makes the model treat drafts and archives as equal to Theory Definition v2.0.

Drive tree and Google AI source set are different objects. The tree stays complete. The source set is a thin CURRENT slice.

## Home tree (inventory only)

CMA home folder ID `12nvo-Reqj9AvOK7NrVqbnFS_l8RRuG5H`.

```
CMA/
00_MASTER
01_CORE_FRAMEWORK
02_RESEARCH
03_PUBLICATIONS
04_CMA_OS
05_CASE_RESEARCH
06_WEBSITE
07_X
99_ARCHIVE
Logo_v1.0
```

Confirm CURRENT names against `cma-drive-hygiene/references/current-map.md` and this skill's `references/source-set-catalog.md`.

## Product roles

| Product | Role | Capacity rule |
|---------|------|----------------|
| Gemini Gem | Stable CURRENT definition + short instruction | At most 10 knowledge files. Prefer 3–6 CURRENT masters. |
| Gemini Notebook / NotebookLM | Task corpus with citations | One notebook = one task. Do not load archive or logos. |
| Gemini in Drive / chat | Ad-hoc file questions | Point at named CURRENT files. Do not attach the parent folder. |

Default split is four notebooks plus one Gem. See `references/source-set-catalog.md`.

For API calls (`google-genai`, Google AI Studio, or Antigravity), prepare a `# Gemini API handoff` block using the template in `references/gemini-api-handoff.md`. Specify exactly one source set (A–G). Do not dump the full tree.

## Source sets (A–G) 分類・境界定義

API 照会および Google AI プロジェクト投入時は、以下の A〜G 区分から目的に合う1つを指定し、混在・汚染を防ぐ。

| Source set | 区分名 | 対象ドキュメント・範囲 | 主な用途・タスク | 参照禁止対象 |
| :--- | :--- | :--- | :--- | :--- |
| **A** | **理論コア・定義** | `Theory Definition v2.0` (DOI: 10.5281/zenodo.21876469)<br>`Official Terminology v1.0.1` (DOI: 10.5281/zenodo.22205874)<br>`Research Architecture v2.1` (DOI: 10.5281/zenodo.22052937) | 定義確認、層分類の照合、概念境界の確認 | 個人の未検証経験、旧版・アーカイブ、下書き |
| **B** | **学術論文・原稿** | 査読論文ドラフト、APA 7th 準拠原稿、学術背景資料 | 原稿チェック、先行研究引用照合、論理構成 | 未査読の私的ノート、SNS文体 |
| **C** | **当事者事例・質的データ** | 匿名化された当事者手記、質的観察記録、インタビューログ | 事例検討、現場現象の分析（*Experience ≠ Theory*） | 理論正本としての扱い（一般化の禁止） |
| **D** | **Web・公開データ** | `tatsuki-nakamura.com` ソース、JSON-LD、構造化データ | サイト改修、スキーマ検証、公開メタデータ確認 | 非公開ドラフト、未確定仮説 |
| **E** | **対外発信・初見向け** | X（旧Twitter）ポスト原案、noteエッセイ、研修スライド骨子 | X/note/スライド作成、初見向け平易化 | 学術論文の直接転用、難解な圧縮語 |
| **F** | **制度・法規・公的資料** | 障害福祉サービス関係法令、自治体通報・指導指針、公的統計 | 制度的無応答の事実確認、法令根拠照合 | 私的解釈のみによる断定 |
| **G** | **開発・実装・運用** | Antigravity 設定、gcloud/GitHub 運用スクリプト、API環境コード | OS・インフラ設定、自動化スクリプト、CLI操作 | 理論定義・学術判断 |

## CURRENT masters (include)

- Theory Definition v2.0 — DOI 10.5281/zenodo.21876469
- Research Architecture V2.1 — DOI 10.5281/zenodo.22052937
- Newest dated official 5 Layer terminology notes
- Newest dated website embed only when the task is website copy
- One working research-status note if it is dated and labeled working context, not a replacement for v2.0

Experience is not theory. Lived-experience notes and Case-Based Layering are not theory masters.

## Exclude from definition / manuscript notebooks

- Entire `99_ARCHIVE`
- Entire `Logo_v1.0`
- Prior architecture (V2.0) and undated duplicate HTML
- Visual-field / 手帳 10度 and other case papers unless the notebook is Case
- X schedules and reply drafts unless the notebook is X
- Personal files outside `CMA/`

## Workflow

1. Ask the task — definition lock, manuscript, case paper, website, X, or OS operations.
2. If Drive labels are stale, stop and run `cma-drive-hygiene` inventory first.
3. Name the source set from the catalog. Do not invent a fifth mixed set unless the user names a new task.
4. List files as INCLUDE / EXCLUDE / OPTIONAL with folder origin and date.
5. Write a one-line system note for the Gem or notebook (template in `references/gemini-instruction-stub.md`).
6. Hand the list to the user. Do not claim Grok uploaded the files into Gemini.
7. After the user confirms the set is live, offer a one-line memory note. Do not auto-update theory memory.

## What not to do

- Do not merge Theory Definition v2.0 with Architecture V2.1 into one unlabeled file.
- Do not put case evidence into the definition Gem.
- Do not feed logos, PNG, or brand kits as theory sources.
- Do not treat empty numbered folders as errors.
- Do not rewrite paper arguments while packing sources.
- Do not trash Drive originals to “simplify” a Gemini project.

## Output shape

1. Named source set and target product
2. INCLUDE list with folder + date + why
3. EXCLUDE list with why
4. Instruction stub for Gemini
5. Actions the user must do in Google AI
6. Optional hygiene follow-up

Signature on CMA-facing summaries

中村達希｜当事者研究者 Complex Multilayered Abuse (CMA) © 2026 Tatsuki Nakamura
