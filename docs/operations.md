# 運用ルール (Version 2.5)

更新日: 2026-12-05  
対象環境: Windows デスクトップワークステーション（Googleデスクトップ開発スタック ＋ GitHub ＋ X）  
基本方針: **「第1の柱：Gemini ＋ Gemini Notebook（思考・理論の司令塔）」** と **「第2の柱：Google Antigravity ＋ GitHub（実装・検証・GitHub管理）」** の2本柱体制を中枢とする。一次資料を正本とし、リポジトリおよび GitHub への書き込みは Antigravity 経由のみに一本化（単一書き込み原則）する。X（`@tatsu97910` / Subscriptions / X Radar）は対外発信・支援者共有およびトレンド素材の観測チャネルとしてのみ運用し、外部AIへのタスク委譲・リポジトリ連携は行わない。

---

## 1. 全体アーキテクチャ（Gemini ＋ Antigravity 2本柱体制）

デスクトップ上で **第1の柱（Gemini ＋ Gemini Notebook）** と **第2の柱（Google Antigravity ＋ GitHub）** を中枢とし、Google AI Studio / Gemini API（一次資料照会）、Google Cloud / gcloud CLI（デプロイ）、および X（対外発信・観測チャネル）が連動するサイクル。

```text
[ 対外発信・観測チャネル ]
   X（@tatsu97910 / Subscriptions / X Radar）
   （対外発信・支援者共有、トレンド素材の観測：X Radar → Gemini 最短3ステップ）
     ↓（観測素材・サブスクでの問いかけ）
[ 第1の柱：思考・理論の司令塔 ＆ 知識参照基盤（Gemini ＋ Gemini Notebook） ]
   Gemini（思考整理・CMA 5層/非診断性/Experience≠Theory 境界監査・# Gemini API handoff ＆ 実装指示書作成 ※ファイル直接編集は行わない）
     ↕（一次資料照会：Source set A〜G 指定）
   Gemini Notebook (NotebookLM) / Google Drive / Google AI Studio / ローカル Gemini API (Node.js / @google/genai SDK)
     ↓（明確な実装指示書 / Issue 仕様）
[ 第2の柱：実装・検証・GitHub管理（Google Antigravity ＋ GitHub / 単一書き込み窓口） ]
   Google Antigravity（唯一の実働エージェント：Neon＝計画・設計 / Hydrogen＝ローカルファイル編集・git diff 確認・テスト実行・コミット＆プッシュ）
     ↕
   GitHub (tatsukin910-beep)（すべての理論文書、サイトコード、JSON-LDの変更履歴・バージョン管理の中枢）
[ インフラ・デプロイ ]
   Google Cloud / gcloud CLI (cmd)（デスクトップからクラウドへ同期・公開）
```

---

## 2. 2本柱と各ツールの役割・責任範囲

### 1. 第1の柱：Gemini ＋ Gemini Notebook (NotebookLM)（思考・理論の司令塔 ＆ 知識参照基盤）
- **役割**: 思考整理、CMA理論の整合性・境界監査、一次資料照会、API受け渡し指示書および Antigravity 向け実装指示書の設計（**ファイルの直接編集は行わない**）。
- **担当業務**:
  - 思考整理および CMA理論（5層構造・非診断性・*Experience ≠ Theory*）の境界監査。
  - Google Drive および **Gemini Notebook（NotebookLM）** からの一次資料照会。
  - Windows ローカル環境（Node.js / `@google/genai` SDK）や Google AI Studio に投げるための `# Gemini API handoff` 指示書（`Source set A〜G` 単一指定）の作成。
  - Antigravity 向けの曖昧さのない実装指示書および GitHub Issue 仕様の作成。

### 2. 第2の柱：Google Antigravity ＋ GitHub (`tatsukin910-beep`)（実装・検証・GitHub管理）
- **役割**: ローカル環境での計画立案・ファイル編集、差分確認、テスト実行、GitHub へのコミット＆プッシュを一手に担う**唯一の実働エージェントおよび履歴管理中枢**。
- **担当業務**:
  - **Google Antigravity**: **Neon**（計画・設計・変更手順の立案のみ）と **Hydrogen**（コード記述・リポジトリ上のファイル直接編集・バグ修正・テスト実行・`git status` / `git diff` の提示・人間確認後のコミット＆プッシュ）のモデル役割分担に基づき作業を実行する。
  - **GitHub (`tatsukin910-beep`)**: CMA理論ドキュメント（`cma-theory-core`）や Webサイト（`tatsuki-nakamura.com`）の正本履歴保管、差分管理、Issue管理。

### 3. Google AI Studio ＆ Google Cloud (cmd)
- **役割**: デスクトップからの高度なモデル検証、`Source set A〜G` に基づく一次資料照会、および `gcloud` CLI によるホスティング環境へのデプロイ。

### 4. X（`@tatsu97910` / Subscriptions / X Radar）
- **役割**: 対外発信・支援者共有およびトレンド素材の観測チャネル（**外部AIへのタスク委譲・リポジトリ連携は行わない**）。
- **担当業務**:
  - **X Radar → Gemini 最短3ステップ**: X 上のトレンド素材や現場の空気感を観測し、素早く Gemini での思考整理・構造化へつなげる。
  - **対外発信 ＆ Subscriptions**: 研究成果の発信、および研究の裏側や Antigravity との開発プロセスを支援者（購読者）へ共有する。

---

## 3. 基本の連携フロー（観測 → 照会・構造化 → 実装・検証 → 還元）

1. **【観測（X Radar → Gemini 最短3ステップ）】**: X（`@tatsu97910` / Subscriptions / X Radar）でトレンド素材や当事者の声・問いかけを拾い、Gemini へ渡す。
2. **【一次資料照会・境界監査（Gemini ＋ Gemini Notebook / Gemini API）】**: Gemini Notebook（NotebookLM）や Google Drive、または `# Gemini API handoff`（`Source set A〜G` を1つだけ指定）で一次資料の範囲を確認し、CMA理論（5層構造・非診断性・*Experience ≠ Theory*）との整合性を監査する。
3. **【指示書・Issue作成（Gemini）】**: 実装や文書更新が必要なタスクを、Antigravity 向けの明確な実装指示書（または GitHub Issue）として作成する（Gemini はファイルを直接編集しない）。
4. **【計画（Neon）→ 実装・テスト ＆ コミット前差分確認（Hydrogen）】**: Antigravity において、まず **Neon** で対象ファイルのみを確認して変更計画を立案し、計画確定後に **Hydrogen** へ切り替えてローカルでファイルを修正・テストする（単一書き込み原則）。**編集後は自動コミット・プッシュせず、必ず `git status` と `git diff` を提示して人間の確認をとる。**
5. **【コミット・プッシュ ＆ デプロイ（Antigravity ＋ GitHub ＆ cmd）】**: 人間が差分を承認した上で、Antigravity 経由で GitHub にコミット＆プッシュし、必要に応じて `gcloud` を通じて本番環境へ公開する。
6. **【還元（X）】**: 「こんなプロセスで実装・考察が進みました」という裏側を、通常投稿（`@tatsu97910`）や X Subscriptions を通じて発信する。

---

## 4. 安全原則（Hard Rules）

- **単一書き込み原則（Single-Writer Principle）**: リポジトリおよび GitHub への書き込み（ファイル作成・編集・マージ・コミット・プッシュ）は必ず **Antigravity 経由のみに一本化**する。他のAIや別セッションからの直接書き込み・競合を禁止する。
- **コミット前差分確認（Mandatory Diff Review）**: 編集後は自動コミット・プッシュせず、必ず `git status` と `git diff` を提示して人間の確認をとる（AI任せにしない）。
- **ソース汚染防止（Source Isolation）**: API 照会時は [gemini-api-handoff.md](../.agents/skills/ai-research-knowledge-management/references/gemini-api-handoff.md) に従い、`Source set A〜G` から**1つだけ**を指定する。
- **正本の遵守と一次資料・解釈の分離**: CMA理論の正本は `Theory Definition v2.1.1`（DOI: `10.5281/zenodo.24737914`）。事実（原文）、著者の解釈、自身の仮説（CMA枠組み）を分けて記録し、混同させない。
- **支援者への誠実さ**: X（Subscriptions 含む）での発信は、完成品だけでなく「AIとどう思考したか」「理論がどうアップデートされたか」というプロセスそのものを価値として提供する。
- **Working Treeの保全**: 1指示＝1目的＝1コミットを原則とし、作業完了時に `git status` で余計な変更が残らないように整える。

---

## 5. Gemini API（`@google/genai` SDK）接続・受け渡し標準フォーマット（`# Gemini API handoff`）

Windows ローカル環境（Node.js / `@google/genai` SDK / Google AI Studio）から Gemini API に接続して一次資料照会・定義整合チェックを実行する際は、ソース汚染や定義の逸脱を防ぐため、以下の標準フォーマット（`# Gemini API handoff`）を使用する（正本：[gemini-api-handoff.md](../.agents/skills/ai-research-knowledge-management/references/gemini-api-handoff.md)）。

```text
# Gemini API handoff

**Source set**: [A / B / C / D / E / F / G のどれか1つ]
**Task**: [定義確認 / 方法 / 原稿チェック / 事例 / サイト / X / OS]
**Question**:

（ここに聴きたいことを書く。状況を先に一文置いてから、一つの区別や確認を聞く）

**Constraints**:
- Theory Definition v2.1.1（DOI: 10.5281/zenodo.24737914）を正本とする
- Experience ≠ Theory
- 旧版やアーカイブは参照しない
- 数字やDOIはソースにあるものだけ使う

**Output desired**:
- [短い確認 / 引用付き指摘 / 言い換え案 / その他]
```

### 運用ルール
- **API経由の一次資料照会・検証**: Windows ローカル環境（Node.js / `@google/genai` SDK / Google AI Studio）から Gemini API に接続し、`# Gemini API handoff` 形式で `Source set A〜G` を1つだけ指定して一次資料照会・定義整合チェックを実行する。
- **SDK統一と認証情報管理**: 公式 `@google/genai` SDK のみを使用し、旧SDK（`@google/generative-ai`）は使用しない。APIキーは環境変数（`GEMINI_API_KEY`）で管理し、ソースコードやドキュメントへ直書きしない。
- **Source set の単一指定**: 目的に応じて A〜G から1つだけを指定し、`99_ARCHIVE` や未整理フォルダの混入を防ぐ（例：定義確認は原則 `A`）。
- **Question の構造**: いきなり抽象的な定義を問うのではなく、**「状況を先に一文置いてから、一つの区別や確認を聞く」**形式に絞る。
- **Constraints の厳守**: `Theory Definition v2.1.1`（DOI: `10.5281/zenodo.24737914`）正本固定、`Experience ≠ Theory`、旧版・アーカイブ参照禁止、ソース記載外の数字・DOI捏造禁止を毎回明示する。
- **APIコスト・トークン最適化**:
  - ツール定義は一度に全投入せず `defer_loading`（遅延読み込み）を活用する。
  - 固定の理論規範・システム指示（`Theory Definition v2.1.1` / 4,096トークン以上）はプロンプトの最先頭に配置してコンテキストキャッシュを有効化し、2回目以降のAPI呼び出しコストを削減する。

---

## 6. Antigravity（ローカル自律エージェント）基本運用フロー

### モデル使い分け＆トークン節約原則
- **役割分担の徹底**: **Neon** は「計画・設計・変更手順の立案」のみを担当し、具体的なコード記述・ファイル編集・バグ修正・テスト実行・`git` コマンド確認はすべて **Hydrogen** に任せる。
- **パス指定とコンテキスト分離**: リポジトリ全体を読み込ませず、対象ファイルのパスのみ（目安1〜3個）をピンポイントで指定する。サブタスクや別作業へ移る際は、必ず新しい独立したスレッド（小さなコンテキスト）に分ける。
- **思考レベルと入力の最適化**: 単純作業では思考レベル（`thinking_level`）を下げ、画像は低解像度設定、PDFは参照ページのみ切り出し、長い動画はキーフレーム処理を活用する。

### 操作フロー（標準サイクル）
1. **ワークスペースを開く**: 作業対象のリポジトリのみを開く（例: `C:\Users\tatsu\.gemini\antigravity\scratch\cma-theory-core`）。
2. **計画フェーズ（Neon）**: 対象ファイルのパスのみ（目安1〜3個）をピンポイントで指定し、変更計画と差分案の提示のみを行わせる（この段階ではファイルを書き換えない）。
3. **実装フェーズ（Hydrogen）**: 計画確定後にモデルを **Hydrogen** に切り替え、ファイル編集・テスト実行を行う。画面上の差分を確認し、意図と異なる場合は「Reject」で即座に差し戻す。
4. **変更内容の最終検証**: ターミナルで `git status` と `git diff` を実行・提示し、意図しない変更がないか人間が精査する。
5. **コミット・プッシュ（承認と記録）**: 人間側で最終確認した上で、Antigravity 経由でコミットおよびプッシュを実行する。

### Gemini Notebook MCP クイック再接続コマンド（有効期限：1時間）
`401 Unauthorized` / `403 Forbidden` 発生時は、以下の順で再認証・トークン更新を行い、**Antigravity を再起動**する（詳細：[gemini-notebook-mcp.md](./gemini-notebook-mcp.md)）。

```powershell
# 1. トークン更新のみ（ADC が有効な場合）
powershell.exe -NoLogo -NoProfile -ExecutionPolicy Bypass -File "$env:USERPROFILE\.gemini\config\update_notebook_token.ps1"

# 2. ADC 自体が切れている／スコープ再認証が必要な場合
gcloud auth application-default login `
  --client-id-file="$env:USERPROFILE\.gemini\config\client_secret_<YOUR_CLIENT_ID>.apps.googleusercontent.com.json" `
  --scopes="https://www.googleapis.com/auth/cloud-platform,https://www.googleapis.com/auth/notebook"
```

---

## 関連スキル・ドキュメント
- [Source sets (A〜G) 境界定義・Drive構造](../.agents/skills/ai-research-knowledge-management/references/source-sets.md)
- [Gemini API handoff テンプレート正本](../.agents/skills/ai-research-knowledge-management/references/gemini-api-handoff.md)
- 日常窓口スキル：`cma-arrangement`（Gemini 側スキル管理／旧 `cma-spark` から移行）
- [ai-research-knowledge-management](../.agents/skills/ai-research-knowledge-management/SKILL.md)
- [Gemini Notebook MCP 連携・運用手順](./gemini-notebook-mcp.md)
- [repositories.md](./repositories.md)
