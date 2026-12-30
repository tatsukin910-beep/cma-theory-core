# 運用ルール (Version 2.8)

- **更新日**: 2026-12-30
- **対象環境**: Windows デスクトップワークステーション（Googleデスクトップ開発スタック ＋ GitHub ＋ X / note）
- **基本構成**: 本運用ルールは、**恒久的な研究・運用原則（第1〜3節・第6〜7節）** と **環境依存の運用設定（第4〜5節）** を明確に分離して管理する。

---

## 1. 基本方針：Gemini Pro ＋ Antigravity の2本柱体制と4AI役割分担（恒久原則）

複数の対話AIへ開発・リポジトリ操作・設計タスクを分散させると、同一ファイルへの二重コミットや定義のズレが発生する。これを防ぐため、運用中枢は以下の**2本柱**に一本化し、外部・補助AI（GPT・Grok・MUSE）との役割分担と安全境界を明確に定める。

```text
[ 対外発信・観測チャネル ]
  X（@tatsu97910 / Subscriptions / X Radar） / note（tatsu97910）
  ※対外発信・支援者共有・反応観測のみ（AIによるリポジトリ操作や設計タスクは行わない）
    ↓（観測素材・問いかけ）
[ 第1の柱：思考・理論の司令塔・定義保護（Gemini Pro ＋ Gemini Notebook） ]
  Gemini Pro（思考整理、CMA理論・境界監査、Google Drive 一次資料照会、# Gemini API handoff ＆ 実装指示書作成）
    ↕（一次資料照会：Source set A〜G 単一指定 / 任意・本人許可時のみ独立監査AIへ抜粋渡し）
  Gemini Notebook (NotebookLM) / Google Drive / Google AI Studio / Gemini API (@google/genai)
    ↓（明確な実装指示書 / Issue 仕様）
[ 第2の柱：ローカル実装・GitHub管理（Google Antigravity ＋ GitHub / 単一書き込み窓口） ]
  Google Antigravity（唯一の実装・反映主体：Neon＝計画 / Helium＝編集・テスト・git diff 確認・コミット＆プッシュ ※Hydrogen はフォールバック）
    ↕
  GitHub (tatsukin910-beep)（cma-theory-core / tatsuki-nakamura 等の唯一のリポジトリ管理中枢）
    ↓
[ インフラ・デプロイ ]
  Google Cloud / gcloud CLI（Cloudflare Workers 連携含む）
```

### 2本柱の責務

1. **第1の柱：Gemini Pro（メインAI／思考・理論の司令塔・定義保護）**
   - 担当：思考の整理、CMA理論の定義保護（`Theory Definition v2.1.1`・非診断性・*Experience ≠ Theory*・L01–04／L05分離・第5層「身体・記憶の断片化」・順方向／逆方向双方の Level B 仮説境界）の監査、Google Drive および Gemini Notebook（NotebookLM）からの一次資料照会、`# Gemini API handoff` 指示書および Antigravity 向け実装指示書の作成。
   - 安全境界：仮説検証の自動保存を禁止し、定義への組み込み前には必ず本人確認を徹底する。ローカルファイルの直接書き換えは行わず、設計と指示出しに専念する。

2. **第2の柱：Google Antigravity（ローカル実装・GitHub管理）**
   - 担当：Windows ローカル環境（`cma-theory-core` / `tatsuki-nakamura` 等）のファイル編集、差分（`git diff`）確認、テスト実行、GitHub へのコミット＆プッシュ。
   - 特徴：実際のファイル変更・反映とバージョン管理を一手に担う唯一の実装・反映主体。

### 4AI役割分担（補助AIの安全境界）と外部基盤の位置づけ

- **GPT（サブエージェント／writer決定版・独立監査AI・限定投入）**：本人の許可がある場合のみ投入する補助環境（第2節参照）。役割は論文査読・反論・定義解釈・下書き補助のみに限定する。出力は未決定・未反映として扱い、正本・最終記録へ直接反映しない（司令塔・正本管理者・実装主体にはしない）。
- **Grok**：X アルゴリズム調査・投稿の見え方調整のみに限定する（理論設計・正本編集・リポジトリ操作は行わない）。
- **MUSE**：Instagram 等の SNS 投稿のみに限定する（`00_MASTER`・`03_PUBLICATIONS` 非接触）。
- **Google AI Studio / Gemini API（`@google/genai` SDK）**：`Source set A〜G` を指定した一次資料照会・定義整合検証。
- **GitHub（`tatsukin910-beep`）**：理論定義書・スキル・Webサイトコードの唯一のバージョン管理中枢（個人アカウントと理論コアリポジトリ `cma-theory-core` の役割を区別して管理する）。
- **Google Cloud / `gcloud` CLI**：クラウド同期・本番デプロイ（Cloudflare Workers 連携含む）。ローカル実行環境は Antigravity が管理する。
- **X（`@tatsu97910` / Subscriptions / X Radar） / note（`tatsu97910`）**：対外発信と日常の反応観測、支援者へのプロセス共有を行う公開チャネル（外部AIへのタスク委譲やリポジトリ操作は一切行わない）。

---

## 2. 独立監査AI（GPT等）の限定投入と軽量引き継ぎプロトコル（恒久原則）

### 4つの分離原則（外部AI活用時の基本姿勢）

1. **経験は自分のもの**：理論や見立てへの批判は、当事者の経験や存在の否定ではない（*Experience ≠ Theory*）。
2. **理論は更新できるもの**：未解決事項はメモして残し、完璧になるまで止めなくてよい。
3. **AIの回答は検討材料**：Gemini も GPT も「正解（審判）」を下す立場ではない。
4. **最終判断は自分自身**：採用・保留・棄却の最終決定権は常に中村達希本人にある。

### 運用境界と最小権限

- **自己理解と研究監査の分離**：本人の経験・感情・自己理解のクロスチェック（`SELF`）は [ai-diff-self-understanding](../.agents/skills/ai-diff-self-understanding/SKILL.md) で扱う。研究成果物・コード・文献に対する監査（`RESEARCH` / `TECHNICAL` / `LITERATURE`）のみを本節のプロトコルで扱う。
- **最小権限（読み取り・提案専用）**：当面は常時コネクタ連携を行わず、本人が必要な抜粋や `git diff` のみを手動で渡す運用を基本とする。以下の操作は一切許可しない。
  - ローカル正本への直接書き込み、GitHub へのコミット・プッシュ
  - Google Cloud IAM・課金・リソースの変更、Cloudflare への直接デプロイ
  - Zenodo への正式公開操作、認証情報・秘密鍵へのアクセス
- **提案の扱い**：外部AIが生成した修正案・コード・コマンドはすべて「提案」として扱い、本人の承認を経て Antigravity が実行する。
- **実証レベルの境界**：外部AIによる仮想事例テストやAI間の一致は、Level B（内部監査・操作化・順方向／逆方向双方の仮説検証）の参考材料にとどめ、**Level C（外部実証）とはみなさない**。

### 軽量引き継ぎテンプレート（5項目版）

外部AIへ監査を依頼するときは、運用負荷を抑えるため以下の**5項目**のみを渡す。

```markdown
【独立監査依頼（軽量5項目版）】
1. 監査モード：RESEARCH（理論・方法論） / TECHNICAL（コード・差分） / LITERATURE（文献比較）
2. 目的と対象：（対象ファイル名・コミットSHA・参照元の Source set）
3. 固定・保護対象：（変更不可の正本・原則 例：Theory Definition v2.1.1［DOI: 10.5281/zenodo.24737914］、Research Validation Protocol v1.0［DOI: 10.5281/zenodo.25122758］、非診断性）
4. 禁止事項：直接書き込み・推測補完・診断的断定・外部実証との混同を禁止（情報不足は「不明」と明記）
5. 期待する出力：以下の5項目形式で返答すること（最終判断権は本人にある）
```

### 監査結果の返却フォーマット（5項目版）

外部AIからの返答は、Gemini 側で再検討しやすいよう以下の**5項目**で受け取る。

1. **判定**：`OK` / `要修正` / `要設計決定` / `不明`
2. **確認できた事実と対象箇所**：該当ファイル・行・差分など根拠となる事実
3. **指摘内容**：推論・仮説、および反証や代替説明
4. **最小修正案**：最小限の変更案、または本人が確認すべき問い
5. **不明事項・保留事項**：追加検証や設計判断が必要な点

---

## 3. 標準ワークフロー（5ステップ・恒久原則）

1. **観測・メモ化**：日常の気づきや X（X Radar含む）/ note の反応を、事実・感情・仮説に分けて言語化する（窓口：`cma-arrangement`）。
2. **理論照合・API検証（Gemini）**：以下の公開済み正本と照らし合わせ、必要に応じて `Source set A〜G` を指定した `# Gemini API handoff` で一次資料を確認する。
   - `Theory Definition v2.1.1`（DOI: `10.5281/zenodo.24737914` / Concept DOI: `10.5281/zenodo.21876468`）
   - `Research Validation Protocol v1.0`（DOI: `10.5281/zenodo.25122758`）
   - `Official Terminology v1.0.1` および確認済みの `CITATION.cff` 等
   - ※未公開ドラフト（例：`Research Validation Protocol v1.1 Draft`）は公開済み正本と明確に区別して扱う。
   - *（任意・本人許可時のみ）* 重要な理論改訂やコード変更の前に、第2節の軽量5項目版を用いて外部AI（GPT等）の独立監査を挟み、Gemini 側で差分を統合する。
3. **実装指示書の作成（Gemini）**：対象ファイルパスと計画・実装の切り替え手順を明記した短い指示文を Antigravity 向けに作成する。
4. **ローカル編集・差分確認（Antigravity）**：計画→実装の順でローカルファイルを編集し、コミット前に必ず `git status` と `git diff` を提示して承認を得る。
5. **バージョン確定（Antigravity → GitHub ＆ 還元）**：承認後に `main` ブランチへコミット＆プッシュし、必要に応じて `gcloud` で本番環境へ反映する。プロセスや学びは X（通常投稿 / Subscriptions）や note で還元する。

---

## 4. Antigravity 運用・モデル使い分け＆トークン節約プロトコル（環境依存設定）

※本節および第5節は利用中のツール・API仕様に依存する運用設定であり、公式仕様や実測に応じて随時見直す。

### モデル使い分け＆トークン節約原則

1. **計画と実装のモデル分離（Neon → Helium）**
   - **計画フェーズ（Neon）**：要件の整理、変更対象ファイルの特定、実装手順の設計（プランニング）のみを担当させる（この段階ではファイルを編集しない）。
   - **実装フェーズ（Helium）**：計画確定後に **Helium** へ切り替え、具体的なコード記述、ファイル編集、バグ修正、ビルド・テスト実行、`git` コマンド確認をすべて担当させる。思考レベルは **標準 High / 軽微修正 Medium / 必要時 xhigh** を使い分ける（**Hydrogen** はフォールバック扱い）。
   - **Orchestrator 設定（Google AI Pro 環境）**：Orchestrator を使用する場合は **Planner: Neon / Executor: Helium** を標準設定とする。
2. **パス指定とコンテキストの独立化**
   - クォータ消費を抑えるための運用目安として、リポジトリ全体を読み込ませず編集対象ファイルのパスのみ（目安1〜3個）をピンポイントで渡す。
   - 別タスク・別ファイル群へ移る際は、同一スレッドで続けず新しい独立したスレッド（小さなコンテキスト）に分割する。
3. **入力・思考レベルの最適化**
   - 単純な修正・定型作業では思考レベル（`thinking_level` 等の対応パラメータ）を下げ、画像は低解像度設定、PDFは参照ページのみ切り出すなど入力トークンを最小化する。
4. **`/swarm` の運用方針**
   - **ファイル編集・実装は原則オフ**：単一エージェントによる直列実行を維持し、複数ワーカーによる同時編集は行わない。
   - **読み取り専用の調査タスクのみ例外許可**：ファイル書き込みを伴わない読み取り専用の調査タスクに限り、**Helium** ワーカーでの `/swarm` 実行を例外的に許可する。

### 人間向け操作フロー（標準サイクル）

1. **ワークスペースを開く**：作業対象のリポジトリのみを開く（例: `C:\Users\tatsu\.gemini\antigravity\scratch\cma-theory-core`）。
2. **計画フェーズ（Neon）**：対象ファイルのパスのみ（目安1〜3個）をピンポイントで指定し、変更計画と差分案の提示のみを行わせる（この段階ではファイルを書き換えない）。
3. **実装フェーズ（Helium）**：計画確定後にモデルを **Helium**（標準 High / 軽微修正 Medium / 必要時 xhigh、Hydrogen はフォールバック）に切り替え、ファイル編集・テスト実行を行う。画面上の差分を確認し、意図と異なる場合は「Reject」で即座に差し戻す。
4. **変更内容の最終検証**：ターミナルで `git status` と `git diff` を実行・提示し、意図しない変更がないか人間が精査する。
5. **コミット・プッシュ（承認と記録）**：人間側で最終確認した上で、Antigravity 経由でコミットおよびプッシュを実行する。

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

## 5. Gemini API（`@google/genai` SDK）接続・運用ルール（環境依存設定）

Windows ローカル環境（Node.js / `@google/genai` SDK / Google AI Studio）から Gemini API に接続して一次資料照会・定義整合チェックを実行する際は、ソース汚染や定義の逸脱を防ぐため、以下の標準フォーマット（`# Gemini API handoff`）を使用する（正本：[gemini-api-handoff.md](../.agents/skills/ai-research-knowledge-management/references/gemini-api-handoff.md)）。

```text
# Gemini API handoff

**Source set**: [A / B / C / D / E / F / G のどれか1つ]
**Task**: [定義確認 / 方法 / 原稿チェック / 事例 / サイト / X / OS]
**Question**:

（ここに聴きたいことを書く。状況を先に一文置いてから、一つの区別または確認を聞く）

**Constraints**:
- Theory Definition v2.1.1（DOI: 10.5281/zenodo.24737914）を正本とする
- Experience ≠ Theory
- 旧版やアーカイブは参照しない
- 数字やDOIはソースにあるものだけ使う

**Output desired**:
- [短い確認 / 引用付き指摘 / 言い換え案 / その他]
```

### 運用ルール

- **SDK統一と認証情報管理**：公式 `@google/genai` SDK のみを使用し、旧SDK（`@google/generative-ai`）は使用しない。APIキーは環境変数（`GEMINI_API_KEY`）で管理し、ソースコードやドキュメントへ直書きしない。
- **単一ソースセット照会**：`# Gemini API handoff` 形式で `Source set A〜G` から**1つだけ**を指定し、`99_ARCHIVE` や未整理フォルダの混入を防ぐ（例：定義確認は原則 `A`）。
- **Question の構造**：いきなり抽象的な定義を問うのではなく、**「状況を先に一文置いてから、一つの区別や確認を聞く」**形式に絞る。
- **ツールの遅延読み込み（`defer_loading` 等）**：API 呼び出し時は全ツール定義を一括でプロンプトに入れず、対応機能を用いて必要時のみ読み込む。
- **プレフィックスキャッシュの活用**：共通のシステム指示や正本規範（`Theory Definition v2.1.1` 等）をプロンプトの最先頭に固定配置し、API 仕様のキャッシュ最小トークン要件を満たす形でコンテキストキャッシュを活用する。
- **環境依存メモ（`gemini-helium` 利用時）**：API で `gemini-helium` を使う場合は明示キャッシュ非対応のため注意する。また、PDF 入力の既定は `page_image` のみ、同期動画の既定は `auto` となる。

---

## 6. 現行スキル構成との棲み分けマップ（恒久原則）

| スキル名 | 主責務 | 境界・連携ルール |
| :--- | :--- | :--- |
| **`ai-research-knowledge-management`** | デスクトップ運用全体図（v2.8） | Gemini Pro ＋ Antigravity の2本柱サイクル、4AI役割分担と安全境界（GPT / Grok / MUSE）、環境依存設定の統括 |
| **`cma-arrangement`** | 日常窓口・壁打ち・平易化・整形・現場連携 | メニュー提示、思考整理、`handoff` 整形、介護・福祉現場の対話型研修（研究用事例収集とは分離）。旧 `cma-spark-clerk` |
| **`cma-paper-thesis-apa`** | 学術原稿・論文体系化 | APA 7th 準拠の査読論文執筆、Theory Definition 正本・ステータス保守。旧 `cma-academic-manuscript-preparation` |
| **`ai-diff-self-understanding`** | AI間差分分析・自己理解統合（SELF） | Geminiの分析を基準資料とした他AI向け指示書作成と差分統合。ローカル編集・GitHub操作・理論正本改訂は行わない |

※ Google Drive フォルダ整理（`CMA/00_MASTER`〜`99_ARCHIVE` の階層維持）や `Source set A〜G` の境界管理は、独立スキルではなく本アーキテクチャおよび Antigravity / Drive 運用の標準ルールとして扱う（詳細：[source-sets.md](../.agents/skills/ai-research-knowledge-management/references/source-sets.md)）。
※ `cma-x-post-strategy` は現在無効化中のため、現役マップの対象外とする。
※ 研究・技術・文献監査（`RESEARCH` / `TECHNICAL` / `LITERATURE`）の実行頻度が高まった場合は、将来的に独立スキル（例：`cma-independent-audit`）への切り出しを検討する。

---

## 7. 安全原則（Hard Rules）

- **単一書き込み原則（Single-Writer Principle）**：GitHub およびローカルリポジトリへの書き込み（ファイル作成・編集・マージ・コミット・プッシュ）は、必ず Antigravity 経由のみで行う。
- **仮説検証の自動保存禁止・定義組み込み前の本人確認**：Gemini Pro での仮説検証結果は自動保存せず、理論定義へ組み込む前に必ず本人確認を徹底する。
- **外部・補助AIの役割境界と未反映原則**：GPT（サブエージェント／writer決定版）は論文査読・反論・定義解釈・下書き補助のみに限定し、出力は未決定・未反映として正本・最終記録へ直接反映しない。Grok は X アルゴリズム調査・投稿の見え方調整のみ、MUSE は Instagram 等の SNS 投稿のみ（`00_MASTER`・`03_PUBLICATIONS` 非接触）とし、外部AIへの書き込み・デプロイ・公開・認証情報アクセスは一切許可しない。
- **コミット前差分確認（Mandatory Diff Review）**：Antigravity はファイル編集後、自動プッシュせず必ず `git status` と `git diff` を提示する。
- **ソース汚染防止（Source Isolation）**：API 照会および外部AI監査時は、対象となる単一の `Source set` または必要箇所の抜粋のみを渡す。旧版や `99_ARCHIVE` は参照しない。
- **Experience ≠ Theory ＆ 非診断性 ＆ L01–04／L05分離**：当事者経験の記述と理論的定義を混同せず、診断的表現（断定・病理化）を排除し、L01–04 と L05 を明確に分離する。第5層は「身体・記憶の断片化」を正本表記とする。
- **実証レベルの峻別**：順方向・逆方向双方の Level B 仮説境界を守り、AIによる仮想事例テストやAI間の一致を Level C（外部実証）として扱わない。
- **最終決定権の保持**：すべての採用・保留・棄却の最終判断権は、常に中村達希本人にある。
- **支援者への誠実さ**：X（Subscriptions 含む）での発信は、完成品だけでなく「AIとどう思考したか」「理論がどうアップデートされたか」というプロセスそのものを価値として提供する。
- **Working Tree の保全**：1指示＝1目的＝1コミットを原則とし、作業完了時に `git status` で余計な変更が残らないように整える。

---

## 関連スキル・ドキュメント
- [ai-research-knowledge-management](../.agents/skills/ai-research-knowledge-management/SKILL.md)
- [Source sets (A〜G) 境界定義・Drive構造](../.agents/skills/ai-research-knowledge-management/references/source-sets.md)
- [Gemini API handoff テンプレート正本](../.agents/skills/ai-research-knowledge-management/references/gemini-api-handoff.md)
- [ai-diff-self-understanding](../.agents/skills/ai-diff-self-understanding/SKILL.md)
- 日常窓口スキル：`cma-arrangement`（Gemini 側スキル管理／旧 `cma-spark` から移行）
- [Gemini Notebook MCP 連携・運用手順](./gemini-notebook-mcp.md)
- [repositories.md](./repositories.md)
