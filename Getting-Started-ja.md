**日本語** · [English](Getting-Started) · [한국어](Getting-Started-ko)

# はじめに（`v1.6.0` — Rust 不要）

## 前提条件

- **必須**:
  - 標準 C コンパイラ／リンカ（`cc` / `gcc` または `clang`）を備えた Linux x86-64 環境。ネイティブ Linux の `--fir` および `--with-stdlib` ビルドはコードを一時 C ファイル（`0600`）へローワリングして `cc` でコンパイル・リンクします。
  - **コンパイラコアに Rust ツールチェーン（`rustc` / `cargo`）および LLVM は不要です。**
- **任意**:
  - `libSDL2-2.0.so.0`（Linux）：60 FPS のリアルタイム GUI ウィンドウ表示用（`examples/galaga.jds`。未インストール時はヘッドレス PPM モードへ自動フォールバックします）。
  - `x86_64-w64-mingw32-gcc`（または `FIR_CC_WINDOWS`）：実動する Windows x86-64 PE32+ `.exe` のクロスコンパイル用（`--target windows-x86_64`）。
  - `aarch64-linux-gnu-gcc`（または `FIR_CC_AARCH64`）：実動する Linux AArch64 ELF64 のクロスコンパイル用（`--target aarch64-linux`）。

## 1. `v1.6.0` スタンドアロンコンパイラのダウンロード＆署名検証

```bash
git clone https://github.com/A2SIDE-LLC/Judecca-FIR.git
cd Judecca-FIR
make download-seed
./judeccaFIR --version
# -> judeccaFIR 1.6.0
```

または Linux x86-64 向けリリースアーカイブを直接ダウンロードすることもできます（`--forge-seed`・`--variant` なし・公開再現検証のため全ユーザーで 100% ビット同一、`libc.so.6` のみ依存、Rust 文字列 `0`、`B1 == B2` SHA-256 `308d6a18b7670c611a2732c0656a053ea65937593064537902556356441874a7`、RFC 8032 Ed25519 `.sig` 署名ファイル付き）：

```bash
curl -LO https://github.com/A2SIDE-LLC/Judecca-FIR/releases/download/v1.6.0/judeccaFIR-v1.6.0-linux-x86_64.tar.gz
curl -LO https://github.com/A2SIDE-LLC/Judecca-FIR/releases/download/v1.6.0/SHA256SUMS.txt
curl -LO https://github.com/A2SIDE-LLC/Judecca-FIR/releases/download/v1.6.0/SHA256SUMS.txt.sig
sha256sum -c SHA256SUMS.txt --ignore-missing
tar -xzf judeccaFIR-v1.6.0-linux-x86_64.tar.gz
# 任意: 公開 Ed25519 鍵でリリース署名を検証
./judeccaFIR sig-verify SHA256SUMS.txt SHA256SUMS.txt.sig <release-pubkey-hex>
```

> [!NOTE]
> 歴史的な Rust ステージ 0 ブートストラップシードが必要な場合は、[`bootstrap-rust`](https://github.com/A2SIDE-LLC/Judecca-FIR/tree/bootstrap-rust) ブランチにそのまま保存されています。

## 2. 60 秒クイックスタート

### CLI なしで始める：ネイティブ Studio & 対話型ウィザード（`v1.6.0`）
```bash
# 内蔵ネイティブデスクトップ・コンパイラ Studio を起動（ブラウザ不要、libc.so.6 のみ）
./judeccaFIR gui

# または初心者向け対話型ターミナルウィザードを起動（TTY で引数なし自動起動）
./judeccaFIR

# CLI ヘルプ全体を表示
./judeccaFIR --help
```

> [!TIP]
> ネイティブ Studio には 64 KiB コードエディタ（`Ctrl+S`/`Ctrl+B`/`Ctrl+R`）、ターゲット選択（`linux-x86_64`・`wasm32` に加え、MinGW / AArch64 GCC 導入時は実動 `windows-x86_64`・`aarch64-linux` クロスビルドに対応；`aarch64-macos` は実験的／スタブ）、リアルタイム `--2fa-discord` 承認、オフライン ISO/IEC 18004 QR＋TOTP 検証が統合されています。詳しくは [ネイティブ Studio & 対話型ウィザード](Native-Studio-and-Wizard-ja) をご覧ください。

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

> [!TIP]
> **`v1.6.0` の新機能（`.jds` 言語大幅強化＆厳密な意味診断）：** 既存の符号なし `word u64`/`word u8` と 100% 互換のまま、**ファーストクラス符号付き `i64`**（`let x: i64 = -42;`、符号付き `< <= > >= / % >>`、`print(x)` -> `-42`、安全な 0 除算・0 剰余＆未定義動作なしの `INT64_MIN`）、**`libm` 不要のファーストクラス IEEE-754 `f64`**（`let pi: f64 = 3.14;`、`+ - * / == != < <= > >=`、単項 `-`、`f64()`/`i64()`/`u64()` キャスト、`print(pi)` -> `3.14`）、**`--with-stdlib` 不要の大型固定長配列（`N > 64`、最大 `65,536`）**（`[0; 1024]`・`[0.0; 4096]` を独立した境界チェック付きバッファへ自動ローワリング；`N <= 64` はゼロヒープ SROA を維持）、**複数ファイル相対 `import "rel/path.jds";`**（パストラバーサル／循環参照拒否＋ダイヤモンド重複排除）および **65KB 超チャンク表層正規化**に対応します。あわせて SROA `struct`/`impl`、`enum`/`match`、組み込み `bytes_*_u16`、短絡評価 `&&`/`||`、`assert(cond)`、型認識 `print(...)`、正確な `file:line:col`、`E3001`、`E3002` を備えます。詳細は [JDS 言語リファレンス](JDS-Language-Reference-ja) をご覧ください。

### ターゲット別ビルド（`--fir` / `--target`）
```bash
# Linux ELF64（実行検証済み）
./judeccaFIR build hello.jds --fir -o hello_fir
./hello_fir; echo "exit=$?"
# exit=42

# 実動 Windows PE32+ (.exe) & Linux AArch64 ELF64 クロスコンパイル (v1.6.0)
# x86_64-w64-mingw32-gcc (FIR_CC_WINDOWS) / aarch64-linux-gnu-gcc (FIR_CC_AARCH64) を自動呼び出し
./judeccaFIR build hello.jds --fir --shield=max --target windows-x86_64 -o hello.exe
./judeccaFIR build hello.jds --fir --target aarch64-linux -o hello_arm64
file hello.exe hello_arm64
```

<details>
<summary><strong>5 ターゲット一括ビルド例（bash &amp; fish）</strong></summary>

**bash**
```bash
./judeccaFIR build hello.jds --fir --target linux-x86_64   -o hello_linux
./judeccaFIR build hello.jds --fir --target windows-x86_64 -o hello.exe          # MinGW-w64 実動 PE32+（スタブが必要なら --allow-experimental-stub）
./judeccaFIR build hello.jds --fir --target aarch64-linux  -o hello_arm64        # aarch64-linux-gnu-gcc 実動 ELF64（スタブが必要なら --allow-experimental-stub）
./judeccaFIR build hello.jds --fir --target aarch64-macos  --allow-experimental-stub -o hello_macos
./judeccaFIR build hello.jds       --target wasm32         -o hello.wasm
```

**fish**
```fish
./judeccaFIR build hello.jds --fir --target linux-x86_64   -o hello_linux_x86_64
./judeccaFIR build hello.jds --fir --target windows-x86_64 -o hello.exe
./judeccaFIR build hello.jds --fir --target aarch64-linux  -o hello_aarch64_linux
./judeccaFIR build hello.jds --fir --target aarch64-macos  --allow-experimental-stub -o hello_aarch64_macos
./judeccaFIR build hello.jds       --target wasm32         -o hello.wasm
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

### コンパイラ自身の再ビルド（Rust 0%）・プライベート変種生成（`.jvar`）＆ 全 8 件のテストを実行
```bash
# 公式のビット同一再ビルド（B1 == B2）とテストスイート
make selfhost
make test

# Variant Forge: 非公開 0600 ブループリント -> Mode A コンパイラまたは Mode B 派生言語生成
./judeccaFIR variant-init my_secret.jvar --topology auto --hash auto --bc-framing auto --wrap-steps 6 --mix-rounds 4
./judeccaFIR selfc build-standalone ./my_compiler --variant my_secret.jvar
./judeccaFIR spawn-variant --variant my_secret.jvar --name nova --ext .nv --dialect auto --out-dir ./nova-lang

# または軽量な --forge-seed 手続き的合成（※ ./my_judeccaFIR は公開禁止）
./judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed auto --key-out my_forge.seed
./my_judeccaFIR --version
# -> judeccaFIR 1.6.0 (forge=<8-hex>, synth=W4H128, ...)
```

## 3. 実践エンドツーエンドレシピ（`v1.6.0`）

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

### レシピ 3：商用ハードニングバイナリ（Tier 1 Poly-VM v4 / Tier 2 ストリーミング V5 / Tier 3 エンクレーブ）

ソースバインド、オフライン 2FA ビルドゲート（PIN v3）、Tier 1 **Poly-VM v4**（生インライン x86-64 syscall・準同型アフィンスタック・高速暗号化 `.rodata` 復号、`--fir --shield=max`）、1:1 内部シンボル辞書リマップ、および中立 `JNOTE1` ライセンス注記を組み合わせます（鍵埋め込みゼロ・顧客別ライブ電子透かしが必要な場合は Tier 2 `--external-key --key-out` / `--fir-lease` ストリーミング V5（`FBN5`）、機密ロジックをクライアント RAM に一切載せない場合は Tier 3 `--fir-enclave --key-out` を使用します）：

```bash
# 本番環境では CSPRNG で 256 ビット鍵を生成（例: openssl rand -hex 32）
KEY="$(openssl rand -hex 32)"

# 1) 関数・リテラル単位で非線形 SplitMix64 ソースバインドを適用
./judeccaFIR forge-bind hello.jds --key-hex "$KEY" -o hello.bound.jds

# 2) オフラインローカル OTP 鍵ファイルを初期化（RFC 6238 TOTP + 10,000 ラウンド PIN v3 HMAC-SHA256）
./judeccaFIR forge-2fa-init

# 3) シンボル辞書とライセンス注記を用意
printf 'alpha\nbravo\ncharlie\ndelta\n' > words.txt
printf 'License: Commercial; Build: v1.6.0\n' > NOTICE.txt

# 4) 静的低エントロピー秘密監査 (W4001/E4001) & Tier 1 強化ネイティブバイナリをビルド (+ オプトイン --anti-step)
./judeccaFIR security-audit hello.jds --json
./judeccaFIR build hello.jds --fir \
  --shield=max \
  --strict-secret-entropy \
  --anti-step \
  --2fa-local \
  --sym-dict words.txt \
  --embed-note-file NOTICE.txt \
  -o app_release

# 任意の Tier 2（鍵埋め込みゼロ）: --external-key --key-out exec.key (0600 既定必須) または --fir-lease ストリーミング V5 (FBN5: PIC Poly-VM v4 + 顧客別ライブ透かし)
# 任意の Tier 3（クライアント内機密コード 0 B）: --fir-enclave --key-out enclave.key (0600 .firsrv サーバーサンドボックス + アカウント別レート制限)
```

### レシピ 4：ハードニング済み WebAssembly サイト（Tier 2 Web WASM V5 `FWM5` + X25519 + ライブ電子透かし + 厳格 CSP）

認証済み `/api/lease-proof` 背後のオリジン固定 `firl-web-serve`（エフェメラル X25519 鍵交換により `session_key` を `/lease` JSON に一切含めず、サーバー RAM 内で `v1.4.16` 128 か所のライブ Tardos 秘密ペア結託耐性透かしを刻印、アカウント別レート制限対応）と `'unsafe-eval'` を含まない厳格な CSP を組み合わせた保護 `.wasm` バンドル（**ユーザー関数 0 B の 233 B デコイ専用 `app.wasm`** ＋ **`FWM5` AEAD `.firwasm` / `payload.enc`**）を配備します。

```bash
KEY="$(openssl rand -hex 32)"

# 1) Tier 2 シールド済み WASM V5 バンドルを生成（233 B デコイ app.wasm + FWM5 分割定数ペイロード + X25519 loader.js）
./judeccaFIR build examples/web_demo.jjs \
  --target wasm32 \
  --fir-shield \
  --web-out dist_web

# 2) オリジン固定 firl-web-serve を起動（エフェメラル X25519・ユーザー別ライブ透かし・アカウント/IP レート制限・/api/lease-proof・POST /rpc）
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

## CLI コマンドリファレンス（`judeccaFIR 1.6.0`）

| コマンド | 説明 |
|---|---|
| `judeccaFIR` / `judeccaFIR wizard` | TTY 上で引数なし実行すると対話型ターミナルウィザードを起動（KO/EN/JA、`L` で切替、非 TTY スクリプトでは `Usage:` のみ出力） |
| `judeccaFIR gui [--size WxH] [--web [--port N]]` | 内蔵ネイティブ・コンパイラ Studio を起動（4 タブ・コードエディタ・5 ターゲットビルド・ライブ 2FA・オフライン QR/TOTP、ヘッドレスサーバー向け `--web`、詳細：[ネイティブ Studio & 対話型ウィザード](Native-Studio-and-Wizard-ja)） |
| `judeccaFIR --help` / `-h` / `help` | CLI ヘルプ全体を表示して終了コード `0` で終了 |
| `judeccaFIR --version` | スタンドアロンコンパイラのバージョンを表示（`judeccaFIR 1.6.0`、`--forge-seed`・`--variant` ビルドでは非秘密の公開フィンガープリントを併記） |
| `judeccaFIR init <dir>` | 新しい `.jds` スタータープロジェクトの雛形を生成 |
| `judeccaFIR styx <init\|add\|remove\|install\|list\|build\|run\|publish\|search\|serve>` | `judecca.toml` / `judecca.lock`・公式レジストリ `https://jud.a2side.com`・`v1.6.0` Ed25519 鍵ピン留め（`--pin-pubkey`、`--pin-sha256`、`--require-pinned-key`、`E5032` TOFU フェイルクローズ）・`styx serve` マルチ IP 公平性対応のゼロ依存パッケージマネージャ（互換エイリアス `pkg`、詳細：[パッケージマネージャ](Package-Manager-ja)） |
| `judeccaFIR sig-keygen` / `sig-sign` / `sig-verify` | （`v1.6.0`）ゼロ依存の組み込み RFC 8032 Ed25519 鍵生成・アーティファクト署名・署名検証（`libc.so.6` のみ；リリース `.sig` 検証） |
| `judeccaFIR security-audit <file.jds> [--json]` | （`v1.6.0`）Tier 1 オフラインビルドの `<= 16-bit` 低エントロピー秘密定数比較を静的検出（`W4001` / `E4001`）し、`>= 64-bit` 秘密値または Tier 3 `--fir-enclave` を推奨 |
| `judeccaFIR lsp` | JSON-RPC 2.0 stdio 上で動作する Rust 0% 組み込み LSP 3.17 サーバー（診断 `E1001`–`E1005`・`E3001`/`E3002`・ホバー・定義ジャンプ・補完・`documentSymbol`、詳細：[ツール・IDE](Tools-and-IDE-ja)） |
| `judeccaFIR check <file> [--json]` | 構文・意味を検証（正確な `file:line:col` 構文エラー位置、`E3001` 呼び出し引数個数チェック、`E3002` 静的スコープ未定義変数チェック、複数ファイル `import` 検証）し、IDE 向けの構造化 JSON 診断情報を出力 |
| `judeccaFIR fmt <file> [-w\|--write]` | 正規 `.jds` フォーマッタ |
| `judeccaFIR run <file> [--with-stdlib] [--function <name>] [--print-result]` | `.jds` / `.jai` / `.jud` / `.j9` をコンパイルして実行（`.j9` を自動開封；`v1.6.0` の `i64`・`libm` 不要 `f64`・最大 `65,536` 配列・複数ファイル `import`・65KB 超表層・組み込み `bytes_*_u16` は `--with-stdlib` なしでも動作） |
| `judeccaFIR build <file> [--with-stdlib] [--function <name>] [--embed-note <text>\|--embed-note-file <path>] [--sym-dict <file>] [--target ...] -o <out>` | ネイティブ実行ファイルをビルド（`linux-x86_64`、実動 `windows-x86_64` PE32+ `.exe`（`x86_64-w64-mingw32-gcc` / `FIR_CC_WINDOWS`）、実動 `aarch64-linux` ELF64（`aarch64-linux-gnu-gcc` / `FIR_CC_AARCH64`）、標準ライブラリ・`JNOTE1`・シンボル辞書リマップ対応） |
| `judeccaFIR build <file> --fir [--shield=max\|stealth] [--with-stdlib] [--fir-only <fn1,fn2,...> \| --fir-exclude <fn1,fn2,...>] [--vm-fast] [--wrap-every-op] [--anti-step] [--strict-secret-entropy] [--external-key --key-out <path>] [--print-key-unsafe] [--fir-lease <host:port>] [--fir-on-the-fly] [--enc-strings] [--2fa-local\|--2fa-discord] [--target linux-x86_64\|windows-x86_64\|aarch64-linux\|aarch64-macos] [--allow-experimental-stub] -o <out>` | **Tier 1** のオフラインビルドは **Poly-VM v4 + `_fv_owh128`**（Linux 生インライン x86-64 syscall ＆ Windows Win32 `IsDebuggerPresent`/`CheckRemoteDebuggerPresent` + `FNV-1a`、準同型アフィンスタック、`_fv_owh128` 一方向定数比較、スーパーオペコード融合＋分岐レス高速パス、境界ラップ準同型ホット ALU＋`--wrap-every-op`、オプトイン `--vm-fast` リーフヘルパー・インライン展開＆呼び出し `#0` 封印鍵キャッシュ、選択的 `--fir-only` / `--fir-exclude`、さらに `v1.6.0` `--strict-secret-entropy`（`E4001`）とオプトイン `--anti-step` / `FIR_ANTI_STEP=1` コールド `_fv_guard_*` 単調クロック検査）へコンパイル。**Tier 2** は鍵ゼロ `--external-key`（`--key-out` `0600` 既定必須）と `--fir-lease` **ネイティブストリーミング V5**（`FBN5` PIC Poly-VM v4＋128-bit Tardos 結託耐性電子透かし）を提供。`windows-x86_64` と `aarch64-linux` は MinGW-w64 / AArch64 GCC 導入時に実動バイナリを自動クロスコンパイルし未導入時は案内付きでフェイルクローズ（`--allow-experimental-stub` 維持、`aarch64-macos` は実験的／スタブ；詳細：[3 層セキュリティ・ストリーミング V5・エンクレーブ](FIR2-Shield-and-Server-Lease-ja)）。 |
| `judeccaFIR build <file> --fir-enclave [--enclave-export <fn1,fn2>] [--enclave-sign-key-hex <hex>] [--key-out <path>] [--print-key-unsafe] -o <out>` | （`v1.4.7` 以降、**Tier 3**）純粋な機密関数を `0600` `HMAC-SHA256` 署名付き `.firsrv` v3 バンドル（`FIR_ENCLAVE_FLAG_PUBLIC` 公開許可リスト付き）へコンパイルして `firl-serve` / `firl-web-serve`（ゼロ syscall・100 万命令フューエル制限サンドボックス＋アカウント別レート制限＆`v1.6.0` 適応型プローブロックアウト `--enclave-probe-limit`）で実行し、クライアント内機密コードを **0 バイト** に保つ。`v1.4.11` より自動生成鍵は既定で `--key-out <path>`（`0600`）が必須（`stderr` 出力には `--print-key-unsafe` 必須） |
| `judeccaFIR build <file.jds\|file.jjs> --target wasm32 [--fir-shield \| --fir-enclave] [-o <out.wasm> \| --web-out <dir>]` | Zero-LLVM の WebAssembly 1.0 `.wasm` バイナリ（約 455 B～955 B）または `app.wasm` + `loader.js` + `index.html` バンドルを生成；`--fir-shield`（**Tier 2 Web WASM V5 `FWM5`**）は **233 B のデコイ専用 `app.wasm`** ＋分割定数難読化 `.firwasm` ＋エフェメラル X25519 `loader.js`（`/lease` JSON に `session_key` を一切載せず、サーバー RAM で `v1.4.16` 128 か所のライブ Tardos 秘密ペア結託耐性透かし刻印）を出力（詳細：[WebAssembly 1.0 & `.jjs`](WebAssembly-and-JJS-ja)） |
| `judeccaFIR transpile <in> <jud\|j9\|ghost> <out>` | 構文ティア間を可逆変換 |
| `judeccaFIR forge-seal <real> <decoy> <seed64hex> <out.j9> [--standard-domain]` | 実行可能なデコイ `.j9` の内部に本物のソースを不可視封印（`v1.4.3` 以降は鍵付き HMAC-SHA256 ナンスを使用；`v1.4.12` では `--standard-domain` 未指定時に鍛造コンパイラ・ドメインへ結合） |
| `judeccaFIR forge-unseal <sealed.j9> <seed64hex> <out>` | `.j9` の封印を解除（所有者のシードなら本物のソース、それ以外はデコイを復元） |
| `judeccaFIR forge-bind` / `forge-unbind` | （`v1.3.0`）関数・リテラル単位の非線形 `SplitMix64` ソースバインドおよび復元 |
| `judeccaFIR forge-2fa-init` | （`v1.3.0`）オフラインローカル OTP 鍵ファイルを初期化（RFC 6238 TOTP + 10,000 ラウンド **PIN v3** HMAC-SHA256：`v1.4.11` でキリル／ギリシャ文字ホモグリフ ASCII 正規化、拡張日付形式（英語月名・韓国語／CJK 年月日・2 桁年・`2kYY`）、韓国語 2 バル式字母キーボードウォーク、逆順＋リート文字検出を追加し、ランダム 8 文字強 PIN の誤拒否率を `0 / 10,000` へ改善；`--2fa-local` または `--2fa-discord` と併用） |
| `judeccaFIR poly-vm <seed-hex>` | （`v1.3.0`）`<seed-hex>` から 46 オペコードの Fisher-Yates 多態 VM 置換を生成 |
| `judeccaFIR bindgen <header.h> <libname> [-o out.jds]` | （`v1.3.0`）C ヘッダファイルから `.jds` 動的 FFI バインディングを自動生成（詳細：[動的 FFI・OpenGL 3D・Vulkan 1.x](FFI-OpenGL-and-Vulkan-ja)） |
| `judeccaFIR firl-keygen` | （`v1.4.7`）`firl-serve` 用の X25519（RFC 7748）サーバー鍵ペアを生成 |
| `judeccaFIR firl-trace-watermark <leaked-file> [--tokens <path> \| --users <path>]` | （`v1.4.11` / Tardos `v1.4.16`）流出したネイティブ RAM ダンプまたは `.wasm` から埋め込み済みの顧客別電子透かし・128-bit Tardos 結託耐性フィンガープリントを抽出し、単独漏洩および 2 人結託漏洩を整数 Z スコア（`Z >= +3.80σ`、`libm` 不使用、誤告発ゼロ）で帰属特定するフォレンジックツール |
| `judeccaFIR firl-serve --bind <addr:port> ... [--user-tokens-file <path>] [--allow-unbound-tokens] [--allow-static-key-lease] [--enclave-sign-key-hex <hex>] [--allow-unsigned-enclave] [--allow-fn <id>] [--enclave-probe-limit <N>] [--max-requests N]` | **ネイティブストリーミング V5（`FBN5`）＆エンクレーブ** TCP サーバーを起動（純 C11 エフェメラル X25519 + HKDF-SHA256 + AEAD、`bin_id` 拘束トークン ACL、PIC Poly-VM v4 配信＋`v1.4.16` 128-bit Tardos 二重オペコード結託耐性フィンガープリント、Tier 3 署名付き `.firsrv` v3 エンクレーブ RPC、IP 制限に加えトークン単位レート制限＆`v1.6.0` 適応型プローブロックアウト `--enclave-probe-limit N`、既定 `32`/60秒、`ERR_PROBE_LOCKOUT`） |
| `judeccaFIR firl-web-serve --bind <addr:port> ... --origin <origin> [--proof-secret <secret>] [--enclave-sign-key-hex <hex>] [--allow-unsigned-enclave] [--enclave-probe-limit <N>] [--ttl <sec>] [--rate-limit <n>]` | ブラウザ向け **Web WASM V5（`FWM5`）＆エンクレーブ** Web サーバーを起動（エフェメラル X25519 鍵交換により `/lease` JSON に `session_key` を非露出、サーバー RAM で `v1.4.16` 128 か所のライブ Tardos 秘密ペア透かし刻印、Tier 3 署名付き `.firsrv` v3 `POST /rpc`、IP 制限に加え `user_id` 単位レート制限＆`v1.6.0` 適応型プローブロックアウト `--enclave-probe-limit N`、既定 `32`/60秒、HTTP `429`、定数時間 `fir_ct_eq`、Slowloris 5 秒デッドライン） |
| `judeccaFIR variant-init <out.jvar> [--name ...] [--ext ...] [--dialect auto\|none] [--topology 0..3\|auto] [--hash 0..2\|auto] [--bc-framing 0..3\|auto] [--wrap-steps 4..8] [--mix-rounds 2..8]` | （`v1.5.0`）非公開 `0600` 宣言的 `.jvar` Variant Forge ブループリントを生成（シェル実行・C コード注入ゼロ、詳細：[Judecca Variant Forge](Variant-Forge-ja)） |
| `judeccaFIR spawn-variant --variant <file.jvar> --name <lang> --ext <.ext> [--dialect auto\|none] --out-dir <dir>` | （`v1.5.0`）Mode B：スタンドアロン `B1 == B2` セルフホスティング派生コンパイラ（`libc.so.6` のみ依存）・切り離し済み `src/` ツリー・スターターサンプル・コメント／文字列認識双方向 `migrate` サブコマンドを生成（`strict_dialect = 1` 既定、`--compat-jds` 任意許可） |
| `judeccaFIR selfc build-standalone <out> [--self-dir <dir>] [--driver-c <file>] [--variant <file.jvar>] [--forge-seed <64-hex\|auto>] [--key-out <path>] [--print-key-unsafe]` | `compiler-self/*.jud` から `judeccaFIR` 自身を Rust 0% で再ビルド（`B1 == B2`）；`--variant`（`v1.5.0` Mode A）または `--forge-seed` で構造固有の非公開コンパイラを生成（詳細：[Variant Forge](Variant-Forge-ja)・[Personal Forge](Personal-Forge-ja)） |
