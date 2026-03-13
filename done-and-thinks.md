# done-and-thinks

更新日: 2026-03-13

## 現状サマリ

- このリポジトリは `cdk init app --language typescript` 直後の CDK TypeScript テンプレート構成がベース。
- README には「サーバーレス TODO アプリ」の設計方針が詳細に定義されているが、実装コードはまだ最小の雛形段階。
- `done-and-thinks.md` はこれまで未記入だったため、初回の現状整理を記載。

## Done（確認できたこと）

- プロジェクト基本ファイルが作成済み:
	- `bin/learn-cdk-serverless.ts`
	- `lib/learn-cdk-serverless-stack.ts`
	- `test/learn-cdk-serverless.test.ts`
	- `cdk.json`, `tsconfig.json`, `jest.config.js`, `package.json`
- 依存関係は CDK v2 系（`aws-cdk-lib`, `constructs`）と TypeScript/Jest 一式が定義済み。
- npm scripts は最低限定義済み（`build`, `watch`, `test`, `cdk`）。
- スタック実装（`lib/learn-cdk-serverless-stack.ts`）は空で、AWS リソースは未作成。
- テスト（`test/learn-cdk-serverless.test.ts`）はテンプレートのサンプルで、実質未実装。
- README では以下の目標アーキテクチャを明示:
	- Frontend: React + TypeScript + S3 + CloudFront
	- API: API Gateway + Lambda
	- DB: DynamoDB

## Thinks（次にやること）

進捗凡例: `[x] 完了` / `[-] 一部完了` / `[ ] 未着手`

1. 開発環境準備（ローカルツール）
- `[x]` Node.js と npm が利用可能（`cdk init` 実行済み）
- `[ ]` AWS CLI インストールと `aws configure` 実施
- `[x]` CDK は `npx` で利用可能

2. リポジトリ初期設定
- `[x]` ルートの `package.json`, `tsconfig.json`, `.gitignore` は作成済み
- `[ ]` ディレクトリ構成案（`/infrastructure`, `/services/todo-lambda`, `/frontend`）への再編

3. CDK アプリの雛形作成
- `[-]` CDK 雛形は作成済み（現状はルート直下構成）
- `[ ]` `stacks/core-stack.ts` と `stacks/frontend-stack.ts` の雛形作成

4. Lambda 開発ワークフロー整備
- `[ ]` `services/todo-lambda/` の雛形作成（handler, package.json, tsconfig）
- `[ ]` esbuild（または tsup）でのビルド定義

5. フロントエンド scaffold
- `[ ]` `frontend/` に Vite + React + TypeScript プロジェクト作成
- `[ ]` `npm start` / `npm run build` の動作確認

6. Lint / Typecheck / Test の導入
- `[ ]` ESLint, Prettier 設定
- `[ ]` TypeScript 型チェック用スクリプト追加
- `[-]` Jest 設定ファイルは存在するが、実装に紐づくテストは未整備

7. CDK ブートストラップと最初のデプロイ
- `[ ]` `npx cdk bootstrap aws://<ACCOUNT_ID>/<REGION>` 実施
- `[ ]` 最小スタック（DynamoDB + Lambda + API）の `cdk deploy` と動作確認

8. 最低限の IAM ポリシー確認
- `[ ]` Lambda に DynamoDB 最小権限を CDK で定義

9. フロントエンドと API の接続確認（E2E）
- `[ ]` API URL 差し替えで接続確認（ローカル or S3 配置後）

10. CI（任意）
- `[ ]` GitHub Actions 雛形（build -> lint -> test -> cdk synth）追加

### 次の着手順（提案）

- 1) `stacks/core-stack.ts` 相当の最小 CDK 実装（DynamoDB + Lambda + API）
- 2) Lambda handler の最小 CRUD（まずは `GET /todos` と `POST /todos`）
- 3) CDK assertions テスト追加

## メモ

- 今回はユーザー操作によりビルド実行確認（`npm run build`）はスキップされたため、コンパイル成否は未検証。

