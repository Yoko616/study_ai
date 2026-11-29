# Invoice SaaS

請求書の作成・送付・入金管理を行う SaaS。本ファイルは AI コーディングエージェント向けの地図である。

## 技術スタック

- TypeScript + Node.js（Express）、データベースは PostgreSQL（Prisma）
- フロントエンドは React + Vite
- テストは Vitest（単体）と Playwright（E2E）

## ディレクトリ構成

- `src/features/` ― 機能ごとのコード（invoice: 請求書、user: ユーザー管理）
- `src/lib/` ― 機能横断の共通処理（ログなど）
- `tests/` ― 単体テスト（unit/）と E2E テスト（e2e/）
- `docs/rules/` ― 開発ルール。作業前に下表の該当ファイルを読むこと

## 主要コマンド

- `npx vitest run` / `npx playwright test` ― テスト実行
- `npm run build` ― ビルド
- `npm run lint` ― リント

## 開発ルールの適用

ファイルを読む・変更する・レビューするときは、対象パスに一致するルールを先に読む。
複数一致した場合はすべて適用する。

| 対象 | 必ず読むルール |
| --- | --- |
| `src/**` | `docs/rules/architecture.md` |
| `tests/**`, `e2e/**`, テストの追加・変更 | `docs/rules/testing.md` |
| プルリクエスト前・レビュー実行時 | `docs/rules/review.md` |

- ルールと仕様書が矛盾した場合は、推測で進めず作業を止めて矛盾を報告する
