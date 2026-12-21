# 05　環境構築・動作手順

このページは実機の構築記録と確認手順です。PicoのHTTP応答はPowerShellだけで試験できます。NegiOps固有のファイルを使う手順には別途実装一式が必要です。公開資料には実行コード、トークン、実測DBを含めていません。

## 1　Picoを単体で確認する

1. 電源を外した状態で[配線表](hardware.md)に沿って組み立て、電源レールと共通GNDを確認します。
2. Pico 2 W系に対応したMicroPythonを導入します。Thonnyなどから実装の `pico/main.py` を本体の `main.py` として保存します。
3. 同じ場所に `wifi_config.py` を置き、`WIFI_SSID` と `WIFI_PASSWORD` を端末上で設定します。起動時に表示される接続先を控えます。
4. 同じLANのPCで次を実行します。`pico.example.invalid` は実機のホスト名またはIPアドレスに置き換えます。

```powershell
Invoke-RestMethod -Uri 'http://pico.example.invalid:8080/measure' -TimeoutSec 5
```

[応答例](software-design.md)と同じ4項目がそろうことを確認します。明るさを変えたときに照度が追随するか、同じ鉢で水やり前後の土壌ADCがどう変わるかを記録します。

## 2　OTVOCで1回だけ保存する

実装ルートで `host/config.example.json` を参考に試験用の `host/config.test.json` を作ります。保存先の相対パスは設定ファイルの場所が基準です。

```json
{
  "pico_url": "http://pico.example.invalid:8080/measure",
  "database_path": "../data/test.sqlite3",
  "timeout_seconds": 5
}
```

```powershell
python host/collector.py --config host/config.test.json --once
$LASTEXITCODE
```

終了コードは `0` が成功、`1` が欠測行の保存、`2` が設定または保存エラー、`3` が測定停止中です。連続試験では `--once` を外し、10分後に次の記録が増えることを確認します。本運用では保存先を本番用に変更し、WindowsタスクスケジューラでCollectorを起動します。

## 3　SlackとOllamaをつなぐ

1. OTVOCで `ollama pull qwen3:0.6b` を実行し、`ollama list` でモデルを確認します。
2. SlackアプリのSocket Modeを有効にして `/negi` を登録します。アプリトークンには `connections:write`、Botには `commands` を設定します。非公開チャンネルでの対話には `groups:history`、`chat:write` とイベント `message.groups` を設定し、Botを招待します。
3. 起動環境に `SLACK_APP_TOKEN` と `SLACK_BOT_TOKEN` を設定します。専用スレッドでの操作はワークスペース、チャンネル、親投稿、実行者を設定してから試します。
4. 実装ルートで以下を実行し、Collectorと同じ試験DBを指定します。常用時はWindowsのGothamタスクに切り替えます。

```powershell
poetry install --with gotham
Set-Location host
poetry run python -m operational.gotham.bot --database ../data/test.sqlite3
```

`/negi status` で時刻と4項目、`/negi health` で収集状態を確認します。試験DBで `/negi water` を1回実行し、`/negi advice` に時刻が反映されることを確かめます。通知にはSQLiteの移行007が必要です。試験用チャンネルで `@NegiOps 満充電` に対して5日後の予定が返ることを確認します。朝7時の通知は日本時間と投稿先も確認します。

## 4　セルフホストランナーで配備を試験する

実装側のリポジトリにOTVOCのWindowsランナーを登録し、`self-hosted`、`windows`、`otvoc` のラベルが一致することを確認します。Apolloの固定タスクを登録し、ランナーに配備物の書き込み、タスク起動、結果の読み取りを許可します。

初回は `main` から **Gotham code deployment** を手動実行し、`apply` をオフにしてテストとZIP生成まで確認します。次に `apply` をオンにして、Slack再接続と次の測定記録を確認します。DB移行は人工データで予行演習したうえで、手動実行時に `migrate` も指定します。

## 5　実機のバージョンを調べる

PicoのMicroPython REPLでは `import sys` の後に `print(sys.version)` を実行します。OTVOCでは対象のPythonランタイムを選んでから次を実行します。Actions Runnerは実装リポジトリのランナー詳細画面でも確認できます。

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber
$PSVersionTable.PSVersion
python -c "import sys, sqlite3; print(sys.version); print(sqlite3.sqlite_version)"
poetry --version
ollama --version
ollama list
```

## 6　測定が途切れたとき

**「欠測」「停止」「収集プロセスの異常」は別々に調べます。** 通信に失敗すると欠測行が残ります。利用者が停止した期間には測定を試みません。PCの停止やDB書き込み失敗では行自体が残らないため、最終記録時刻も監視の手掛かりになります。

| 観測結果 | 最初に確認する箇所 |
| --- | --- |
| タイムアウト | Picoの電源、バッテリー残量、Wi-Fi接続 |
| HTTP 503 | センサー配線、共通GND、温湿度のCRCエラー |
| 測定停止中 | Slackからの停止操作と再開状態。再起動後もSQLiteから状態を復元 |
| 測定中なのに30分以上更新なし | OTVOCのCollectorタスクと保存先 |

---

[目次](../README.md)
