**日本語** · [English](Native-Studio-and-Wizard) · [한국어](Native-Studio-and-Wizard-ko)

# ネイティブ・コンパイラ Studio & 対話型ウィザード (`v1.6.0`)

`v1.3.3`〜`v1.4.0` では、`judeccaFIR` の単体バイナリに **ネイティブデスクトップ・コンパイラ Studio（`judeccaFIR gui`）** と **初心者向け対話型ターミナルウィザード（`judeccaFIR`）** が標準搭載されました。ブラウザは不要で、GUI ライブラリへの静的リンクもゼロです（`ldd judeccaFIR` は変わらず `libc.so.6` のみに依存します）。

> [!TIP]
> 初めて Judecca FIR を使う場合は、ターミナルで引数なしに `./judeccaFIR` を実行して対話型ウィザードを開くか、`./judeccaFIR gui` でコードエディタ・5 ターゲットのクロスコンパイル・オフライン OTP/QR ツールを備えたネイティブ Studio を起動してください。

---

## アーキテクチャとワークフロー

```mermaid
flowchart LR
    A["judeccaFIR 単体バイナリ (libc.so.6 のみ)"] --> B["judeccaFIR gui (ネイティブ OS ウィンドウ)"]
    A --> C["judeccaFIR gui --web (ヘッドレス向けローカルホスト)"]
    A --> D["judeccaFIR / wizard (対話型 TTY ウィザード)"]
    B --> E["実行時 dlopen: X11 + Cairo / PangoCairo (ビットマップフォールバック)"]
    B --> F["01 Workspace · 02 Templates · 03 2FA · 04 OTP & QR"]
    F --> G["5 ターゲット: Linux x64 · Windows .exe · ARM64 Linux · ARM64 macOS · WASM"]
```

---

## 1. 内蔵ネイティブ・コンパイラ Studio (`judeccaFIR gui`)

```bash
# ネイティブデスクトップ・コンパイラ Studio を起動
./judeccaFIR gui

# 初期ウィンドウサイズを指定（フローティング / タイリング WM 対応）
./judeccaFIR gui --size 1200x760

# ディスプレイのないヘッドレスサーバー向けローカルホストモード
./judeccaFIR gui --web --port 19455
```

### GUI ライブラリへの静的リンクゼロ
- ビルド時に `judeccaFIR` がリンクするのは **`libc.so.6` のみ**です。
- 起動時に `libX11.so.6` と Cairo / PangoCairo を `dlopen` で動的ロードし、アンチエイリアス描画と **KO / EN / JA** 多言語フォント（`IBM Plex Sans KR` / `Noto Sans CJK` / `JetBrains Mono`）を表示します。
- Cairo / PangoCairo が未導入の最小構成 Linux でも、内蔵の 8×8 ビットマップレンダラーへ自動的にフォールバックします。
- X11 環境がないヘッドレスサーバーでは、`--web` を指定することで `127.0.0.1` 専用のコントロールセンターを利用できます。

### タイリング WM 対応のレスポンシブ設計
`ConfigureNotify` リサイズイベントに動的に追従し、カード高さ・サイドバー間隔・エディタ／コンソール領域・QR パネルを自動調整します。
- **タイリング WM**（Hyprland / Sway / i3）：画面半分タイル（`900x1040`）だけでなく、4 分割のコンパクト表示（`900x520`、`800x480`）でも要素が重なりません。
- **フローティングウィンドウ**：デフォルト `1120x720`、または `--size WxH` で任意のサイズを指定できます。
- **ライブ言語切替**：サイドバーから再起動なしで **KO | EN | JA** を切り替えられます。

### 4 つの Studio タブ

| タブ | 主な機能 |
|---|---|
| **`01 Workspace`** | フォルダブラウザ（`..`、サブディレクトリ、`+ New File`）、シンタックスハイライト・自動インデント・マウスクリック移動・ホイールスクロール対応の 64 KiB コードエディタ、**5 ターゲットのクロスコンパイル**（`Linux x64`、`Windows .exe`、`ARM64`、`macOS`、`WASM`）、プリセット 3 種＋個別セキュリティトグル 5 種（`--print-result`、`forge-bind`、`--enc-strings`、`--shield=max`、`--fir`）、出力パス編集、ワンクリック `Check` / `Build` / `Run` |
| **`02 Templates`** | すぐに試せるスターターテンプレートとクイックスタート例をワンクリックで `01 Workspace` エディタへ読み込み、そのまま編集・ビルド |
| **`03 2FA`** | `judeccaFIR build --2fa-discord 127.0.0.1:19455` 互換のリアルタイム 2FA 承認リスナー（ワンクリック **承認 / 拒否** ＋テストリクエスト送信）と **Forge 共有シード・ローテーター**。`v1.4.5` 以降は既定クローズ（`X-Request-Token` と 128 ビット `poll_secret` が必須。下記の注記を参照）。 |
| **`04 OTP & QR`** | Google Authenticator / Authy / 1Password 向けの 100% オフライン **ISO/IEC 18004 QR コード**生成、OTP 鍵ファイルパス・ラベル・PIN 編集、**リアルタイム 6 桁 TOTP 検証機能** |

### エディタ・キーボードショートカット (`01 Workspace`)

| ショートカット | 動作 |
|---|---|
| `Ctrl+S` | 開いているファイルを保存 |
| `Ctrl+B` | 選択中のターゲットとセキュリティ設定でビルド |
| `Ctrl+R` | ファイルを実行し、コンソールへ結果を出力 |
| `矢印` / `Home` / `End` / `PgUp` / `PgDn` | カーソルおよび表示位置の移動 |
| マウスクリック / ホイール | クリック位置へカーソル移動 / エディタ・ファイル一覧のスクロール |

<details>
<summary><strong>シェル別コマンド例（bash &amp; fish）— ネイティブ Studio &amp; ライブ 2FA 承認</strong></summary>

**bash**
```bash
# 1) ウィンドウサイズを指定してネイティブ Studio を起動
./judeccaFIR gui --size 1200x760

# 2) 別ターミナルから Studio の 03 2FA タブでの承認を要求するビルドを実行
./judeccaFIR build hello.jds --fir --2fa-discord 127.0.0.1:19455 -o hello_approved
```

**fish**
```fish
# 1) ウィンドウサイズを指定してネイティブ Studio を起動
./judeccaFIR gui --size 1200x760

# 2) Studio の 03 2FA タブでの承認を要求するビルドを実行
./judeccaFIR build hello.jds --fir --2fa-discord 127.0.0.1:19455 -o hello_approved
```

</details>

> [!NOTE]
> **2FA 承認ブリッジの既定クローズ（`v1.4.5`）:** ネイティブ `judeccaFIR gui` と `fir_gui_server`（`--web`）は、既定で `POST /request` に `X-Request-Token`（`JUDECCA_2FA_REQ_TOKEN` または起動時生成の 32 桁 16 進ランダムトークン）、`GET /poll` にリクエスト単位の 128 ビット `poll_secret` を必須とします。無効化する場合は `--allow-open-requests` を明示的に指定してください。

---

## 2. 初心者向け対話型ターミナルウィザード (`judeccaFIR` / `judeccaFIR wizard`)

対話型ターミナル（TTY）で引数なしに `./judeccaFIR` を実行すると、番号選択式の **対話型ターミナルウィザード** が自動的に起動します。

> [!NOTE]
> CI パイプラインやシェルスクリプトなど非 TTY 環境ではウィザードを起動せず、従来どおり `Usage:` のみを出力して終了します。

```bash
# TTY 上で引数なし実行するとウィザードが自動起動
./judeccaFIR

# 明示的にウィザードを起動
./judeccaFIR wizard

# CLI ヘルプ全体を表示して終了コード 0 で終了
./judeccaFIR --help
./judeccaFIR -h
./judeccaFIR help
```

### ウィザードの主な機能
- **KO / EN / JA 自動判定**：システムロケールに応じて表示言語を自動設定し、任意の画面で **`L`** キーを押すだけで切り替えられます。
- **ワンクリック・クイックスタート**：サンプル `.jds` を生成して数秒でビルド・実行を確認できます。
- **フォルダ内ファイルピッカー**：パスを手入力せず、ディレクトリを辿って `.jds` / `.jjs` / `.jai` / `.jud` / `.j9` ファイルを選択できます。
- **保護プリセット**：標準ビルド、Tier 1 オフライン強化（`--fir`、Poly-VM v4 + MBA v2）、最大強化（`--fir --shield=max --enc-strings`）から選択できます。
- **`forge-bind` & 2FA ガイド設定**：ソースリテラルのバインドや、オフライン TOTP + PIN の 2FA 鍵ファイル初期化を対話形式で完了できます。

---

## 3. ターゲット出力一覧

ネイティブ Studio（`01 Workspace`）でも CLI（`--target <名前>`）でも、Linux x86-64 上の `judeccaFIR` 単体から以下のターゲットを出力できます（コンパイラコアは LLVM 不使用。ネイティブ Linux の `--fir` / `--with-stdlib` は一時 C `0600` をシステム `cc` でコンパイルします）。

| ターゲット指定 | 出力形式 | ステータス・補足 |
|---|---|---|
| `linux-x86_64` | Linux ELF64 | **実行検証済み**の標準ネイティブターゲット（`--fir` で Tier 1 Poly-VM v4 + MBA v2 を適用） |
| `windows-x86_64` | Windows PE32+ `.exe` | **実動作クロスコンパイル（`v1.6.0`）** — `x86_64-w64-mingw32-gcc` / `FIR_CC_WINDOWS`（`--fir --shield=max` で Win32 アンチデバッグ＋`FNV-1a` 整合性検証付き；スタブは `--allow-experimental-stub`） |
| `aarch64-linux` | ARM64 Linux ELF64 | **実動作クロスコンパイル（`v1.6.0`）** — `aarch64-linux-gnu-gcc` / `FIR_CC_AARCH64`（スタブは `--allow-experimental-stub`） |
| `aarch64-macos` | Apple Silicon ARM64 Mach-O | **実験的／スタブ**のコンテナ出力（`--allow-experimental-stub` が必要） |
| `wasm32` | WebAssembly 1.0 `.wasm` | **実行検証済み**（約 455 B〜955 B バイナリ、または `--web-out <dir>` バンドル） |

---

## 4. `v1.4.0` ネイティブ Studio セキュリティ強化

`judeccaFIR 1.4.0` では、ネイティブ Studio（`judeccaFIR gui`）およびローカル 2FA・ビルド実行系に対し、ブラウザ CSRF、DNS リバインディング、シンボリックリンク競合、FD 漏洩、シークレット露出を防ぐ多層防御を導入しました。

| 保護項目 | `v1.4.0` の挙動 |
|---|---|
| **ローカル GUI ボタン専用の 2FA 承認** | `03 2FA` タブでの承認はローカル GUI ボタン操作のみに限定され、HTTP `/approve` および `/deny` エンドポイントは無効化されて常に **`403 Forbidden`** を返します。 |
| **HTTP リクエスト検証** | 厳格な `Host` 許可リスト（`127.0.0.1` / `localhost`）を強制し、クロスオリジンの `Origin` / `Sec-Fetch-Site` リクエストを遮断（**`403`**）、`Content-Type: application/json` 以外は **`415`** で拒否します。 |
| **PIN マスキング & 環境変数専用シークレット** | UI 上で PIN 入力をマスク表示し、秘密情報は子プロセスの `argv` に一切渡さず、`JUDECCA_2FA_PIN` / `JUDECCA_FORGE_SEED` 環境変数のみで受け渡します。 |
| **安全な一時ディレクトリ & シンボリックリンク対策** | プライベートな **`0700`** `mkdtemp` ディレクトリ内で **`O_NOFOLLOW`** を指定してファイルを開き、シンボリックリンク攻撃を防ぎます。 |
| **FD 隔離 & プロセスグループタイムアウト** | ソケット・FD に **`SOCK_CLOEXEC` / `FD_CLOEXEC`** を設定して子ビルドへの継承を防ぎ、**プロセスグループ単位のタイムアウト**で暴走した子タスクを確実に停止します。 |

---

## 関連ガイド

- [はじめに (Getting Started)](Getting-Started-ja) — `v1.6.0` のダウンロードと 60 秒クイックスタート
- [3 層セキュリティ・ストリーミング V5・エンクレーブ](FIR2-Shield-and-Server-Lease-ja) — Tier 1 Poly-VM v4 + MBA v2（`--fir`）、Tier 2 `--external-key --key-out` / ネイティブストリーミング V5（`FBN5`）、Tier 3 `--fir-enclave` の詳細
- [ツール・IDE・セルフホスティング](Tools-and-IDE-ja) — 内蔵 LSP 3.17 サーバー、`bindgen`、VS Code 拡張、Rust 0% 自己再ビルド
