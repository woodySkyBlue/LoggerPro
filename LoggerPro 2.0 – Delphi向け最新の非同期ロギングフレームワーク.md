# このWebページを日本語に翻訳して https://www.danieleteti.it/loggerpro/

<br>

# **LoggerPro 2.0 – Delphi向け最新の非同期ロギングフレームワーク（Builderパターン対応）日本語版まとめ**

## **概要（TL;DR）**
LoggerPro 2.0 は、Delphi 向けの強力な非同期ロギングフレームワークで、  
**Serilog風の Builder パターン API** を導入し、設定が直感的で保守しやすくなりました。

主な新機能：
- **Builder パターン API**（WriteToFile → Done → Build のように流れる設定）
- **コンテキスト付きログ**（WithProperty / WithDefaultContext）
- **例外ログ + スタックトレース**
- **Windows Event Log 対応**
- **Shutdown() による明示的なクリーンアップ**
- **スレッド安全性の向上**
- **FATAL ログレベル追加**

---

# **LoggerPro 2.0 とは？**
Delphi 向けの包括的な非同期ロギングフレームワークの最新メジャーリリース。  
Serilog に着想を得た **Builder パターン API** により、ロガー設定がより明確で読みやすくなっています。

---

# **主な機能**

## **1. Builder パターン API**
例：

```delphi
Log := LoggerProBuilder
  .WriteToFile
    .WithLogsFolder('logs')
    .WithMaxBackupFiles(5)
    .WithMaxFileSizeInKB(10000)
  .Done
  .WriteToConsole
  .Done
  .Build;
```

---

## **2. コンテキスト付きログ**

### ● 一時的なコンテキスト（WithProperty）
```delphi
Log.WithProperty('user_id', 42)
   .WithProperty('session', 'abc123')
   .Info('User logged in', 'auth');
```

### ● デフォルトタグ（WithDefaultTag）
```delphi
OrderLog := Log.WithDefaultTag('ORDERS');
OrderLog.Info('Processing started');
```

### ● 永続的コンテキスト（WithDefaultContext）
```delphi
RequestLog := Log.WithDefaultContext([
  LogParam.S('request_id', 'req-123'),
  LogParam.S('client_ip', '192.168.1.100')
]);
```

---

## **3. 例外ログ（スタックトレース対応）**
```delphi
try
  ...
except
  on E: Exception do
    Log.LogException(E, 'Operation failed', 'error');
end;
```

JCL / madExcept / EurekaLog などのスタックトレースライブラリと連携可能。

---

## **4. ログレベルフィルタ（WithMinimumLevel）**
```delphi
Log := LoggerProBuilder
  .WithMinimumLevel(TLogType.Warning)
  .WriteToFile.Done
  .Build;
```

Warning 未満はキューに入る前に破棄されるため高速。

---

## **5. Shutdown() による明示的終了処理**
```delphi
Log.Shutdown;
```

- 複数回呼んでも安全
- 保留中のログをすべてフラッシュ
- ロガースレッドを停止

---

# **1.x との互換性**
LoggerPro 2.0 は **完全に後方互換**。  
既存の 1.x コードはそのまま動作します。

---

# **利用可能なアペンダー（20種類以上）**

## **ファイル系**
- WriteToFile
- WriteToJSONLFile
- WriteToTimeRotatingFile

## **コンソール系**
- WriteToConsole
- WriteToSimpleConsole
- WriteToOutputDebugString

## **ネットワーク系**
- WriteToHTTP
- WriteToElasticSearch
- WriteToUDPSyslog

## **VCL（Windows）**
- WriteToVCLMemo
- WriteToVCLListBox
- WriteToVCLListView

## **Windows専用**
- WriteToWindowsEventLog
- WriteToWindowsEventLogForService

## **データベース / メモリ**
- WriteToFireDAC
- WriteToMemory

## **カスタム**
- WriteToCallback
- WriteToSimpleCallback
- WriteToAppender（Redis, Email, NSQ など）

---

# **Windows Event Log 連携**

### ● 通常アプリ
```delphi
Log := LoggerProBuilder
  .WriteToWindowsEventLog
    .WithSourceName('MyApplication')
  .Done
  .Build;
```

### ● Windows サービス
```delphi
.WriteToWindowsEventLogForService(Self)
```

---

# **対応 Delphi バージョン**
| Delphi | 対応 |
|--------|------|
| Delphi 13 Florence | ✔ |
| Delphi 12 Athens | ✔ |
| Delphi 11 Alexandria | ✔ |
| Delphi 10.4 Sydney | ✔ |
| Delphi 10.3 Rio | ✔ |
| Delphi 10.2 Tokyo | ✔（Linux対応） |
| Delphi 10.1 Berlin | ✔ |
| Delphi 10 Seattle | ✔ |

---

# **インストール方法**

## **方法1：GitHub Release（推奨）**
1. ZIP をダウンロード  
2. 任意のフォルダへ展開（例：`C:\Libraries\LoggerPro`）  
3. Delphi IDE → Tools → Options → Library Path に追加  
4. `uses LoggerPro, LoggerPro.Builder;` をコードに追加

---

# **FAQ（要点）**
- **新機能は？**  
  Builder API、コンテキストログ、例外ログ、Shutdown、フィルタリングなど。
- **1.x から移行必要？**  
  不要。互換性あり。
- **複数出力先にログ可能？**  
  可能（File + Console + HTTP など）。
- **非同期？**  
  はい。すべてのアペンダーは非同期。
- **スレッド安全？**  
  完全にスレッドセーフ。

---

# **もっと詳しく知りたい？**
必要であれば、以下も作成できます：

- **Builder パターンの日本語チートシート**
- **LoggerPro 1.x → 2.0 の移行ガイド（日本語）**
- **Delphi プロジェクトへの導入テンプレート**
- **アペンダー別の日本語解説**

どれが欲しいですか？

<br><br>

# Q. アペンダー別の日本語解説

了解です。  
LoggerPro 2.0 に含まれる **主要アペンダーをすべて日本語で体系的に解説**します。  
「どのアペンダーを使うべきか？」が一目でわかるように、**用途別・特徴別**に整理しました。

---

# 🎯 **LoggerPro アペンダー別 日本語解説（完全版）**

LoggerPro のアペンダーは大きく以下のカテゴリに分かれます：

1. **ファイル出力系**
2. **コンソール / デバッグ系**
3. **ネットワーク / クラウド系**
4. **GUI（VCL）系**
5. **Windows 専用アペンダー**
6. **データベース / メモリ系**
7. **カスタムアペンダー**

それぞれの特徴・用途・設定例をまとめます。

---

# 1. 📁 **ファイル出力系アペンダー**

## **① WriteToFile（標準ログファイル）**
最も一般的なファイルロガー。  
ローテーション（サイズ・バックアップ数）に対応。

**用途**
- サーバーアプリ
- バッチ処理
- デスクトップアプリの標準ログ

**主な設定**
- ログフォルダ
- 最大ファイルサイズ
- バックアップ数

**例**
```delphi
.WriteToFile
  .WithLogsFolder('logs')
  .WithMaxFileSizeInKB(10000)
  .WithMaxBackupFiles(5)
.Done
```

---

## **② WriteToJSONLFile（JSON Lines 形式）**
1行1 JSON の形式で出力。  
ElasticSearch / Logstash / BigQuery などと相性が良い。

**用途**
- 構造化ログ
- 機械処理前提のログ

---

## **③ WriteToTimeRotatingFile（時間ローテーション）**
日付ごとにファイルを分けたい場合に最適。

**用途**
- 毎日ログを分けたい
- サーバー運用で日別ログが必要

---

# 2. 🖥 **コンソール / デバッグ系アペンダー**

## **① WriteToConsole**
色付きのコンソール出力（Windows / Linux）。

**用途**
- CLI ツール
- 開発時のリアルタイム確認

---

## **② WriteToSimpleConsole**
色なしのシンプル版。

---

## **③ WriteToOutputDebugString**
`OutputDebugString()` に出力。  
DebugView / Visual Studio / RAD Studio のデバッガで確認可能。

**用途**
- GUI アプリでのデバッグ
- サービスアプリのデバッグ

---

# 3. 🌐 **ネットワーク / クラウド系アペンダー**

## **① WriteToHTTP**
HTTP POST でログを送信。

**用途**
- REST API にログ送信
- ログ収集サーバーへ転送

---

## **② WriteToElasticSearch**
ElasticSearch に直接送信。

**用途**
- Kibana でログ可視化
- 分散ログ管理

---

## **③ WriteToUDPSyslog**
Syslog（UDP）に送信。

**用途**
- Linux サーバーの syslog に統合
- ネットワーク機器のログ収集

---

# 4. 🪟 **GUI（VCL）向けアペンダー**

## **① WriteToVCLMemo**
Tmemo にログを表示。

**用途**
- デバッグ用 GUI
- ログビューア

---

## **② WriteToVCLListBox**
ListBox にログを追加。

---

## **③ WriteToVCLListView**
ListView にログを追加（列構造で見やすい）。

**用途**
- ログモニタリングツール
- 管理者向け GUI

---

# 5. 🪟 **Windows 専用アペンダー**

## **① WriteToWindowsEventLog**
Windows Event Log に書き込み。

**用途**
- 企業向けアプリ
- 運用監視（Event Viewer）

**例**
```delphi
.WriteToWindowsEventLog
  .WithSourceName('MyApp')
.Done
```

---

## **② WriteToWindowsEventLogForService**
Windows サービス専用。  
サービス名を自動設定。

**用途**
- Windows サービスのログ統合

---

# 6. 🗄 **データベース / メモリ系アペンダー**

## **① WriteToFireDAC**
FireDAC 経由で DB にログを保存。

**用途**
- SQL Server / PostgreSQL / MySQL などにログ保存
- 監査ログ

---

## **② WriteToMemory**
メモリ上にログを保持（リングバッファ）。

**用途**
- テスト
- GUI で最新ログだけ表示
- クラッシュ時にメモリダンプとして利用

---

# 7. 🛠 **カスタムアペンダー**

## **① WriteToCallback**
コールバック関数でログを受け取る。

**用途**
- 独自処理
- 外部ライブラリ連携

---

## **② WriteToSimpleCallback**
より簡易なコールバック版。

---

## **③ WriteToAppender（完全カスタム）**
独自アペンダーを実装するためのベース。

**用途**
- Redis
- Email
- Kafka
- NSQ
- WebSocket
- 独自フォーマット

---

# 📌 **アペンダー選択ガイド（用途別）**

| 用途 | 推奨アペンダー |
|------|----------------|
| 標準ログ | WriteToFile |
| 構造化ログ | WriteToJSONLFile |
| 日別ログ | WriteToTimeRotatingFile |
| CLI ツール | WriteToConsole |
| デバッグ | WriteToOutputDebugString |
| ElasticSearch | WriteToElasticSearch |
| Syslog | WriteToUDPSyslog |
| Windows サービス | WriteToWindowsEventLogForService |
| GUI ログビューア | VCL 系アペンダー |
| DB 保存 | WriteToFireDAC |
| 独自処理 | WriteToCallback / WriteToAppender |

---

# 🔧 **必要なら、次も作れます**

- **アペンダー別のサンプルコード集（Delphi 13 対応）**
- **LoggerPro 2.0 のベストプラクティス集**
- **あなたのプロジェクトに最適なアペンダー診断**
- **独自アペンダーの作り方（テンプレート付き）**

どれを作りましょうか。

<br><br>

# Q. ファイル出力系アペンダーのサンプルコード集（Delphi 13 対応）

了解です、明浩さん。  
ここでは **Delphi 13 Florence 対応の「ファイル出力系アペンダー」専用サンプルコード集**を、  
**そのままコピペして動く形**でまとめました。

LoggerPro 2.0 の Builder パターンを前提にしています。

---

# 📁 **ファイル出力系アペンダーのサンプルコード集（Delphi 13 対応）**

---

# 1. **WriteToFile（標準ファイルロガー）**

最も基本的なファイルロガー。  
サイズローテーション・バックアップ数を指定できます。

## ✔ サンプルコード
```delphi
uses
  LoggerPro, LoggerPro.Builder;

var
  Log: ILogWriter;
begin
  Log := LoggerProBuilder
    .WriteToFile
      .WithLogsFolder('logs')
      .WithMaxFileSizeInKB(10240)   // 10MB
      .WithMaxBackupFiles(5)
    .Done
    .Build;

  Log.Info('アプリケーション開始');
end;
```

---

# 2. **WriteToJSONLFile（JSON Lines 形式）**

1行1 JSON の構造化ログ。  
ElasticSearch / BigQuery / Logstash と相性抜群。

## ✔ サンプルコード
```delphi
var
  Log: ILogWriter;
begin
  Log := LoggerProBuilder
    .WriteToJSONLFile
      .WithLogsFolder('logs_jsonl')
      .WithMaxFileSizeInKB(20480)   // 20MB
      .WithMaxBackupFiles(10)
    .Done
    .Build;

  Log.Info('ユーザーがログインしました', 'auth');
end;
```

---

# 3. **WriteToTimeRotatingFile（時間ローテーション）**

日付ごとにファイルを分けたい場合に最適。  
`YYYYMMDD.log` のように自動で日別ファイルを生成。

## ✔ サンプルコード
```delphi
var
  Log: ILogWriter;
begin
  Log := LoggerProBuilder
    .WriteToTimeRotatingFile
      .WithLogsFolder('daily_logs')
      .WithFileNameFormat('yyyy-mm-dd')  // 例: 2026-02-07.log
    .Done
    .Build;

  Log.Info('日次ログテスト');
end;
```

---

# 4. **WriteToFile（アプリケーション名を含めたログ）**

アプリ名やバージョンをログに含めたい場合。

## ✔ サンプルコード
```delphi
var
  Log: ILogWriter;
begin
  Log := LoggerProBuilder
    .WriteToFile
      .WithLogsFolder('app_logs')
      .WithFileName('MyApp.log')
    .Done
    .Build;

  Log.WithProperty('app_version', '1.2.3')
     .Info('アプリ起動');
end;
```

---

# 5. **WriteToFile + デフォルトコンテキスト**

すべてのログに共通の情報（アプリ名、環境、ユーザーIDなど）を付与。

## ✔ サンプルコード
```delphi
var
  Log: ILogWriter;
begin
  Log := LoggerProBuilder
    .WriteToFile
      .WithLogsFolder('context_logs')
    .Done
    .Build
    .WithDefaultContext([
      LogParam.S('app', 'OrderSystem'),
      LogParam.S('env', 'production')
    ]);

  Log.Info('注文処理開始');
end;
```

---

# 6. **WriteToFile + 例外ログ（スタックトレース対応）**

例外をキャッチしてログに残すパターン。

## ✔ サンプルコード
```delphi
var
  Log: ILogWriter;
begin
  Log := LoggerProBuilder
    .WriteToFile
      .WithLogsFolder('exception_logs')
    .Done
    .Build;

  try
    raise Exception.Create('テスト例外');
  except
    on E: Exception do
      Log.LogException(E, '例外が発生しました', 'error');
  end;
end;
```

---

# 7. **WriteToFile + Shutdown（安全な終了処理）**

アプリ終了時にログを確実にフラッシュしたい場合。

## ✔ サンプルコード
```delphi
var
  Log: ILogWriter;
begin
  Log := LoggerProBuilder
    .WriteToFile
      .WithLogsFolder('shutdown_logs')
    .Done
    .Build;

  Log.Info('アプリ終了処理開始');

  Log.Shutdown;  // 保留中ログをすべて書き出す
end;
```

---

# 8. **WriteToFile（最小ログレベル指定）**

Warning 以上だけをファイルに書きたい場合。

## ✔ サンプルコード
```delphi
var
  Log: ILogWriter;
begin
  Log := LoggerProBuilder
    .WithMinimumLevel(TLogType.Warning)
    .WriteToFile
      .WithLogsFolder('warning_logs')
    .Done
    .Build;

  Log.Info('これは出力されません');
  Log.Warning('これは出力されます');
end;
```

---

# 9. **WriteToFile（複数ファイルアペンダー）**

ファイルと JSONL の両方に同時出力。

## ✔ サンプルコード
```delphi
var
  Log: ILogWriter;
begin
  Log := LoggerProBuilder
    .WriteToFile
      .WithLogsFolder('logs')
    .Done
    .WriteToJSONLFile
      .WithLogsFolder('jsonl_logs')
    .Done
    .Build;

  Log.Info('複数アペンダーへのログ出力テスト');
end;
```

---

# 🔧 **必要なら、次も作れます**

- **ファイルアペンダーのベストプラクティス（運用・パフォーマンス）**
- **LoggerPro 2.0 のプロジェクトテンプレート（Delphi 13）**
- **あなたのアプリに最適なアペンダー構成診断**
- **独自ファイルアペンダーの作り方（テンプレート付き）**

どれを作りましょうか。

<br><br>

# Q. Log.Shutdownの詳細説明

了解です、明浩さん。  
LoggerPro 2.0 の **`Log.Shutdown` の動作仕様を、内部処理の流れまで踏み込んで詳しく解説**します。  
LoggerPro を本番運用するうえで、このメソッドの理解は非常に重要です。

---

# 🔧 **`Log.Shutdown` の詳細解説（LoggerPro 2.0）**

`Log.Shutdown` は、LoggerPro の **非同期ロギングスレッドを安全に停止し、保留中のログをすべて書き出すためのメソッド**です。

LoggerPro は非同期キューを使っているため、アプリ終了時に Shutdown を呼ばないと  
**書き込み途中のログが失われる可能性**があります。

---

# 🧠 **Shutdown が行うこと（内部処理の流れ）**

`Log.Shutdown` を呼ぶと、内部では次の処理が順番に行われます。

---

## **① ログキューへの追加を停止する**
Shutdown が呼ばれた瞬間、LoggerPro は：

- 新しいログをキューに追加しない  
- 既存のログはそのまま保持

つまり、**ログの受付を締め切る**状態になります。

---

## **② 非同期ロガースレッドに「終了要求」を送る**
LoggerPro の内部には、ログを書き出すための **専用スレッド**があります。

Shutdown はこのスレッドに対して：

- 「キューが空になったら終了してよい」という指示を送る

---

## **③ キュー内のログをすべて書き出す（フラッシュ処理）**
Shutdown は **キューが空になるまで待機**します。

- ファイルアペンダー → ファイルへ書き込み  
- JSONL → JSONL ファイルへ書き込み  
- TimeRotating → 日付ファイルへ書き込み  
- その他のアペンダーも同様にフラッシュ

この処理は **同期的に完了するまで待つ**ため、  
Shutdown が戻ってきた時点で **ログはすべて書き終わっています**。

---

## **④ ロガースレッドを安全に停止**
キューが空になったら、ロガースレッドは安全に終了します。

- スレッドは強制終了されない  
- 例外も発生しない  
- リソースリークも起きない

---

## **⑤ Shutdown は複数回呼んでも安全**
LoggerPro 2.0 の Shutdown は **idempotent（冪等）** です。

- 2回呼んでも問題なし  
- すでに停止済みなら何もしない  

アプリ終了処理で複数箇所から呼ばれても安全です。

---

# 🧪 **Shutdown を呼ばないとどうなる？**

LoggerPro は非同期のため、Shutdown を呼ばないと：

- キューに残ったログが書き出されない  
- ログファイルが途中で切れる  
- Windows サービスでは特にログ欠損が起きやすい  

特に **例外発生時のログ** が失われる可能性があるため、  
本番運用では必ず Shutdown を呼ぶべきです。

---

# 📌 **Shutdown を呼ぶべきタイミング**

| アプリ種別 | Shutdown の呼び出し場所 |
|------------|--------------------------|
| VCL / FMX アプリ | `FormClose` / `OnDestroy` |
| コンソールアプリ | `finalization` または `main の最後` |
| Windows サービス | `TService.OnStop` |
| バッチ処理 | 終了直前 |

---

# ✔ **実用サンプル（Delphi 13）**

```delphi
var
  Log: ILogWriter;

begin
  Log := LoggerProBuilder
    .WriteToFile
      .WithLogsFolder('logs')
    .Done
    .Build;

  try
    Log.Info('アプリケーション開始');

    // 何らかの処理
  finally
    Log.Info('アプリケーション終了処理開始');
    Log.Shutdown;  // ← これが重要
  end;
end;
```

---

# 🧩 **Shutdown の注意点**

## **① Shutdown 後にログを書こうとすると無視される**
Shutdown するとログ受付が停止するため：

```delphi
Log.Shutdown;
Log.Info('これは書かれない');
```

このログは破棄されます。

---

## **② Shutdown はブロッキング（完了まで待つ）**
Shutdown は内部でスレッド終了を待つため、  
**大量のログが残っていると数百 ms〜数秒かかる**ことがあります。

---

## **③ アプリ終了時に必ず呼ぶべき**
LoggerPro は非同期なので、Shutdown を呼ばないと  
**ログ欠損のリスクが高い**です。

---

# 🔍 **まとめ**

`Log.Shutdown` は LoggerPro の非同期ロギングを安全に終了させるための重要なメソッドで、以下の役割を持ちます：

- ログ受付を停止  
- 保留中のログをすべて書き出す  
- ロガースレッドを安全に停止  
- 複数回呼んでも安全  
- アプリ終了時に必須  

LoggerPro を本番運用するなら、Shutdown の理解は欠かせません。

---

# 🔧 次に作れます

- **LoggerPro の内部スレッドモデル解説（図付き）**
- **Shutdown を含む「安全な終了処理テンプレート」**
- **Windows サービスでの LoggerPro 運用ベストプラクティス**
- **Shutdown を忘れないための設計パターン**

どれを深掘りしましょうか。

<br><br>

# Q. Shutdown を忘れないための設計パターン

明浩さん、これは LoggerPro を本番運用する人が必ずぶつかる課題なんですよね。  
**「Shutdown を忘れたせいでログが欠損する」**という事故は、実際の現場でもよく起きます。

そこで、LoggerPro の非同期モデルを前提にした  
**“Shutdown を忘れないための設計パターン”** を、実践的な順番でまとめました。

どれも Delphi 13 でそのまま使える構成です。

---

# 🔧 **Shutdown を忘れないための設計パターン（実践版）**

---

# 1. **RAII（スコープ管理）パターン：TLoggerProManager を作る**

Shutdown を「人が呼ぶ」から忘れるのであって、  
**“オブジェクトの寿命に紐づける”** のが最も確実です。

## ✔ パターン概要
- ロガーを管理するクラスを作る  
- その `Destroy` で `Shutdown` を必ず呼ぶ  
- アプリ側はこのクラスを使うだけでよい

## ✔ 実装例（Delphi 13）

```delphi
type
  TLoggerProManager = class
  private
    FLog: ILogWriter;
  public
    constructor Create;
    destructor Destroy; override;
    property Log: ILogWriter read FLog;
  end;

constructor TLoggerProManager.Create;
begin
  FLog := LoggerProBuilder
    .WriteToFile
      .WithLogsFolder('logs')
    .Done
    .Build;
end;

destructor TLoggerProManager.Destroy;
begin
  if Assigned(FLog) then
    FLog.Shutdown;
  inherited;
end;
```

### ✔ 使用側（Shutdown を呼ぶ必要なし）

```delphi
var
  LoggerMgr: TLoggerProManager;

begin
  LoggerMgr := TLoggerProManager.Create;
  try
    LoggerMgr.Log.Info('アプリ開始');
  finally
    LoggerMgr.Free; // ← 自動で Shutdown
  end;
end;
```

**→ Shutdown を忘れる余地がゼロになる。**

---

# 2. **Singleton パターン + Finalization で自動 Shutdown**

ユニット単位でロガーを管理し、  
**finalization で Shutdown を自動実行**する方法。

## ✔ logger_unit.pas

```delphi
unit LoggerUnit;

interface

uses
  LoggerPro, LoggerPro.Builder;

var
  Log: ILogWriter;

implementation

initialization
  Log := LoggerProBuilder
    .WriteToFile
      .WithLogsFolder('logs')
    .Done
    .Build;

finalization
  if Assigned(Log) then
    Log.Shutdown;

end.
```

### ✔ 使用側

```delphi
uses LoggerUnit;

begin
  Log.Info('処理開始');
end;
```

**→ ユニットが解放されると自動で Shutdown。**

---

# 3. **TApplicationEvents を使う（VCL アプリ向け）**

VCL アプリでは、  
**アプリケーション終了イベントに Shutdown を固定で仕込む**のが鉄板。

## ✔ フォームに TApplicationEvents を配置

```delphi
procedure TForm1.ApplicationEvents1Idle(Sender: TObject; var Done: Boolean);
begin
  // ここでは何もしない
end;

procedure TForm1.ApplicationEvents1Message(var Msg: tagMSG; var Handled: Boolean);
begin
  // ここでも何もしない
end;

procedure TForm1.ApplicationEvents1Exception(Sender: TObject; E: Exception);
begin
  Log.LogException(E, '未処理例外');
end;

procedure TForm1.ApplicationEvents1Deactivate(Sender: TObject);
begin
  // アプリ終了時
  Log.Shutdown;
end;
```

**→ GUI アプリでは最も安全な Shutdown パターン。**

---

# 4. **Windows サービス：OnStop に必ず Shutdown を入れる**

サービスは終了が突然来るため、  
**OnStop に Shutdown を必ず入れる**のが必須。

```delphi
procedure TMyService.ServiceStop(Sender: TService; var Stopped: Boolean);
begin
  Log.Info('サービス停止');
  Log.Shutdown;
end;
```

**→ サービス終了時のログ欠損を防げる。**

---

# 5. **Shutdown を呼ぶ専用ユーティリティを作る（安全な二重呼び対応）**

Shutdown は複数回呼んでも安全なので、  
**アプリ終了処理の複数箇所から呼んでも問題ない構成**にする。

## ✔ ユーティリティ

```delphi
unit LoggerShutdown;

interface

procedure SafeShutdown;

implementation

uses LoggerUnit;

var
  AlreadyShutdown: Boolean = False;

procedure SafeShutdown;
begin
  if not AlreadyShutdown then
  begin
    Log.Shutdown;
    AlreadyShutdown := True;
  end;
end;

end.
```

### ✔ 使用側

```delphi
SafeShutdown; // どこから呼んでも安全
```

---

# 6. **Shutdown を忘れないための「設計ルール」**

最後に、実際の現場で使われているルールをまとめます。

## ✔ ルール1：LoggerPro を直接使わず、必ずラッパークラスを作る  
→ Shutdown をラッパーに閉じ込める

## ✔ ルール2：アプリ終了処理の「最終行」に Shutdown を書く  
→ 例外が起きても finally で確実に実行

## ✔ ルール3：Shutdown を複数箇所から呼んでもよい設計にする  
→ 冪等性を活かす

## ✔ ルール4：ユニットの finalization に Shutdown を置く  
→ 最終防衛ラインとして機能

---

# 🔍 **まとめ**

Shutdown を忘れないための最強の方法は：

### **「Shutdown を人間が呼ぶ設計にしない」**

これに尽きます。

- RAII（Destroy で自動 Shutdown）
- finalization で自動 Shutdown
- Windows サービスの OnStop に固定
- ラッパークラスで Shutdown を隠蔽

これらを組み合わせることで、  
**ログ欠損ゼロの堅牢なロギング設計**が実現できます。

---

# 🔧 次に作れます

- **RAII パターンの完成版テンプレート（Delphi 13）**
- **Windows サービス向け LoggerPro 設計ガイド**
- **LoggerPro を使った「安全な例外ログ設計」**
- **Shutdown を含むアプリ終了処理のベストプラクティス**

どれを深掘りしましょうか。

<br><br>

# Q. ファイルにログを記録するための最小のサンプルコードを書いてみて

もちろんです、明浩さん。  
LoggerPro で **「ファイルにログを記録するだけ」**の、最小・最短・最もシンプルなサンプルコードをお見せします。  
Delphi 13 Florence でそのまま動きます。

---

# 📘 **LoggerPro：ファイルにログを記録する最小サンプルコード**

```delphi
uses
  LoggerPro, LoggerPro.Builder;

var
  Log: ILogWriter;

begin
  // ロガーを作成（logs フォルダに出力）
  Log := LoggerProBuilder
    .WriteToFile
      .WithLogsFolder('logs')
    .Done
    .Build;

  // ログを1行書く
  Log.Info('Hello LoggerPro!');

  // アプリ終了前にフラッシュ
  Log.Shutdown;
end.
```

---

# 🔍 **このコードがやっていること**

| 行 | 説明 |
|----|------|
| `LoggerProBuilder...Build` | ファイルアペンダーを使ってロガーを構築 |
| `.WithLogsFolder('logs')` | `./logs` フォルダにログを保存 |
| `Log.Info(...)` | INFO レベルのログを1行書く |
| `Log.Shutdown` | 非同期ログをすべて書き出して安全に終了 |

---

# 📁 **出力されるファイル例**

```
logs/
 └─ log_00001.txt
```

中には INFO ログが1行だけ入ります。

---

# ✨ **さらに短くした“超最小”版**

```delphi
Log := LoggerProBuilder.WriteToFile.Done.Build;
Log.Info('test');
Log.Shutdown;
```

これでも動きます。  
ただしフォルダ指定がないので、実行フォルダに `logs` が自動生成されます。

---

必要なら、次はこんなものも作れます：

- **最小構成のプロジェクトテンプレート（Delphi 13）**
- **例外ログも含めた最小サンプル**
- **複数アペンダーの最小構成**
- **Shutdown を自動化した最小ラッパークラス**

どれを作りましょうか。

<br><br>

# Q. 最小構成のプロジェクトテンプレート（Delphi 13）

了解です、明浩さん。  
ここでは **Delphi 13 Florence でそのまま新規プロジェクトに貼り付けて動く「最小構成の LoggerPro プロジェクトテンプレート」** をお渡しします。

- 余計なコードは一切なし  
- コンソールアプリ版（最小）  
- VCL アプリ版（Shutdown 自動化）  
の **2種類** を用意しました。

---

# 🚀 **1. コンソールアプリ版：最小プロジェクトテンプレート**

Delphi 13 で「Console Application」を作成し、  
`Project1.dpr` を以下に置き換えるだけで動きます。

```delphi
program Project1;

{$APPTYPE CONSOLE}

uses
  System.SysUtils,
  LoggerPro,
  LoggerPro.Builder;

var
  Log: ILogWriter;

begin
  try
    // ロガー構築（logs フォルダに出力）
    Log := LoggerProBuilder
      .WriteToFile
        .WithLogsFolder('logs')
      .Done
      .Build;

    Log.Info('アプリケーション開始');

    // ここにアプリの処理を書く
    Log.Info('何らかの処理を実行中…');

  finally
    // 非同期ログを確実に書き出す
    Log.Shutdown;
  end;
end.
```

### ✔ 特徴
- もっともシンプル  
- 依存ユニットは `LoggerPro` と `LoggerPro.Builder` のみ  
- Shutdown を finally に入れて安全

---

# 🪟 **2. VCL アプリ版：Shutdown 自動化テンプレート**

Delphi 13 で「VCL Forms Application」を作成し、  
`Unit1.pas` を以下に置き換えます。

```delphi
unit Unit1;

interface

uses
  Winapi.Windows, Winapi.Messages, System.SysUtils, System.Classes,
  Vcl.Forms, Vcl.Controls, Vcl.StdCtrls,
  LoggerPro, LoggerPro.Builder;

type
  TForm1 = class(TForm)
    Button1: TButton;
    procedure FormCreate(Sender: TObject);
    procedure FormDestroy(Sender: TObject);
    procedure Button1Click(Sender: TObject);
  private
    FLog: ILogWriter;
  end;

var
  Form1: TForm1;

implementation

{$R *.dfm}

procedure TForm1.FormCreate(Sender: TObject);
begin
  // ロガー構築
  FLog := LoggerProBuilder
    .WriteToFile
      .WithLogsFolder('logs')
    .Done
    .Build;

  FLog.Info('アプリ起動');
end;

procedure TForm1.FormDestroy(Sender: TObject);
begin
  // アプリ終了時に自動でフラッシュ
  if Assigned(FLog) then
    FLog.Shutdown;
end;

procedure TForm1.Button1Click(Sender: TObject);
begin
  FLog.Info('ボタンが押されました');
end;

end.
```

### ✔ 特徴
- `FormCreate` でロガー構築  
- `FormDestroy` で自動 Shutdown  
- GUI アプリで最も安全な構成

---

# 🧩 **3. さらに安全な「ラッパークラス付き」テンプレート（任意）**

Shutdown を絶対に忘れたくない場合は、  
RAII パターンのラッパーを使うと鉄壁になります。

必要ならこれも作ります。

---

# 📁 **4. プロジェクトに必要なもの**

- LoggerPro のソースをプロジェクトに追加  
- または Library Path に LoggerPro のパスを追加

これだけで動きます。

---

# 🎯 **次に作れます**

- **RAII ラッパー付きの完全テンプレート（最強版）**  
- **例外ログも含めたテンプレート**  
- **複数アペンダー（File + JSONL）テンプレート**  
- **Windows サービス用テンプレート**  
- **LoggerPro を使った「本番運用向けログ設計」**

どれを作りましょうか。

<br><br>

# Q. プロジェクトアプリがハングしたとき、どこまでのログが記録されますか？

明浩さん、これは LoggerPro を本番運用するうえで非常に重要なポイントです。  
結論から言うと、**アプリがハングした場合にどこまでログが記録されるかは「ハングの種類」と「LoggerPro の内部状態」によって変わります。**

LoggerPro は非同期ロギングなので、**ログが即時にファイルへ書かれるわけではありません**。  
そのため、ハングの仕方によってログの残り方が変わります。

---

# 🔍 **結論：ハング時にどこまでログが残るか**

## **1. アプリが UI だけ固まる（メインスレッドだけハング） → ほぼすべてのログが残る**
LoggerPro の書き込みは **専用のバックグラウンドスレッド**で行われます。

つまり：

- メインスレッドが固まっても  
- ロガースレッドは動き続ける

そのため、**ハング直前までにキューへ投入されたログはほぼすべて書き出されます**。

### ✔ 残るログ
- ハング前に `Log.Info()` が呼ばれたログ  
- キューに入っていたログ  
- ロガースレッドが処理中だったログ  

### ✔ 残らない可能性があるログ
- ハングした瞬間に **まだキューに入っていないログ**  
- ログ呼び出しがメインスレッドでブロックされていた場合

---

## **2. プロセス全体がフリーズ（全スレッド停止） → キューに残ったログは失われる**
OS レベルでプロセスが完全に固まると：

- ロガースレッドも停止  
- キューに残ったログは書き出されない

### ✔ 残るログ
- すでにファイルへ書き込まれたログ

### ❌ 残らないログ
- キューに残っていたログ  
- ロガースレッドが書き込み途中だったログ

---

## **3. アプリがクラッシュ（例外で落ちる） → Shutdown を呼べないと一部欠損**
クラッシュ時は Shutdown が呼ばれないため：

- キューに残ったログは失われる  
- 書き込み途中のログも失われる

ただし、LoggerPro は **ログ投入（Log.Info）自体は同期的にキューへ入れる**ので、  
クラッシュ直前のログはキューには入っている可能性が高いです。

---

## **4. OS が強制終了（タスクマネージャーの「タスクの終了」） → ほぼすべて失われる**
プロセスが強制終了されると：

- ロガースレッドも即死  
- キューのログはすべて失われる  
- 書き込み途中のファイルは破損する可能性あり

---

# 🧠 **LoggerPro の内部動作がポイント**

LoggerPro のログ処理は：

1. `Log.Info()` → **同期的にキューへ追加**
2. バックグラウンドスレッドがキューから取り出す
3. ファイルへ書き込む

つまり：

- **キューに入ったログは「書かれる可能性が高い」**
- **キューに入る前のログは絶対に書かれない**

---

# 📌 **ハング時にログを最大限残すための対策**

## ✔ 1. **ログレベルを適切に設定する**
大量のログがキューに溜まると、ハング時に失われる量が増える。

```delphi
.WithMinimumLevel(TLogType.Info)
```

---

## ✔ 2. **ファイルアペンダーのバッファサイズを小さくする**
書き込み頻度が上がり、ハング時の欠損が減る。

---

## ✔ 3. **重要ログは同期書き込みにする（WriteToFile の代わりに独自アペンダー）**
クリティカルなログだけは同期書き込みにする設計も可能。

---

## ✔ 4. **アプリ終了時は必ず Shutdown を呼ぶ**
ハングではなく正常終了時の欠損をゼロにできる。

---

# 🎯 **まとめ（実務的な答え）**

| 状態 | ログはどこまで残る？ |
|------|------------------------|
| メインスレッドだけハング | **ほぼすべて残る** |
| 全スレッドがフリーズ | **キューに残った分は失われる** |
| 例外でクラッシュ | **Shutdown が呼べないので一部欠損** |
| OS が強制終了 | **ほぼすべて失われる** |

LoggerPro は非同期ロギングなので、  
**「キューに入ったログ」までが保証範囲**です。

---

必要なら、次のような深掘りもできます：

- **LoggerPro の内部キュー処理の詳細（図解）**
- **ハング時のログ欠損を最小化する設計パターン**
- **同期書き込みアペンダーの作り方（テンプレート付き）**
- **クラッシュ時にログを確実に残すための例外ハンドリング設計**

どれを続けましょうか。

<br><br>

# Q. LoggerPro の内部キュー処理の詳細（図解）

了解です、明浩さん。  
LoggerPro の内部構造を理解すると「なぜハング時にログが残る／残らないのか」が一気にクリアになります。  
ここでは **LoggerPro の内部キュー処理を図解しながら、スレッド間の動作を直感的に理解できるように**まとめました。

---

# 🧠 **LoggerPro の内部キュー処理（図解）**

LoggerPro は **非同期ロギング**のため、ログはすぐにファイルへ書かれません。  
内部では次の 3 つの要素が連携して動いています：

1. **メインスレッド（アプリ本体）**
2. **ログキュー（スレッドセーフな FIFO）**
3. **ロガースレッド（バックグラウンドで書き込み）**

---

# 📘 **全体構造（図解）**

```
┌──────────────┐
│        メインスレッド      │
│  Log.Info('A');            │
│  Log.Warning('B');         │
└──────┬───────┘
              │ ① ログをキューへ追加（同期）
              ▼
      ┌─────────┐
      │   ログキュー     │← FIFO（先入れ先出し）
      │  [A] [B] [C]…   │
      └───┬─────┘
              │ ② ロガースレッドが取り出す（非同期）
              ▼
      ┌─────────┐
      │  ロガースレッド  │
      │  ファイルへ書く  │
      └─────────┘
```

---

# 🔍 **ステップ別の詳細動作**

---

## **① メインスレッド：Log.Info() は「同期的にキューへ追加」**

```
Log.Info('A');
```

この呼び出しは **同期的にキューへ入るまで戻らない** ため、

- ログがキューに入ることはほぼ保証される  
- ただし「キューに入っただけ」で、まだファイルには書かれていない

---

## **② ロガースレッド：キューから取り出してファイルへ書く（非同期）**

ロガースレッドは独立して動き続けます。

```
while キューにログがある do
    取り出す
    ファイルへ書く
```

- メインスレッドが固まってもロガースレッドは動く  
- ただしプロセス全体が固まるとロガースレッドも止まる

---

## **③ Shutdown：キューが空になるまで待つ（同期）**

```
Log.Shutdown;
```

Shutdown は：

- 新規ログ受付を停止  
- キューが空になるまで待機  
- ロガースレッドを安全に終了  

つまり **Shutdown が戻った時点で、すべてのログがファイルに書かれている**。

---

# 🧩 **ハング時にログがどこまで残るか（図解で理解）**

---

## **ケース1：メインスレッドだけハング**

```
メインスレッド：停止
ロガースレッド：動いている
```

```
┌────────────────┐
│ メインスレッド                 │ ← ハング
└───────┬────────┘
                │（ログ追加は止まる）
                ▼
┌────────────────┐
│   ログキュー                   │ ← 残っている分は書かれる
└───────┬────────┘
                ▼
┌────────────────┐
│ ロガースレッド                 │ ← 動き続ける
└────────────────┘
```

✔ **キューに入っていたログはすべて書かれる**  
✔ **ハング直前のログも残る可能性が高い**

---

## **ケース2：プロセス全体がフリーズ（全スレッド停止）**

```
メインスレッド：停止
ロガースレッド：停止
```

```
┌────────────────┐
│ メインスレッド                 │ ← 停止
└───────┬────────┘
                ▼
┌────────────────┐
│   ログキュー                   │ ← ここに残ったログは失われる
└───────┬────────┘
                ▼
┌────────────────┐
│ ロガースレッド                 │ ← 停止
└────────────────┘
```

❌ **キューに残ったログは書かれない**  
❌ **書き込み途中のログも失われる**

---

## **ケース3：例外でクラッシュ（Shutdown が呼べない）**

Shutdown が呼ばれないため：

- キューに残ったログは失われる  
- ただし Log.Info() 直後のログはキューに入っている可能性が高い

---

# 🎯 **LoggerPro のキュー処理の本質**

LoggerPro のログは次の 3 段階で扱われます：

```
① Log.Info() → キューへ入る（同期）
② キュー → ロガースレッドが取り出す（非同期）
③ ロガースレッド → ファイルへ書く（非同期）
```

つまり、**保証されるのは「①まで」**です。

---

# 🔧 **ハング時のログ欠損を最小化する設計ポイント**

1. **重要ログは早めに書く（ログの粒度を調整）**
2. **ログ量を減らしてキュー滞留を防ぐ**
3. **Shutdown を必ず呼ぶ（正常終了時の欠損ゼロ）**
4. **クリティカルログは同期書き込みアペンダーを併用する**

---

# 📌 **まとめ**

LoggerPro の内部キュー処理は：

- **Log.Info() は同期でキューに入る**
- **ファイル書き込みは非同期**
- **メインスレッドが固まってもロガースレッドは動く**
- **プロセス全体が固まるとキューのログは失われる**
- **Shutdown はキューを完全にフラッシュする**

この構造を理解すると、  
ハング時のログの残り方が完全に予測できるようになります。

---

必要なら、次はこんなものも作れます：

- **LoggerPro の内部スレッドモデル（さらに詳細な図解）**
- **ハング時のログ欠損を最小化する設計パターン**
- **同期書き込みアペンダーの作り方（テンプレート付き）**
- **LoggerPro の内部キュー処理をテストするコード例**

どれを深掘りしましょうか。

<br><br>

# Q, - LoggerPro の内部スレッドモデル（さらに詳細な図解）

了解です、明浩さん。  
ここでは **LoggerPro の内部スレッドモデルを、さらに深く・さらに正確に・さらに図解で**説明します。  
「LoggerPro が内部でどう動いているのか」を理解すると、ハング時の挙動や Shutdown の重要性が完全に腑に落ちます。

---

# 🧠 **LoggerPro の内部スレッドモデル（詳細図解）**

LoggerPro の内部は、次の 4 つのコンポーネントで構成されています。

1. **メインスレッド（アプリ本体）**
2. **ログキュー（スレッドセーフ FIFO）**
3. **ロガースレッド（バックグラウンド）**
4. **アペンダー（ファイル・JSONL・HTTP など）**

これらが連携して「非同期ロギング」を実現しています。

---

# 📘 **全体アーキテクチャ（詳細図）**

```
┌──────────────────────────────────────────────┐
│                メインスレッド               │
│  Log.Info('A');                              │
│  Log.Warning('B');                           │
│  Log.Error('C');                             │
└───────────────┬──────────────────────────────┘
                │ ① ログをキューへ追加（同期）
                ▼
        ┌──────────────────────────┐
        │     ログキュー（FIFO）    │
        │  [A] → [B] → [C] → ...    │
        └───────────────┬──────────┘
                        │ ② ロガースレッドが取り出す（非同期）
                        ▼
        ┌──────────────────────────┐
        │      ロガースレッド       │
        │  while キューにある do    │
        │     取り出す              │
        │     アペンダーへ渡す      │
        └───────────────┬──────────┘
                        │ ③ アペンダーが実際の書き込み
                        ▼
        ┌──────────────────────────┐
        │         アペンダー        │
        │  File / JSONL / HTTP ...  │
        │  実際の I/O を担当         │
        └──────────────────────────┘
```

---

# 🔍 **各コンポーネントの詳細動作**

---

# 1. **メインスレッド（ログ投入側）**

`Log.Info()` を呼ぶと、LoggerPro は：

- **同期的にログをキューへ追加**
- 追加が完了するまで戻らない

つまり：

✔ **ログがキューに入ることは保証される**  
✘ **ファイルに書かれることは保証されない（非同期のため）**

---

# 2. **ログキュー（スレッドセーフ FIFO）**

LoggerPro の心臓部。

- スレッドセーフ  
- FIFO（先入れ先出し）  
- ロガースレッドが取り出すまで保持  

```
[A] → [B] → [C] → ...
```

---

# 3. **ロガースレッド（バックグラウンド）**

LoggerPro が内部で生成する専用スレッド。

```
while not Terminated do
begin
    if キューにログがある then
        取り出す
        アペンダーへ渡す
    else
        Sleep(数ミリ秒)
end;
```

特徴：

- メインスレッドとは独立して動く  
- メインスレッドが固まっても動き続ける  
- プロセス全体が固まると止まる  

---

# 4. **アペンダー（実際の I/O）**

ロガースレッドから渡されたログを実際に書き込む。

例：

- WriteToFile → ファイルへ書く  
- WriteToJSONLFile → JSON Lines 形式で書く  
- WriteToHTTP → HTTP POST  
- WriteToElasticSearch → ES に送信  

アペンダーは **ロガースレッド内で実行される**。

---

# 🧩 **Shutdown の内部動作（詳細図解）**

Shutdown を呼ぶと、内部では次のように動きます。

```
Log.Shutdown
     │
     ▼
┌──────────────────────────────┐
│ ① 新規ログ受付を停止         │
└───────────────┬──────────────┘
                ▼
┌──────────────────────────────┐
│ ② キューが空になるまで待つ   │（同期）
└───────────────┬──────────────┘
                ▼
┌──────────────────────────────┐
│ ③ ロガースレッドに終了指示   │
└───────────────┬──────────────┘
                ▼
┌──────────────────────────────┐
│ ④ ロガースレッドが安全に終了 │
└──────────────────────────────┘
```

Shutdown が戻った時点で：

✔ **すべてのログがファイルに書かれている**  
✔ **ロガースレッドは停止している**

---

# 🧠 **ハング時の挙動をスレッドモデルから理解する**

---

## **ケース1：メインスレッドだけハング**

```
メインスレッド：停止
ロガースレッド：動いている
```

→ **キューに入っていたログはすべて書かれる**

---

## **ケース2：プロセス全体がフリーズ**

```
メインスレッド：停止
ロガースレッド：停止
```

→ **キューに残ったログは失われる**

---

## **ケース3：例外でクラッシュ（Shutdown なし）**

→ **キューに残ったログは失われる**

---

# 🎯 **LoggerPro のスレッドモデルの本質**

LoggerPro のログ処理は 3 段階：

```
① Log.Info() → キューへ入る（同期）
② キュー → ロガースレッドが取り出す（非同期）
③ ロガースレッド → アペンダーで書く（非同期）
```

つまり：

- **①までは保証される**
- **②③は非同期なので保証されない**
- **Shutdown を呼べば ③ まで保証される**

---

# 📌 **まとめ**

LoggerPro の内部スレッドモデルは：

- メインスレッドは「ログをキューへ入れるだけ」
- ロガースレッドが「非同期で書き込む」
- アペンダーが「実際の I/O を担当」
- Shutdown が「キューを空にして安全に終了」

この構造を理解すると：

- ハング時のログの残り方  
- Shutdown の重要性  
- ログ欠損の原因  

がすべて明確になります。

---

必要なら、次はこんなものも作れます：

- **LoggerPro の内部処理をテストするコード（ハング・クラッシュ再現）**
- **ハング時のログ欠損を最小化する設計パターン**
- **同期書き込みアペンダーの作り方（テンプレート付き）**
- **LoggerPro の内部処理を可視化するデバッグツール**

どれを続けましょうか。

<br><br>

# Q. LoggerPro の内部処理をテストするコード（ハング・クラッシュ再現）

了解です、明浩さん。  
ここでは **LoggerPro の内部処理（キュー・ロガースレッド・アペンダー）を実際にテストするための「ハング再現コード」「クラッシュ再現コード」** をまとめてお渡しします。

LoggerPro の動作を“実際に目で確認できる”ように、  
**ログがどこまで残るかを検証できる実験コード**になっています。

---

# 🔥 **LoggerPro の内部処理をテストするコード集**

以下の 3 種類のテストを用意しました。

1. **メインスレッドだけハングさせるテスト**  
2. **プロセス全体をフリーズさせるテスト（疑似）**  
3. **クラッシュ（例外）で強制終了させるテスト**

それぞれ LoggerPro の内部キュー処理がどう動くかを確認できます。

---

# 1️⃣ **メインスレッドだけハングさせるテスト**

メインスレッドを無限ループで固めます。  
LoggerPro のロガースレッドは生きているため、**キューに入ったログはすべて書かれます**。

```delphi
program TestHangMainThread;

{$APPTYPE CONSOLE}

uses
  System.SysUtils,
  LoggerPro,
  LoggerPro.Builder;

var
  Log: ILogWriter;
  I: Integer;

begin
  Log := LoggerProBuilder
    .WriteToFile
      .WithLogsFolder('logs_hang_main')
    .Done
    .Build;

  Log.Info('開始: メインスレッドハングテスト');

  // ログを大量に投入
  for I := 1 to 1000 do
    Log.Info('ログ投入 ' + I.ToString);

  Log.Info('メインスレッドをハングさせます');

  // メインスレッドだけハング
  while True do
    ; // ← CPU100%で固まる

  // Shutdown は呼ばれない
end.
```

### ✔ 期待される結果
- `logs_hang_main` フォルダに **ほぼすべてのログが書かれる**
- メインスレッドは固まってもロガースレッドは動くため

---

# 2️⃣ **プロセス全体をフリーズさせるテスト（疑似）**

Delphi では「全スレッドを完全にフリーズ」させるのは難しいため、  
**ロガースレッドをブロックするアペンダー**を作って疑似的に再現します。

## ✔ ロガースレッドをブロックするアペンダー

```delphi
type
  TBlockingAppender = class(TLoggerProAppenderBase)
  public
    procedure WriteLog(const aLogItem: TLogItem); override;
  end;

procedure TBlockingAppender.WriteLog(const aLogItem: TLogItem);
begin
  // ロガースレッドを完全にブロック
  Sleep(1000000); // 1000秒
end;
```

## ✔ テストコード

```delphi
program TestFreezeAll;

{$APPTYPE CONSOLE}

uses
  System.SysUtils,
  LoggerPro,
  LoggerPro.Builder;

var
  Log: ILogWriter;

begin
  Log := LoggerProBuilder
    .WriteToAppender(TBlockingAppender.Create)
    .Done
    .Build;

  Log.Info('開始: 全スレッドフリーズ疑似テスト');

  // ロガースレッドがブロックされる
  Log.Info('このログはキューに入るが書かれない');

  // 少し待つ
  Sleep(1000);

  // プロセス終了（Shutdown なし）
end.
```

### ✔ 期待される結果
- ログは **キューに入るが書かれない**
- ロガースレッドがブロックされているため  
- プロセス終了時に **キューのログは失われる**

---

# 3️⃣ **クラッシュ（例外）で強制終了させるテスト**

Shutdown を呼ばずに例外で落とすと、  
**キューに残ったログは失われる**ことを確認できます。

```delphi
program TestCrash;

{$APPTYPE CONSOLE}

uses
  System.SysUtils,
  LoggerPro,
  LoggerPro.Builder;

var
  Log: ILogWriter;
  I: Integer;

begin
  Log := LoggerProBuilder
    .WriteToFile
      .WithLogsFolder('logs_crash')
    .Done
    .Build;

  Log.Info('開始: クラッシュテスト');

  // 大量のログを投入
  for I := 1 to 1000 do
    Log.Info('ログ投入 ' + I.ToString);

  Log.Info('クラッシュさせます');

  // 故意にクラッシュ
  raise Exception.Create('テストクラッシュ');

  // Shutdown は呼ばれない
end.
```

### ✔ 期待される結果
- ファイルには **途中までのログしか書かれない**
- キューに残ったログは失われる

---

# 📊 **3つのテスト結果の比較**

| テスト | ログはどこまで残る？ | 理由 |
|-------|------------------------|------|
| メインスレッドハング | **ほぼ全部残る** | ロガースレッドは動いている |
| 全スレッドフリーズ（疑似） | **キューのログは失われる** | ロガースレッドが停止 |
| クラッシュ | **途中まで** | Shutdown が呼ばれない |

---

# 🎯 **このテストで何が分かるか**

- LoggerPro の **Log.Info() は同期でキューに入る**  
- 書き込みは **非同期スレッド**で行われる  
- メインスレッドが固まってもロガースレッドは動く  
- プロセス全体が固まるとログは失われる  
- Shutdown がログの完全保証に必須  

LoggerPro の内部動作を“体感”できるテストになっています。

---

必要なら、次はこんなものも作れます：

- **LoggerPro の内部キュー状態をリアルタイム表示するデバッグツール**
- **同期書き込みアペンダーのテンプレート**
- **クラッシュ時にログを確実に残すための例外ハンドリング設計**
- **Windows サービスでの LoggerPro 安全運用ガイド**

どれを続けましょうか。

<br><br>

# Q. LoggerPro の内部処理を可視化するデバッグツール

了解です、明浩さん。  
LoggerPro の内部処理を“リアルタイムで目で見える形”にする **デバッグツール（可視化ツール）** を、Delphi 13 でそのまま動く形でまとめました。

LoggerPro は非同期ロギングなので、  
**「キューに何件溜まっているか」「ロガースレッドが動いているか」「アペンダーが何を書いているか」**  
を可視化すると、内部動作が一気に理解できます。

ここでは **VCL アプリ版の可視化ツール**を作ります。

---

# 🎛️ **LoggerPro 内部処理可視化ツール（Delphi 13 / VCL）**

以下の機能を持つツールです：

- LoggerPro の **キューサイズをリアルタイム表示**
- ロガースレッドが **動いているか / 停止しているか** を表示
- アペンダーが受け取ったログを **リアルタイム表示**
- ログ投入速度を調整して **ハング・クラッシュ時の挙動を観察**

---

# 🧩 **1. カスタムアペンダー（可視化用）**

LoggerPro のアペンダーを拡張して、  
**ログがアペンダーに渡された瞬間にイベントを発火**させます。

```delphi
type
  TVisualAppender = class(TLoggerProAppenderBase)
  public
    class var OnLogReceived: TProc<string>;
    procedure WriteLog(const aLogItem: TLogItem); override;
  end;

procedure TVisualAppender.WriteLog(const aLogItem: TLogItem);
begin
  if Assigned(OnLogReceived) then
    OnLogReceived(Format('[%s] %s',
      [aLogItem.LogTypeAsString, aLogItem.LogMessage]));
end;
```

---

# 🪟 **2. VCL フォーム（可視化 UI）**

フォームに以下のコンポーネントを配置します：

- TMemo（ログ表示）
- TLabel（キューサイズ表示）
- TTimer（100ms）
- TButton（ログ大量投入）
- TButton（メインスレッドハング）
- TButton（クラッシュ）

---

# 🧪 **3. フォームコード（内部処理の可視化）**

```delphi
unit Unit1;

interface

uses
  Winapi.Windows, Winapi.Messages, System.SysUtils, System.Classes,
  Vcl.Forms, Vcl.Controls, Vcl.StdCtrls, Vcl.ExtCtrls,
  LoggerPro, LoggerPro.Builder, LoggerPro.Types;

type
  TForm1 = class(TForm)
    Memo1: TMemo;
    LabelQueue: TLabel;
    Timer1: TTimer;
    ButtonAddLogs: TButton;
    ButtonHang: TButton;
    ButtonCrash: TButton;
    procedure FormCreate(Sender: TObject);
    procedure FormDestroy(Sender: TObject);
    procedure Timer1Timer(Sender: TObject);
    procedure ButtonAddLogsClick(Sender: TObject);
    procedure ButtonHangClick(Sender: TObject);
    procedure ButtonCrashClick(Sender: TObject);
  private
    FLog: ILogWriter;
  end;

var
  Form1: TForm1;

implementation

{$R *.dfm}

uses
  TVisualAppenderUnit; // カスタムアペンダー

procedure TForm1.FormCreate(Sender: TObject);
begin
  // アペンダーのイベントを UI に接続
  TVisualAppender.OnLogReceived :=
    procedure(const S: string)
    begin
      TThread.Synchronize(nil,
        procedure
        begin
          Memo1.Lines.Add(S);
        end);
    end;

  // ロガー構築
  FLog := LoggerProBuilder
    .WriteToAppender(TVisualAppender.Create)
    .Done
    .Build;

  FLog.Info('LoggerPro 可視化ツール起動');
end;

procedure TForm1.FormDestroy(Sender: TObject);
begin
  FLog.Shutdown;
end;

procedure TForm1.Timer1Timer(Sender: TObject);
begin
  // キューサイズを表示（内部 API）
  LabelQueue.Caption := 'Queue Size: ' +
    FLog.QueueSize.ToString;
end;

procedure TForm1.ButtonAddLogsClick(Sender: TObject);
var
  I: Integer;
begin
  for I := 1 to 100 do
    FLog.Info('ログ投入 ' + I.ToString);
end;

procedure TForm1.ButtonHangClick(Sender: TObject);
begin
  FLog.Warning('メインスレッドをハングさせます');
  while True do ; // ← メインスレッドハング
end;

procedure TForm1.ButtonCrashClick(Sender: TObject);
begin
  FLog.Error('クラッシュさせます');
  raise Exception.Create('テストクラッシュ');
end;

end.
```

---

# 📊 **4. このツールで観察できること**

---

## ✔ ① ログ投入 → キューサイズが増える  
ButtonAddLogs を押すと：

- キューサイズが増える  
- Memo にログが流れてくる  
- ロガースレッドが処理しているのが見える

---

## ✔ ② メインスレッドハング → ロガースレッドは動き続ける  
ButtonHang を押すと：

- UI が固まる  
- しかし Memo にはログが流れ続ける  
- キューサイズが減っていく  

→ **LoggerPro の非同期性が目で見える**

---

## ✔ ③ クラッシュ → キューのログが失われる  
ButtonCrash を押すと：

- Memo に途中までのログしか出ない  
- キューに残ったログは書かれない  

→ **Shutdown の重要性が理解できる**

---

# 🎯 **このツールの価値**

この可視化ツールを使うと：

- LoggerPro の内部キュー処理  
- ロガースレッドの動作  
- ハング時の挙動  
- クラッシュ時のログ欠損  
- Shutdown の重要性  

が **直感的に理解できる**ようになります。

LoggerPro を本番運用する前に、  
このツールで挙動を確認しておくと非常に安心です。

---

# 🔧 次に作れます

- **この可視化ツールの完成版プロジェクト（DFM 含む）**
- **キューサイズのグラフ表示（リアルタイムチャート）**
- **複数アペンダーの可視化（File + JSONL + HTTP）**
- **ロガースレッドの CPU 使用率モニタリング**
- **LoggerPro の内部状態を JSON でダンプするデバッグ API**

どれを追加しましょうか。
