# 開発ガイドライン

## コーディング規約

### 共通

- Python バージョン: **3.12 以上**
- リンター・フォーマッター: **Ruff**（設定は `pyproject.toml` で管理）
- コード変更後は必ず `ruff check` と `ruff format` を実行する
- 型ヒントを必ず付与する（`Any` の使用は原則禁止）

### サーバー（`server/`）

- Pydantic v2 のモデルを使用してリクエスト・レスポンスのバリデーションを行う
- 判別共用体（discriminated union）には `Annotated` + `Field(discriminator=...)` を使用する
- OpenSearch クライアントは `repository/` レイヤーのみが使用する。`engine/` や `routers/` から直接呼び出さない
- 環境変数は `os.environ` で直接取得せず、起動時に設定クラスにまとめて読み込む

### クライアント（`client/`）

- government API との通信はすべて `httpx` 経由で行う。OpenSearch への直接接続は持たない
- Gradio コンポーネントの状態管理は `gr.State` を使用する

---

## 命名規則

| 対象 | 規則 | 例 |
|-|-|-|
| モジュール・ファイル | `snake_case` | `policy.py`, `planner.py` |
| クラス | `PascalCase` | `Policy`, `FilterPlan`, `InCondition` |
| 関数・メソッド | `snake_case` | `resolve_policy`, `get_fields` |
| 変数・引数 | `snake_case` | `user_filters`, `policy_id` |
| 定数 | `UPPER_SNAKE_CASE` | `INDEX_NAME` |
| Pydantic モデルフィールド | `snake_case` | `original_query`, `policies_applied` |
| API パス | `kebab-case` | `/policies/{id}/toggle` |
| OpenSearch インデックス名 | `kebab-case` | `policies` |

---

## テスト規約

初期スコープ（PoC）ではテストは必須としない。実装の動作検証は以下の手順で行う。

1. `docker compose up` で OpenSearch / server / client を起動
2. `data/ingest.py` で ESCI JP データをインジェスト
3. Gradio UI（`localhost:7860`）でポリシーを登録
4. `POST /resolve` に対してリクエストを送り実行計画を確認
5. 複数ポリシーの競合解決動作を手動で検証

---

## Git 規約

### ブランチ戦略

- `main` ブランチを唯一のブランチとして使用する（PoC フェーズ）
- 必要に応じてフィーチャーブランチを切る場合は `feat/[title]` の形式とする

### コミットメッセージ

```
<type>: <summary>

[body（任意）]
```

| type | 用途 |
|-|-|
| `feat` | 新機能の追加 |
| `fix` | バグ修正 |
| `refactor` | 動作を変えないリファクタリング |
| `docs` | ドキュメントのみの変更 |
| `chore` | ビルド・設定・依存関係の変更 |

### 依存ライブラリの管理

- `pyproject.toml` への依存ライブラリの追加・変更・削除は必ず事前に提案し、承認を得てから実施する
- 追加の際は追加理由と代替案の有無を明示する
