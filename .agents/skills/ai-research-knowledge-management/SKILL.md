---
name: ai-research-knowledge-management
description: >-
  Google（Gemini / Antigravity / gcloud）＋ GitHub ＋ X（対外発信・観測チャネル）を連動させた
  デスクトップ完結型の研究・自律開発運用ルール（Version 2.4）。「Gemini（思考・理論の司令塔）＋
  Antigravity（実装・検証・GitHub管理）」の2本柱体制と単一書き込み原則に基づき、
  # Gemini API handoff ブロックの準備、Antigravity + GitHub + Cloud ワークフローの連携に使用する。
  Theory Definition v2.0 の書き換えはここでは行わない。
type: workflow
lifecycle: active
---

# AI連携・デスクトップ自律研究開発スキル (AI Research & Knowledge Management)

- **Version**: 2.4
- **更新日**: 2026-11-23
- **対象環境**: Windows デスクトップワークステーション（Googleデスクトップ開発スタック ＋ GitHub ＋ X）
- **基本方針**: **「Gemini（思考・理論の司令塔）＋ Antigravity（実装・検証・GitHub管理）」の2本柱体制**を中枢とする。一次資料を正本とし、リポジトリ操作は Antigravity 経由のみに一本化（単一書き込み原則）する。X は対外発信・観測・支援コミュニティチャネルとして運用し、Grok AI へのタスク委譲・リポジトリ連携は行わない。

本スキルは全体アーキテクチャと運用プロトコルを定義するものであり、`Theory Definition v2.0` の改稿は行わない。ソースセットのパッキングは `cma-google-ai-source-sets`、日常の文言整形・handoff変換は `cma-spark` が担う。

---

## 1. 全体アーキテクチャ（Gemini ＋ Antigravity 2本柱体制）

デスクトップ上で **Gemini（思考・理論の司令塔）** と **Google Antigravity（実装・検証・GitHub管理）** を中枢の2本柱とし、GitHub（履歴管理）、Google AI Studio / Gemini API（一次資料照会）、Google Cloud / gcloud CLI（デプロイ）、および X（対外発信・観測チャネル）が連動するサイクル。

```text
[ 対外発信・観測チャネル ]
   X（通常投稿 ＆ Subscriptions）（当事者の声・現場状況の観測、研究プロセスの発信・支援コミュニティ）
     ↓（クリップメモ・サブスクでの問いかけ）
[ 第1の柱：思考・理論の司令塔 ＆ Issue / API Handoff 作成 ]
   Gemini（CMA理論・5層境界チェック・論文執筆・# Gemini API handoff 作成・Antigravity向け指示作成）
     ↕（# Gemini API handoff：Source set A〜G 指定での一次資料照会）
   Google AI Studio / ローカル Gemini API ターミナル（google-genai）
     ↓（明確な実装プロンプト / 修正指示）
[ 第2の柱：実装・検証・GitHub管理（単一書き込み窓口） ]
   Google Antigravity（自律エージェント：ローカルファイル操作・コード生成・検証・GitHub操作の一本化）
     ↕
   GitHub (tatsukin910-beep)（すべての理論文書、サイトコード、JSON-LDの変更履歴・バージョン管理のハブ）
[ インフラ・デプロイ ]
   Google Cloud / gcloud CLI (cmd)（デスクトップからクラウドへ同期・公開）
```

---

## 2. 各ツールの役割と責任範囲

| ツール | 役割 | 担当業務・注意点 |
| :--- | :--- | :--- |
| **Gemini**（第1の柱） | 思考・理論の司令塔 ＋ handoff 設計 | 観測メモのCMA 5層構造化、APA 7th推敲、`# Gemini API handoff` 作成、Antigravity向けの曖昧さのない実装指示書・Issue作成。 |
| **Google Antigravity**（第2の柱） | 実装・検証・GitHub管理（単一書き込み窓口） | リポジトリ上のファイル（Markdown, HTML, JSON-LD, Python）の編集・検証・Git操作を単独で担う。コミット前に必ず人間が差分レビューする。 |
| **Google AI Studio / `google-genai`** | 高度なモデル検証・API照会ターゲット | `# Gemini API handoff` に基づき、指定された Source set (A〜G) の範囲内のみで一次資料照会を行う。 |
| **GitHub (`tatsukin910-beep`)** | 研究・開発の履歴とバージョン管理の中枢 | `cma-theory-core` や `tatsuki-nakamura.com` の保管、Antigravity変更の差分管理、タスクのIssue管理。 |
| **X（通常投稿 ＆ Subscriptions）** | 対外発信・観測チャネル（AIタスク委譲なし） | 当事者の声や日常の困りごとの観測、研究プロセスや考察の発信・支援者とのエンゲージメント。Grok AI へのタスク委譲やリポジトリ連携は行わない。 |
| **Google Cloud / `gcloud` CLI** | インフラ・デプロイ | 確認・コミット済みの変更をデスクトップ（cmd）からクラウド・本番環境へ同期・公開する。 |

---

## 3. 実践ワークフロー（観測 → 照会・構造化 → 実装・検証 → 還元）

1. **【観測（X）】**: X での対話・発信反応や日常の現場観察から、当事者の声や問いかけを拾う。
2. **【一次資料照会（Gemini ＆ Gemini API）】**: 必要に応じて `# Gemini API handoff`（テンプレート正本：`../cma-google-ai-source-sets/references/gemini-api-handoff.md`）で Source set（A〜G）を1つ指定し、状況を先に一文置いて1つの区別・確認を照会する。
3. **【構造化・指示作成（Gemini）】**: 確認済みの観測をCMA理論に接続し、論文・記事・サイト改修の仕様および Antigravity 向けの明確な指示（または GitHub Issue）に変換する。
4. **【実装・検証 ＆ 差分確認（Antigravity）】**: Antigravity がローカルでファイルを編集・テストする（単一書き込み原則）。人間が必ず `git diff` で差分を確認する。
5. **【コミット・プッシュ ＆ デプロイ（Antigravity / GitHub ＆ cmd）】**: 人間の承認後、Antigravity 経由でコミット・プッシュを行い、必要に応じて `gcloud` を通じて本番環境へ公開する。
6. **【対外発信・還元（X）】**: 完成品だけでなく「どんなプロセスで実装・考察が進んだか」を X（通常投稿・Subscriptions）を通じて発信する。

---

## 4. 厳格な運用原則（Hard Rules）

1. **単一書き込み原則（Single-Writer Principle）**: リポジトリ操作（ファイルの作成・編集・マージ・コミット・プッシュ）は **Antigravity 経由のみに一本化**する。他のAIや別セッションからリポジトリへ直接書き込まず、競合や履歴汚染を防ぐ。
2. **履歴の不可逆性**: Antigravityの変更は必ずGitHub／ローカルで差分（`git diff`）を確認してからコミットする。確認なしでの自動公開・自動コミットは行わない。
3. **一次資料と解釈の分離**: 事実（原文）、解釈、仮説（CMA枠組み）を分けて記録する。最新の正本は Zenodo（Theory Definition v2.0）や GitHub で一元管理する。
4. **プロジェクト汚染の防止**: `CMA/` ツリー全体を1つのGeminiプロジェクトやAPI呼び出しに丸ごと投入しない。必ず名前付きの Source set (A〜G) を使用する。
5. **Experience ≠ Theory**: N=1 の個人経験を理論全体の普遍的証明として扱わない。
6. **層構造の厳守**: 第4層の一次名は **制度的無応答**。第5層は **身体／記憶の断片化**（継続的維持機構ではなく長期的構造的帰結）。第5層からのフィードバックは研究仮説として扱う。
7. **支援者への誠実さ**: X（Subscriptions 含む）での発信は、「AIとどう思考したか」「理論がどうアップデートされたか」というプロセスそのものを価値として提供する。
8. **Working Treeの保全**: 1指示＝1目的＝1コミットを原則とし、作業完了時に `git status` で不要な変更が残っていないか確認する。

---

## 5. Gemini API 受け渡しプロトコル（`# Gemini API handoff`）

ローカルの Gemini API ターミナル（`google-genai`）や Google AI Studio にクエリを渡す際は、ソース汚染や定義の逸脱を防ぐため、標準フォーマット `# Gemini API handoff` を使用する。

* **テンプレート正本**: [gemini-api-handoff.md](../cma-google-ai-source-sets/references/gemini-api-handoff.md)
* **必須運用ルール**:
  * **Source set の固定**: A〜G のいずれか1つを指定し、`99_ARCHIVE` 等の混入を防ぐ（定義確認は原則 `A`）。
  * **Question の構造**: いきなり抽象的な定義を問わず、**「状況を先に一文置いてから、一つの区別や確認を聞く」**形式に絞る。
  * **Constraints の厳守**: `Theory Definition v2.0 を正本とする`、`Experience ≠ Theory`、`旧版やアーカイブは参照しない`、`数字やDOIはソースにあるものだけ使う` を毎回明示する。

---

## 6. 関連スキルとの棲み分け（Relation to Other Skills）

本スキルは他スキルを置き換えるものではなく、各専門スキルへ接続する全体図（オーバービュー）として機能する。

| スキル名 | 役割・責務 | 連携のポイント |
| :--- | :--- | :--- |
| **`ai-research-knowledge-management`** (本スキル) | **デスクトップ運用全体図・グランドデザイン** | Gemini＋Antigravity 2本柱と単一書き込み原則の統括 |
| **`cma-google-ai-source-sets`** | **ソースセット管理 ＆ API Handoff 正本** | Source set A〜G の分類・Driveパッキング・`references/gemini-api-handoff.md` 管理 |
| **`cma-spark`** | **日常作業・執事（Clerk）・壁打ち・平易化** | 日々のメモ整理、メニュー提示（1〜7）、`# Gemini API handoff` 整形ショートハンド |
| **`cma-x-reception-cluster`** | **X受容層分析・クラスター設計** | 読者層（当事者・支援者／研究者・隣接島）の関心分析と届け方設計 |
| **`cma-x-post-strategy`** | **Xポスト作成 ＆ 4点構造監査** | 単文ポスト作成、4点監査（非診断性、Experience≠Theory、Layer構造、属性照合） |
| **`cma-research-communication-audit`** | **研究コミュニケーション監査** | 公開物・発信全体の理論整合性と表現監査 |
| **`cma-academic-manuscript-preparation`** | **学術原稿・論文体系化** | 査読論文ドラフト、APA 7th 準拠原稿執筆、Theory Definition 正本改稿 |
| **`cma-drive-hygiene`** | **Drive整理・事前棚卸し** | ソースセット作成前の Google Drive 上の CURRENT / PRIOR 整理 |

---

## 出力ガイド ＆ 署名

全体アーキテクチャや API handoff の準備を求められた際は、サイクル上の現在地と「次にとるべき具体的な1アクション」を短く提示し、一次資料の確認が必要な場合は `# Gemini API handoff` テンプレートを提案する。

```text
中村達希｜当事者研究者 Complex Multilayered Abuse (CMA) © 2026 Tatsuki Nakamura
```
