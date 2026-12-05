# Gemini API Handoff Template

Use this format when preparing a query for Gemini API (`google-genai`), Google AI Studio, or Antigravity that must stay inside a named CURRENT source set.

Do not load the full CMA/ tree. Specify exactly one source set (A–G).

## Standard template

```markdown
# Gemini API handoff

**Source set**: [A / B / C / D / E / F / G]
**Task**: [定義確認 / 方法 / 原稿チェック / 事例 / サイト / X / OS]
**Question**:

（状況を先に一文置く。CMA用語を使わない。一つの区別または確認に絞る）

**Constraints**:
- Theory Definition v2.1.1（DOI: 10.5281/zenodo.24737914）を正本とする
- Experience ≠ Theory
- 旧版やアーカイブは参照しない
- 数字やDOIはソースにあるものだけ使う

**Output desired**:
- [短い確認 / 引用付き指摘 / 言い換え案 / その他]
```

## Rules

- Source set must match the catalog in `source-set-catalog.md`.
- Question starts with a recognizable situation, then one distinction or confirmation.
- Constraints are always included. Do not weaken them.
- This is packaging for an API call. It is not theory editing and not a replacement for Theory Definition v2.1.1.
- After the user confirms the source set is live in Google AI, the handoff can be sent.

## Example (Source set A / Task: 定義確認)

```markdown
# Gemini API handoff

**Source set**: A
**Task**: 定義確認
**Question**:

B型作業所で「仕事なのか支援なのかわからなくなる」という状況がある。
この状況を、CMAの層でどう位置づけられるか、Theory Definition v2.1.1 の範囲で確認してほしい。
Layer 4（制度的無応答）との関係を、ソースにある記述だけを使って教えて。

**Constraints**:
- Theory Definition v2.1.1（DOI: 10.5281/zenodo.24737914）を正本とする
- Experience ≠ Theory
- 旧版やアーカイブは参照しない

**Output desired**:
- 短い確認（3〜5文）
- 該当しそうな層の正式名称
```

Signature on CMA-facing summaries

中村達希｜当事者研究者 Complex Multilayered Abuse (CMA) © 2026 Tatsuki Nakamura
