**日本語** · [English](Getting-Started) · [한국어](Getting-Started-ko)

# はじめに（`v1.3.0` — Rust 不要）

## 前提条件

- **必須**:
  - ネイティブ実行ファイルのリンクおよびセルフ再ビルド用の標準 C リンカ（`cc` / `gcc` または `clang`）を備えた Linux x86-64 環境。
  - **Rust ツールチェーン（`rustc` / `cargo`）および LLVM は不要です。**
- **任意**:
  - `libSDL2-2.0.so.0`（Linux）：60 FPS のリアルタイム GUI ウィンドウ表示用（`examples/galaga.jds`。未インストール時はヘッドレス PPM モードへ自動フォールバックします）。

## 1. `v1.3.0` スタンドアロンコンパイラをダウンロード（2.2 MB）

```bash
git clone https://github.com/A2SIDE-LLC/Judecca-FIR.git
cd Judecca-FIR
make download-seed
./judeccaFIR --version
# -> judeccaFIR 1.3.0
```

または Linux x86-64 向けリリースアーカイブを直接ダウンロードすることもできます（`2.2 MB`、`libc.so.6` のみ依存、Rust 文字列 `0`、`B1 == B2` 不動点 `77900d6e...`）：

```bash
curl -LO https://github.com/A2SIDE-LLC/Judecca-FIR/releases/download/v1.3.0/judeccaFIR-v1.3.0-linux-x86_64.tar.gz
tar -xzf judeccaFIR-v1.3.0-linux-x86_64.tar.gz
```

> **補足:** 歴史的な Rust ステージ 0 ブートストラップシードが必要な場合は、[`bootstrap-rust`](https://github.com/A2SIDE-LLC/Judecca-FIR/tree/bootstrap-rust) ブランチにそのまま保存されています。

## 2. 60 秒クイックスタート

### `.jds` プログラムを実行する
```bash
cat > hello.jds <<'JDS'
word u8;

fn mix(a: word, b: word) -> word {
    return (a + b * 2) % 251;
}

fn main() -> word {
    return mix(8, 17);
}
JDS

./judeccaFIR check hello.jds --json
./judeccaFIR run hello.jds --function main --print-result
# Output: 42
```

### 保護された約 15 KB の Linux ELF64 / Windows PE32+ `.exe` をコンパイルする（`--fir`）
```bash
# Linux ELF64
./judeccaFIR build hello.jds --fir -o hello_fir
./hello_fir; echo "exit=$?"
# exit=42

# Cross-compile Windows PE32+ (.exe) directly on Linux — no MinGW needed!
./judeccaFIR build hello.jds --fir --target windows-x86_64 -o hello.exe
file hello.exe
# hello.exe: PE32+ executable for MS Windows 6.00 (console), x86-64, 2 sections
```

### Zero-LLVM WebAssembly 1.0（`.wasm`）ブラウザバンドルをビルドする（`--target wasm32`）
```bash
# 純粋 .jds -> 約 455 B～955 B の .wasm バイナリ
./judeccaFIR build examples/wasm_math.jds --target wasm32 -o wasm_math.wasm

# JS 風 .jjs -> app.wasm + loader.js + index.html
./judeccaFIR build examples/web_demo.jjs --target wasm32 --web-out dist_web
```

### C コード 0 行・純粋 `.jds` の Galaga アーケードゲームをビルド＆プレイ（約 40 KB）
```bash
make galaga
./galaga
```

### コンパイラ自身を再ビルド（Rust 0%）＆ 全 8 件のテストを実行
```bash
make selfhost
make test
```

## CLI コマンドリファレンス（`judeccaFIR 1.3.0`）

| コマンド | 説明 |
|---|---|
| `judeccaFIR --version` | スタンドアロンコンパイラのバージョンを表示（`judeccaFIR 1.3.0`） |
| `judeccaFIR init <dir>` | 新しい `.jds` スタータープロジェクトの雛形を生成 |
| `judeccaFIR styx <init\|add\|remove\|install\|list\|build\|run\|publish\|search>` | `judecca.toml` / `judecca.lock`・公式レジストリ `https://jud.a2side.com` 対応のゼロ依存パッケージマネージャ（互換エイリアス `pkg`、詳細：[パッケージマネージャ](Package-Manager-ja)） |
| `judeccaFIR lsp` | JSON-RPC 2.0 stdio 上で動作する Rust 0% 組み込み LSP 3.17 サーバー（診断 `E1001`–`E1005`・ホバー・定義ジャンプ・補完・`documentSymbol`、詳細：[ツール・IDE](Tools-and-IDE-ja)） |
| `judeccaFIR check <file> [--json]` | 構文を検証し、IDE 向けの構造化 JSON 診断情報を出力 |
| `judeccaFIR fmt <file> [-w\|--write]` | 正規 `.jds` フォーマッタ |
| `judeccaFIR run <file> [--with-stdlib] [--function <name>] [--print-result]` | `.jds` / `.jai` / `.jud` / `.j9` をコンパイルして実行 |
| `judeccaFIR build <file> [--with-stdlib] [--function <name>] [--embed-note <text>\|--embed-note-file <path>] [--sym-dict <file>] -o <out>` | ネイティブ ELF64 実行ファイルをビルド（任意で標準ライブラリ、`JNOTE1` メタデータノート、1:1 内部シンボル辞書リマップを適用） |
| `judeccaFIR build <file> --fir [--fir-on-the-fly] [--shield=max\|stealth] [--enc-strings] [--2fa-local\|--2fa-discord] [--target linux-x86_64\|windows-x86_64\|aarch64-linux\|aarch64-macos] [--fir-lease <host:port> --fir-key-hex <64-hex>] -o <out>` | FIR2 Speck128 で保護された Linux/Windows x86-64・AArch64 Linux ELF64・Apple Silicon ARM64 Mach-O をビルド（`--fir-on-the-fly` でネイティブ揮発ワイプ、`--shield=max\|stealth` でコンパイル時 XOR 文字列暗号化＋実行時 `0xCC`/INT3・`TracerPid` サイレントデコイ防御を有効化、詳細：[FIR2 Shield & サーバーリース](FIR2-Shield-and-Server-Lease-ja)） |
| `judeccaFIR build <file.jds\|file.jjs> --target wasm32 [--fir-shield] [-o <out.wasm> \| --web-out <dir>]` | Zero-LLVM の WebAssembly 1.0 `.wasm` バイナリ（約 455 B～955 B）または `app.wasm` + `loader.js` + `index.html` バンドルを生成（`--fir-shield` でオプトイン Speck128/128 オンザフライ復号＋ゼロワイプを有効化、詳細：[WebAssembly 1.0 & `.jjs`](WebAssembly-and-JJS-ja)） |
| `judeccaFIR transpile <in> <jud\|j9\|ghost> <out>` | 構文ティア間を可逆変換 |
| `judeccaFIR forge-seal <real> <decoy> <seed64hex> <out.j9>` | 実行可能なデコイ `.j9` の内部に本物のソースを不可視封印 |
| `judeccaFIR forge-unseal <sealed.j9> <seed64hex> <out>` | `.j9` の封印を解除（所有者のシードなら本物のソース、それ以外はデコイを復元） |
| `judeccaFIR forge-bind` / `forge-unbind` | （`v1.3.0`）関数・リテラル単位の非線形 `SplitMix64` ソースバインドおよび復元 |
| `judeccaFIR forge-2fa-init` | （`v1.3.0`）オフラインローカル 2FA ボルトを初期化（RFC 6238 TOTP + 10,000 ラウンド PIN HMAC-SHA256、`--2fa-local` または Discord `--2fa-discord` と併用） |
| `judeccaFIR poly-vm <seed-hex>` | （`v1.3.0`）`<seed-hex>` から 46 オペコードの Fisher-Yates 多態 VM 置換を生成 |
| `judeccaFIR bindgen <header.h> <libname> [-o out.jds]` | （`v1.3.0`）C ヘッダファイルから `.jds` 動的 FFI バインディングを自動生成（詳細：[動的 FFI・OpenGL 3D・Vulkan 1.x](FFI-OpenGL-and-Vulkan-ja)） |
| `judeccaFIR firl-serve --bind <addr:port> --key-hex <64-hex> [--require-nonce] [--max-requests N]` | `FIRL:` 2-of-2 TCP リースサーバーを起動（`--require-nonce` でセッションナンスを必須化） |
| `judeccaFIR firl-web-serve --bind <addr:port> --key-hex <64-hex> --origin <origin> [--ttl <sec>] [--rate-limit <n>]` | ブラウザ向け `FIRL:` Web リースサーバーを起動（SplitMix64 証明、OS CSPRNG IP 紐付けナンス、HTTP/FIRL スマグリング拒否、定数時間 `fir_ct_eq`、Slowloris 5 秒デッドライン、IP 単位 HTTP 429 レート制限） |
| `judeccaFIR selfc build-standalone <out> [--self-dir <dir>] [--driver-c <file>]` | `compiler-self/*.jud` から `judeccaFIR` 自身を Rust 0% で再ビルド |
