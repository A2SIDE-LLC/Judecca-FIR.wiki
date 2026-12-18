**日本語** · [English](Home-en) · [한국어](Home-ko)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-light.svg" />
    <img alt="Judecca FIR" src="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" width="320" />
  </picture>
</p>

# Judecca FIR Wiki へようこそ (`v1.4.10`)

**Judecca FIR** は MIT ライセンスの **Rust 0% セルフホスティング・システムプログラミング言語**です（再現検証のため全ユーザーで同一のスタンドアロン・リリースバイナリ、20 個の `.jud` モジュール／`865` 関数、`B1 == B2` SHA-256 `5467e6275b51acf8326ee69d9e8dcc2b540b9b73dd3e18a2ad6ecc886af4892a`、`libc.so.6` のみ依存、**コンパイラコアは LLVM 不使用**）。*（ネイティブ Linux の `--fir` および `--with-stdlib` ビルドは一時 C（`0600`）へローワリングし、システムの `cc` でコンパイルします。）*

相互変換可能な 5 種類の表層構文、256-bit `--seed` による固有化（**Personal Forge**）、3 段階の正直なセキュリティ・アーキテクチャ（**Tier 1 オフライン強化 Poly-VM v3 + MBA v2・Tier 2 鍵埋め込みゼロの `FIR3` / エフェメラル・サーバーストリーミング V4（`FBN4`/`FWM4`、`K_bin` はサーバー外へ出ない）・Tier 3 ネイティブ＆WASM `--fir-enclave` RPC + オフライン／Discord 2FA**）、実行検証済みの **Linux x86-64**・**WebAssembly 1.0** ターゲット（および Windows x86-64 / Linux ARM64 / macOS ARM64 向けの実験的・スタブのコンテナ出力、`--allow-experimental-stub` が必要）、内蔵の **ネイティブ・コンパイラ Studio（`judeccaFIR gui`）** と **対話型ターミナルウィザード（`judeccaFIR`）**、さらに **パッケージマネージャ（`styx`）** とネイティブ標準ライブラリ（動的 FFI・OpenGL 3D・動的 Vulkan 1.x・並行処理・JSON・HTTPS・60 FPS GUI）を単一バイナリに統合しています。

> [!NOTE]
> **名前の由来**
> - **JUDECCA（`IX`, `.j9`）**: ダンテ『神曲』地獄篇の第 9 圏（最深部）に由来します。*Malbolge* の着想元である *Malebolge* の直下に位置します。
> - **FIR**: 正式には **Forge-Isolated Release**。非公式には **F\*ck Illegal Reversers**。

> [!TIP]
> **`v1.4.10` の新機能（Poly-VM v3・エフェメラル・サーバーストリーミング V4・WASM `--fir-enclave`・`--key-out`・プロキシ総時間制限＆2FA PIN 全面強化）**: (1) **Poly-VM v3** がオンザフライ `.rodata` バイト復号で書き込み可能な平文 `_db` スタックバッファを廃止し、オフセット結合非線形即値＋`_ret_ok` センチネル（自動トレース／オラクル探索・線形差分リーク遮断）と非ゼロ `g_fir_ok_seal`＋インライン関数別 `TracerPid` 検査（1 回書き込みゼロ化防止）を追加；(2) **エフェメラル・サーバーストリーミング V4（`K_bin` はサーバー外へ出ない）**：ネイティブ `--fir-lease` はサーバー側ホストの署名付き `.firbin`（`FBN4`）から実行ごとに X25519 再暗号化ペイロードを配信（`op=0x03`、`F4`；静的 `op=0x01` は `--allow-static-key-lease` 未指定時は無効）、WASM `--target wasm32 --fir-shield` はサーバー側ホストの署名付き `.firwasm`（`FWM4`、公開ウェブルートに静的 `payload.enc` なし）から `POST /lease` ごとに新しい使い捨て `session_key`＋再暗号化ペイロードを返却（`Cache-Control: no-store`）；(3) **WASM `--target wasm32 --fir-enclave`** がデコイ `app.wasm`＋RPC `loader.js` を生成し機密関数を `firl-web-serve` `POST /rpc` で実行（**ブラウザ内機密ロジック 0 B**）；(4) **`--key-out <path>`（`0600`）**で `FIR_EXEC_KEY`/`FIRL_ENCLAVE_KEY_HEX` を `stderr`/CI ログに出さずファイル出力し、`lease_proxy_example.py` に厳格な `3.0 s` 総時間デッドライン・`MAX_PER_IP = 4`・`:lease`/`:rpc` スコープ分離を追加；(5) **2FA PIN 強化**で不可視 Unicode `Cf` 拒否、内部空白／絵文字／区切り除去再検査、カレンダー日付・Dvorak／交互行配列・ブランド語・連続ハングル検出（非連続韓国語パスフレーズは許可）、解除時のフル強度ポリシー適用（`JUDECCA_2FA_ALLOW_LEGACY_PIN=1` でバイパス可）を実現。*正直な注意点：*エフェメラル配信でもローカルのユーザー／ブラウザ RAM 上で実行されるコードは正規ユーザーが `mmap`/`WebAssembly.instantiate` をフックして取得し得るため、クライアント RAM に一切載せてはならない機密ロジックには `--fir-enclave` を使用してください。
>
> **`v1.4.9` での強化（バイナリ別導出 `FIR_EXEC_KEY`・署名付き `.firsrv` v3・全 `while` 上限修正・Web 証明ドメイン分離＆2FA 強度評価）**: (1) `--fir --external-key` がマスター鍵そのものではなくバイナリ固有の導出鍵 `FIR_EXEC_KEY` = `K_ext = HMAC-SHA256(key, "JUDECCA-EXT-KEY-V3\0" || bin_id)` を出力・要求；(2) レガシー `.firsrv` v1 を廃止し、`HMAC-SHA256` 認証付き `.firsrv` v3（`--enclave-sign-key-hex` / `FIRL_ENCLAVE_KEY_HEX`）を導入（未署名 v2 は `--allow-unsigned-enclave` 未指定時は拒否）、`--allow-fn <id>` は `FIR_ENCLAVE_FLAG_PUBLIC` 公開エクスポートとの積集合へ絞り込むサーバー側許可リスト（非公開関数へは広げない）であることを明確化；(3) `max <N>` なしの全 `.jds` `while` ループ（`word u8` および `word u64`）を `1,000,000,000` 上限＋早期 `:break;` へ修正；(4) `firl-web-serve` で `POST /rpc`（`"JUDECCA-WEB-RPC-V3\0"`）と `/lease`（`"JUDECCA-WEB-LEASE-V3\0"`）の証明ドメインを分離し、`lease_proxy_example.py` を IP 別同時接続上限付きの `ThreadingHTTPServer` へ更新；(5) Unicode 正規化・前後空白／制御文字拒否・キーボード配列および `Word+Year`/`Word+digits` 検出・実効エントロピー下限（`≥ 40` bit）を備えた 2FA PIN 強度評価と、8 文字未満旧 OTP 鍵ファイルの既定拒否（`JUDECCA_2FA_ALLOW_LEGACY_PIN=1` でのみ移行許可）。*（`v1.4.8`：`bin_id` トークン ACL、`.firsrv` v2 `FIR_ENCLAVE_FLAG_PUBLIC`、`word u64` `while` 修正、プロキシ `Origin`/`bin_id` 検証；`v1.4.7`：Tier 1 Poly-VM + MBA v2（`5.7×`）、Tier 2 鍵ゼロ `FIR3` / X25519 リース V3 / 233 B デコイ WASM `JWE3`、Tier 3 `--fir-enclave` RPC。）* 詳細は [3 層セキュリティ・ストリーミング V4・エンクレーブ](FIR2-Shield-and-Server-Lease-ja) をご覧ください。

## コンパイル＆保護パイプライン

```mermaid
flowchart LR
    S["ソース (.jds / .jjs / .jai / .jud / .j9)"] --> F["Personal Forge & forge-bind"]
    F --> T["2FA ゲート (オフライン TOTP / Discord)"]
    T --> SH["3 層セキュリティ (Poly-VM v3 · Stream V4 · Enclave)"]
    SH --> OUT["検証済み: Linux x64 · WASM32<br/>実験的スタブ: PE64 · ARM64 Linux/macOS"]
```

## `v1.4.10` クイック一覧

| 機能 | 起動コマンド | 特徴 |
|---|---|---|
| **ネイティブ Studio GUI** | `./judeccaFIR gui` | ブラウザ不要・`libc.so.6` のみ（`dlopen` X11 + Cairo/PangoCairo）、コードエディタ・ターゲット選択・ライブ 2FA・オフライン OTP/QR・タイリング WM 対応 |
| **対話型ウィザード** | `./judeccaFIR` | TTY で引数なし起動（非 TTY は `Usage:` を出力）、KO/EN/JA 自動切替（`L`）、ファイルピッカー、プリセット、2FA 設定 |
| **CLI ヘルプ** | `./judeccaFIR --help` | 全サブコマンドとフラグの一覧を表示（`-h` / `help` 対応） |
| **ターゲット** | `--target <name>` | 検証済み: `linux-x86_64`, `wasm32` · 実験的／スタブ（`--allow-experimental-stub` が必要）: `windows-x86_64`, `aarch64-linux`, `aarch64-macos` |

## はじめに（初心者向けパス — Rust 不要）

1. **[はじめに (Getting Started)](Getting-Started-ja)** — `v1.4.10` の `judeccaFIR` バイナリをダウンロードし、60 秒で最初のプログラムを実行します。
2. **[ネイティブ Studio & 対話型ウィザード](Native-Studio-and-Wizard-ja)** — `judeccaFIR gui`（4 タブ・エディタショートカット・オフライン QR/TOTP・タイリング WM 対応）と `judeccaFIR` 対話型ウィザードの使い方。
3. **[チュートリアル：ゼロからゲーム開発まで](Tutorials-Zero-to-Game-ja)** — 5 行の計算機から 25 行の動く GUI アプリまで、コピペで試せる 4 つのチュートリアル。
4. **[JDS 言語リファレンス](JDS-Language-Reference-ja)** — `.jds` の構文、型、ループ、構造体、予約語の完全チートシート。
5. **[トラブルシューティング & FAQ](Troubleshooting-and-FAQ-ja)** — よくあるコンパイラエラー（`E1001`、`E2001`、`exit 5`）や GUI／ウィザードの Q&A。

## 詳細ガイド

6. **[5 層構文ガイド](5-Tier-Syntax-ja)** — `.jds`・`.jai`・`.jud`・`.j9`・Ghost ステルス構文と可逆トランスパイル。
7. **[Personal Forge (FIRF1)](Personal-Forge-ja)** — シードごとの 256-bit 固有化、二重層 `.j9` 封印（HMAC-SHA256 ナンス、`build`/`run` での自動開封とサイレントデコイ）、および `--forge-state`。
8. **[3 層セキュリティ・ストリーミング V4・エンクレーブ](FIR2-Shield-and-Server-Lease-ja)** — Tier 1 強化 Poly-VM v3 + MBA v2（`--fir`）、Tier 2 鍵ゼロ `FIR3` / エフェメラル・サーバーストリーミング V4（`FBN4`/`FWM4`、`K_bin` サーバー限定）、Tier 3 ネイティブ＆WASM `--fir-enclave`（`0600` `.firsrv` サンドボックス）、`forge-bind`、2FA、および正直な脅威モデル。
9. **[標準ライブラリ：f64・FS・ソケット・GUI](Stdlib-f64-and-GUI-ja)** — 純粋な `.jds` による 60 FPS GUI（`examples/galaga.jds`、手書き C 不要）、`f64` 数値計算、ファイル操作、TCP ネットワーク。
10. **[並行処理・JSON・HTTP/HTTPS (TLS)](Concurrency-JSON-and-HTTP-ja)** — マルチスレッド、アトミック、ミューテックス、有界 MPMC チャネル、`.jds` 文字列リテラル & JSON、`dlopen(libssl)` による HTTPS (TLS)。
11. **[動的 FFI・OpenGL GPU 3D・ネイティブ Vulkan 1.x](FFI-OpenGL-and-Vulkan-ja)** — ゼロ静的リンク設計、Rust 風動的 FFI（`ffi_*`）、C ヘッダ自動バインディング生成（`bindgen`）、OpenGL 3D（`gl3d_*`）、動的 Vulkan 1.x（`vk_*` & `vk3d_*`）。
12. **[WebAssembly 1.0 (`--target wasm32`) & `.jjs` Web フロントエンド](WebAssembly-and-JJS-ja)** — Zero-LLVM / Zero-Emscripten の `.wasm` 直接出力（約 455 B〜955 B）、JS 風 `.jjs` 構文、`--web-out <dir>` バンドラ、および 233 B デコイ専用 `app.wasm`＋サーバー側 `FWM4` `.firwasm` ストリーミング V4（`--fir-shield`）＆ `--target wasm32 --fir-enclave` `POST /rpc`（ブラウザ内機密ロジック `0 B`）。
13. **[パッケージマネージャ (`styx`)](Package-Manager-ja)** — `judeccaFIR styx`（互換エイリアス `pkg`）、`judecca.toml` / `judecca.lock`、ローカル＆Git 依存管理、`E5001` / `E5002` 改ざん検知。
14. **[ツール・IDE・セルフホスティング](Tools-and-IDE-ja)** — ネイティブ Studio、対話型ウィザード、組み込み LSP 3.17 サーバー（`judeccaFIR lsp`）、`bindgen`、`firl-keygen`、VS Code 拡張、および Rust 0% の `v1.4.10` 自己再ビルド（`B1 == B2` 不動点）。
