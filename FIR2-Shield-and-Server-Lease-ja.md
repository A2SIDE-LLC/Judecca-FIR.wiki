**日本語** · [English](FIR2-Shield-and-Server-Lease) · [한국어](FIR2-Shield-and-Server-Lease-ko)

# FIR2 Shield & サーバーリース (`FIRL:` — `v1.4.1`)

`--fir` は JUDECCA プログラムを **Linux x86-64（ELF64）**、**Windows x86-64（PE32+ `.exe`）**、**AArch64 Linux（ELF64）**、および **Apple Silicon macOS（ARM64 Mach-O 64-bit）** 向けの保護されたスタンドアロンネイティブ実行ファイルへとコンパイルします。これらは純粋な `.jud` モジュールから直接出力され、**Rust 0%、LLVM・MinGW・Xcode 一切不要**です。

## FIR2 保護アーキテクチャ

```mermaid
flowchart TD
    SRC["ソース (.jds / .j9) + forge-bind"] --> GATE["2FA ゲート (--2fa-local TOTP+PIN / --2fa-discord / Studio 03 2FA)"]
    GATE --> BUILD["FIR2 コンパイラ (Speck128/128-CTR + 4 分割鍵 + 46 ハンドラ MBA VM)"]
    BUILD --> BIN["保護バイナリ (--shield=max|stealth + --enc-strings)"]
    BIN --> RUN{"実行時検証"}
    RUN -- "オンラインリース有効 (--fir-lease)" --> EXEC["オンデマンド復号 -> 実行 -> スタック消去"]
    RUN -- "改ざん / デバッガ検知 (0xCC / TracerPid)" --> DECOY["サイレントデコイ経路"]
    RUN -- "リース無し / 期限切れ" --> FAIL["フェイルクローズ (exit 5)"]
```

1. **関数単位の暗号化とスタック消去**: 各関数ペイロードは **Speck128/128-CTR** で暗号化され、**64 ビット Speck128 ARX MAC** で認証されます。関数は呼び出し時にオンデマンドでスタックメモリへ復号・実行され、リターン時に即座に消去されます。
2. **4 シェア代数的鍵分割**: 復号鍵は連続したリテラルとして保存されず、実行時に 4 つの代数的シェアから再構築されます。
3. **46 ハンドラ状態付き MBA VM**: 23 種類の VM 命令 × 2 種類の多態ホモフォン = 46 個のシャッフルされたハンドラと、`xorshift64*` ローリング鍵ストリーム状態および混合ブール算術（MBA）式を備えます。
4. **デコイ関数プール**: 引数依存のデコイ関数が本物のコードと織り交ぜて配置されます。

## クロスプラットフォーム実行ファイルのビルド（`judeccaFIR 1.4.1`）

| ターゲット | エイリアス | 出力形式 |
|---|---|---|
| `linux-x86_64`（既定） | — | Linux x86-64 ELF64 |
| `windows-x86_64` | — | Windows x86-64 PE32+ (`.exe`) |
| `aarch64-linux` | `linux-arm64` | AArch64 静的 Linux ELF64（純粋 JUDECCA ARM64 バックエンド） |
| `aarch64-macos` | `macos-arm64` | Apple Silicon ARM64 Mach-O 64-bit（純粋 JUDECCA ARM64 バックエンド） |

### Linux x86-64 ELF64
```bash
./judeccaFIR build app.jds --fir -o app_linux
./app_linux
```

### Windows PE32+ `.exe`（Linux 上で直接クロスコンパイル — MinGW 不要）
```bash
./judeccaFIR build app.jds --fir --target windows-x86_64 -o app.exe
file app.exe
# app.exe: PE32+ executable for MS Windows 6.00 (console), x86-64, 2 sections
```

### AArch64 Linux 静的 ELF64（`--target aarch64-linux` / `linux-arm64`）
```bash
./judeccaFIR build app.jds --fir --target aarch64-linux -o app_arm64_linux
# エイリアス: --target linux-arm64
file app_arm64_linux
# app_arm64_linux: ELF 64-bit LSB executable, ARM aarch64, version 1 (SYSV), statically linked
```

### Apple Silicon macOS ARM64 Mach-O 64-bit（`--target aarch64-macos` / `macos-arm64`）
```bash
./judeccaFIR build app.jds --fir --target aarch64-macos -o app_arm64_macos
# エイリアス: --target macos-arm64
file app_arm64_macos
# app_arm64_macos: Mach-O 64-bit arm64 executable
```

## 2-of-2 ライブサーバーリース結合（`firl-serve` + `--fir-lease`）

オフライン実行を暗号学的に不可能にしたいオンライン専用ソフトやライセンス管理対象ソフトでは、ビルドをライブの `FIRL:` TCP リースサーバーにバインドできます。

### ステップ 1：`FIRL:` リースサーバーを起動する
```bash
KEY="$(printf '%02x' $(seq 1 32))"
./judeccaFIR firl-serve --bind 127.0.0.1:9443 --key-hex "$KEY" &
```

### ステップ 2：リース結合された実行ファイルをビルドする
```bash
./judeccaFIR build app.jds --fir \
  --fir-lease 127.0.0.1:9443 \
  --fir-key-hex "$KEY" \
  -o app_leased
```

### ステップ 3：オンライン許可とオフライン遮断を検証する
```bash
./app_leased; echo "server ON exit=$?"    # -> runs normally (e.g. exit=42)
# Stop firl-serve, then run again:
./app_leased; echo "server OFF exit=$?"   # -> exit=5 (denied; missing second key share)
```

- **プロトコル形式**: `FIRL:` + 44 バイトのバイナリペイロード（`version`, `expires_at_unix`, `session_nonce`, `key_share`, `Speck128-MAC64`）の 16 進エンコード。
- **セキュリティ特性**: マスター鍵を保持するサーバーからの有効なライブ `FIRL:` 応答がなければ、第 2 鍵シェアはバイナリ内のどこにも存在しません。

## オンザフライ消去 & 強化リース機能

### ネイティブ揮発ワイプ（`--fir-on-the-fly`）＆ WASM Shield（`--fir-shield`）
- **`--fir-on-the-fly`**（ネイティブ `FIR2`）：関数実行直後に揮発メモリを `fir_secure_zero` で確実にゼロ消去する厳格なオンザフライ復号モードを有効化します。
  ```bash
  ./judeccaFIR build app.jds --fir --fir-on-the-fly -o app_otf
  ```
- **`--fir-shield`**（`--target wasm32`）：WASM 線形メモリ上で Speck128/128 オンザフライ復号を行い、完了直後に線形メモリおよび鍵レジスタをゼロワイプするオプトイン保護です（詳細：[WebAssembly 1.0 & `.jjs`](WebAssembly-and-JJS-ja)）。
  ```bash
  ./judeccaFIR build examples/web_demo.jjs --target wasm32 --fir-shield --web-out dist_web
  ```

### ナンス必須 TCP リース（`firl-serve --require-nonce`）
リプレイ攻撃を防ぐため、すべての TCP リースクライアントに新しいセッションナンスの提示を必須化します。
```bash
./judeccaFIR firl-serve --bind 127.0.0.1:9443 --key-hex "$KEY" --require-nonce
```

### ブラウザ向け Web リースサーバー（`firl-web-serve`）
`--fir-shield` 付き WebAssembly アプリ向けに、SplitMix64 証明検証・OS CSPRNG IP 紐付けナンス・HTTP/FIRL スマグリング拒否・定数時間 `fir_ct_eq`・IP 単位レート制限（HTTP `429`）・Slowloris 5 秒デッドラインを備えたオリジン限定 `FIRL:` リースを配信します。
```bash
./judeccaFIR firl-web-serve \
  --bind 127.0.0.1:9444 \
  --key-hex "$KEY" \
  --origin https://app.example.com \
  --ttl 60 \
  --rate-limit 30
```

## `v1.3.0` オプトイン保護スイート

`judeccaFIR 1.3.0` では、`--fir`・Personal Forge・`FIRL:` リースと組み合わせて使える 4 つのオプトイン保護レイヤーが追加されました。

### 1. 関数単位・リテラル単位の非線形ソースバインド（`forge-bind` / `forge-unbind`）
**関数単位・リテラル単位の非線形 `SplitMix64`** 変換により `.jds` ソースコードを暗号学的にバインドし、正規キーを持つ場合のみ元のソースへ完全復元できます。
```bash
# 関数・リテラル単位で非線形 SplitMix64 ソースバインドを適用
./judeccaFIR forge-bind app.jds --key-hex "$KEY" -o app.bound.jds

# 対応するキーで元のソースへ復元
./judeccaFIR forge-unbind app.bound.jds --key-hex "$KEY" -o app.restored.jds
```

### 2. ローカルオフライン 2FA（`forge-2fa-init`, `--2fa-local`）、Discord Bot 2FA & ネイティブ Studio（`--2fa-discord`）
機密性の高いビルドやアンバインド操作に 2 要素認証（完全オフライン、内蔵 **ネイティブ Studio（`judeccaFIR gui`）**、または Discord 経由の帯域外承認）を要求できます。
- **ローカルオフライン 2FA（`forge-2fa-init` + `--2fa-local`）**：**RFC 6238 TOTP** と **10,000 ラウンド PIN HMAC-SHA256** ベースの OTP 鍵ファイルを組み合わせたオフライン 2FA 保護です。
  ```bash
  # オフライン TOTP + 10,000 ラウンド PIN HMAC-SHA256 ベースの OTP 鍵ファイルを初期化
  ./judeccaFIR forge-2fa-init

  # ローカルオフライン 2FA 検証を必須化（PIN は JUDECCA_2FA_PIN 環境変数で渡します）
  ./judeccaFIR build app.jds --fir --2fa-local -o app_2fa
  ```
- **ネイティブ Studio のライブ 2FA ＆ オフライン QR（`judeccaFIR gui`、`v1.3.3`〜`v1.4.0`）**：
  - **`03 2FA` タブ**：`--2fa-discord 127.0.0.1:19455` 互換のリアルタイム承認リスナー（ワンクリック **承認 / 拒否** ＋ Forge 共有シード・ローテーター）を備えています。
  - **`04 OTP & QR` タブ**：Google Authenticator / Authy / 1Password 向けの 100% オフライン **ISO/IEC 18004 QR コード**生成と、**リアルタイム 6 桁 TOTP 検証機能**を利用できます。
- **Discord Bot 2FA（`--2fa-discord` + `tools/judecca_discord_2fa_bot.py`）**：同梱のコンパニオン Bot（`tools/judecca_discord_2fa_bot.py`）と連携し、Discord 上での対話的な帯域外承認を要求します。
  ```bash
  # コンパニオン Discord 2FA Bot を起動
  python3 tools/judecca_discord_2fa_bot.py

  # 保護ビルド時に Discord 2FA 承認を必須化
  ./judeccaFIR build app.jds --fir --2fa-discord -o app_discord_2fa
  ```

### 3. Shield プロファイル（`--shield=max` / `--shield=stealth`）＆ 文字列暗号化（`--enc-strings`）
ネイティブ保護バイナリ向けのオプトイン強化プロファイルです。
- **`--enc-strings`**：コンパイル時に文字列リテラルを XOR 暗号化し、バイナリ内に平文文字列を残しません。
- **`--shield=max` / `--shield=stealth`**：`--enc-strings` に加え、実行時の **`0xCC`（INT3）ソフトウェアブレークポイント検知** および Linux **`TracerPid` 検知** を有効化します。デバッガや改ざんを検知した場合、エラーメッセージを出さずに **サイレントデコイ** 経路へ静かに分岐します。
```bash
./judeccaFIR build app.jds --fir --shield=max -o app_max
./judeccaFIR build app.jds --fir --shield=stealth -o app_stealth
```

### 4. 46 オペコード多態 VM シャッフル（`poly-vm <seed-hex>`）
`<seed-hex>` をシードとする **Fisher-Yates シャッフル** により、全 **46 個の VM オペコード** を決定論的に置換し、プログラムの意味を変えずにシード固有の VM 命令エンコーディングを生成します。
```bash
./judeccaFIR poly-vm "$SEED_HEX"
```

## ビルドメタデータ＆シンボル辞書オプション（`v1.2.9–v1.2.9.1`）

### バイナリメタデータ／ライセンス注記（`--embed-note` / `--embed-note-file`、`v1.2.9`）
実行動作に影響を与えることなく、ユーザー指定のメタデータやライセンス注記をコンパイル済み出力へ安全に埋め込みます。
- **ネイティブ ELF / PE / Mach-O**：末尾に `JNOTE1` トレーラとしてクリーンに付加されます。
- **WebAssembly 1.0（`--target wasm32`）**：標準 W3C カスタムセクション `"judecca.note"` として出力されます。

```bash
# テキストを直接指定
./judeccaFIR build app.jds --fir --embed-note "License: MIT; Build: 2026-01" -o app_noted

# ファイルから読み込み（ネイティブおよび --target wasm32 の双方に対応）
./judeccaFIR build examples/web_demo.jjs --target wasm32 --embed-note-file NOTICE.txt --web-out dist_web
```

### 内部シンボル辞書リマッパ（`--sym-dict <file>`、`v1.2.9.1`）
ユーザー指定の単語リストファイルを用いて、ソース内で宣言された内部 `fn` / `function` 名を 1 対 1 で `<dict_word>_<hex4>` へ書き換えます。
- コメントおよび文字列リテラルの外側のみを対象とします。
- エントリポイント（`main`、`fir_entry` など）および標準ライブラリ接頭辞は自動的に保持されます。
- 実行時のオーバーヘッドや動作の変化は一切ありません。

```bash
./judeccaFIR build app.jds --fir --sym-dict words.txt -o app_remapped
```

## 正直な脅威モデルとセキュリティ境界マトリクス

Judecca FIR は、静的な抜き取り・無断再配布・ビルド資産の流出を実務的に防ぐために設計されていますが、クライアント側のハードウェアやカーネルを完全に支配する攻撃者に対して不可能な保証を主張するものではありません。配備要件に応じて以下の境界を前提に保護層を選択してください。

| 脅威シナリオ | 到達結果 | 有効な保護機能 | 運用上の指針 |
|---|---|---|---|
| **オフライン静的解析**（IDA / Ghidra / `strings` / 汎用アンパッカ） | **遮断（Blocked）** | `--fir` + `--shield=max` + `FIRL:` 2-of-2 | 関数単位の Speck128/128-CTR 暗号化、4 シェア鍵分割、46 ハンドラ MBA VM、XOR 文字列暗号化（`--enc-strings`）、およびサーバー側第 2 鍵シェアによりオフラインでの静的復元を遮断します。 |
| **個人コンパイラシード無しのソースコード流出** | **サイレントデコイ（Silent decoy）** | `forge-bind` + Personal Forge `.j9` | 所有者の 256 ビット鍵・シードが無い場合、非線形 `SplitMix64` バインドや封印 `.j9` は警告を出さずに自然なデコイ挙動へ分岐・展開されます。 |
| **ソースコード＋コンパイラ本体の同時流出** | **2FA 無しで遮断（Blocked without 2FA）** | `--2fa-local`（TOTP + PIN） / `--2fa-discord`（1 回限りの 2-of-2 承認＋通知） | オフラインの RFC 6238 TOTP + 10,000 ラウンド PIN HMAC-SHA256（`--2fa-local`）、または Discord 上の帯域外 1 回限り承認（`--2fa-discord`、所有者へ通知）を通過しない限り保護ビルドは fail-closed で停止します。 |
| **Web サイトの無断クローン**（`wget` / ミラー / クロスオリジン埋め込み） | **サイレントデコイ `4040`** | `--fir-shield` + `firl-web-serve` + `ui.enc` + 厳格な CSP | オリジン固定の `firl-web-serve` が正規外 `Origin` を拒否し、`--fir-shield` / `fir_decoy_guard` が `ui.enc`（AES-256-GCM）を復号せず静かにデコイコード `4040` を返します。厳格な CSP によりスクリプト注入も抑止します。 |
| **カーネル／ハイパーバイザ／ハードウェアデバッガを持つ正規利用者** | **解析コスト増幅のみ（Cost-amplified only）** | `--fir-on-the-fly` + `--shield=max`（`0xCC` / `TracerPid`） + `poly-vm` | **クライアント CPU 上での 100% 数学的な解析不能性は主張しません。** これらは解析コストを引き上げ平文滞在時間を縮めますが、代替不可能な秘密鍵や課金・権威状態は必ずサーバー側 API に置いてください。 |

## `v1.4.0` セキュリティ強化項目

| 領域 | 強化内容 |
|---|---|
| **ローカル GUI 専用 2FA 承認** | ネイティブ Studio（`judeccaFIR gui`）の 2FA 承認はローカル GUI ボタン操作のみに限定し、HTTP `/approve` および `/deny` エンドポイントは無効化して **`403`** を返します。 |
| **Studio HTTP リクエスト保護** | `Host` 許可リストを強制し、クロスオリジンの `Origin` / `Sec-Fetch-Site` ヘッダを遮断（**`403`**）、`Content-Type: application/json` を必須（**`415`**）とします。 |
| **PIN マスキング & 環境変数専用シークレット** | UI の PIN 入力をマスク表示し、`JUDECCA_2FA_PIN` および `JUDECCA_FORGE_SEED` を子プロセスの `argv` ではなく環境変数のみで受け渡します。 |
| **`O_NOFOLLOW` + プライベート `0700` `mkdtemp`** | プライベートな `0700` `mkdtemp` ディレクトリ内で `O_NOFOLLOW` を指定してファイルを開き、シンボリックリンク攻撃を防止します。 |
| **`SOCK_CLOEXEC` / `FD_CLOEXEC` & プロセスグループタイムアウト** | 子ビルドへのソケット・FD 継承を防ぎ、プロセスグループ単位のタイムアウトで応答のない子プロセスを確実に終了します。 |

## `v1.3.1` セキュリティ強化項目

| 領域 | 強化内容 |
|---|---|
| **ローカル 2FA PIN（`JUDECCA_2FA_PIN`）** | ローカル 2FA の PIN を CLI 引数ではなく環境変数 `JUDECCA_2FA_PIN` から読み取るようにし、プロセス一覧（`ps`）やシェル履歴への露出を防止。 |
| **アトミック `--enc-strings`** | `--enc-strings` の実行時文字列復号にスレッドセーフなアトミック同期を導入し、マルチスレッドバイナリでのデータ競合を解消。 |
| **エントリポイント `0xCC` 検知** | `--shield=max` / `--shield=stealth` のソフトウェアブレークポイント（`0xCC` / INT3）検査をプログラムのエントリポイントまで拡張。 |
| **`O_NOFOLLOW` & `/tmp` クリーンアップ** | 一時ファイルおよび機密パスのオープンに `O_NOFOLLOW` を適用してシンボリックリンク攻撃を防ぎ、`/tmp` 生成物の確実なクリーンアップを実施。 |

## `v1.2.7–v1.2.8` セキュリティ強化項目

| 領域 | 強化内容 |
|---|---|
| **HTTPS / TLS クライアント** | `libssl` 動的ロード時に `SSL_VERIFY_PEER` および `SSL_set1_host` による厳格な証明書・ホスト名検証を強制。 |
| **`styx` パッケージマネージャ** | Zip Slip 対策（展開前の `tar -tvzf` エントリ事前検証による `E5001`）、ロックファイルダイジェスト検証（`E5002`）、およびオプションインジェクションを防ぐ安全な `git clone --` を実装。 |
| **WASM `--fir-shield` & `--web-out`** | 非エクスポートの Private Global 0、`main` / `fir_entry` エクスポートの省略、`--web-out --fir-shield` でのブランド中立な `<title>Service</title>` およびサイレント fail-closed `loader.js`、レスポンシブなキャンバス既定値、さらに暗号化 `ui.enc`（AES-256-GCM）＋ユーザー設定可能なクリップボード権限パターンに対応。 |
| **動的 FFI（`ffi_*`）** | 動的ロードしたライブラリに不透明な 1 始まりのハンドルテーブルを採用し、UAF・二重 `dlclose`・意図しない `RTLD_DEFAULT` 参照を防止。 |
| **組み込み LSP 3.17（`judeccaFIR lsp`）** | 受信 JSON-RPC フレームに対し、JSON 再帰深度上限（`64`）およびメッセージサイズ上限（`32 MiB`）を強制。 |
| **HTTP / `FIRL:` リースサーバー** | リクエストスマグリング（`Transfer-Encoding` および重複 `Content-Length`）を拒否し、5 秒の Slowloris デッドライン、OS CSPRNG による IP 紐付けナンス、定数時間比較 `fir_ct_eq`、IP 単位のレート制限（HTTP `429`）を適用。 |
| **ネイティブランタイム & 一時ファイル保護** | `--fir-on-the-fly` バッファへの揮発ゼロ消去（`fir_secure_zero`）、`pthread` 共有状態の C11 `_Atomic` 同期、および `mkdtemp`（`0700`）によるプライベート `/tmp` ディレクトリ作成を実施。 |
