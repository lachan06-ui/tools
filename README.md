# Architecture Chart Workflow

Godotプロジェクトの構造・依存関係・処理経路を静的解析で抽出し、人が読む図とAIに渡す事実資料を生成する開発補助ツール群。

- 実行基準ディレクトリ：プロジェクトルート
- 全体図の既定出力先：`tools/architecture/output/`

## 基本原則

- 接続関係・依存関係は静的解析による抽出
- LLMの担当はラベル付け・選択・本文の読解・回答
- 存在しないクラス・関数・Signal・接続関係の生成禁止
- 無料AIへの入力は必要な関数に限定
- 全ファイルではなく `bundle` / `pack` による情報抽出

---

## 1. 全体フロー

準備の後、目的に応じて①～④へ進む。

```mermaid
flowchart TD
    A["コード変更・作業開始"]
    B["準備：Inventory・全体図生成"]
    C{"目的"}
    D["① 経路・バグを調べる"]
    E["② 実装・修正を依頼"]
    F["③ 実装後の差分確認"]
    G["④ 意味の図を生成"]
    H["AI：原因調査・修正案"]
    I["人：結果確認・終了"]

    A --> B --> C
    C --> D
    C --> E
    C --> G
    D --> H --> E
    E --> F
    F -->|意図しない変化| E
    F -->|問題なし| I
    G --> I
````

図の見方：

- 青：自分で実行するコマンド
- ピンク：AIに渡す作業
- 黄：生成物
- 点線：生成物との関連

## 2. スクリプトごとの生成物

| スクリプト | 生成物 | 目的・主な利用者 |
| --- | --- | --- |
| `inventory/inv_sep_map_v4.py` | `inventory/tr_1_inventory.md` | 全クラスの一覧・Purpose。人・無料AI |
| `generate_all_charts.py` | 要確認 | Inventory更新・全体図生成。人 |
| `generate_charts_v2.py` | `classes.json` | クラス情報。人・次のツール |
| 同上 | `dependencies.json` | 依存関係。人・次のツール |
| 同上 | `signals.json` | Signal情報。人・次のツール |
| 同上 | `scenes.json` | Scene情報。人・次のツール |
| 同上 | `unresolved.json` | 未解決依存関係。人 |
| 同上 | `domains.json` | ドメイン構造。人・次のツール |
| 同上 | `domains.mmd` | Mermaid形式の全体図。人 |
| 同上 | `domains.dot` | Graphviz形式の全体図。人・次のツール |
| 同上 | `domains.svg` | 全体図。人 |
| 同上 | `edges.txt` | 依存関係一覧。人 |
| 同上 | `llm_flow_input.md` | ゲーム概要・ドメイン・依存関係の事実資料。ローカルLLM |
| 同上 | `report.json` | 解析結果の集計。人 |
| `flow_trace.py` | trace関連出力。詳細要確認 | 経路調査。人・次のツール |
| `bundle.py` | bundle / show関連Markdown。詳細要確認 | 必要な関数の抽出。無料AI |
| `pack.py` | 要確認 | 実装依頼用資料。無料AI |
| `feature_pack.py` | 要確認 | 機能単位の資料抽出。無料AI |
| `legacy/apply_change.py` | 要確認 | AIの修正案の適用 |
| `diff_baseline.py` | 要確認 | baselineとの比較。人 |
| ローカルLLM用スクリプト | prompt・evidence関連。詳細要確認 | 意味の図の生成 |

### Inventory・タグ

- `inventory/tr_1_inventory.md`：クラス一覧・Purposeの資料
- `tools/feature_tags.json`：機能タグとクラスの対応。ドメイン分類の入力
- タグの正本は `feature_tags.json`

## 3. 使い方

### 準備：全体図とbaselineの作成

mermaid

```mermaid
flowchart LR
    A["1. generate_all_charts.py --inv"]
    B["Inventory更新"]
    C["generate_charts_v2.py"]
    D["output"]
    E["baseline_日付へコピー"]

    A --> B --> C --> D
    D -.-> F["全体図・JSON群"]
    D --> E
    E -.-> G["比較用baseline"]
```

コマンド：

powershell

```powershell
python tools/architecture/generate_all_charts.py --inv

Copy-Item tools/architecture/output tools/architecture/baseline_1207 -Recurse
```

注意：

- `--inv` によるInventory更新の連携仕様は要確認
- `generate_charts_v2.py` の既定出力先は `tools/architecture/output`
- baselineは③の比較を行う場合の保存物

### ① 経路・バグを聞く

mermaid

```mermaid
flowchart TD
    A["1. flow_trace entries"]
    B["2. flow_trace trace"]
    C["3. bundle trace"]
    D["4. 無料AIに質問"]
    E{"関数の追加要求"}
    F["5. bundle show"]
    G["trace資料・bundle.md"]
    H["AIによる原因調査"]

    A --> B --> C
    B -.-> G
    C --> D
    D --> E
    E -->|はい| F --> D
    D --> H
```

コマンド：

powershell

```powershell
python tools/architecture/flow_trace.py entries --top 60

python tools/architecture/flow_trace.py --from Enemy._ready --depth 6

python tools/architecture/bundle.py trace tools/architecture/output/trace_Enemy__ready.json --clip

# AIから EnemyAI.tick の追加要求があった場合
python tools/architecture/bundle.py show EnemyAI.tick --clip
```

#### bundle trace の body-depth の使い分け

| 指定 | 用途 |
| --- | --- |
| 省略時 | 既定値は要確認 |
| 浅い値 | 呼び出し関係の概要 |
| 深い値 | 関数内部の情報を多く含める設定 |

※ 正確な既定値・指定可能範囲・詳細な動作は要確認。

注意：

- `entries` は調査対象の起点候補の抽出
- `trace` は指定クラス・関数からの経路調査
- AIが追加関数を要求した場合のみ `bundle show` による追加抽出

### ② 実装・修正を頼む

mermaid

```mermaid
flowchart TD
    A["1. pack.py / feature_pack.py"]
    B["抽出資料"]
    C["2. 無料AIに渡す"]
    D["AIによる実装・修正案"]
    E["3. change.txt"]
    F["4. apply_change.py"]
    G["変更結果"]

    A --> B --> C --> D --> E --> F --> G
    B -.-> H["抽出資料"]
    D -.-> I["AIへの依頼"]
    G -.-> J["変更結果"]
```

コマンド例：

powershell

```powershell
# 通常の実装依頼
python tools/architecture/pack.py <要確認>

# 機能単位の実装依頼
python tools/architecture/feature_pack.py <要確認>

# AIの回答を保存
# change.txt

# 変更適用
python tools/architecture/legacy/apply_change.py <要確認>
```

注意：

- `pack.py` と `feature_pack.py` の用途・オプション詳細は要確認
- AIの回答は変更前に `change.txt` として保存
- `apply_change.py` の入力形式・適用方法は要確認

### ③ 実装後の確認

mermaid

```mermaid
flowchart TD
    A["1. generate_all_charts.py --inv"]
    B["更新後のoutput"]
    C["2. diff_baseline.py"]
    D["差分結果"]
    E{"意図しない変化"}
    F["②へ戻る"]
    G["終了"]

    A --> B --> C --> D --> E
    B -.-> H["JSON・図の生成物"]
    D -.-> I["比較結果"]
    E -->|あり| F
    E -->|なし| G
```

コマンド：

powershell

```powershell
python tools/architecture/generate_all_charts.py --inv

python tools/architecture/diff_baseline.py tools/architecture/baseline_1207 tools/architecture/output
```

注意：

- 比較対象は保存済みbaselineと更新後のoutput
- 差分の判定基準・出力形式は要確認
- 意図しない依存関係・Signal・Sceneの変化を再確認

### ④ 意味の図を作る

mermaid

```mermaid
flowchart TD
    A["1. 人が flow_skeleton.txt を作成"]
    B["2. --skeleton でprompt生成"]
    C["prompt資料"]
    D["3. ローカルLLM"]
    E["evidence.json"]
    F["4. --skeleton --evidence"]
    G["最終図"]

    A --> B --> C --> D --> E --> F --> G
    C -.-> H["AIへの入力"]
    E -.-> I["根拠情報"]
    G -.-> J["生成図"]
```

コマンド例：

powershell

```powershell
# skeletonを使ったprompt生成
python <スクリプト名> --skeleton flow_skeleton.txt

# ローカルLLMによる生成
# 使用コマンド・モデルは要確認

# evidenceを使用した最終生成
python <スクリプト名> --skeleton flow_skeleton.txt --evidence evidence.json
```

注意：

- `flow_skeleton.txt` は人が作成する意味的な流れの骨格
- LLMによる関係の追加は事実資料との照合が必要
- `--skeleton`・`--evidence` の対応スクリプトと出力形式は要確認

## 4. オプション一覧

### generate\_charts\_v2.py

| オプション | 既定値 | 内容 |
| --- | --- | --- |
| `--root` | `.` | Godotプロジェクトのルート |
| `--output` | `tools/architecture/output` | 出力先 |
| `--include` | `core data scenes` | 解析対象ディレクトリ |
| `--with-tests` | OFF | testsを解析対象に追加 |
| `--tags` | 自動検索 | feature\_tags.jsonの指定 |
| `--inventory` | なし | Inventory Markdownの指定 |
| `--brief` | なし | project\_brief.mdの指定 |
| `--hide` | `debug` | 図から除外するドメイン |
| `--hub` | `EventBus` | ハブ扱いのAutoload |
| `--min-direct` | `2` | 直接呼び出しを図示する最小クラス対数 |
| `--focus` | なし | 指定クラス周辺の図を生成 |
| `--depth` | `1` | focus図の探索深度 |
| `--no-svg` | OFF | SVG生成を無効化 |

### その他のスクリプト

| スクリプト | オプション | 既定値 |
| --- | --- | --- |
| `generate_all_charts.py` | `--inv` | 要確認 |
| `flow_trace.py` | `entries --top` | 要確認 |
| `flow_trace.py` | `--from` | 要確認 |
| `flow_trace.py` | `--depth` | 要確認 |
| `bundle.py` | `trace` | 要確認 |
| `bundle.py` | `--body-depth` | 要確認 |
| `bundle.py` | `--clip` | 要確認 |
| `bundle.py` | `show` | 要確認 |
| `pack.py` | 全オプション | 要確認 |
| `feature_pack.py` | 全オプション | 要確認 |
| `diff_baseline.py` | 比較引数 | 要確認 |
| 意味の図生成スクリプト | `--skeleton` | 要確認 |
| 同上 | `--evidence` | 要確認 |

## 5. ディレクトリ構成

text

```text
project/
├── core/
├── data/
├── scenes/
├── inventory/
│   ├── inv_sep_map_v4.py
│   └── tr_1_inventory.md
│
└── tools/
    ├── architecture/
    │   ├── generate_all_charts.py
    │   ├── generate_charts_v2.py
    │   ├── flow_trace.py
    │   ├── bundle.py
    │   ├── pack.py
    │   ├── feature_pack.py
    │   ├── diff_baseline.py
    │   ├── legacy/
    │   │   └── apply_change.py
    │   ├── output/
    │   │   ├── classes.json
    │   │   ├── dependencies.json
    │   │   ├── signals.json
    │   │   ├── scenes.json
    │   │   ├── unresolved.json
    │   │   ├── domains.json
    │   │   ├── domains.mmd
    │   │   ├── domains.dot
    │   │   ├── domains.svg
    │   │   ├── edges.txt
    │   │   ├── llm_flow_input.md
    │   │   └── report.json
    │   └── baseline_日付/
    │
    └── feature_tags.json
```

※ 未提示スクリプトの配置は既存ワークフローに基づく記載。実際の配置は要確認。

## 6. 注意事項

### 静的解析の限界

- 動的な関数呼び出し・動的ロード・実行時生成の依存関係は完全な追跡対象外
- Signalの発行元・受信側が特定できない場合や、同名Signalが複数存在する場合は未解決情報として扱う
- 静的解析結果は実際のゲームプレイ順序・実行時の挙動を保証するものではない

### チャート設計

- 全体図はドメイン間の関係を把握するためのもの
- 機能ごとの専用チャートを無闇に増やさない
- 詳細な経路調査は `flow_trace.py` に集約
- 意味的なゲームプレイフローは④のローカルLLMによる生成
- 依存関係の事実と意味的な解釈の明確な分離

### AIへの情報提供

- 無料AIには必要な関数だけを抽出して提供
- ローカルLLMには `llm_flow_input.md` などの事実資料を提供
- LLMが生成した関係・ラベルは元コードや解析結果との照合が前提
- 不明な処理は推測で補完せず、要確認として残す
