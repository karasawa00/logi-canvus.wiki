# logi-canvus 開発フロー（To-Be：理想系）

現状フロー（`development-flow.md`）をベースに、**品質・速度・自動化の三軸で改善した理想系**を定義する。  
各フェーズで「現状との差分」を明示し、何をどう変えるかを具体的に示す。

---

## 理想形の設計思想

| 思想 | 具体的な形 |
|------|-----------|
| **シフトレフト品質** | バグ・設計ミスを前フェーズで潰す。テストケースは要件定義時点で草案を作る |
| **ドキュメントからコードを派生させる** | 仕様書→テスト草案、API 設計書→モックサーバー、画面設計書→Stitch モック |
| **AI 並列実行** | バックエンドとフロントエンドを別 worktree で同時進行させる |
| **品質ゲートの自動化** | セキュリティレビュー・コードレビューを人手ではなくフローの一部に組み込む |
| **継続的観測** | デプロイ後もモニタリングでフィードバックを得て、問題を ADR に昇華させる |

---

## 現状との主な差分サマリー

| フェーズ | 現状 | 理想（To-Be） |
|---------|------|-------------|
| 要求定義 | テキストのみで議論 | **Stitch MCP** で UI モック生成し視覚で合意。**Claude Cowork** でステークホルダー向け PPT を自動生成 |
| 要件定義 | 画面設計書を手書き | Stitch モックと連動した仕様書、**テスト草案を同時作成**。**Claude Cowork** で要件一覧 Excel・議事録 Word を生成 |
| 設計 | API 設計書はテキストのみ | **OpenAPI Spec を生成**、モックサーバーで並行開発を可能に |
| 実装 | backend → frontend の順次実行 | **並列 worktree**（backend-expert + frontend-expert 同時起動） |
| 実装（品質） | /security-review・/code-review は任意 | **PR 作成前の必須ゲート**として組み込む |
| テスト | カバレッジは CI に未統合 | **カバレッジレポートを PR コメントに自動投稿**、ゲートを設定 |
| リリース | `make deploy` は未実装（echo のみ） | **段階的ロールアウト**（Cloud Run トラフィック分割）を実装 |
| 運用 | 観測手段が未整備 | **Cloud Monitoring ダッシュボード + アラート**を構築 |

---

## フェーズ 0：プロジェクト初期化

> **現状にないフェーズ。** 次のプロジェクト立ち上げ時に最初から整える。

### やること

```
新規プロジェクト作成
    ├─ CLAUDE.md・doc/ 骨格を最初に作る（このプロジェクトをテンプレートに）
    ├─ .claude/agents/（backend-expert / frontend-expert / test-expert）を配置
    ├─ .claude/skills/（create-issue / implement-issue / create-pr / add-library）を配置
    ├─ .mcp.json（context7 / playwright / stitch）を設定
    ├─ Husky（pre-commit / pre-push / commit-msg）を設定
    ├─ GitHub Actions（ci.yml / claude.yml / close-issues-on-merge.yml）を配置
    └─ Makefile・docker-compose.yml を配置
```

### ポイント

**テンプレートリポジトリ化**が理想。このプロジェクトの `.claude/`・`.github/workflows/`・`Makefile`・`docker-compose.yml` を別リポジトリにテンプレートとして切り出し、新規プロジェクトは `gh repo create --template` で始める。  
初期セットアップに費やす時間をゼロに近づける。

---

## フェーズ 1：要求定義

> **現状との差分**: テキスト議論だけでなく、Stitch MCP で UI モックを要求定義の段階から作る。ステークホルダーへの説明資料は **Claude Cowork** で生成する。

### やること

| 作業 | 手段 |
|------|------|
| コンセプト・ターゲット・スコープ外の言語化 | テキスト（現状と同じ） |
| **主要画面の UI ラフモック生成** | `mcp__stitch__generate_screen_from_text` |
| **モックを見せながらスコープ議論** | Stitch で生成した PNG をステークホルダーに共有 |
| **ステークホルダー向け説明 PPT の生成** | Claude Cowork（Claude Desktop） |
| MVP スコープ確定・スコープ外の明示 | `doc/spec.md` に反映 |

### 理想のサイクル

```
仕様テキスト → Stitch モック生成（数秒）→ ステークホルダー確認 → フィードバック → 仕様修正
```

「文字で書いた機能」を視覚化することで、「こういう意味じゃなかった」という要求の誤解を最も安いタイミング（要求定義）で解消する。

### Claude Cowork の活用（新規）

Claude Cowork（Claude Desktop）は、複雑な複数ステップのタスクをエージェントとして実行し、ローカルファイルに直接 Excel・PowerPoint・Word を生成できる。  
**Pro / Max / Team / Enterprise プランの Claude Desktop**（macOS または Windows）が必要。

要求定義フェーズでの典型的な活用場面：

| アウトプット | 指示の例 |
|------------|---------|
| ステークホルダー向け企画 PPT | 「`doc/spec.md` を読んで、企画担当者向けの提案プレゼン（背景・課題・解決策・スコープ）を PowerPoint で作って」 |
| 機能一覧 Excel | 「仕様書から機能一覧表（機能名・優先度・MVP 対象か・備考）を Excel で作って」 |
| キックオフ議事録 Word | 「以下の議事メモを整形して、決定事項・TODO・次回アクションを含む議事録 Word ファイルで出力して」 |

**ポイント**：`doc/spec.md` など既にあるローカルファイルを Cowork に読み込ませてから出力させると、手入力ゼロで正確なドキュメントが生成できる。

### ポイント

**スコープ外を先に決める原則は変わらない。**  
モックを見ると「これもほしい」という要求が出やすいため、「今回はここまで」の境界をモックを見た後に明示的に文書化する。

---

## フェーズ 2：要件定義

> **現状との差分**: 画面設計書と同時に**テストケースの草案を自動生成**する。確認・合意に必要な office 資料は **Claude Cowork** で生成する。

### やること

| 作業 | 手段 |
|------|------|
| 機能要件・権限モデルの体系化 | `doc/spec.md` |
| **Stitch でインタラクティブ画面モック作成** | `mcp__stitch__create_project` → `mcp__stitch__edit_screens` |
| 画面一覧・遷移図・UI 要素の定義（`data-testid` 含む） | `doc/screen-design.md` |
| **画面設計書からテストケース草案を生成** | test-expert エージェントに依頼 |
| テスト仕様書の確定 | `doc/test-spec.md` |
| **要件確認・レビュー資料の生成** | Claude Cowork（Claude Desktop） |

### Claude Cowork の活用（新規）

要件定義フェーズでの典型的な活用場面：

| アウトプット | 指示の例 |
|------------|---------|
| 要件一覧 Excel | 「`doc/spec.md` と `doc/screen-design.md` を読んで、機能要件・非機能要件・制約条件を整理した Excel を作って。MVP 対象かどうかの列も含めて」 |
| 画面一覧・遷移まとめ PPT | 「画面設計書から画面一覧と遷移図をまとめた PPT を作って。各スライドに画面名・URL・主要 UI 要素・遷移先を記載して」 |
| レビュー用チェックリスト | 「仕様書から未確定・要確認事項を洗い出して Word でチェックリストを作って」 |
| 議事録 Word | 「要件確認ミーティングの議事メモを整形して、決定事項・懸案事項・次回アクションを含む議事録を Word で出力して」 |

**ポイント**: Claude Code（ターミナル）と Claude Cowork（Desktop）は役割が違う。  
- **Claude Code**: コード・設計ドキュメント（Markdown）の生成・編集  
- **Claude Cowork**: ステークホルダーに渡す office 形式（Excel / PPT / Word）の生成  

両者を使い分けることで、「コードは Claude Code、人に渡す資料は Cowork」と担当を分けられる。

### テストケース草案の同時生成（新規）

画面設計書の「バリデーション」「エラーケース」「遷移先」のセクションを読んだ test-expert エージェントが、`doc/test-spec.md` の草案を生成する。

```
doc/screen-design.md（バリデーション・エラーケース記述）
    ↓ test-expert エージェント
doc/test-spec.md（テストケース草案）
    ↓ 人間がレビュー・確定
src/test/ 内のテストファイル骨格を生成（it() の空実装）
```

**メリット**: 実装者がテストケースを別途考える必要がなくなる。テスト設計の抜け漏れを実装前に発見できる。

---

## フェーズ 3：設計

> **現状との差分**: API 設計書から **OpenAPI Spec を生成**し、フロント・バックが独立して開発できる環境を整える。

### やること

| 作業 | 手段 |
|------|------|
| 技術スタック選定 | `doc/tech-stack.md` |
| ER 図・インデックス設計 | `doc/er-diagram.md`（`/drawio` スキルで図も生成） |
| API 設計書 | `doc/api-design.md` |
| **OpenAPI Spec 生成** | api-design.md から `openapi.yaml` を生成（backend-expert エージェント） |
| **コントラクトテスト骨格の生成** | OpenAPI Spec から test-expert エージェントが生成 |
| ADR 記録（重要な意思決定時は必須） | `doc/adr/*.md` |
| コーディングルール確定 | `doc/coding-rules-*.md` |
| CLAUDE.md 更新 | 設計で確定した制約・技術選定を反映 |

### OpenAPI Spec の活用（新規）

```
doc/api-design.md
    ↓ backend-expert エージェント
openapi.yaml
    ├─ フロントエンド：型定義自動生成（openapi-typescript）
    ├─ モックサーバー起動（msw または prism）→ フロント単体でUI開発可能
    └─ コントラクトテスト：実装が Spec に適合しているか自動検証
```

**メリット**: フロントエンドは本物の API が完成するのを待たずに UI 実装を進められる。バックエンドとフロントエンドの「つなぎ目の食い違い」をコントラクトテストで自動検出できる。

### ADR を必須プロセスにする

「重要な技術選定・アーキテクチャ判断をしたら必ず ADR を書く」というルールを CLAUDE.md に明記する。  
AI エージェントも判断をした際に ADR 草案を生成する癖をつける。

---

## フェーズ 4：実装

> **現状との差分**: 順次実行から**並列 worktree 実行**へ。品質ゲートを必須化。

### 理想の実装フロー

```
Issue 作成（/create-issue）
    ↓
/implement-issue で Issue 着手
    ├─ GitHub Projects: "In Progress"
    ├─ worktree 作成
    └─ エージェント振り分け
         │
         ├─【並列】backend-expert（worktrees/issue-N/）
         │   └─ API Route → Prisma → テスト
         │
         └─【並列】frontend-expert（worktrees/issue-N-fe/ ※別 worktree）
             └─ UI コンポーネント → OpenAPI モックで先行開発
         ↓
（両エージェント完了後）統合テスト実行
    ↓
品質ゲート（必須）
    ├─ /verify（UI 変更がある場合は必須）
    ├─ /security-review（認証・権限・入力バリデーション実装後は必須）
    └─ /code-review（実装規模に応じて medium〜ultra を選択）
         ↓
PR 作成（/create-pr）
    └─ GitHub Projects: "In Review"
```

### 並列 worktree 開発（新規）

| worktree | ブランチ | 担当エージェント |
|----------|---------|----------------|
| `worktrees/issue-N/` | `issue-N` | `backend-expert` |
| `worktrees/issue-N-fe/` | `issue-N-fe` | `frontend-expert` |

バックエンドは実 API、フロントエンドは OpenAPI モックサーバーを使って独立開発し、最後に統合する。  
Issue の規模が小さい場合（バックのみ・フロントのみ）は従来どおり1エージェントで進める。

### 品質ゲートを必須ルールにする

| ゲート | 実行タイミング | 条件 |
|--------|-------------|------|
| `/verify` | PR 作成前 | **UI 変更を含むすべての PR** |
| `/security-review` | PR 作成前 | 認証・権限・入力バリデーション・API 実装を含む PR |
| `/code-review` | PR 作成前 | 常時（小さい変更は `medium`、機能追加は `high`、重要機能は `ultra`） |

現状はこれらのスキルが存在するが「使うかどうかは任意」になっている。  
チェックリストを `.github/PULL_REQUEST_TEMPLATE.md` に追加し、PR 作成時に確認する運用にする。

```markdown
## 品質ゲート（PR 作成前に実施）

- [ ] `/verify` 実行済み（UI 変更がある場合）
- [ ] `/security-review` 実行済み（認証・権限・バリデーション変更がある場合）
- [ ] `/code-review medium` 以上を実行済み
```

### `@claude` による非同期 Issue 解決（既存の活用強化）

`claude.yml` ワークフローにより、GitHub 上で `@claude` とメンションすると Claude Code が Issue や PR コメントに応答できる。  
この仕組みを積極的に活用する場面：

- Issue の本文に `@claude このissueを実装する方針を提案して` と書くと、実装方針草案が自動でコメントされる
- PR レビューコメントに `@claude このエラーハンドリングは正しいか確認して` と書くと、即時フィードバックが得られる
- 非同期・バッチ的に AI にレビューを依頼できるため、夜間や週末にも作業を進められる

---

## フェーズ 5：テスト

> **現状との差分**: カバレッジを CI で可視化。コントラクトテストを追加。

### CI テストパイプライン（強化版）

```yaml
# ci.yml 強化イメージ
jobs:
  test:
    steps:
      - make lint
      - make type-check
      - make test
      - make test:coverage          # 追加: カバレッジ生成
      - coverage-reporter           # 追加: PR コメントにカバレッジ差分を投稿
      - contract-test               # 追加: OpenAPI Spec との適合性チェック

  e2e:
    steps:
      - make test:e2e
      - upload-artifact             # 追加: 失敗時の動画・スクリーンショットを保存
```

### カバレッジレポートの PR コメント投稿（新規）

```
make test で Vitest カバレッジ生成
    ↓
CI が PR に自動コメント投稿（lcov-reporter-action 等）
    ↓
「coverage: 83% (+2%)」「未カバーのファイル: src/lib/...」を可視化
```

カバレッジの退行（coverage が下がる PR）を自動で検出し、レビュアーが気づけるようにする。

### コントラクトテスト（新規）

OpenAPI Spec を生成した後、以下を CI で自動実行する：

```bash
# openapi-validator や prism を使った例
npx @stoplight/prism-cli mock openapi.yaml &   # モックサーバー起動
make test:contract                              # OpenAPI Spec に対する適合性テスト
```

バックエンドの実装が API 設計書（Spec）から外れた瞬間に CI が落ちる。設計と実装の乖離を即座に検出できる。

### パフォーマンスリグレッションテスト（新規）

楽観的ロック・Block.order リバランスなど、データ量に依存する処理は負荷テストを追加する。

```ts
it('1000ブロックが存在する状態で order リバランスが3秒以内に完了する', async () => {
  // seed 1000 blocks
  const start = performance.now()
  await rebalanceBlockOrders(pageId)
  expect(performance.now() - start).toBeLessThan(3000)
})
```

---

## フェーズ 6：リリース

> **現状にない独立フェーズ。** `make deploy` の実装と段階的ロールアウトの整備。

### デプロイパイプライン（新規実装）

```
git push to main
    ↓
GitHub Actions: deploy.yml（main ブランチのみ）
    ├─ Docker イメージビルド
    ├─ Artifact Registry にプッシュ
    ├─ prisma migrate deploy（本番 DB マイグレーション）
    └─ Cloud Run へデプロイ（トラフィック 10% → 確認 → 100%）
```

**Cloud Run のトラフィック分割**による段階的ロールアウト：

```bash
# 新バージョンに 10% のトラフィックを流す
gcloud run services update-traffic logi-canvus \
  --to-revisions=LATEST=10,STABLE=90

# 問題なければ 100% 切り替え
gcloud run services update-traffic logi-canvus --to-latest
```

問題があれば即座に前バージョンに戻せる（ロールバック = トラフィック切り替えだけ）。

### リリースノートの自動生成

`Closes #N` 形式のコミットから、マージされた Issue を集約してリリースノートを自動生成する。  
`close-issues-on-merge.yml` の仕組みを拡張して、Issue タイトルを集約する。

---

## フェーズ 7：運用・保守

> **現状との差分**: 観測手段の整備、定期タスクの自動化、問題の ADR へのフィードバック。

### 観測可能性（Observability）の整備（新規）

| 計装対象 | 手段 |
|---------|------|
| API レイテンシ・エラーレート | Cloud Run のビルトインメトリクス → Cloud Monitoring ダッシュボード |
| DB クエリ時間 | Prisma の `$on('query')` でスロークエリをログ出力 |
| 楽観的ロック競合発生率 | `409 CONFLICT` レスポンスのカウントを Cloud Monitoring に記録 |
| フロントエンドエラー | Sentry または Cloud Logging（`console.error` を構造化ログ化） |

```
Cloud Monitoring ダッシュボード
    ├─ API p95 レイテンシ（目標: 300ms 以下）
    ├─ エラーレート（目標: 0.1% 以下）
    ├─ 楽観的ロック競合率（多すぎる場合は UX 改善のサイン）
    └─ DB コネクション使用率
```

アラートを設定し、エラーレートが閾値を超えたら Slack / メールで通知する。

### 定期タスクの自動化（新規）

`/schedule` スキルで以下の定期 cloud エージェントを設定する：

| タスク | 頻度 | 内容 |
|--------|------|------|
| Issue バックログ棚卸し | 毎週月曜 | 未着手 Issue を優先度でソートし、週次レポートをコメント投稿 |
| 依存関係の更新確認 | 毎週 | `npm outdated` の結果を Issue に投稿し、安全なアップデートを提案 |
| E2E テストの定期実行 | 毎日深夜 | 本番環境に対して代表シナリオを実行し、結果を Issue に投稿 |

### 問題を ADR にフィードバックする（新規）

本番でインシデント・パフォーマンス問題・競合多発が発生した場合、その原因分析と対応策を ADR として記録する。

```
本番インシデント発生
    ↓
ポストモーテム実施（原因・対応・再発防止）
    ↓
重要な設計変更を伴う場合は ADR を作成
    ↓
CLAUDE.md の制約事項・コーディングルールを更新
    ↓
次の実装でエージェントがその知識を活かす
```

「本番の問題がドキュメントに戻ってくる」サイクルにより、同じ失敗を繰り返しにくくなる。

### データ保護（新規）

| 対策 | 手段 |
|------|------|
| DB バックアップ | Cloud SQL への移行（Cloud Run + Cloud SQL Auth Proxy）または Cloud Storage への定期エクスポート |
| バックアップ検証 | 月次でリストアテストを実施（`/schedule` で自動化） |
| シークレット管理 | `.env.local` の本番値を Google Secret Manager で管理し、Cloud Run に Secret として注入 |

---

## 理想形のフロー全体図

```
[要求定義]
  ↓ Stitch MCP でモック生成 → 視覚で合意
[要件定義]
  ↓ 画面設計書と同時にテスト草案を生成
[設計]
  ↓ ADR 必須 → OpenAPI Spec 生成 → モックサーバー起動
[実装]
  ↓ backend + frontend 並列 worktree
  ↓ /verify → /security-review → /code-review（必須ゲート）
  ↓ PR 作成 → @claude でレビュー支援
[CI（自動）]
  ↓ lint + type-check + test + coverage report + contract test + E2E
[リリース]
  ↓ Cloud Run トラフィック分割（10% → 100%）
[運用・保守]
  ↓ Cloud Monitoring で観測
  ↓ 問題 → ADR → ドキュメント更新 → エージェントの知識に反映
  ↓ /schedule で定期タスク自動化
```

---

## 移行ロードマップ（優先度順）

現状から理想系への移行を段階的に進める際の優先順位：

| 優先度 | 対応 | 理由 |
|--------|------|------|
| 🔴 高 | `make deploy` の実装（Cloud Run 段階的ロールアウト） | リリースが手動になっているリスクが大きい |
| 🔴 高 | CI にカバレッジレポートを追加（`lcov-reporter-action`） | 導入コストが低く、品質の可視化効果が大きい |
| 🔴 高 | PR テンプレートに品質ゲート（`/verify` / `/security-review` / `/code-review`）のチェックリストを追加 | ゼロコストで品質担保の網をかけられる |
| 🟡 中 | OpenAPI Spec 生成とモックサーバーの整備 | フロント・バック並列開発の基盤になる |
| 🟡 中 | Cloud Monitoring ダッシュボードの構築 | 本番デプロイ後に必要になる |
| 🟡 中 | Secret Manager への移行 | 本番運用のセキュリティ要件 |
| 🟢 低 | `/schedule` による定期タスク自動化 | あると便利だが急ぎではない |
| 🟢 低 | コントラクトテストの追加 | OpenAPI Spec 整備後に着手 |
| 🟢 低 | パフォーマンスリグレッションテスト | 機能実装がある程度進んでから |
