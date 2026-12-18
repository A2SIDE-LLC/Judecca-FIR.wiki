**日本語** · [English](FIR2-Shield-and-Server-Lease) · [한국어](FIR2-Shield-and-Server-Lease-ko)

# FIR2 Shield & サーバーリース (`FIRL:` — `v1.4.6`)

`--fir` は JUDECCA プログラムを **Linux x86-64（ELF64）** 向けの保護されたスタンドアロンネイティブ実行ファイル（および WebAssembly 向けの `--target wasm32 --fir-shield`）へコンパイルします。非 Linux のネイティブターゲット（**Windows x86-64（PE32+ `.exe`）**、**AArch64 Linux（静的 ELF64）**、**Apple Silicon macOS（ARM64 Mach-O 64-bit）**）については、現時点では**実験的／スタブ**レベルの有効なコンテナ形式出力にとどまり、`v1.4.4` 以降は **`--allow-experimental-stub` を明示しない限り既定で拒否**されます。完全な実行検証は Linux x86-64 と WASM32 を対象としています。コンパイラコアは **Rust 0%・LLVM 不使用** ですが、ネイティブ Linux の `--fir` ビルドではコードを一時 C ファイル（`0600`）へローワリングし、システムの `cc`（GCC や Clang など）で `-fno-ident -Wl,--build-id=none` を付けてコンパイルします（`v1.4.3` 以降）。

## FIR2 保護アーキテクチャ

```mermaid
flowchart TD
    SRC["ソース (.jds / .j9) + forge-bind"] --> GATE["2FA ゲート (--2fa-local TOTP+PIN / --2fa-discord / Studio 03 2FA)"]
    GATE --> BUILD["FIR2 コンテナ + --shield=max (46 ハンドラ Poly-VM + MBA)"]
    BUILD --> BIN["保護バイナリ (--shield=max|stealth + --enc-strings)"]
    BIN --> RUN{"実行時検証"}
    RUN -- "オンラインリース有効 (--fir-lease)" --> EXEC["ホールブロブ復号 -> 実行 -> 消去"]
    RUN -- "改ざん / デバッガ検知 (0xCC / TracerPid)" --> DECOY["サイレントデコイ経路"]
    RUN -- "リース無し / 期限切れ" --> FAIL["フェイルクローズ (exit 5)"]
```

1. **暗号化ホールブロブ `FIR2` コンテナと消去**: `--fir` はペイロード全体を暗号化された **ホールブロブ `FIR2` コンテナ** に包みます（実行時に復号し、実行後に消去します。関数単位の個別復号には**まだ**対応していません）。
2. **4 シェア鍵分割**: コンテナ鍵は連続したリテラルとして保存せず、4 つの代数的シェアに分割して実行時に再構築します。
3. **46 ハンドラ・ポリモーフィック・スタック VM（`--with-stdlib --shield=max`）**: `--with-stdlib --shield=max` の C パス**専用**（単独の `--fir` では**動作しません**）。対象関数をビルドごとにランダム化された **46 ハンドラのポリモーフィック・スタック VM**（`fir_poly_vm_build_map` によるオペコード順列化＋XOR ストリームマスク済みバイトコード）へローワリングし、**MBA（Mixed Boolean-Arithmetic）** と `volatile` 分割定数エンコーディングにより生の定数が `.text` / `.rodata` に平文イミディエイトとして現れないようにします。密な算術ループでは **約 21× の実行時間オーバーヘッド** を伴います（`v1.4.3` の独立テストによる実測）。
4. **デコイ関数プール**: 引数や検査結果に依存するデコイ関数が本物のコードと織り交ぜて配置されます。

## クロスプラットフォーム実行ファイルのビルド（`judeccaFIR 1.4.6`）

| ターゲット | エイリアス | 出力形式 | ステータス |
|---|---|---|---|
| `linux-x86_64`（既定） | — | Linux x86-64 ELF64 | 実行検証済み |
| `windows-x86_64` | — | Windows x86-64 PE32+ (`.exe`) | 実験的／スタブ（`--allow-experimental-stub` が必要） |
| `aarch64-linux` | `linux-arm64` | AArch64 静的 Linux ELF64 | 実験的／スタブ（`--allow-experimental-stub` が必要） |
| `aarch64-macos` | `macos-arm64` | Apple Silicon ARM64 Mach-O 64-bit | 実験的／スタブ（`--allow-experimental-stub` が必要） |

### Linux x86-64 ELF64
```bash
./judeccaFIR build app.jds --fir -o app_linux
./app_linux
```

### Windows PE32+ `.exe`（実験的／スタブのコンテナ出力）
```bash
./judeccaFIR build app.jds --fir --target windows-x86_64 --allow-experimental-stub -o app.exe
file app.exe
# app.exe: PE32+ executable for MS Windows 6.00 (console), x86-64, 2 sections
```

### AArch64 Linux 静的 ELF64（`--target aarch64-linux` / `linux-arm64`）
```bash
./judeccaFIR build app.jds --fir --target aarch64-linux --allow-experimental-stub -o app_arm64_linux
# エイリアス: --target linux-arm64
file app_arm64_linux
# app_arm64_linux: ELF 64-bit LSB executable, ARM aarch64, version 1 (SYSV), statically linked
```

### Apple Silicon macOS ARM64 Mach-O 64-bit（`--target aarch64-macos` / `macos-arm64`）
```bash
./judeccaFIR build app.jds --fir --target aarch64-macos --allow-experimental-stub -o app_arm64_macos
# エイリアス: --target macos-arm64
file app_arm64_macos
# app_arm64_macos: Mach-O 64-bit arm64 executable
```

## ライブサーバーリース結合（`firl-serve` + `--fir-lease`）

カジュアルなオフライン再利用を抑止するため、実行をライブの `FIRL:` TCP リースサーバー（`v1.4.4` 以降はアイドルタイムアウト付きノンブロッキング並行 `poll()` ループでアイドル接続 DoS を緩和；`v1.4.5` で `--allow-legacy-lease` を削除し未認証の旧リースを不可としたため、指定時は終了コード `2` を返します）にバインドできます。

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
- **配備と適用範囲の注意**: 現行プロトコルは **ループバック／TLS プロキシ構成** を想定しており、カジュアルなオフライン再利用を抑止します（オフラインや期限切れ時は終了コード `5` でフェイルクローズ）。有効なリースを取得した正規実行中のメモリダンプなどを単独で防ぐものではなく、より強いオンライン専用保証（ユーザー紐づけ認証＋非静的鍵シェア）は今後の再設計で予定しています。

## オンザフライ消去 & 強化リース機能

### ネイティブ揮発ワイプ（`--fir-on-the-fly`）＆ WASM Shield（`--fir-shield`）
- **`--fir-on-the-fly`**（ネイティブ `FIR2`）：実行直後に復号済みホールブロブのバッファを `fir_secure_zero` で揮発ゼロ消去します（注：現行の `FIR2` はホールブロブ・コンテナであり、関数単位の個別復号ではありません）。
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
`--fir-shield` 付き WebAssembly アプリ向けに、サーバーシークレット付き **HMAC-SHA256** による `/lease` 証明検証（`FIRL_PROOF_SECRET` / `--proof-secret` / 一時 CSPRNG。`v1.4.4` 以降は未認証証明を拒否）・OS CSPRNG IP 紐付けナンス・HTTP/FIRL スマグリング拒否・定数時間 `fir_ct_eq`・IP 単位レート制限（HTTP `429`。ループバック上でプロキシ信頼を明示しない限り偽装された `X-Forwarded-For` / `CF-Connecting-IP` を無視）・Slowloris 5 秒デッドラインを備えたオリジン限定 `FIRL:` リースを配信します。
```bash
./judeccaFIR firl-web-serve \
  --bind 127.0.0.1:9444 \
  --key-hex "$KEY" \
  --origin https://app.example.com \
  --ttl 60 \
  --rate-limit 30
```

> **`v1.4.5` `--web-out` `loader.js` の変更**: 旧 `proofMix` は削除されました。`loader.js` は `/api/lease-proof`（`window.__JUDECCA_LEASE_PROOF_URL__` で上書き可能、`credentials: 'include'`）から署名済み証明（またはプロキシ経由リース）を取得します。`FIRL_PROOF_SECRET` は必ず認証済みバックエンドにのみ保持し、ブラウザ JS には**決して**埋め込まないでください。
>
> **`v1.4.6` `lease_proxy_example.py` の変更**: `--fir-lease` 設定時（`--fir-shield` ビルドを含む）に生成されます。既定で `127.0.0.1:19460` を使用し、`FIRL_PROOF_SECRET` と `SESSION_TOKEN` の両方がないと起動を拒否、Bearer／Cookie 認証を定数時間で検証します（不一致時は `401`）。公開ウェブルートからは**絶対に**配信しないでください。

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
- **ローカルオフライン 2FA（`forge-2fa-init` + `--2fa-local`）**：**RFC 6238 TOTP** と **10,000 ラウンド PIN HMAC-SHA256** ベースの OTP 鍵ファイルを組み合わせたオフライン 2FA 保護です（`v1.4.4` 以降は PIN 最小長 **8 文字**を強制；`v1.4.5` 以降は反復・連番 PIN を拒否し、12 文字以上または 2 文字種以上を必須化。8 文字未満の既存 OTP 鍵ファイル開封時は警告を出力；`v1.4.6` 以降は `password*`、`qwerty*`、`abcd1234`、`123456*` などの推測しやすい定番パターンも拒否）。
  ```bash
  # オフライン TOTP + 10,000 ラウンド PIN HMAC-SHA256 ベースの OTP 鍵ファイルを初期化
  ./judeccaFIR forge-2fa-init

  # ローカルオフライン 2FA 検証を必須化（PIN は JUDECCA_2FA_PIN 環境変数で渡します）
  ./judeccaFIR build app.jds --fir --2fa-local -o app_2fa
  ```
- **ネイティブ Studio のライブ 2FA ＆ オフライン QR（`judeccaFIR gui`、`v1.3.3`〜`v1.4.0`）**：
  - **`03 2FA` タブ**：`--2fa-discord 127.0.0.1:19455` 互換のリアルタイム承認リスナー（ワンクリック **承認 / 拒否** ＋ Forge 共有シード・ローテーター）を備えています。`v1.4.5` 以降、ネイティブ `judeccaFIR gui` と `fir_gui_server` の承認ブリッジは**既定でクローズ**されており、`POST /request` に `X-Request-Token`（`JUDECCA_2FA_REQ_TOKEN` または起動時生成の 32 桁 16 進ランダムトークン）、`GET /poll` にリクエスト単位の 128 ビット `poll_secret` が必須です（`--allow-open-requests` で無効化可能）。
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
- **`--shield=max` / `--shield=stealth`**：`--with-stdlib` の C パス**専用**（単独 `--fir` では**動作しません**）。対象関数をビルドごとにランダム化された **46 ハンドラのポリモーフィック・スタック VM**（`fir_poly_vm_build_map` によるオペコード順列化＋XOR ストリームマスク済みバイトコード）へローワリングし、**MBA（Mixed Boolean-Arithmetic）** と `volatile` 分割定数エンコーディングを適用します。さらに `--enc-strings` と実行時の **`0xCC`（INT3）ソフトウェアブレークポイント検知**／Linux **`TracerPid` 検知** を組み合わせ、デバッガや改ざんを検知した場合は静かにデコイ経路へ分岐します。密な算術ループで **約 21× の実行時間オーバーヘッド** を伴います（`v1.4.3` の独立テストによる実測）。
```bash
./judeccaFIR build app.jds --with-stdlib --shield=max -o app_max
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
| **オフライン静的解析**（IDA / Ghidra / `strings` / 自動スキャナ） | **静的コスト増大 / リース必須化** | `--fir` / `--with-stdlib --shield=max` + `FIRL:` リース | 暗号化ホールブロブ `FIR2` コンテナ、4 シェア鍵分割、46 ハンドラ・ポリモーフィック・スタック VM（`fir_poly_vm_build_map`、`--with-stdlib --shield=max` のみ）、MBA + `volatile` 分割定数、XOR 文字列暗号化（`--enc-strings`）により、生の定数を `.text` / `.rodata` に平文イミディエイトとして出さず簡易的な静的・自動解析コストを引き上げます。なお、**オフラインの `--fir` および `--shield=max` バイナリは実行なしに静的にアンパック／デバーチャライズすることも可能**です（復号鍵・マスクがバイナリ内部に含まれ、順列アルゴリズムがオープンソースであるため）。 |
| **256-bit `--seed` 無しのソースコード流出** | **サイレントデコイ（Silent decoy）** | `forge-bind` + Personal Forge `.j9` | 公開リリースバイナリは全ユーザーで同一であり、固有性は 256-bit `--seed`（またはローカル再ビルド）から得られます。一致するシードが無い場合、封印済み `.j9`（`v1.4.3` では HMAC-SHA256 ナンス）は `build`/`run` 時に静かにデコイへコンパイル・展開されます。 |
| **ソースコード＋コンパイラ本体の同時流出** | **2FA 無しで遮断（Blocked without 2FA）** | `--2fa-local`（TOTP + PIN） / `--2fa-discord`（1 回限りの承認＋通知） | オフラインの RFC 6238 TOTP + 10,000 ラウンド PIN HMAC-SHA256（`--2fa-local`）、または Discord 上の帯域外 1 回限り承認（`--2fa-discord`、所有者へ通知）を通過しない限り保護ビルドは fail-closed で停止します。 |
| **Web サイトの無断クローン**（`wget` / ミラー / クロスオリジン埋め込み） | **サイレントデコイ `4040`** | `--fir-shield` + `firl-web-serve` + `ui.enc` + 厳格な CSP | オリジン固定の `firl-web-serve` が正規外 `Origin` を拒否し、`--fir-shield` / `fir_decoy_guard` が `ui.enc`（AES-256-GCM）を復号せず静かにデコイコード `4040` を返します。厳格な CSP によりスクリプト注入も抑止します。 |
| **動的解析・メモリダンプ・デバッガを用いる熟練した攻撃者** | **解析コスト増幅のみ（Cost-amplified only）** | `--fir-on-the-fly` + `--with-stdlib --shield=max`（`0xCC` / `TracerPid`） + `poly-vm` | **自己完結型のオフラインバイナリはすべてユーザー空間で実行されます。** 動的解析やメモリダンプを行う熟練した攻撃者は実行時の挙動を観測でき、**オフラインの `--fir` および `--shield=max` バイナリは実行なしに静的にアンパック／デバーチャライズすることも可能**です（鍵・マスクがバイナリ内部に含まれ、順列アルゴリズムがオープンソースであるため）。`--shield=max` は数学的に破られない DRM ではなく簡易的な静的・自動解析コストを引き上げる仕組み（密な算術ループで **約 21× の実行時間オーバーヘッド**、`v1.4.3` 独立テスト実測）のため、代替不可能な秘密鍵や課金・権威状態は必ずサーバー側 API に置いてください。 |

## `v1.4.6` セキュリティ強化項目

| 領域 | 強化内容 |
|---|---|
| **`styx` `.versions` ストリーミング** | `pkg_versions_contains` が 4 MiB 上限なしの行単位ストリーミングへ変更され、読み取りエラー時はフェイルクローズ（`HTTP 500`）して巨大履歴による上書き回避を防止します。 |
| **`lease_proxy_example.py` 認証・配置** | `--fir-lease` 設定時（`--fir-shield` ビルドを含む）に生成され、既定で `127.0.0.1:19460` を使用します。`FIRL_PROOF_SECRET` と `SESSION_TOKEN` の両方なしでは起動を拒否し、Bearer／Cookie 認証を定数時間で検証します（不一致時は `401`）。公開ウェブルートからは配信しないでください。 |
| **2FA PIN 拒否リスト** | `forge-2fa-init` で `password*`、`qwerty*`、`abcd1234`、`123456*` などの推測しやすい定番パターンを追加で拒否します。 |

## `v1.4.5` セキュリティ強化項目

| 領域 | 強化内容 |
|---|---|
| **`--web-out` `loader.js` & HMAC-SHA256** | 旧 `proofMix` を削除し、`loader.js` が `/api/lease-proof`（`window.__JUDECCA_LEASE_PROOF_URL__` で上書き可能、`credentials: 'include'`）から署名済み証明（またはプロキシ経由リース）を取得するよう更新しました。`FIRL_PROOF_SECRET` は必ず認証済みバックエンドにのみ保持し、ブラウザ JS には埋め込まないでください。 |
| **`firl-serve` 旧リース廃止** | `--allow-legacy-lease` を削除しました。未認証の旧リースは許可されず、フラグ指定時は終了コード `2` を返します。 |
| **`styx` レジストリ強化** | 追記専用 `<name>.versions` 追跡を追加してバージョンのピンポン上書き（`0.1.0 → 0.1.1 → 0.1.0` は `HTTP 409 Conflict`）を防止し、最大同時ワーカー数を 64・IP あたり上限 4（`HTTP 429`）へ引き上げました。 |
| **2FA PIN 複雑性** | `forge-2fa-init` で反復・連番 PIN を拒否し、12 文字以上または 2 文字種以上（最小 8 文字）を必須化しました。8 文字未満の既存 OTP 鍵ファイル開封時は警告を出力します。 |
| **2FA 承認ブリッジの既定クローズ** | ネイティブ `judeccaFIR gui` と `fir_gui_server` の双方で、既定で `POST /request` に `X-Request-Token`（`JUDECCA_2FA_REQ_TOKEN` または起動時生成の 32 桁 16 進ランダムトークン）、`GET /poll` にリクエスト単位の 128 ビット `poll_secret` を必須化しました（`--allow-open-requests` で無効化可能）。 |

## `v1.4.4` セキュリティ強化項目

| 領域 | 強化内容 |
|---|---|
| **`firl-web-serve` `/lease` 証明** | サーバーシークレット付き **HMAC-SHA256**（`FIRL_PROOF_SECRET` / `--proof-secret` / 一時 CSPRNG）を必須化し、未認証の証明を拒否します。 |
| **`firl-serve` 並行処理** | アイドルタイムアウト付きのノンブロッキング並行 `poll()` ループを採用し、アイドル接続 DoS を緩和しました。 |
| **実験的クロスターゲット** | 非 Linux ネイティブ `--fir` クロスターゲット（`windows-x86_64`、`aarch64-linux`、`aarch64-macos`）は、`--allow-experimental-stub` を明示しない限り既定で拒否されます。 |
| **2FA PIN 長** | 2FA OTP 鍵ファイル初期化（`forge-2fa-init`）で PIN 最小長 **8 文字**を強制します。 |
| **`styx` レジストリ強化** | 同一バージョンのパッケージ上書きをブロック（`HTTP 409 Conflict`）し、slowloris アイドル停滞への耐性を強化しました。 |
| **レート制限のヘッダー信頼** | ループバック上でプロキシ信頼を明示的に有効化しない限り、偽装された `X-Forwarded-For` / `CF-Connecting-IP` ヘッダーを無視します。 |

## `v1.4.3` セキュリティ強化項目

| 領域 | 強化内容 |
|---|---|
| **`forge-seal` ナンス** | `.j9` 封印時のナンス生成を FNV-1a から鍵付き **HMAC-SHA256** へ置き換えました。 |
| **`.j9` 自動開封** | `build` と `run` が `.j9` 入力を自動で開封し、シード欠如または不一致時は静かにデコイをコンパイルします。 |
| **`--fir` メタデータ衛生** | ネイティブ `--fir` の `cc` 呼び出しで `-fno-ident -Wl,--build-id=none` を付与し、一時 C ファイルは `0600` で作成します。 |
| **リリースチェックサム** | `SHA256SUMS.txt` に相対ファイル名を採用し、`sha256sum -c` がそのまま通るようにしました。 |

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
