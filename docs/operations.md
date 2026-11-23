# 運用ルール (Version 2.4)

更新日: 2026-11-23  
対象環境: Windows デスクトップワークステーション（Googleデスクトップ開発スタック ＋ GitHub ＋ X）  
基本方針: **「Gemini（思考・理論の司令塔）＋ Antigravity（実装・検証・GitHub管理）」の2本柱体制**を中枢とする。一次資料を正本とし、リポジトリ操作は Antigravity 経由のみに一本化（単一書き込み原則）する。X は対外発信・観測・支援コミュニティチャネルとして運用し、Grok AI へのタスク委譲・リポジトリ連携は行わない。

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

### 1. Gemini（第1の柱：思考・理論の司令塔・正本管理）
- **役割**: 理論の整合性担保、学術的推敲（APA 7th対応）、API受け渡し指示書の設計、Antigravityへの指示出し。
- **担当業務**:
  - 観測で得た声をCMAの5層（孤立・依存・正常化・制度的無応答・身体／記憶の断片化）に構造化。
  - ローカルの Gemini API ターミナル（`google-genai`）や Google AI Studio（ソースセット A〜G）に投げるための `# Gemini API handoff` 指示書の作成。
  - GitHubのIssueおよび Antigravity 向けの「曖昧さのない実装指示書」の作成。

### 2. Google Antigravity（第2の柱：実装・検証・GitHub管理／単一書き込み窓口）
- **役割**: GitHubのリポジトリを対象としたローカル環境でのコード読み書き・検証・Git操作の**唯一の書き込み窓口**。
- **担当業務**:
  - GitHubリポジトリ上のファイル（Markdown、HTML、JSON-LD、Pythonスクリプト）の直接編集とテスト。
  - 変更内容の検証（`git diff` 提示）と、人間確認後の GitHub へのコミット・プッシュ。

### 3. Google AI Studio ＆ Google Cloud (cmd)
- **役割**: デスクトップからの高度なモデル検証、ソースセット（A〜G）に基づく一次資料照会、およびホスティング環境へのデプロイ。

### 4. GitHub (`tatsukin910-beep`)
- **役割**: 研究・開発の「確固たる履歴」と「バージョン管理」の中枢。
- **担当業務**:
  - CMA理論のドキュメント（`cma-theory-core`）や、Webサイト（`tatsuki-nakamura.com`）のソースコードの保管。
  - Antigravityが自律的に行った変更（コミット）の差分管理、および Issue によるタスク管理。

### 5. X（通常投稿 ＆ Subscriptions）
- **役割**: 対外発信・観測・支援コミュニティチャネル（**Grok AI へのタスク委譲・リポジトリ連携は行わない**）。
- **担当業務**:
  - 日常の観測、研究プロセスや考察の対外発信、支援者（購読者）に向けたディープな発信とエンゲージメント。

---

## 3. 基本の連携フロー（観測 → 照会・構造化 → 実装・検証 → 還元）

1. **【観測（X）】**: X での日常観測や、サブスク支援者からの反応・問いかけを拾う。
2. **【一次資料照会・構造化（Gemini ＆ Gemini API）】**: 必要に応じて `# Gemini API handoff` でソースセット（A〜G）を指定して一次資料の範囲を確認し、その声をCMA理論に接続する。論文、記事、またはサイト改修の仕様（タスク）に変換する。
3. **【Issue化・指示作成（Gemini → GitHub）】**: 実装が必要なタスクは、Gemini が曖昧さのない実装指示書として整理し、必要に応じて GitHub Issue として立てる。
4. **【実装・検証（Antigravity）】**: Antigravity がローカルでリポジトリのコードを修正し、テストを実行する（単一書き込み原則）。
5. **【差分確認・コミット・デプロイ（人間 ＋ Antigravity ＆ cmd）】**: 差分（`git diff`）を人間が確認した上で、Antigravity 経由で GitHub にコミット・プッシュし、必要に応じて `gcloud` を通じて本番環境へ公開する。
6. **【還元（X）】**: 「こんなプロセスで実装・考察が進みました」という裏側を、通常投稿や X Subscriptions を通じて発信する。

---

## 4. 厳格な運用原則

- **単一書き込み原則（Single-Writer Principle）**: リポジトリ操作（ファイルの作成・編集・マージ・コミット・プッシュ）は **Antigravity 経由のみに一本化**する。他のAIや別セッションからの直接書き込み・競合を禁止する。
- **差分確認の徹底（履歴の不可逆性）**: 変更は必ず `git diff` で確認してからコミットする（AI任せにしない）。
- **正本の遵守**: CMA理論の正本は Zenodo の `Theory Definition v2.0`（DOI: `10.5281/zenodo.21876469`）。
- **一次資料と解釈の分離**: 事実（原文）、著者の解釈、自身の仮説（CMA枠組み）を分けて記録し、混同させない。
- **支援者への誠実さ**: X（Subscriptions 含む）での発信は、完成品だけでなく「AIとどう思考したか」「理論がどうアップデートされたか」というプロセスそのものを価値として提供する。
- **Working Treeの保全**: 1作業＝1コミットを原則とし、作業完了時に `git status` で余計な変更が残らないように整える。

---

## 5. Gemini API 受け渡し標準フォーマット（`# Gemini API handoff`）

ローカルの Gemini API ターミナルや Google AI Studio にクエリを渡す際は、ソース汚染や定義の逸脱を防ぐため、以下の標準フォーマット（`# Gemini API handoff`）を使用する。

```text
# Gemini API handoff

**Source set**: [A / B / C / D / E / F / G のどれか]
**Task**: [定義確認 / 方法 / 原稿チェック / 事例 / サイト / X / OS]
**Question**:

（ここに聴きたいことを書く。状況を先に一文置いてから、一つの区別や確認を聞く）

**Constraints**:
- Theory Definition v2.0 を正本とする
- Experience ≠ Theory
- 旧版やアーカイブは参照しない
- 数字やDOIはソースにあるものだけ使う

**Output desired**:
- [短い確認 / 引用付き指摘 / 言い換え案 / その他]
```

### 運用ルール
- **Source set の固定**: 目的に応じて A〜G の指定ソースセットのみを参照させ、`99_ARCHIVE` や未整理フォルダの混入を防ぐ（例：定義確認は原則 `A`）。
- **Question の構造**: いきなり抽象的な定義を問うのではなく、**「状況を先に一文置いてから、一つの区別や確認を聞く」**形式に絞る。
- **Constraints の厳守**: `Theory Definition v2.0` 正本固定、`Experience ≠ Theory`、旧版・アーカイブ参照禁止、ソース記載外の数字・DOI捏造禁止を毎回明示する。

---

## 6. Antigravity（ローカル自律エージェント）基本運用フロー

### 操作フロー（標準サイクル）
1. **ワークスペースを開く**: 作業対象のリポジトリのみを開く（例: `C:\Users\tatsu\.gemini\antigravity\scratch\cma-theory-core`）。
2. **エージェントにタスクを指示する**: 対象ファイルと目的を具体的に伝える（単一責務の原則）。
3. **自律編集と差分プレビューの確認**: 画面上の差分を確認し、意図と異なる場合は「Reject」で即座に差し戻す。
4. **変更内容の最終検証**: ターミナルで `git status` と `git diff` を実行し、意図しない変更がないか精査する。
5. **コミット・プッシュ（承認と記録）**: 人間側で最終確認した上で、Antigravity 経由でコミットおよびプッシュを実行する。

---

## 関連スキル・ドキュメント
- [cma-google-ai-source-sets](../.agents/skills/cma-google-ai-source-sets/SKILL.md)
- [Gemini API handoff テンプレート正本](../.agents/skills/cma-google-ai-source-sets/references/gemini-api-handoff.md)
- [cma-spark](../.agents/skills/cma-spark/SKILL.md)
- [ai-research-knowledge-management](../.agents/skills/ai-research-knowledge-management/SKILL.md)
- [Gemini Notebook MCP 連携・運用手順](./gemini-notebook-mcp.md)
- [repositories.md](./repositories.md)
