---
name: ai-research-knowledge-management
description: "Desktop research and autonomous development operating rules that link Google (Gemini / Antigravity / gcloud), GitHub, and X (Grok / Subscriptions). Use when designing the overall architecture, preparing # Gemini API handoff blocks, or coordinating Antigravity + GitHub + Cloud workflows for CMA research. Do not rewrite Theory Definition here."
type: workflow
lifecycle: active
---

# AI Research Knowledge Management

Desktop-complete research and autonomous development cycle. Google stack (Gemini, Antigravity, gcloud) + GitHub + X (Grok and Subscriptions).

Primary sources remain canonical. AI is used as worker, thinking partner, or observation sensor. GitHub is the history core. X Subscriptions is the process-sharing base.

This skill describes the architecture. It does not edit Theory Definition v2.0. Source-set packaging belongs to `cma-google-ai-source-sets`. Daily wording and handoff formatting belong to `cma-spark`.

## Architecture

```
[Observation & support community]
  X (Grok & Subscriptions)
    ↓ clip / subscription questions
[Thinking / theory command + Issue / API Handoff]
  Gemini (# Gemini API handoff with Source set A–G)
    ↔ Google AI Studio / local google-genai
    ↓ clear implementation prompt
[Desktop autonomous development & versioning]
  Google Antigravity (local file ops, code, test)
    ↔
  GitHub (tatsukin910-beep) — history of theory docs, site code, JSON-LD
[Infrastructure & deploy]
  Google Cloud / gcloud CLI
```

## Tool roles

| Tool | Role | Notes |
|------|------|-------|
| X / Grok | Observation sensor + process sharing | Collect temperature of lived experience. Do not treat impressions as proof. |
| X Subscriptions | Deep process sharing with supporters | Behind-the-scenes of research and Antigravity work. |
| GitHub (`tatsukin910-beep`) | Version history hub | Theory docs, site source, diffs. |
| Antigravity | Desktop autonomous worker | Edits local repo files, runs tests. Always review diff before commit. |
| Gemini | Theory integrity + handoff designer | Creates `# Gemini API handoff`. Structures observation into CMA layers without rewriting masters. |
| Google AI Studio / google-genai | API query target | Receives handoff with named source set only. |
| gcloud / Cloud | Deploy from desktop | Sync after confirmed commit. |

## Workflow

1. Observe on X / Grok. Collect situations and questions.
2. When a source check is needed, prepare `# Gemini API handoff` (template in `cma-google-ai-source-sets/references/gemini-api-handoff.md`). Specify one source set (A–G). Situation first, one distinction.
3. Convert confirmed observation into a task or Issue text.
4. Open GitHub Issue if implementation is required.
5. Antigravity edits the local repo. Review the diff.
6. Commit to GitHub after confirmation. Deploy with gcloud if needed.
7. Share the process (not only the finished product) on X Subscriptions when appropriate.

## Hard rules

- History is irreversible. Confirm Antigravity diffs on GitHub before commit.
- Separate primary source, interpretation, and hypothesis. Canonical masters stay on Zenodo / GitHub.
- Do not dump the full CMA/ tree into one Gemini project or API call. Use named source sets.
- Experience is not theory. Do not turn N=1 into general proof.
- Layer 4 primary name is 制度的無応答. Layer 5 is 身体／記憶の断片化 (consequence, not the same maintenance gear as Layers 1–4). Feedback from Layer 5 is a hypothesis.
- Do not auto-publish or auto-commit without user confirmation.

## Relation to other skills

- Source set selection and handoff template: `cma-google-ai-source-sets`
- Daily clerk, landing line, handoff formatting shorthand: `cma-spark`
- X reception and cluster design: `cma-x-reception-cluster`
- Research communication audit: `cma-research-communication-audit`
- Academic manuscripts: `cma-academic-manuscript-preparation`
- Drive hygiene before packing sources: `cma-drive-hygiene`

This skill does not replace any of the above. It is the overview that points to them.

## Output

When asked for architecture or handoff preparation, give a short map of the cycle and the next concrete action. Offer the handoff template when a source check is needed.

Signature on CMA-facing summaries

中村達希｜当事者研究者 Complex Multilayered Abuse (CMA) © 2026 Tatsuki Nakamura
