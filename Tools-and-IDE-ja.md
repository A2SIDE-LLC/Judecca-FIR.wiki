**日本語** · [English](Tools-and-IDE) · [한국어](Tools-and-IDE-ko)

# ツール・IDE・セルフホスティング (`v1.6.0`)

## 内蔵ネイティブ・コンパイラ Studio (`judeccaFIR gui`) & 対話型ウィザード (`judeccaFIR`)

`v1.3.3`〜`v1.4.0` では、スタンドアロンバイナリ本体に **ネイティブデスクトップ・コンパイラ Studio** と **初心者向け対話型ターミナルウィザード** が標準搭載されています。ブラウザ不要・GUI ライブラリへの静的リンクゼロで動作します（`ldd` は `libc.so.6` のみ。X11 と Cairo/PangoCairo は実行時 `dlopen` で読み込み、未導入時はビットマップへフォールバックします）。

```bash
./judeccaFIR gui                # ネイティブ OS ウィンドウ（4 タブ: Workspace, Templates, 2FA, OTP & QR）
./judeccaFIR gui --size 1200x760
./judeccaFIR gui --web          # ヘッドレスサーバー向けローカルホストモード
./judeccaFIR                    # 対話型 TTY ウィザード（TTY 上で自動起動、非 TTY は Usage: を出力）
./judeccaFIR --help             # CLI ヘルプ全体を表示（-h / help）
```

> [!TIP]
> エディタショートカット（`Ctrl+S`/`Ctrl+B`/`Ctrl+R`）、ターゲット選択、タイリング WM 対応、ライブ 2FA 承認とオフライン QR/TOTP 検証の詳細は **[ネイティブ Studio & 対話型ウィザード](Native-Studio-and-Wizard-ja)** をご覧ください。

## 組み込み Rust 0% LSP 3.17 サーバー (`judeccaFIR lsp`)

`judeccaFIR` は **JSON-RPC 2.0 stdio** 上で動作する Rust 0% の **Language Server Protocol (LSP) 3.17** サーバーを本体に内蔵しています。外部ランゲージサーバーを追加インストールすることなく、**VS Code**・**IntelliJ**・**Neovim**・**Zed** でそのまま利用できます。

```bash
./judeccaFIR lsp
```

### 対応 LSP 機能
| 機能 | 内容 |
|---|---|
| **ライブ診断 (Diagnostics)** | `didOpen` / `didChange` 時に構文・意味解析を実行し、`E1001`–`E1005` に加え厳密診断（`file:line:col`・`E3001` 引数個数・`E3002` 未定義変数）をリアルタイム通知 |
| **ホバー (`textDocument/hover`)** | 関数シグネチャ・型・組み込み関数のドキュメントをホバー表示 |
| **定義ジャンプ (`textDocument/definition`)** | 関数・構造体・変数の宣言箇所へ直接ジャンプ |
| **補完 (`textDocument/completion`)** | キーワード・ユーザー定義シンボル・標準ライブラリ組み込み関数の補完候補を提示 |
| **ドキュメントシンボル (`textDocument/documentSymbol`)** | エディタのアウトラインやシンボル検索向けの関数・宣言ツリーを提供 |
| **入力防御 (`v1.2.7–v1.2.8`)** | 受信 JSON-RPC フレームに対して JSON 再帰深度上限（`64`）およびメッセージサイズ上限（`32 MiB`）を強制 |

### エディタ連携（VS Code / IntelliJ / Neovim / Zed）
- **VS Code**: 同梱の `editors/vscode-judecca/` 拡張機能から `judeccaFIR lsp` が自動連携されます。
- **Neovim (`nvim-lspconfig` / `vim.lsp.start`)**: `.jds`・`.jjs`・`.jai`・`.jud`・`.j9` 向けに `cmd = { "judeccaFIR", "lsp" }` を指定します。
- **Zed / IntelliJ**: カスタム LSP サーバーとして stdio コマンド `judeccaFIR lsp` を登録します。

## VS Code 拡張機能 (`editors/vscode-judecca/`)

リポジトリには、JUDECCA の全 5 層構文に対応するすぐ使える VS Code 拡張機能が同梱されています。
- `.jds`・`.jai`・`.jud`・`.j9` 向けの TextMate シンタックスハイライト
- `./judeccaFIR check <file> --json` によるライブ診断
- `./judeccaFIR fmt <file> --write` による正規フォーマット
- ティア間のトランスパイルおよび Ghost ステルスファイルの検査コマンド

### 構造化 JSON 診断＆厳密な意味チェック（`v1.5.2`）
```bash
./judeccaFIR check app.jds --json
# {"ok":true,"path":"app.jds","functions":["mix","main"],"digest":"c5f3cb6341fb5abc"}
```
`v1.5.2` では、`check`・`build`・`run`（`runtime/fir_surface_desugar.c` 連携）が以下を厳密に報告します。
- **正確な `file:line:col` 構文エラー位置**（従来の汎用メッセージ `1:1: surface normalization failed` を置換）。
- **厳密な呼び出し引数個数チェック（`E3001`）**：`fn add(a, b)` に対する `add(1)` のような引数不一致を `check` と `build` の双方で検出します。
- **厳密な静的スコープ未定義変数チェック（`E3002`）**：C コード生成前の `check` 段階で `nope` のような未定義識別子を検出します。

### 静的低エントロピー機密セキュリティ監査（`judeccaFIR security-audit`、`v1.6.0`）
`v1.6.0` では、Tier 1 オフラインビルドに入る前に `<= 16-bit` の低エントロピー機密等値比較（`W4001` 警告 / `--strict-secret-entropy` 指定時は `E4001` エラー）を検出する静的セキュリティ監査コマンドを追加しました。
```bash
./judeccaFIR security-audit app.jds
./judeccaFIR security-audit app.jds --json

# ビルド時に低エントロピー機密比較をエラー（E4001）として厳格拒否
./judeccaFIR build app.jds --fir --strict-secret-entropy -o app_hardened
```
- `u8 == 173` のような極小ドメイン比較はオフライン総当たり計算そのものを破れないため、`>= 64-bit` の高エントロピー機密またはサーバー側 Tier 3 `--fir-enclave` への移行を案内します。

## 内蔵 RFC 8032 Ed25519 リリース署名（`sig-keygen` / `sig-sign` / `sig-verify`、`v1.6.0`）

外部暗号ライブラリ不要（`libc.so.6` のみ依存）で、RFC 8032 Ed25519 鍵生成・署名・検証を標準搭載します。公式 `v1.6.0` リリースアーカイブと `SHA256SUMS.txt` には `.sig` 署名ファイルが同梱されます。

```bash
# 1. Ed25519 鍵ペアを生成（秘密鍵は 0600）
./judeccaFIR sig-keygen --key-out release.sk --pub-out release.pk

# 2. アーティファクトまたは SHA256SUMS.txt に署名
./judeccaFIR sig-sign   SHA256SUMS.txt release.sk SHA256SUMS.txt.sig

# 3. 公開鍵で署名を検証（改ざん時は非ゼロでフェイルクローズ）
./judeccaFIR sig-verify SHA256SUMS.txt SHA256SUMS.txt.sig "$(cat release.pk)"
```

## C ヘッダ自動 FFI バインディング生成ツール（`judeccaFIR bindgen`、`v1.3.0`）

外部ツール不要で、C ヘッダファイル（`.h`）から `.jds` 動的 FFI バインディングを自動生成します。

```bash
./judeccaFIR bindgen <header.h> <libname> [-o out.jds]

# 例: 共有ライブラリのヘッダから .jds バインディングを生成
./judeccaFIR bindgen /usr/include/math.h libm.so.6 -o math_ffi.jds
```

- `<header.h>` の C 関数宣言を自動解析し、ゼロ静的リンク設計を維持したまま `<libname>` 向けの `ffi_open` / `ffi_sym` / `ffi_call*` ラッパーを出力します（詳細：[動的 FFI・OpenGL 3D・Vulkan 1.x](FFI-OpenGL-and-Vulkan-ja)）。
- `-o out.jds` を省略すると標準出力へ `.jds` コードを出力します。

## Web Studio (`tools/fir-studio/studio.py`)

コード記述・全 5 層のリアルタイムトランスパイル・スニペット実行をブラウザ上で行える軽量ローカル Web プレイグラウンドです。

```bash
python3 tools/fir-studio/studio.py
```

## フォレンジック電子透かし追跡（`judeccaFIR firl-trace-watermark`、`v1.4.11` / 128-bit Tardos `v1.4.16`）

Tier 2 ネイティブストリーミング V5（`FBN5`）または Web WASM V5（`FWM5`）を配信する場合、`firl-serve` と `firl-web-serve` はサーバー RAM 内で各ペイロードに **128 か所の二値 Tardos 結託耐性フィンガープリント**（`v1.4.16`：`FBN5` 暗号化 Poly-VM バイトコード内の二重オペコード変種 `ADD`/`ADD_B`、`XOR`/`XOR_B`、`SUB`/`SUB_B`；`FWM5` WASM 内の 128 か所のライブ秘密ペア）を刻印します。2 名の結託顧客（Alice＋Bob）がコピーを差分比較して異なるバイトをすべて消去・撹乱しても、実行可能性を保つ限り約 64 か所の一致位置が生存し、`firl-trace-watermark` が単独漏洩・2 人結託漏洩の双方を整数 Z スコア（`Z >= +3.80σ`、`libm` 不使用、無実ユーザーへの誤告発ゼロ）で帰属特定して即座に失効処理を行えます：

```bash
./judeccaFIR firl-trace-watermark leaked_dump.bin --tokens tokens.txt
./judeccaFIR firl-trace-watermark leaked_app.wasm --users users.txt
```

## 100% Rust フリーのセルフホスティング (`compiler-self/`), `--forge-seed` & Variant Forge (`v1.6.0`)

`v1.6.0` 時点で、`main` ブランチには **Rust ファイルが 0 個** であり、コンパイラコアは **LLVM 不使用** です。コンパイラ全体が **純粋な `.jud` モジュール（実行検証済みの Linux x86_64 ELF64・WebAssembly 1.0 `.wasm`、`v1.6.0` で実行可能になった Windows PE32+ `.exe`・AArch64 Linux ELF64 クロスビルド、および Apple Silicon ARM64 Mach-O 向けの実験的／スタブ出力）** で記述されており、ビット単位で同一のスタンドアロンバイナリ（`libc.so.6` のみ依存；`--forge-seed`・`--variant` なしの公式ビルドは公開 SHA-256 再現検証のため全ユーザーで 100% ビット同一、`--variant` `.jvar` Mode A/B や `--forge-seed` ビルドでは構造固有プライベートコンパイラを合成しつつブループリント／シード別 `B1 == B2` 不動点も検証）へと自己再ビルドできます。*（注：ネイティブ Linux の `--fir` および `--with-stdlib` ビルドは一時 C（`0600`）へローワリングしシステムの `cc` でコンパイルし、実 Windows/AArch64 クロスビルドには `x86_64-w64-mingw32-gcc` / `aarch64-linux-gnu-gcc` を使用します。）*

| フォレンジック検証項目 | 検証結果（`v1.6.0`） |
|---|---|
| `ldd judeccaFIR` | `libc.so.6` のみ（GUI・暗号・Ed25519・LLVM の静的リンクゼロ） |
| `nm -C` の Rust シンボル数 | **0**（純粋な `judecca_fn_*` セルフホスト関数群） |
| `strings` の Rust 痕跡 | **0** |
| 公式セルフ再ビルド不動点（`B1 == B2`） | `sha256(B1) == sha256(B2)` = `308d6a18b7670c611a2732c0656a053ea65937593064537902556356441874a7`（ビット完全一致の公開再現ビルド＋Ed25519 `.sig` 署名検証） |
| 鍛造／変種コンパイラ不動点（`--forge-seed` / `--variant`） | 指定シード・`.jvar` ごとに `sha256(B1) == sha256(B2)`（構造固有の非公開ビルドツール・公開禁止） |
| `rustc` / `cargo` トラップテスト（`exit 99`） | **呼び出し 0 回** |

### コンパイラの再ビルド・変種生成 & 全テストスイート実行（Rust ゼロ）

```bash
make download-seed   # v1.6.0 judeccaFIR スタンドアロンバイナリを取得
make selfhost        # compiler-self/*.jud から ./judeccaFIR を自己再ビルド（公式 B1 == B2）
make test            # tests/run_tests.sh（全 E2E テストを実行）

# Variant Forge: 非公開 0600 .jvar ブループリント -> Mode A コンパイラまたは Mode B 派生言語生成
./judeccaFIR variant-init my_secret.jvar --topology auto --hash auto --bc-framing auto --wrap-steps 6 --mix-rounds 4
./judeccaFIR selfc build-standalone ./my_compiler --variant my_secret.jvar
./judeccaFIR spawn-variant --variant my_secret.jvar --name nova --ext .nv --dialect auto --out-dir ./nova-lang

# v1.5.1–v1.6.0 選択的関数仮想化・VM 高速化・境界強化オプション（標準・変種コンパイラ双方で利用可能）
./my_compiler build app.jds --fir --fir-only check_license,verify_key -o app_selective
./my_compiler build app.jds --fir --fir-exclude render_frame -o app_fast_render
./my_compiler build app.jds --fir --vm-fast -o app_vm_fast   # 保護下リーフヘルパー・インライン展開＆呼び出し #0 封印鍵スケジュールキャッシュを含む
./my_compiler build app.jds --fir --strict-secret-entropy --anti-step -o app_guarded
./my_compiler build app.jds --fir --wrap-every-op -o app_wrap_all

# または軽量な --forge-seed 手続き的合成（※ ./my_judeccaFIR は公開しないこと）
./judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed auto --key-out my_forge.seed
./my_judeccaFIR --version
# -> judeccaFIR 1.6.0 (forge=<8-hex>, synth=W4H128, ...)
```

> [!IMPORTANT]
> `./my_judeccaFIR`・`./my_compiler`・Mode B 派生コンパイラには構造定数が埋め込まれるため、`.jvar` ブループリントとともに**非公開ビルドツール**として扱い公開しないでください。Mode A + Mode B プライベート・コンパイラ／VM／派生言語生成（4 種の VM トポロジ `T0`–`T3`、`v1.5.1` 既定の境界ラップ 4..8 段 `wrap_chain`＆`--wrap-every-op` オプトイン、3 種のハッシュファミリ `H0`–`H2`＋2..8 回 `mix_chain`、4 種のバイトコード・フレーミング、独自ワイヤ／コンテナ・マジック＆`Judecca`/`FIR` 文字列 `0` 件、常時 ON の算術スーパーオペコード `MUL_IMM`/`ADD_IMM_S`/`MOD_IMM`＆分岐レス高速パス、オプトイン `--vm-fast` / `FIR_VM_FAST=1`（`v1.5.2` 保護下リーフヘルパー・インライン展開＆呼び出し `#0` 封印鍵スケジュールキャッシュを含む）、選択的 `--fir-only`/`--fir-exclude` と正直な速度 vs. セキュリティのトレードオフ）は **[Judecca Variant Forge](Variant-Forge-ja)** を、`--forge-seed` 手続き的合成と `.j9` コンパイラ・ドメイン結合は **[Personal Forge (`FIRF1`) & `--forge-seed`](Personal-Forge-ja)** をご覧ください。

> [!NOTE]
> **ブートストラップの来歴:** オリジナルの Rust ステージ 0 コンパイラ、独立セマンティックオラクル（`oracle_run`）、および 151 件の Cargo ユニットテストは [`bootstrap-rust`](https://github.com/A2SIDE-LLC/Judecca-FIR/tree/bootstrap-rust) ブランチにそのまま保存されています。

## ライセンス

Judecca FIR は **MIT ライセンス** の下で公開されており、個人利用・オープンソース・商用利用を問わず完全に無料で利用できます。
