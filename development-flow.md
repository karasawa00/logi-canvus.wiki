# logi-canvus 開発フロー

他プロジェクトへの展開・ナレッジ蓄積を目的として、本プロジェクトの開発プロセスを整理したドキュメント。

---

## 概要：このプロジェクトの開発スタイル

**ドキュメント駆動 × AI エージェント協調** を軸とした開発スタイル。

設計ドキュメント（仕様書・ER 図・API 設計書・コーディングルール）を先行して整備し、それを AI エージェントへの「記憶」として与えることで、実装・テスト・PR 作成まで一気通貫で自動化する。  
人間の意思決定コスト（設計判断・スコープ定義・実装方針）を前フェーズに集中させ、後フェーズの機械的作業を最大限 AI に委譲する構造になっている。

---

## フェーズ 1：要求定義

### やること

| 作業 | 成果物 |
|------|--------|
| プロダクトのコンセプト・ターゲットの言語化 | `doc/spec.md`（§1〜§3） |
| 典型的ユースケースの洗い出し | `doc/spec.md`（§3） |
| MVP スコープの明確化（スコープ外を先に決める） | `doc/spec.md`（§9） |

### ポイント

**「やらないこと」を先に決める。**  
本プロジェクトでは Mermaid 互換・リアルタイム同時編集（CRDT）・活動通知メールを初期段階で除外した。  
これによって技術選定（楽観的ロック採用、Socket.io 選定）と設計の選択肢が絞られ、後続フェーズの判断が高速化された。

**ターゲットは具体的に1人称で書く。**  
「エンジニア」ではなく「仕様の具体化と実装を担う Web アプリ開発エンジニア」のように書くことで、機能の優先度判断がぶれなくなる。

### 改善ポイント

- **Claude Design の活用**: 要求定義フェーズで UI/UX のラフモックを Claude Design（Stitch MCP）で生成して議論の材料にすると、「こういうことがやりたい」の合意形成が図より早くできる。本プロジェクトでは設計フェーズ後半で Stitch を活用したが、要求定義段階から使うとより効果的。

---

## フェーズ 2：要件定義

### やること

| 作業 | 成果物 |
|------|--------|
| 機能要件の体系化 | `doc/spec.md`（§4〜§8） |
| 権限モデルの定義 | `doc/spec.md`（§4） |
| 画面一覧・画面遷移図の策定 | `doc/screen-design.md` |
| 各画面の UI 要素・バリデーション・遷移先の定義 | `doc/screen-design.md` |
| データモデル骨格の定義 | `doc/spec.md`（§10） |

### ポイント

**画面設計書は実装仕様書レベルまで詳細化する。**  
`data-testid` の命名・バリデーションメッセージの文言・ローディング表示の形まで決めておくことで、実装時に「どうすべきか」で迷う時間がなくなる。  
また、E2E テストは画面設計書の `data-testid` をそのまま参照できるため、テスト実装コストも下がる。

**空状態（Empty State）・エラー状態を要件定義に含める。**  
「ページが 0 件の場合」「トークン無効時」などのエッジケースも画面設計書に記述しておくことで、実装時の抜け漏れを防ぐ。

**制約はドキュメントに明示する。**  
「他メンバーを除名できない（フラット権限）」「組織の最終メンバー脱退後も Organization レコードは残す」など、ビジネスルールの細部を仕様書に書き込む。後で実装者が独断判断するのを防ぐ。

### 改善ポイント

- **Stitch MCP による画面モック生成**: `mcp__stitch__generate_screen_from_text` で仕様文からモックを生成し、ステークホルダーに見せながら要件を詰めると手戻りが減る。「このUI だとアノテーションパネルが狭い」のような指摘を早期に拾える。
- **テスト仕様書との同期**: 画面設計書で `data-testid` を定めたら、テスト仕様書（`doc/test-spec.md`）のセレクタも同時に決めておくと後フェーズが楽になる。

---

## フェーズ 3：設計

### やること

| 作業 | 成果物 |
|------|--------|
| 技術スタック選定 | `doc/tech-stack.md` |
| ER 図・インデックス設計 | `doc/er-diagram.md` |
| API 設計書（エンドポイント一覧・楽観的ロック仕様） | `doc/api-design.md` |
| アーキテクチャ決定記録（ADR） | `doc/adr/*.md` |
| コーディングルール策定 | `doc/coding-rules-backend.md` / `coding-rules-frontend.md` / `coding-rules-test.md` |
| テスト仕様書策定 | `doc/test-spec.md` |
| AI コンテキスト文書の整備 | `CLAUDE.md` |

### ポイント

**ADR（Architecture Decision Record）で意思決定の根拠を残す。**  
本プロジェクトでは以下の2点を ADR に記録した：

- [ADR-001](adr/001-folders-self-ref-fk-set-null.md)：フォルダ自己参照 FK の削除挙動を `ON DELETE SET NULL` にする理由（Prisma + MySQL の相性問題、将来仕様変更への耐性）
- [ADR-002](adr/002-auth-session-strategy-jwt.md)：JWT セッション採用の理由（Cloud Run スケールアウト、追加スキーマ不要、Socket.io 認証との相性）

ADR があると「なぜこうなっているのか」の調査コストがゼロになり、同じ議論を繰り返さなくて済む。

**コーディングルールは「禁止事項」と「正しい実装パターン」の両方を書く。**  
`any` を使わない、DB モックしない、といった禁止だけでなく、楽観的ロックの実装パターン・エラーレスポンス形式・認証チェックのコードスニペットも一緒に記載する。実装者がドキュメントをコピペして使えるレベルの粒度にする。

**CLAUDE.md は AI エージェントへの「プロジェクト辞書」として機能する。**  
技術スタック・制約事項・データモデル骨格を CLAUDE.md に集約し、各詳細ドキュメントを `@doc/spec.md` 形式で参照させる。これにより AI エージェントが毎回ゼロから文脈を読み直す必要がなくなる。

**楽観的ロックの粒度設計は早めに決める。**  
「ページ全体を 1 バージョンで管理」vs「ブロック単位で独立したバージョン管理」の判断は、API 設計・フロントエンドのストア設計・テストケース設計に連鎖する。本プロジェクトでは `Block.version` / `Page.version` を分離し、別ブロックの同時編集で不要な競合が起きない設計を採用した。

### 改善ポイント

- **ER 図をインタラクティブに作成**: `drawio` スキル（`/drawio`）を使うと Mermaid テキストよりも関係者が見やすい ER 図を Draw.io 形式で生成できる。GCP インフラ図（`gcp-infrastructure.drawio`）はこのフローで作成した。
- **API 設計書のモック自動生成**: API 設計書から OpenAPI Spec を生成しておくと、フロントエンドはモックサーバーを使って並行開発できる（現状は未導入）。

---

## フェーズ 4：実装

### 開発フロー全体像

```
Issue 作成（/create-issue）
    ↓
Issue 実装着手（/implement-issue）
    ├─ main 最新化 → worktree 作成 → husky セットアップ
    ├─ GitHub Projects ステータスを "In Progress" に変更
    └─ エージェント選択（backend-expert / frontend-expert）
         ↓
実装（worktree 内）
    ├─ ライブラリ追加が必要な場合：/add-library（context7 MCP）
    └─ コミット（Husky で品質チェック自動実行）
         ↓
PR 作成（/create-pr）
    └─ GitHub Projects ステータスを "In Review" に変更
```

### GitHub Issue 管理

**スキル**: `/create-issue`

- Issue 作成時にラベルを自動推論（`auth` / `frontend` / `backend` / `infra` / `setup`）
- GitHub Projects（`logi-canvus`）への自動紐付け
- バグ報告・機能要望のテンプレートを自動適用

### git worktree による並行開発

**スキル**: `/implement-issue`

```bash
# スキルが自動実行する手順
git switch main && git pull
git worktree add worktrees/issue-<番号> -b issue-<番号>
cd worktrees/issue-<番号> && npm run prepare   # husky セットアップ
cp ../../.env.local .env.local
```

**メリット**:
- `main` ブランチを汚さずに複数 Issue を並行作業できる
- worktree ごとに独立した `.env.local` を持つため環境変数の衝突がない
- AI エージェントが worktree 内だけを操作するため、他の作業中ブランチに干渉しない

### 専門エージェントによる実装

Issue の性質に応じてエージェントを選択する：

| Issue の性質 | エージェント |
|-------------|------------|
| API Route / Prisma / DB / 認証 / Socket.io | `backend-expert` |
| UI / React / TipTap / React Flow / スタイリング | `frontend-expert` |
| テスト追加 / カバレッジ改善 | `test-expert` |
| フルスタック（API + UI） | `backend-expert` → `frontend-expert` の順 |

各エージェントはプロジェクトのコーディングルール・技術スタックを記憶しており、プロジェクト固有の実装パターン（楽観的ロックの書き方、エラーレスポンス形式など）を自律的に適用する。

### ライブラリ追加

**スキル**: `/add-library`（context7 MCP 経由）

```
mcp__context7__resolve-library-id → mcp__context7__query-docs → npm install
```

ライブラリのドキュメントを最新版から取得してから実装するため、API の破壊的変更に起因するバグが起きにくい。記憶内の古い知識でコードを書くリスクを排除する。

### コミット品質ゲート（Husky）

| フック | 実行内容 | 目的 |
|--------|---------|------|
| `pre-commit` | Prettier → ESLint → TypeScript 型チェック | フォーマット統一・Lint 違反防止 |
| `pre-push` | `make test`（Vitest 実行） | 壊れたコードのプッシュ防止 |
| `commit-msg` | Conventional Commits 形式チェック | コミット履歴の可読性維持 |

**Conventional Commits の強制**により、`git log` が変更履歴として機能する。PR の自動サマリー生成（`/create-pr` スキル）もコミットメッセージを材料にして PR 本文を生成する。

### PR 作成

**スキル**: `/create-pr`

- コミット履歴・差分から PR タイトルと概要を自動生成
- `.github/PULL_REQUEST_TEMPLATE.md` に沿って本文を整形
- `Closes #<issue番号>` を自動挿入（マージ時に Issue が自動クローズ）
- GitHub Projects ステータスを "In Review" に自動更新

### 改善ポイント

- **`/verify` スキルによる動作確認**: 実装後に Playwright MCP でブラウザ操作して動作を目視確認するフローを CI に組み込むと、「テストは通るが UI が壊れている」ケースを防げる。
- **`/code-review` スキルの活用**: PR 作成前に `/code-review` でセルフレビューを実施することで、レビュアーへの負荷を下げられる。`/code-review ultra` はマルチエージェントによるクラウドレビューで、より広い範囲のバグ・設計問題を検出できる。
- **`/security-review` スキルの活用**: 認証・権限チェック・入力バリデーション周りの実装後は `/security-review` を通すことで OWASP Top 10 レベルの脆弱性チェックを自動化できる。

---

## フェーズ 5：テスト

### テスト戦略

| レイヤー | ツール | 方針 |
|---------|--------|------|
| API 統合テスト | Vitest + 実 DB（Docker MySQL） | DB モックしない。実際のクエリを発行して検証 |
| ビジネスロジック単体テスト | Vitest | 楽観的ロック判定・slug 生成・block.order 計算 |
| E2E | Playwright | 主要ユーザーフローのみ（代表シナリオ5本）に絞る |

**「DB をモックしない」原則**: 前四半期の実績で「モックテストは通過したが本番マイグレーションで失敗」というインシデントが起きやすい。Prisma + 実 MySQL で統合テストを書くことで、クエリの正確性・マイグレーション互換性まで保証できる。

### テストファイル配置規則

```
src/test/
  api/v1/
    auth/signup/post.test.ts               ← POST /api/v1/auth/signup
    organizations/[org-slug]/members/
      get.test.ts                          ← GET メンバー一覧
      me/delete.test.ts                    ← DELETE 自分の脱退
  e2e/
    login.test.ts
    signup.test.ts
    invite.test.ts
```

API テストはエンドポイントの URL 構造をそのままディレクトリに反映する。ファイルを探す際に URL から一意に特定できる。

### テスト命名規則

```ts
it('正常系 — 201 とユーザーデータを返す', ...)
it('email が空文字 — 400 VALIDATION_ERROR を返す', ...)
it('トークン期限切れ — 404 NOT_FOUND を返す', ...)
```

「条件 — 期待結果」形式でテスト名を書くことで、失敗時のログから何が壊れたかが即座にわかる。

### カバレッジ方針

| 対象 | 目標 |
|------|------|
| 楽観的ロック関連ロジック | 分岐網羅 100% |
| API Route Handler | 行カバレッジ 80% 以上 |
| ユーティリティ関数 | 行カバレッジ 90% 以上 |

100% カバレッジは目標としない。価値のある境界値・エラーパスに絞る。

### test-expert エージェントの活用

実装完了後に `test-expert` エージェントに実装内容を渡すと：
- テスト仕様書（`doc/test-spec.md`）との照合
- 未カバーのエラーパスの指摘
- コーディングルール（`doc/coding-rules-test.md`）に準拠したテストコードの自動生成

を実施する。

### 改善ポイント

- **GitHub Actions による CI 自動実行**: 現状、テストはローカルの Husky pre-push フックでのみ実行される。PR 作成時に CI で `make test` と `make test:e2e` を自動実行するパイプラインを整備すると、ローカル環境差分による「自分の環境では通る」問題を防げる。
- **テストカバレッジレポートの可視化**: `vitest --coverage` の結果を PR コメントに自動投稿すると、カバレッジの退行を早期発見できる。
- **コントラクトテスト**: フロントエンドの API 呼び出しパターンとバックエンドのレスポンス形式の整合性を Vitest で検証するコントラクトテストを導入すると、フルスタック実装の結合ミスを防げる。

---

## フェーズ 6：運用・保守

### デプロイ

| 環境 | インフラ | コマンド |
|------|---------|---------|
| ローカル開発 | Docker MySQL + `next dev` | `make setup` → `make dev` |
| 本番 | GCP Cloud Run + MySQL | `make deploy`（実装予定） |

**インフラ構成図**（`gcp-infrastructure.drawio` / `gcp-infrastructure.drawio.png`）を Draw.io 形式で管理。変更時は `/drawio` スキルで PNG も同時に更新する。

### 環境変数管理

- `.env.local.example` をリポジトリに含め、必要な変数の一覧と用途を記載
- `.env.local` は `.gitignore` 対象（シークレットをリポジトリに含めない）
- worktree 作成時は `implement-issue` スキルが `.env.local` を自動コピー

### Makefile によるコマンド標準化

開発に必要なすべての操作を `make <command>` で実行できるようにする。

```
make setup       # 初回セットアップ一発
make dev         # 開発サーバー起動
make test        # テスト実行
make db:migrate  # DBマイグレーション
make deploy      # 本番デプロイ
```

「何をどう実行するか」の知識をチームで共有しやすくなる。新規参加者のオンボーディング時間が短縮される。

### macOS 通知による作業効率化

Husky Hooks 完了・Claude Code の停止タイミングで macOS 通知を発火させる：

```json
"Stop": [{ "command": "osascript -e 'display notification \"処理完了\" with title \"Claude Code\"'" }],
"Notification": [{ "command": "osascript -e 'display notification \"許可待ち\" with title \"Claude Code\"'" }]
```

長時間の処理中に別作業をしていても、完了や許可待ちを見逃さない。

### ドキュメントの鮮度維持

| ドキュメント | 更新トリガー |
|-------------|-----------|
| `doc/screen-design.md` | 画面の実装・仕様変更時 |
| `doc/api-design.md` | エンドポイントの追加・変更時 |
| `doc/er-diagram.md` | Prisma スキーマ変更時（マイグレーション後） |
| `CLAUDE.md` | 制約事項・決定事項の追加時 |
| `doc/adr/*.md` | 重要なアーキテクチャ決定時 |

設計ドキュメントが実装と乖離すると AI エージェントが古い前提で実装を進めるリスクがある。実装変更時はドキュメントを同じ PR で更新することを原則とする。

### 改善ポイント

- **`/schedule` スキルによる定期タスク自動化**: 例えば「毎週月曜に Issue バックログを棚卸しして Todo の優先度を整理する」などの定期タスクを cloud エージェントとして設定できる。
- **観測可能性（Observability）の整備**: Cloud Run 本番環境の APIレイテンシ・エラーレート・DB クエリ時間を Google Cloud Monitoring で可視化するダッシュボードを構築すると、パフォーマンス劣化を早期検知できる。
- **データベースバックアップ**: 本番 MySQL のバックアップ戦略（Cloud SQL への移行 or Cloud Run + Cloud SQL）を明確化する。現状 Makefile に `make deploy` の実装が未着手。

---

## ツール・MCP サーバー一覧

| ツール | 用途 | 設定ファイル |
|--------|------|------------|
| **context7 MCP** | ライブラリの最新ドキュメント取得（`/add-library` スキルで使用） | `.mcp.json` |
| **Playwright MCP** | ブラウザ操作・スクリーンショット取得（`/verify` スキルで使用） | `.mcp.json` |
| **Stitch MCP** | UI デザインシステム・画面モック生成 | `.mcp.json` |
| **Serena MCP** | コード内シンボル検索・定義参照 | `.mcp.json` |
| **GitHub CLI (`gh`)** | Issue / PR / Projects 操作 | settings.json allowlist |

---

## スキル一覧と使い方

| スキル | コマンド | タイミング |
|--------|---------|----------|
| Issue 作成 | `/create-issue` | 新機能・バグを Issue に起票するとき |
| Issue 実装 | `/implement-issue` | 実装着手時（worktree 作成から実装まで） |
| PR 作成 | `/create-pr` | 実装完了後にレビューに出すとき |
| ライブラリ追加 | `/add-library` | 新しい npm パッケージが必要なとき |
| 図の作成 | `/drawio` | アーキテクチャ図・ER 図・画面設計図を作るとき |
| 動作確認 | `/verify` | 変更が実際に動くか Playwright でブラウザ確認 |
| コードレビュー | `/code-review` | PR 前のセルフレビュー。`ultra` で多エージェント深堀り |
| セキュリティレビュー | `/security-review` | 認証・権限・バリデーション実装後 |
| 定期タスク | `/schedule` | 定期的な cloud エージェントタスクを設定 |

---

## 設計ドキュメント一覧

| ドキュメント | 内容 |
|-------------|------|
| `doc/spec.md` | プロダクト仕様書（機能・権限・データモデル骨格） |
| `doc/tech-stack.md` | 技術スタック・Makefile・Husky・デプロイ先 |
| `doc/er-diagram.md` | ER ダイアグラム（Mermaid）・インデックス・カスケード削除方針 |
| `doc/screen-design.md` | 画面設計書（画面一覧・遷移図・UI レイアウト・App Router ルート構成） |
| `doc/api-design.md` | API 設計書 |
| `doc/coding-rules-backend.md` | バックエンド コーディングルール |
| `doc/coding-rules-frontend.md` | フロントエンド コーディングルール |
| `doc/coding-rules-test.md` | テスト コーディングルール |
| `doc/test-spec.md` | テスト仕様書（テストケース一覧） |
| `doc/adr/*.md` | アーキテクチャ決定記録 |
| `CLAUDE.md` | AI エージェント向けコンテキスト文書 |
