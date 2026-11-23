# 運用ルール (Version 2.3)

更新日: 2026-11-23  
対象環境: Windows デスクトップワークステーション（Googleデスクトップ開発スタック ＋ GitHub ＋ X Subscriptions）  
基本方針: 一次資料を正本とし、AIは自律的作業員・思考相棒・観測センサーとして使い分ける。GitHubを履歴の中核とし、Xサブスクを支援とプロセス共有の基盤とする。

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

### 1. X エコシステム（Grok ＆ X Subscriptions）
- **役割**: 外部観測センサー ＋ 支援者との直接的なプロセス共有・収益化ハブ。
- **担当業務**:
  - **Grok**: X上のトレンド、生きづらさの温度感、理論に対する反証候補の収集。
  - **X Subscriptions**: メインの「自己紹介・活動支援」窓口。研究の裏側、CMAの初期考察、Antigravityとの開発プロセスなど、支援者（購読者）に向けたディープな発信とエンゲージメント。

### 2. GitHub (`tatsukin910-beep`)
- **役割**: 研究・開発の「確固たる履歴」と「バージョン管理」の中枢。
- **担当業務**:
  - CMA理論のドキュメント（`cma-theory-core`）や、Webサイト（`tatsuki-nakamura.com`）のソースコードの保管。
  - Antigravityが自律的に行った変更（コミット）の差分管理。
  - Geminiで整理したタスクを「Issue」として管理し、作業の抜け漏れを防ぐ。

### 3. Google Antigravity（デスクトップ自律作業員）
- **役割**: GitHubのリポジトリを対象としたローカル環境でのコード読み書き・実行エージェント。
- **担当業務**:
  - GitHubリポジトリ上のファイル（Markdown、HTML、JSON-LD、Pythonスクリプト）の直接編集とテスト。
  - 変更内容の検証と、GitHubへのコミット準備。

### 4. Gemini（メイン思考相棒・理論の正本管理）
- **役割**: 理論の整合性担保、学術的推敲（APA 7th対応）、API受け渡し指示書の設計、Antigravityへの指示出し。
- **担当業務**:
  - Grok/サブスクで得た声をCMAの5層（孤立・依存・正常化・制度的不応答・身体・記憶の断片化）に構造化。
  - ローカルの Gemini API ターミナル（`google-genai`）や Google AI Studio（ソースセット A〜G）に投げるための `# Gemini API handoff` 指示書の作成。
  - GitHubのIssueに記載する「曖昧さのないAntigravity向け実装指示書」の作成。

### 5. Google AI Studio ＆ Google Cloud (cmd)
- **役割**: デスクトップからの高度なモデル検証、ソースセット（A〜G）に基づく一次資料照会、およびホスティング環境へのデプロイ。

---

## 3. 基本の連携フロー（観測 → 照会・構造化 → 実装 → コミット → 還元）

1. **【観測・対話（X / Grok）】**: Xでの日常観測や、サブスク支援者からの反応・問いかけを拾う。
2. **【一次資料照会・構造化（Gemini ＆ Gemini API）】**: 必要に応じて `# Gemini API handoff` でソースセット（A〜G）を指定して一次資料の範囲を確認し、その声をCMA理論に接続する。論文、記事、またはサイト改修の仕様（タスク）に変換する。
3. **【Issue化（GitHub）】**: 実装が必要なタスク（サイト更新やJSON-LD追加など）は、GitHubにIssueとして立てる（Geminiがテキスト化を支援）。
4. **【自律実装（Antigravity）】**: Antigravityがローカルでリポジトリのコードを修正し、テストを実行。
5. **【コミット＆デプロイ（GitHub ＆ cmd）】**: 差分をたっちゃんが確認し、GitHubにコミット。cmd(gcloud)を通じて本番環境へ公開。
6. **【還元（X Subscriptions）】**: 「こんなプロセスで実装・考察が進みました」という裏側を、支援してくれているサブスク購読者に向けて発信する。

---

## 4. 厳格な運用原則

- **差分確認の徹底（履歴の不可逆性）**: 変更は必ず `git diff` で確認してからコミットする（AI任せにしない）。
- **正本の遵守**: CMA理論の正本は Zenodo の `Theory Definition v2.0`（DOI: `10.5281/zenodo.21876469`）。
- **一次資料と解釈の分離**: 事実（原文）、著者の解釈、自身の仮説（CMA枠組み）を分けて記録し、混同させない。
- **支援者への誠実さ**: Xサブスクでの発信は、完成品だけでなく「AIとどう思考したか」「理論がどうアップデートされたか」というプロセスそのものを価値として提供する。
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
5. **コミット・プッシュ（承認と記録）**: 人間側で最終確認した上で、手動でコミットおよびプッシュを実行する。

---

## 関連スキル・ドキュメント
- [cma-google-ai-source-sets](../.agents/skills/cma-google-ai-source-sets/SKILL.md)
- [Gemini API handoff テンプレート正本](../.agents/skills/cma-google-ai-source-sets/references/gemini-api-handoff.md)
- [cma-spark](../.agents/skills/cma-spark/SKILL.md)
- [ai-research-knowledge-management](../.agents/skills/ai-research-knowledge-management/SKILL.md)
- [Gemini Notebook MCP 連携・運用手順](./gemini-notebook-mcp.md)
- [repositories.md](./repositories.md)
