# 03　ソフトウェア設計とバージョン

## バージョン一覧

2026年12月14日時点の実装リポジトリの設定と配備資料を基準にしています。実機に導入済みの版と、開発環境で固定した版は区別しています。

| 対象 | バージョン・識別子 | 確認範囲 |
| --- | --- | --- |
| NegiOps | 0.1.0 | `pyproject.toml` のプロジェクト版 |
| Python | 3.11以上、4.0未満 | プロジェクトの対応範囲 |
| Python / Windows x64 | 3.12.16 | Gotham向け検証済みランタイム |
| Python / CI | 3.12系 | GitHub提供ランナーの設定 |
| Poetry | 2.5.2 | CIで指定 |
| Slack Bolt for Python | 1.31.1 | `pyproject.toml` と `poetry.lock` |
| Slack SDK for Python | 3.49.0 | `poetry.lock` |
| pytest | 9.2.0 | `poetry.lock` |
| Ollamaのモデル | `qwen3:0.6b` | 使用モデルのタグ。Ollama本体の版は未確認 |
| MicroPython、Windows、SQLite、PowerShell、Actions Runner | 実機の詳細版は未確認 | [版の確認方法](setup-guide.md)を参照 |

## Picoのファームウェア

Wi-Fiはステーションモードで接続し、最大20秒待ちます。低負荷時にモバイルバッテリーの給電が切れる現象への対策として、Wi-Fiの省電力機能を無効化しています。変更後は10分間隔で6回連続の取得に成功しましたが、停止原因は未特定です。起動時に照度センサーの初期化やWi-Fi接続に失敗すると、HTTPの待受開始まで進みません。

## 値の作り方

- **温湿度**　`0x24 0x00` を送信。各2バイトのデータに付くCRC-8を初期値 `0xFF`、多項式 `0x31` で照合します。温度は `−45 + 175 × raw / 65535`、相対湿度は `100 × raw / 65535` です。
- **土壌**　`read_u16()` の9個の値を昇順に並べ、中央の5番目を採用します。瞬間的な外れ値の影響を抑えます。0〜65535は読み出し値の範囲で、水分率への換算はしていません。
- **照度**　ゲイン1/4、積分時間100 msで連続測定。レジスタ `0x04` を下位バイトから読み、カウントに `0.2688` を掛けます。係数はこの設定に対応します。

### HTTP応答の例

室内試験の値を使った `GET /measure` の応答例です。気温（℃）、湿度（%）、照度（lx）は小数第1位まで返します。

```json
{
  "temperature_c": 22.7,
  "humidity_percent": 63.1,
  "soil_adc_raw": 44234,
  "illuminance_lx": 30.4
}
```

受信ヘッダーの上限は2,048バイト、接続ごとのタイムアウトは3秒です。不正なヘッダーには400、対象外のメソッドやパスには404を返します。応答後は接続を閉じます。測定APIは家庭内LANでの利用を前提とし、インターネットには公開しません。

## OTVOCのプロセス構成

室内のOTVOC製Windows PCに、測定履歴とBot、推論環境をまとめています。鉢との通信は家庭内LAN、履歴は内蔵ストレージ上のSQLite、推論はCPU上のOllamaを使います。外部サービスへの接続が必要なのはSlack、天気予報の取得、GitHubからの更新などです。

## 実行単位

実線は日常の測定・相談、点線はBotの更新を示します。FoundryとGothamは別々に動くため、通常のBot更新中も測定を続けられます。

```mermaid
flowchart TB
    P["Pico 2 WH<br/>鉢のセンサー"]
    S["Slack"]
    W["Open-Meteo"]
    GH["GitHub Actions<br/>テスト・梱包"]

    subgraph PC["OTVOC ｜ Windows PC"]
        F["Foundry / Collector<br/>10分ごとに測定"]
        G["Gotham<br/>Slack Bot・朝7時と残量確認の通知"]
        O["Ontology<br/>鉢ごとの照会・集計"]
        DB[("SQLite<br/>測定値・水やり履歴")]
        A["AIP<br/>質問の分類・助言"]
        L["Ollama<br/>qwen3:0.6b"]
        R["Self-hosted Runner<br/>配備用ZIPを受信"]
        AP["Apollo<br/>検証・切り替え・復旧"]

        F -->|測定値・欠測を保存| DB
        G <-->|状態照会・水やりと満充電の記録| O
        O <-->|読み書き| DB
        G <-->|相談と回答| A
        A <-->|ローカルHTTP| L
        R -.->|固定タスクを起動| AP
        AP -.->|Botを更新| G
    end

    P <-->|HTTPで測定要求・JSON応答| F
    S <-->|質問・返信・定時通知| G
    W -->|天気予報| G
    GH -.->|配備用ZIP| R

    classDef measure fill:#e6f6ee,stroke:#23855b,color:#10432e
    classDef bot fill:#e6f3ff,stroke:#2774ab,color:#133d5c
    classDef ai fill:#fff2dc,stroke:#bf7619,color:#693b06
    classDef deploy fill:#f4ebff,stroke:#8857ac,color:#492467
    class F,O,DB measure
    class G bot
    class A,L ai
    class R,AP deploy
```

| 実行単位 | 技術 | 起動と役割 |
| --- | --- | --- |
| Foundry / Collector | Python標準ライブラリ、HTTP、sqlite3 | Windowsタスクで起動し、600秒間隔で収集 |
| Gotham | Python 3.12系、Slack Bolt、Socket Mode、Block Kit | ログオン時に起動し、問い合わせと毎朝7時の通知を処理 |
| Ontology | Python、SQL、SQLite | 収集・Bot・助言で共通のデータ定義と照会処理 |
| AIP / Ollama | ローカルHTTP API、`qwen3:0.6b` | 同じPCの推論プロセスに必要な場面で問い合わせる |
| Apollo | PowerShell、Windowsタスク、GitHub Actions | Bot配備時に検証、切り替え、復旧を実行 |

## SQLiteの主なテーブル

| テーブル | 保持する情報 |
| --- | --- |
| `measurements` | 取得開始時刻、4項目、成否、欠測理由。UTC時刻にインデックス |
| `battery_reminders` | チャンネル・利用者ごとの最新の満充電報告時刻、通知期限、送信試行時刻 |
| `waterings` | 鉢ID、水やり時刻、実行者 |
| `runtime_state` / `slack_operations` | 測定の稼働状態とSlack操作の記録 |
| `cultivation_profiles` / `crop_knowledge` | 鉢の作物・植え付け日、季節とテーマ別の出典付き栽培知識 |
| `morning_reports` / `forecast_location` | 朝のレポート管理と予報の対象地点 |

## Slackの操作

| コマンド | 返す情報・変更する内容 |
| --- | --- |
| `/negi status` | 最新の記録を照会。欠測ならその理由と最後に成功した時刻・値を併記 |
| `/negi health` | 収集履歴から機材の状態と点検順を案内 |
| `/negi advice` | 測定の集計、最後の水やり、天気予報、機材の状態をまとめる |
| `/negi water` | 実行時刻を水やり履歴に追加。Slackによる同一操作の再送は重複登録せず、新たに入力した操作は別件として扱う |

非公開チャンネルでのメンションは、よく使う表現をルールで振り分け、判別しにくい質問はAIPで分類します。測定の開始・停止は登録した利用者が指定スレッドから操作します。SlackのトークンはWindowsのDPAPIで暗号化して保存します。

登録した本人が指定の非公開チャンネルで `@NegiOps 水やった。` または `@NegiOps 水あげた` と送ると、投稿時刻で水やりを記録します。質問・否定・編集・メンションのない投稿では記録しません。同じ投稿が再送されても記録は1件です。

`@NegiOps 満充電` と送ると、投稿の120時間後に同じチャンネルで本人に残量確認を呼びかけます。残量は自動取得しません。次の満充電報告で予定を更新します。Botは毎分期限を確認し、停止中に期限が来た場合は起動後に通知します。重複送信を防ぐため、Slackへの送信を試みた後は成否が不明でも自動再送しません。

最新の測定が成功していても、土壌の値が仮基準（28,727〜36,065 ADC）を外れたら、機材の状態、栽培アドバイス、朝のレポートで点検を案内します。挿し具合と配線を確認し、空気中と湿った土で値が変わるかを比べます。範囲外の値だけで乾湿や故障は断定しません。

## 予報とAIの扱い

朝7時のレポートと随時の相談は同じ助言処理を使います。[Open-Meteo](https://open-meteo.com/) の今後48時間の予報に強い雨や最大瞬間風速15 m/s以上があれば、ケースや配線口の点検を促します。日射量から概算した照度予測と、VEML7700で測った実測照度は区別して表示します。

数値集計とグラフ作成はPythonが担当します。AIPは確認候補から次に見る点を選び、文章を補います。助言入力にはSlackの実行者IDを含めません。Ollamaが応答しない場合も、観測値と定義済みの確認手順を表示します。

## GitHub Actionsのセルフホストランナー

OTVOCを実装リポジトリの **self-hosted runner** として使います。Windows上の固定タスクやローカルのOllamaを必要とするジョブをOTVOCに割り当てます。

| ワークフロー | GitHub提供ランナー（Ubuntu） | セルフホストランナー（OTVOC） |
| --- | --- | --- |
| PRの共通CI | Pythonのテストを実行 | 通常のPRテストには使用しない |
| Gotham配備 | 対象コミットのテストとZIP作成 | ZIPを受け取り、Apolloの固定タスクを起動して結果を取得 |
| DB移行リハーサル | 移行候補を梱包 | 一時領域に旧版DBと人工データを作り、バックアップ・移行を試験 |
| 通常PRのAIレビュー | `ai-review` ラベルを契機に差分を準備し、結果を投稿 | Ollamaで最大6ファイルのテキスト差分を確認 |
| Dependabotレビュー | CI結果と対象コミットを照合し、コメントを更新 | CI成功後に依存バージョンの差分をOllamaで確認 |

ランナーは配備物の受け渡しと結果の回収を担当します。稼働ディレクトリの切り替えはApolloの固定タスクが行います。ランナーが停止すると対象ジョブは待機しますが、CollectorとGothamは独立したWindowsタスクとして動きます。

---

[目次](../README.md)　｜　[次章　データの流れ →](data-flow.md)
