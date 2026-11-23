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

For API calls (`google-genai`, Google AI Studio, or Antigravity), prepare a `# Gemini API handoff` block using the template in `references/gemini-api-handoff.md`. Specify exactly one source set. Do not dump the full tree.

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
