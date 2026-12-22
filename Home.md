**日本語** · [English](Home-en) · [한국어](Home-ko)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-light.svg" />
    <img alt="Judecca FIR" src="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" width="320" />
  </picture>
</p>

# Judecca FIR Wiki へようこそ (`v1.5.2`)

**Judecca FIR** は MIT ライセンスの **Rust 0% セルフホスティング・システムプログラミング言語**です（`--forge-seed`・`--variant` なしの公式スタンドアロン・リリースバイナリは公開再現検証のため全ユーザーで 100% ビット同一、20 個の `.jud` モジュール／`865` 関数、`B1 == B2` SHA-256 `7d9c9f601aa740a3cba10706db2c610c33e006ef903ebb6abebc18e406231087`、`libc.so.6` のみ依存、**コンパイラコアは LLVM 不使用** — さらに **Judecca Variant Forge（`.jvar`）** と `--forge-seed` による手続き的コンパイラ合成にも対応し、ブループリント／シード別 `B1 == B2` も検証します）。*（ネイティブ Linux の `--fir` および `--with-stdlib` ビルドは一時 C（`0600`）へローワリングし、システムの `cc` でコンパイルします。）*

相互変換可能な 5 種類の表層構文、完成度の高い **`v1.5.2` `.jds` 表層言語＆厳密診断**（ゼロオーバーヘッド SROA `struct`/`impl`、`enum`/`match`、固定長配列 `N <= 64`＋組み込み `bytes_*_u16`、短絡評価 `&&`/`||`、`assert(cond)`、型認識 `print`、`file:line:col`・`E3001`・`E3002`）、**Variant Forge（`.jvar` Mode A ドロップインセキュリティ変種 & Mode B 完全派生言語生成）**、**`v1.5.1`–`v1.5.2` Poly-VM パフォーマンス・エンジン＆選択的関数仮想化**（境界ラップ準同型ホット ALU＋`--wrap-every-op`、常時 ON の算術スーパーオペコード `MUL_IMM`/`ADD_IMM_S`/`MOD_IMM`＆分岐レス高速パス、オプトイン `--vm-fast` 事前デコード直接スレッド VM＋`v1.5.2` 保護下リーフヘルパー・インライン展開＆呼び出し `#0` 封印鍵スケジュールキャッシュ、および `--fir-only`/`--fir-exclude`）、256-bit `--seed` による固有化＆`--forge-seed` 構造固有コンパイラ鍛造（**Personal Forge**）、3 段階の正直なセキュリティ・アーキテクチャ（**Tier 1 オフライン強化 Poly-VM v4 + MBA v2 + `_fv_owh128` 一方向定数比較・Tier 2 鍵埋め込みゼロの `FIR3` / 透かし入りエフェメラル・ストリーミング V5（`FBN5` Poly-VM PIC / `FWM5` X25519 WASM、128-bit Tardos 結託耐性電子透かし＆`firl-trace-watermark`）・Tier 3 ネイティブ＆WASM `--fir-enclave` RPC + オフライン／Discord 2FA**）、実行検証済みの **Linux x86-64**・**WebAssembly 1.0** ターゲット（および Windows x86-64 / Linux ARM64 / macOS ARM64 向けの実験的・スタブのコンテナ出力、`--allow-experimental-stub` が必要）、内蔵の **ネイティブ・コンパイラ Studio（`judeccaFIR gui`）** と **対話型ターミナルウィザード（`judeccaFIR`）**、さらに **パッケージマネージャ（`styx`）** とネイティブ標準ライブラリ（動的 FFI・OpenGL 3D・動的 Vulkan 1.x・並行処理・JSON・HTTPS・60 FPS GUI）を単一バイナリに統合しています。

> [!NOTE]
> **名前の由来**
> - **JUDECCA（`IX`, `.j9`）**: ダンテ『神曲』地獄篇の第 9 圏（最深部）に由来します。*Malbolge* の着想元である *Malebolge* の直下に位置します。
> - **FIR**: 正式には **Forge-Isolated Release**。非公式には **F\*ck Illegal Reversers**。

> [!TIP]
> **`v1.5.2` の新機能（`.jds` 表層言語の完全化・厳密な意味診断＆ `--vm-fast` 保護下リーフヘルパー・インライン展開）**: (1) **`.jds` 表層言語の完全化（`runtime/fir_surface_desugar.c`）**：ゼロオーバーヘッド SROA による `struct`/`impl` メソッド（`self`・フィールド参照／書き換え・末尾カンマ；`word u64`＆`word u8`・ネイティブ・`--fir`・`--vm-fast`・Variant Forge 対応）、`enum`（`S::B`＆`S.B`）＆ `match`（式・文、`_`、`|`、末尾カンマ、単一評価 scrutinee）、スタック展開の境界安全な固定長配列（`[0; 8]`、`[1, 2, 3, 4]`、`a[i]`、`a[i] = v`、`a.len()`、最大 `N <= 64`）＋ `--with-stdlib` 不要の組み込み動的バッファ `bytes_new_u16` / `bytes_get_u16` / `bytes_set_u16` / `bytes_len_u16`、真の短絡評価 `&&`/`||`、`assert(cond)`（偽時に失敗行を `stderr` 出力して非ゼロ終了；ネイティブ＆`--fir`）、型認識 `print(...)`（`print("hello")` は文字列 `hello`、`print(n)` は整数を出力）、および符号なしラップアラウンド `word u64`/`word u8` と安全な 0 除算（`7 / 0 == 0`）を明文化しました；(2) **厳密な意味診断（`check` + `build` + `run`）**：正確な `file:line:col` 構文エラー位置（従来の汎用 `1:1: surface normalization failed` を置換）、厳密な呼び出し引数個数チェック（`E3001`）、および C コード生成前の `check` 段階での静的スコープ未定義変数チェック（`E3002`）を導入しました；(3) **`--vm-fast` 保護下リーフヘルパー・インライン展開＆封印鍵スケジュールキャッシュ**：小さな純粋保護ヘルパー関数を暗号化 Poly-VM バイトコード内の保護呼び出し元へ自動融合し、呼び出し `#0` で関数別アフィン鍵を封印キャッシュすることで、関数を除外したり保護を弱めたりせずに固定小数点マンデルブロ集合のようなヘルパー多用ワークロードを大幅に高速化します。詳細は **[JDS 言語リファレンス](JDS-Language-Reference-ja)**・**[3 層セキュリティ・ストリーミング V5・エンクレーブ](FIR2-Shield-and-Server-Lease-ja)**・**[Judecca Variant Forge](Variant-Forge-ja)** をご覧ください。
>
> **`v1.5.1` での改善（Poly-VM＆変種パフォーマンス・エンジン ＋ 選択的関数仮想化）**: 速度とセキュリティのトレードオフを正直に明示した 4 つの高速化＆選択的保護機能を追加しました。(1) **境界ラップ準同型ホット ALU（既定 ON）＋ `--wrap-every-op`（オプトイン厳格モード）**は、Variant Forge の 4..8 段 `wrap_chain` をバイトコード定数・エントリ／リターン ABI・比較オペランド・関数間境界に維持しつつ、ホットなスタック／ローカル ALU は準同型アフィン `E(v) = A*v + B`（**`_st[]`/`_loc[]` に平文ゼロ**）のまま演算して約 2.5× の変種ループ負荷を解消します（`--wrap-every-op` で全 ALU ラップに戻せます）；(2) **エフェメラル事前デコード直接スレッド VM（`--vm-fast` / `FIR_VM_FAST=1`）**は、ループ・再帰関数のバイトコードをトップレベル突入時に 1 度だけスタック局所テーブルへ復号し、暗号化即値 `E(c)` とマスク済みハンドラ・ディスパッチで実行、終了時に `memzero` で消去しつつ `_fv_owh128` とコールド直接 syscall `_fv_guard_*` を維持します*（正直なトレードオフ：定数は暗号化 `E(c)` のまま維持されハンドラポインタもマスク＆終了時消去されますが、関数実行中はスタック上に一時的な事前デコード・フレームが存在します）*；(3) **算術スーパーオペコード融合（`MUL_IMM`・`ADD_IMM_S`・`MOD_IMM`）＆ 検証済み分岐レス二項高速パス（常時 ON）**は、**セキュリティ低下ゼロ**で算術ループのディスパッチ回数を削減します；(4) **選択的関数仮想化（`--fir-only <fn1,fn2,...>` & `--fir-exclude <fn1,fn2,...>`）**は、重い計算・描画ループを素のネイティブ C 速度で動かしながら、指定した機密・ライセンス・アンチチート関数だけを同一バイナリ内で完全 Poly-VM＋Variant Forge に収容し、厳格なタイポ拒否と空シールド防止を内蔵します*（正直なトレードオフ：除外された関数は通常のネイティブ機械語でコンパイルされます）*。詳細は **[3 層セキュリティ・ストリーミング V5・エンクレーブ](FIR2-Shield-and-Server-Lease-ja)** および **[Judecca Variant Forge](Variant-Forge-ja)** をご覧ください。
>
> **`v1.5.0` での強化（Judecca Variant Forge — `.jvar` Mode A セキュリティ変種 & Mode B 完全派生言語生成）**: 各ユーザーが非公開 `0600` の宣言的 `.jvar` ブループリント（`variant-init`、シェル実行ゼロ・C コード注入ゼロ）から独自のコンパイラ／VM／派生言語を生成できるようにし、オープンソース特有の「無料設計図」の弱点を解消して **クローズドソースのブラインド解析水準** へ引き上げます（ご自身の `.jvar` に対する `B1 == B2` 不動点再現性も維持）：(1) **Mode A（`selfc build-standalone ./my_compiler --variant my_secret.jvar`）** は既存の `.jds`/`.jjs` ソースを 100% 互換のまま保ちつつ、**4 種の VM ディスパッチ・トポロジ**（`T0` computed-goto、`T1` 難読化アフィン switch ステートマシン、`T2` 2 段分割テーブル・スレッドディスパッチ、`T3` TOS レジスタキャッシュ型ハイブリッド VM — すべてスーパーオペコード・VM 内部符号化済み自己再帰・コールド `_fv_guard_*` を維持）、**4..8 段の合成符号化代数**（`wrap_chain`：`rotl`、`rotr`、`add`、`xor`、`odd-mul`、`xorshift`、`bswap`、`half-feistel` と自動数学的逆変換）、**3 種の暗号的一方向ハッシュファミリ＋2..8 回のカスタム `.jvar` ミックスラウンド**（`H0` 64 ラウンド Custom-IV SHA-256、`H1` 12 ラウンド Custom-IV BLAKE2s-256、`H2` 20 ラウンド Custom-IV ChaCha/ARX Davies-Meyer — 128-bit ダイジェスト、標準暗号定数ゼロ）、**4 種のバイトコード・フレーミングモード（`bc_framing` `0..3`）**、および `FBN5`/`FWM5`/`FIR3`/`.j9` ドメインを置換する **カスタムワイヤ／コンテナ・マジック＋ヘッダフィールド順列（`hdr_perm` `0..5`）** を焼き込み、変種出力バイナリ内の `Judecca`/`FIR` 文字列を **`0` 件** にします；(2) **Mode B（`spawn-variant --variant my_secret.jvar --name nova --ext .nv --dialect auto --out-dir ./nova-lang`）** はスタンドアロン `B1 == B2` セルフホスティング派生コンパイラ（`libc.so.6` のみ依存）＋切り離し済み `src/` ソースツリー＋スターターサンプル（`hello.nv`）＋コメント・文字列認識双方向マイグレータ（`nova migrate app.jds -o app.nv [--reverse]`）を生成し、字句解析段階のキーワード対応付け（`strict_dialect = 1` 既定、`--compat-jds` 任意許可）によりネイティブ・Poly-VM・WASM・Tier 2 Tardos ストリーミング・Tier 3 エンクレーブ・OpenGL/Vulkan・LSP・TUI・ネイティブ Studio GUI をすべて派生言語のまま動作させます。*（正直な注意点：攻撃者 CPU 上でのローカル RAM 動的解析や 8-bit 極小ドメイン総当たりは物理的・暗号学的限界として残るため、要件に応じて Tier 2 Tardos 透かしおよび Tier 3 `--fir-enclave` を併用してください。）* 詳細は **[Judecca Variant Forge](Variant-Forge-ja)** をご覧ください。
>
> **`v1.4.16` での強化（暗号的一方向定数比較 `_fv_owh128` ＆ 128-bit Tardos 結託耐性電子透かし）**: (1) **真の一方向 128-bit カスタム IV SHA-256 定数比較（`_fv_owh128`）**は `v1.4.15` の段階的に逆算可能な 6 ラウンド全単射を **64 ラウンド Davies-Meyer カスタム IV SHA-256 一方向ハッシュ** へ置換します（128-bit ダイジェスト、サイト固有ソルト、マスク済みラウンド定数、`--forge-seed` 合成カスタム IV — 標準 SHA-256 シグネチャゼロ；鍛造コンパイラの `--version` タグを `synth=W4H128` へ更新）。逆コンパイル済み C からでも高エントロピー 64-bit 定数を代数計算や SMT ソルバで逆算できず（`2^64` 総当たりが必要、衝突確率 `2^-128`）、ループ／再帰ベンチマークの速度低下は **`0%`** です*（正直な注意点：`u8 == 173` のような極小 8-bit 入力は情報理論上 256 通りで総当たり可能です）*；(2) **128-bit Tardos 結託耐性フィンガープリント（`FBN5` ネイティブ & `FWM5` Web）＋ Z スコア告発器（`firl-trace-watermark`）**はネイティブ `FBN5` の暗号化 Poly-VM バイトコード内（識別不能な二重オペコード変種 `ADD`/`ADD_B`、`XOR`/`XOR_B`、`SUB`/`SUB_B`）および Web `FWM5` WASM 内（128 か所のライブ秘密ペア）に **128 か所の二値 Tardos フィンガープリント** を埋め込みます。2 名の結託顧客（Alice＋Bob）がコピーを比較して異なるバイトをすべて消去・撹乱しても、実行可能性を保つ限り約 64 か所の一致位置が生存し、`firl-trace-watermark` が整数 Z スコア（`Z >= +3.80σ`、`libm` 不使用、無実ユーザーへの誤告発ゼロ）で結託者双方を特定します。詳細は [Personal Forge (FIRF1)](Personal-Forge-ja) および [3 層セキュリティ・ストリーミング V5・エンクレーブ](FIR2-Shield-and-Server-Lease-ja) をご覧ください。
>
> **`v1.4.15` での改善（手続き的コンパイラ合成・6 ラウンド非線形全単射定数比較＆スーパーオペコード融合）**: (1) **手続き的パイプライン合成（`--forge-seed`）**は固定 4 通り `F0..F3` 切替を置き換え、6 種の全単射プリミティブ（`rotl`、`xor`、`add`、自己逆元 `x^=(x>>S)`、`bswap64`、厳密逆元付き奇数 `mul`）から合成する **4 段可逆スタックラッパー（`WRAP`/`UNWRAP`）**、**6 ラウンド非線形全単射**、および **シード別に変化するスーパーオペコードマスク＆オペランド配置** をコンパイル時に合成し、公開ソース由来の固定テンプレート解析スクリプトを無効化します；(2) **6 ラウンド非線形全単射定数比較（`FPVM_BIJ_EQ`/`NE`）**はサイト固有ソルト付きの衝突ゼロ保証 64-bit 全単射で `x == CONST` / `x != CONST` を `P_site(x) == P_site(CONST)` へ変換（`v1.4.16` で `_fv_owh128` へ置換）；(3) **スーパーオペコード融合**は 64 スロット乱択 ISA（Tier 1 および Tier 2 PIC）内でホットパターン（`loc = loc + 1`、`loc +/- CONST`、`if loc <= CONST`、`while loc_a < loc_b`）を融合し、ループ・再帰の VM ディスパッチ負荷を削減しつつ `--forge-seed` ごとにオペランド配置を変化させます。詳細は [Personal Forge (FIRF1)](Personal-Forge-ja) および [3 層セキュリティ・ストリーミング V5・エンクレーブ](FIR2-Shield-and-Server-Lease-ja) をご覧ください。
>
> **`v1.4.14` での改善（VM 内部の符号化済み自己再帰）**: 自己再帰する Poly-VM v4 関数を深さ `64` まで準同型符号化済みの内部コールフレーム・スタック（`_fr_pc`、`_fr_loc`、`_fr_lp`）で VM 内部に直接実行し、再帰境界をまたぐ C-ABI 呼び出し／再突入オーバーヘッド、呼び出しごとの鍵再構築、および引数・戻り値の平文復号を排除しました（再帰引数と中間戻り値を端から端まで準同型 `E(v)` 形式のまま維持）。内部呼び出し `16,384` 回ごとの VM 内 `_fv_guard_*` 定期チェック（検知時は `g_fir_ok_seal` と稼働中 `_A`/`_B` の双方を汚染）、終了時のフレーム消去、および深さ `>= 64` での通常 C コールスタックへの透過的なフォールバックを備えます。詳細は [3 層セキュリティ・ストリーミング V5・エンクレーブ](FIR2-Shield-and-Server-Lease-ja) をご覧ください。
>
> **`v1.4.13` での改善（再帰 Poly-VM v4 パフォーマンス修正）**: 関数ごとの直接システムコール `TracerPid`＋`FNV-1a-64` バイトコード整合性検証をアウトオブラインのコールドガード（`_fv_guard_*`）へ分離し、呼び出し `#0` で無条件実行・以降は `4,096` 回ごとにサンプリング実行（検知時は `g_fir_ok_seal` を恒久的に汚染）するよう改善しました。あわせてループ認識型キーストリーム評価を導入し、ループを持たない直線・再帰関数（`!has_loop`）では呼び出しごとの 264 B `_kp` 再構築・消去や未使用 `_lrem` スタックフレームなしでオンザフライ復号します。ループスループットを一切落とさず呼び出し `#0`＋定期的なアンチデバッグ／整合性保護を保ったまま、再帰呼び出し時のシステムコール・ボトルネックを解消しました（`--fir --shield=max` 下での `fib(34)` が数分から数ミリ秒で完了）。詳細は [3 層セキュリティ・ストリーミング V5・エンクレーブ](FIR2-Shield-and-Server-Lease-ja) をご覧ください。
>
> **`v1.4.12` での強化（`--forge-seed` ユーザー別構造固有コンパイラ）**: `--forge-seed` なしでビルドされた公式リリースバイナリは公開 SHA-256 再現検証のため **100% ビット同一（`B1 == B2`）** を維持します。`judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed <64-hex|auto> [--key-out <path>]` で自分専用のプライベートコンパイラを鍛造すると、シード別 `B1 == B2` 不動点再現性を検証しつつ構造プロファイルが `my_judeccaFIR` へ焼き込まれます（`v1.4.15`–`v1.4.16` で 4 段スタックラッパー・`_fv_owh128` 128-bit カスタム IV SHA-256 の独自 IV／マスク済みラウンド定数・シード別スーパーオペコード配置の手続き的合成へ進化；ストリーム／MBA／シール／アンチデバッグ／WASM ファミリおよび `.j9` コンパイラ・ドメイン結合も維持）。`--version` に非秘密の公開 Forge フィンガープリント（`judeccaFIR 1.5.2 (forge=<8-hex>, synth=W4H128, ...)`）を表示し、`--forge-seed auto` は既定で `--key-out <path>`（`0600`）が必須です（`--print-key-unsafe` オプトイン）。`my_judeccaFIR` は **非公開ビルドツール** として扱い公開しないでください。詳細は [Personal Forge (FIRF1)](Personal-Forge-ja) をご覧ください。

## コンパイル＆保護パイプライン

```mermaid
flowchart LR
    S["ソース (.jds / .jjs / .jai / .jud / .j9 / 派生言語)"] --> F["Personal Forge & Variant Forge (.jvar)"]
    F --> T["2FA ゲート (オフライン TOTP / Discord)"]
    T --> SH["3 層セキュリティ (Poly-VM v4 T0–T3 · 選択的仮想化 · Stream V5 · Enclave)"]
    SH --> OUT["検証済み: Linux x64 · WASM32<br/>実験的スタブ: PE64 · ARM64 Linux/macOS"]
```

## `v1.5.2` クイック一覧

| 機能 | 起動コマンド | 特徴 |
|---|---|---|
| **`.jds` 完全表層構文＆厳密診断（`v1.5.2`）** | `check` / `build` / `run` | SROA `struct`/`impl`、`enum`/`match`（`S::B`・`S.B`・`|`・`_`）、固定長配列 `N <= 64`＋組み込み `bytes_*_u16`、短絡 `&&`/`||`、`assert(cond)`、型認識 `print`、正確な `file:line:col`・`E3001`・`E3002` |
| **選択的仮想化 & VM 高速化（`v1.5.1`–`v1.5.2`）** | `--fir-only` / `--fir-exclude` / `--vm-fast` / `--wrap-every-op` | 境界ラップ準同型ホット ALU（約 2.5× の変種ループ負荷解消）、常時 ON `MUL_IMM`/`ADD_IMM_S`/`MOD_IMM`＋分岐レス高速パス、オプトイン `--vm-fast`（`v1.5.2` 保護下リーフヘルパー・インライン展開＆呼び出し `#0` 封印鍵キャッシュ）、ホットループは素のネイティブ速度＋機密関数のみ完全 Poly-VM |
| **Variant Forge (`.jvar`)** | `./judeccaFIR variant-init` / `spawn-variant` | 非公開 `0600` ブループリント -> Mode A ドロップイン変種（`T0`–`T3`・`wrap_chain`・`H0`–`H2`＋`mix_chain`・独自マジック・`Judecca`/`FIR` 文字列 `0` 件）または Mode B 独立 `B1 == B2` 派生言語＋`migrate` |
| **ネイティブ Studio GUI** | `./judeccaFIR gui` | ブラウザ不要・`libc.so.6` のみ（`dlopen` X11 + Cairo/PangoCairo）、コードエディタ・ターゲット選択・ライブ 2FA・オフライン OTP/QR・タイリング WM 対応 |
| **対話型ウィザード** | `./judeccaFIR` | TTY で引数なし起動（非 TTY は `Usage:` を出力）、KO/EN/JA 自動切替（`L`）、ファイルピッカー、プリセット、2FA 設定 |
| **CLI ヘルプ** | `./judeccaFIR --help` | 全サブコマンドとフラグの一覧を表示（`-h` / `help` 対応） |
| **ターゲット** | `--target <name>` | 検証済み: `linux-x86_64`, `wasm32` · 実験的／スタブ（`--allow-experimental-stub` が必要）: `windows-x86_64`, `aarch64-linux`, `aarch64-macos` |

## はじめに（初心者向けパス — Rust 不要）

1. **[はじめに (Getting Started)](Getting-Started-ja)** — `v1.5.2` の `judeccaFIR` バイナリをダウンロードし、60 秒で最初のプログラムを実行します。
2. **[ネイティブ Studio & 対話型ウィザード](Native-Studio-and-Wizard-ja)** — `judeccaFIR gui`（4 タブ・エディタショートカット・オフライン QR/TOTP・タイリング WM 対応）と `judeccaFIR` 対話型ウィザードの使い方。
3. **[チュートリアル：ゼロからゲーム開発まで](Tutorials-Zero-to-Game-ja)** — 5 行の計算機から 25 行の動く GUI アプリまで、コピペで試せる 4 つのチュートリアル。
4. **[JDS 言語リファレンス](JDS-Language-Reference-ja)** — `.jds` の構文、型、ループ、SROA 構造体、`enum`/`match`、配列 `N <= 64`、`bytes_*_u16`、`assert`、予約語の完全チートシート。
5. **[トラブルシューティング & FAQ](Troubleshooting-and-FAQ-ja)** — よくあるコンパイラエラー（`E1001`、`E2001`、`E3001`、`E3002`、`exit 5`）や GUI／ウィザードの Q&A。

## 詳細ガイド

6. **[Judecca Variant Forge (`.jvar` Mode A & Mode B)](Variant-Forge-ja)** — 非公開 `0600` `.jvar` ブループリント（`variant-init`）、Mode A ドロップイン変種（`T0`–`T3` VM トポロジ、4..8 段 `wrap_chain`、`H0`–`H2` ハッシュファミリ＋2..8 回 `mix_chain`、4 種のバイトコード・フレーミング、独自ワイヤ／コンテナ・マジック＆`Judecca`/`FIR` 文字列 `0` 件）、Mode B 完全派生言語生成（`spawn-variant`、切り離し `src/`、コメント・文字列認識 `migrate`）、正直な脅威モデル比較。
7. **[5 層構文ガイド](5-Tier-Syntax-ja)** — `.jds`・`.jai`・`.jud`・`.j9`・Ghost ステルス構文と可逆トランスパイル。
8. **[Personal Forge (FIRF1)](Personal-Forge-ja)** — `--forge-seed` 手続き的コンパイラ合成（`B1 == B2`、4 段可逆 `WRAP`/`UNWRAP` スタックラッパー、`_fv_owh128` 128-bit カスタム IV SHA-256 独自 IV ＆マスク済みラウンド定数、`synth=W4H128`、シード別スーパーオペコードマスク＆配置、ストリーム／MBA／シール／アンチデバッグ／WASM ファミリ、コンパイラ・ドメイン結合 `.j9`）、シードごとの 256-bit 固有化、二重層 `.j9` 封印（HMAC-SHA256 ナンス、`build`/`run` での自動開封とサイレントデコイ）、および `--forge-state`。
9. **[3 層セキュリティ・ストリーミング V5・エンクレーブ](FIR2-Shield-and-Server-Lease-ja)** — Tier 1 強化 Poly-VM v4 + MBA v2 + `_fv_owh128` 一方向定数比較 + スーパーオペコード融合（`--fir`）、Tier 2 鍵ゼロ `FIR3` / 透かし入りストリーミング V5（`FBN5` Poly-VM PIC / `FWM5` X25519 WASM、128-bit Tardos 結託耐性電子透かし＆`firl-trace-watermark` Z スコア告発器）、Tier 3 ネイティブ＆WASM `--fir-enclave`（`0600` `.firsrv` サンドボックス、アカウント単位 RPC レート制限）、`forge-bind`、2FA（PIN v3）、および正直な脅威モデル。
10. **[標準ライブラリ：f64・FS・ソケット・GUI](Stdlib-f64-and-GUI-ja)** — 純粋な `.jds` による 60 FPS GUI（`examples/galaga.jds`、手書き C 不要）、`f64` 数値計算、ファイル操作、TCP ネットワーク。
11. **[並行処理・JSON・HTTP/HTTPS (TLS)](Concurrency-JSON-and-HTTP-ja)** — マルチスレッド、アトミック、ミューテックス、有界 MPMC チャネル、`.jds` 文字列リテラル & JSON、`dlopen(libssl)` による HTTPS (TLS)。
12. **[動的 FFI・OpenGL GPU 3D・ネイティブ Vulkan 1.x](FFI-OpenGL-and-Vulkan-ja)** — ゼロ静的リンク設計、Rust 風動的 FFI（`ffi_*`）、C ヘッダ自動バインディング生成（`bindgen`）、OpenGL 3D（`gl3d_*`）、動的 Vulkan 1.x（`vk_*` & `vk3d_*`）。
13. **[WebAssembly 1.0 (`--target wasm32`) & `.jjs` Web フロントエンド](WebAssembly-and-JJS-ja)** — Zero-LLVM / Zero-Emscripten の `.wasm` 直接出力（約 455 B〜955 B）、JS 風 `.jjs` 構文、`--web-out <dir>` バンドラ、および 233 B デコイ専用 `app.wasm`＋サーバー側 `FWM5` X25519 `.firwasm` ストリーミング V5・128-bit Tardos 結託耐性電子透かし（`--fir-shield`）＆ `--target wasm32 --fir-enclave` `POST /rpc`（ブラウザ内機密ロジック `0 B`）。
14. **[パッケージマネージャ (`styx`)](Package-Manager-ja)** — `judeccaFIR styx`（互換エイリアス `pkg`）、`judecca.toml` / `judecca.lock`、ローカル＆Git 依存管理、`E5001` / `E5002` 改ざん検知。
15. **[ツール・IDE・セルフホスティング](Tools-and-IDE-ja)** — ネイティブ Studio、対話型ウィザード、組み込み LSP 3.17 サーバー（`judeccaFIR lsp`）、`bindgen`、`firl-keygen`、`firl-trace-watermark`、VS Code 拡張、および Rust 0% の `v1.5.2` 自己再ビルド・Variant Forge（`.jvar`）＆`--forge-seed` 手続き的コンパイラ合成（`B1 == B2` 不動点）。
