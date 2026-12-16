**日本語** · [English](Tools-and-IDE) · [한국어](Tools-and-IDE-ko)

# ツール・IDE・セルフホスティング (`v1.3.1`)

## 組み込み Rust 0% LSP 3.17 サーバー (`judeccaFIR lsp`)

`judeccaFIR` は **JSON-RPC 2.0 stdio** 上で動作する Rust 0% の **Language Server Protocol (LSP) 3.17** サーバーを本体に内蔵しています。外部ランゲージサーバーを追加インストールすることなく、**VS Code**・**IntelliJ**・**Neovim**・**Zed** でそのまま利用できます。

```bash
./judeccaFIR lsp
```

### 対応 LSP 機能
| 機能 | 内容 |
|---|---|
| **ライブ診断 (Diagnostics)** | `didOpen` / `didChange` 時に構文・意味解析を実行し、`E1001`–`E1005` 診断をリアルタイム通知 |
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

### 構造化 JSON 診断
```bash
./judeccaFIR check app.jds --json
# {"ok":true,"path":"app.jds","functions":["mix","main"],"digest":"c5f3cb6341fb5abc"}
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

## 100% Rust フリーのセルフホスティング (`compiler-self/`)

`v1.3.1` 時点で、`main` ブランチには **Rust ファイルが 0 個** となっています。コンパイラ全体が **20 個の純粋な `.jud` モジュール（860 個のコンパイル済み関数、5 ターゲット：Linux x86_64 ELF64・Windows PE32+ `.exe`・ARM64 Linux ELF64・Apple Silicon ARM64 Mach-O・WebAssembly 1.0 `.wasm`）** で記述されており、ビット単位で同一のスタンドアロンバイナリ（`2.2 MB`、`libc.so.6` のみ依存）へと自己再ビルドできます。

| フォレンジック検証項目 | 検証結果（`v1.3.1`） |
|---|---|
| `ldd judeccaFIR` | `libc.so.6` のみ |
| `nm -C` の Rust シンボル数 | **0**（純粋な `judecca_fn_*` 関数が `860` 個） |
| `strings` の Rust 痕跡 | **0** |
| セルフ再ビルド不動点（`B1 == B2`） | `sha256(B1) == sha256(B2)`（`31398123...`、ビット完全一致） |
| `rustc` / `cargo` トラップテスト（`exit 99`） | **呼び出し 0 回** |

### コンパイラの再ビルド & 全 8 件のテストスイート実行（Rust ゼロ）

```bash
make download-seed   # fetches v1.3.1 judeccaFIR (2.2 MB)
make selfhost        # rebuilds ./judeccaFIR from compiler-self/*.jud
make test            # runs tests/run_tests.sh (all 8 E2E tests in ~12s)
```

> **ブートストラップの来歴:** オリジナルの Rust ステージ 0 コンパイラ、独立セマンティックオラクル（`oracle_run`）、および 151 件の Cargo ユニットテストは [`bootstrap-rust`](https://github.com/A2SIDE-LLC/Judecca-FIR/tree/bootstrap-rust) ブランチにそのまま保存されています。

## ライセンス

Judecca FIR は **MIT ライセンス** の下で公開されており、個人利用・オープンソース・商用利用を問わず完全に無料で利用できます。
