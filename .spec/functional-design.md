# 機能設計書

## システム構成図

```mermaid
graph TD
    Admin[管理者] --> UI[government\nWeb UI]
    User[ユーザー] --> API[検索API]
    UI -->|ポリシー操作| Server[government\nAPI]
    Server -->|CRUD| PolicyIdx[(OpenSearch\nPolicy Index)]
    Server -->|Mapping取得| SearchIdx[(OpenSearch\nSearch Index)]
    API -->|実行計画取得| Server
    API -->|情報検索| SearchIdx
```

## コンポーネント設計

### government Web UI（管理画面）

管理者がポリシーを操作するためのデモ用Webインターフェース。government APIのみを介して操作し、OpenSearchへの直接接続は持たない。

| モジュール | 責務 |
|-|-|
| `main.py` | UIアプリの組み立て・起動 |
| `tabs/policy.py` | ポリシー一覧の表示・有効無効切り替え・削除 |
| `tabs/form.py` | ポリシーの作成・編集フォーム |
| `tabs/field.py` | 検索対象インデックスのフィールド情報ロード |

### government API（マイクロサービス）

ポリシーのCRUDと実行計画生成を担うサービス。検索APIから `POST /resolve` を呼び出すことで、検索アプリはガバナンスレイヤーを利用できる。

| モジュール | 責務 |
|-|-|
| `main.py` | APIアプリの組み立て・ルーター登録 |
| `routers/policy.py` | Policy CRUDエンドポイント |
| `routers/resolve.py` | 実行計画生成エンドポイント |
| `routers/field.py` | フィールド情報取得エンドポイント |
| `engine/percolator.py` | ポリシーマッチングの実行 |
| `engine/resolver.py` | 競合解決ロジック |
| `engine/planner.py` | 実行計画の組み立て |
| `models/condition.py` | Conditionモデル定義（共通） |
| `models/policy.py` | Policy・Actionモデル定義 |
| `models/plan.py` | ResolveRequest・ExecutionPlanモデル定義 |
| `repository/policy.py` | Policy IndexのCRUD操作 |

## データモデル定義

### Policy

```mermaid
erDiagram
    Policy {
        string id PK
        string name
        string description
        boolean enabled
        integer priority
    }
    Policy ||--|| Trigger : trigger
    Policy ||--o{ Action : actions
    Trigger {
        string type
        string query
    }
    Action {
        string type
        string field
        boolean negate
        float weight
        string strategy
    }
    Action ||--|| Condition : condition
    Condition {
        string type
    }
    Condition ||--o| InCondition : "type=in"
    Condition ||--o| BetweenCondition : "type=between"
    Condition ||--o| ComparisonCondition : "type=comparison"
    InCondition {
        list values
    }
    BetweenCondition {
        string lower
        string upper
    }
    ComparisonCondition {
        string operator
        string value
    }
```

#### Trigger

ポリシーがいつ発動するかを定義する。

| フィールド | 型 | 説明 |
|-|-|-|
| type | `"query"` \| `"always"` | トリガー種別 |
| query | string? | `query` の場合: マッチさせるフレーズ |

| type | 発動条件 | 用途例 |
|-|-|-|
| `query` | クエリテキストが指定フレーズを含む | 「Nike」を含むクエリにブランドフィルタを適用 |
| `always` | クエリ内容を問わず常に発動 | 全クエリに対して特定フィールドのブーストを適用 |

#### Action

アクションの種別（`type`）に応じてUIの入力欄を切り替える。

| フィールド | 型 | 説明 |
|-|-|-|
| type | `"filter"` \| `"boost"` | アクション種別。UIの入力制御・解決ロジックの分岐に使用 |
| field | string | 対象フィールド名 |
| condition | Condition | マッチ条件（後述） |
| negate | bool | `true` のとき条件を反転。OpenSearch の `must_not` clause を生成 |
| weight | float? | ブースト係数（1.0以上）。`type=boost` 時は必須 |
| strategy | `"override"` \| `"merge"` \| `"restrict"` \| `"additive"` \| `"multiplicative"` | 競合解決戦略 |

| type | 有効な strategy | weight |
|-|-|-|
| `filter` | `override` / `merge` / `restrict` | 省略可（将来の filter 拡張戦略で使用される可能性あり） |
| `boost` | `override` / `additive` / `multiplicative` | 必須 |

#### Condition

フィールド型と比較方法に応じて以下の3クラスから選択する。UIではoperatorの選択に応じて入力欄の数・種類を動的に切り替える。

**InCondition** — 複数値のいずれかに一致（keyword / 文字列向け）

| フィールド | 型 | 説明 |
|-|-|-|
| values | list[string] | マッチさせる値のリスト |

**BetweenCondition** — 範囲内に一致（数値向け）

| フィールド | 型 | 説明 |
|-|-|-|
| lower | string | 下限値（数値フィールドの場合も文字列で渡し実行時にキャスト） |
| upper | string | 上限値 |

**ComparisonCondition** — 単一値との比較（数値 / 文字列向け）

| フィールド | 型 | 説明 |
|-|-|-|
| operator | `"=="` \| `">"` \| `">="` \| `"<"` \| `"<="` | 比較演算子 |
| value | string | 比較値 |

### ResolveRequest

| フィールド | 型 | 説明 |
|-|-|-|
| query | string | ユーザーのテキストクエリ |
| user_filters | list[UserFilter]? | ユーザー指定条件（ファセット等）。省略可 |

#### UserFilter

| フィールド | 型 | 説明 |
|-|-|-|
| field | string | 対象フィールド名 |
| condition | Condition | マッチ条件（InCondition / BetweenCondition / ComparisonCondition） |
| negate | bool? | `true` のとき条件を反転。省略時は `false` |

### ExecutionPlan

| フィールド | 型 | 説明 |
|-|-|-|
| original_query | string | 入力クエリ（変更前） |
| modified_query | string | consumed_phrases 除去後のクエリ |
| filters | list[FilterPlan] | 適用するフィルタ一覧 |
| boosts | list[BoostPlan] | 適用するブースト一覧 |
| consumed_phrases | list[string] | クエリから除去されたフレーズ |
| policies_applied | list[string] | 発動したポリシー名一覧 |

#### FilterPlan

| フィールド | 型 | 説明 |
|-|-|-|
| field | string | フィールド名 |
| condition | Condition | 適用するマッチ条件。呼び出し元が `terms` / `range` / `term` クエリを選択する基準 |
| negate | bool | `true` のとき `must_not` clause を生成 |
| source | string | 発動元ポリシー名（`"user"` の場合はユーザー指定） |

#### BoostPlan

| フィールド | 型 | 説明 |
|-|-|-|
| field | string | フィールド名 |
| condition | Condition | ブースト対象ドキュメントのマッチ条件 |
| negate | bool | `true` のとき `must_not` clause を生成 |
| weight | float | 最終的なブースト係数 |
| source | list[string] | 発動元ポリシー名一覧（複数が合成された場合） |

## 処理フロー

### resolve フロー

```mermaid
sequenceDiagram
    participant User as ユーザー
    participant API as 検索API
    participant Server as government API
    participant OS as OpenSearch

    User->>API: 検索リクエスト（クエリ + ファセット条件）
    API->>Server: POST /resolve\n{ query, user_filters? }
    Server->>OS: ポリシーマッチング
    OS-->>Server: マッチしたポリシー一覧（priority降順）
    Server->>Server: user_filtersを最高優先度overrideとして注入
    Server->>Server: ポリシーをpriority降順で競合解決
    Server->>Server: ExecutionPlanを組み立て
    Server-->>API: ExecutionPlan
    API->>OS: ExecutionPlanを適用した検索クエリを実行
    OS-->>API: 検索結果
    API-->>User: 検索結果
```

### 競合解決フロー

```mermaid
flowchart TD
    Start([ポリシー一覧\npriority降順]) --> HasUserFilter{user_filterが\n対象フィールドを\n指定済み？}
    HasUserFilter -->|Yes| Skip[このフィールドの\nポリシーアクションをスキップ]
    HasUserFilter -->|No| HasExisting{同フィールドの\n結果が既に存在？}
    HasExisting -->|No| Apply[そのまま適用]
    HasExisting -->|Yes| Resolve{strategy}
    Resolve -->|override| Override[高優先度の値を採用\n低優先度を破棄]
    Resolve -->|merge| Merge[valuesをOR結合]
    Resolve -->|restrict| Restrict[valuesのAND\n共通部分のみ残す]
    Resolve -->|additive| Additive[weightを加算]
    Resolve -->|multiplicative| Multi[weightを乗算]
    Skip --> Next
    Apply --> Next
    Override --> Next
    Merge --> Next
    Restrict --> Next
    Additive --> Next
    Multi --> Next([次のポリシーへ])
```

### ポリシーマッチング

ポリシーマッチングは通常の検索と逆方向に動作する。各ポリシーが「保存されたクエリ」としてインデックスに格納され、入力テキストに対してどのクエリがマッチするかを一括評価する。

誤マッチ防止のため、入力テキストはBoundaryマーカー（`START {query} END`）で囲んでマッチングを行う。これにより、たとえば「oranges」ポリシーが「orange marmalade」に誤ってマッチすることを防ぐ。

## API設計

### Policy CRUD

| メソッド | パス | 説明 |
|-|-|-|
| GET | `/policies` | ポリシー一覧取得 |
| POST | `/policies` | ポリシー作成 |
| GET | `/policies/{id}` | ポリシー取得 |
| PUT | `/policies/{id}` | ポリシー更新 |
| DELETE | `/policies/{id}` | ポリシー削除 |
| PATCH | `/policies/{id}/toggle` | 有効/無効切り替え |

### 実行計画生成

| メソッド | パス | 説明 |
|-|-|-|
| POST | `/resolve` | クエリを受け取り実行計画を返す |

### フィールド情報

| メソッド | パス | 説明 |
|-|-|-|
| GET | `/fields?index={name}` | 指定インデックスのフィールド一覧をスキャン |
| POST | `/fields/upload` | インデックスマッピングのJSONをアップロード |

## 画面設計

### 全体レイアウト

```
┌─────────────────────────────────────────────────────────────┐
│  government  [ポリシー一覧] [ポリシー作成・編集] [フィールド設定]  │
├─────────────────────────────────────────────────────────────┤
│  （各タブのコンテンツ）                                         │
└─────────────────────────────────────────────────────────────┘
```

### Tab1: ポリシー一覧

```
┌──────────────────────────────────────────────────────┐
│  [+ 新規作成]                                         │
│                                                      │
│  名前          説明         優先度  有効   操作          │
│  ──────────────────────────────────────────────────  │
│  nike-filter  Nikeブランド   100  [ON ]  [編集][削除]   │
│  cheap-boost  安い商品       50   [OFF]  [編集][削除]   │
│  ...                                                 │
└──────────────────────────────────────────────────────┘
```

### Tab2: ポリシー作成・編集

```
┌──────────────────────────────────────────────────────┐
│  名前        [                    ]                   │
│  説明        [                    ]                   │
│  優先度      [100]   有効 [✓]                          │
│                                                      │
│  マッチ条件                                            │
│  フレーズ    [Nike                ]                   │
│                                                      │
│  アクション                        [+ アクション追加]    │
│  ┌────────────────────────────────────────────────┐  │
│  │ 種別[filter▼] フィールド[product_brand▼]         │  │
│  │ 条件[in▼] 値 [Nike              ]               │  │
│  │ 否定[□] 競合戦略[override▼]            [削除]     │  │
│  └────────────────────────────────────────────────┘  │
│                                                      │
│  [保存]  [キャンセル]                                  │
└──────────────────────────────────────────────────────┘
```

### Tab3: フィールド設定

```
┌──────────────────────────────────────────────────────┐
│  方法A: JSONアップロード                                │
│  [ファイルを選択]  [読み込む]                            │
│                                                      │
│  方法B: インデックスから直接スキャン                       │
│  インデックス名 [esci-products-jp  ]  [スキャン]         │
│                                                      │
│  ロード済みフィールド                                   │
│  ──────────────────────────────────────              │
│  product_id        keyword                           │
│  product_title     text                              │
│  product_brand     keyword                           │
│  product_color     keyword                           │
│  ...                                                 │
└──────────────────────────────────────────────────────┘
```
