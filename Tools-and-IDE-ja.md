**日本語** · [English](Tools-and-IDE) · [한국어](Tools-and-IDE-ko)

# ツール・IDE・セルフホスティング (`v1.2.0`)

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

## Web Studio (`tools/fir-studio/studio.py`)

コード記述・全 5 層のリアルタイムトランスパイル・スニペット実行をブラウザ上で行える軽量ローカル Web プレイグラウンドです。

```bash
python3 tools/fir-studio/studio.py
```

## 100% Rust フリーのセルフホスティング (`compiler-self/`)

`v1.2.0` 時点で、`main` ブランチには **Rust ファイルが 0 個** となっています。コンパイラ全体が **20 個の純粋な `.jud` モジュール（860 個のコンパイル済み関数、5 ターゲット：Linux x86_64 ELF64・Windows PE32+ `.exe`・ARM64 Linux ELF64・Apple Silicon ARM64 Mach-O・WebAssembly 1.0 `.wasm`）** で記述されており、ビット単位で同一のスタンドアロンバイナリ（`2.0 MB`、`libc.so.6` のみ依存）へと自己再ビルドできます。

| フォレンジック検証項目 | 検証結果（`v1.2.0`） |
|---|---|
| `ldd judeccaFIR` | `libc.so.6` のみ |
| `nm -C` の Rust シンボル数 | **0**（純粋な `judecca_fn_*` 関数が `860` 個） |
| `strings` の Rust 痕跡 | **0** |
| セルフ再ビルド不動点（`a -> b`） | `sha256(a) == sha256(b)`（ビット完全一致） |
| `rustc` / `cargo` トラップテスト（`exit 99`） | **呼び出し 0 回** |

### コンパイラの再ビルド & 全 8 件のテストスイート実行（Rust ゼロ）

```bash
make download-seed   # fetches v1.2.0 judeccaFIR (2.0 MB)
make selfhost        # rebuilds ./judeccaFIR from compiler-self/*.jud
make test            # runs tests/run_tests.sh (all 8 E2E tests in ~12s)
```

> **ブートストラップの来歴:** オリジナルの Rust ステージ 0 コンパイラ、独立セマンティックオラクル（`oracle_run`）、および 151 件の Cargo ユニットテストは [`bootstrap-rust`](https://github.com/A2SIDE-LLC/Judecca-FIR/tree/bootstrap-rust) ブランチにそのまま保存されています。

## ライセンス

Judecca FIR は **MIT ライセンス** の下で公開されており、個人利用・オープンソース・商用利用を問わず完全に無料で利用できます。
