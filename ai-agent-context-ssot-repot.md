# Kiro / Claude Code / GitHub Copilot 横断コンテキスト管理レポート

- **調査基準日:** 2026-12-02
- **対象:** Kiro / Claude Code / GitHub Copilot
- **主題:** Context Engineering と SSOT（Single Source of Truth）に基づく、AIエージェントのカスタマイズ資産の共通管理
- **成果物:** 現状調査、機能比較、推奨アーキテクチャ、ディレクトリ構成、導入・配布・運用設計、Claude Code向け調査・設計プロンプト

> **調査上の注意**  
> 本レポートは調査基準日時点で参照できた各製品の公式ドキュメントを基準に整理している。各製品は更新頻度が高く、利用可能な機能は IDE / CLI / Web / Cloud Agent などの実行サーフェスやバージョンによって異なる。導入時には、利用する製品バージョンとサーフェスで再検証すること。

---

## 1. 結論

### 1.1 推奨方針

**共通化する対象は「コンテキストの意味・内容・責務」とし、ファイル形式・読み込み方法・実行方法は各エージェントのネイティブ仕様に適応させる。**

Kiro / Claude Code / GitHub Copilot の設定ファイルを1つの形式に無理に統一するのではなく、リポジトリ内に共通の正本（SSOT）を配置し、各エージェントが認識するネイティブな配置・形式へ生成または展開する方式を推奨する。

推奨アーキテクチャは次の3層で構成する。

```text
┌──────────────────────────────────────────────────────────────┐
│ Layer 1: Common Context (SSOT)                                │
│ .ai/                                                         │
│  ├─ instructions/    共通の行動原則・ルール                    │
│  ├─ skills/          Agent Skills 標準に沿った共通Skill         │
│  ├─ agents/          エージェントの役割・責務・指示本文          │
│  ├─ prompts/         再利用可能なタスクプロンプト               │
│  ├─ hooks/           共通スクリプト・イベント処理ロジック        │
│  ├─ mcp/             MCPサーバーの論理カタログ                  │
│  ├─ knowledge/       参照ナレッジ・テンプレート                 │
│  └─ manifest.yaml    共通資産と出力先の対応定義                 │
└────────────────────────────┬─────────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────────┐
│ Layer 2: Adapter / Generator                                 │
│ scripts/context-build/                                        │
│  ├─ normalize   入力・Frontmatter・参照の検証                  │
│  ├─ render      製品ごとの形式へ変換                            │
│  ├─ distribute  ネイティブ配置へ出力                            │
│  └─ validate   差分・欠落・非対応機能を検証                    │
└───────────────┬────────────────┬─────────────────────────────┘
                │                │
        ┌───────▼─────┐  ┌───────▼─────┐  ┌────────▼────────┐
        │ Kiro        │  │ Claude Code │  │ GitHub Copilot  │
        │ .kiro/      │  │ .claude/    │  │ .github/        │
        │ AGENTS.md   │  │ CLAUDE.md   │  │ AGENTS.md       │
        └─────────────┘  └─────────────┘  └─────────────────┘
```

### 1.2 設計判断の要点

| 判断領域 | 推奨 | 理由 |
|---|---|---|
| 正本の保管 | リポジトリ内の `.ai/` | ソースと同じ変更管理・レビュー・履歴管理に載せられる |
| 共通Skill | Agent Skills標準の `SKILL.md` を基本形式に採用 | Kiro / Copilot / Claude Codeで共通部分を移植しやすい。ただし各製品の認識パスは異なる |
| Instructions | 共通本文 + ネイティブ形式の出力 | 読み込み優先順位、パス条件、適用範囲が製品ごとに違う |
| Agents | 共通の役割定義 + ネイティブAgentプロファイル | ツール権限、モデル指定、委譲仕様は同一ではない |
| Prompts | 共通プロンプト本文 + ネイティブ呼び出し形式 | Copilot Prompt Files、Claude Skills/Commands、Kiro Skills等で呼び出しモデルが異なる |
| Hooks | 共通スクリプト + 製品別Hook定義 | イベント名、ペイロード、ブロック動作、サポート面が異なる |
| MCP | 共通カタログ + クライアント別設定生成 | MCP自体は共通プロトコルだが、設定場所・認証・Secrets管理が異なる |
| 生成物 | 各製品の正式な検出パスへ生成 | エージェント側に独自の追加検索パスを要求しない |
| 同期方式 | 初期はローカル生成。複数リポジトリ展開時はバージョン固定配布 | サブモジュールや抽象フレームワークを最初から導入しない |

### 1.3 採用しない方針

- すべての機能を同一YAMLスキーマへ押し込むこと。
- すべてのエージェントのネイティブ設定を廃止すること。
- 変換・同期のたびに人が複数の複製ファイルを手編集すること。
- すべてのナレッジを常時読み込みのInstructionsへ詰め込むこと。
- HookのイベントやAgentの権限を、見かけ上の共通化だけで同じ動作とみなすこと。

---

## 2. 背景と設計目的

複数のAIエージェントを併用すると、同じ開発規約、設計原則、レビュー手順、作業ノウハウを各製品の固有フォーマットに重複定義しやすい。その結果、変更漏れ、記述の不一致、仕様変更への追従コスト、どのファイルが正本か分からない問題が発生する。

本設計の目的は、カスタマイズ資産を「ファイルの集合」ではなく、**AIエージェントが特定のタスクを遂行するために必要な、構造化されたコンテキスト資産**として管理することにある。

### 2.1 達成目標

1. 共通コンテキストの正本をリポジトリ内の一箇所に集約する。
2. 複数のエージェントが同一の意図・ナレッジ・手順を利用できるようにする。
3. 各エージェントのネイティブ機能や固有の強みを損なわない。
4. 共通定義と製品固有定義の責任境界を明確にする。
5. 変換・生成・配布を再現可能にし、手作業による同期漏れを防ぐ。
6. 将来のエージェント追加時に、既存の共通資産を大きく作り直さずに拡張できるようにする。
7. コンテキストの品質を、静的検査だけでなく実際の読み込み・適用テストでも確認する。

### 2.2 用語の整理

| 用語 | 本レポートでの意味 |
|---|---|
| Context | エージェントの判断・行動に利用される指示、ナレッジ、ファイル、ツール情報など |
| Instruction / Steering | セッションまたは対象範囲に継続的に適用する行動原則・制約・プロジェクト情報 |
| Skill | 特定タスクのために必要時に読み込む、手順・参照資料・スクリプトを束ねたパッケージ |
| Agent / Subagent | 特定の役割、指示、使用可能なツール・権限を持つ実行主体または委譲先 |
| Prompt | 特定タスクを開始するための再利用可能な依頼テンプレート |
| Hook | エージェントのライフサイクルやツール操作のイベントで実行される処理 |
| MCP | 外部ツール・データソースをエージェントへ接続するためのプロトコル |
| SSOT | 共通資産について、意図・内容を正本として管理する単一の情報源 |
| Adapter | 正本の内容を各エージェントのネイティブな形式・配置・メタデータへ適応させる仕組み |

---

## 3. Context Engineering の設計原則

### 3.1 コンテキストは適用タイミングで分ける

コンテキストを一律に常時読み込ませるのではなく、読み込みコストと必要性に応じて分離する。

| 層 | 代表資産 | 読み込み方 | 例 |
|---|---|---|---|
| Always-on | 基本原則、作業時の禁止事項、プロジェクト概要 | セッション開始時または常時 | `AGENTS.md`、`CLAUDE.md`、Steering、Copilot Instructions |
| Conditional | パス別規約、特定言語・領域のルール | 対象ファイル・条件に一致した場合 | Kiro `fileMatch`、Claude `.claude/rules/`、Copilot `.instructions.md` |
| On-demand | 専門手順、レビュー方法、デプロイ手順 | 関連タスクでSkillを起動 | `SKILL.md` |
| Explicit invocation | 一回限りのタスク指示 | 利用者が明示的に呼び出す | Prompt file、Command、手動Skill |
| Runtime capability | ツール接続、決定的な自動化 | 実行時に有効化 | MCP、Hooks、Scripts |

**重要:** 参照ファイルをInstructionsからリンクしただけで、その内容が必ずエージェントのコンテキストへ読み込まれるとは限らない。製品ごとのインポート・参照仕様を確認し、意図した読み込みが成立していることを実機で検証する。

### 3.2 ルールと手順を混ぜない

- 「常に守るべき短い原則」はInstructionsへ置く。
- 「特定のタスクをどう進めるか」はSkillへ置く。
- 「誰が何を実行できるか」はAgentのネイティブ権限設定へ置く。
- 「必ず機械的に実施するチェック」はHookまたはCIへ置く。
- 「一度の依頼で使う入力テンプレート」はPromptへ置く。

LLMに自然言語で指示するだけでは、決定的な実行制御・権限管理・外部状態の検証を代替できない。

### 3.3 コンテキストは小さく、具体的で、検証可能にする

Claude Code公式ドキュメントは、`CLAUDE.md` を簡潔に保ち、具体的に検証できる指示を書くことを推奨している。例として「適切にテストする」より「変更後に `npm test` を実行する」のような具体的な記述が挙げられている。また、長い常時読み込み指示はコンテキストコストと遵守率へ影響するため、手順はSkills、対象パス限定のルールはPath-specific Instructionsへ分離する。

同じ原則を3製品すべてに適用する。

### 3.4 Context と Control を区別する

| 要件 | 適した実装 | 自然言語Instructionsだけで保証できるか |
|---|---|---|
| 設計方針を理解させる | Instructions / Steering | できない。遵守はモデル判断に依存 |
| 作業手順を再利用する | Skill | できない。起動・実行の適切性は検証が必要 |
| ファイル編集前に安全性を確認する | Hook / Permission / CI | Instructionsだけでは不十分 |
| コマンド実行を禁止する | ネイティブPermission / Policy | 不十分 |
| IaCの実デプロイ状態を確認する | AWS API / MCP / CLI等の実ツール | 不可能 |
| コード上のデータフローを確定する | ASTベース解析・静的解析 | LLMの読解だけでは確定的でない |
| 外部脆弱性情報の最新性を確認する | 脅威情報API / MCP等 | 学習済み知識だけでは不十分 |

---

## 4. 参考記事の分析：AWS Steering File

### 4.1 参考記事

- [AWS公式ブログ（日本語）: AIを活用した脆弱性検出ハーネス（パート2設定編）— ステアリングファイルで実現する証拠ベースの脆弱性トリアージ](https://aws.amazon.com/jp/blogs/news/configuring-your-ai-vulnerability-harness-part-2-the-steering-file/)
- 英語版: [Configuring your AI vulnerability harness, Part 2: The steering file](https://aws.amazon.com/blogs/security/configuring-your-ai-vulnerability-harness-part-2-the-steering-file/)

日本語記事には、英語版が2026年10月7日に公開された記事の翻訳である旨が記載されている。

### 4.2 今回の設計に応用できる点

1. **判断基準を永続化する**  
   毎回プロンプトで判断方法を説明するのではなく、チーム共通の手法を継続的な指示としてエンコードする。
2. **判断を構造化する**  
   結論だけではなく、証拠、推論、信頼度、検証結果を一定の構造で出力させる。
3. **基準と実行機構を分離する**  
   Steeringは「どう判断するか」を伝える。AST解析、インフラ検証、外部情報照会、PoC実行などの機能そのものを提供するわけではない。
4. **同一内容を複数の仕組みで再利用する**  
   記事ではKiro Steering、Kiro Skill、Claude Code向け `CLAUDE.md` という異なる適用方法が紹介されている。
5. **常時適用とオンデマンドを使い分ける**  
   常に必要な指示はSteering、特定の作業だけで必要な詳細手順はSkillとする。

### 4.3 記事の評価結果から得られる注意点

記事の検証では、Steeringなしの場合、テスト対象の10件の脆弱性を検出した一方で、重大度の判断が直感的で、主張を構造的に検証していなかった。Steering適用時は9件を検出し、信頼度・根拠・データフローの検証を構造化できた一方、テストコード内に意図的に埋め込まれた未使用のハードコード資格情報を見逃したと報告されている。

この結果から、Steeringは判断の一貫性や根拠の明示を改善し得るが、検出漏れをなくす仕組みではないと理解すべきである。記事自身も、プログラム的なTaint Tracking、デプロイ済みインフラのライブ検証、最新脅威情報フィード、実行ベース検証は別途必要と説明している。

### 4.4 本設計への適用

この考え方を、脆弱性トリアージに限らず、設計レビュー、実装、テスト、障害調査、ドキュメント作成などの共通Skillへ展開する。

共通Skillの標準構成には、少なくとも以下を含める。

- 目的・適用条件
- 入力と前提
- 実施手順
- 判断基準
- 禁止事項・例外条件
- 必須の証拠・参照情報
- 出力フォーマット
- 機械的に検証すべき項目
- 関連スクリプト・参照資料

---

## 5. 公式仕様に基づく機能比較

### 5.1 機能・配置先の比較

| 機能 | Kiro | Claude Code | GitHub Copilot |
|---|---|---|---|
| 常時Instructions | `.kiro/steering/`、`AGENTS.md` | `CLAUDE.md`、条件により`AGENTS.md` | `.github/copilot-instructions.md`、`AGENTS.md`等 |
| パス別Instructions | Steeringの`fileMatch`等 | `.claude/rules/`のパス指定 | `.github/instructions/*.instructions.md`の`applyTo` |
| Skills | `.kiro/skills/<name>/SKILL.md` | `.claude/skills/<name>/SKILL.md` | `.github/skills/`、`.claude/skills/`、`.agents/skills/` |
| Agents | `.kiro/agents/` | `.claude/agents/` | `.github/agents/` |
| Prompt / Commands | Skills、手動Steering、Workflows等。機能ごとの確認が必要 | Skillsを推奨。`.claude/commands/`は旧形式として継続動作 | `.github/prompts/*.prompt.md` |
| Hooks | `.kiro/hooks/*.json` | `.claude/settings.json`等でHook定義 | `.github/hooks/*.json`（サーフェス・提供状況に注意） |
| MCP | `.kiro/settings/mcp.json` | `.mcp.json`、ユーザー設定等 | IDE / CLI / Cloudで設定位置が異なる |
| プラグイン／拡張 | Powers等 | Plugins | Extensions等。製品・サーフェスによる |

> ここでの一覧は代表的なプロジェクトスコープの配置先である。ユーザー／組織スコープや追加ディレクトリ、Cloud環境の扱いは各公式ドキュメントを確認すること。

### 5.2 Kiro

| 機能 | 代表的な配置 | 特徴と注意点 |
|---|---|---|
| Steering | `.kiro/steering/` | Markdownによる永続コンテキスト。`always`、`auto`、`fileMatch`、`manual`等の取り込み方式を利用できる。Workspace / Globalのスコープがある |
| AGENTS.md | リポジトリ内、サブディレクトリ等 | Kiroもサポート。公式ドキュメント上、AGENTS.mdにはSteeringの取り込みモードがなく、常時適用される扱い |
| Skills | `.kiro/skills/<name>/SKILL.md` | Agent Skillsオープン標準に準拠。名前・説明による発見後、必要に応じて本文や関連ファイルを読み込む |
| Custom Agents | `.kiro/agents/<name>.json` / `.md` | ツール、権限、モデル、Resources、MCPなどを定義できる。Markdown / JSON形式がある |
| Hooks | `.kiro/hooks/*.json` | Agentイベント等を契機に処理を実行。IDE / CLI / Webで実行可能なトリガーが異なる |
| MCP | `.kiro/settings/mcp.json` | Workspace / Userスコープ。Agent設定、Workspace、Globalで優先順位が存在する |
| Powers | Kiro管理のPower | MCP連携とナレッジ・ワークフローを束ねて動的に利用する機能。共通Skillとは役割を区別する |

**設計上の示唆:** KiroはSteeringとSkillの用途を明確に分けている。共通ルールの常時適用と、タスク時に利用する専門手順を同じ資産として扱わないこと。また、KiroのCustom AgentではResourcesにSteeringやSkillを明示的に追加する設定が必要となるケースがある。

### 5.3 Claude Code

| 機能 | 代表的な配置 | 特徴と注意点 |
|---|---|---|
| Project Instructions | `CLAUDE.md` または `.claude/CLAUDE.md` | セッション開始時に読み込む継続的な指示。`@path`形式で別ファイルをインポートできる |
| AGENTS.md | `AGENTS.md` / `.claude/AGENTS.md` | Claude Code v2.1.277以降で直接読み込みに対応。既定では対象範囲に`CLAUDE.md`が存在するとAGENTS.mdを代わりに読み込まない場合がある |
| Rules | `.claude/rules/` | パス条件を持つルールを分離できる |
| Skills | `.claude/skills/<name>/SKILL.md` | 必要時に本文を読み込む。ScriptsやReferencesを同梱可能。SymlinkされたSkillディレクトリも公式にサポートされる |
| Subagents | `.claude/agents/<name>.md` | 独立したコンテキスト、システム指示、ツールアクセス、権限などを持つ専門Agent |
| Hooks | `.claude/settings.json`等 | Shell、HTTP、MCP Tool、Prompt、AgentベースのHook等。ライフサイクルイベントが豊富 |
| MCP | `.mcp.json`等 | 外部ツールやデータソースとの接続。設定スコープ・認証情報の扱いに注意 |
| Commands | `.claude/commands/` | 旧形式として動作するが、新規の再利用ワークフローではSkillsを優先する方針が公式に示されている |

**設計上の示唆:** Claude Codeでは`CLAUDE.md`を短い永続指示に保ち、手順はSkills、パス依存の規約はRules、決定的な制御はHooks / Permissionsに分ける。AGENTS.mdを共有正本にする場合は、ClaudeのProject instructions設定と`CLAUDE.md`の有無を確認する。必要に応じて`CLAUDE.md`から`@AGENTS.md`を読み込む構成にする。

### 5.4 GitHub Copilot

| 機能 | 代表的な配置 | 特徴と注意点 |
|---|---|---|
| Repository Instructions | `.github/copilot-instructions.md` | リポジトリ全体に適用する指示 |
| Path-specific Instructions | `.github/instructions/*.instructions.md` | `applyTo`により対象パスを指定 |
| Agent Instructions | `AGENTS.md`等 | Copilot Cloud Agent / CLI / 対応IDEなどでサポート範囲が異なる |
| Skills | `.github/skills/`、`.claude/skills/`、`.agents/skills/` | Agent Skills標準に沿った手順・スクリプト・リソースを必要時にロード |
| Prompt Files | `.github/prompts/*.prompt.md` | 手動で起動する再利用可能なプロンプトテンプレート。IDE対応やPublic Preview等の条件に注意 |
| Custom Agents | `.github/agents/` | Markdownで専門Agentを定義。ツール・責務・指示等を構成 |
| Hooks | `.github/hooks/*.json` | エージェントワークフローの特定イベントでShell処理。サポート状態はサーフェス依存で、Feature Matrix確認が必要 |
| MCP | IDE / CLI / Cloud固有の設定 | MCP自体は利用可能だが、設定方法・保存先は環境によって異なる |

**設計上の示唆:** CopilotはRepository Instructions、Path-specific Instructions、Prompt Files、Custom Agents、Agent Skillsを別機能として提供している。Prompt FilesやHooksはクライアント・バージョンによって利用可能範囲が違うため、GitHub.com、Copilot CLI、VS Code等をまとめて「Copilot対応」と判断しないこと。

### 5.5 重要な非対称性

- **同じファイル名でも読み込み条件が同じとは限らない。** 例としてAGENTS.mdは、Kiroでは常時適用の扱い、Claude Codeでは`CLAUDE.md`との関係・Project instructions設定が影響する。
- **Skillsの標準が共通でも、検出パスは共通ではない。** Kiroは`.kiro/skills/`、Claude Codeは`.claude/skills/`、Copilotは複数のSkillパスをサポートする。
- **Agentは共通の人格ファイルではない。** 各製品のツール制限、権限、モデル指定、委譲・実行環境を含むため、ネイティブ定義が必要。
- **Hooksは最も共通化しにくい。** イベント名・ペイロード・戻り値・ブロック制御・サポート環境に差がある。
- **MCPはプロトコル共通、設定運用は個別。** 接続先定義を一元管理できても、認証・秘密情報・設定配置を完全共通化できるとは限らない。

---

## 6. 共通化対象の分類

ここでは次の3分類を用いる。

- **A: 共通化可能** — 内容と構造をほぼ共通化できる。
- **B: 共通定義 + Native Adapter** — 共通の意味・本文は管理できるが、出力形式や機能設定は製品別に変換する。
- **C: 製品固有管理** — 製品の実行環境・権限・イベント等に強く依存し、共通化の効果より制約が大きい。

| 資産 | 分類 | 共通化する範囲 | 個別に残す範囲 |
|---|---|---|---|
| 基本原則・行動規範 | B | 原則の意味・本文・優先順位 | 各製品の読み込み形式・スコープ |
| プロジェクト知識 | A/B | Markdown本文、共通知識の構造 | パス指定・インポート・取り込みモード |
| Skills | B | Agent Skills標準の本文・scripts・references | 各エージェントの検出パス、非標準Frontmatter |
| Agent役割 | B | 役割、目的、責任、判断基準、出力形式 | Tool allowlist、モデル、権限、委譲方式、ネイティブFrontmatter |
| Prompt | B | タスク指示本文、入力・出力の意味 | 呼び出し方、変数構文、ファイル拡張子、UI対応 |
| Hooks | C/B | 共通スクリプト、イベントの抽象目的 | イベント定義・入力変換・ブロック制御・登録形式 |
| MCPカタログ | B | サーバー名、目的、接続仕様の論理定義 | Client別JSON、認証、Secret参照方式 |
| 権限・ポリシー | C | 共通セキュリティ原則 | 各製品のPermission / Policy設定 |
| Knowledge / References | A | Markdown、コード例、テンプレート | 参照パス・取得方式・ロードタイミング |
| 出力形式・評価基準 | A/B | 評価観点、必須項目、共通スキーマ | 各Agent / Skillへの適用方法 |

---

## 7. 推奨ディレクトリ構成

### 7.1 全体構成

```text
repository-root/
├── AGENTS.md                         # 全エージェント共通の最小限の基本指示
├── CLAUDE.md                         # 必要な場合のみ: @AGENTS.md + Claude固有追記
├── .ai/                              # 共通コンテキストのSSOT
│   ├── README.md                     # 運用ガイド
│   ├── manifest.yaml                 # 資産・出力先・変換ルールの管理
│   ├── instructions/
│   │   ├── core.md                   # 共通の行動原則
│   │   ├── engineering.md            # 開発・品質原則
│   │   ├── security.md               # セキュリティ原則
│   │   └── domains/
│   │       ├── backend.md
│   │       └── infrastructure.md
│   ├── skills/
│   │   ├── code-review/
│   │   │   ├── SKILL.md
│   │   │   ├── references/
│   │   │   └── scripts/
│   │   └── architecture-review/
│   │       └── SKILL.md
│   ├── agents/
│   │   ├── architecture-reviewer/
│   │   │   ├── agent.yaml            # 共通Agentメタデータ
│   │   │   └── instructions.md      # 共通指示本文
│   │   └── security-reviewer/
│   │       ├── agent.yaml
│   │       └── instructions.md
│   ├── prompts/
│   │   ├── create-design.prompt.md
│   │   └── review-change.prompt.md
│   ├── hooks/
│   │   ├── scripts/                  # 製品に依存しないスクリプト
│   │   └── adapters/                 # イベント変換・製品別Hook定義
│   ├── mcp/
│   │   ├── catalog.yaml              # 接続先・用途・必要環境変数
│   │   └── adapters/
│   ├── knowledge/
│   │   ├── standards/
│   │   └── templates/
│   └── schemas/                      # Frontmatter / YAML等の検証スキーマ
├── .kiro/                            # Kiroネイティブ出力・固有設定
│   ├── steering/
│   ├── skills/
│   ├── agents/
│   ├── hooks/
│   └── settings/
├── .claude/                          # Claude Codeネイティブ出力・固有設定
│   ├── rules/
│   ├── skills/
│   ├── agents/
│   └── settings.json
├── .github/                          # GitHub Copilotネイティブ出力・固有設定
│   ├── copilot-instructions.md
│   ├── instructions/
│   ├── prompts/
│   ├── skills/
│   ├── agents/
│   └── hooks/
├── scripts/
│   └── context-build/
│       ├── build.ts
│       ├── validate.ts
│       ├── adapters/
│       │   ├── kiro.ts
│       │   ├── claude.ts
│       │   └── copilot.ts
│       └── templates/
└── tests/
    └── context/
        ├── schema.test.ts
        ├── references.test.ts
        ├── generated-files.test.ts
        └── fixtures/
```

### 7.2 正本と生成物の扱い

| ファイル／ディレクトリ | 正本か | 手編集 | 備考 |
|---|---:|---:|---|
| `.ai/**` | Yes | Yes | 共通資産の唯一の正本 |
| `AGENTS.md` | 原則No（生成対象とする場合） | No | 共通の短い入口文書。SSOTに含めて生成するか、`.ai/instructions/core.md`の生成先とする |
| `CLAUDE.md` | No | No（生成時） | 必要なら`@AGENTS.md`とClaude固有差分を生成 |
| `.kiro/**` | 原則No | 固有設定のみ可 | 共通資産由来のファイルは生成物として扱う |
| `.claude/**` | 原則No | 固有設定のみ可 | 共通Skill / Agent / Rulesの生成先 |
| `.github/**` | 原則No | 固有設定のみ可 | Copilot Instructions / Prompt / Agent / Skillsの生成先 |
| `scripts/context-build/**` | Yes | Yes | SSOTを各ネイティブ形式に変換する実装 |

**運用ルール:** 生成対象のファイルには、生成物であることを示すコメントやヘッダーを付与する。生成物を直接編集してはならず、修正は`.ai/`またはAdapterへ反映する。CIで再生成した結果に差分がないことを検証する。

### 7.3 AGENTS.mdの位置付け

`AGENTS.md`は複数エージェントにまたがる共通の入口として活用できる。ただし、各製品の解釈・適用条件が同一とは限らない。

- KiroはAGENTS.mdをサポートするが、Steeringのような取り込みモードを持たず、常時適用の扱いとなる。
- Claude CodeはAGENTS.mdの直接読み込みに対応するが、既定ではプロジェクト階層にCLAUDE.md等が存在するとAGENTS.mdではなくCLAUDE.mdを読む場合がある。Claude CodeのバージョンとProject instructions設定に注意する。
- CopilotはAGENTS.mdをエージェント指示として認識するが、サーフェスごとに対応状況が違う。Repository-wide Instructionsと同じ挙動とはみなさない。

したがって、`AGENTS.md`は**短く、エージェント共通である必要がある最低限の作業原則**に限定する。細かなパス別ルールや大量のナレッジをここへ集約しない。

---

## 8. SSOT実現方式の比較

### 8.1 比較表

| 方式 | SSOT性 | 導入容易性 | OS互換性 | ネイティブ仕様追従 | CI/CD適合 | 評価 |
|---|---|---|---|---|---|---|
| シンボリックリンク | 高い | 中 | Windows設定・Git設定に注意 | 各製品の検出・Symlink対応に依存 | 中 | 特定資産で補助的に利用 |
| ハードリンク | 高い | 低〜中 | ボリューム等の制約あり | 生成物の場所が分かりにくい | 低〜中 | 原則不採用 |
| 手動コピー | 低い | 高い | 高い | 手動管理 | 低い | 不採用 |
| スクリプトによるコピー生成 | 高い（正本に対して） | 中 | 高い | Adapterで対応可能 | 高い | **推奨** |
| テンプレート生成 | 高い | 中〜高 | 高い | Frontmatter等を柔軟に変換 | 高い | 推奨方式の実装手段 |
| 共通ファイル直接参照 | 条件付き | 中 | パス参照可否に依存 | 製品差が大きい | 中 | 製品が正式に対応する場合のみ |
| Git Submodule | 高い（別Repo正本） | 中 | 高い | 出力先は別途必要 | 中 | 複数Repo展開で候補 |
| Git Subtree | 同期運用次第 | 中 | 高い | 出力先は別途必要 | 中〜高 | 複数Repo展開で候補 |

### 8.2 推奨：コピー生成 + 検証

最初の導入では、`.ai/`を正本とし、Generatorが各製品の公式ディスカバリーパスへ生成する方式を推奨する。

理由:

1. OSやGit設定によるSymlinkの差異を避けられる。
2. Kiro / Claude / Copilotそれぞれのファイル形式・Frontmatterを生成時に適用できる。
3. 各製品の実行環境が`.ai/`を直接理解する必要がない。
4. 生成物をGit管理すれば、Clone直後から利用できる。
5. CIで生成差分を検査できる。

コピー生成は、生成先ファイルが独立した正本になることを意味しない。**編集可能な正本は`.ai/`のみとし、ネイティブ側ファイルは生成物と定義する**ことでSSOTを保つ。

### 8.3 Symlinkを使う場合

Claude CodeはSkillディレクトリのSymlinkを公式にサポートしている。ただし、全製品・全実行サーフェスで同じ挙動が保証されるわけではない。また、Windows環境やGitの`core.symlinks`設定により、チェックアウト結果が異なることがある。

よって、Symlinkは利用環境を限定できる場合の最適化手段とし、クロスプラットフォームの標準配布方式にはしない。

---

## 9. 資産別の具体設計

### 9.1 Instructions / Steering

共通定義には次のメタデータを持たせる。

```yaml
id: engineering-core
title: Engineering Core Principles
scope: repository
loading: always
applies_to:
  - all
priority: 100
content: instructions/engineering-core.md
```

Adapterで各製品の形式へ変換する。

| 共通設定 | Kiro | Claude Code | Copilot |
|---|---|---|---|
| 常時 | Steering `inclusion: always`等、またはAGENTS.md | CLAUDE.md / AGENTS.md / `.claude/rules/` | `.github/copilot-instructions.md` / AGENTS.md |
| 対象パス | Steering `fileMatch` | `.claude/rules`のpaths | `.instructions.md`の`applyTo` |
| 手動適用 | Steering `manual` | Skill / 手動Prompt | Prompt file / Skill |

**注意:** 自動生成される同一本文が各製品で同じ優先度・読み込み順になる保証はない。競合する重複指示を避け、対象製品の設定画面・CLI・ログで実際のロードを確認する。

### 9.2 Skills

SkillsはAgent Skillsオープン標準を共通形式の中心に据える。

```text
.ai/skills/<skill-name>/
├── SKILL.md
├── references/
├── scripts/
└── assets/
```

標準化する要素:

- `name`：Skill名
- `description`：Skillの用途・起動条件を具体的に示す
- `SKILL.md`本文：手順、判断基準、入力、出力
- `scripts/`：必要な場合の決定的処理
- `references/`：オンデマンドで参照する資料
- `assets/`：テンプレート等

推奨する共通Frontmatterの最小形:

```yaml
---
name: code-review
description: Review code changes for correctness, security, maintainability, and test coverage. Use when reviewing a diff or preparing a pull request.
---
```

FrontmatterはYAMLとして構文検証し、製品固有の追加フィールドは共通定義へ混在させずAdapterで扱う。

共通SKILL.mdにはAgent Skills標準と各製品が共通に扱える範囲を記載する。Claude固有の`allowed-tools`等、Kiro CLI固有の引数置換、Copilot固有のメタデータを追加する必要がある場合は、共通本文へ混在させずAdapterまたは製品固有拡張へ分離する。

生成先:

```text
.kiro/skills/<skill-name>/SKILL.md
.claude/skills/<skill-name>/SKILL.md
.github/skills/<skill-name>/SKILL.md
```

Copilotは`.claude/skills/`や`.agents/skills/`も認識するが、Kiro・Claude Codeの標準配置との対称性と責務の明瞭さから、各製品の正式な標準ディレクトリへ生成する。

### 9.3 Agents / Subagents

共通Agent定義は「役割と指示本文」を管理するためのものであり、実行権限を完全に統一するものではない。

```yaml
id: architecture-reviewer
name: Architecture Reviewer
description: Review architecture proposals for quality attributes, trade-offs, risks, and operational fit.
role: reviewer
instructions: instructions.md
capabilities:
  - read_repository
  - search_documentation
  - inspect_dependencies
constraints:
  - no_production_changes
  - no_secret_access
output:
  format: structured_markdown
native:
  kiro:
    tools: [read, web]
  claude:
    tools: [Read, Grep, Glob, WebSearch]
  copilot:
    # Copilotで利用可能なツール・権限は実行環境に合わせて明示する
    tools: [read]
```

この例の`capabilities`は共通の意図を表す論理名であり、各製品のTool名に自動的に同義変換できることを意味しない。`native`の値は検証済みマッピングだけを使い、未対応機能はエラーまたは警告として扱う。

生成先:

- Kiro: `.kiro/agents/<name>.md`または`.json`
- Claude Code: `.claude/agents/<name>.md`
- Copilot: `.github/agents/<name>.agent.md`または公式に認識される形式

### 9.4 Prompts / Commands

Promptは次のように管理する。

```text
.ai/prompts/<prompt-id>/
├── prompt.md
├── inputs.yaml
└── references/
```

共通Promptのメタデータ例:

```yaml
id: architecture-design
name: Architecture Design
purpose: Produce an evidence-based architecture proposal.
inputs:
  - name: objective
    required: true
  - name: constraints
    required: false
outputs:
  - decision
  - alternatives
  - tradeoffs
  - risks
```

ネイティブ生成先・呼び出し:

- Copilot: `.github/prompts/<name>.prompt.md`
- Claude Code: 再利用可能なワークフローであればSkill化を優先。単純な旧Command資産との互換は必要に応じて維持
- Kiro: Skill、manual Steering、Workflow等、要求する起動方法に最も合うネイティブ機能へ変換

共通Promptの変数構文と、ネイティブPromptの変数構文を混在させない。入力値の置換はAdapterで変換し、未対応の変数や参照ファイルは検証で検出する。

### 9.5 Hooks

Hookは共通の「目的」と「処理スクリプト」を再利用し、イベント登録は個別にする。

```text
.ai/hooks/
├── scripts/
│   ├── validate-generated-files.sh
│   └── check-sensitive-files.ts
└── adapters/
    ├── kiro/
    ├── claude/
    └── copilot/
```

各アダプターの責務:

1. 製品イベントを受け取る。
2. イベントペイロードを共通入力に正規化する。
3. 共通スクリプトを呼び出す。
4. 結果を製品固有の戻り値・ブロック制御へ変換する。
5. タイムアウト・失敗時の挙動を製品仕様に合わせて定義する。

すべてのイベントを抽象化しない。共通の業務ロジックが存在するイベントだけを共有する。編集前のアクセス制御など、誤動作が重大なHookは製品固有の権限機構も併用し、Hookに単独でセキュリティ境界を担わせない。

### 9.6 MCP

MCPはプロトコルを共通利用し、接続定義をカタログ化する。

```yaml
servers:
  aws-docs:
    purpose: Search and retrieve official AWS documentation.
    transport: stdio
    command: uvx
    args: ["mcp-server-aws-docs"]
    environment:
      AWS_PROFILE: "${AWS_PROFILE}"
    secrets: []
    enabled_for:
      - kiro
      - claude
      - copilot
```

実際のコマンド・引数・認証仕様は対象MCPサーバーの公式情報を確認して記載すること。上記は形式例であり、特定サーバーが存在・稼働することを保証するものではない。

- Secrets、API Key、TokenはGit管理しない。
- リポジトリに保存するのは非機密の接続情報・環境変数名までとする。
- 各製品向け設定ファイルはローカル生成または環境変数注入で用意する。
- 読み取り専用・書き込み可能など、接続先の権限を明示する。
- 企業データへ接続するMCPは、利用承認・ログ・データ持ち出し・最小権限を確認する。

---

## 10. 生成・検証基盤

### 10.1 Generatorの責務

Generatorは共通資産を「そのままコピー」するだけでなく、各製品の形式に変換する。

```text
.ai/manifest.yaml
       │
       ▼
  Schema Validation
       │
       ▼
  Dependency Resolution
       │
       ▼
  Native Adapter
   ├── Kiro Adapter
   ├── Claude Adapter
   └── Copilot Adapter
       │
       ▼
  Generated Files
       │
       ▼
  Output Validation / Diff Check
```

### 10.2 必須要件

- **Idempotent:** 同じ入力から同じ出力を生成する。
- **Deterministic:** 時刻・乱数・ローカル環境に依存しない。
- **Fail-fast:** 未対応メタデータや不正な参照を検出したら失敗させる。
- **Traceable:** 生成元のSSOTファイルと生成先を対応付ける。
- **Non-destructive:** 手動管理ファイルを意図せず上書きしない。
- **Diffable:** 生成結果をGit差分で確認できる。
- **Versioned:** Adapterの仕様バージョンと対応する製品機能を記録する。

### 10.3 品質検証

| テスト | 検証内容 | 期待結果 |
|---|---|---|
| Schema validation | YAML / Frontmatter / 必須項目 | 不正入力を検出 |
| Naming validation | Skill / Agent名、予約語・形式 | 製品の命名制約に適合 |
| Reference validation | 相対パス、参照資料、スクリプト | 存在しない参照がない |
| Duplicate detection | 同一ID・名前の重複 | 重複がない |
| Adapter validation | 変換先・非対応機能 | 未対応を明示 |
| Build idempotence | 同一入力で2回生成 | 差分がない |
| Generated diff | 正本と生成物の差分 | CIで差分があれば失敗 |
| Load test | 各Agentで設定が読み込まれるか | 公式UI / CLIで確認できる |
| Behavior test | Skill起動、期待する手順・出力 | 定義した評価基準を満たす |
| Security test | Secret混入、危険なHook権限 | 機密情報・過剰権限がない |

### 10.4 Behavior Testの考え方

ファイルが正しい位置に存在していても、モデルが期待したように利用するとは限らない。そこでSkillごとに最小の評価ケースを定義する。

例：`code-review` Skillの場合

- Skillを起動すべき代表プロンプトで起動される。
- 無関係なプロンプトでは過剰に起動しない。
- 指摘にはファイル・行・根拠が含まれる。
- 事実と推測を分離する。
- 修正を勝手に実行しない（レビュー専用の場合）。
- 同じ入力に対して最低限必須の出力構造を満たす。

モデル出力は確率的であるため、Behavior Testは完全一致ではなく、必須条件・禁止条件・評価基準を使って判定する。

---

## 11. 導入・展開方式

### 11.1 単一リポジトリでの導入

1. `.ai/`を作成し、共通指示とSkillを最小限で定義する。
2. `AGENTS.md`等の共通入口を作る。
3. Generatorで各製品のネイティブ形式を生成する。
4. 各製品のUI / CLIで読み込み状態を確認する。
5. Skill起動・Agent選択・Hook発火を最小テストする。
6. CIにSchema / Reference / Generated Diff検証を追加する。
7. 正本の変更はレビューを経てマージする。

### 11.2 複数リポジトリへの展開方式

| 方式 | 適する状況 | 課題 | 評価 |
|---|---|---|---|
| Git Submodule | 共通資産を独立Repoとして参照し、更新タイミングを明示制御したい | clone / update / CIでの扱い、サブモジュール理解が必要 | 選択肢 |
| Git Subtree | 共通資産を各Repoへ取り込み、利用側の通常のGit操作を維持したい | upstreamとの同期運用が必要 | 選択肢 |
| バージョン付き配布物 | 共通資産をリリース単位で配布し、利用側で固定したい | パッケージ化・配布手順が必要 | **拡大時の推奨候補** |
| Template Repository | 新規Repoの初期導入 | 既存Repoへの継続更新に向かない | 初期雛形用 |
| 手動コピー | ごく小規模な試行 | SSOTが崩れやすい | 不採用 |

初期段階は単一Repo内の`.ai/`とGeneratorで開始する。複数Repoへ展開する段階で、共通資産を独立したリポジトリに切り出し、タグ付きのバージョン配布またはSubtreeを選択する。

### 11.3 バージョニング

- 共通コンテキストのリリース番号を持つ。
- Adapterのバージョンと対応する製品仕様を記録する。
- 互換性を壊すFrontmatter・メタデータ変更はBreaking Changeとして扱う。
- 各プロジェクトは使用する共通資産のバージョンを固定する。
- 変更内容、影響するSkill / Agent / Prompt、移行方法をRelease Notesへ記載する。
- 問題が起きた際に、直前のバージョンへ戻せるようにする。

### 11.4 ガバナンス

| 項目 | ルール |
|---|---|
| 正本の変更 | `.ai/`のソースを変更し、生成物を再生成する |
| 生成物の直接編集 | 原則禁止。例外は製品固有資産として別領域で管理 |
| 新規共通化 | 2つ以上の製品・プロジェクトで再利用する価値を確認する |
| Skill追加 | 明確な起動条件、目的、入力、出力、評価ケースを必須とする |
| Agent追加 | 権限・ツール・責任範囲をレビューする |
| Hook追加 | 副作用、失敗時の挙動、タイムアウト、権限をレビューする |
| MCP追加 | 接続先の信頼性、認証、データ分類、最小権限をレビューする |
| 廃止 | 使用状況・代替手段・移行期限を記録し、一定期間後に削除する |

---

## 12. リスクと対策

| リスク | 影響 | 対策 |
|---|---|---|
| 共通化し過ぎる | 製品固有機能が使えず、最低公倍数になる | 共通本文とネイティブ定義を分離する |
| 製品の仕様変更 | 生成先やFrontmatterが無効化 | Adapterごとに対応バージョンを記録し、定期的に公式仕様確認 |
| 指示の競合 | Agentの判断が不安定になる | 優先順位を定義し、重複・矛盾をCIで検出 |
| コンテキスト過多 | 応答品質・速度が低下 | Always-onを最小限にし、Skill / Referencesへ分離 |
| Skillの過剰発火／未発火 | 不要なコンテキスト消費、手順漏れ | Descriptionを具体化し、Behavior Testを実施 |
| 生成ファイルの手編集 | 正本との不整合 | 生成ヘッダー、CI差分検証、編集禁止ルール |
| Hookの副作用 | 不正な変更・処理停止 | 最小権限、タイムアウト、dry-run、失敗時動作を定義 |
| MCPの資格情報漏えい | 外部データ流出・不正操作 | Secretをコミットしない、最小権限、利用承認・監査 |
| 実行サーフェス差異 | IDEでは動くがCloudでは動かない | Surface単位のサポートマトリクスとE2E確認 |
| 同名Agent / Skill | 意図しない定義の選択 | ID一意性検証、名前空間ルール |

---

## 13. 実装ロードマップ

### Phase 0: 仕様確認・スコープ固定

- Kiro / Claude Code / Copilotの利用サーフェスを確定する。
- 使用する製品バージョンを記録する。
- 各製品の公式仕様を再確認する。
- まず共通化する資産をInstructionsとSkillsに限定する。

**完了条件:** 機能比較表、採用する設定パス、非対応項目が確定している。

### Phase 1: 最小SSOT

- `.ai/`と`manifest.yaml`を作成する。
- 共通Instructionsを1〜3ファイル作成する。
- 共通Skillを1つ作成する。
- AGENTS.md / CLAUDE.md / Copilot Instructions等へ展開する。

**完了条件:** 3製品で共通指示とSkillが読み込まれ、最小のBehavior Testに合格する。

### Phase 2: Generator / Validation

- Schema Validationを実装する。
- Kiro / Claude / Copilot Adapterを作成する。
- 生成先ファイルのヘッダーとマッピングを整備する。
- 冪等性・参照検証・差分検証を追加する。

**完了条件:** `build`を複数回実行しても生成差分が発生せず、CIでドリフトを検出できる。

### Phase 3: Agents / Prompts / Hooks / MCP

- 共通Agent役割定義を導入する。
- Promptの共通本文と各製品の起動形式を分離する。
- Hookは共通スクリプトと個別イベントアダプターで実装する。
- MCPカタログと設定生成を追加する。

**完了条件:** 非対応機能が明示され、ネイティブ機能を含むテストが通る。

### Phase 4: 複数Repo展開・Governance

- 共通資産リポジトリを必要に応じて独立させる。
- バージョン付き配布物 / Subtree等を比較・採用する。
- 更新通知・移行・ロールバック手順を整備する。
- 利用状況とSkill品質を定期的にレビューする。

**完了条件:** 利用側Repoがバージョンを固定して導入でき、共通資産の更新とロールバックを再現できる。

---

## 14. 最終推奨事項

1. **まずInstructionsとSkillsを共通化する。** もっとも再利用価値が高く、Agent Skills標準を使えば3製品を横断しやすい。
2. **常時指示を小さく保つ。** 長い作業手順やドメイン知識を常時読み込みへ置かず、Skills / Referencesに分離する。
3. **ネイティブ設定の出力を許容する。** SSOTはファイルが1つだけ存在することではなく、意図と内容を一元的に管理することと定義する。
4. **Agent / Hooks / MCPの権限は個別検証する。** 共通化を理由に権限・イベントの同等性を仮定しない。
5. **生成と検証を自動化する。** 生成物の手編集を禁止し、CIでドリフトを検知する。
6. **段階的に導入する。** 最初から汎用変換フレームワークを構築せず、最初のSkillを3製品で実際に動作させた後にGeneratorを拡張する。

---

# 付録A：Claude Code向け調査・設計プロンプト

以下は、Claude Codeへ投入するための完成版プロンプトである。Claude Codeが対象リポジトリの状態を調査し、公式仕様を確認したうえで、実装着手前の設計レポートを作成するように指示する。

```text
# Role

あなたは、Context Engineering、AI Agent Architecture、Developer Experience（DevEx）、Knowledge Management、Software Architectureに精通したシニアアーキテクトです。

複数のAIコーディングエージェントで利用するコンテキスト資産を、SSOT（Single Source of Truth）の原則に基づいて設計・管理・展開することがミッションです。

単なる設定ファイルの共通化ではなく、各AIエージェントの特性を活かしながら、コンテキストの再利用性、保守性、一貫性、拡張性を最大化するアーキテクチャを設計してください。

# 1. Background and Objective

## 1.1 背景

現在、複数のAIコーディングエージェントを併用するにあたり、それぞれが独自のカスタマイズ機能とディレクトリ構成を持っています。

対象とするAIエージェントは以下の3つです。
- Kiro
- Claude Code
- GitHub Copilot

各エージェントには、以下のようなカスタマイズ機能が存在します。
- Instructions / Steering
- Skills
- Agents / Subagents
- Commands / Custom Prompts
- Hooks
- MCP Servers / Tool Integrations
- その他、各エージェント固有のカスタマイズ機能

これらを個別に管理すると、同一のルールやナレッジが重複し、変更時の同期漏れ、定義の不整合、保守コストの増加が発生します。

## 1.2 目的

SSOTの原則に基づき、各AIエージェントのカスタマイズ資産を可能な限り共通化するアーキテクチャを設計してください。

実現したい状態は以下のとおりです。
1. コンテキスト資産の定義・管理場所を一元化する。
2. 各AIエージェントから共通資産を利用できるようにする。
3. 各AIエージェント固有の機能・仕様を損なわない。
4. 共通定義とエージェント固有定義の責任境界を明確にする。
5. 新しいAIエージェントが追加されても、既存資産を大幅に変更せずに拡張できる。
6. コンテキスト資産の変更・検証・配布を再現可能なプロセスにする。

# 2. Design Principles

## 2.1 SSOT
- 共通コンテキストの正本は1箇所で管理する。
- 同一のルール・ナレッジを複数箇所に重複定義しない。
- 各エージェント向けのファイルは、原則として正本から生成または参照する。
- 生成物と正本の責任境界を明確にする。
- エージェント固有の設定は、共通資産に無理に取り込まない。

## 2.2 Context Engineering
コンテキストを単なるMarkdownファイルの集合として扱わないでください。以下の観点でコンテキストを設計してください。
- 情報の構造化
- 情報の粒度と責務分離
- コンテキストの優先順位
- コンテキストの適用範囲
- 常時読み込みとオンデマンド読み込みの使い分け
- コンテキストウィンドウの効率的な利用
- 情報の検索性・発見性
- コンテキスト間の依存関係
- 更新・バージョン管理
- AIによる誤解や解釈のばらつきの抑制

特に、常時読み込むInstructions / Steeringと、必要なときに読み込むSkills / Knowledgeの設計を区別してください。

## 2.3 Native First
- 各AIエージェントのネイティブ機能を優先的に活用する。
- 共通化のために、各エージェントの優れた機能を制限しない。
- 共通化できるものと、個別実装すべきものを明確に分類する。
- 共通フォーマットへの変換が必要な場合、その変換による情報損失や機能制約を評価する。

## 2.4 Simplicity
- 過度な抽象化や独自フレームワークの構築を避ける。
- 必要以上に複雑な変換・ビルド・配布機構を導入しない。
- シンボリックリンク、ファイルコピー、テンプレート生成、スクリプト生成などを比較する。
- 運用コストを含めて最適な方式を選択する。

# 3. Reference Materials

以下の記事を重要な参考資料として扱ってください。

AWS公式ブログ（日本語）:
https://aws.amazon.com/jp/blogs/news/configuring-your-ai-vulnerability-harness-part-2-the-steering-file/

英語版:
https://aws.amazon.com/blogs/security/configuring-your-ai-vulnerability-harness-part-2-the-steering-file/

記事から特に以下の設計思想を抽出し、本設計に適用できるか検討してください。
1. Steering FileによるAIの行動・判断基準の標準化
2. プロンプトによる一時的な指示と、永続的なコンテキスト設定の違い
3. 証拠に基づく判断と構造的な検証
4. 常時読み込みとオンデマンド読み込みの使い分け
5. Kiro、Claude Codeなど複数のAIエージェントに対する同一コンテキストの適用
6. SteeringとSkillの役割分担
7. コンテキストファイルだけでは代替できない機能・仕組みの明確化

記事の内容をそのまま踏襲するのではなく、今回の共通化アーキテクチャに適用できる設計原則を抽出してください。
記事に記載された内容と現在の各製品仕様を混同しないでください。

# 4. Investigation Scope

設計に入る前に、対象となる各AIエージェントの仕様を調査してください。

## 4.1 対象機能

以下の機能について、各エージェントの仕様を比較してください。
- Instructions / Steering: 常時読み込み、適用条件、階層構造
- Skills: 定義方法、呼び出し条件、再利用方法
- Agents: 定義方法、役割分担、委譲、参照可能なリソース
- Commands / Prompts: 定義方法、実行方法
- Hooks: イベント、実行条件、実装方法
- MCP: サーバー定義、共有方法、設定管理
- その他: 各製品固有の有用な拡張機能

## 4.2 ディレクトリ構成

各エージェントの公式仕様に基づき、以下を調査してください。
- プロジェクト単位の設定ディレクトリ
- ユーザー単位の設定ディレクトリ
- 設定ファイルの標準名称
- サブディレクトリの構造
- ファイルの読み込み規則
- ファイル間の参照・依存関係
- 優先順位と上書きルール
- Git管理への適合性
- 他のエージェントとの互換性

特に以下を確認してください。
- 各エージェントのディレクトリ構造を統一する必要があるか。
- 共通の正本から各エージェントのディレクトリに展開する方式が適切か。
- シンボリックリンクによる共通化が可能か。
- ネイティブ形式への変換が必要か。
- エージェント固有の機能をどのように拡張するか。

## 4.3 情報源と調査ルール

情報源は以下の優先順位で使用してください。
1. 各製品の公式ドキュメント
2. 各製品の公式GitHubリポジトリ
3. AWS、Anthropic、GitHubなどの公式技術ブログ
4. 信頼性の高い技術者・研究者による技術記事
5. その他の技術コミュニティ

各仕様について、参照元URL、情報源の種別、確認日を記載してください。
公式仕様で確認できない事項は推測で補完せず、「未確認」としてください。
Preview、GA、IDE/CLI/Web/Cloudのサポート差、バージョン条件を区別してください。

# 5. Architecture Design

調査結果を踏まえて、具体的な共通化アーキテクチャを設計してください。

## 5.1 共通化対象の分類

すべてのカスタマイズ機能を次の3種類に分類してください。
- A: 共通化可能
- B: 共通定義を持ち、エージェント固有の形式に変換する必要がある
- C: エージェント固有の機能として個別管理する必要がある

分類の根拠、制約、変換時の情報損失を明記してください。

## 5.2 ディレクトリ構成

Gitリポジトリ内における推奨ディレクトリ構成を設計してください。
以下の責務を分離してください。
- 共通コンテキストの正本
- 共通Skills
- 共通Agents
- 共通Instructions / Steering
- 共通Commands / Prompts
- 共通Hooks
- 共通MCP定義
- エージェント固有設定
- 変換・生成スクリプト
- バリデーション・テスト
- 配布・導入関連ファイル
- ドキュメント

ディレクトリ構成は具体的なツリー形式で示し、各ディレクトリ・ファイルの責務、配置理由、管理対象を説明してください。

## 5.3 SSOTの実現方式

以下の方式を比較してください。
- シンボリックリンク
- ハードリンク
- ファイルコピー
- テンプレート・コード生成
- 共通ファイルの直接参照
- アダプターによる形式変換
- その他、合理的な方式

比較項目:
- SSOTの実現性
- 各エージェントとの互換性
- 導入容易性
- 保守性
- 拡張性
- OS依存性
- Git管理との相性
- CI/CDとの親和性
- デバッグ容易性
- 情報損失の有無

メリット・デメリットを整理し、推奨方式を選定してください。複数方式を組み合わせる場合は、その理由と適用範囲を明確にしてください。

## 5.4 共通定義と固有定義の境界

以下を明確にしてください。
- 共通の振る舞い・知識・ルール
- エージェント固有のメタデータ
- エージェント固有の実行設定
- エージェント固有のツール連携
- 共通資産を利用するためのアダプター
- 共通定義と個別定義が競合した場合の優先順位

# 6. Implementation Design

## 6.1 導入方式

以下を定義してください。
- 初期セットアップ方法
- リポジトリへの導入方法
- 各AIエージェントの設定方法
- 共通資産の参照・展開方法
- エージェント追加時の手順
- ローカル環境での利用方法
- CI/CDでの自動検証方法

## 6.2 生成・変換処理

必要に応じて、共通定義から各エージェントのネイティブ形式を生成する仕組みを設計してください。
以下を検討してください。
- 生成対象
- 変換ルール
- メタデータのマッピング
- 非対応機能の扱い
- 生成物の管理方法
- 生成結果の差分検知
- 生成処理の冪等性
- エラー処理

共通化によってエージェント固有の機能が失われる場合は、その制約を明示してください。

## 6.3 品質保証

共通化されたコンテキスト資産の品質を担保する仕組みを定義してください。
- Markdownの構文チェック
- YAML Frontmatterの検証
- 必須メタデータの検証
- ファイル間の参照整合性
- 重複定義の検知
- 生成物と正本の整合性
- 各エージェントでの読み込み確認
- コンテキストの適用確認
- 回帰テスト

ファイルが存在することだけでなく、AIエージェントが期待どおりにコンテキストを認識・適用できるかを検証する方法も考えてください。

# 7. Distribution and Governance

## 7.1 展開方式

共通資産を複数のプロジェクトへ展開する方法を設計してください。
以下を比較してください。
- Git Submodule
- Git Subtree
- パッケージ管理
- テンプレートリポジトリ
- スクリプトによる同期
- その他の適切な方式

単一リポジトリでの利用と、複数リポジトリへの横展開の両方を考慮してください。

## 7.2 バージョン管理

- 共通資産のバージョニング
- 変更履歴
- 互換性管理
- Breaking Changes
- 各プロジェクトへの反映タイミング
- ロールバック方法

## 7.3 ガバナンス

- 共通資産の変更責任
- レビュー基準
- プロジェクト固有ルールの管理責任
- 共通資産への変更フィードバック
- 廃止・統合プロセス

共通資産が肥大化しないための運用ルールも定義してください。

# 8. Critical Thinking and Evaluation

設計案を提示する際には、必ずクリティカルシンキングを実施してください。

以下の観点から設計の妥当性を評価してください。
1. そもそもすべての機能を共通化する必要があるのか。
2. 共通化することで、各エージェントのネイティブ機能を損なわないか。
3. 共通化によるメリットが、変換・同期・管理コストを上回るか。
4. SSOTを実現するために、過剰な仕組みを構築していないか。
5. コンテキストの読み込み量が増加しないか。
6. 共通定義が抽象化されすぎて、AIにとって理解しにくくならないか。
7. エージェントごとの仕様変更に追従できるか。
8. 3つ以外のAIエージェントを追加しても拡張可能か。
9. 共通化できない機能を無理に共通化していないか。
10. 実際の開発・運用で継続的に利用できる構成か。

最低2つ以上のアーキテクチャ案を提示し、比較した上で推奨案を決定してください。

# 9. Expected Deliverables

以下の成果物を作成してください。

| No. | 成果物 | 内容 |
|---|---|---|
| 1 | 現状調査 | 各エージェントの機能・仕様・ディレクトリ構成 |
| 2 | 機能比較表 | 共通化対象の対応関係と制約 |
| 3 | アーキテクチャ比較 | 複数の共通化方式の比較 |
| 4 | 推奨アーキテクチャ | 採用方式と選定理由 |
| 5 | ディレクトリ構成 | 具体的なファイルツリー |
| 6 | 実装設計 | 生成・変換・参照の仕組み |
| 7 | 導入手順 | 初期セットアップと各エージェントへの導入方法 |
| 8 | 展開設計 | 複数プロジェクトへの配布方式 |
| 9 | 運用設計 | バージョニング・ガバナンス・品質保証 |
| 10 | 実装ロードマップ | 段階的な導入タスクと完了条件 |

# 10. Execution Workflow

以下の順序で進めてください。

## Phase 1: 現状調査
- 対象リポジトリの既存ファイル・ディレクトリを調査する。
- 各AIエージェントの公式仕様を調査する。
- 機能とディレクトリ構成を比較する。
- 共通化できる範囲と制約を整理する。
- 参考記事から適用可能な設計思想を抽出する。

## Phase 2: アーキテクチャ設計
- 共通化対象を分類する。
- 複数のアーキテクチャ案を作成する。
- 比較評価を行う。
- 推奨アーキテクチャを決定する。
- ディレクトリ構成を定義する。

## Phase 3: 実装設計
- 共通定義のフォーマットを決める。
- エージェント固有形式へのマッピングを定義する。
- 生成・変換・配布方式を設計する。
- 品質保証とガバナンスを定義する。

## Phase 4: 実装計画
- 実装タスクを洗い出す。
- タスク間の依存関係を整理する。
- 優先順位を決定する。
- 段階的な導入計画を作成する。

**重要: Phase 1〜4の設計・調査を完了するまでは、既存ファイルの変更や実装を開始しないでください。**

既存リポジトリのファイルを変更する必要があると判断した場合も、この依頼では変更せず、対象ファイル・変更内容・理由を実装計画に示してください。

設計上の重要な意思決定については、根拠とトレードオフを明示してください。

# 11. Output Requirements

最終回答は日本語で作成してください。

以下の構成で出力してください。
1. 結論・推奨アーキテクチャ
2. 設計方針
3. 各エージェントの機能・仕様比較
4. 共通化対象の分類
5. アーキテクチャ比較と選定理由
6. 推奨ディレクトリ構成
7. 実装方式・処理フロー
8. 導入・展開方法
9. 品質保証・運用・ガバナンス
10. 実装ロードマップ
11. リスク・制約・未解決事項
12. 参照資料

以下を遵守してください。
- 結論から述べる。
- MECEを意識して構造化する。
- 事実・推測・設計上の提案を区別する。
- 重要な判断には根拠を付ける。
- 公式ドキュメントを優先する。
- 参照URLを明記する。
- 最新の製品仕様を確認する。
- 不明な仕様を推測で補完しない。
- 過度な抽象化を避け、実装可能な粒度で設計する。
- 推奨案だけでなく、採用しなかった案とその理由も示す。
- 各設計項目について、目的・責務・実現方法・検証方法を明確にする。

最終的なゴールは、Kiro / Claude Code / GitHub Copilotの3つを横断して、コンテキスト資産を一元管理し、継続的に改善・再利用できる仕組みを確立することです。
```

---

## 付録B：Claude Code実行後に確認するレビュー項目

Claude Codeがレポートを作成した後、以下の観点でレビューする。

- [ ] 参照仕様は公式ドキュメントを優先しているか。
- [ ] IDE / CLI / Web / Cloud Agentの差異を混同していないか。
- [ ] PreviewとGAの機能を混同していないか。
- [ ] `.ai/`を正本とし、生成物の手編集を避ける構成か。
- [ ] Agent Skills標準の共通範囲と製品固有拡張を分けているか。
- [ ] `AGENTS.md` / `CLAUDE.md` / Copilot Instructionsの読み込み条件を正しく扱っているか。
- [ ] PromptとSkill、InstructionとHookの責務を混同していないか。
- [ ] Hookのイベント・戻り値・権限差を検証しているか。
- [ ] MCPの認証情報をGitへ保存しない設計か。
- [ ] Generatorに冪等性・差分検証・失敗時処理があるか。
- [ ] 実際の3製品で読み込みと振る舞いをテストする計画があるか。
- [ ] 複数リポジトリへの展開が初期構成を過度に複雑化していないか。
- [ ] 実装着手前に未確認事項と意思決定が明確になっているか。

---

## 参考資料（公式ドキュメント）

### AWS
- [AWS公式ブログ（日本語）: ステアリングファイルで実現する証拠ベースの脆弱性トリアージ](https://aws.amazon.com/jp/blogs/news/configuring-your-ai-vulnerability-harness-part-2-the-steering-file/)
- [AWS Security Blog（英語）: Configuring your AI vulnerability harness, Part 2: The steering file](https://aws.amazon.com/blogs/security/configuring-your-ai-vulnerability-harness-part-2-the-steering-file/)

### Kiro
- [Steering](https://kiro.dev/docs/steering/)
- [Agent Skills](https://kiro.dev/docs/skills/)
- [Custom Agents](https://kiro.dev/docs/custom-agents/)
- [Custom Agent Configuration Reference](https://kiro.dev/docs/custom-agents/configuration-reference/)
- [Hooks](https://kiro.dev/docs/hooks/)
- [Hook Types](https://kiro.dev/docs/hooks/types/)
- [MCP](https://kiro.dev/docs/mcp/)
- [MCP Configuration](https://kiro.dev/docs/mcp/configuration/)
- [Configuration Scopes](https://kiro.dev/docs/cli/chat/configuration/)

### Claude Code
- [Overview](https://code.claude.com/docs/en/overview)
- [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works)
- [How Claude remembers your project (CLAUDE.md / AGENTS.md)](https://code.claude.com/docs/en/memory)
- [Extend Claude with skills](https://code.claude.com/docs/en/skills)
- [Create custom subagents](https://code.claude.com/docs/en/sub-agents)
- [Hooks reference](https://code.claude.com/docs/en/hooks)
- [Settings files and precedence](https://code.claude.com/docs/en/settings)

### GitHub Copilot
- [Copilot customization cheat sheet](https://docs.github.com/en/copilot/reference/customization-cheat-sheet)
- [Custom instructions for GitHub Copilot](https://docs.github.com/en/copilot/concepts/prompting-and-context/custom-instructions)
- [Support for different types of custom instructions](https://docs.github.com/en/copilot/reference/custom-instructions-support)
- [Agent skills](https://docs.github.com/en/copilot/concepts/customizations/agent-skills)
- [Prompt files](https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-files)
- [Adding repository custom instructions](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/customize-copilot/configure-custom-instructions/add-repository-instructions-in-your-ide)
- [Creating custom agents for Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli)

### Agent Skills standard
- [Agent Skills specification / project](https://agentskills.io/)

---

## 調査上の留保

本レポートは公式ドキュメント上の機能・配置・説明に基づく設計案であり、Kiro / Claude Code / Copilotの各バージョンを実際にインストールして動作検証した結果ではない。特にHooks、Custom Agents、Prompt Files、Cloud実行環境は製品更新の影響を受けやすいため、実装前に対象バージョン・対象サーフェスを固定し、読み込み・権限・振る舞いを実機でテストする必要がある。
