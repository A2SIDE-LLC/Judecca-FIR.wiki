**日本語** · [English](WebAssembly-and-JJS) · [한국어](WebAssembly-and-JJS-ko)

# WebAssembly 1.0（`--target wasm32`）＆ `.jjs` Web フロントエンド（`v1.6.0`）

`judeccaFIR 1.6.0` では、Linux x86-64 ELF64・Windows PE32+ `.exe`・ARM64 Linux ELF64・Apple Silicon ARM64 Mach-O に続く **第 5 のネイティブターゲット** として **WebAssembly 1.0（`.wasm`）** をサポートし、JavaScript ライクな **`.jjs`** Web フロントエンド（および [Variant Forge](Variant-Forge-ja) Mode B 派生言語の完全対応）、ワンコマンドの **`--web-out <dir>`** バンドラ、`--forge-seed` による **3 種の WASM 定数分割ファミリ**（`F0` XOR、`F1` ADD/SUB、`F2` 混合 XOR+ADD）＆ **`v1.5.0`–`v1.6.0` Variant Forge カスタムワイヤ／コンテナ・マジック**、Tier 2 **`--fir-shield` ストリーミング V5（サーバー側 `FWM5` X25519 `.firwasm` + 233 B デコイ専用 `app.wasm` + 128-bit Tardos 結託耐性電子透かし、`session_key` 非送信）＋ `firl-web-serve` V5**、および Tier 3 **`--target wasm32 --fir-enclave`（`POST /rpc`＋`v1.6.0` 適応型プローブロックアウト `--enclave-probe-limit`、ブラウザ内機密ロジック 0 B）**を備えています。

---

## 1. Zero-Rust / Zero-LLVM / Zero-Emscripten WASM 1.0 エミッタ

Judecca FIR は純粋な `.jud` コンパイラバックエンドから標準の **WebAssembly 1.0** バイナリモジュールを直接出力します。

- **外部ツールチェーン不要**：Rust（`wasm32-unknown-unknown` / `wasm-pack`）・LLVM・Emscripten・`wasm-ld`・Node/npm バンドラは一切不要です。
- **極小バイナリ**：一般的なモジュールは約 **455 B ～ 955 B** の `.wasm` バイナリとして直接生成されます。
- **ターゲットエイリアス**：`--target wasm32`、`--target wasm`、`--target wasm32-unknown-unknown` のいずれにも対応します。
- **2 つの入力構文に対応**：標準の Rust 風 **`.jds`** と、JS 風 **`.jjs`** のどちらからでも `.wasm` をビルドできます。

```bash
# .jds から約 455 B～955 B のスタンドアロン WebAssembly 1.0 バイナリを直接生成
./judeccaFIR build examples/wasm_math.jds --target wasm32 -o wasm_math.wasm

# 利用可能なターゲットエイリアス:
#   --target wasm32
#   --target wasm
#   --target wasm32-unknown-unknown
```

---

## 2. `.jjs` JS フレンドリー Web 構文

`.jds` に加え、`judeccaFIR 1.6.0` は馴染みのある JavaScript 風の **`.jjs`** 構文をサポートし、そのまま WebAssembly 1.0 へコンパイルします。

- **宣言・関数**：`function name(a, b) { ... }`、`let x = ...;`、`const C = ...;`
- **制御構文**：`if (...) { ... } else { ... }`、`while (...) { ... }`、`for (let i = 0; i < n; i = i + 1) { ... }`

### 組み込み Web・Canvas 2D・セキュリティ関数

| 組み込み関数 | シグネチャ | 説明 |
|---|---|---|
| `web_clear` | `web_clear(rgb)` | 24 ビット RGB 16 進カラー（例：`0x0b1020`）で `<canvas>` を塗りつぶしクリア |
| `web_rect` | `web_rect(x, y, w, h, rgb)` | 位置 `(x, y)`・サイズ `(w, h)`・24 ビット RGB カラーで塗りつぶし矩形を描画 |
| `web_circle` | `web_circle(x, y, r, rgb)` | （`v1.4.0`）中心 `(x, y)`・半径 `r`・24 ビット RGB カラーで塗りつぶし円を描画 |
| `web_line` | `web_line(x1, y1, x2, y2, w, rgb)` | （`v1.4.0`）`(x1, y1)` から `(x2, y2)` へ線幅 `w`・24 ビット RGB カラーで線分を描画 |
| `web_tri` | `web_tri(x1, y1, x2, y2, x3, y3, rgb)` | （`v1.4.0`）3 頂点と 24 ビット RGB カラーで塗りつぶし三角形を描画 |
| `web_alpha` | `web_alpha(a_255)` | （`v1.4.0`）以降の Canvas 2D 描画に適用する不透明度（`0`=完全透明、`255`=完全不透明）を設定 |
| `web_log` | `web_log(value)` | 64 ビット整数値をブラウザ／ホストコンソールへ出力 |
| `web_domain_hash` | `web_domain_hash() -> u64` | 現在のブラウザホスト名の 64 ビット FNV-1a ハッシュ値を取得 |
| `web_arr_set` | `web_arr_set(idx, val)` | （`v1.2.9`）WASM 線形メモリ（`4096..36856`）上の 4096 スロット境界チェック付き 64 ビット配列へ書き込み |
| `web_arr_get` | `web_arr_get(idx) -> u64` | （`v1.2.9`）WASM 線形メモリ（`4096..36856`）上の 4096 スロット境界チェック付き 64 ビット配列から読み出し |
| `web_slot_add` | `web_slot_add(slot, delta) -> u64` | （`v1.2.9`）状態スロットに対する Read-Modify-Write 加算（`slot += delta`）を実行 |
| `fir_decoy_guard` | `fir_decoy_guard(expected_hash) -> u64` | 現在のドメインハッシュが `expected_hash` と一致すれば `1`、不一致ならエラーを出さず静かに `0` を返す |
| `fir_forge_id` | `fir_forge_id() -> u64` | この `.wasm` ビルドに埋め込まれた 64 ビット Personal Forge（`FIRF1`）識別子を返す |

### `v1.4.0` Canvas 2D プリミティブ使用例（`web_circle`, `web_line`, `web_tri`, `web_alpha`）

```js
function draw_badge() {
    web_clear(0x0b1020);
    web_alpha(255);
    web_tri(160, 40, 260, 200, 60, 200, 0x38bdf8);   // 不透明なシアンの三角形
    web_line(60, 220, 260, 220, 4, 0xf59e0b);        // 4px のゴールドの線分
    web_alpha(140);                                  // 約 55% の半透明
    web_circle(160, 145, 52, 0xe2e8f0);              // 半透明の円オーバーレイ
    web_alpha(255);
}
```

### 自動ホスト入力スロット・WebGL2・カスタムセクション（`v1.2.9`）

- **マウス／キーボード入力の自動バインド**：`loader.js` はブラウザのポインタ・キーボード状態を固定の状態スロットへ自動反映し、`.jjs`/WASM からそのまま参照できます。
  - `slot 2` = `mouse_x`
  - `slot 3` = `mouse_y`
  - `slot 12` = `last_key_code`
  - `slot 13` = `mouse_down`
- **オプトイン WebGL2 レンダリング**：`loader.js` の読み込み前に `window.FIR_WEBGL2 = true` を設定すると、既定の Canvas 2D に代えて WebGL2 レンダリングパスを使用できます。
- **W3C WASM カスタムセクション（`"judecca.note"`）**：`--target wasm32` ビルド時に `--embed-note <text>` または `--embed-note-file <path>` を指定すると、実行に影響を与えない標準 W3C WebAssembly カスタムセクション `"judecca.note"` としてメタデータやライセンス注記を埋め込めます。

---

## 3. `--web-out <dir>` ブラウザバンドルジェネレータ

`--target wasm32` に `--web-out <dir>` を組み合わせることで、そのまま配信可能な最小ブラウザバンドルを 1 コマンドで生成できます。

```bash
./judeccaFIR build examples/web_demo.jjs --target wasm32 --web-out dist_web
```

`dist_web/` 内にゼロ依存の 3 ファイルが出力されます。

| ファイル | 役割 |
|---|---|
| `app.wasm` | コンパイル済み WebAssembly 1.0 バイナリ（約 455 B ～ 955 B） |
| `loader.js` | Canvas 2D（`web_clear`, `web_rect`）・`web_log`・`web_domain_hash` ホストインポートを `fir_entry(domain_hash)` に接続する最小ローダー |
| `index.html` | `<canvas>` のみで構成された最小ホスト HTML ページ |

任意の静的 HTTP サーバーですぐに動作確認できます。

```bash
python3 -m http.server -d dist_web 8080
# ブラウザで http://localhost:8080 を開く
```

---

## 4. Personal Forge（`FIRF1`）＆ サイレント・ドメインバインドデコイゲート

### シードごとにユニークな `.wasm`（`JUDECCA_FIR_FORGE_KEY` ＆ `fir_forge_id()`）

WebAssembly ビルドも **Personal Forge（`FIRF1`）** と統合されています。

- ビルド時に `--seed` / `JUDECCA_FIR_FORGE_KEY`（64 桁の 16 進文字列／256 ビット鍵）を指定すると、ビルド固有の定数難読化とビルダー識別子が適用されます。`v1.4.7` の `--fir-shield` ビルドで `--seed` を省略した場合は、`/dev/urandom` からランダムな `forge_id` が自動生成されます。
- **`v1.4.12`** からは、**`--forge-seed`** で鍛造したプライベートコンパイラ（`./my_judeccaFIR`）を使ってビルドすることで、**3 種の WASM 定数分割ファミリ**（`F0` XOR、`F1` ADD/SUB、`F2` 混合 XOR+ADD）のうち 1 つがコンパイラの WASM エミッタへ直接焼き込まれます（詳細：[Personal Forge (FIRF1)](Personal-Forge-ja)）。
- 同一の `.jds` / `.jjs` ソースでも、`JUDECCA_FIR_FORGE_KEY` が異なれば **実行結果は同一のまま暗号学的に異なる `.wasm` バイナリ** が生成されます。
- モジュール内から `fir_forge_id()` を呼び出すことで、そのビルドの Forge フィンガープリントを参照できます。

```bash
JUDECCA_FIR_FORGE_KEY="0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef" \
  ./judeccaFIR build examples/web_demo.jjs --target wasm32 --web-out dist_web
```

### サイレント・ドメインバインドデコイゲート（`fir_entry` ＆ `fir_decoy_guard`）

`loader.js` は `window.location.hostname` を 64 ビット FNV-1a でハッシュし、エクスポートされた `fir_entry(domain_hash)` へ渡します。コード内で `fir_decoy_guard(expected_hash)` を評価することで、例外や警告を一切出さずにドメインを検証できます。

- **認可済みドメイン**（例：`"localhost"` = `0xdb3f053403ad937a`）：`fir_decoy_guard` が `1` を返し、本来のアプリケーションを実行します。
- **未認可・クローン先ドメイン**：`fir_decoy_guard` が静かに `0` を返し、エラーを投げずにデコイ描画とデコイ終了コードへフォールバックできます。

---

## 5. Tier 2 WASM Shield V5（`--fir-shield`）、`firl-web-serve` V5 & Tier 3 `--fir-enclave`（`v1.6.0`）

### Tier 2 — `--fir-shield` ストリーミング V5（233 B デコイ専用 `app.wasm` + `FWM5` X25519 `.firwasm` + 128-bit Tardos 透かし）

**`v1.4.7`–`v1.6.0`** の `--target wasm32 --fir-shield` は、ブラウザ配信ファイルから復号鍵を完全に排除します（**ブラウザファイル内の復号鍵 0 バイト**；`.jvar` Variant Forge コンパイラでビルドした場合は `FWM5` マジックとヘッダ配置も `.jvar` 導出の独自ワイヤ／コンテナ・マジックおよび `hdr_perm` `0..5` へ置換されます）：

- **233 B デコイ専用 `app.wasm`**：未認証ブラウザへ配信される `app.wasm` には **ユーザー関数・コードが 0 バイト**しか存在せず、`main` の再エクスポートや `global 0` の 1 バイトパッチは原理的に不可能です。
- **サーバー側ホストの `.firwasm`（`FWM5`、`v1.4.11`+）**：定数を分割・難読化した署名付き `.firwasm` バンドルをサーバー側でホストし（`v1.4.12` の `--forge-seed` コンパイラでは **3 種の焼き込み定数分割ファミリ** `F0` XOR / `F1` ADD/SUB / `F2` 混合 XOR+ADD を適用；公開ウェブルートに静的 `payload.enc` は置かない）、`loader.js`＋`firl-web-serve` が **エフェメラル X25519 鍵交換** を実施します（HTTP `/lease` JSON レスポンスに `session_key` は**一切含まれない**ため保存済み HAR／プロキシログからのオフライン復号を遮断；`Cache-Control: no-store`、静的 `K_bin` 非送信）。
- **128-bit Tardos 結託耐性電子透かし（`firl-trace-watermark`、`v1.4.16`）**：`firl-web-serve` がサーバー RAM 上で `.wasm` に **128 か所のライブ Tardos 秘密ペア・フィンガープリント** を刻印します（`v1.4.11` のユーザー別 10 バイト SLEB128 分割定数透かしを強化）。2 名の結託顧客（Alice＋Bob）がコピーを差分比較して異なるバイトをすべて消去・撹乱しても、実行可能性を保つ限り約 64 か所の一致位置が生存し、`judeccaFIR firl-trace-watermark` が単独漏洩・2 人結託漏洩の双方を整数 Z スコア（`Z >= +3.80σ`、`libm` 不使用、無実ユーザーへの誤告発ゼロ）で帰属特定して即時失効できます。
- **ランダム `forge_id`**：`--seed` 省略時はビルドごとに `/dev/urandom` から新しい `forge_id` を生成します。
- **ブランド中立＆サイレント fail-closed バンドル**：`--web-out --fir-shield` ではブランド中立な `<title>Service</title>`、レスポンシブな `<canvas>` 既定値、診断情報を漏らさず静かに停止する fail-closed `loader.js`、および任意の暗号化 `ui.enc`（AES-256-GCM）を出力します。

```bash
./judeccaFIR build examples/web_demo.jjs --target wasm32 --fir-shield --web-out dist_web
./judeccaFIR firl-trace-watermark --dump leaked.wasm --key-hex "$KEY" --user-tokens-file users.txt
```

> **正直な注意点（Tier 2）:** ローカル RAM 上で実行される WASM コードは、カスタムブラウザ／DevTools 解析ツールを用いる**正規ユーザー**によって依然ダンプされ得ます。128-bit Tardos 透かしは単独漏洩・2 人結託漏洩の双方に対する帰属追跡（`firl-trace-watermark` 整数 Z スコア `Z >= +3.80σ`）と即時失効を提供しますが、機密ロジックをブラウザ RAM に一切入れてはならない場合は、下記の **Tier 3（`--target wasm32 --fir-enclave` / `POST /rpc`）** を使用してください。

### `firl-web-serve` V5（ブラウザ向けストリーミング V5 & Tier 3 `POST /rpc` エンクレーブ）

`--fir-shield` と `firl-web-serve` V5 を組み合わせ、認証済み `/api/lease-proof` の背後で X25519 暗号化＋ユーザー別ライブ透かし入りの `FWM5` `.firwasm` モジュールを配信し、さらに任意で Tier 3 `.firsrv` v3 バンドルを `POST /rpc` でホストできます。

```bash
KEY="$(printf '%02x' $(seq 1 32))"
./judeccaFIR firl-web-serve \
  --bind 127.0.0.1:9444 \
  --key-hex "$KEY" \
  --origin https://app.example.com \
  --ttl 60 \
  --rate-limit 30
```

- **`--origin <origin>`**：厳格な CORS / `Origin` ヘッダ検証により未認可オリジンからのリース取得を拒否します。
- **`--ttl <seconds>`**：短命のリース有効期限を設定します。
- **`--rate-limit <req/min>`**：IP 単位のレート制限（HTTP `429` 応答）で自動取得を抑制します。
- **防御機能（`v1.2.7–v1.6.0`）**：HTTP/FIRL リクエストスマグリング（`Transfer-Encoding` および重複 `Content-Length`）を拒否し、**Slowloris 5 秒デッドライン**、サーバーシークレット付き **HMAC-SHA256** `/lease` 証明（`FIRL_PROOF_SECRET` / `--proof-secret` / 一時 CSPRNG。`v1.4.4` 以降は未認証証明を拒否、`v1.4.9` 以降は `/lease` の `"JUDECCA-WEB-LEASE-V3\0"` と `POST /rpc` の `"JUDECCA-WEB-RPC-V3\0"` をドメイン分離）、**OS CSPRNG IP 紐付けナンス**、ループバック上のプロキシ信頼を明示しない場合の偽装 `X-Forwarded-For` / `CF-Connecting-IP` 無視、**`user_id` 単位 RPC レート制限＋`v1.6.0` 適応型プローブロックアウト（`--enclave-probe-limit N`、既定 `32`/60 秒、固有引数スイープ時に HTTP `429`、通常反復呼び出し無影響）**、および定数時間比較 **`fir_ct_eq`** を強制します。
- **バックエンド証明エンドポイント（`v1.4.5` `--web-out` `loader.js`）**：旧 `proofMix` を削除し、`loader.js` は `/api/lease-proof`（`window.__JUDECCA_LEASE_PROOF_URL__` で上書き可能、`credentials: 'include'`）から署名済み証明（またはプロキシ経由リース）を取得します。`FIRL_PROOF_SECRET` は必ず認証済みバックエンドにのみ保持し、ブラウザ JS には**決して**埋め込まないでください。
- **リースプロキシ例（`v1.4.6`–`v1.6.0` `lease_proxy_example.py`）**：`--fir-lease` が設定されている場合（`--fir-shield` ビルドを含む）に生成されます。既定で `127.0.0.1:19460` にバインドし、Bearer／Cookie 認証を定数時間で検証します（不一致時は `401`）。`v1.4.8` からは `Origin` ヘッダーが必須（欠如・不一致時は `403`）となり、`SESSION_TOKENS` または `SESSION_TOKEN` + `ALLOWED_BIN_IDS` によるユーザーごとの明示的な `bin_id` 拘束も要求し、`v1.4.9` からは `ThreadingHTTPServer` で動作し、厳格な `3.0 s` 総時間デッドライン（分散スロードリップ枯渇対策）・`MAX_PER_IP = 4`・トークンごとの `:lease` / `:rpc` スコープ分離を強制します。公開ウェブルートからは**絶対に**配信しないでください。
- **Tier 3 — サーバー側 Web リモート・エンクレーブ（`--target wasm32 --fir-enclave` + `firl-web-serve` `POST /rpc`、`v1.4.10`–`v1.6.0`）**：デコイ `app.wasm`＋RPC `loader.js` を生成し、純粋な機密関数を `0600` `HMAC-SHA256` 署名付き `.firsrv` v3 バイトコードバンドル（`--enclave-sign-key-hex` / `FIRL_ENCLAVE_KEY_HEX`；自動生成鍵は `--print-key-unsafe` 未指定時 `--key-out <path>`（`0600`）必須；旧 v1 廃止、未署名 v2 は `--allow-unsigned-enclave` 未指定時は拒否；`FIR_ENCLAVE_FLAG_PUBLIC` 公開許可リストをビルド時 `--enclave-export <fn1,fn2>` で指定し、サーバー側 `--allow-fn <id>` で公開エクスポートとの積集合へさらに絞り込み可能、非公開関数へは広げない）へコンパイルし、`firl-web-serve` 上の **ゼロシステムコール・100 万命令フューエル制限サンドボックス** 内で実行します（**`user_id` 単位 RPC レート制限＋`v1.6.0` 適応型プローブロックアウト `--enclave-probe-limit N` 既定 `32`/60 秒、固有引数スイープ時に HTTP `429`** 付き）。クライアントには `"JUDECCA-WEB-RPC-V3\0"` セッション HMAC 認証済みの `POST /rpc` スタブのみが配信され、**機密関数のコードは 0 バイト**しかブラウザへ届きません。*（正直な注意点：適応型プローブロックアウトは短時間のオラクル収集を阻止しますが、単一の `u8` 引数のように極端に狭いドメインへの低速・分散ブラックボックス照会による露出そのものは消せないため、広い入力・コンテキストとレート制限を併用して設計してください。）*
- ネイティブの Tier 2 透かし入りストリーミング V5（`firl-serve` + `firl-keygen` + `firl-trace-watermark`）および Tier 3 `--fir-enclave` の詳細は [3 層セキュリティ・ストリーミング V5・エンクレーブ](FIR2-Shield-and-Server-Lease-ja) をご覧ください。

---

## 6. 純粋サンプルコード

### 例 A：純粋 `.jds` 数値演算モジュール（`examples/wasm_math.jds`）

Rust ゼロ・LLVM ゼロで `fib(20)` と決定論的ビットチェックサムを計算する純粋 `.jds` モジュールです。

```jds
// JUDECCA FIR - Pure .jds WebAssembly 1.0 Math Demo
// Computes Fibonacci(20) + deterministic bitwise checksum with zero Rust / zero LLVM.

fn fib(n: u64) -> u64 {
    if n <= 1 {
        return n;
    }
    let mut a: u64 = 0;
    let mut b: u64 = 1;
    let mut i: u64 = 2;
    while i <= n {
        let next: u64 = a + b;
        a = b;
        b = next;
        i = i + 1;
    }
    return b;
}

fn checksum(limit: u64) -> u64 {
    let mut acc: u64 = 0;
    let mut i: u64 = 1;
    while i <= limit {
        let term: u64 = (i * i) ^ (i << 3);
        acc = (acc + term) & 0xffff;
        i = i + 1;
    }
    return acc;
}

fn main() -> u64 {
    let f20: u64 = fib(20);
    let chk: u64 = checksum(16);
    let result: u64 = f20 * 1000 + chk;
    web_log(result);
    return result;
}
```

ビルド：

```bash
./judeccaFIR build examples/wasm_math.jds --target wasm32 -o wasm_math.wasm
```

### 例 B：サイレントデコイゲート付き純粋 `.jjs` Canvas 2D デモ（`examples/web_demo.jjs`）

`localhost` では JUDECCA エンブレムを描画し、未認可ドメインではエラーを出さず静かにデコイパターンを描画します。

```js
// JUDECCA FIR - Pure .jjs WebAssembly 1.0 Canvas 2D Demo with Silent Decoy Gate
// Authorized domain: "localhost" (FNV-1a 64-bit = 0xdb3f053403ad937a)
// On an unauthorized domain, silently renders a decoy pattern and returns a decoy code.

const AUTH_DOMAIN_HASH = 0xdb3f053403ad937a;

function draw_judecca_emblem(ox, oy) {
    // Crisp dark slate backdrop + geometric JUDECCA emblem bars
    web_clear(0x0b1020);

    // Outer frame
    web_rect(ox - 20, oy - 20, 440, 260, 0x131c31);
    web_rect(ox - 16, oy - 16, 432, 252, 0x0f172a);

    // Ascending cyan/gold accent blocks
    for (let i = 0; i < 8; i = i + 1) {
        let bx = ox + i * 50;
        let bh = 36 + i * 20;
        let by = oy + 200 - bh;
        let color = 0x38bdf8;
        if ((i & 1) == 1) {
            color = 0xf59e0b;
        }
        web_rect(bx, by, 34, bh, color);
    }

    // Center emblem crest ("J" + FIR seal bar)
    web_rect(ox + 150, oy + 24, 100, 14, 0xe2e8f0);
    web_rect(ox + 193, oy + 38, 14, 72, 0xe2e8f0);
    web_rect(ox + 158, oy + 96, 49, 14, 0xe2e8f0);
    web_rect(ox + 158, oy + 76, 14, 20, 0x22d3ee);
    return 1001;
}

function draw_decoy_pattern(ox, oy) {
    // Silent decoy: muted broken blocks, zero errors thrown
    web_clear(0x141414);
    for (let i = 0; i < 4; i = i + 1) {
        let bx = ox + i * 95;
        let by = oy + 60 + (i * 19);
        web_rect(bx, by, 48, 22, 0x3f3f46);
    }
    return 4040;
}

function main() {
    let ok = fir_decoy_guard(AUTH_DOMAIN_HASH);
    if (ok == 1) {
        let code = draw_judecca_emblem(200, 140);
        web_log(code);
        return code;
    } else {
        let decoy = draw_decoy_pattern(180, 160);
        web_log(decoy);
        return decoy;
    }
}
```

ビルド＆プレビュー：

```bash
./judeccaFIR build examples/web_demo.jjs --target wasm32 --web-out dist_web
python3 -m http.server -d dist_web 8080
```

---

## 関連ページ

- [はじめに (Getting Started)](Getting-Started-ja) — `judeccaFIR 1.6.0` のダウンロードと最初のプログラム実行
- [Judecca Variant Forge (`.jvar`)](Variant-Forge-ja) — カスタムワイヤ／コンテナ・マジック、非公開 VM トポロジ＆Mode B WASM 派生言語
- [Personal Forge (FIRF1)](Personal-Forge-ja) — ビルダー固有 256 ビット識別子とサイレントデコイ保護
- [3 層セキュリティ・ストリーミング V5・エンクレーブ](FIR2-Shield-and-Server-Lease-ja) — Tier 1 Poly-VM v4 + MBA v2、Tier 2 `FIR3` / 透かし入りストリーミング V5（`FBN5`/`FWM5`、`firl-trace-watermark`）、Tier 3 `--fir-enclave`
- [ツール・IDE・セルフホスティング](Tools-and-IDE-ja) — VS Code 拡張機能、`check --json`、`fmt`、Rust 0% セルフ再ビルド
