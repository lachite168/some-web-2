# Fullstack Starter

Rust (Axum + SQLx + SQLite) と React / TypeScript のモノレポ型スターターです。
登録・ログイン、ユーザー別のアイテム CRUD、ダークモード、Swagger UI までを一通りつないでいます。

## 技術構成

| 領域             | 構成                                                                   |
| ---------------- | ---------------------------------------------------------------------- |
| フロントエンド   | React 19 / TypeScript 5.9 / Vite 7 / MUI 7 + Emotion                   |
| 状態・ルート     | TanStack Query 5 / Zustand 5 / React Router 7                          |
| 通知・日時       | notistack 3 / dayjs（日本語・相対日時）                                |
| API              | Axum 0.8 / Tokio 1 / tower-http 0.6                                    |
| データベース     | SQLite / SQLx 0.8 / 起動時マイグレーション / WAL                       |
| 認証             | Argon2id / JWT HS256（1時間） / UUID v7                                |
| その他           | thiserror / anyhow / reqwest 0.12 / chrono / dotenvy / tracing         |
| API ドキュメント | utoipa 5 / utoipa-swagger-ui 9（vendored）                             |
| 開発             | npm workspaces / mise / oxlint / Prettier / axum-test / GitHub Actions |
| コンテナ         | Docker マルチステージ / nginx / Compose / SQLite 永続ボリューム        |

依存関係の正確な解決結果は `package-lock.json` と `Cargo.lock` に固定しています。
Axum 0.8 と Swagger UI 9 の互換性を優先しています。reqwest は共有のタイムアウト付きクライアントとして `AppState.http` に用意しています。

## クイックスタート

Node.js 22.12 以上、Rust stable（edition 2024 対応）、C コンパイラが必要です。
Windows では WSL 上で Node.js と Rust の両方を実行する構成を推奨します。

```bash
# mise を利用する場合（初回は設定内容を確認して信頼）
mise trust
mise install

npm ci
cp .env.example .env
# .env の JWT_SECRET を以下で生成した値に置換してください
openssl rand -hex 32

npm run dev
```

- Web: [http://localhost:5173](http://localhost:5173)
- API health: [http://localhost:3000/api/health](http://localhost:3000/api/health)
- Swagger UI: [http://localhost:3000/swagger-ui/](http://localhost:3000/swagger-ui/)
- OpenAPI: [http://localhost:3000/api/openapi.json](http://localhost:3000/api/openapi.json)

最初に画面の「アカウントを新規作成」から登録してください。初期ユーザー・初期パスワードはありません。
JWT_SECRET の未設定・短い値・サンプル値は起動時に拒否します。
ルートで起動すると SQLite の `app.db` が自動生成され、マイグレーションが適用されます。
`DATABASE_URL` の相対パスは実行ディレクトリを基準にします。環境変数の例は `.env.example` を参照してください。

## ディレクトリ

```text
.
├── apps
│   ├── api
│   │   ├── src          # API、認証、エラー、アイテム
│   │   ├── migrations   # バージョン管理する SQL
│   │   └── tests        # インメモリ SQLite の統合テスト
│   └── web
│       └── src          # pages / components / lib / API / Zustand
├── infra/nginx.conf     # SPA fallback / API reverse proxy
├── Cargo.toml           # Cargo workspace
├── package.json         # npm workspaces / 共通タスク
├── .mise.toml
├── Dockerfile
└── compose.yaml
```

フロントエンドは `@/*` → `apps/web/src/*` のパスエイリアスを使えます。
Vite は `/api` と `/swagger-ui` を API にプロキシします。
画面ルートは `/`、`/items/:id`、`/about` です。

## コマンド

| コマンド                                  | 用途                                        |
| ----------------------------------------- | ------------------------------------------- |
| `npm run dev`                             | API と Web を同時起動（片方終了で両方停止） |
| `npm run dev:api` / `npm run dev:web`     | 個別起動                                    |
| `npm run typecheck`                       | TypeScript 型検査                           |
| `npm run lint`                            | oxlint + Clippy（警告もエラー）             |
| `npm test`                                | API 統合テスト                              |
| `npm run format` / `npm run format:check` | Prettier + rustfmt                          |
| `npm run build`                           | Web + API の本番ビルド                      |
| `mise run check`                          | 型・lint・format・テストを一括実行          |

## API と認証

| Method             | Path                 | 用途                        |
| ------------------ | -------------------- | --------------------------- |
| GET                | `/api/health`        | DB 接続を含むヘルスチェック |
| POST               | `/api/auth/register` | 登録（email / password）    |
| POST               | `/api/auth/login`    | JWT 発行                    |
| GET                | `/api/auth/me`       | ログインユーザー            |
| GET / POST         | `/api/items`         | 一覧・作成                  |
| GET / PUT / DELETE | `/api/items/{id}`    | 詳細・更新・削除            |

アイテムの入力: `{ "title": "Hello", "description": "", "completed": false }`。
PUT は置換更新です。title は前後空白を除き1〜200文字、description は5000文字以内。
パスワードは12〜128バイト。メールアドレスは前後空白を除去して小文字で保存します。
認証 API のレスポンスは `{ token, user }`。以降は `Authorization: Bearer <token>` を送信します。
Swagger UI の Authorize には token のみを入力します。

トークンはブラウザのメモリにのみ保持します。再読み込み時は再ログインが必要です。
期限切れなどで401になった場合もログイン画面に戻ります。ログアウトはブラウザ内のセッションを破棄します。
テーマ設定のみ localStorage に保存します。ユーザーが切り替わると Query キャッシュを破棄します。
各 CRUD クエリは所有ユーザー ID で絞り込み、他ユーザーのアイテムは404を返します。
ドメインエラーは `{ code, message }`。不正な JSON など Axum の抽出エラーはフレームワーク標準形式です。
SQLx は実行時クエリを利用するため、ビルド時の DB / `.sqlx` メタデータ準備は不要です。

## Docker

ルートの `.env` にランダムな JWT_SECRET を設定してから実行します。

```bash
docker compose up --build
# 終了
docker compose down
```

Web は [http://localhost:8080](http://localhost:8080)、API / Swagger は localhost:3000。
nginx が API を同一オリジンでプロキシし、画面の深い URL への直接アクセスにも対応します。
DB は `sqlite-data` ボリュームの `/data/app.db` に保存されます。
`docker compose down` で DB は保持されます。`docker compose down -v` は DB を削除します。
Docker 内の API は非 root ユーザーで動作し、SIGTERM で graceful shutdown します。
SQLite を使うため、まずは単一 API インスタンスで運用してください。

## 拡張時のポイント

このテンプレートの認証は出発点です。公開運用する場合は、用途に応じて HTTPS、ログインのレート制限、
メール確認、パスワード再設定、JWT 失効・更新の仕組みを追加してください。
JWT_SECRET を変更すると既存トークンはすべて無効になります。
一覧は全件取得のため、データ量が増えたらページネーションを追加してください。
DB をバックアップする際は稼働中の SQLite WAL を考慮し、SQLite のバックアップ API などを利用してください。

## 仕様の参照先

- [Vite の実行環境](https://vite.dev/guide/)
- [Axum のルーティング](https://docs.rs/axum/0.8.9/axum/struct.Router.html)
- [Swagger UI の Axum 統合](https://docs.rs/utoipa-swagger-ui/9.0.2/utoipa_swagger_ui/)
