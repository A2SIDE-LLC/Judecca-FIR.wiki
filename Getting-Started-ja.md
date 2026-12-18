**日本語** · [English](Getting-Started) · [한국어](Getting-Started-ko)

# はじめに（`v1.4.6` — Rust 不要）

## 前提条件

- **必須**:
  - 標準 C コンパイラ／リンカ（`cc` / `gcc` または `clang`）を備えた Linux x86-64 環境。ネイティブ Linux の `--fir` および `--with-stdlib` ビルドはコードを一時 C ファイル（`0600`）へローワリングして `cc` でコンパイル・リンクします。
  - **コンパイラコアに Rust ツールチェーン（`rustc` / `cargo`）および LLVM は不要です。**
- **任意**:
  - `libSDL2-2.0.so.0`（Linux）：60 FPS のリアルタイム GUI ウィンドウ表示用（`examples/galaga.jds`。未インストール時はヘッドレス PPM モードへ自動フォールバックします）。

## 1. `v1.4.6` スタンドアロンコンパイラをダウンロード

```bash
git clone https://github.com/A2SIDE-LLC/Judecca-FIR.git
cd Judecca-FIR
make download-seed
./judeccaFIR --version
# -> judeccaFIR 1.4.6
```

または Linux x86-64 向けリリースアーカイブを直接ダウンロードすることもできます（再現検証のため全ユーザーで同一、`libc.so.6` のみ依存、Rust 文字列 `0`、`B1 == B2` SHA-256 `1188366f0b4e0016f01fe47a05d7b48db0678a7f25e6a9a50a59c1925c367eab`）：

```bash
curl -LO https://github.com/A2SIDE-LLC/Judecca-FIR/releases/download/v1.4.6/judeccaFIR-v1.4.6-linux-x86_64.tar.gz
curl -LO https://github.com/A2SIDE-LLC/Judecca-FIR/releases/download/v1.4.6/SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt --ignore-missing
tar -xzf judeccaFIR-v1.4.6-linux-x86_64.tar.gz
```

> [!NOTE]
> 歴史的な Rust ステージ 0 ブートストラップシードが必要な場合は、[`bootstrap-rust`](https://github.com/A2SIDE-LLC/Judecca-FIR/tree/bootstrap-rust) ブランチにそのまま保存されています。

## 2. 60 秒クイックスタート

### CLI なしで始める：ネイティブ Studio & 対話型ウィザード（`v1.4.6`）
```bash
# 内蔵ネイティブデスクトップ・コンパイラ Studio を起動（ブラウザ不要、libc.so.6 のみ）
./judeccaFIR gui

# または初心者向け対話型ターミナルウィザードを起動（TTY で引数なし自動起動）
./judeccaFIR

# CLI ヘルプ全体を表示
./judeccaFIR --help
```

> [!TIP]
> ネイティブ Studio には 64 KiB コードエディタ（`Ctrl+S`/`Ctrl+B`/`Ctrl+R`）、ターゲット選択（`linux-x86_64` と `wasm32` は実行検証済み、非 Linux ネイティブは実験的／スタブ）、リアルタイム `--2fa-discord` 承認、オフライン ISO/IEC 18004 QR＋TOTP 検証が統合されています。詳しくは [ネイティブ Studio & 対話型ウィザード](Native-Studio-and-Wizard-ja) をご覧ください。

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

### ターゲット別ビルド（`--fir` / `--target`）
```bash
# Linux ELF64（実行検証済み）
./judeccaFIR build hello.jds --fir -o hello_fir
./hello_fir; echo "exit=$?"
# exit=42

# Windows PE32+ (.exe) コンテナ出力（実験的／スタブ — 完全な実行検証は未完了）
./judeccaFIR build hello.jds --fir --target windows-x86_64 --allow-experimental-stub -o hello.exe
file hello.exe
# hello.exe: PE32+ executable for MS Windows 6.00 (console), x86-64, 2 sections
```

<details>
<summary><strong>5 ターゲット一括ビルド例（bash &amp; fish）</strong></summary>

**bash**
```bash
./judeccaFIR build hello.jds --fir --target linux-x86_64   -o hello_linux
./judeccaFIR build hello.jds --fir --target windows-x86_64 --allow-experimental-stub -o hello.exe
./judeccaFIR build hello.jds --fir --target aarch64-linux  --allow-experimental-stub -o hello_arm64
./judeccaFIR build hello.jds --fir --target aarch64-macos  --allow-experimental-stub -o hello_macos
./judeccaFIR build hello.jds       --target wasm32         -o hello.wasm
```

**fish**
```fish
./judeccaFIR build hello.jds --fir --target linux-x86_64 -o hello_linux_x86_64
for t in windows-x86_64 aarch64-linux aarch64-macos
    ./judeccaFIR build hello.jds --fir --target $t --allow-experimental-stub -o "hello_$t"
end
./judeccaFIR build hello.jds --target wasm32 -o hello.wasm
```

</details>

### Zero-LLVM WebAssembly 1.0（`.wasm`）ブラウザバンドルをビルドする（`--target wasm32`）
```bash
# 純粋 .jds -> 約 455 B～955 B の .wasm バイナリ
./judeccaFIR build examples/wasm_math.jds --target wasm32 -o wasm_math.wasm

# JS 風 .jjs -> app.wasm + loader.js + index.html
./judeccaFIR build examples/web_demo.jjs --target wasm32 --web-out dist_web
```

### 純粋 `.jds` の Galaga アーケードゲームをビルド＆プレイ（手書き C 不要・約 40 KB）
```bash
make galaga
./galaga
```

### コンパイラ自身を再ビルド（Rust 0%）＆ 全 8 件のテストを実行
```bash
make selfhost
make test
```

## 3. 実践エンドツーエンドレシピ（`v1.4.6`）

### レシピ 1：ゼロ静的リンク Vulkan 3D アプリ（`vk3d_light` + `vk3d_open` + `vk3d_key_down`）

`libc.so.6` と `libm.so.6` のみにリンクしながら、指向性ライトと ASCII キー入力を備えた Vulkan 1.x 3D アプリをビルドします。

```bash
cat > vk_scene.jds <<'JDS'
word u64;

fn main() -> word {
    vk3d_open(800, 600);
    vk3d_light(60, 100, 40);
    let angle: word = 0;
    let frame: word = 0;

    while frame < 240 {
        // ASCII 'q' (113)、ESC (41)、またはウィンドウ終了 (255) で終了
        if vk3d_key_down(113) == 1 || vk3d_key(41) == 1 || vk3d_key(255) == 1 {
            break;
        }
        vk3d_begin(0x0F172A);
        vk3d_camera(0, 180, 420, angle, 0);
        vk3d_cube(0, 0, 0, 120, 0x38BDF8, 0x0284C7, 0x0369A1);
        if vk3d_present() == 1 {
            break;
        }
        angle = (angle + 15) % 3600;
        frame = frame + 1;
    }

    vk3d_close();
    return 0;
}
JDS

./judeccaFIR build vk_scene.jds --with-stdlib --function main -o vk_scene
ldd ./vk_scene                                    # -> libc.so.6, libm.so.6 のみ
JUDECCA_VK_DUMP_PPM=/tmp/vk_frame.ppm ./vk_scene  # ヘッドレス PPM 出力または実ウィンドウ実行
```

### レシピ 2：`bindgen` + FFI `f64` / バッファで C / Rust / Go の `.so` を呼び出す

C ヘッダから動的 `.jds` バインディングを自動生成し（Rust `cdylib` や Go `-buildmode=c-shared` の C-ABI `.so` にも対応）、IEEE-754 `f64` 値や境界検査付きバッファを実行時に渡します。

```bash
# 1) C ヘッダから .jds 動的 FFI バインディングを自動生成
./judeccaFIR bindgen /usr/include/math.h libm.so.6 -o math_ffi.jds

# 2) f64 C-ABI 関数呼び出しと不透明な境界検査付き C バッファの受け渡し
cat > ffi_ext.jds <<'JDS'
word u64;

fn main() -> word {
    let libm: word = ffi_open("libm.so.6");
    let fn_cos: word = ffi_sym(libm, "cos");
    let zero_f64: word = ffi_f64_from_milli(0);
    let res_milli: word = ffi_f64_to_milli(ffi_call_f64_1(fn_cos, zero_f64)); // 1000
    ffi_close(libm);

    let buf: word = ffi_buf_alloc(64);
    ffi_buf_write_i64(buf, 0, res_milli);
    let ptr: word = ffi_buf_ptr(buf); // 任意の C / Rust / Go ffi_call* 関数へ渡せる生ポインタ
    let out: word = ffi_buf_read_i64(buf, 0);
    ffi_buf_free(buf);
    if ptr == 0 { return 1; }
    return out;
}
JDS

./judeccaFIR run ffi_ext.jds --with-stdlib --function main --print-result
# Output: 1000
```

### レシピ 3：商用ハードニングバイナリ（`forge-bind` + `forge-2fa-init` + `--shield=max` + `--sym-dict` + `--embed-note-file`）

ソースバインド、オフライン 2FA ビルドゲート、実行時デバッガ検知（`0xCC` / `TracerPid`）＋ XOR 文字列暗号化、1:1 内部シンボル辞書リマップ、および中立 `JNOTE1` ライセンス注記を組み合わせます。

```bash
# 本番環境では CSPRNG で 256 ビット鍵を生成（例: openssl rand -hex 32）
KEY="$(openssl rand -hex 32)"

# 1) 関数・リテラル単位で非線形 SplitMix64 ソースバインドを適用
./judeccaFIR forge-bind hello.jds --key-hex "$KEY" -o hello.bound.jds

# 2) オフラインローカル OTP 鍵ファイルを初期化（RFC 6238 TOTP + 10,000 ラウンド PIN HMAC-SHA256）
./judeccaFIR forge-2fa-init

# 3) シンボル辞書とライセンス注記を用意
printf 'alpha\nbravo\ncharlie\ndelta\n' > words.txt
printf 'License: Commercial; Build: v1.4.6\n' > NOTICE.txt

# 4) 保護済みネイティブバイナリをビルド（Windows PE32+ .exe 向けには --target windows-x86_64 を追加）
./judeccaFIR build hello.jds --fir \
  --shield=max \
  --2fa-local \
  --sym-dict words.txt \
  --embed-note-file NOTICE.txt \
  -o app_release
```

### レシピ 4：ハードニング済み WebAssembly サイト（`--target wasm32 --fir-shield --web-out` + `firl-web-serve` + 厳格 CSP）

オリジン固定の `FIRL:` Web リースサーバーと `'unsafe-eval'` を含まない厳格な CSP を組み合わせた保護 `.wasm` バンドルを配備します。

```bash
KEY="$(openssl rand -hex 32)"

# 1) シールド済み WASM バンドルを生成（Speck128/128 オンザフライ復号＋ゼロワイプ、サイレント fail-closed）
./judeccaFIR build examples/web_demo.jjs \
  --target wasm32 \
  --fir-shield \
  --web-out dist_web

# 2) オリジン固定 FIRL: Web リースサーバーを起動（レート制限・IP 紐付けナンス）
./judeccaFIR firl-web-serve \
  --bind 127.0.0.1:9444 \
  --key-hex "$KEY" \
  --origin https://app.example.com \
  --ttl 60 \
  --rate-limit 30
```

`dist_web/` を配信するリバースプロキシには、`'unsafe-eval'` を使わない厳格な CSP ヘッダを設定します（`'wasm-unsafe-eval'` は WebAssembly コンパイルのみを許可します）：

```http
Content-Security-Policy: default-src 'self'; script-src 'self' 'wasm-unsafe-eval'; connect-src 'self' https://app.example.com; object-src 'none'; frame-ancestors 'none'; base-uri 'none'
```

## CLI コマンドリファレンス（`judeccaFIR 1.4.6`）

| コマンド | 説明 |
|---|---|
| `judeccaFIR` / `judeccaFIR wizard` | TTY 上で引数なし実行すると対話型ターミナルウィザードを起動（KO/EN/JA、`L` で切替、非 TTY スクリプトでは `Usage:` のみ出力） |
| `judeccaFIR gui [--size WxH] [--web [--port N]]` | 内蔵ネイティブ・コンパイラ Studio を起動（4 タブ・コードエディタ・5 ターゲットビルド・ライブ 2FA・オフライン QR/TOTP、ヘッドレスサーバー向け `--web`、詳細：[ネイティブ Studio & 対話型ウィザード](Native-Studio-and-Wizard-ja)） |
| `judeccaFIR --help` / `-h` / `help` | CLI ヘルプ全体を表示して終了コード `0` で終了 |
| `judeccaFIR --version` | スタンドアロンコンパイラのバージョンを表示（`judeccaFIR 1.4.6`） |
| `judeccaFIR init <dir>` | 新しい `.jds` スタータープロジェクトの雛形を生成 |
| `judeccaFIR styx <init\|add\|remove\|install\|list\|build\|run\|publish\|search>` | `judecca.toml` / `judecca.lock`・公式レジストリ `https://jud.a2side.com` 対応のゼロ依存パッケージマネージャ（互換エイリアス `pkg`、詳細：[パッケージマネージャ](Package-Manager-ja)） |
| `judeccaFIR lsp` | JSON-RPC 2.0 stdio 上で動作する Rust 0% 組み込み LSP 3.17 サーバー（診断 `E1001`–`E1005`・ホバー・定義ジャンプ・補完・`documentSymbol`、詳細：[ツール・IDE](Tools-and-IDE-ja)） |
| `judeccaFIR check <file> [--json]` | 構文を検証し、IDE 向けの構造化 JSON 診断情報を出力 |
| `judeccaFIR fmt <file> [-w\|--write]` | 正規 `.jds` フォーマッタ |
| `judeccaFIR run <file> [--with-stdlib] [--function <name>] [--print-result]` | `.jds` / `.jai` / `.jud` / `.j9` をコンパイルして実行（`v1.4.3` では `.j9` を自動開封し、シード欠如・不一致時は静かにデコイを実行） |
| `judeccaFIR build <file> [--with-stdlib] [--function <name>] [--embed-note <text>\|--embed-note-file <path>] [--sym-dict <file>] -o <out>` | ネイティブ ELF64 実行ファイルをビルド（任意で標準ライブラリ、`JNOTE1` メタデータノート、1:1 内部シンボル辞書リマップを適用） |
| `judeccaFIR build <file> --fir [--fir-on-the-fly] [--with-stdlib --shield=max\|stealth] [--enc-strings] [--2fa-local\|--2fa-discord] [--target linux-x86_64\|windows-x86_64\|aarch64-linux\|aarch64-macos] [--allow-experimental-stub] [--fir-lease <host:port> --fir-key-hex <64-hex>] -o <out>` | 暗号化ホールブロブ `FIR2` の Linux x86-64 バイナリをビルド（非 Linux ネイティブは `--allow-experimental-stub` なしで既定拒否、実験的／スタブ出力。`--fir-on-the-fly` は実行後に復号バッファを消去。46 ハンドラ・ポリモーフィック・スタック VM は `--with-stdlib --shield=max` の C パス**専用**で単独 `--fir` では動作せず、MBA + `volatile` 分割定数 + `--enc-strings` + `0xCC`/INT3・`TracerPid` 検知を有効化し、密な算術ループで約 21× オーバーヘッド。詳細：[FIR2 Shield & サーバーリース](FIR2-Shield-and-Server-Lease-ja)） |
| `judeccaFIR build <file.jds\|file.jjs> --target wasm32 [--fir-shield] [-o <out.wasm> \| --web-out <dir>]` | Zero-LLVM の WebAssembly 1.0 `.wasm` バイナリ（約 455 B～955 B）または `app.wasm` + `loader.js` + `index.html` バンドルを生成（`--fir-shield` でオプトイン Speck128/128 オンザフライ復号＋ゼロワイプを有効化、詳細：[WebAssembly 1.0 & `.jjs`](WebAssembly-and-JJS-ja)） |
| `judeccaFIR transpile <in> <jud\|j9\|ghost> <out>` | 構文ティア間を可逆変換 |
| `judeccaFIR forge-seal <real> <decoy> <seed64hex> <out.j9>` | 実行可能なデコイ `.j9` の内部に本物のソースを不可視封印（`v1.4.3` 以降は鍵付き HMAC-SHA256 ナンスを使用） |
| `judeccaFIR forge-unseal <sealed.j9> <seed64hex> <out>` | `.j9` の封印を解除（所有者のシードなら本物のソース、それ以外はデコイを復元） |
| `judeccaFIR forge-bind` / `forge-unbind` | （`v1.3.0`）関数・リテラル単位の非線形 `SplitMix64` ソースバインドおよび復元 |
| `judeccaFIR forge-2fa-init` | （`v1.3.0`）オフラインローカル OTP 鍵ファイルを初期化（RFC 6238 TOTP + 10,000 ラウンド PIN HMAC-SHA256、`v1.4.4` 以降は PIN 最小長 **8 文字**、`v1.4.5` 以降は反復・連番 PIN を拒否し 12 文字以上または 2 文字種以上を必須化（8 文字未満の既存ファイル開封時は警告出力）、`v1.4.6` 以降は `password*`・`qwerty*`・`abcd1234`・`123456*` などの定番パターンも拒否、`--2fa-local` または Discord `--2fa-discord` と併用） |
| `judeccaFIR poly-vm <seed-hex>` | （`v1.3.0`）`<seed-hex>` から 46 オペコードの Fisher-Yates 多態 VM 置換を生成 |
| `judeccaFIR bindgen <header.h> <libname> [-o out.jds]` | （`v1.3.0`）C ヘッダファイルから `.jds` 動的 FFI バインディングを自動生成（詳細：[動的 FFI・OpenGL 3D・Vulkan 1.x](FFI-OpenGL-and-Vulkan-ja)） |
| `judeccaFIR firl-serve --bind <addr:port> --key-hex <64-hex> [--require-nonce] [--max-requests N]` | `FIRL:` 2-of-2 TCP リースサーバーを起動（`v1.4.4` 以降はアイドルタイムアウト付きノンブロッキング並行 `poll()` ループ、`--require-nonce` でセッションナンスを必須化、`v1.4.5` で `--allow-legacy-lease` を削除（指定時は終了コード `2`）） |
| `judeccaFIR firl-web-serve --bind <addr:port> --key-hex <64-hex> --origin <origin> [--proof-secret <secret>] [--ttl <sec>] [--rate-limit <n>]` | ブラウザ向け `FIRL:` Web リースサーバーを起動（`FIRL_PROOF_SECRET` / `--proof-secret` / 一時 CSPRNG による鍵付き **HMAC-SHA256** `/lease` 証明、OS CSPRNG IP 紐付けナンス、HTTP/FIRL スマグリング拒否、定数時間 `fir_ct_eq`、Slowloris 5 秒デッドライン、IP 単位 HTTP 429 レート制限・ループバックのプロキシ信頼なしでは偽装 `X-Forwarded-For` / `CF-Connecting-IP` を無視） |
| `judeccaFIR selfc build-standalone <out> [--self-dir <dir>] [--driver-c <file>]` | `compiler-self/*.jud` から `judeccaFIR` 自身を Rust 0% で再ビルド |
