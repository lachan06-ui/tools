"""
README.md を修正しました。指定の5点と、スクリプトで根拠が取れた「要確認」を反映しています。それ以外の文書と構成は変えていません。改行コード(CRLF)も元のままです。

依頼の5点

43行目の ```` を ``` にし、コードブロック前の mermaid/powershell/text だけの行を消しました。消した行の隣の空行も1つ畳んでいます。
flow_trace.py --from … は flow_trace.py trace --from … にしました。§4の表も trace --from / trace --depth にそろえています。
6つの図すべてに classDef の step(青)/ai(ピンク)/out(黄)を付け、点線の先を生成ファイル名にしました。
§5の inventory/ を tools/inventory/ に移し、flow_chart.py、llm_io.py、llm_header.md、tests/、verify/ を tools/architecture/ 配下に足しました。
llm_flow_input.md は legacy 用と明記し、④の入力と §6 の記述を evidence_prompt.md にしました。

スクリプトから埋めた要確認

生成物の列
--inv の連携仕様
--body-depth の既定値(2)と範囲(-1/0/N)
pack / feature_pack / apply_change のコマンド引数と説明
diff_baseline の判定基準と出力
④の対応スクリプト(generate_all_charts.py --skeleton/--evidence)と出力
§4 の既定値表(pack.py と feature_pack.py は全オプションを展開)

要確認のまま残したもの

④のローカルLLMのコマンドとモデル。添付のスクリプトからは特定できません。
§5 末尾の「配置は要確認」の注記。下の食い違いがあるため消していません。

添付と README の食い違い(未修正)

feature_pack.py は添付では tools/inventory/ にあります。README のツリーとコマンドは tools/architecture/ のままです。
apply_change.py は添付では tools/architecture/ 直下にあります。README は legacy/ のままです。
62行目と86行目は inventory/… のままです(§5だけ直す指示のため)。
feature_pack の --inventory 既定値は .doc/0_truth/tr_1_inventory.md なので、コマンド例では tools/inventory/tr_1_inventory.md を明示しました。

generate_all_charts.py の不具合の可能性(実行はしていません)
変数 inventory が if args.inv: の中でしか代入されていません。--inv なしで動かすと93行目の if inventory: で落ちるはずです。④のコマンドは --inv なしで書いてあるので、そのままだと失敗するかもしれません。直すか、README のコマンドに --inv を足すかは未決定です。

私の判断で決めたところ

色の振り分け: step は自分で行う操作(コマンド実行、change.txt の保存)、ai はAIやローカルLLMへの作業、out は生成物です。分岐や開始・終了、内部処理のノードは色なしです。
②の D→I(元ラベル「AIへの依頼」)は change.txt にしました。意図が読み取れなかったため、pack_*.md の方が正しければ差し替えます。
tests/ と llm_header.md は、他の追加ファイルと同じ tools/architecture/ に置きました。添付に含まれないため配置は未確認です。
"""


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

    classDef step fill:#dbeafe,stroke:#2563eb,color:#1e293b
    classDef ai fill:#fce7f3,stroke:#db2777,color:#1e293b
    classDef out fill:#fef9c3,stroke:#ca8a04,color:#1e293b
    class B,D,F,G step
    class E,H ai
```

図の見方：

- 青：自分で実行するコマンド
- ピンク：AIに渡す作業
- 黄：生成物
- 点線：生成物との関連

## 2. スクリプトごとの生成物

| スクリプト | 生成物 | 目的・主な利用者 |
| --- | --- | --- |
| `inventory/inv_sep_map_v4.py` | `inventory/tr_1_inventory.md` | 全クラスの一覧・Purpose。人・無料AI |
| `generate_all_charts.py` | `generate_charts_v2.py` の出力（下記）を一括生成。`--inv` で `tr_1_inventory.md` を更新、`--trace`・`--skeleton` 指定時は `trace_*`・`evidence_prompt.md` 等も生成 | Inventory更新・全体図生成。人 |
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
| 同上 | `llm_flow_input.md` | ゲーム概要・ドメイン・依存関係の事実資料。legacy用（④の入力は `evidence_prompt.md`） |
| 同上 | `report.json` | 解析結果の集計。人 |
| `flow_trace.py` | `trace_<起点>.dot` / `.txt` / `.json` / `_prompt.md`（Graphviz の dot があれば `.svg`）。`entries` は標準出力のみ | 経路調査。人・次のツール |
| `bundle.py` | `trace_<起点>_bundle.md`（trace の JSON と同じ場所）/ `show.md`（output 配下） | 必要な関数の抽出。無料AI |
| `pack.py` | `pack_<クラス名>.md` | 実装依頼用資料。無料AI |
| `feature_pack.py` | 標準出力（`-o` 指定時はそのファイル） | 機能単位の資料抽出。無料AI |
| `legacy/apply_change.py` | `backup/<日時>/`（適用前の退避）、`verify/last_test.log`・`verify/last_charts.log`（コマンド指定時） | AIの修正案の適用 |
| `diff_baseline.py` | 新側フォルダの `diff_report.md`（`--svg` で `diff.dot`・`diff.svg`） | baselineとの比較。人 |
| `flow_chart.py`（`generate_all_charts.py --skeleton` 経由） | `evidence_prompt.md`（prompt）、`flow_final.dot`・`flow_final.svg`・`flow_final_report.md`（check） | 意味の図の生成 |

### Inventory・タグ

- `inventory/tr_1_inventory.md`：クラス一覧・Purposeの資料
- `tools/feature_tags.json`：機能タグとクラスの対応。ドメイン分類の入力
- タグの正本は `feature_tags.json`

## 3. 使い方

### 準備：全体図とbaselineの作成

```mermaid
flowchart LR
    A["1. generate_all_charts.py --inv"]
    B["Inventory更新"]
    C["generate_charts_v2.py"]
    D["output"]
    E["baseline_日付へコピー"]

    A --> B --> C --> D
    D -.-> F["classes.json・dependencies.json・domains.svg ほか"]
    D --> E
    E -.-> G["baseline_日付/"]

    classDef step fill:#dbeafe,stroke:#2563eb,color:#1e293b
    classDef ai fill:#fce7f3,stroke:#db2777,color:#1e293b
    classDef out fill:#fef9c3,stroke:#ca8a04,color:#1e293b
    class A,E step
    class D,F,G out
```

コマンド：

```powershell
python tools/architecture/generate_all_charts.py --inv

Copy-Item tools/architecture/output tools/architecture/baseline_1207 -Recurse
```

注意：

- `--inv` は `tools/inventory/inv_sep_map_v4.py` を先に実行し、`--inventory` 未指定なら `tools/inventory/tr_1_inventory.md` を `generate_charts_v2.py` の `--inventory` に渡す
- `generate_charts_v2.py` の既定出力先は `tools/architecture/output`
- baselineは③の比較を行う場合の保存物

### ① 経路・バグを聞く

```mermaid
flowchart TD
    A["1. flow_trace entries"]
    B["2. flow_trace trace"]
    C["3. bundle trace"]
    D["4. 無料AIに質問"]
    E{"関数の追加要求"}
    F["5. bundle show"]
    G["trace_Enemy__ready.json など<br/>trace_Enemy__ready_bundle.md"]
    H["AIによる原因調査"]

    A --> B --> C
    B -.-> G
    C --> D
    D --> E
    E -->|はい| F --> D
    D --> H

    classDef step fill:#dbeafe,stroke:#2563eb,color:#1e293b
    classDef ai fill:#fce7f3,stroke:#db2777,color:#1e293b
    classDef out fill:#fef9c3,stroke:#ca8a04,color:#1e293b
    class A,B,C,F step
    class D,H ai
    class G out
```

コマンド：

```powershell
python tools/architecture/flow_trace.py entries --top 60

python tools/architecture/flow_trace.py trace --from Enemy._ready --depth 6

python tools/architecture/bundle.py trace tools/architecture/output/trace_Enemy__ready.json --clip

# AIから EnemyAI.tick の追加要求があった場合
python tools/architecture/bundle.py show EnemyAI.tick --clip
```

#### bundle trace の body-depth の使い分け

| 指定 | 用途 |
| --- | --- |
| 省略時 | 既定値 `2`（起点から距離2までの関数に本文を含める） |
| 浅い値 | 呼び出し関係の概要 |
| 深い値 | 関数内部の情報を多く含める設定 |

※ `-1` は本文なし、`0` は起点のみ、`N` は距離N以内の関数に本文を含める。出力が `--max-chars`（既定 20000 文字）を超えると、起点から遠い関数の本文から順にシグネチャのみへ落とす（起点の本文は落とさない）。

注意：

- `entries` は調査対象の起点候補の抽出
- `trace` は指定クラス・関数からの経路調査
- AIが追加関数を要求した場合のみ `bundle show` による追加抽出

### ② 実装・修正を頼む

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
    B -.-> H["pack_#lt;クラス名#gt;.md / pack.txt"]
    D -.-> I["change.txt"]
    G -.-> J["backup/#lt;日時#gt;/<br/>verify/last_test.log"]

    classDef step fill:#dbeafe,stroke:#2563eb,color:#1e293b
    classDef ai fill:#fce7f3,stroke:#db2777,color:#1e293b
    classDef out fill:#fef9c3,stroke:#ca8a04,color:#1e293b
    class A,E,F step
    class C,D ai
    class B,G,H,I,J out
```

コマンド例：

```powershell
# 通常の実装依頼
python tools/architecture/pack.py --task "<依頼内容>" --target <クラス名>

# 機能単位の実装依頼
python tools/architecture/feature_pack.py <タグ> --inventory tools/inventory/tr_1_inventory.md -o pack.txt

# AIの回答を保存
# change.txt

# 変更適用
python tools/architecture/legacy/apply_change.py change.txt
```

注意：

- `pack.py`：指定クラス1つの本文・依存関係・関連クラスのシグネチャをまとめた依頼用プロンプトを `output/pack_<クラス名>.md` に生成（事前に `generate_charts_v2.py` で `output/` が必要）。`--max-chars`（既定 24000）を超えると、関連クラスのシグネチャ、ドメイン図、未解決の順に省略し、対象の本文は省かない
- `feature_pack.py`：`feature_tags.json` のタグ（または `--class` のクラス名）に該当するクラスを Inventory から抜き出してまとめる。`--list` でタグ一覧。`--inventory` の既定値は `.doc/0_truth/tr_1_inventory.md`
- AIの回答は変更前に `change.txt` として保存
- `apply_change.py` の入力は `change.txt`（AIの回答をそのまま保存したもの）。適用対象は `=== REPLACE <path> :: <func名> ===`、`=== FILE <path> ===`（どちらも `=== END ===` まで）、diff コードブロックの3種類のみ。検証が全部通るまで何も書かず、適用前に `tools/architecture/backup/<日時>/` へ退避する。`--dry-run` で検証のみ、`--test-cmd`・`--charts-cmd`（または `apply_config.json`）でテストとチャート再生成まで実行

### ③ 実装後の確認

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
    B -.-> H["classes.json・dependencies.json・signals.json ほか"]
    D -.-> I["diff_report.md（--svg で diff.svg）"]
    E -->|あり| F
    E -->|なし| G

    classDef step fill:#dbeafe,stroke:#2563eb,color:#1e293b
    classDef ai fill:#fce7f3,stroke:#db2777,color:#1e293b
    classDef out fill:#fef9c3,stroke:#ca8a04,color:#1e293b
    class A,C step
    class B,D,H,I out
```

コマンド：

```powershell
python tools/architecture/generate_all_charts.py --inv

python tools/architecture/diff_baseline.py tools/architecture/baseline_1207 tools/architecture/output
```

注意：

- 比較対象は保存済みbaselineと更新後のoutput
- 判定の対象は `dependencies.json` と `signals.json`。行番号は無視し、source・target・kind・detail が同じなら同一の辺として扱う
- 出力は `tools/architecture/output/diff_report.md`（先頭に件数、続けて依存・シグナルの追加と削除）。`--svg` を付けると `diff.dot`・`diff.svg`（依存の追加は緑、削除は赤の点線）
- 意図しない依存関係・Signal・Sceneの変化を再確認

### ④ 意味の図を作る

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
    C -.-> H["evidence_prompt.md"]
    E -.-> I["evidence.json"]
    G -.-> J["flow_final.svg / .dot<br/>flow_final_report.md"]

    classDef step fill:#dbeafe,stroke:#2563eb,color:#1e293b
    classDef ai fill:#fce7f3,stroke:#db2777,color:#1e293b
    classDef out fill:#fef9c3,stroke:#ca8a04,color:#1e293b
    class A,B,F step
    class D ai
    class C,E,G,H,I,J out
```

コマンド例：

```powershell
# skeletonを使ったprompt生成
python tools/architecture/generate_all_charts.py --skeleton flow_skeleton.txt

# ローカルLLMによる生成
# output/evidence_prompt.md の全文をローカルLLMに貼り、返答を evidence.json に保存
# 使用するコマンド・モデルは要確認

# evidenceを使用した最終生成
python tools/architecture/generate_all_charts.py --skeleton flow_skeleton.txt --evidence evidence.json
```

注意：

- `flow_skeleton.txt` は人が作成する意味的な流れの骨格
- LLMによる関係の追加は事実資料との照合が必要
- `--skeleton`・`--evidence` は `generate_all_charts.py` のオプション（毎回先に `generate_charts_v2.py` も実行される）
- `--evidence` なしは `flow_chart.py prompt` が `output/evidence_prompt.md` を、ありは `flow_chart.py check` が `output/flow_final.dot`・`flow_final.svg`・`flow_final_report.md` を生成（SVGは Graphviz の dot が必要）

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
| `generate_all_charts.py` | `--inv` | OFF |
| `flow_trace.py` | `entries --top` | `40` |
| `flow_trace.py` | `trace --from` | なし（`trace` で必須。`Class.func` または `Class` を1つ以上） |
| `flow_trace.py` | `trace --depth` | `6` |
| `bundle.py` | `trace` | なし（位置引数 `trace.json` が必須） |
| `bundle.py` | `--body-depth` | `2`（`trace` 用。`-1` は本文なし、`0` は起点のみ） |
| `bundle.py` | `--clip` | OFF |
| `bundle.py` | `show` | なし（位置引数に関数ID `Class.func` を1つ以上） |
| `pack.py` | `--task` | なし（必須） |
| `pack.py` | `--target` | なし（必須） |
| `pack.py` | `--extra` | なし（本文も入れる追加クラス。複数可） |
| `pack.py` | `--root` | `.` |
| `pack.py` | `--output` | `tools/architecture/output` |
| `pack.py` | `--brief` | `tools/project_brief.md` |
| `pack.py` | `--conventions` | `tools/conventions.md` |
| `pack.py` | `--max-chars` | `24000` |
| `pack.py` | `--max-neighbors` | `12` |
| `pack.py` | `--clip` | OFF |
| `feature_pack.py` | tags（位置引数） | なし（タグか `--class` のどちらかが必須） |
| `feature_pack.py` | `--class` | なし（複数指定可） |
| `feature_pack.py` | `--list` | OFF |
| `feature_pack.py` | `--inventory` | `.doc/0_truth/tr_1_inventory.md` |
| `feature_pack.py` | `-o` / `--out` | なし（標準出力） |
| `diff_baseline.py` | 比較引数 | `old` `new` の2つ（必須） |
| `diff_baseline.py` | `--svg` | OFF |
| `generate_all_charts.py` | `--skeleton` | なし（指定時のみ実行。ファイルが無いとエラー） |
| 同上 | `--evidence` | なし（`--skeleton` と併用。省略時は prompt 生成） |

## 5. ディレクトリ構成

```text
project/
├── core/
├── data/
├── scenes/
│
└── tools/
    ├── inventory/
    │   ├── inv_sep_map_v4.py
    │   └── tr_1_inventory.md
    │
    ├── architecture/
    │   ├── generate_all_charts.py
    │   ├── generate_charts_v2.py
    │   ├── flow_trace.py
    │   ├── flow_chart.py
    │   ├── bundle.py
    │   ├── pack.py
    │   ├── feature_pack.py
    │   ├── diff_baseline.py
    │   ├── llm_io.py
    │   ├── llm_header.md
    │   ├── legacy/
    │   │   └── apply_change.py
    │   ├── tests/
    │   ├── verify/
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
- ローカルLLMには `evidence_prompt.md` などの事実資料を提供
- LLMが生成した関係・ラベルは元コードや解析結果との照合が前提
- 不明な処理は推測で補完せず、要確認として残す