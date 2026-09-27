# 月次運用とデータ保全

## データの流れ

通常の入力場所は、Google Drive for desktopで同期している `input.xlsx` です。アプリはGoogle Sheets APIを使わず、同期フォルダ上のExcelファイルをローカルで読み書きします。

```text
Drive同期フォルダ/input.xlsx
        ↓ task sync-drive
data/input/*.csv → 計算・予測 → data/calculated/*.csv
                                      ↓
                             Drive同期フォルダ/view.xlsx
```

アプリ内部の計算元データは `data/input/*.csv` です。`input.xlsx` は月次入力とDrive同期のためのブック、`view.xlsx` は計算結果を閲覧するための出力です。シート名・列の仕様は[入力データ仕様](logics/input.md)を参照してください。

## 初回設定

Drive同期フォルダを `WEALTHAUDIT_DRIVE_DIR` 環境変数に設定します。フォルダには `input.xlsx` を置き、Drive for desktopの同期を完了させてください。

```bash
export WEALTHAUDIT_DRIVE_DIR="/path/to/Drive/WealthAudit"
task drive:doctor
```

環境変数の代わりに、コマンドごとに `--drive-dir` を渡すこともできます。

```bash
task drive:doctor -- --drive-dir "/path/to/Drive/WealthAudit"
```

`drive:doctor` は指定フォルダの存在・書き込み可否、`input.xlsx` の必須シートと列、競合コピーや一時ファイルの有無をローカルで確認します。Google Driveへのログイン状態や、Drive for desktopの同期完了までは確認しません。

## 月次更新

1. 前回の処理が終わった状態でDrive同期を確認し、現在のブックを検査してからバックアップします。

   ```bash
   task drive:doctor
   task drive:backup
   ```

2. Drive上の `input.xlsx` を更新します。Google Sheetsで編集する場合も、ExcelファイルをGoogle Sheets形式へ変換せず、元の `.xlsx` を開いて編集します。
3. Drive for desktopでアップロード完了を確認し、ExcelやSheetsで `input.xlsx` を閉じます。その後、更新後のブックをもう一度検査します。

   ```bash
   task drive:doctor
   ```

4. 取込、計算、予測、`view.xlsx` の更新を一括実行します。

   ```bash
   task sync-drive
   ```

5. `view.xlsx` またはローカルのダッシュボードで結果を確認します。

   ```bash
   task serve
   ```

ブラウザで `http://localhost:5000` を開きます。ダッシュボードはローカルで動き、公開インターネットには公開しません。

`task sync-drive` は `input.xlsx` の4シート（`income`、`expense`、`assets`、`market`）をそれぞれ `data/input/*.csv` に取り込み、その後 `task run`、`task export`、`task forecast`、`task drive:export` を順番に実行します。CSVの内容はブックの内容で置き換わります。

## 入力方法を混在させる場合

Web入力画面 `/input` は `income.csv`、`expense.csv`、`assets.csv` を直接更新し、保存後に再計算します。`market.csv` や `input.xlsx` は更新しません。一方、次に `task sync-drive` を実行すると、ブックの内容で4つのCSVが置き換わります。

そのため、Web入力とブック入力を交互に使う場合は、入力内容を両方へ反映してから同期してください。通常運用では入力元を `input.xlsx` に揃えると、上書きによる入力消失を避けられます。

## バージョン履歴とバックアップ

Google DriveはDrive上のExcelファイルの版履歴とアクティビティを提供します。Driveのファイル詳細から「版を管理（Manage versions）」を開いて確認・復元できます。古い版は30日経過または新しい版が100個作成された時点で削除される場合があるため、残したい版は「永久保存（Keep forever）」にします。[Google Driveの版履歴ヘルプ](https://support.google.com/drive/answer/2409045?hl=ja)

Google側の版履歴が対象にするのはDrive上のファイルです。ローカルの `data/input/*.csv` と `data/calculated/*.csv` が自動的にDriveの版履歴へ入るわけではありません。

`task drive:backup` は通常、Drive同期フォルダ内に `backup/YYYYMMDD-HHMMSS/` を作成し、`input.xlsx`、存在すれば `view.xlsx`、および `data/input/*.csv` をコピーします。計算結果のCSVはこのバックアップには含まれません。計算結果は入力から再生成できます。

バックアップを戻すときは、対象の日時フォルダを明示します。

```bash
task drive:restore -- --backup-dir "/path/to/Drive/WealthAudit/backup/20260927-120000"
```

`--backup-dir` は絶対パスで指定するのが確実です。相対パスは現在の作業ディレクトリから解決されます。復元後に計算結果を作り直すには `task run`、`task export`、`task forecast` を実行し、必要なら `task drive:export` で `view.xlsx` を更新します。`task sync-drive` はブックから入力CSVを再取込するため、復元後にCSVだけを残したい場合は使わないでください。

このバックアップも同じDrive同期フォルダ内に置かれます。アカウントやフォルダ自体の消失にも備える必要がある場合は、別の保存先にもコピーしてください。

## Google Drive同期を使わない場合

CSVを直接管理する場合は、従来どおり `task run`、`task export`、`task forecast` で計算できます。ローカルWeb入力を使う場合は `task serve` を起動し、`http://localhost:5000/input` を開いてください。

Drive同期方式の決定背景は[ADR 0001](adr/0001-drive-xlsx-cloud-sync.md)を参照してください。
