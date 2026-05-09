# リポジトリ構造定義書

## ディレクトリ構成

```
government/
├── client/                        # Gradio 管理UI
│   ├── main.py                    # アプリの組み立て・起動
│   └── tabs/
│       ├── policy.py              # Tab1: ポリシー一覧
│       ├── form.py                # Tab2: ポリシー作成・編集フォーム
│       └── field.py               # Tab3: フィールド情報ロード
│
├── server/                        # FastAPI マイクロサービス
│   ├── main.py                    # アプリの組み立て・ルーター登録
│   ├── routers/
│   │   ├── policy.py              # Policy CRUD エンドポイント
│   │   ├── resolve.py             # 実行計画生成エンドポイント
│   │   └── field.py               # フィールド情報取得エンドポイント
│   ├── engine/
│   │   ├── percolator.py          # ポリシーマッチング（OpenSearch Percolate）
│   │   ├── resolver.py            # 競合解決ロジック
│   │   └── planner.py             # 実行計画の組み立て
│   ├── models/
│   │   ├── condition.py           # Condition モデル定義（共通）
│   │   ├── policy.py              # Policy・Action モデル定義
│   │   └── plan.py                # ResolveRequest・ExecutionPlan モデル定義
│   └── repository/
│       └── policy.py              # Policy Index の CRUD 操作
│
├── data/                          # デモデータ管理
│   ├── ingest.py                  # ESCI JP データのインジェストスクリプト
│   └── mapping.json               # ESCI プロダクトインデックスの OpenSearch マッピング
│
├── docker/                        # Dockerfile 管理
│   ├── client/
│   │   └── Dockerfile             # client イメージビルド定義
│   ├── server/
│   │   └── Dockerfile             # server イメージビルド定義
│   └── opensearch/
│       └── Dockerfile             # Sudachi プラグイン導入済み OpenSearch イメージ
│
├── .spec/                         # 設計ドキュメント
│   ├── product-requirements.md
│   ├── functional-design.md
│   ├── architecture.md
│   ├── repository-structure.md
│   ├── development-guidelines.md
│   ├── glossary.md
│   └── steering/                  # 作業単位のドキュメント
│       └── [YYYYMMDD]-[title]/
│           ├── requirements.md
│           ├── design.md
│           ├── tasks.md
│           ├── blockers.md        # オプション
│           └── decisions.md       # オプション
│
├── compose.yaml                   # Docker Compose 定義
├── pyproject.toml                 # 依存関係・プロジェクト設定
├── CLAUDE.md                      # プロジェクトメモリ（開発ルール）
└── README.md
```

## ディレクトリの役割

### `client/`

Gradio ベースの管理UI。government API のみを介して操作し、OpenSearch への直接接続は持たない。

| パス | 役割 |
|-|-|
| `main.py` | Gradio アプリの組み立てと起動。タブを束ねるエントリーポイント |
| `tabs/policy.py` | ポリシー一覧の表示・有効無効切り替え・削除 |
| `tabs/form.py` | ポリシーの作成・編集フォーム。アクションの動的追加を含む |
| `tabs/field.py` | フィールド情報のロード（JSON アップロード / OpenSearch スキャン） |

### `server/`

FastAPI ベースのマイクロサービス。ポリシー CRUD と実行計画生成を担う。

| パス | 役割 |
|-|-|
| `main.py` | FastAPI アプリの組み立てとルーター登録 |
| `routers/policy.py` | Policy CRUD エンドポイントの定義 |
| `routers/resolve.py` | `POST /resolve` エンドポイントの定義 |
| `routers/field.py` | フィールド情報取得エンドポイントの定義 |
| `engine/percolator.py` | OpenSearch Percolate API を呼び出してポリシーをマッチング |
| `engine/resolver.py` | priority 順に競合解決戦略（override / merge / restrict / additive / multiplicative）を適用 |
| `engine/planner.py` | 解決済みアクションから ExecutionPlan を組み立て |
| `models/condition.py` | InCondition / BetweenCondition / ComparisonCondition / Condition の Pydantic モデル定義（共通） |
| `models/policy.py` | Policy / Trigger / Action の Pydantic モデル定義 |
| `models/plan.py` | ResolveRequest / UserFilter / ExecutionPlan / FilterPlan / BoostPlan の Pydantic モデル定義 |
| `repository/policy.py` | OpenSearch Policy Index の CRUD 操作とインデックス初期化 |

### `data/`

デモ用データの管理。ESCI 日本語データセットのインジェストに使用する。

| パス | 役割 |
|-|-|
| `ingest.py` | parquet ファイルを読み込み、`product_locale == "jp"` でフィルタして OpenSearch へ投入 |
| `mapping.json` | ESCI プロダクトインデックスの OpenSearch マッピング定義 |

### `docker/`

各サービスの Dockerfile を集約する。アプリケーションコードと分離して管理する。

| パス | 役割 |
|-|-|
| `docker/client/Dockerfile` | Gradio UI のイメージビルド定義 |
| `docker/server/Dockerfile` | FastAPI サービスのイメージビルド定義 |
| `docker/opensearch/Dockerfile` | Sudachi プラグイン導入済み OpenSearch イメージのビルド定義 |

### `.spec/`

設計ドキュメントの置き場。永続的ドキュメントと作業単位のドキュメントに分類される（詳細は `CLAUDE.md` 参照）。

## ファイル配置ルール

- Dockerfile はすべて `docker/` 以下に集約し、アプリケーションコードと分離する
- compose.yaml のビルドコンテキストはプロジェクトルート（`.`）とし、Dockerfile パスを `docker/{service}/Dockerfile` で指定する
- `docker/opensearch/Dockerfile` は OpenSearch 公式イメージをベースに Sudachi プラグインをインストールしてビルドする
- `server/` 内のレイヤー間依存方向: `routers` → `engine` → `repository` / `models`。逆方向の依存は持たない
- `data/` は開発・デモ用途のスクリプト置き場であり、サービスコードから参照しない
- 設計ドキュメントはすべて `.spec/` 以下に置き、プロジェクトルートに散在させない
