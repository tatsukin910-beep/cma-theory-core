---
name: ai-research-knowledge-management
description: >-
  Google（Gemini / Antigravity / gcloud）＋ GitHub ＋ X（Grok / Subscriptions）を連動させた
  デスクトップ完結型の研究・自律開発運用ルール（Version 2.3）。全体アーキテクチャの設計、
  # Gemini API handoff ブロックの準備、Antigravity + GitHub + Cloud ワークフローの連携に使用する。
  Theory Definition v2.0 の書き換えはここでは行わない。
type: workflow
lifecycle: active
---

# AI連携・デスクトップ自律研究開発スキル (AI Research & Knowledge Management)

- **Version**: 2.3
- **更新日**: 2026-11-23
- **対象環境**: Windows デスクトップワークステーション（Googleデスクトップ開発スタック ＋ GitHub ＋ X Subscriptions）
- **基本方針**: 一次資料を正本とし、AIは自律的作業員・思考相棒・観測センサーとして使い分ける。GitHubを履歴の中核とし、Xサブスクを支援とプロセス共有の基盤とする。

本スキルは全体アーキテクチャと運用プロトコルを定義するものであり、`Theory Definition v2.0` の改稿は行わない。ソースセットのパッキングは `cma-google-ai-source-sets`、日常の文言整形・handoff変換は `cma-spark` が担う。

---

## 1. 全体アーキテクチャ（Googleスタック ＋ GitHub ＋ Xエコシステム）

デスクトップ上で自律エージェント（Antigravity）、コード・理論のバージョン管理（GitHub）、インフラ（Google Cloud / gcloud CLI）、思考整理・API受け渡し（Gemini / Google AI Studio）、そして観測と支援の基盤（Grok ＆ X Subscriptions）が完全連動するサイクル。

```text
[ 観測 ＆ 支援コミュニティ基盤 ]
   X (Grok ＆ Subscriptions)（当事者の声の収集、支援者への研究プロセス共有、ディープな議論）
     ↓（クリップメモ・サブスクでの問いかけ）
[ 思考・理論の司令塔 ＆ Issue / API Handoff 作成 ]
   Gemini（CMA理論・5層境界チェック・論文執筆・# Gemini API handoff 作成・GitHub Issue指示作成）
     ↕（# Gemini API handoff：Source set A〜G 指定での一次資料照会）
   Google AI Studio / ローカル Gemini API ターミナル（google-genai）
     ↓（明確な実装プロンプト / 修正指示）
[ デスクトップ自律開発 ＆ バージョン管理 ]
   Google Antigravity（自律エージェント：ローカルファイル操作・コード生成・実行・検証）
     ↕
   GitHub (tatsukin910-beep)（すべての理論文書、サイトコード、JSON-LDの変更履歴・バージョン管理のハブ）
[ インフラ・デプロイ ]
   Google Cloud / gcloud CLI (cmd)（デスクトップからクラウドへ同期・公開）
```

---

## 2. 各ツールの役割と責任範囲

| ツール | 役割 | 担当業務・注意点 |
| :--- | :--- | :--- |
| **X / Grok** | 外部観測センサー ＋ 反応収集 | X上のトレンド、生きづらさの温度感、理論に対する反証候補の収集。インプレッションを証明として扱わない。 |
| **X Subscriptions** | 支援者との直接的なプロセス共有ハブ | メインの「自己紹介・活動支援」窓口。研究の裏側、CMAの初期考察、Antigravityとの開発プロセスを購読者へ深掘り発信。 |
| **GitHub (`tatsukin910-beep`)** | 研究・開発の履歴とバージョン管理の中枢 | `cma-theory-core` や `tatsuki-nakamura.com` の保管、Antigravity変更の差分管理、Gemini作成タスクのIssue管理。 |
| **Google Antigravity** | デスクトップ自律作業員 | リポジトリ上のファイル（Markdown, HTML, JSON-LD, Python）の直接編集・テスト。コミット前に必ず人間が差分レビューする。 |
| **Gemini** | メイン思考相棒・理論の正本管理 | Grok/サブスクの声のCMA 5層構造化、APA 7th推敲、`# Gemini API handoff` 作成、明確なIssue指示書の作成。 |
| **Google AI Studio / `google-genai`** | 高度なモデル検証・API照会ターゲット | `# Gemini API handoff` に基づき、指定された Source set (A〜G) の範囲内のみで一次資料照会を行う。 |
| **Google Cloud / `gcloud` CLI** | インフラ・デプロイ | 確認・コミット済みの変更をデスクトップ（cmd）からクラウド・本番環境へ同期・公開する。 |

---

## 3. 実践ワークフロー（観測 → API照会・構造化 → Issue化 → 自律実装 → 還元）

1. **【観測・対話（X / Grok）】**: Xでの日常観測や、サブスク支援者からの反応・問いかけを拾う。
2. **【一次資料照会（Gemini ＆ Gemini API）】**: 必要に応じて `# Gemini API handoff`（テンプレート正本：`../cma-google-ai-source-sets/references/gemini-api-handoff.md`）で Source set（A〜G）を1つ指定し、状況を先に一文置いて1つの区別・確認を照会する。
3. **【構造化・タスク化（Gemini）】**: 確認済みの観測をCMA理論に接続し、論文・記事・サイト改修の仕様（タスク）に変換する。
4. **【Issue化（GitHub）】**: 実装が必要なタスク（サイト更新やJSON-LD追加など）は、GitHubにIssueとして立てる。
5. **【自律実装 ＆ 差分確認（Antigravity）】**: Antigravityがローカルでコードを修正・テストする。人間が必ず `git diff` で差分を確認する。
6. **【コミット＆デプロイ（GitHub ＆ cmd）】**: 確認後、GitHubにコミットし、必要に応じて `gcloud` を通じて本番環境へ公開する。
7. **【還元（X Subscriptions）】**: 完成品だけでなく「どんなプロセスで実装・考察が進んだか」を支援者に向けて発信する。

---

## 4. 厳格な運用原則（Hard Rules）

1. **履歴の不可逆性**: Antigravityの変更は必ずGitHub／ローカルで差分（`git diff`）を確認してからコミットする。確認なしでの自動公開・自動コミットは行わない。
2. **一次資料と解釈の分離**: 事実（原文）、解釈、仮説（CMA枠組み）を分けて記録する。最新の正本は Zenodo（Theory Definition v2.0）や GitHub で一元管理する。
3. **プロジェクト汚染の防止**: `CMA/` ツリー全体を1つのGeminiプロジェクトやAPI呼び出しに丸ごと投入しない。必ず名前付きの Source set (A〜G) を使用する。
4. **Experience ≠ Theory**: N=1 の個人経験を理論全体の普遍的証明として扱わない。
5. **層構造の厳守**: 第4層の一次名は **制度的無応答**。第5層は **身体／記憶の断片化**（継続的維持機構ではなく長期的構造的帰結）。第5層からのフィードバックは研究仮説として扱う。
6. **支援者への誠実さ**: Xサブスクでの発信は、「AIとどう思考したか」「理論がどうアップデートされたか」というプロセスそのものを価値として提供する。
7. **Working Treeの保全**: 1指示＝1目的＝1コミットを原則とし、作業完了時に `git status` で不要な変更が残っていないか確認する。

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
| **`ai-research-knowledge-management`** (本スキル) | **デスクトップ運用全体図・グランドデザイン** | Google＋GitHub＋Xの全体サイクルとプロトコルの統括 |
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
