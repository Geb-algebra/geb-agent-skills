---
name: rest-api-design
description: UI、AI Agent、他サービスなど任意のクライアントが共通の契約で利用する REST API の設計、実装、変更、レビューに適用する。リソース指向のエンドポイント、JSON:API の入出力とエラー、ストリームとファイル、Bearer トークンの受け渡し、OpenTelemetry のログと分散トレースを規定する。
---

# REST API Design

## 適用範囲

この Context Skill は、サービスの機能を HTTP で公開する REST API に適用する。API の契約は、呼び出し元の画面構成やクライアントの種類に依存しない。

## 不変条件

### リソースと操作

- URL はサービスが公開するコレクション、個別リソース、リソースに紐づく操作を表す。画面専用の `/screen-1-data` のようなエンドポイントは作らない。
- たとえばプロジェクト一覧は `GET /projects`、個別取得は `GET /projects/{id}`、作成は `POST /projects`、部分更新は `PATCH /projects/{id}`、削除は `DELETE /projects/{id}` で表す。公開する操作に対応するメソッドを使う。
- CRUD で表せない状態変更は、`POST /projects/{id}/publish` のように対象リソースに紐づくカスタムアクションとして表し、入力、成功時のステータスと出力、失敗時の応答を API 契約に明示する。

### 入出力とエラー

- JSON のリクエストとレスポンスは、エラー応答も含めて [JSON:API 1.1](https://jsonapi.org/format/) に従う。
- ファイル転送や AI のストリーミングなど、非 JSON の本文には実際の形式に合うメディアタイプを使う。たとえば SSE は `text/event-stream` を使う。レスポンス開始前のエラーは JSON:API 形式で返す。開始後の失敗は、エラーイベントや転送の中断など、クライアントがその形式で検知できる方法を契約に定める。

### 認証情報の受け渡し

- 保護対象 API では、クライアントの種類を問わず HTTPS 上の `Authorization: Bearer <token>` ヘッダーで認証情報を渡す。トークンを URL やリクエスト本文に含めない。
- トークンの取得・発行・検証方式と、利用者やサービスの認証方法は各プロジェクトで定める。

[Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750.html)

### ログと分散トレース

- OpenTelemetry で API のログとトレースを計測する。サービス間で [W3C Trace Context](https://www.w3.org/TR/trace-context/) を伝播し、リクエストをエンドツーエンドで追跡して各サービスのログと相関できるようにする。
- 認証情報をログやトレースに記録しない。
