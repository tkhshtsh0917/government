# 技術仕様書

## 技術スタック

### ランタイム・言語

| 項目 | 採用技術 | バージョン |
|-|-|-|
| 言語 | Python | ≥ 3.12.13 |
| パッケージマネージャー | uv | 最新安定版 |

### サーバー（`server/`）

| 項目 | 採用技術 | 役割 |
|-|-|-|
| Webフレームワーク | FastAPI | REST API 定義・バリデーション |
| ASGIサーバー | Uvicorn | リクエスト処理・起動 |
| データバリデーション | Pydantic v2 | リクエスト・レスポンスモデル定義 |
| OpenSearch クライアント | opensearch-py | ポリシーストア・フィールドスキャン |

### クライアント（`client/`）

| 項目 | 採用技術 | 役割 |
|-|-|-|
| UI フレームワーク | Gradio | 管理画面（PoC用デモUI） |
| サーバー通信 | httpx（Gradio内蔵） | government API との REST 通信 |

### インフラ・ミドルウェア

| 項目 | 採用技術 | バージョン |
|-|-|-|
| 検索エンジン・ポリシーストア | OpenSearch | 3.5.0 |
| コンテナオーケストレーション | Docker Compose | Compose v2 |

### 開発ツール

| 項目 | 採用技術 | 役割 |
|-|-|-|
| リンター・フォーマッター | Ruff | 静的解析・コードスタイル統一 |

---

## OpenSearch インデックス設計

### ポリシーインデックス

**インデックス名:** `policies`

Percolator インデックスとしてポリシーを保存する。

```json
{
  "mappings": {
    "properties": {
      "percolator_query": { "type": "percolator" },
      "policy_id":        { "type": "keyword" },
      "name":             { "type": "text" },
      "description":      { "type": "text" },
      "enabled":          { "type": "boolean" },
      "priority":         { "type": "integer" },
      "trigger":          { "type": "object", "enabled": false },
      "actions":          { "type": "object", "enabled": false }
    }
  }
}
```

**Percolate 時の入力テキスト形式:**

誤マッチ防止のため Boundary マーカーで囲む。

```
START {query} END
```

例: `"Nike スニーカー"` → `"START Nike スニーカー END"`

### 検索対象インデックス

検索対象インデックス（ESCI 日本語データ等）は government が管理せず、フィールドのスキャンのみを行う。

---

## デモデータ

### ESCI 日本語データセット

| 項目 | 内容 |
|-|-|
| ソース | [amazon-science/esci-data](https://github.com/amazon-science/esci-data) |
| 対象ファイル | `shopping_queries_dataset_products.parquet` |
| フィルター条件 | `product_locale == "jp"` |
| インジェストツール | `data/ingest.py`（pandas + pyarrow） |

**インデックスフィールド（`data/mapping.json`）:**

| フィールド | 型 | 備考 |
|-|-|-|
| `product_id` | keyword | |
| `product_title` | text | 日本語アナライザー |
| `product_description` | text | |
| `product_bullet_point` | text | |
| `product_brand` | keyword + text | ファセット・フィルター用 |
| `product_color` | keyword + text | ファセット・フィルター用 |

---

## インフラ構成

### Docker Compose サービス構成

詳細は `compose.yaml` を参照。

| サービス | Dockerfile | 公開ポート | 依存 |
|-|-|-|-|
| `opensearch` | `docker/opensearch/Dockerfile` | 9200 | — |
| `server` | `docker/server/Dockerfile` | 8000 | opensearch |
| `client` | `docker/client/Dockerfile` | 7860 | server |

ビルドコンテキストはすべてプロジェクトルート（`.`）。`opensearch` は公式イメージ（`opensearchproject/opensearch:3.5.0`）をベースに Sudachi プラグインを追加したカスタムイメージ。

### 環境変数

| 変数名 | 対象サービス | 説明 |
|-|-|-|
| `OPENSEARCH_URL` | server | OpenSearch のベース URL |
| `SERVER_URL` | client | government API のベース URL |

---

## 技術的制約

- **ローカル環境完結**: PoC として Docker Compose のみで動作し、クラウドサービスへの依存は持たない
- **セキュリティ無効化**: OpenSearch の Security Plugin は無効化（`DISABLE_SECURITY_PLUGIN=true`）し、ローカル開発を簡略化する
- **シングルテナント**: 1 デプロイメントにつき 1 サービスに対応。Namespace による分離は行わない
- **依存ライブラリの追加・変更は事前承認制**: `pyproject.toml` への変更は必ず提案し、承認を得てから実施する

---

## 非機能要件

| 項目 | 要件 |
|-|-|
| 汎用性 | 特定ドメインに依存せず、任意の OpenSearch インデックスに対して適用可能 |
| 拡張性 | 戦略選択・マルチステージ検索・LLM 連携を将来追加できる設計とする |
| 説明可能性 | 実行計画に発動ポリシー情報を含め、デバッグ・監査を容易にする |
| 軽量性 | ローカル環境で Docker Compose のみで完結して動作する |
