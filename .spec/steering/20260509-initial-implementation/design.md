# 実装設計

## 実装アプローチ

以下の順序で実装する。依存関係の少ない下位レイヤーから上位レイヤーへ積み上げる方針をとる。

```
1. インフラ（compose.yaml）
2. データモデル（server/models/）
3. リポジトリ（server/repository/）
4. エンジン（server/engine/）
5. ルーター（server/routers/）＋ server/main.py
6. クライアント（client/）
7. デモデータ（data/）
```

---

## 各コンポーネントの設計方針

### 1. compose.yaml

- OpenSearch・server・client の3サービスを定義する
- OpenSearch は公式イメージをベースに Sudachi プラグインを導入したカスタムイメージ（`docker/opensearch/Dockerfile`）を使用する
- ビルドコンテキストはプロジェクトルート（`.`）に統一し、各サービスの Dockerfile パスを `docker/{service}/Dockerfile` で指定する

### 2. server/models/condition.py

`policy.py` と `plan.py` の両方から参照する共通モデルを定義する。

```
InCondition (type: Literal["in"], values: list[str])
BetweenCondition (type: Literal["between"], lower: str, upper: str)
ComparisonCondition (type: Literal["comparison"], operator: Literal["==", ">", ">=", "<", "<="], value: str)
Condition = Annotated[InCondition | BetweenCondition | ComparisonCondition, Field(discriminator="type")]
```

### 3. server/models/policy.py

Pydantic v2 を使用して以下のモデルを定義する。
`Condition` は `condition.py` からインポートする。

```
Trigger
  type: Literal["query", "always"]
  query: str | None  # type="query" のみ

Action
  type: Literal["filter", "boost"]
  field: str
  condition: Condition
  negate: bool
  weight: float | None  # boost 時必須
  strategy: Literal["override", "merge", "restrict", "additive", "multiplicative"]

Policy
  id: str
  name: str
  description: str
  enabled: bool
  priority: int
  trigger: Trigger
  actions: list[Action]
```

### 4. server/models/plan.py

Pydantic v2 を使用して以下のモデルを定義する。
`Condition` は `condition.py` からインポートする。

```
UserFilter
  field: str
  condition: Condition
  negate: bool = False

ResolveRequest
  query: str
  user_filters: list[UserFilter] | None

FilterPlan
  field: str
  condition: Condition
  negate: bool
  source: str  # ポリシー名 or "user"

BoostPlan
  field: str
  condition: Condition
  negate: bool
  weight: float
  source: list[str]

ExecutionPlan
  original_query: str
  modified_query: str
  filters: list[FilterPlan]
  boosts: list[BoostPlan]
  consumed_phrases: list[str]
  policies_applied: list[str]
```

### 5. server/repository/policy.py

- 起動時にポリシーインデックス（`policies`）が存在しない場合、Percolator マッピングで自動作成する
- ポリシーの保存時に `trigger` の内容から `percolator_query` を生成する
  - `type="query"` → `match_phrase` クエリ（Boundary マーカー付き）
  - `type="always"` → `match_all` クエリ
- `actions` フィールドは `object` 型（`enabled: false`）で格納し、JSON をそのまま保持する
- Percolate 実行時は `priority` 降順でソートして返す

### 6. server/engine/percolator.py

- `query` テキストを `START {query} END` 形式に変換して Percolate リクエストを送る
- `enabled: true` のポリシーのみマッチングする（`filter` clause で絞る）
- マッチしたポリシーを `priority` 降順のリストとして返す

### 7. server/engine/resolver.py

priority 降順のポリシーリストを受け取り、フィールドごとに競合解決を行う。

```
state = {field: resolved_value}  # filter / boost 別に管理

for policy in policies (priority 降順):
  for action in policy.actions:
    if action.field in user_filter_fields:
      skip  # ユーザー指定フィールドはスキップ
    if action.field not in state:
      apply as-is
    else:
      apply strategy (override / merge / restrict / additive / multiplicative)
```

### 8. server/engine/planner.py

- `resolver.py` の出力から `FilterPlan` / `BoostPlan` リストを組み立てる
- `user_filters` を最高優先度の override フィルターとして `FilterPlan` に追加する（`source="user"`）
- `consumed_phrases` は常に空リスト、`modified_query` は `original_query` と同値として返す（フレーズ除去は将来機能。明示的な除去指定を持つポリシーのみ動作させる予定）

### 9. server/routers/policy.py

標準的な FastAPI CRUD ルーターを実装する。

| メソッド | パス | 処理 |
|-|-|-|
| GET | `/policies` | 一覧取得 |
| POST | `/policies` | 作成 |
| GET | `/policies/{id}` | 取得 |
| PUT | `/policies/{id}` | 更新 |
| DELETE | `/policies/{id}` | 削除 |
| PATCH | `/policies/{id}/toggle` | enabled 切り替え |

### 10. server/routers/resolve.py

- `POST /resolve` を受け取り、percolator → resolver → planner の順に処理して `ExecutionPlan` を返す

### 11. server/routers/field.py

- `GET /fields?index={name}`: OpenSearch の `GET /{index}/_mapping` を呼び出してフィールド一覧を返す
- `POST /fields/upload`: JSON ボディからマッピングを読み取り、フィールド一覧を返す

### 12. client/tabs/policy.py

- server の `GET /policies` を呼び出してテーブル表示
- 有効/無効トグル → `PATCH /policies/{id}/toggle`
- 削除ボタン → `DELETE /policies/{id}`
- 「新規作成」ボタン → Tab2（form）へ遷移

### 13. client/tabs/form.py

- 基本情報（name / description / priority / enabled）の入力フィールド
- トリガー種別選択（query / always）。`query` 選択時のみフレーズ入力欄を表示
- アクションの動的追加（`type` 選択に応じて `weight` 入力欄の表示を切り替え）
- `condition` の種別選択（in / between / comparison）に応じて入力欄を動的に切り替え
- 保存 → `POST /policies` or `PUT /policies/{id}`

### 14. client/tabs/field.py

- 方法A: JSON ファイルアップロード → `POST /fields/upload`
- 方法B: インデックス名入力 → `GET /fields?index={name}`
- ロード済みフィールドを `gr.State` に保存し、`tabs/form.py` のフィールド選択肢に反映

### 15. data/ingest.py・data/mapping.json

- `mapping.json`: ESCI プロダクトインデックスの OpenSearch マッピングを定義
- `ingest.py`: parquet を読み込み `product_locale == "jp"` でフィルタして bulk インジェスト

---

## 依存ライブラリの追加（要承認）

現在の `pyproject.toml` に以下の追加が必要。実装開始前に承認を得る。

| ライブラリ | 用途 | 追加先 |
|-|-|-|
| `fastapi` | REST API フレームワーク | server |
| `uvicorn` | ASGI サーバー | server |
| `pandas` | parquet 読み込み | data |
| `pyarrow` | parquet 形式サポート | data |
