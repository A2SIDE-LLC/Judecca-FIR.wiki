**日本語** · [English](Home-en) · [한국어](Home-ko)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-light.svg" />
    <img alt="Judecca FIR" src="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" width="320" />
  </picture>
</p>

# Judecca FIR Wiki へようこそ (`v1.4.6`)

**Judecca FIR** は MIT ライセンスの **Rust 0% セルフホスティング・システムプログラミング言語**です（再現検証のため全ユーザーで同一のスタンドアロン・リリースバイナリ、20 個の `.jud` モジュール／`865` 関数、`B1 == B2` SHA-256 `1188366f0b4e0016f01fe47a05d7b48db0678a7f25e6a9a50a59c1925c367eab`、`libc.so.6` のみ依存、**コンパイラコアは LLVM 不使用**）。*（ネイティブ Linux の `--fir` および `--with-stdlib` ビルドは一時 C（`0600`）へローワリングし、システムの `cc` でコンパイルします。）*

相互変換可能な 5 種類の表層構文、256-bit `--seed` による固有化（**Personal Forge**）、軽量な実行ファイル保護（**FIR2 ホールブロブ・コンテナ + `--with-stdlib --shield=max` 46 ハンドラ・ポリモーフィック・スタック VM + `FIRL:` サーバーリース + オフライン／Discord 2FA**）、実行検証済みの **Linux x86-64**・**WebAssembly 1.0** ターゲット（および Windows x86-64 / Linux ARM64 / macOS ARM64 向けの実験的・スタブのコンテナ出力、`--allow-experimental-stub` が必要）、内蔵の **ネイティブ・コンパイラ Studio（`judeccaFIR gui`）** と **対話型ターミナルウィザード（`judeccaFIR`）**、さらに **パッケージマネージャ（`styx`）** とネイティブ標準ライブラリ（動的 FFI・OpenGL 3D・動的 Vulkan 1.x・並行処理・JSON・HTTPS・60 FPS GUI）を単一バイナリに統合しています。

> [!NOTE]
> **名前の由来**
> - **JUDECCA（`IX`, `.j9`）**: ダンテ『神曲』地獄篇の第 9 圏（最深部）に由来します。*Malbolge* の着想元である *Malebolge* の直下に位置します。
> - **FIR**: 正式には **Forge-Isolated Release**。非公式には **F\*ck Illegal Reversers**。

> [!TIP]
> **`v1.4.6` の新機能**: `styx` の `pkg_versions_contains` を 4 MiB 上限なしの行単位ストリーミングへ変更し、読み取りエラー時はフェイルクローズ（`HTTP 500`）；`--fir-lease` 設定時（`--fir-shield` ビルドを含む）に生成される `lease_proxy_example.py` は既定 `127.0.0.1:19460` で動作し、`FIRL_PROOF_SECRET` と `SESSION_TOKEN` の両方なしでは起動を拒否、Bearer／Cookie 認証を定数時間で検証（不一致時は `401`。公開ウェブルートからは配信しないでください）；`forge-2fa-init` で `password*`、`qwerty*`、`abcd1234`、`123456*` などの予測しやすい定番パターンを追加拒否。*（前版 `v1.4.5`：`--web-out` `loader.js` の `/api/lease-proof` 移行、`--allow-legacy-lease` 削除、追記専用 `<name>.versions` と `styx` 同時ワーカー 64 / IP 上限 4、2FA PIN 複雑性、GUI 2FA 承認ブリッジの既定クローズ。）* 最新の構成と脅威モデルは [FIR2 Shield & サーバーリース](FIR2-Shield-and-Server-Lease-ja) をご覧ください。

## コンパイル＆保護パイプライン

```mermaid
flowchart LR
    S["ソース (.jds / .jjs / .jai / .jud / .j9)"] --> F["Personal Forge & forge-bind"]
    F --> T["2FA ゲート (オフライン TOTP / Discord)"]
    T --> SH["FIR2 Shield & FIRL: リース"]
    SH --> OUT["検証済み: Linux x64 · WASM32<br/>実験的スタブ: PE64 · ARM64 Linux/macOS"]
```

## `v1.4.6` クイック一覧

| 機能 | 起動コマンド | 特徴 |
|---|---|---|
| **ネイティブ Studio GUI** | `./judeccaFIR gui` | ブラウザ不要・`libc.so.6` のみ（`dlopen` X11 + Cairo/PangoCairo）、コードエディタ・ターゲット選択・ライブ 2FA・オフライン OTP/QR・タイリング WM 対応 |
| **対話型ウィザード** | `./judeccaFIR` | TTY で引数なし起動（非 TTY は `Usage:` を出力）、KO/EN/JA 自動切替（`L`）、ファイルピッカー、プリセット、2FA 設定 |
| **CLI ヘルプ** | `./judeccaFIR --help` | 全サブコマンドとフラグの一覧を表示（`-h` / `help` 対応） |
| **ターゲット** | `--target <name>` | 検証済み: `linux-x86_64`, `wasm32` · 実験的／スタブ（`--allow-experimental-stub` が必要）: `windows-x86_64`, `aarch64-linux`, `aarch64-macos` |

## はじめに（初心者向けパス — Rust 不要）

1. **[はじめに (Getting Started)](Getting-Started-ja)** — `v1.4.6` の `judeccaFIR` バイナリをダウンロードし、60 秒で最初のプログラムを実行します。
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
14. **[ツール・IDE・セルフホスティング](Tools-and-IDE-ja)** — ネイティブ Studio、対話型ウィザード、組み込み LSP 3.17 サーバー（`judeccaFIR lsp`）、`bindgen`、VS Code 拡張、および Rust 0% の `v1.4.6` 自己再ビルド（`B1 == B2` 不動点）。
