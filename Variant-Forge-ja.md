**日本語** · [English](Variant-Forge) · [한국어](Variant-Forge-ko)

# Judecca Variant Forge (`v1.6.0` — `.jvar` Mode A & Mode B)

**Judecca Variant Forge** は、オープンソースのコンパイラや保護ツールが抱えてきた**「無料の設計図」**という構造的弱点を解消します。公開ソースに固定された単一の VM ループ・ハッシュ関数・コンテナマジック・構文で全ユーザーのバイナリを生成する代わりに、Judecca FIR（`v1.5.0`+、`v1.5.1`–`v1.6.0` で高速化および境界強化）では各ユーザーが非公開の宣言的 **`.jvar` ブループリント**（`0600`）を作成し、2 つのモードから独自のツールチェーンを生成できます。

- **Mode A — ドロップイン `.jds` セキュリティ変種（`selfc build-standalone ... --variant`）**: 既存の `.jds`/`.jjs` ソースを 100% 互換のまま維持しつつ、コンパイラ・VM ディスパッチ・トポロジ・符号化代数・一方向ハッシュファミリ・バイトコード・フレーミング・ワイヤ／コンテナ・マジックを構造的に変換します（変種出力バイナリ内の `Judecca`/`FIR` 文字列は `0` 件）。
- **Mode B — 完全派生言語／方言生成（`spawn-variant`）**: 独自の言語名・拡張子・字句解析段階の方言キーワード・独立した自己再ビルド可能ソースツリー・スターターサンプル・コメント／文字列認識マイグレータを備えたスタンドアロン `B1 == B2` セルフホスティング派生コンパイラ（`libc.so.6` のみ依存）を一括生成します。

> [!IMPORTANT]
> **正直なセキュリティ位置づけ:** Variant Forge は公開ソース設計図による攻撃者の優位を取り除き、オープンソースのビルドを **クローズドソースのブラインド解析水準** まで引き上げます。一方で、**攻撃者の CPU 上でのローカル RAM 動的解析**および**極小ドメイン（8-bit、例：`u8 == 173`）総当たり**は物理的・暗号学的限界として残ります。漏洩元の帰属追跡には **Tier 2 128-bit Tardos 結託耐性電子透かし**（`firl-trace-watermark`）を、機密ロジックをクライアント RAM へ一切載せてはならない場合は **Tier 3 `--fir-enclave`** を併用してください。

---

## 1. 非公開ブループリント（`.jvar`、権限 `0600`）

`.jvar` ファイルは `0600` 権限で生成される**宣言的・シェル実行ゼロ・C コード注入ゼロの DSL** です。コンパイラはシェルを起動したり外部 C コードを貼り付けたりすることなく、`.jvar` の各項目を安全に解釈してコンパイル時の構造選択子と定数へ変換します。

```bash
./judeccaFIR variant-init my_secret.jvar \
  [--name <言語名>] \
  [--ext <.拡張子>] \
  [--dialect auto|none] \
  [--topology 0..3|auto] \
  [--hash 0..2|auto] \
  [--bc-framing 0..3|auto] \
  [--wrap-steps 4..8] \
  [--mix-rounds 2..8]
```

### `variant-init` パラメータ一覧

| フラグ | 指定値 | 役割 |
|---|---|---|
| `--name` | 例: `nova` | 派生コンパイラおよび言語名（Mode B） |
| `--ext` | 例: `.nv` | 派生ソースファイルの拡張子（Mode B） |
| `--dialect` | `auto` \| `none` | 非公開の字句解析キーワード対応表を生成（`auto`）または標準 `.jds` キーワードを維持（`none`） |
| `--topology` | `0..3` \| `auto` | **4 種の VM ディスパッチ・トポロジ**（`T0`–`T3`）を選択 |
| `--hash` | `0..2` \| `auto` | **3 種の暗号的一方向ハッシュファミリ**（`H0`–`H2`）を選択 |
| `--bc-framing` | `0..3` \| `auto` | **4 種のバイトコード・フレーミングモード**（`0..3`）を選択 |
| `--wrap-steps` | `4..8` | 合成する可逆符号化チェーン（`wrap_chain`）の段数 |
| `--mix-rounds` | `2..8` | 一方向ハッシュへ重ねるカスタム `.jvar` ミックスラウンド（`mix_chain`）回数 |

> [!CAUTION]
> **運用ガイドライン:** `my_secret.jvar`（`0600`）はオフラインまたはアクセス制限された CI シークレットに保管し、公開リポジトリへのコミットや生成済み変種コンパイラの公開は行わないでください。公式 `v1.6.0` リリースバイナリ（`B1 == B2` SHA-256 `308d6a18b7670c611a2732c0656a053ea65937593064537902556356441874a7`、Ed25519 `.sig` 検証対応）と同様、すべての変種コンパイラもご自身の `.jvar` に対して **`B1 == B2` 不動点再現性** を決定論的に検証します。

---

## 2. Mode A — ドロップイン `.jds` セキュリティ変種

既存の `.jds` / `.jjs` ソースを 1 行も書き換えずに、`.jvar` ブループリントから非公開のセキュリティ変種コンパイラをビルドします。

```bash
# 1) 非公開 0600 ブループリントを生成
./judeccaFIR variant-init my_secret.jvar \
  --topology auto --hash auto --bc-framing auto \
  --wrap-steps 6 --mix-rounds 4

# 2) ドロップイン型セキュリティ変種コンパイラをビルド（.jvar ごとに B1 == B2 を検証）
./judeccaFIR selfc build-standalone ./my_compiler --variant my_secret.jvar

# 3) 既存の .jds / .jjs プロジェクトをそのままコンパイル — 出力に Judecca/FIR 文字列ゼロ
./my_compiler build app.jds --fir -o app_protected
./my_compiler build examples/web_demo.jjs --target wasm32 --fir-shield --web-out dist_web
```

### Mode A & Mode B コンパイラに焼き込まれる構造変換

| サブシステム | Variant Forge 合成内容（`v1.6.0`） |
|---|---|
| **4 種の VM ディスパッチ・トポロジ（`--topology 0..3`）** | - **`T0`**: Computed-goto スレッドディスパッチ<br>- **`T1`**: 難読化アフィン `switch` ステートマシン<br>- **`T2`**: 2 段分割テーブル・スレッドディスパッチ<br>- **`T3`**: TOS レジスタキャッシュ型ハイブリッド VM<br>*4 種すべてがスーパーオペコード（`v1.5.1` の `MUL_IMM`・`ADD_IMM_S`・`MOD_IMM` および検証済み分岐レス二項高速パスを含む）・VM 内部符号化済み自己再帰・アウトオブラインのコールド `_fv_guard_*` を維持します。* |
| **4..8 段の合成符号化代数（`wrap_chain`）＋ `v1.5.1` 境界ラップ・ホット ALU** | **`rotl`**・**`rotr`**・**`add`**・**`xor`**・**`odd-mul`**・**`xorshift`**・**`bswap`**・**`half-feistel`** から 4〜8 段の全単射を合成し、**自動数学的逆変換**（`WRAP`/`UNWRAP`）を生成します。**`v1.5.1`**（既定 ON）では `wrap_chain` を**バイトコード定数・エントリ／リターン ABI・比較オペランド・関数間境界**に保ちつつ、ホットなスタック／ローカル ALU は準同型アフィン `E(v) = A*v + B`（**`_st[]`/`_loc[]` に平文ゼロ**）のまま演算して約 2.5× の変種ループ負荷を解消します。必要に応じて **`--wrap-every-op`** を指定すると、演算ごとの全 ALU ラップへ戻せます。 |
| **3 種の一方向ハッシュファミリ＋2..8 回のカスタムミックスラウンド（`mix_chain`）** | - **`H0`**: 64 ラウンド Custom-IV SHA-256（128-bit ダイジェスト）<br>- **`H1`**: 12 ラウンド Custom-IV BLAKE2s-256（128-bit ダイジェスト）<br>- **`H2`**: 20 ラウンド Custom-IV ChaCha/ARX Davies-Meyer（128-bit ダイジェスト）<br>**2..8 回のカスタム `.jvar` ミックスラウンド（`mix_chain`）**を重ね、**標準暗号定数を一切含めません**（標準 SHA-256 / BLAKE2s / ChaCha の IV やマジック文字列ゼロ）。 |
| **4 種のバイトコード・フレーミングモード（`bc_framing` `0..3`）** | 暗号化バイトコードのフレーミング構造を変化させ、標準 Judecca 向けパーサを即座に無効化します。 |
| **カスタムワイヤ／コンテナ・マジック＆ヘッダ順列（`hdr_perm` `0..5`）** | 公開の `FBN5` / `FWM5` / `FIR3` / `.j9` ドメイン識別子を `.jvar` 導出の独自ワイヤ／コンテナ・マジックおよび順列化ヘッダ配置（`hdr_perm` `0..5`）へ置換し、変種出力バイナリ内の **`Judecca`/`FIR` 文字列を `0` 件** にします。 |

---

## 3. Mode B — 完全派生言語／方言生成

同じ `.jvar` ブループリントから、完全に独立したセルフホスティング派生言語とコンパイラを生成します。

```bash
# スタンドアロン B1 == B2 派生言語を生成（例: 名前 "nova"、拡張子 ".nv"）
./judeccaFIR spawn-variant \
  --variant my_secret.jvar \
  --name nova \
  --ext .nv \
  --dialect auto \
  --out-dir ./nova-lang
```

### 生成されるディレクトリ構成（`./nova-lang/`）

| 出力パス | 内容 |
|---|---|
| `./nova-lang/nova` | スタンドアロン **`B1 == B2` セルフホスティング派生コンパイラ**（`libc.so.6` のみ依存、Rust 0%、コア LLVM 不使用） |
| `./nova-lang/src/` | 派生ツールチェーンを独立して改良・自己再ビルドできる**切り離し済みソースツリー** |
| `./nova-lang/hello.nv` | 生成した方言でそのまま動くスターターサンプル |
| `./nova-lang/nova migrate` | 内蔵の**コメント・文字列認識双方向マイグレータ** |

### 既存コードの移行と方言厳格モード

```bash
# 既存の .jds ソースを派生方言へ変換（コメントと文字列リテラルを安全に保持）
./nova-lang/nova migrate app.jds -o app.nv

# 必要に応じていつでも標準 .jds へ逆変換可能
./nova-lang/nova migrate app.nv -o app_roundtrip.jds --reverse

# 派生言語で実行および保護ビルド
./nova-lang/nova run ./nova-lang/hello.nv --function main --print-result
./nova-lang/nova build app.nv --fir -o app_nova_protected

# 任意：派生方言とあわせて標準 .jds 構文も受け入れる
./nova-lang/nova build legacy.jds --compat-jds --fir -o legacy_protected
```

- **字句解析段階のキーワード対応付け（既定 `strict_dialect = 1`）**: 既定では標準 `.jds` キーワードを拒否して混在ミスを防ぎます。標準 `.jds` ファイルも直接ビルドしたい場合は `--compat-jds` を指定してください。
- **全ツールチェーン＆`.jds` 表層構文の完全パリティ（`v1.6.0`）**: 方言の変換が正規 IR へのローワリング前の字句解析段階で完結するため、**すべてのバックエンド・開発ツール・`v1.5.2`–`v1.6.0` 表層言語機能（`runtime/fir_surface_desugar.c`：ファーストクラス `i64` / `libm` 不使用 `f64`、ゼロオーバーヘッド SROA `struct`/`impl`、`enum`/`match`、`N <= 64` スカラー SROA＋`65..65,536` 大型固定長配列、組み込み `bytes_*_u16`、マルチファイル `import "rel/path.jds";`＆>65KB チャンク正規化、短絡評価 `&&`/`||`、`assert(cond)`、型認識 `print`、厳密な `file:line:col` / `E3001` / `E3002` および `security-audit` `W4001`/`E4001` 診断）が派生言語のまま動作します** — ネイティブ ELF64、実クロスコンパイル（`windows-x86_64`・`aarch64-linux`）、Poly-VM（`T0`–`T3`＋`--anti-step`）、WebAssembly（`wasm32`）、内蔵 Ed25519 署名（`sig-keygen`/`sig-sign`/`sig-verify`）、Tier 2 128-bit Tardos ストリーミング（独自マジック付き `FBN5`/`FWM5`）、Tier 3 リモート・エンクレーブ（`--fir-enclave`＋`--enclave-probe-limit`）、OpenGL 3D & Vulkan 3D、LSP 3.17（`nova lsp`）、対話型 TUI ウィザード（`nova`）、ネイティブ Studio GUI（`nova gui`）。

---

## 4. `v1.5.1`–`v1.6.0` パフォーマンス制御・選択的関数仮想化＆境界強化

すべての Variant Forge コンパイラ（Mode A / Mode B）および標準 `judeccaFIR 1.6.0` は、以下の高速化・選択的保護・境界強化オプションを備え、それぞれの速度とセキュリティのトレードオフを正直に明示しています。

| 機能 / フラグ | 既定 | 仕組み | 正直な速度 vs. セキュリティのトレードオフ |
|---|---|---|---|
| **境界ラップ準同型ホット ALU** ＋ **`--wrap-every-op`** | 境界ラップ **ON**（`--wrap-every-op` オプトイン） | 4..8 段の `wrap_chain` をバイトコード定数・エントリ／リターン ABI・比較オペランド・関数間境界に維持しつつ、ホットなスタック／ローカル ALU は準同型アフィン `E(v) = A*v + B`（**`_st[]`/`_loc[]` に平文ゼロ**）に保ちます。 | `_st[]`/`_loc[]` へ平文を一切露出せず約 2.5× の変種ループ負荷を解消します。ホットな内部ループ ALU が演算ごとの `wrap_chain` ではなく準同型アフィン `E(v)` で動作するため、ループ速度よりも全 ALU ラップを優先する場合は `--wrap-every-op` を指定してください。 |
| **算術スーパーオペコード融合（`MUL_IMM`・`ADD_IMM_S`・`MOD_IMM`）＆ 検証済み分岐レス二項高速パス** | **常時 ON** | 乱択 ISA 内で即値算術パターンを融合し、検証済み分岐レス高速パスで二項演算を処理します。 | **セキュリティ低下ゼロ**で算術ループのディスパッチ回数を削減します。 |
| **エフェメラル事前デコード直接スレッド VM（`--vm-fast` / `FIR_VM_FAST=1`）＋ `v1.5.2` 保護下リーフヘルパー・インライン展開＆封印鍵スケジュールキャッシュ** | オプトイン（既定 `OFF`） | ループ・再帰関数のバイトコードをトップレベル突入時に 1 度だけスタック局所テーブルへ復号し、暗号化即値 `E(c)` とマスク済みハンドラ・ディスパッチで実行、終了時に `memzero` で消去しつつ `_fv_owh128` とコールド直接 syscall `_fv_guard_*` を維持します。**`v1.5.2`** では小さな純粋保護ヘルパー関数を暗号化 Poly-VM バイトコード内の保護呼び出し元へ自動融合し、呼び出し `#0` で関数別アフィン鍵を封印キャッシュします。 | **ヘルパー関数を除外したり保護を弱めたりせず**、ループ・再帰および固定小数点マンデルブロ集合のようなヘルパー多用ワークロードをフル `--fir --vm-fast` で大幅に高速化します。**トレードオフ：** 定数は暗号化 `E(c)` のまま、インライン化されたヘルパーも暗号化 Poly-VM バイトコード内に留まりハンドラポインタもマスク＆終了時消去されますが、関数実行中はスタック上に一時的な事前デコード・フレームが存在します。命令フェッチごとの逐次復号を優先する場合はオフのままにし、機密コードをクライアント RAM に載せてはならない場合は Tier 3 `--fir-enclave` を使用してください。 |
| **選択的関数仮想化（`--fir-only <fn1,fn2,...>` & `--fir-exclude <fn1,fn2,...>`）** | 既定で全関数を保護 | 重い計算・描画ループを素のネイティブ C 速度で動かしつつ、指定した機密・ライセンス・アンチチート関数だけを同一バイナリ内で完全 Poly-VM＋Variant Forge に収容します。存在しない関数名をエラーにする**厳格なタイポ拒否**と**空シールド防止**を備えます。 | 非機密ホットループで 1× ネイティブ速度を保ちながら機密関数にフル変種保護を適用できます。**トレードオフ：** 除外された関数は通常のネイティブ機械語でコンパイルされるため、非機密ホットループのみを除外し、すべての機密・ライセンス・アンチチートロジックは保護対象に含めてください。 |
| **境界強化ツール（`security-audit` / `--strict-secret-entropy` & `--anti-step` / `FIR_ANTI_STEP=1`、`v1.6.0`）** | `security-audit` オンデマンド / `--strict-secret-entropy`・`--anti-step` オプトイン | `security-audit` と `--strict-secret-entropy` は Tier 1 ビルドの `<= 16-bit` 低エントロピー機密比較（`W4001`/`E4001`）を事前検出・拒否します。`--anti-step` はコールド `_fv_guard_*` へ単調クロック検査（Linux 直接 syscall `228` / Win32 `QPC`、`> 250 ms`）を追加しシングルステップ・重量エミュレーション時に `g_fir_ok_seal` を静かに汚染します。 | 通常実行の負荷はほぼゼロで動的ステップ解析と低エントロピー設計ミスへの防御を強化します。**正直な限界：** クロック仮想化や攻撃者 CPU 上のローカル RAM 物理法則、極小ドメインのオフライン総当たり計算そのものは覆せません。 |

```bash
# 既定の v1.6.0 変種ビルド（境界ラップ・ホット ALU＋算術スーパーオペコード ON）
./my_compiler build app.jds --fir -o app_fast_variant

# v1.6.0 境界強化：低エントロピー機密拒否＋タイミング異常アンチステップ
./my_compiler security-audit app.jds
./my_compiler build app.jds --fir --strict-secret-entropy --anti-step -o app_guarded

# オプトイン厳格モード：すべての算術 ALU 演算ごとに 4..8 段 wrap_chain を復元
./my_compiler build app.jds --fir --wrap-every-op -o app_wrap_every_op

# オプトイン --vm-fast（または FIR_VM_FAST=1）：エフェメラル事前デコード直接スレッド VM＋保護下リーフヘルパー・インライン展開＆呼び出し #0 封印鍵スケジュールキャッシュ
./my_compiler build app.jds --fir --vm-fast -o app_vm_fast

# 選択的仮想化：機密関数は完全 Poly-VM＋Variant Forge、ホットループは素のネイティブ C 速度
./my_compiler build app.jds --fir --fir-only check_license,verify_key -o app_selective
./my_compiler build app.jds --fir --fir-exclude render_frame,physics_step -o app_fast_render
```

---

## 5. 正直な脅威モデル比較

Judecca FIR は攻撃者 CPU 上で動くオフラインコードが数学的に解読不能であるとは主張しません。以下の比較表をもとに、脅威モデルに合った層を組み合わせてください。

| 保護レイヤー | 変化・防御できる対象 | 正直な残存限界 |
|---|---|---|
| **標準オープンソース Judecca（`v1.6.0`）** | 再現可能な公式リリース（`B1 == B2` SHA-256 `308d6a18b7670c611a2732c0656a053ea65937593064537902556356441874a7`、Ed25519 `.sig` 署名）；Poly-VM v4 + MBA v2 + `_fv_owh128` 128-bit 一方向定数比較＋算術・制御スーパーオペコード＋検証済み分岐レス二項高速パス＋直接システムコール＋任意 `--vm-fast` / `--fir-only` / `--fir-exclude`＋`v1.6.0` `security-audit` / `--anti-step`。単純な逆アセンブルや高エントロピー 64-bit 定数の代数・SMT 逆算を遮断。 | **公開「無料設計図」**：攻撃者が公開 VM ループ・ワイヤマジック（`FBN5`/`FWM5`/`FIR3`）・ハッシュ構造を読んで汎用解析ツールを作成できる。ローカル RAM 動的解析や 8-bit 極小ドメイン総当たりも可能（`--vm-fast` や除外関数には上記のトレードオフが適用）。 |
| **`--forge-seed` 手続き的合成** | シード別 4 段 `WRAP`/`UNWRAP` スタックラッパー、`_fv_owh128` 独自 IV＆マスク済みラウンド定数（`synth=W4H128`）、シード別スーパーオペコード配置、ストリーム／MBA／シール／アンチデバッグ／WASM 変種、および `.j9` コンパイラ・ドメイン結合を焼き込み。公開ソース由来の固定テンプレートスクリプトを無効化。 | VM ディスパッチ・トポロジ、ハッシュファミリ（SHA-256）、公開コンテナマジックは単一骨格を共有する。ローカル RAM 動的解析や 8-bit 総当たりは依然可能。 |
| **Variant Forge（`.jvar` Mode A & Mode B、`v1.5.0`–`v1.6.0`）** | **オープンソースの「無料設計図」弱点を解消**：非公開 VM ディスパッチ・トポロジ（`T0`–`T3`）、4..8 段の合成符号化代数（`wrap_chain`、既定の境界ラップで約 2.5× の変種ループ負荷を解消、`--wrap-every-op` で全 ALU ラップも選択可）、3 種の一方向ハッシュファミリ（`H0`–`H2`）＋2..8 回のカスタムミックスラウンド（`mix_chain`、標準暗号定数ゼロ）、4 種のバイトコード・フレーミング、カスタムワイヤ／コンテナ・マジック＋`hdr_perm` `0..5`（出力バイナリ内 `Judecca`/`FIR` 文字列 `0` 件）、任意の Mode B 独自言語方言＋`v1.6.0` `security-audit` / `--anti-step`。**オープンソースをクローズドソースのブラインド解析水準へ引き上げ。** | **物理的・暗号学的限界は残る**：ローカル CPU／OS を掌握する攻撃者は十分な時間と計算資源があればブラックボックスまたはローカル RAM 動的解析を実施でき、極小ドメイン（8-bit、例：`u8 == 173`）の比較は情報理論上 256 通りで総当たり可能。 |
| **Tier 2 — 透かし入りストリーミング V5（`--fir-lease` / WASM `--fir-shield`）** | **クライアントファイル内の復号鍵 `0` バイト**（`K_bin` はサーバー外へ出ない・エフェメラル X25519・`bin_id` 拘束で即時失効可能な `FIR_USER_TOKEN`）。**128-bit Tardos 結託耐性電子透かし**（`firl-trace-watermark`、`Z >= +3.80σ`、`libm` 不使用、無実ユーザーへの誤告発ゼロ）が単独漏洩および 2 人結託漏洩を特定して即時失効。`.jvar` カスタムマジックにも対応。 | カスタムカーネル／`ptrace`／ブラウザフックを用いる正規ユーザーはローカル RAM 上の実行コードをダンプ可能 — Tier 2 はフォレンジック帰属追跡＋即時失効＋Poly-VM による解析コスト引き上げを提供。 |
| **Tier 3 — サーバー側リモート・エンクレーブ（`--fir-enclave`）** | **機密関数 `0` バイト**しかクライアントバイナリ／ブラウザ RAM に存在しない。純粋な機密ロジックはサーバー上のゼロシステムコール・100 万命令フューエル制限サンドボックス（`0600` 署名付き `.firsrv` v3）で、`FIR_ENCLAVE_FLAG_PUBLIC` 許可リスト・アカウント単位 RPC レート制限および `v1.6.0` 適応型プローブロックアウト（`--enclave-probe-limit N`、既定 `32`/60 秒、固有引数スイープ時に `ERR_PROBE_LOCKOUT` / HTTP `429`）のもとで実行。 | 短時間のオラクル収集は阻止できるが、入力空間が極端に狭い関数（例：単一の `u8` 引数）への低速・分散ブラックボックス照会による露出そのものは数学的に残るため、広い入力・コンテキストとレート制限を併用して API を設計すること。 |

---

## 関連ページ

- [ホーム](Home)
- [Personal Forge (FIRF1)](Personal-Forge-ja) — 軽量 `--forge-seed` 合成と二層 `.j9` 封印
- [3 層セキュリティ・ストリーミング V5・エンクレーブ](FIR2-Shield-and-Server-Lease-ja) — Tier 1 / Tier 2 / Tier 3 全体アーキテクチャと Tardos 漏洩追跡
- [はじめに](Getting-Started-ja) — `v1.6.0` ダウンロード、60 秒クイックスタート＆全 CLI リファレンス
- [ツール・IDE・セルフホスティング](Tools-and-IDE-ja) — `B1 == B2` 自己再ビルド、ネイティブ Studio & LSP 3.17
- [トラブルシューティング & FAQ](Troubleshooting-and-FAQ-ja) — よくあるエラー解決とセキュリティ層選択ガイド
