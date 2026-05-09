# タスクリスト

## 依存ライブラリの追加

- [ ] `pyproject.toml` に `fastapi`・`uvicorn` を追加
- [ ] `pyproject.toml` に `pandas`・`pyarrow` を追加

## インフラ

- [ ] `compose.yaml` を作成（opensearch / server / client の3サービス）
- [ ] `docker/opensearch/Dockerfile` を作成（Sudachi プラグイン導入）
- [ ] `docker/server/Dockerfile` を作成
- [ ] `docker/client/Dockerfile` を作成

## server/models/

- [ ] `server/models/condition.py` を作成（InCondition / BetweenCondition / ComparisonCondition / Condition）
- [ ] `server/models/policy.py` を作成（Trigger / Action / Policy）
- [ ] `server/models/plan.py` を作成（UserFilter / ResolveRequest / FilterPlan / BoostPlan / ExecutionPlan）

## server/repository/

- [ ] `server/repository/policy.py` を作成
  - [ ] 起動時のポリシーインデックス自動作成（Percolator マッピング）
  - [ ] Policy CRUD（作成・取得・一覧・更新・削除・toggle）
  - [ ] `percolator_query` の生成（query → match_phrase / always → match_all）

## server/engine/

- [ ] `server/engine/percolator.py` を作成
  - [ ] Boundary マーカー付きで Percolate 実行
  - [ ] `enabled: true` のみ対象に priority 降順で返す
- [ ] `server/engine/resolver.py` を作成
  - [ ] user_filters フィールドのスキップ
  - [ ] 競合解決（override / merge / restrict / additive / multiplicative）
- [ ] `server/engine/planner.py` を作成
  - [ ] FilterPlan / BoostPlan リストの組み立て
  - [ ] user_filters を source="user" の FilterPlan として追加
  - [ ] consumed_phrases=[] / modified_query=original_query を返す

## server/routers/ + main.py

- [ ] `server/routers/policy.py` を作成（GET / POST / GET{id} / PUT / DELETE / PATCH toggle）
- [ ] `server/routers/resolve.py` を作成（POST /resolve）
- [ ] `server/routers/field.py` を作成（GET /fields / POST /fields/upload）
- [ ] `server/main.py` を作成（FastAPI アプリ・ルーター登録）

## client/

- [ ] `client/tabs/field.py` を作成（JSON アップロード / OpenSearch スキャン）
- [ ] `client/tabs/form.py` を作成（ポリシー作成・編集フォーム）
- [ ] `client/tabs/policy.py` を作成（ポリシー一覧・toggle・削除）
- [ ] `client/main.py` を作成（Gradio アプリ・タブ登録）

## data/

- [ ] `data/mapping.json` を作成（ESCI プロダクトインデックスのマッピング定義）
- [ ] `data/ingest.py` を作成（ESCI JP データの bulk インジェスト）

## 動作検証

- [ ] `docker compose up` で全サービスが起動することを確認
- [ ] `data/ingest.py` で ESCI JP データを投入
- [ ] Gradio UI（localhost:7860）でポリシーを登録
- [ ] `POST /resolve` で実行計画が正しく返ることを確認
- [ ] 複数ポリシーの競合解決（override / merge / restrict / additive / multiplicative）を手動検証
- [ ] `user_filters` 指定時に対象フィールドのポリシーがスキップされることを確認
