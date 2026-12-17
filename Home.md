**日本語** · [English](Home-en) · [한국어](Home-ko)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-light.svg" />
    <img alt="Judecca FIR" src="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" width="320" />
  </picture>
</p>

# Judecca FIR Wiki へようこそ (`v1.4.5`)

**Judecca FIR** は MIT ライセンスの **Rust 0% セルフホスティング・システムプログラミング言語**です（再現検証のため全ユーザーで同一のスタンドアロン・リリースバイナリ、20 個の `.jud` モジュール／`865` 関数、`B1 == B2` SHA-256 `4faa7d22e03a9a4b473d15c2388bd5fa874e75ca84ca853d614aafbf0e97b62f`、`libc.so.6` のみ依存、**コンパイラコアは LLVM 不使用**）。*（ネイティブ Linux の `--fir` および `--with-stdlib` ビルドは一時 C（`0600`）へローワリングし、システムの `cc` でコンパイルします。）*

相互変換可能な 5 種類の表層構文、256-bit `--seed` による固有化（**Personal Forge**）、軽量な実行ファイル保護（**FIR2 ホールブロブ・コンテナ + `--with-stdlib --shield=max` 46 ハンドラ・ポリモーフィック・スタック VM + `FIRL:` サーバーリース + オフライン／Discord 2FA**）、実行検証済みの **Linux x86-64**・**WebAssembly 1.0** ターゲット（および Windows x86-64 / Linux ARM64 / macOS ARM64 向けの実験的・スタブのコンテナ出力、`--allow-experimental-stub` が必要）、内蔵の **ネイティブ・コンパイラ Studio（`judeccaFIR gui`）** と **対話型ターミナルウィザード（`judeccaFIR`）**、さらに **パッケージマネージャ（`styx`）** とネイティブ標準ライブラリ（動的 FFI・OpenGL 3D・動的 Vulkan 1.x・並行処理・JSON・HTTPS・60 FPS GUI）を単一バイナリに統合しています。

> [!NOTE]
> **名前の由来**
> - **JUDECCA（`IX`, `.j9`）**: ダンテ『神曲』地獄篇の第 9 圏（最深部）に由来します。*Malbolge* の着想元である *Malebolge* の直下に位置します。
> - **FIR**: 正式には **Forge-Isolated Release**。非公式には **F\*ck Illegal Reversers**。

> [!TIP]
> **`v1.4.5` の新機能**: `--web-out` の `loader.js` から旧 `proofMix` を削除し、`/api/lease-proof`（`window.__JUDECCA_LEASE_PROOF_URL__` で上書き可能、`credentials: 'include'`）から署名済み証明（またはプロキシ経由リース）を取得するよう更新（`FIRL_PROOF_SECRET` は必ず認証済みバックエンドにのみ保持し、ブラウザ JS には埋め込まないでください）、`firl-serve` から `--allow-legacy-lease` を削除（指定時は終了コード `2`）、`styx` レジストリに追記専用 `<name>.versions` 追跡を追加（`0.1.0 → 0.1.1 → 0.1.0` のピンポン上書きは `HTTP 409 Conflict`）し最大同時ワーカー数を 64・IP あたり上限 4（`HTTP 429`）へ引き上げ、`forge-2fa-init` で反復・連番 PIN を拒否し 12 文字以上または 2 文字種以上（最小 8 文字）を必須化（8 文字未満の既存 OTP 鍵ファイル開封時は警告を出力）、ネイティブ `judeccaFIR gui` と `fir_gui_server` の 2FA 承認ブリッジを既定クローズ化（`POST /request` に `X-Request-Token` — `JUDECCA_2FA_REQ_TOKEN` または起動時生成の 32 桁 16 進トークン、`GET /poll` にリクエスト単位の 128 ビット `poll_secret` を必須、`--allow-open-requests` で無効化可能）。*（前版 `v1.4.4`：鍵付き **HMAC-SHA256** `/lease` 証明、`firl-serve` ノンブロッキング `poll()` ループ、非 Linux `--fir` クロスターゲットの `--allow-experimental-stub` 保護、PIN 最小長 8 文字、`styx` 同一バージョン上書きブロック、プロキシヘッダー偽装対策。）* 最新の構成と脅威モデルは [FIR2 Shield & サーバーリース](FIR2-Shield-and-Server-Lease-ja) をご覧ください。

## コンパイル＆保護パイプライン

```mermaid
flowchart LR
    S["ソース (.jds / .jjs / .jai / .jud / .j9)"] --> F["Personal Forge & forge-bind"]
    F --> T["2FA ゲート (オフライン TOTP / Discord)"]
    T --> SH["FIR2 Shield & FIRL: リース"]
    SH --> OUT["検証済み: Linux x64 · WASM32<br/>実験的スタブ: PE64 · ARM64 Linux/macOS"]
```

## `v1.4.5` クイック一覧

| 機能 | 起動コマンド | 特徴 |
|---|---|---|
| **ネイティブ Studio GUI** | `./judeccaFIR gui` | ブラウザ不要・`libc.so.6` のみ（`dlopen` X11 + Cairo/PangoCairo）、コードエディタ・ターゲット選択・ライブ 2FA・オフライン OTP/QR・タイリング WM 対応 |
| **対話型ウィザード** | `./judeccaFIR` | TTY で引数なし起動（非 TTY は `Usage:` を出力）、KO/EN/JA 自動切替（`L`）、ファイルピッカー、プリセット、2FA 設定 |
| **CLI ヘルプ** | `./judeccaFIR --help` | 全サブコマンドとフラグの一覧を表示（`-h` / `help` 対応） |
| **ターゲット** | `--target <name>` | 検証済み: `linux-x86_64`, `wasm32` · 実験的／スタブ（`--allow-experimental-stub` が必要）: `windows-x86_64`, `aarch64-linux`, `aarch64-macos` |

## はじめに（初心者向けパス — Rust 不要）

1. **[はじめに (Getting Started)](Getting-Started-ja)** — `v1.4.5` の `judeccaFIR` バイナリをダウンロードし、60 秒で最初のプログラムを実行します。
2. **[ネイティブ Studio & 対話型ウィザード](Native-Studio-and-Wizard-ja)** — `judeccaFIR gui`（4 タブ・エディタショートカット・オフライン QR/TOTP・タイリング WM 対応）と `judeccaFIR` 対話型ウィザードの使い方。
3. **[チュートリアル：ゼロからゲーム開発まで](Tutorials-Zero-to-Game-ja)** — 5 行の計算機から 25 行の動く GUI アプリまで、コピペで試せる 4 つのチュートリアル。
4. **[JDS 言語リファレンス](JDS-Language-Reference-ja)** — `.jds` の構文、型、ループ、構造体、予約語の完全チートシート。
5. **[トラブルシューティング & FAQ](Troubleshooting-and-FAQ-ja)** — よくあるコンパイラエラー（`E1001`、`E2001`、`exit 5`）や GUI／ウィザードの Q&A。

## 詳細ガイド

6. **[5 層構文ガイド](5-Tier-Syntax-ja)** — `.jds`・`.jai`・`.jud`・`.j9`・Ghost ステルス構文と可逆トランスパイル。
7. **[Personal Forge (FIRF1)](Personal-Forge-ja)** — シードごとの 256-bit 固有化、二重層 `.j9` 封印（HMAC-SHA256 ナンス、`build`/`run` での自動開封とサイレントデコイ）、および `--forge-state`。
8. **[FIR2 Shield & サーバーリース](FIR2-Shield-and-Server-Lease-ja)** — 暗号化ホールブロブ `FIR2` コンテナ、`--shield=max` 46 ハンドラ・ポリモーフィック・スタック VM（MBA + `volatile` 分割定数）、`firl-serve` リース、`forge-bind`、オフライン／Discord 2FA、および正直な脅威モデル。
9. **[標準ライブラリ：f64・FS・ソケット・GUI](Stdlib-f64-and-GUI-ja)** — 純粋な `.jds` による 60 FPS GUI（`examples/galaga.jds`、手書き C 不要）、`f64` 数値計算、ファイル操作、TCP ネットワーク。
10. **[並行処理・JSON・HTTP/HTTPS (TLS)](Concurrency-JSON-and-HTTP-ja)** — マルチスレッド、アトミック、ミューテックス、有界 MPMC チャネル、`.jds` 文字列リテラル & JSON、`dlopen(libssl)` による HTTPS (TLS)。
11. **[動的 FFI・OpenGL GPU 3D・ネイティブ Vulkan 1.x](FFI-OpenGL-and-Vulkan-ja)** — ゼロ静的リンク設計、Rust 風動的 FFI（`ffi_*`）、C ヘッダ自動バインディング生成（`bindgen`）、OpenGL 3D（`gl3d_*`）、動的 Vulkan 1.x（`vk_*` & `vk3d_*`）。
12. **[WebAssembly 1.0 (`--target wasm32`) & `.jjs` Web フロントエンド](WebAssembly-and-JJS-ja)** — Zero-LLVM / Zero-Emscripten の `.wasm` 直接出力（約 455 B〜955 B）、JS 風 `.jjs` 構文、`--web-out <dir>` バンドラ、Personal Forge & サイレントデコイゲート。
13. **[パッケージマネージャ (`styx`)](Package-Manager-ja)** — `judeccaFIR styx`（互換エイリアス `pkg`）、`judecca.toml` / `judecca.lock`、ローカル＆Git 依存管理、`E5001` / `E5002` 改ざん検知。
14. **[ツール・IDE・セルフホスティング](Tools-and-IDE-ja)** — ネイティブ Studio、対話型ウィザード、組み込み LSP 3.17 サーバー（`judeccaFIR lsp`）、`bindgen`、VS Code 拡張、および Rust 0% の `v1.4.5` 自己再ビルド（`B1 == B2` 不動点）。
