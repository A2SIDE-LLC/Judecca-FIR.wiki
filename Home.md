**日本語** · [English](Home-en) · [한국어](Home-ko)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-light.svg" />
    <img alt="Judecca FIR" src="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" width="320" />
  </picture>
</p>

# Judecca FIR Wiki へようこそ (`v1.4.14`)

**Judecca FIR** は MIT ライセンスの **Rust 0% セルフホスティング・システムプログラミング言語**です（`--forge-seed` なしの公式スタンドアロン・リリースバイナリは公開再現検証のため全ユーザーで 100% ビット同一、20 個の `.jud` モジュール／`865` 関数、`B1 == B2` SHA-256 `811737f44d59110a86b35666df74eb46b2b70dc257b44c41e7826cb22fd950eb`、`libc.so.6` のみ依存、**コンパイラコアは LLVM 不使用** — さらに任意で `--forge-seed` による構造固有プライベートコンパイラ鍛造にも対応し、シード別 `B1 == B2` も検証します）。*（ネイティブ Linux の `--fir` および `--with-stdlib` ビルドは一時 C（`0600`）へローワリングし、システムの `cc` でコンパイルします。）*

相互変換可能な 5 種類の表層構文、256-bit `--seed` による固有化＆`--forge-seed` 構造固有コンパイラ鍛造（**Personal Forge**）、3 段階の正直なセキュリティ・アーキテクチャ（**Tier 1 オフライン強化 Poly-VM v4 + MBA v2・Tier 2 鍵埋め込みゼロの `FIR3` / 透かし入りエフェメラル・ストリーミング V5（`FBN5` Poly-VM PIC / `FWM5` X25519 WASM、`firl-trace-watermark`）・Tier 3 ネイティブ＆WASM `--fir-enclave` RPC + オフライン／Discord 2FA**）、実行検証済みの **Linux x86-64**・**WebAssembly 1.0** ターゲット（および Windows x86-64 / Linux ARM64 / macOS ARM64 向けの実験的・スタブのコンテナ出力、`--allow-experimental-stub` が必要）、内蔵の **ネイティブ・コンパイラ Studio（`judeccaFIR gui`）** と **対話型ターミナルウィザード（`judeccaFIR`）**、さらに **パッケージマネージャ（`styx`）** とネイティブ標準ライブラリ（動的 FFI・OpenGL 3D・動的 Vulkan 1.x・並行処理・JSON・HTTPS・60 FPS GUI）を単一バイナリに統合しています。

> [!NOTE]
> **名前の由来**
> - **JUDECCA（`IX`, `.j9`）**: ダンテ『神曲』地獄篇の第 9 圏（最深部）に由来します。*Malbolge* の着想元である *Malebolge* の直下に位置します。
> - **FIR**: 正式には **Forge-Isolated Release**。非公式には **F\*ck Illegal Reversers**。

> [!TIP]
> **`v1.4.14` の新機能（VM 内部の符号化済み自己再帰）**: 自己再帰する Poly-VM v4 関数を深さ `64` まで準同型符号化済みの内部コールフレーム・スタック（`_fr_pc`、`_fr_loc`、`_fr_lp`）で VM 内部に直接実行し、再帰境界をまたぐ C-ABI 呼び出し／再突入オーバーヘッド、呼び出しごとの鍵再構築、および引数・戻り値の平文復号を排除しました（再帰引数と中間戻り値を端から端まで準同型 `E(v)` 形式のまま維持）。内部呼び出し `16,384` 回ごとの VM 内 `_fv_guard_*` 定期チェック（検知時は `g_fir_ok_seal` と稼働中 `_A`/`_B` の双方を汚染）、終了時のフレーム消去、および深さ `>= 64` での通常 C コールスタックへの透過的なフォールバックを備えます。詳細は [3 層セキュリティ・ストリーミング V5・エンクレーブ](FIR2-Shield-and-Server-Lease-ja) をご覧ください。
>
> **`v1.4.13` での改善（再帰 Poly-VM v4 パフォーマンス修正）**: 関数ごとの直接システムコール `TracerPid`＋`FNV-1a-64` バイトコード整合性検証をアウトオブラインのコールドガード（`_fv_guard_*`）へ分離し、呼び出し `#0` で無条件実行・以降は `4,096` 回ごとにサンプリング実行（検知時は `g_fir_ok_seal` を恒久的に汚染）するよう改善しました。あわせてループ認識型キーストリーム評価を導入し、ループを持たない直線・再帰関数（`!has_loop`）では呼び出しごとの 264 B `_kp` 再構築・消去や未使用 `_lrem` スタックフレームなしでオンザフライ復号します。ループスループットを一切落とさず呼び出し `#0`＋定期的なアンチデバッグ／整合性保護を保ったまま、再帰呼び出し時のシステムコール・ボトルネックを解消しました（`--fir --shield=max` 下での `fib(34)` が数分から数ミリ秒で完了）。詳細は [3 層セキュリティ・ストリーミング V5・エンクレーブ](FIR2-Shield-and-Server-Lease-ja) をご覧ください。
>
> **`v1.4.12` での強化（`--forge-seed` ユーザー別構造固有コンパイラ）**: (1) `--forge-seed` なしでビルドされた公式リリースバイナリは公開 SHA-256 再現検証のため **100% ビット同一（`B1 == B2`）** を維持します；(2) `judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed <64-hex|auto> [--key-out <path>]` で自分専用のプライベートコンパイラを鍛造すると、コンパイル時の構造プロファイルが `my_judeccaFIR` へ直接焼き込まれ（**ご自身のシードでも `B1 == B2` 不動点再現性を検証します**）：**4 種の全単射 VM スタック符号化ファミリ**（`F0` 純アフィン、`F1` ビット回転アフィン、`F2` XOR サンドイッチ・アフィン、`F3` バイトスワップ XOR アフィン）、**4 種のバイトコードストリーム復号式**（`F0`–`F3`、コンパイラ固有の乗数・回転）、**4 種の MBA 代数恒等式ファミリ**（`F0`–`F3`）、**4 種の `g_fir_ok_seal` 導出式**（`F0`–`F3`）＋ **6 種の直接システムコール・アンチデバッグ検査順列**（`P0`–`P5`）、**3 種の WASM 定数分割ファミリ**（`F0` XOR、`F1` ADD/SUB、`F2` 混合 XOR+ADD）、および **`.j9` / `forge-bind` へのコンパイラ組み込みドメイン結合**（`my_judeccaFIR` で封印した `.j9` は `.j9` と `--seed` の両方が漏洩しても `my_judeccaFIR` 以外では静かにデコイを実行；`--standard-domain` でオプトアウト）が有効になります；(3) `--version` に非秘密の公開 Forge フィンガープリント（`judeccaFIR 1.4.14 (forge=<8-hex>, enc=F<n>, ks=F<n>, mba=F<n>, guard=P<n>)`）を表示し、`--forge-seed auto` は既定で `--key-out <path>`（`0600`）を必須とします（`--print-key-unsafe` オプトイン）。*正直な運用指針：*鍛造した `my_judeccaFIR` は構造定数を内包するため **非公開ビルドツール** として扱い公開しないでください。構造固有コンパイラは公開ソース由来の汎用解析ツールを無効化し単体バイナリの解析コストを引き上げますが、専用のブラックボックス動的解析に対してローカル・オフライン実行バイナリを数学的に解読不能にするわけではありません — 脅威モデルに応じて Tier 2 V5（VM＋顧客別ライブ透かし）や Tier 3（`--fir-enclave`）を併用してください。詳細は [Personal Forge (FIRF1)](Personal-Forge-ja) および [3 層セキュリティ・ストリーミング V5・エンクレーブ](FIR2-Shield-and-Server-Lease-ja) をご覧ください。

## コンパイル＆保護パイプライン

```mermaid
flowchart LR
    S["ソース (.jds / .jjs / .jai / .jud / .j9)"] --> F["Personal Forge & forge-bind"]
    F --> T["2FA ゲート (オフライン TOTP / Discord)"]
    T --> SH["3 層セキュリティ (Poly-VM v4 · Stream V5 · Enclave)"]
    SH --> OUT["検証済み: Linux x64 · WASM32<br/>実験的スタブ: PE64 · ARM64 Linux/macOS"]
```

## `v1.4.14` クイック一覧

| 機能 | 起動コマンド | 特徴 |
|---|---|---|
| **ネイティブ Studio GUI** | `./judeccaFIR gui` | ブラウザ不要・`libc.so.6` のみ（`dlopen` X11 + Cairo/PangoCairo）、コードエディタ・ターゲット選択・ライブ 2FA・オフライン OTP/QR・タイリング WM 対応 |
| **対話型ウィザード** | `./judeccaFIR` | TTY で引数なし起動（非 TTY は `Usage:` を出力）、KO/EN/JA 自動切替（`L`）、ファイルピッカー、プリセット、2FA 設定 |
| **CLI ヘルプ** | `./judeccaFIR --help` | 全サブコマンドとフラグの一覧を表示（`-h` / `help` 対応） |
| **ターゲット** | `--target <name>` | 検証済み: `linux-x86_64`, `wasm32` · 実験的／スタブ（`--allow-experimental-stub` が必要）: `windows-x86_64`, `aarch64-linux`, `aarch64-macos` |

## はじめに（初心者向けパス — Rust 不要）

1. **[はじめに (Getting Started)](Getting-Started-ja)** — `v1.4.14` の `judeccaFIR` バイナリをダウンロードし、60 秒で最初のプログラムを実行します。
2. **[ネイティブ Studio & 対話型ウィザード](Native-Studio-and-Wizard-ja)** — `judeccaFIR gui`（4 タブ・エディタショートカット・オフライン QR/TOTP・タイリング WM 対応）と `judeccaFIR` 対話型ウィザードの使い方。
3. **[チュートリアル：ゼロからゲーム開発まで](Tutorials-Zero-to-Game-ja)** — 5 行の計算機から 25 行の動く GUI アプリまで、コピペで試せる 4 つのチュートリアル。
4. **[JDS 言語リファレンス](JDS-Language-Reference-ja)** — `.jds` の構文、型、ループ、構造体、予約語の完全チートシート。
5. **[トラブルシューティング & FAQ](Troubleshooting-and-FAQ-ja)** — よくあるコンパイラエラー（`E1001`、`E2001`、`exit 5`）や GUI／ウィザードの Q&A。

## 詳細ガイド

6. **[5 層構文ガイド](5-Tier-Syntax-ja)** — `.jds`・`.jai`・`.jud`・`.j9`・Ghost ステルス構文と可逆トランスパイル。
7. **[Personal Forge (FIRF1)](Personal-Forge-ja)** — `--forge-seed` 構造固有プライベートコンパイラ鍛造（`B1 == B2`、`F0`–`F3`、`P0`–`P5`、WASM `F0`–`F2`、コンパイラ・ドメイン結合 `.j9`）、シードごとの 256-bit 固有化、二重層 `.j9` 封印（HMAC-SHA256 ナンス、`build`/`run` での自動開封とサイレントデコイ）、および `--forge-state`。
8. **[3 層セキュリティ・ストリーミング V5・エンクレーブ](FIR2-Shield-and-Server-Lease-ja)** — Tier 1 強化 Poly-VM v4 + MBA v2（`--fir`）、Tier 2 鍵ゼロ `FIR3` / 透かし入りストリーミング V5（`FBN5` Poly-VM PIC / `FWM5` X25519 WASM、`firl-trace-watermark`）、Tier 3 ネイティブ＆WASM `--fir-enclave`（`0600` `.firsrv` サンドボックス、アカウント単位 RPC レート制限）、`forge-bind`、2FA（PIN v3）、および正直な脅威モデル。
9. **[標準ライブラリ：f64・FS・ソケット・GUI](Stdlib-f64-and-GUI-ja)** — 純粋な `.jds` による 60 FPS GUI（`examples/galaga.jds`、手書き C 不要）、`f64` 数値計算、ファイル操作、TCP ネットワーク。
10. **[並行処理・JSON・HTTP/HTTPS (TLS)](Concurrency-JSON-and-HTTP-ja)** — マルチスレッド、アトミック、ミューテックス、有界 MPMC チャネル、`.jds` 文字列リテラル & JSON、`dlopen(libssl)` による HTTPS (TLS)。
11. **[動的 FFI・OpenGL GPU 3D・ネイティブ Vulkan 1.x](FFI-OpenGL-and-Vulkan-ja)** — ゼロ静的リンク設計、Rust 風動的 FFI（`ffi_*`）、C ヘッダ自動バインディング生成（`bindgen`）、OpenGL 3D（`gl3d_*`）、動的 Vulkan 1.x（`vk_*` & `vk3d_*`）。
12. **[WebAssembly 1.0 (`--target wasm32`) & `.jjs` Web フロントエンド](WebAssembly-and-JJS-ja)** — Zero-LLVM / Zero-Emscripten の `.wasm` 直接出力（約 455 B〜955 B）、JS 風 `.jjs` 構文、`--web-out <dir>` バンドラ、および 233 B デコイ専用 `app.wasm`＋サーバー側 `FWM5` X25519 `.firwasm` ストリーミング V5・ライブ透かし（`--fir-shield`）＆ `--target wasm32 --fir-enclave` `POST /rpc`（ブラウザ内機密ロジック `0 B`）。
13. **[パッケージマネージャ (`styx`)](Package-Manager-ja)** — `judeccaFIR styx`（互換エイリアス `pkg`）、`judecca.toml` / `judecca.lock`、ローカル＆Git 依存管理、`E5001` / `E5002` 改ざん検知。
14. **[ツール・IDE・セルフホスティング](Tools-and-IDE-ja)** — ネイティブ Studio、対話型ウィザード、組み込み LSP 3.17 サーバー（`judeccaFIR lsp`）、`bindgen`、`firl-keygen`、`firl-trace-watermark`、VS Code 拡張、および Rust 0% の `v1.4.14` 自己再ビルド＆`--forge-seed` プライベートコンパイラ鍛造（`B1 == B2` 不動点）。
