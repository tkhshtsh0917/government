# ユビキタス言語定義

## ドメイン用語

### ガバナンスレイヤー / Governance Layer

ユーザーのクエリと検索エンジンの間に置かれる制御平面。ビジネスポリシーに基づいて検索の振る舞いを動的に制御する。government サービス全体を指す概念。

### 制御平面 / Control Plane

ガバナンスレイヤーの別称。クエリを受け取り、ポリシーを評価し、実行計画を返す。

### Zero-Deploy

エンジニアのコード変更・デプロイを必要とせず、ビジネス担当者がポリシーの操作のみで検索の振る舞いを変更できる状態。本プロダクトが目指す核心的な価値。

---

## モデル用語

### Policy（ポリシー）

ビジネスルールの管理単位。1つのトリガーと1つ以上のアクションで構成される。有効・無効の切り替えと優先度（`priority`）の設定をサポートする。

### Trigger（トリガー）

ポリシーがいつ発動するかを定義する。

| 値 | 発動条件 |
|-|-|
| `query` | クエリテキストが指定フレーズを含む場合に発動 |
| `always` | クエリ内容を問わず常に発動 |

### Action（アクション）

ポリシーが発動したときにフィールドに対して行う操作。`type` によって filter と boost の2種類に分かれる。

| 値 | 内容 |
|-|-|
| `filter` | 条件に合致しないドキュメントを除外する |
| `boost` | 条件に合致するドキュメントのスコアを調整する |

### Condition（条件）

Action が対象とするドキュメントのマッチング条件。フィールド型と比較方法に応じて3つのサブクラスから選択する。

| クラス | 用途 | 主なフィールド |
|-|-|-|
| `InCondition` | 複数値のいずれかに一致（keyword / 文字列向け） | `values: list[str]` |
| `BetweenCondition` | 範囲内に一致（数値向け） | `lower: str`, `upper: str` |
| `ComparisonCondition` | 単一値との比較（数値 / 文字列向け） | `operator`, `value: str` |

### Priority（優先度）

ポリシーの優先順位を表す整数値。値が大きいほど高優先度。複数ポリシーが競合した際の解決順序を決定する。

### Strategy（競合解決戦略）

同一フィールドに複数のポリシーが競合した場合の解決方法。

| 値 | 対象 | 動作 |
|-|-|-|
| `override` | filter / boost | 高優先度の値のみ採用し、低優先度を破棄 |
| `merge` | filter | 両者の values を OR 結合 |
| `restrict` | filter | 両者の values の AND（共通部分のみ残す） |
| `additive` | boost | weight を加算 |
| `multiplicative` | boost | weight を乗算 |

### Percolator（パーコレーター）

OpenSearch の機能。通常の検索とは逆に、ドキュメントではなくクエリをインデックスに格納し、入力テキストに対してどのクエリがマッチするかを一括評価する。government ではポリシーマッチングに使用する。

### Boundary Marker（バウンダリーマーカー）

Percolate 時の誤マッチを防ぐために入力テキストを囲む文字列。`START {query} END` の形式で使用する。

---

## リクエスト / レスポンス用語

### ResolveRequest

`POST /resolve` のリクエストボディ。ユーザーのテキストクエリと、オプションのユーザー指定条件（`user_filters`）を含む。

### UserFilter（ユーザー指定条件）

ファセット選択等によりユーザーが明示的に指定した検索条件。最高優先度の override として処理され、同フィールドへのポリシーアクションはスキップされる。

### ExecutionPlan（実行計画）

`POST /resolve` のレスポンス。適用するフィルター・ブースト・発動ポリシー情報・修正後クエリを含む。呼び出し元がこれをもとに OpenSearch クエリを組み立てる。

### FilterPlan

ExecutionPlan 内の個別フィルター情報。`source` が `"user"` の場合はユーザー指定条件に由来する。

### BoostPlan

ExecutionPlan 内の個別ブースト情報。複数ポリシーが合成された場合、`source` は複数のポリシー名を持つ。

### consumed_phrases（消費フレーズ）

`query` トリガーのポリシーが発動した際、クエリテキストから除去されたフレーズの一覧。除去後のクエリは `modified_query` として返される。

---

## 英語・日本語対応表

| 英語 | 日本語 | コード上の名称 |
|-|-|-|
| Policy | ポリシー | `Policy` |
| Trigger | トリガー | `Trigger` |
| Action | アクション | `Action` |
| Condition | 条件 | `Condition` / `InCondition` / `BetweenCondition` / `ComparisonCondition` |
| Filter | フィルター | `Action` (`type=filter`) |
| Boost | ブースト | `Action` (`type=boost`) |
| Strategy | 競合解決戦略 | `strategy` |
| Priority | 優先度 | `priority` |
| Execution Plan | 実行計画 | `ExecutionPlan` |
| User Filter | ユーザー指定条件 | `UserFilter` |
| Consumed Phrases | 消費フレーズ | `consumed_phrases` |
| Governance Layer | ガバナンスレイヤー | — |
| Control Plane | 制御平面 | — |
| Percolator | パーコレーター | — |
| Boundary Marker | バウンダリーマーカー | — |
