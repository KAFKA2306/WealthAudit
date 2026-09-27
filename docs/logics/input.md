# 入力データ仕様

## 月次運用で使う入力ブック

標準の入力方法は、Drive for desktopで同期した `input.xlsx` を編集し、`task sync-drive` でCSVへ取り込む方法です。ブックには次の4シートが必要です。シート名は小文字で、列名は下表のとおりにしてください。

| シート | 必須列 | 説明 |
|---|---|---|
| `income` | `month`, `account_id`, `amount` | 月次収入 |
| `expense` | `month`, `method_id`, `amount` | 月次支出 |
| `assets` | `month`, `account_id`, `asset_class`, `balance` | 月末資産残高 |
| `market` | `month`, `usd_jpy`, `eur_jpy`, `sp500` | 為替・市場データ |

`task sync-drive` はこのシートを `data/input/income.csv`、`expense.csv`、`assets.csv`、`market.csv` に取り込みます。必須シートや列が欠けている場合は取込を停止します。月末データの形式と金額の単位は以下のCSV仕様に従います。

Driveの指定、月次手順、バックアップと復元については[月次運用とデータ保全](../operations.md)を参照してください。

## CSV仕様 (`data/input/`)

すべての `month` は `YYYY-MM-DD` 形式の月末日です。`amount` はJPY、`balance` は口座通貨単位です。ただし口座マスタの通貨が `multi` のとき、`balance` はJPY換算済みの合算値です。

### `income.csv`

| 列 | 意味 |
|---|---|
| `month` | 収入の対象月（月末日） |
| `account_id` | 収入を受け取った口座ID |
| `amount` | 収入額（JPY） |

### `expense.csv`

| 列 | 意味 |
|---|---|
| `month` | 支出の対象月（月末日） |
| `method_id` | 支払方法ID |
| `amount` | 支出額（JPY）。負数は調整または返金 |

### `assets.csv`

| 列 | 意味 |
|---|---|
| `month` | 残高の基準日（月末日） |
| `account_id` | 資産を保有する口座ID |
| `asset_class` | 資産クラスID |
| `balance` | 残高（口座通貨単位。`multi`口座はJPY換算済み） |

### `market.csv`

| 列 | 意味 |
|---|---|
| `month` | 市場データの基準日（月末日） |
| `usd_jpy` | USD/JPYレート |
| `eur_jpy` | EUR/JPYレート |
| `sp500` | S&P 500指数値 |

## マスタデータ (`master/`)

| ファイル | 主な列 | 説明 |
|---|---|---|
| `accounts.csv` | `account_id`, `name`, `type`, `currency`, `risk` | 口座定義。`currency` は `JPY`、`USD`、`EUR`、`multi` のいずれか |
| `asset_classes.csv` | `class_id`, `name`, `risk_level` | 資産分類。`risk_level` は安全資産が0、リスク資産が1 |
| `payment_methods.csv` | `method_id`, `name`, `settlement_account` | 支払方法と決済口座。`settlement_account` は空欄可 |

入力中のIDは対応するマスタに登録されている値を使います。

## Web入力画面

Driveブックを使わずにローカルCSVへ入力する場合は、サーバーを起動して `/input` を開きます。

```bash
task serve
# http://localhost:5000/input
```

`/input?ma_months=12` のように `ma_months` を指定すると、可変項目の移動平均期間を選べます（6、12、60か月）。入力画面は収入・支出・資産を対象月単位で更新し、保存後に計算・正規化・予測を実行します。市場データはこの画面では入力せず、CSVまたは `input.xlsx` で管理します。

Web画面はCSVを更新しますが、`input.xlsx` には書き戻しません。後から `task sync-drive` を実行すると、ブックの内容で入力CSVが置き換わるため、入力方法を混在させるときは注意してください。
