---
name: ai-research-knowledge-management
description: >-
  Google（Gemini / Gemini Notebook / Antigravity / gcloud）＋ GitHub ＋ X（対外発信・観測チャネル）を連動させた
  デスクトップ完結型の研究・自律開発運用ルール（Version 2.5）。「第1の柱：Gemini ＋ Gemini Notebook（思考・理論の司令塔・一次資料照会）」と
  「第2の柱：Google Antigravity ＋ GitHub（実装・検証・GitHub管理）」の2本柱体制および単一書き込み原則に基づき、
  # Gemini API handoff ブロックの準備、Antigravity（Neon/Hydrogen 分担）+ GitHub + Cloud ワークフローの連携に使用する。
  Theory Definition v2.1.1 の書き換えはここでは行わない。
type: workflow
lifecycle: active
---

# AI連携・デスクトップ自律研究開発スキル (AI Research & Knowledge Management)

- **Version**: 2.5
- **更新日**: 2026-12-02
- **対象環境**: Windows デスクトップワークステーション（Googleデスクトップ開発スタック ＋ GitHub ＋ X）
- **基本方針**: **「第1の柱：Gemini ＋ Gemini Notebook（思考・理論の司令塔）」** と **「第2の柱：Google Antigravity ＋ GitHub（実装・検証・GitHub管理）」** の2本柱体制を中枢とする。一次資料を正本とし、リポジトリおよび GitHub への書き込みは Antigravity 経由のみに一本化（単一書き込み原則）する。X（`@tatsu97910` / Subscriptions / X Radar）は対外発信・支援者共有およびトレンド素材の観測チャネルとしてのみ運用し、外部AIへのタスク委譲・リポジトリ連携は行わない。

本スキルは全体アーキテクチャと運用プロトコルを定義するものであり、`Theory Definition v2.1.1` の改稿は行わない。ソースセットのパッキングは `cma-google-ai-source-sets`、日常の文言整形・handoff変換は `cma-spark` が担う。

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

| 区分・ツール | 役割 | 担当業務・制約事項 |
| :--- | :--- | :--- |
| **第1の柱：Gemini ＋ Gemini Notebook (NotebookLM)** | 思考・理論の司令塔 ＆ 知識参照基盤 | 思考整理、CMA理論（5層構造・非診断性・*Experience ≠ Theory*）の境界監査、Google Drive および Gemini Notebook からの一次資料照会、`# Gemini API handoff` 指示書および Antigravity 向け実装指示書の作成（**ファイルの直接編集は行わない**）。 |
| **第2の柱：Google Antigravity ＋ GitHub (`tatsukin910-beep`)** | 実装・検証・履歴管理（唯一の実働窓口） | **Neon**（計画・設計・変更手順の立案のみ）と **Hydrogen**（コード記述・ファイル編集・バグ修正・テスト実行・`git status` / `git diff` 確認・GitHub へのコミット＆プッシュ）の役割分担で一手に担う唯一の実働エージェント（単一書き込み原則）。 |
| **Google AI Studio / `@google/genai` SDK (Node.js)** | 高度なモデル検証・API照会ターゲット | Windows ローカル環境（Node.js / `@google/genai` SDK / Google AI Studio）から `# Gemini API handoff` に基づき、指定された Source set (A〜G) の範囲内のみで一次資料照会・定義整合チェックを行う。 |
| **X（`@tatsu97910` / Subscriptions / X Radar）** | 対外発信・支援者共有・観測チャネル | 対外発信・研究プロセスの支援者共有、およびトレンド素材の観測チャネル（**X Radar → Gemini 最短3ステップ**）。外部AIへのタスク委譲やリポジトリ連携は行わない。 |
| **Google Cloud / `gcloud` CLI** | インフラ・デプロイ | 確認・コミット済みの変更をデスクトップ（cmd）からクラウド・本番環境へ同期・公開する。 |

---

## 3. 実践ワークフロー（観測 → 照会・構造化 → 実装・検証 → 還元）

1. **【観測（X / X Radar → Gemini 最短3ステップ）】**: X（`@tatsu97910` / Subscriptions / X Radar）でトレンド素材や現場の声・問いかけを観測し、Gemini へ渡す。
2. **【一次資料照会・境界監査（Gemini ＋ Gemini Notebook / Gemini API）】**: Gemini Notebook（NotebookLM）や Google Drive、または `# Gemini API handoff`（正本：`../cma-google-ai-source-sets/references/gemini-api-handoff.md`）で `Source set A〜G` を1つ指定して一次資料を照会し、CMA理論（5層構造・非診断性・*Experience ≠ Theory*）の境界を監査する。
3. **【実装指示書・Issue作成（Gemini）】**: 確認済みの内容を、論文・記事・サイト改修の仕様および Antigravity 向けの曖昧さのない実装指示書（または GitHub Issue）に変換する（Gemini 自身はファイルを直接編集しない）。
4. **【計画（Neon）→ 実装・テスト ＆ コミット前差分確認（Hydrogen）】**: Antigravity において、まず **Neon** で対象ファイルのみを確認して変更計画を立案し、計画確定後に **Hydrogen** へ切り替えてローカルでファイルを編集・テストする。**編集後は自動コミット・プッシュせず、必ず `git status` と `git diff` を提示して人間の確認をとる。**
5. **【コミット・プッシュ ＆ デプロイ（Antigravity ＋ GitHub ＆ cmd）】**: 人間の承認後、Antigravity 経由で GitHub へコミット＆プッシュし、必要に応じて `gcloud` を通じて本番環境へ公開する。
6. **【対外発信・還元（X）】**: 完成品だけでなく「どんなプロセスで実装・考察が進んだか」を X（`@tatsu97910` / Subscriptions）を通じて支援者・読者へ共有する。

---

## 4. 安全原則（Hard Rules）

1. **単一書き込み原則（Single-Writer Principle）**: リポジトリおよび GitHub への書き込み（ファイル作成・編集・マージ・コミット・プッシュ）は、必ず **Antigravity 経由のみに一本化**する。他のAIや別セッションからの直接書き込みを禁止し、競合や履歴汚染を防ぐ。
2. **コミット前差分確認（Mandatory Diff Review）**: ファイル編集後は自動コミット・自動プッシュせず、必ず `git status` と `git diff` を提示して人間の確認・承認をとる。
3. **ソース汚染防止（Source Isolation）**: API 照会時は `cma-google-ai-source-sets/references/gemini-api-handoff.md` に従い、`Source set A〜G` から**1つだけ**を指定する。`CMA/` ツリー全体の丸ごと投入や `99_ARCHIVE` の混入を禁止する。
4. **一次資料と解釈の分離**: 事実（原文）、解釈、仮説（CMA枠組み）を厳格に分けて記録する。正本は `Theory Definition v2.1.1`（Zenodo 固定済み v2.1 DOI: `10.5281/zenodo.24218373`、v2.1.1 自体の DOI は Zenodo New Version 公開後に付与・記載）および GitHub で一元管理する。
5. **CMA 境界監査の徹底**:
   - **非診断性**: CMA を医学的診断・治療・評価尺度として扱わない。
   - **Experience ≠ Theory**: N=1 の個人経験を理論全体の普遍的証明として扱わない。
   - **5層構造の厳守**: 第4層の一次名は **制度的無応答**（許容：制度的無対応）。第5層は **身体・記憶の断片化**（第1〜4層と同型の維持機構ではなく長期的構造的帰結）。第5層からのフィードバックは研究仮説として扱う。
6. **Working Treeの保全**: 1指示＝1目的＝1コミットを原則とし、作業完了時に `git status` で不要な変更が残っていないか確認する。

### Antigravity モデル使い分け＆トークン節約原則
- **役割分担の徹底**: **Neon** は「計画・設計・変更手順の立案」のみを担当し、具体的なコード記述・ファイル編集・バグ修正・テスト実行・`git` コマンド確認はすべて **Hydrogen** に任せる。
- **パス指定とコンテキスト分離**: リポジトリ全体を読み込ませず、対象ファイルのパスのみをピンポイントで指定する。サブタスクや別作業へ移る際は、必ず新しい独立したスレッド（小さなコンテキスト）に分ける。
- **思考レベルと入力の最適化**: 単純作業では思考レベル（`thinking_level`）を下げ、画像は低解像度設定、PDFは参照ページのみ切り出し、長い動画はキーフレーム処理を活用する。

---

## 5. Gemini API（`@google/genai` SDK）接続・受け渡しプロトコル（`# Gemini API handoff`）

Windows ローカル環境（Node.js / `@google/genai` SDK / Google AI Studio）から Gemini API に接続して一次資料照会・定義整合チェックを実行する際は、ソース汚染や定義の逸脱を防ぐため、標準フォーマット `# Gemini API handoff` を使用する。

* **テンプレート正本**: [gemini-api-handoff.md](../cma-google-ai-source-sets/references/gemini-api-handoff.md)
* **必須運用ルール**:
  * **API経由の一次資料照会・検証**: Windows ローカル環境（Node.js / `@google/genai` SDK / Google AI Studio）から Gemini API に接続し、`# Gemini API handoff` 形式で `Source set A〜G` を1つだけ指定して一次資料照会・定義整合チェックを実行する。
  * **Source set の単一指定**: A〜G のいずれか1つだけを指定する（定義確認は原則 `A`）。
  * **Question の構造**: いきなり抽象的な定義を問わず、**「状況を先に一文置いてから、一つの区別や確認を聞く」**形式に絞る。
  * **Constraints の厳守**: `Theory Definition v2.1.1（Zenodo 固定済み v2.1 DOI: 10.5281/zenodo.24218373）を正本とする`、`Experience ≠ Theory`、`旧版やアーカイブは参照しない`、`数字やDOIはソースにあるものだけ使う` を毎回明示する。
  * **APIコスト・トークン最適化**:
    * ツール定義は一度に全投入せず `defer_loading`（遅延読み込み）を活用する。
    * 固定の理論規範・システム指示（`Theory Definition v2.1.1` / 4,096トークン以上）はプロンプトの最先頭に配置してコンテキストキャッシュを有効化し、2回目以降のAPI呼び出しコストを削減する。

---

## 6. 関連スキルとの棲み分け（Relation to Other Skills）

本スキルは他スキルを置き換えるものではなく、各専門スキルへ接続する全体図（オーバービュー）として機能する。

| スキル名 | 役割・責務 | 連携のポイント |
| :--- | :--- | :--- |
| **`ai-research-knowledge-management`** (本スキル) | **デスクトップ運用全体図・グランドデザイン** | Gemini（＋Gemini Notebook）と Antigravity（＋GitHub）の2本柱体制・単一書き込み原則の統括 |
| **`cma-google-ai-source-sets`** | **ソースセット管理 ＆ API Handoff 正本** | Source set A〜G の分類・Drive/NotebookLMパッキング・`references/gemini-api-handoff.md` 管理 |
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
