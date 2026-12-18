**日本語** · [English](Home-en) · [한국어](Home-ko)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-light.svg" />
    <img alt="Judecca FIR" src="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" width="320" />
  </picture>
</p>

# Judecca FIR Wiki へようこそ (`v1.4.11`)

**Judecca FIR** は MIT ライセンスの **Rust 0% セルフホスティング・システムプログラミング言語**です（再現検証のため全ユーザーで同一のスタンドアロン・リリースバイナリ、20 個の `.jud` モジュール／`865` 関数、`B1 == B2` SHA-256 `1f3be7cce5494a7e5374cf9638f9c287208018a7fec5891a3c3470c968aeab63`、`libc.so.6` のみ依存、**コンパイラコアは LLVM 不使用**）。*（ネイティブ Linux の `--fir` および `--with-stdlib` ビルドは一時 C（`0600`）へローワリングし、システムの `cc` でコンパイルします。）*

相互変換可能な 5 種類の表層構文、256-bit `--seed` による固有化（**Personal Forge**）、3 段階の正直なセキュリティ・アーキテクチャ（**Tier 1 オフライン強化 Poly-VM v4 + MBA v2・Tier 2 鍵埋め込みゼロの `FIR3` / 透かし入りエフェメラル・ストリーミング V5（`FBN5` Poly-VM PIC / `FWM5` X25519 WASM、`firl-trace-watermark`）・Tier 3 ネイティブ＆WASM `--fir-enclave` RPC + オフライン／Discord 2FA**）、実行検証済みの **Linux x86-64**・**WebAssembly 1.0** ターゲット（および Windows x86-64 / Linux ARM64 / macOS ARM64 向けの実験的・スタブのコンテナ出力、`--allow-experimental-stub` が必要）、内蔵の **ネイティブ・コンパイラ Studio（`judeccaFIR gui`）** と **対話型ターミナルウィザード（`judeccaFIR`）**、さらに **パッケージマネージャ（`styx`）** とネイティブ標準ライブラリ（動的 FFI・OpenGL 3D・動的 Vulkan 1.x・並行処理・JSON・HTTPS・60 FPS GUI）を単一バイナリに統合しています。

> [!NOTE]
> **名前の由来**
> - **JUDECCA（`IX`, `.j9`）**: ダンテ『神曲』地獄篇の第 9 圏（最深部）に由来します。*Malbolge* の着想元である *Malebolge* の直下に位置します。
> - **FIR**: 正式には **Forge-Isolated Release**。非公式には **F\*ck Illegal Reversers**。

> [!TIP]
> **`v1.4.11` の新機能（Poly-VM v4・透かし入りストリーミング V5・`firl-trace-watermark`・エンクレーブアカウント単位レート制限・既定安全 `--key-out`＆2FA PIN v3）**: (1) **Tier 1 Poly-VM v4** が直接インライン x86-64 システムコール（`syscall`/`getenv`/`prctl`/`setrlimit` への `LD_PRELOAD` libc フック無効化）、準同型アフィン・スタック符号化 `E(v) = (v * A + B) mod 2^64`（`PUSH_U64`/`EQ`/`ADD`/`SUB` 中に定数を平文で実体化しない）、高速暗号化 `.rodata` ストリーム復号（`15×` から `~4–6×` へ速度復元）を導入；(2) **Tier 2 ネイティブ・ストリーミング V5（`FBN5` `.firbin`）** は平文 x86-64 ではなく独立 PIC **Poly-VM v4** バイナリを配信し、ランナーが直接インライン・システムコール（`mmap`/`mprotect`/`munmap`＋アンチデバッグ）を使用、`firl-serve` が顧客ストリームごとに **ライブ透かし**（`wm_bc_mask` バイトコード再マスク＋分割定数シェア）を刻印；(3) **Web WASM V5（`FWM5` `.firwasm`）** は `loader.js`＋`firl-web-serve` 間で **エフェメラル X25519 鍵交換** を実施し HTTP `/lease` JSON に `session_key` を一切含めず（保存済み HAR／プロキシログからのオフライン復号不可）、WASM 定数を分割・難読化してサーバー RAM 上で `.wasm` に **ユーザー別ライブ 10 バイト SLEB128 分割定数透かし** を刻印；(4) **`firl-trace-watermark`** で漏洩ネイティブ RAM ダンプや `.wasm` から埋め込み透かしを抽出し、漏洩元の顧客トークンまたは `user_id` を特定して即時失効可能；(5) **Tier 3 エンクレーブのアカウント単位レート制限**（IP 制限に加えトークン／`user_id` 別 RPC レート制限＋高速列挙異常アラート）および **既定安全 `--key-out <path>`（`0600`）**（`--external-key` と自動生成 `--fir-enclave` 鍵は `--print-key-unsafe` 未指定時 `--key-out` 必須）；(6) **2FA PIN v3** でキリル／ギリシャ類似文字正規化、拡張日付（英語月名・韓国語／CJK 日付・2 桁年・`2kYY`）、韓国語 2 バル式字母キーボード配列、逆順＋リート文字検出を追加しランダム強力 8 文字 PIN で誤拒否 **`0 / 10,000`** を達成。*正直な注意点：*ローカル RAM 実行コードはカスタムカーネル／`ptrace`／ブラウザ解析ツールを用いる正規ユーザーに依然ダンプされ得ます（透かしは漏洩元帰属を、Poly-VM v4 はダンプ後の解析コスト上昇を提供。クライアント RAM に一切載せてはならない機密ロジックには `--fir-enclave` を使用してください）。
>
> **`v1.4.10` での強化（Poly-VM v3・エフェメラル・サーバーストリーミング V4・WASM `--fir-enclave`・`--key-out`・プロキシ総時間制限＆2FA PIN 全面強化）**: (1) **Poly-VM v3** がオンザフライ `.rodata` バイト復号で平文 `_db` スタックバッファを廃止し、オフセット結合非線形即値＋`_ret_ok` センチネルと非ゼロ `g_fir_ok_seal`＋インライン `TracerPid` 検査を追加；(2) **エフェメラル・サーバーストリーミング V4（`K_bin` サーバー外非送信）**（`FBN4`/`FWM4`）；(3) **WASM `--target wasm32 --fir-enclave`**（ブラウザ内機密ロジック 0 B）；(4) `--key-out <path>`（`0600`）および `lease_proxy_example.py` の `3.0 s` 実時間デッドライン・`MAX_PER_IP = 4`・`:lease`/`:rpc` スコープ分離；(5) 不可視 Unicode `Cf` 拒否・解除時のフル強度ポリシー適用（`JUDECCA_2FA_ALLOW_LEGACY_PIN=1` でバイパス可）。詳細は [3 層セキュリティ・ストリーミング V5・エンクレーブ](FIR2-Shield-and-Server-Lease-ja) をご覧ください。

## コンパイル＆保護パイプライン

```mermaid
flowchart LR
    S["ソース (.jds / .jjs / .jai / .jud / .j9)"] --> F["Personal Forge & forge-bind"]
    F --> T["2FA ゲート (オフライン TOTP / Discord)"]
    T --> SH["3 層セキュリティ (Poly-VM v4 · Stream V5 · Enclave)"]
    SH --> OUT["検証済み: Linux x64 · WASM32<br/>実験的スタブ: PE64 · ARM64 Linux/macOS"]
```

## `v1.4.11` クイック一覧

| 機能 | 起動コマンド | 特徴 |
|---|---|---|
| **ネイティブ Studio GUI** | `./judeccaFIR gui` | ブラウザ不要・`libc.so.6` のみ（`dlopen` X11 + Cairo/PangoCairo）、コードエディタ・ターゲット選択・ライブ 2FA・オフライン OTP/QR・タイリング WM 対応 |
| **対話型ウィザード** | `./judeccaFIR` | TTY で引数なし起動（非 TTY は `Usage:` を出力）、KO/EN/JA 自動切替（`L`）、ファイルピッカー、プリセット、2FA 設定 |
| **CLI ヘルプ** | `./judeccaFIR --help` | 全サブコマンドとフラグの一覧を表示（`-h` / `help` 対応） |
| **ターゲット** | `--target <name>` | 検証済み: `linux-x86_64`, `wasm32` · 実験的／スタブ（`--allow-experimental-stub` が必要）: `windows-x86_64`, `aarch64-linux`, `aarch64-macos` |

## はじめに（初心者向けパス — Rust 不要）

1. **[はじめに (Getting Started)](Getting-Started-ja)** — `v1.4.11` の `judeccaFIR` バイナリをダウンロードし、60 秒で最初のプログラムを実行します。
2. **[ネイティブ Studio & 対話型ウィザード](Native-Studio-and-Wizard-ja)** — `judeccaFIR gui`（4 タブ・エディタショートカット・オフライン QR/TOTP・タイリング WM 対応）と `judeccaFIR` 対話型ウィザードの使い方。
3. **[チュートリアル：ゼロからゲーム開発まで](Tutorials-Zero-to-Game-ja)** — 5 行の計算機から 25 行の動く GUI アプリまで、コピペで試せる 4 つのチュートリアル。
4. **[JDS 言語リファレンス](JDS-Language-Reference-ja)** — `.jds` の構文、型、ループ、構造体、予約語の完全チートシート。
5. **[トラブルシューティング & FAQ](Troubleshooting-and-FAQ-ja)** — よくあるコンパイラエラー（`E1001`、`E2001`、`exit 5`）や GUI／ウィザードの Q&A。

## 詳細ガイド

6. **[5 層構文ガイド](5-Tier-Syntax-ja)** — `.jds`・`.jai`・`.jud`・`.j9`・Ghost ステルス構文と可逆トランスパイル。
7. **[Personal Forge (FIRF1)](Personal-Forge-ja)** — シードごとの 256-bit 固有化、二重層 `.j9` 封印（HMAC-SHA256 ナンス、`build`/`run` での自動開封とサイレントデコイ）、および `--forge-state`。
8. **[3 層セキュリティ・ストリーミング V5・エンクレーブ](FIR2-Shield-and-Server-Lease-ja)** — Tier 1 強化 Poly-VM v4 + MBA v2（`--fir`）、Tier 2 鍵ゼロ `FIR3` / 透かし入りストリーミング V5（`FBN5` Poly-VM PIC / `FWM5` X25519 WASM、`firl-trace-watermark`）、Tier 3 ネイティブ＆WASM `--fir-enclave`（`0600` `.firsrv` サンドボックス、アカウント単位 RPC レート制限）、`forge-bind`、2FA（PIN v3）、および正直な脅威モデル。
9. **[標準ライブラリ：f64・FS・ソケット・GUI](Stdlib-f64-and-GUI-ja)** — 純粋な `.jds` による 60 FPS GUI（`examples/galaga.jds`、手書き C 不要）、`f64` 数値計算、ファイル操作、TCP ネットワーク。
10. **[並行処理・JSON・HTTP/HTTPS (TLS)](Concurrency-JSON-and-HTTP-ja)** — マルチスレッド、アトミック、ミューテックス、有界 MPMC チャネル、`.jds` 文字列リテラル & JSON、`dlopen(libssl)` による HTTPS (TLS)。
11. **[動的 FFI・OpenGL GPU 3D・ネイティブ Vulkan 1.x](FFI-OpenGL-and-Vulkan-ja)** — ゼロ静的リンク設計、Rust 風動的 FFI（`ffi_*`）、C ヘッダ自動バインディング生成（`bindgen`）、OpenGL 3D（`gl3d_*`）、動的 Vulkan 1.x（`vk_*` & `vk3d_*`）。
12. **[WebAssembly 1.0 (`--target wasm32`) & `.jjs` Web フロントエンド](WebAssembly-and-JJS-ja)** — Zero-LLVM / Zero-Emscripten の `.wasm` 直接出力（約 455 B〜955 B）、JS 風 `.jjs` 構文、`--web-out <dir>` バンドラ、および 233 B デコイ専用 `app.wasm`＋サーバー側 `FWM5` X25519 `.firwasm` ストリーミング V5・ライブ透かし（`--fir-shield`）＆ `--target wasm32 --fir-enclave` `POST /rpc`（ブラウザ内機密ロジック `0 B`）。
13. **[パッケージマネージャ (`styx`)](Package-Manager-ja)** — `judeccaFIR styx`（互換エイリアス `pkg`）、`judecca.toml` / `judecca.lock`、ローカル＆Git 依存管理、`E5001` / `E5002` 改ざん検知。
14. **[ツール・IDE・セルフホスティング](Tools-and-IDE-ja)** — ネイティブ Studio、対話型ウィザード、組み込み LSP 3.17 サーバー（`judeccaFIR lsp`）、`bindgen`、`firl-keygen`、`firl-trace-watermark`、VS Code 拡張、および Rust 0% の `v1.4.11` 自己再ビルド（`B1 == B2` 不動点）。
