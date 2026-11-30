# 基本設計書：Minecraft統合版 プロキシ経由フォーム認証システム

| 項目 | 内容 |
|---|---|
| 文書バージョン | 0.1（ドラフト） |
| 作成日 | 2026-11-30 |
| 関連文書 | [要件定義書](01_requirements.md) |

> **凡例**：**【確認済】** 公式情報・ログで確認済み／**【要確認】** 実装前に公式ドキュメントまたは実機で確認する。要確認の項目は推測でコードを書かない。

---

## 1. システム全体構成

```mermaid
flowchart LR
    C["Windows版 Minecraft<br/>(統合版)"] -->|"UDP 19132"| W["WaterdogPE 2.0.4<br/>+ AuthProxy プラグイン"]
    W -->|"転送先: auth<br/>127.0.0.1:19133"| B["Bワールド<br/>PocketMine-MP 5.44.3<br/>+ AuthForm プラグイン"]
    B -->|"HTTP POST 127.0.0.1:19140<br/>HMAC署名付き通知"| W
    W -->|"認証済みのみ転送<br/>127.0.0.1:19135"| A["Aワールド<br/>(BDS or PocketMine-MP)"]
```

- プレイヤーが直接つなぐのはWaterdogPEの19132のみ。
- 19133（B）・19135（A）・19140（通知）は `127.0.0.1` 限定とし、外部へ公開しない。

## 2. ポート一覧

| ポート | 用途 | 公開範囲 |
|---|---|---|
| 19132 | WaterdogPE（クライアント接続、NetherNetシグナリング） | クライアントのみ |
| 19134 | WaterdogPEのWebRTC用UDP（起動ログで使用を確認。`webrtc_port: 0` の自動選択） | 非公開 |
| 19133 | Bワールド（PocketMine-MP） | 127.0.0.1 のみ |
| 19135 | Aワールド | 127.0.0.1 のみ |
| 19140 | 認証通知の受信（WaterdogPEプラグイン） | 127.0.0.1 のみ |

## 3. リポジトリ構成（GitHub）

```
minecraft-form-auth/
├─ README.md
├─ .gitignore                    … secrets・ワールドデータ・ビルド成果物を除外
├─ docs/
│   ├─ 01_requirements.md
│   └─ 02_basic_design.md
├─ scripts/
│   ├─ start-all.bat             … 起動入口（自動セットアップ→全サーバー起動）
│   ├─ setup-auth-server.ps1     … Bワールドの自動作成
│   └─ backup.ps1                … 設定変更前のバックアップ
├─ waterdog-plugin/              … Java（AuthProxy）
│   ├─ pom.xml                   … ビルド定義（Maven想定）
│   └─ src/main/
│       ├─ java/.../AuthProxyPlugin.java
│       ├─ java/.../AuthHttpServer.java
│       ├─ java/.../HmacVerifier.java
│       ├─ java/.../NonceStore.java
│       ├─ java/.../AuthStateManager.java
│       └─ resources/
│           ├─ plugin.yml
│           └─ config.yml
├─ pocketmine-plugin/            … PHP（AuthForm）
│   ├─ plugin.yml
│   ├─ resources/config.yml
│   └─ src/AuthForm/
│       ├─ Main.php
│       ├─ AuthFormUi.php
│       ├─ PasswordChecker.php
│       ├─ AuthNotifier.php      … 非同期HTTP通知
│       └─ NotifyTask.php
└─ templates/
    ├─ waterdog-config.example.yml
    └─ pocketmine-server.properties.example
```

**Gitに含めないもの（`.gitignore`）**：`secrets/`、共有秘密鍵、パスワードハッシュ入りの実設定、`auth-lobby/`・`main-world/`・`waterdog/` の実行環境、`target/`（ビルド成果物）、`backup/`。

実行環境（`C:\MinecraftNetwork\`）は、リポジトリとは別の場所に置く。

```
C:\MinecraftNetwork\              … 実行環境（Git管理しない）
├─ waterdog\                      … 設置済み
│   ├─ Waterdog.jar
│   ├─ config.yml                 … 編集済み（auth=19133, main=19135）
│   └─ plugins\AuthProxy.jar
├─ auth-lobby\                    … Bワールド（自動作成の対象）
│   ├─ PocketMine-MP.phar
│   ├─ bin\php\...
│   ├─ start.cmd
│   └─ plugins\AuthForm\ …
├─ main-world\                    … Aワールド
└─ backup\                        … 設置済み
```

## 4. 認証フロー

```mermaid
sequenceDiagram
    participant C as クライアント
    participant W as WaterdogPE
    participant B as Bワールド
    participant A as Aワールド

    C->>W: 接続（Xbox認証でXUID確定）
    W->>B: 初期接続先（auth）へ転送
    B->>C: パスワードフォーム表示
    C->>B: パスワード入力
    alt 誤り（5回未満）
        B->>C: エラー表示＋フォーム再表示
    else 5回連続で誤り
        B->>C: 切断
    else 正しい
        B->>W: POST /auth（xuid, timestamp, nonce, signature）
        W->>W: 署名・時刻・nonce検証
        W->>W: XUIDが現在 auth に接続中か照合
        W->>W: 認証済みXUIDに登録
        W-->>B: 200 OK
        W->>A: 対象プレイヤーだけ転送
    end
    Note over C,W: 切断時：認証状態を削除
```

## 5. コンポーネント設計

### 5.1 PocketMine-MPプラグイン AuthForm（PHP）

| クラス | 責務 |
|---|---|
| `Main` | プレイヤー参加イベントを受けてフォーム表示。XUID未取得なら切断。Bワールド内の操作制限 |
| `AuthFormUi` | 「サーバー認証」フォームの組み立て（入力欄1つ）。閉じられたら再表示 |
| `PasswordChecker` | `password_verify()` で照合。失敗回数をXUID単位で管理し、5回で切断 |
| `AuthNotifier` / `NotifyTask` | 成功時にHMAC署名付きでWaterdogPEへPOST。非同期（`AsyncTask`）で実行しメインスレッドを止めない。結果をメインスレッドへ戻し、失敗なら認証成功扱いにせずエラー表示 |

【要確認】フォームの実装方法（PocketMine-MP 5コアのForm機能の使い方）、非同期HTTPのAPI名。

**Bワールド内の保護（推奨）**：認証前のプレイヤーは、移動・ブロック操作・チャット・コマンドを制限する。実装方法は、イベント名を公式ドキュメントで確認してから決める。

### 5.2 WaterdogPEプラグイン AuthProxy（Java）

| クラス | 責務 |
|---|---|
| `AuthProxyPlugin` | プラグイン本体。イベント登録、HTTPサーバーの起動・停止 |
| `AuthHttpServer` | `127.0.0.1:19140` で待受。JDK標準の簡易HTTPサーバーを想定（外部ライブラリを増やさない） |
| `HmacVerifier` | HMAC-SHA256の検証（定数時間比較）、タイムスタンプ許容幅の確認 |
| `NonceStore` | 使用済みnonceを許容時間分だけ保持し、再利用を拒否（期限切れは定期削除） |
| `AuthStateManager` | 認証済みXUIDの集合管理。切断時・Bへ戻った時に削除。スレッドセーフな集合を使う |

【要確認（公式ドキュメントまたはjar内容）】

- 接続先変更（転送）を拒否できるイベントとその名前
- プレイヤーの現在の接続先サーバーを取得するメソッド
- XUIDの取得メソッド
- プレイヤーをプログラムから別サーバーへ転送するメソッド
- 切断イベント名
- HTTPスレッドからプロキシのプレイヤー操作を呼ぶときのスレッド安全性

## 6. 設計判断

### 6.1 通知方式：HTTP

要件どおりHTTPとする。WaterdogPEプラグインがサーバーとして受信し、PocketMine-MPがクライアントとして送信する。両者とも `127.0.0.1` で完結する。

### 6.2 認証通知仕様

| 項目 | 内容 |
|---|---|
| メソッド・URL | `POST http://127.0.0.1:19140/auth` |
| ヘッダー | `X-Auth-Timestamp`: UNIX秒、`X-Auth-Nonce`: ランダム16バイト以上（hex）、`X-Auth-Signature`: 署名（hex） |
| ボディ | `{"xuid":"<XUID>"}`（パスワードは含めない） |
| 署名対象文字列 | `timestamp + "\n" + nonce + "\n" + xuid` |
| 署名 | `HMAC-SHA256(共有秘密鍵, 署名対象文字列)` をhex化 |
| 時刻検証 | 受信時刻との差が許容幅（初期値30秒）以内 |
| nonce検証 | 許容幅より長く保持し、同一nonceは拒否 |
| 比較 | 署名は定数時間比較 |

応答コードの案：

| コード | 意味 |
|---|---|
| 200 | 検証成功、認証済みに登録 |
| 400 | 形式不正 |
| 401 | 署名不一致、時刻範囲外、nonce再利用 |
| 409 | XUIDが現在 `auth` に接続していない |

### 6.3 Bワールドへ戻った場合：再認証を要求する

プロキシの認証済み状態を、Aから `auth` へ戻った時点で削除する。理由は次のとおり。

- 共有端末での「認証済み状態の持ち越し」を防ぐ
- 状態遷移が単純になり、「認証済み＝Bで認証後、Aへ向かう間だけ有効」と定義できる
- 利用者の手間は増えるが、共通パスワード1つのため影響は小さい

この仕様は、要件FR-5-3の判断理由に当たる。変更したい場合はここを修正する。

### 6.4 認証済み状態の寿命

認証済みXUIDは、プレイヤーの切断または `auth` への再接続で削除する。さらに、認証後に一定時間（初期値60秒）Aへ移動しない場合も削除する案を採用する。

### 6.5 失敗回数の管理

Bワールド上でXUID単位の失敗回数を保持し、5回で切断する。切断後すぐ再接続すると回数がリセットされるため、XUID単位のクールダウン（例：切断後60秒は再試行不可）を追加する案を要件の未決事項OI-8として残す。

### 6.6 秘密情報の扱い

- 共有秘密鍵は自動セットアップ時に乱数で生成し、WaterdogPEとBワールドの両方の設定ファイルへ同じ値を書き込む
- パスワードは `password_hash()` の結果のみを設定ファイルへ保存する
- パスワード・秘密鍵・ハッシュはログへ出力しない

## 7. 設定ファイル設計

### 7.1 WaterdogPE本体 `config.yml`（編集済み・変更箇所のみ）

```yaml
listener:
  priorities:
  - auth                      # 最初の接続先
servers:
  auth:
    address: 127.0.0.1:19133
    server_type: bedrock
  main:
    address: 127.0.0.1:19135
    server_type: bedrock
use_login_extras: true        # 【要確認】Bワールド側でXUIDが読めること
```

### 7.2 AuthProxy `plugins/AuthProxy/config.yml`（案）

```yaml
http:
  host: 127.0.0.1
  port: 19140
shared-secret: "<自動生成>"
auth-server: auth
main-server: main
max-clock-skew-seconds: 30
authorized-ttl-seconds: 60
```

### 7.3 AuthForm `plugin_data/AuthForm/config.yml`（案）

```yaml
password-hash: "<password_hash()の結果>"
max-failures: 5
notify-url: "http://127.0.0.1:19140/auth"
shared-secret: "<自動生成・WaterdogPE側と一致>"
messages:
  title: "サーバー認証"
  description: "メインワールドへ参加するにはパスワードを入力してください。"
  button: "認証する"
```

### 7.4 PocketMine-MP `server.properties`

- `server-port=19133`（`server-portv6` は使わない場合は無効化）
- Xbox認証：プロキシ側（WaterdogPE）で行うため、PocketMine-MP側の設定は【要確認】（`xbox-auth` の扱い。プロキシ経由接続では無効化が必要になる場合がある）

## 8. 自動セットアップ・起動設計

### 8.1 起動フロー（`scripts/start-all.bat`）

```mermaid
flowchart TD
    S["start-all.bat 実行"] --> J{"Java 17+ あり?"}
    J -- なし --> JE["案内を表示して終了"]
    J -- あり --> A{"auth-lobby が存在し<br/>PocketMine-MP.phar あり?"}
    A -- なし --> SET["setup-auth-server.ps1<br/>新規作成"]
    A -- あり --> P
    SET --> P{"AuthProxy.jar あり?"}
    P -- なし --> PE["ビルド手順を案内"]
    P -- あり --> RUN["WaterdogPE → Bワールド → Aワールド の順に起動"]
```

### 8.2 `setup-auth-server.ps1` の処理（初回のみ）

1. `C:\MinecraftNetwork\auth-lobby` が存在し、かつ `PocketMine-MP.phar` があれば何もせず終了（既存データは触らない）
2. 関連ファイルがある場合は `backup\` へコピー
3. GitHubのリリースAPI（`https://api.github.com/repos/pmmp/PocketMine-MP/releases/latest`）から、5系の `PocketMine-MP.phar`、`start.cmd` を取得【確認済：APIで5.44.3が取得できた】
4. PHPバイナリを取得【要確認：`pmmp/PHP-Binaries` の正式な取得方法とバージョン対応】
5. `plugins\AuthForm` を配置し、`config.yml` を生成（共有秘密鍵の乱数生成、パスワードの入力受付と `password_hash()` 化）
6. `server.properties` に `server-port=19133` などを書き込む
7. WaterdogPE側の `plugins\AuthProxy\config.yml` に同じ共有秘密鍵を書き込む

注意：`update.pmmp.io` は実施時に `error code: 522` を返したため、取得元には依存しない。

### 8.3 Minecraft起動との関係

ゲーム本体は、サーバーを起動できない。運用は「先に `start-all.bat` を実行し、サーバーが待受状態になってからMinecraftを起動する」とする。

## 9. 接続手順（クライアント）

1. Windows版Minecraft → 「プレイ」→「サーバー」→「サーバーを追加」
2. サーバー名は任意、アドレスは `127.0.0.1`、ポートは `19132`
3. 接続後、パスワードフォームが表示される

`localhost` は使用せず、`127.0.0.1` を入力する。接続できない場合のみ、管理者権限のPowerShellで `CheckNetIsolation LoopbackExempt -a -n="Microsoft.MinecraftUWP_8wekyb3d8bbwe"` を検討する（現行のGDK版で必要かは【要確認】）。

## 10. エラー処理方針

| 事象 | 動作 |
|---|---|
| 通知失敗（接続不可、タイムアウト、非200） | 認証成功扱いにしない。プレイヤーへエラー表示し、フォームを再表示 |
| XUID取得不可 | 認証を拒否（Bワールドで切断） |
| 通知は有効だがXUIDがB未接続 | 409で拒否。転送しない |
| WaterdogPE再起動 | 認証済み状態は消える（メモリのみ）。再認証が必要 |
| 署名不一致・古いタイムスタンプ・nonce再利用 | 401で拒否。ログに事象のみ記録（秘密情報は出さない） |

## 11. 開発・検証の進め方（段階）

| 段階 | 内容 | 検証 |
|---|---|---|
| 1 | 環境確認 | `java -version`、各ソフトの起動ログ |
| 2 | WaterdogPE→Bワールドへの接続、XUIDのログ出力 | OI-3、OI-5の確認 |
| 3 | フォーム認証（Bワールドのみ） | T-1、T-2、T-3、T-10 |
| 4 | HMAC署名付き通知とWaterdogPE側の検証 | T-5、T-6 |
| 5 | 認証済みのみAへ転送、Aの動作確認 | T-4、T-7、T-9、OI-1 |
| 6 | セキュリティ確認、自動セットアップの検証 | T-1〜T-12 |

自動セットアップ（FR-6）は段階3でBワールドの手動導入が済んだ後、その手順をスクリプト化して段階6で検証する。

## 12. ブランチ運用（GitHub）

- `main`：動作確認済みのものだけ
- `develop`：開発の統合先
- `feature/<段階名>`：例）`feature/stage3-form-auth`
- コミットメッセージには、対応する要件ID（例：`FR-2-5`）を含める
- 実機で確認できた項目だけ、このドキュメントの【要確認】を【確認済】に更新する
