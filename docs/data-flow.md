# 04　データの流れ

## Picoの起動と1回の測定

```mermaid
sequenceDiagram
    participant H as OTVOC
    participant P as Pico
    participant T as SHT31-D
    participant S as 土壌センサー
    participant L as VEML7700
    P->>L: 連続測定を設定して300 ms待機
    P->>P: ADC初期化、Wi-Fi接続、8080番で待受
    H->>P: GET /measure
    P->>T: 単発測定を指示
    T-->>P: 20 ms後に6バイト読出し
    P->>P: 温度と湿度のCRCを検証
    loop 9回
        P->>S: ADCを読み20 ms待機
    end
    P->>L: 最新の照度カウントを取得
    alt 全項目が正常
        P-->>H: 200 OK + JSON
    else 読出し異常またはCRC不一致
        P-->>H: 503 sensor_read_failed
    end
```

## 10分ごとの収集

```mermaid
flowchart TD
    R["起動・次回時刻の確認"] --> S{"測定を停止中？"}
    S -->|はい| W["状態を再確認するまで待機"]
    W --> S
    S -->|いいえ・測定時刻| H["取得開始時刻をUTCで確定し GET /measure"]
    H --> V{"応答と4項目は正常？"}
    V -->|はい| O["ok ・ 4項目を保存"]
    V -->|いいえ| M["missing ・ 4項目はNULL、理由を保存"]
    O --> N["次の測定時刻まで待機"]
    M --> N
    N --> R
```

HTTPタイムアウトの既定値は5秒です。JSONオブジェクト内の気温・湿度・照度は有限の数値、土壌ADCは0〜65535の整数かを確認します。1項目でも不正なら、その回全体を欠測として扱います。

## Slackで相談し、作業を記録する

```mermaid
sequenceDiagram
    actor U as 栽培者
    participant G as Gotham
    participant O as Ontology / SQLite
    participant W as Open-Meteo
    participant A as AIP / Ollama
    U->>G: /negi advice
    G->>O: 直近24時間・最終水やり・栽培情報を照会
    O-->>G: 集計値、欠測状況、確認候補
    G->>W: 予報を取得
    W-->>G: 降雨・風など
    opt 補足する確認事項がある
        G->>A: 観測事実と候補を渡す
        A-->>G: 短い日本語の助言
    end
    G-->>U: 今日の確認事項と根拠
    U->>U: 土を確かめ、必要なら水やり
    U->>G: /negi water または @NegiOps 水やった。
    G->>O: 操作の重複を確認して時刻を記録
    G-->>U: 記録した時刻を日本時間で返信
```

## バッテリーの確認

Gothamは本人の満充電報告を受け取り、SQLiteに最新の期限を保存します。期限が来たら送信試行時刻を記録し、Slackで残量確認を促します。

## GitHub ActionsからOTVOCへの配備

```mermaid
sequenceDiagram
    participant GH as GitHub提供ランナー
    participant R as OTVOC セルフホストランナー
    participant A as Apollo 固定タスク
    participant G as Gotham
    GH->>GH: prepare でテストと梱包
    GH-->>R: Actionsの成果物を取得
    R->>A: ZIPを配置し固定タスクを起動
    A->>A: コミット・ハッシュ・DB版・構文を検証
    alt 検証成功
        A->>G: 旧版を退避して新版を起動
        G-->>A: Slack再接続の結果
        opt 起動確認に失敗
            A->>G: 旧版に戻して再起動
        end
    else 検証失敗
        A->>A: 切り替えを中止
    end
    A-->>R: 実行結果
    R->>R: 結果を配備ジョブの成否に反映
```

実装側のリポジトリで行う配備手順です。この設計書リポジトリから実機への配備は行いません。

1. Poetryで依存関係を管理し、PRのテストをGitHub提供のランナーで実行します。
2. `main` からの手動実行、または自動配備を有効にした場合のGothamコード変更のマージを契機に、Gothamと関連するAIP・Ontologyの実行コードをZIPにまとめます。
   DB移行や依存関係の更新を含む場合は自動配備を保留します。
3. OTVOCのセルフホストランナーが受け取り、Apolloの固定タスクが対象コミット、SHA-256、DBのスキーマ版、Python構文を照合します。
4. 通常更新ではCollectorを動かしたままGothamだけを切り替え、Slackへの再接続を確認します。起動に失敗した場合は旧コードに戻します。

DB移行を伴う場合は手動で指定します。書き込みとの競合を防いでバックアップを取り、未適用のSQLを番号順に単一トランザクションで実行します。整合性検証に失敗すれば移行を取り消し、コードの切り替えも止めます。確定済みのDB移行とBotコードの復旧は別の操作です。

---

[目次](../README.md)　｜　[次章　環境構築・動作手順 →](setup-guide.md)
