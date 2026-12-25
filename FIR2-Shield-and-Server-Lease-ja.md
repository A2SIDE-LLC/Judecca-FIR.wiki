**日本語** · [English](FIR2-Shield-and-Server-Lease) · [한국어](FIR2-Shield-and-Server-Lease-ko)

# 3 層セキュリティ・アーキテクチャ、ストリーミング V5、リモート・エンクレーブ & Variant Forge（`v1.6.0`）

`--fir` は JUDECCA プログラムを **Linux x86-64（ELF64）** 向けの保護されたスタンドアロンネイティブ実行ファイル（および WebAssembly 向けの `--target wasm32 --fir-shield`）へコンパイルします。**`v1.6.0` より、`--target windows-x86_64` および `--target aarch64-linux`（エイリアス `linux-arm64`）は実動作するネイティブ・クロスコンパイルに対応しました。** `x86_64-w64-mingw32-gcc`（または `FIR_CC_WINDOWS`）があれば実動作する **Windows x86-64 PE32+ `.exe`**（`--fir --shield=max` では Win32 `IsDebuggerPresent` / `CheckRemoteDebuggerPresent` アンチデバッグ＋`FNV-1a` バイトコード整合性検証を同梱）を自動ビルドし、`aarch64-linux-gnu-gcc`（または `FIR_CC_AARCH64`）があれば実動作する **AArch64 Linux ELF64** を自動ビルドします。該当クロスコンパイラが見つからない場合は導入案内とともにフェイルクローズし、スタブコンテナ生成が必要な場合は `--allow-experimental-stub` を維持します。**Apple Silicon macOS（ARM64 Mach-O 64-bit）** は引き続き実験的／スタブコンテナ出力であり、`--allow-experimental-stub` 未指定時は既定で拒否されます。コンパイラコアは **Rust 0%・LLVM 不使用** ですが、ネイティブ Linux の `--fir` ビルドではコードを一時 C ファイル（`0600`）へローワリングし、システムの `cc`（GCC や Clang など）で `-fno-ident -Wl,--build-id=none` を付けてコンパイルします（`v1.4.3` 以降）。

## 3 つの正直なセキュリティ層 & Variant Forge（`v1.6.0`）

**`v1.4.7`** では、オフライン Linux ビルド向けの旧自己鍵付き `FIR2` 素 x86 ラッパーを廃止し、実際の脅威モデルに合わせて選択できる **3 つの明確で正直なセキュリティ層** へ再設計しました。

```mermaid
flowchart TD
    SRC["ソース (.jds / .jjs / .j9) + forge-bind"] --> GATE["2FA ゲート (--2fa-local TOTP+PIN v3 / --2fa-discord / Studio 03 2FA)"]
    GATE --> T1["Tier 1: オフライン強化<br/>--fir / --shield=max / --with-stdlib --fir<br/>64 スロット Poly-VM v4 + MBA v2 (直接 syscall · 準同型アフィン・スタック)"]
    GATE --> T2["Tier 2: 鍵埋め込みゼロ & 透かし入りストリーミング V5<br/>--external-key (FIR3 + --key-out) · --fir-lease (FBN5 Poly-VM PIC)<br/>WASM --fir-shield (233 B デコイ + FWM5 X25519 + ライブ透かし)"]
    GATE --> T3["Tier 3: サーバー側リモート・エンクレーブ<br/>ネイティブ --fir-enclave & WASM --target wasm32 --fir-enclave<br/>0600 .firsrv サンドボックス + アカウント別レート制限 (クライアント機密コード 0 B)"]
```

| 層（Tier） | モード / フラグ | 鍵とコードの配置 | 正直なセキュリティ境界 |
|---|---|---|---|
| **Tier 1 — オフライン強化** | `--fir`、`--fir --shield=max`、`--with-stdlib --fir`、`--fir-only` / `--fir-exclude`、`--vm-fast`、`--wrap-every-op`、`v1.6.0` `--anti-step` / `FIR_ANTI_STEP=1`、`security-audit` / `--strict-secret-entropy`（＋任意の `--forge-seed` または `--variant` `.jvar` プライベートコンパイラ） | Poly-VM v4 + MBA v2 + `_fv_owh128` 一方向定数比較 + 算術・制御スーパーオペコード融合 + 検証済み分岐レス二項高速パス内に関数別 `HMAC-SHA256` 鍵を内蔵する自己完結オフラインバイナリ（**Variant Forge（`.jvar`）** 使用時は独自 VM トポロジ `T0`–`T3`・`v1.5.1` 既定の境界ラップ 4..8 段 `wrap_chain`（約 2.5× の変種ループ負荷を解消、`--wrap-every-op` オプトイン）・3 種のハッシュファミリ `H0`–`H2`＋2..8 回 `mix_chain`・4 種のバイトコード・フレーミング・独自ワイヤ／コンテナ・マジック＋`hdr_perm` `0..5`＆`Judecca`/`FIR` 文字列 `0` 件を適用；または `--forge-seed` 4 段 `WRAP`/`UNWRAP`＆`synth=W4H128`；`v1.6.0` `--anti-step` オプトイン時はコールド `_fv_guard_*` 単調クロック検査を追加） | **Variant Forge がオープンソース特有の「無料設計図」弱点を解消してクローズドソースのブラインド解析水準へ引き上げ**、さらに逆コンパイル済み C からでも高エントロピー 64-bit 定数比較の代数・SMT 逆算を遮断します（`2^64` 総当たりが必要、衝突確率 `2^-128`、ループ／再帰速度低下 `0%`）。`v1.6.0` の `security-audit` / `--strict-secret-entropy` は Tier 1 オフラインビルドの `<= 16-bit` 低エントロピー機密比較（`W4001`/`E4001`）を事前に検出し、`--anti-step` はシングルステップや重量エミュレーション遅延（`> 250 ms`）を検知して `g_fir_ok_seal` を静かに汚染します。**正直な限界:** これらの境界強化ツールは動的ステップ解析や低エントロピー設計ミスへの耐性を大きく高めますが、攻撃者 CPU 上のローカル RAM 物理法則や極小ドメインのオフライン総当たり計算そのものを覆すものではありません。またオプトイン `--vm-fast` は関数実行中にスタック上へ一時的な事前デコード・テーブルを配置し（定数は `E(c)` 維持、ハンドラポインタはマスク＆終了時 `memzero` 消去）、`--fir-only`/`--fir-exclude` で除外された関数は通常のネイティブ機械語で動作します — 漏洩帰属には Tier 2 Tardos 透かしを、クライアント RAM への機密コード非配置には Tier 3 `--fir-enclave` を使用してください。 |
| **Tier 2 — 外部鍵 & 透かし入りエフェメラル・ストリーミング V5** | `--fir --external-key`（既定で `--key-out` 必須）、`--fir --fir-lease`（`FBN5` Poly-VM v4 PIC `.firbin`）+ `firl-serve` V5、WASM `--fir-shield`（`FWM5` X25519 `.firwasm`）+ `firl-web-serve` V5、`firl-trace-watermark` | クライアント／ブラウザ内の復号鍵は **0 バイト**（`233 B` デコイ専用 `app.wasm`）；静的 **`K_bin` はサーバー外へ出ず**、WASM `session_key` もエフェメラル X25519 導出（`/lease` JSON 非送信）、全ストリームに **128-bit Tardos 結託耐性フィンガープリント** を刻印 | オフライン静的抽出を遮断しユーザー単位の即時失効（`--user-tokens-file`）に対応します。ローカル RAM 実行コードはカスタムカーネル／`ptrace`／ブラウザ解析ツールを用いる正規ユーザーに依然ダンプされ得ますが、128-bit Tardos 透かしが単独漏洩・2 人結託漏洩の双方を整数 Z スコア（`Z >= +3.80σ`、`libm` 不使用、誤告発ゼロ）で帰属特定し、Poly-VM v4 がダンプ後の解析コスト上昇を提供します。 |
| **Tier 3 — サーバー側リモート・エンクレーブ** | `--fir-enclave`（ネイティブ＆`--target wasm32 --fir-enclave`）、`--enclave-export`、`--enclave-sign-key-hex`、`--key-out`（自動生成鍵は既定必須）、`firl-serve`（`--allow-fn`、`v1.6.0` `--enclave-probe-limit N`）、`firl-web-serve` `POST /rpc`、`0600` 署名付き `.firsrv` v3 | クライアント内の機密関数は **0 バイト**。`FIR_ENCLAVE_FLAG_PUBLIC` 付きの入口関数のみサーバー上のゼロシステムコール・100 万命令フューエル制限サンドボックスで実行（**トークン／`user_id` 単位 RPC レート制限＋`v1.6.0` 適応型プローブロックアウト `--enclave-probe-limit N`、既定 `32`/60 秒**） | 正規ユーザーがクライアント上で `gdb` を実行しても機密ロジックをダンプできず、`FIR_USER_TOKEN` の失効で即座に実行を停止できます。`v1.6.0` の適応型プローブロックアウトは固有引数の列挙スイープ（例：8-bit `0..255` オラクル収集）を `ERR_PROBE_LOCKOUT` / HTTP `429` で段階的に一時遮断しつつ、通常の反復呼び出しには影響しません。*正直な注意点：*極端に狭い入力空間を長期低速・分散照会する数学的オラクル露出そのものは消せないため、広い入力・コンテキストとレート制限を併用して設計してください。 |

### Tier 1 — オフライン強化（`--fir` / `--fir --shield=max` / `--with-stdlib --fir`）
オフライン Linux ビルドでは、`v1.4.7` より旧自己鍵付き `FIR2` 素 x86 ラッパーを **強化ポリモーフィック VM + MBA v2** へ置き換えました。
1. **関数ごとの独立鍵**: 各関数が `HMAC-SHA256(seed, src_hash || fn_id)` で固有鍵を導出し、グローバルな `_fv_m` / `vm_seed` を持ちません。
2. **64 スロット computed-goto ランナー**: **`v1.4.3` 比 約 4.2× 高速**（20M mod-LCG ループで `24×` → `5.7×`）。
3. **二重 MBA エイリアス & アフィン・スタック符号化**: 二重の Mixed Boolean-Arithmetic エイリアスとアフィン・スタック符号化により演算・スタック挙動を難読化します。
4. **`FPVM_STR` & `FPVM_HOSTCALL`**: 文字列暗号化と標準ライブラリ・ホストコールを VM 内で直接処理し、**`examples/galaga.jds` 全 7/7 関数**を VM 内でコンパイル・実行できます。
5. **Poly-VM v4 強化・一方向定数比較＆スーパーオペコード融合（`v1.4.10`–`v1.4.16`）**: **ループ認識型の暗号化 `.rodata` ストリーム復号**により平文 `_db` スタックバッファを廃止しつつループ関数では高速な `~4–6×` キャッシュ復号を維持し、ループを持たない直線・再帰関数（`!has_loop`）では呼び出しごとの 264 B `_kp` 再構築・消去や未使用 `_lrem` スタックフレームなしのオンザフライ復号を行います。`v1.4.16` では **真の一方向 128-bit カスタム IV SHA-256 定数比較（`_fv_owh128`）**（`v1.4.15` の段階的に逆算可能な 6 ラウンド全単射を 64 ラウンド Davies-Meyer カスタム IV SHA-256 一方向ハッシュへ置換 — 128-bit ダイジェスト、サイト固有ソルト、マスク済みラウンド定数、`--forge-seed` 合成カスタム IV を備え標準 SHA-256 シグネチャゼロ；公式・鍛造および Tier 1・Tier 2 PIC の双方で高エントロピー 64-bit 定数を逆コンパイル済み C からでも代数・SMT 逆算不可とし `2^64` 総当たりを要求・衝突確率 `2^-128`、ループ／再帰速度低下 `0%`）を適用し、`v1.4.15` の **スーパーオペコード融合**（64 スロット乱択 ISA の Tier 1・Tier 2 PIC 内で `loc = loc + 1`・`loc +/- CONST`・`if loc <= CONST`・`while loc_a < loc_b` を融合してループ／再帰の VM ディスパッチ負荷を削減しつつ `--forge-seed` ごとにオペランド配置を変化）と組み合わせます。さらに `v1.4.14` の **VM 内部の符号化済み自己再帰**により、自己再帰関数を深さ `64` まで準同型符号化済みの内部コールフレーム・スタック（`_fr_pc`、`_fr_loc`、`_fr_lp`）で VM 内部に直接実行し、再帰境界での C-ABI 呼び出し／再突入オーバーヘッド・呼び出しごとの鍵再構築・引数／戻り値の平文復号を排除します（再帰引数と中間戻り値を端から端まで準同型 `E(v)` 形式のまま維持、内部呼び出し `16,384` 回ごとの VM 内 `_fv_guard_*` 実行で `g_fir_ok_seal` と稼働中 `_A`/`_B` の双方を汚染、終了時のフレーム消去、深さ `>= 64` で通常の C コールスタックへ透過的にフォールバック）。あわせて **直接インライン x86-64 システムコール**（`syscall`/`getenv`/`prctl`/`setrlimit` への `LD_PRELOAD` libc フック耐性）、**準同型アフィン・スタック符号化** `E(v) = (v * A + B) mod 2^64`、オフセット結合の非線形即値＋`_ret_ok` センチネル検証、および非ゼロ整合シール `g_fir_ok_seal`＋アウトオブラインのコールドガード（`_fv_guard_*`、呼び出し `#0` で無条件実行し以降は `4,096` 回ごとに直接システムコール `TracerPid`＋`FNV-1a-64` バイトコード整合性検証、検知時は `g_fir_ok_seal` を恒久的に汚染）を適用します。
6. **手続き的パイプライン合成（`--forge-seed`）& Variant Forge（`.jvar`）**: `judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed <64-hex|auto> [--key-out <path>]` で自分専用のコンパイラを鍛造すると、ご自身のシードに対する `B1 == B2` 不動点再現性を維持したままコンパイル時の構造プロファイルが `my_judeccaFIR` へ手続き的合成されます（4 段 `WRAP`/`UNWRAP` スタックラッパー、`_fv_owh128` 独自 IV＆マスク済みラウンド定数 `synth=W4H128`、シード別スーパーオペコード配置、ストリーム／MBA／シール／アンチデバッグ／WASM ファミリ、`.j9` ドメイン結合）。さらに完全な構造・ワイヤ形式の独立性が必要な場合は、**Variant Forge（`v1.5.0`+）**（`variant-init`、Mode A `--variant my_secret.jvar`、Mode B `spawn-variant`）により **4 種の VM ディスパッチ・トポロジ（`T0`–`T3`）**、**4..8 段の符号化代数（`wrap_chain`）**、**3 種の一方向ハッシュファミリ（`H0` SHA-256 / `H1` BLAKE2s-256 / `H2` ChaCha/ARX）＋2..8 回のカスタム `.jvar` ミックスラウンド（`mix_chain`、標準暗号定数ゼロ）**、**4 種のバイトコード・フレーミングモード**、**独自ワイヤ／コンテナ・マジック＋`hdr_perm` `0..5`**（変種出力バイナリ内 `Judecca`/`FIR` 文字列 `0` 件）、および任意の方言キーワードまで固有化し、オープンソースをクローズドソースのブラインド解析水準へ引き上げられます。`my_judeccaFIR` と `--variant` コンパイラは**非公開ビルドツール**として管理し公開しないでください。詳細は [Judecca Variant Forge](Variant-Forge-ja) および [Personal Forge (FIRF1)](Personal-Forge-ja) を参照してください。
7. **`v1.5.1`–`v1.5.2` パフォーマンス・エンジン＆選択的関数仮想化**:
   - **境界ラップ準同型ホット ALU（既定 ON）＋ `--wrap-every-op`（オプトイン厳格モード）**：Variant Forge の 4..8 段 `wrap_chain` をバイトコード定数・エントリ／リターン ABI・比較オペランド・関数間境界に維持しつつ、ホットなスタック／ローカル ALU は準同型アフィン `E(v) = A*v + B`（**`_st[]`/`_loc[]` に平文ゼロ**）のまま演算し、約 2.5× の変種ループ負荷を解消します。すべての ALU 演算ごとのラップが必要な場合は `--wrap-every-op` を指定してください。
   - **エフェメラル事前デコード直接スレッド VM（`--vm-fast` / `FIR_VM_FAST=1`）＋ `v1.5.2` 保護下リーフヘルパー・インライン展開＆封印鍵スケジュールキャッシュ**：ループ・再帰関数のバイトコードをトップレベル突入時に 1 度だけスタック局所テーブルへ復号し、暗号化即値 `E(c)` とマスク済みハンドラ・ディスパッチで実行、終了時に `memzero` で消去しつつ `_fv_owh128` とコールド直接 syscall `_fv_guard_*` を維持します。**`v1.5.2`** では小さな純粋保護ヘルパー関数を暗号化 Poly-VM バイトコード内の保護呼び出し元へ自動融合し、呼び出し `#0` で関数別アフィン鍵を封印キャッシュすることで、関数を除外したり保護を弱めたりせず固定小数点マンデルブロ集合のようなヘルパー多用ワークロードをフル `--fir --vm-fast` のまま大幅に高速化します。*（正直なトレードオフ：定数は暗号化 `E(c)` のまま維持されインライン化されたヘルパーも暗号化 Poly-VM バイトコード内に留まりハンドラポインタもマスク＆終了時消去されますが、関数実行中はスタック上に一時的な事前デコード・フレームが存在します。）*
   - **算術スーパーオペコード融合（`MUL_IMM`・`ADD_IMM_S`・`MOD_IMM`）＆ 検証済み分岐レス二項高速パス（常時 ON）**：**セキュリティ低下ゼロ**で算術ループのディスパッチ回数を削減します。
   - **選択的関数仮想化（`--fir-only <fn1,fn2,...>` & `--fir-exclude <fn1,fn2,...>`）**：重い計算・描画ループを素のネイティブ C 速度で動かしながら、指定した機密・ライセンス・アンチチート関数だけを同一バイナリ内で完全 Poly-VM＋Variant Forge に収容し、**厳格なタイポ拒否**（存在しない関数名をエラー）と**空シールド防止**を備えます。*（正直なトレードオフ：除外された関数は通常のネイティブ機械語でコンパイルされるため、非機密ホットループのみを除外してください。）*
   - **`--fir` 環境での `.jds` 表層言語完全対応（`v1.5.2`–`v1.6.0`）**：`runtime/fir_surface_desugar.c` がゼロオーバーヘッド SROA `struct`/`impl`、`enum`（`S::B`＆`S.B`）＋`match`、スタック展開の固定長配列（`N <= 64`、境界安全）＋**`v1.6.0` 大型固定長配列（`65..65,536`、`--with-stdlib` 不要）**＋組み込み `bytes_*_u16` 動的バッファ、**`v1.6.0` ファーストクラス符号付き `i64`＆`libm` 不使用 IEEE-754 `f64`**、**`v1.6.0` マルチファイル `import "rel/path.jds";`＆65KB 超チャンク正規化**、真の短絡評価 `&&`/`||`、`assert(cond)`、型認識 `print(...)` をネイティブおよび `--fir`/`--vm-fast`/Variant Forge へ一貫してローワリングします。
8. **`v1.6.0` 境界強化ツール（`security-audit`・`--strict-secret-entropy`・`--anti-step`）**:
   - **静的低エントロピー機密検出（`judeccaFIR security-audit <file.jds> [--json]` & `--strict-secret-entropy`）**: Tier 1 オフラインビルドの `<= 16-bit` 機密等値比較（`W4001` 警告 / `--strict-secret-entropy` 時は `E4001` ビルド拒否）を検出し、`>= 64-bit` 高エントロピー機密または Tier 3 `--fir-enclave` を推奨します。
   - **オプトイン・タイミング異常アンチステップ（`--anti-step` / `FIR_ANTI_STEP=1`）**: コールド `_fv_guard_*` 内で単調クロック（Linux 直接 syscall `228` `clock_gettime` / Windows `QueryPerformanceCounter`）を確認し、`> 250 ms` のシングルステップ実行や重量エミュレーション遅延を検知すると `g_fir_ok_seal` を静かに汚染します。*（正直な限界：動的ステップ解析の難度を引き上げる防御層であり、クロック仮想化やローカル RAM 物理法則そのものを覆すものではありません。）*

> **正直な脅威モデル（Tier 1）:** `_fv_owh128` による高エントロピー 64-bit 定数比較は逆コンパイル済み C からでも代数・SMT 逆算を遮断します（`2^64` 総当たりが必要、衝突確率 `2^-128`）が、`u8 == 173` のような極小 8-bit 入力は情報理論上 256 通りで総当たり可能なため `security-audit` / `--strict-secret-entropy` で事前に防いでください。`--anti-step` はシングルステップや重量エミュレーション遅延を静かに汚染しますがローカル RAM 物理法則そのものは覆せず、`--vm-fast` は実行中にスタック上へ一時的な事前デコード・フレームを置き（定数は `E(c)` 維持、ハンドラポインタはマスク＆終了時消去）、`--fir-only`/`--fir-exclude` で除外された関数は通常のネイティブコードとして動作します — 機密ロジックをクライアント RAM に一切載せてはならない場合は Tier 2 V5 および Tier 3（`--fir-enclave`）を使用してください。

## クロスプラットフォーム実行ファイルのビルド（`judeccaFIR 1.6.0`）

| ターゲット | エイリアス | 出力形式 | ステータス |
|---|---|---|---|
| `linux-x86_64`（既定） | — | Linux x86-64 ELF64 | 実行検証済み |
| `windows-x86_64` | — | Windows x86-64 PE32+ (`.exe`) | **実動作クロスコンパイル（`v1.6.0`）** — `x86_64-w64-mingw32-gcc` / `FIR_CC_WINDOWS`（`--fir --shield=max` で Win32 アンチデバッグ＋`FNV-1a` 整合性検証付き；スタブは `--allow-experimental-stub`） |
| `aarch64-linux` | `linux-arm64` | AArch64 Linux ELF64 | **実動作クロスコンパイル（`v1.6.0`）** — `aarch64-linux-gnu-gcc` / `FIR_CC_AARCH64`（スタブは `--allow-experimental-stub`） |
| `aarch64-macos` | `macos-arm64` | Apple Silicon ARM64 Mach-O 64-bit | 実験的／スタブ（`--allow-experimental-stub` が必要） |

### Linux x86-64 ELF64
```bash
./judeccaFIR build app.jds --fir --shield=max --anti-step -o app_linux
./app_linux
```

### Windows PE32+ `.exe`（実動作クロスコンパイル — `v1.6.0`）
`x86_64-w64-mingw32-gcc`（または `FIR_CC_WINDOWS`）があれば実動作する Windows PE32+ `.exe` を自動生成します。`--fir --shield=max` では Win32 `IsDebuggerPresent` / `CheckRemoteDebuggerPresent` アンチデバッグ＋`FNV-1a` バイトコード整合性検証を組み込み、`--anti-step` では Win32 `QueryPerformanceCounter`（`QPC`）タイミング異常ガードを適用します。クロスコンパイラが無い場合は導入案内を表示してフェイルクローズします。
```bash
# 実動作する Windows x86-64 PE32+ .exe をビルド
./judeccaFIR build app.jds --fir --shield=max --target windows-x86_64 -o app.exe
file app.exe
# app.exe: PE32+ executable (console) x86-64, for MS Windows

# クロスコンパイラなしでスタブコンテナのみ出力したい場合
./judeccaFIR build app.jds --fir --target windows-x86_64 --allow-experimental-stub -o app_stub.exe
```

### AArch64 Linux ELF64（`--target aarch64-linux` / `linux-arm64` — `v1.6.0`）
`aarch64-linux-gnu-gcc`（または `FIR_CC_AARCH64`）があれば実動作する ELF64 aarch64 バイナリを自動ビルドします。クロスコンパイラが無い場合は導入案内を表示してフェイルクローズします。
```bash
# 実動作する AArch64 Linux ELF64 をビルド（エイリアス: --target linux-arm64）
./judeccaFIR build app.jds --fir --target aarch64-linux -o app_arm64_linux
file app_arm64_linux
# app_arm64_linux: ELF 64-bit LSB executable, ARM aarch64, version 1 (SYSV)

# スタブコンテナのみ出力したい場合
./judeccaFIR build app.jds --fir --target aarch64-linux --allow-experimental-stub -o app_arm64_stub
```

### Apple Silicon macOS ARM64 Mach-O 64-bit（`--target aarch64-macos` / `macos-arm64`）
```bash
./judeccaFIR build app.jds --fir --target aarch64-macos --allow-experimental-stub -o app_arm64_macos
# エイリアス: --target macos-arm64
file app_arm64_macos
# app_arm64_macos: Mach-O 64-bit arm64 executable
```

## Tier 2 — 外部鍵（`FIR3` AEAD）& 透かし入りエフェメラル・ストリーミング V5（`K_bin` & `session_key` 保護）

Tier 2 では、**クライアントバイナリおよびブラウザ配信ファイル内に復号鍵バイトを 1 バイトも含めません**。

### ネイティブ外部鍵モード（`--fir --external-key`、`FIR3` AEAD）
ペイロードを **`FIR3` AEAD**（`SHA-256 CTR` + Encrypt-then-MAC `HMAC-SHA256`）で暗号化し、バイナリ固有の導出鍵 `FIR_EXEC_KEY` = `K_ext = HMAC-SHA256(key, "JUDECCA-EXT-KEY-V3\0" || bin_id)` を出力・要求します（`--fir-lease` の `"JUDECCA-BIN-KEY-V3\0"` とドメイン分離）。`v1.4.11` より **`--key-out <path>`（`0600`）が既定で必須**となりました（`--print-key-unsafe` を明示しない限り秘密鍵を `stderr` へ出力しません）。

```bash
./judeccaFIR build app.jds --fir --external-key --key-out app_ext.key -o app_ext
FIR_EXEC_KEY="$(cat app_ext.key)" ./app_ext
```

### ネイティブ透かし入りストリーミング V5（`firl-keygen` + `firl-serve` V5 + `--fir-lease` + `firl-trace-watermark`）
`v1.4.11` でストリーミング V4（`v1.4.10`）を純 C11 の **透かし入りストリーミング V5** へ進化させ、**`v1.4.16`** で電子透かしを **128-bit Tardos 結託耐性フィンガープリント** へ強化しました。`--fir-lease` はサーバー側ホストの署名付き `.firbin` バンドル（`FBN5`）を生成し、配信ペイロードは平文 x86-64 ではなく独立 PIC **Poly-VM v4** バイナリです（`_fv_owh128` 一方向定数比較とスーパーオペコード融合も適用）。ランナーは **直接インライン・システムコール**（`mmap`/`mprotect`/`munmap`＋アンチデバッグ）で実行し（`op=0x03`、`F4` フレーミング；**静的 `K_bin` はサーバー外へ出ない**。静的鍵リース `op=0x01` は `--allow-static-key-lease` 未指定時は既定で無効）、`firl-serve` が暗号化 Poly-VM バイトコード内へ識別不能な二重オペコード変種（`ADD`/`ADD_B`、`XOR`/`XOR_B`、`SUB`/`SUB_B`）による **128 か所の二値 Tardos フィンガープリント**（ライブ `wm_bc_mask` 再マスク併用）を刻印します。2 名の結託顧客（Alice＋Bob）がコピーを差分比較して異なるバイトをすべて消去・撹乱しても、実行可能性を保つ限り約 64 か所の一致位置が生存し、`firl-trace-watermark` が整数 Z スコア（`Z >= +3.80σ`、`libm` 不使用、無実ユーザーへの誤告発ゼロ）で結託者双方を特定します。
- **エフェメラル X25519（RFC 7748）+ HKDF-SHA256（RFC 5869）+ AEAD**（TCP 上）：バイナリ内の静的 `AK`/`MK` を廃止、平文の `CHALLENGE`/`LEASE` を廃止、`FIR_LEASE` リプレイも不可。
- **失効可能な `bin_id` 拘束トークン（`FIR_USER_TOKEN` + `--user-tokens-file`、`v1.4.8` ACL）**: 実行ごとにユーザー別 `FIR_USER_TOKEN` で認証し、`--user-tokens-file` から削除するだけで即座に失効できます。`v1.4.8` 以降、`firl-serve` は特定の `bin_id` に紐づけたトークン（`<user>:<token>@<bin_id>`、明示的ワイルドカード `@*`、または `--allow-unbound-tokens`）を必須とし、アプリ A 向けトークンによるアプリ B のリース取得や実行を防ぎます。
- **バイナリ別鍵分離**: バイナリ固有鍵 `K_bin = HMAC-SHA256(master_key, "JUDECCA-BIN-KEY-V3\0" || bin_id)` を導出するため、バイナリ L1 が侵害されてもバイナリ L2 の情報は一切露出しません。
- **X25519 鍵ペア生成（`firl-keygen`）＆フォレンジック追跡（`firl-trace-watermark`）**: `firl-keygen` で鍵ペアを生成し、漏洩したネイティブ RAM ダンプに対して `firl-trace-watermark` を実行すると漏洩元の顧客トークンを特定して即時失効できます。
- **ノンブロッキング並行処理**: アイドルタイムアウト付き `poll()` ループ（`v1.4.4`）および `--allow-legacy-lease` の完全廃止（`v1.4.5`、終了コード `2`）を継続します。

```bash
# ステップ 1: X25519 サーバー鍵ペアを生成（詳細は ./judeccaFIR --help）
./judeccaFIR firl-keygen

# ステップ 2: --lease-bundle app_leased.firbin --user-tokens-file tokens.txt で firl-serve V5 を起動
# ステップ 3: ストリーミング V5 実行ファイルをビルドし、FIR_USER_TOKEN で実行
./judeccaFIR build app.jds --fir --fir-lease 127.0.0.1:9443 -o app_leased
FIR_USER_TOKEN="<user-token>" ./app_leased; echo "server ON exit=$?"
# サーバー停止または FIR_USER_TOKEN 未設定・失効時 -> フェイルクローズ (exit=5)

# ステップ 4: 漏洩したネイティブ RAM ダンプから漏洩元の顧客トークンを特定
./judeccaFIR firl-trace-watermark --dump leaked_ram.bin --key-hex "$KEY" --user-tokens-file tokens.txt
```

### WASM Shield V5（`--target wasm32 --fir-shield` + `firl-web-serve` V5）
- **233 B のデコイ専用 `app.wasm`** を配信（**ユーザー関数・コードは 0 バイト** — `main` の再エクスポートや `global 0` の 1 バイトパッチは原理的に不可能）。
- `v1.4.11` より、定数分割・難読化済みのサーバー側署名付き `.firwasm` バンドル（`FWM5`、公開ウェブルートに静的 `payload.enc` を置かない）を生成し、`loader.js`＋`firl-web-serve` が **エフェメラル X25519 鍵交換** を実施します（HTTP `/lease` JSON レスポンスに `session_key` は**一切含まれない**ため保存済み HAR／プロキシログからのオフライン復号を遮断；`Cache-Control: no-store`；`/lease` の `"JUDECCA-WEB-LEASE-V3\0"` と `POST /rpc` の `"JUDECCA-WEB-RPC-V3\0"` はドメイン分離を維持）。
- `firl-web-serve` がサーバー RAM 上で `.wasm` に **128 か所のライブ Tardos 秘密ペア・フィンガープリント**（`v1.4.16`、`v1.4.11` のユーザー別 10 バイト SLEB128 透かしを強化）を刻印し、`firl-trace-watermark` が単独漏洩・2 人結託漏洩（差分比較で異なるバイトを消去・撹乱した場合も含む）のいずれでも整数 Z スコア（`Z >= +3.80σ`、`libm` 不使用、無実ユーザーへの誤告発ゼロ）で漏洩元 `user_id` を特定して即時失効できます。
- `--seed` を省略した場合は `/dev/urandom` からランダムな `forge_id` を生成します。
- サーバーシークレット付き **HMAC-SHA256** `/lease` 証明検証（`FIRL_PROOF_SECRET` / `--proof-secret` / 一時 CSPRNG）、OS CSPRNG IP 紐付けナンス、HTTP/FIRL スマグリング拒否、定数時間 `fir_ct_eq`、IP 単位レート制限（HTTP `429`、ループバック上のプロキシ信頼なしでは偽装 `X-Forwarded-For` / `CF-Connecting-IP` を無視）、Slowloris 5 秒デッドラインを継続適用します。

```bash
./judeccaFIR build examples/web_demo.jjs --target wasm32 --fir-shield --web-out dist_web
./judeccaFIR firl-trace-watermark --dump leaked.wasm --key-hex "$KEY" --user-tokens-file users.txt
```

> **`v1.4.5` `--web-out` `loader.js` の変更**: 旧 `proofMix` は削除されました。`loader.js` は `/api/lease-proof`（`window.__JUDECCA_LEASE_PROOF_URL__` で上書き可能、`credentials: 'include'`）から署名済み証明（またはプロキシ経由リース）を取得します。`FIRL_PROOF_SECRET` は必ず認証済みバックエンドにのみ保持し、ブラウザ JS には**決して**埋め込まないでください。
>
> **`v1.4.6`–`v1.6.0` `lease_proxy_example.py` の変更**: `--fir-lease` 設定時（`--fir-shield` ビルドを含む）に生成されます。既定で `127.0.0.1:19460` を使用し、必須資格情報がないと起動を拒否、Bearer／Cookie 認証を定数時間で検証します（不一致時は `401`）。`v1.4.8` からは `Origin` ヘッダーが必須（欠如・不一致時は `403`）となり、`SESSION_TOKENS` または `SESSION_TOKEN` + `ALLOWED_BIN_IDS` によるユーザーごとの明示的な `bin_id` 拘束も要求、`v1.4.9` からは `ThreadingHTTPServer` で動作し、厳格な `3.0 s` 総時間デッドライン（分散スロードリップ枯渇対策）・`MAX_PER_IP = 4`・トークン単位の `:lease` / `:rpc` スコープ分離を強制します。公開ウェブルートからは**絶対に**配信しないでください。
>
> **正直な注意点（Tier 2）:** ローカル RAM 上で実行されるコードは、カスタムカーネル／`ptrace`／ブラウザ解析ツールを用いる**正規ユーザー**によって依然ダンプされ得ます。128-bit Tardos 透かしは単独漏洩・2 人結託漏洩の双方に対する帰属追跡（`firl-trace-watermark` 整数 Z スコア `Z >= +3.80σ`）を、Poly-VM v4 はダンプ後の解析コスト上昇を提供します。機密ロジックをクライアント RAM に一切入れてはならない場合は **Tier 3**（ネイティブまたは WASM `--fir-enclave`）を使用してください。

### ネイティブ揮発ワイプ（`--fir-on-the-fly`）
実行直後に復号済みランタイムバッファを `fir_secure_zero` で揮発ゼロ消去します。
```bash
./judeccaFIR build app.jds --fir --fir-on-the-fly -o app_otf
```

## Tier 3 — サーバー側リモート・エンクレーブ（`--fir-enclave` & `firl-web-serve` `POST /rpc`）

正規ユーザーであっても**機密ロジックをクライアント RAM に一切載せてはならない**場合に使用します。
- **`--fir-enclave`** は純粋な機密関数を **`0600` の `HMAC-SHA256` 署名付き `.firsrv` v3 バイトコードバンドル**（`--enclave-sign-key-hex` / `FIRL_ENCLAVE_KEY_HEX`；自動生成鍵は `--print-key-unsafe` 未指定時 `--key-out <path>`（`0600`）必須；旧 v1 は無条件拒否、未署名 v2 は `--allow-unsigned-enclave` 未指定時は拒否）へコンパイルし、`firl-serve`（ネイティブ X25519 認証 RPC）または `firl-web-serve`（`"JUDECCA-WEB-RPC-V3\0"` セッション HMAC 認証 **`POST /rpc`**）上に配置します。`v1.4.11` の IP・トークン／`user_id` 単位 RPC レート制限に加え、**`v1.6.0` では適応型プローブロックアウト（`--enclave-probe-limit N`、既定 `32`/60 秒）** を既定で有効化しました。60 秒ウィンドウ内で異なる固有引数を連続照会する列挙スイープ（例：8-bit `0..255` オラクル収集）を検知すると段階的な一時ロックアウト（`ERR_PROBE_LOCKOUT` / HTTP `429`）を適用し、通常の反復呼び出しには一切ペナルティを与えません。
- **関数エクスポート許可リスト（`v1.4.8`–`v1.4.9`）**: `.firsrv` v2/v3 に `FIR_ENCLAVE_FLAG_PUBLIC` を記録し、既定ではトップレベル入口（`main` またはクライアントから呼ばれる境界関数）のみ外部から呼び出し可能とします（ビルド時 `--enclave-export <fn1,fn2>` で指定；サーバー側 `--allow-fn <id>` は公開エクスポートとの積集合へさらに絞り込む許可リストであり、非公開関数へは広げません）。
- サーバーは **ゼロシステムコール・100 万命令フューエル制限サンドボックス** 内で `.firsrv` 関数を実行します（`v1.4.9` より `max <N>` なしの**すべて**の `.jds` `while` ループ（`word u8` および `word u64`）が `1,000,000,000` 上限＋早期 `:break;` へローワリングされるため、エンクレーブ／VM／ネイティブのいずれでも 255 回を超えて正確に動作し、暴走ループも 255 回目で黙って戻らず 100 万命令フューエル制限へクリーンに到達します）。
- クライアントバイナリには **機密関数のコードが 0 バイト** しか含まれず（X25519 認証または Web セッション HMAC 認証 RPC スタブのみ）、正規ユーザーがクライアント上で `gdb` を実行しても機密ロジックをダンプできません。`FIR_USER_TOKEN` の失効で即座に実行を停止します。

> **正直な注意点（Tier 3）:** `--enclave-probe-limit` は短時間のオラクル収集スイープを阻止しますが、サーバーエンクレーブ内であっても入力空間が極端に狭い関数（例：単一の `u8` 引数）への低速・分散ブラックボックス照会による数学的露出そのものは消せません。エンクレーブ API は広い入力・コンテキストとレート制限・プローブロックアウトを組み合わせて設計してください。

```bash
# ネイティブクライアント＋0600 署名付き .firsrv v3 サーバーバンドル（--key-out で 0600 ファイル出力）
./judeccaFIR build app.jds --fir-enclave [--enclave-export fn1,fn2] --key-out enclave.key -o app_enclave

# 適応型プローブロックアウト（60 秒あたり固有引数 32 件既定、必要に応じて調整）付きで起動
./judeccaFIR firl-serve --enclave-bundle app_enclave.firsrv --enclave-probe-limit 32 ...

# WASM Tier 3 エンクレーブ（デコイ app.wasm + RPC loader.js -> firl-web-serve POST /rpc、ブラウザ内機密コード 0 B）
./judeccaFIR build examples/web_demo.jjs --target wasm32 --fir-enclave --web-out dist_enclave
```

## `v1.3.0` オプトイン保護スイート

`judeccaFIR 1.3.0` では、`--fir`・Personal Forge・`FIRL:` リースと組み合わせて使える 4 つのオプトイン保護レイヤーが追加されました。

### 1. 関数単位・リテラル単位の非線形ソースバインド（`forge-bind` / `forge-unbind`）
**関数単位・リテラル単位の非線形 `SplitMix64`** 変換により `.jds` ソースコードを暗号学的にバインドし、正規キーを持つ場合のみ元のソースへ完全復元できます。
```bash
# 関数・リテラル単位で非線形 SplitMix64 ソースバインドを適用
./judeccaFIR forge-bind app.jds --key-hex "$KEY" -o app.bound.jds

# 対応するキーで元のソースへ復元
./judeccaFIR forge-unbind app.bound.jds --key-hex "$KEY" -o app.restored.jds
```

### 2. ローカルオフライン 2FA（`forge-2fa-init`, `--2fa-local`）、Discord Bot 2FA & ネイティブ Studio（`--2fa-discord`）
機密性の高いビルドやアンバインド操作に 2 要素認証（完全オフライン、内蔵 **ネイティブ Studio（`judeccaFIR gui`）**、または Discord 経由の帯域外承認）を要求できます。
- **ローカルオフライン 2FA（`forge-2fa-init` + `--2fa-local`）**：**RFC 6238 TOTP** と **10,000 ラウンド PIN HMAC-SHA256** ベースの OTP 鍵ファイルを組み合わせたオフライン 2FA 保護です（`v1.4.4` 以降は PIN 最小長 **8 文字**を強制；`v1.4.5` 以降は反復・連番 PIN を拒否し 12 文字以上または 2 文字種以上を必須化；`v1.4.6` 以降は定番パターンを拒否；`v1.4.8` 以降はリート文字正規化 `@`/`4`→`a`・`3`→`e`・`1`/`!`→`i`/`l`・`0`→`o`・`$`/`5`→`s`・`7`→`t` と拡張キーボード配列・定番パスワード拒否リストを適用し、既存 8 文字未満 OTP 鍵ファイル開封時は `JUDECCA_2FA_STRICT_PIN=1` でフェイルクローズ拒否；`v1.4.9` 以降は前後空白パディング（` `・`\t`・`\r`・`\n`・`\v`・`\f`・`U+00A0`・`U+3000`）と制御文字を拒否し、全角 ASCII・Latin-1 アクセント・結合記号（`U+0300..U+036F`）を正規化、横／縦／斜め／Shift キーボード配列や `Word+Year`/`Word+digits` を検出して実効エントロピー下限（`≥ 40` bit）を検証する強度評価へ刷新し、旧 8 文字未満 OTP 鍵ファイルは**既定で拒否**（`JUDECCA_2FA_ALLOW_LEGACY_PIN=1` でのみ移行許可）します；`v1.4.10` 以降は不可視 Unicode `Cf` 拒否、内部空白／絵文字／区切り除去再検査、カレンダー日付・Dvorak／交互行配列・ブランド語・連続ハングル検出（非連続韓国語パスフレーズは許可）を追加し、OTP 鍵ファイル解除時にも完全な強度ポリシーを強制します；`v1.4.11` PIN v3 ではキリル／ギリシャ類似文字の ASCII 正規化、拡張日付（英語月名・韓国語／CJK 日付・2 桁年・`2kYY`）、韓国語 2 バル式字母キーボード配列、逆順＋リート文字検出を追加し、ランダムな強力 8 文字 PIN で誤拒否 `0 / 10,000` を達成しました）。
  ```bash
  # オフライン TOTP + 10,000 ラウンド PIN HMAC-SHA256 ベースの OTP 鍵ファイルを初期化
  ./judeccaFIR forge-2fa-init

  # ローカルオフライン 2FA 検証を必須化（PIN は JUDECCA_2FA_PIN 環境変数で渡します）
  ./judeccaFIR build app.jds --fir --2fa-local -o app_2fa
  ```
- **ネイティブ Studio のライブ 2FA ＆ オフライン QR（`judeccaFIR gui`、`v1.3.3`〜`v1.4.0`）**：
  - **`03 2FA` タブ**：`--2fa-discord 127.0.0.1:19455` 互換のリアルタイム承認リスナー（ワンクリック **承認 / 拒否** ＋ Forge 共有シード・ローテーター）を備えています。`v1.4.5` 以降、ネイティブ `judeccaFIR gui` と `fir_gui_server` の承認ブリッジは**既定でクローズ**されており、`POST /request` に `X-Request-Token`（`JUDECCA_2FA_REQ_TOKEN` または起動時生成の 32 桁 16 進ランダムトークン）、`GET /poll` にリクエスト単位の 128 ビット `poll_secret` が必須です（`--allow-open-requests` で無効化可能）。
  - **`04 OTP & QR` タブ**：Google Authenticator / Authy / 1Password 向けの 100% オフライン **ISO/IEC 18004 QR コード**生成と、**リアルタイム 6 桁 TOTP 検証機能**を利用できます。
- **Discord Bot 2FA（`--2fa-discord` + `tools/judecca_discord_2fa_bot.py`）**：同梱のコンパニオン Bot（`tools/judecca_discord_2fa_bot.py`）と連携し、Discord 上での対話的な帯域外承認を要求します。
  ```bash
  # コンパニオン Discord 2FA Bot を起動
  python3 tools/judecca_discord_2fa_bot.py

  # 保護ビルド時に Discord 2FA 承認を必須化
  ./judeccaFIR build app.jds --fir --2fa-discord -o app_discord_2fa
  ```

### 3. Shield プロファイル（`--shield=max` / `--shield=stealth`）＆ 文字列暗号化（`--enc-strings`）
Tier 1 と組み合わせて利用できるオプトイン強化プロファイルです（`v1.4.7`）。
- **`--enc-strings`**：コンパイル時に文字列リテラルを暗号化（Tier 1 VM 内の `FPVM_STR` / XOR マスキング）し、バイナリ内に平文文字列を残しません。
- **`--shield=max` / `--shield=stealth`**：**Tier 1 強化ポリモーフィック VM + MBA v2**（関数別独立鍵 `HMAC-SHA256(seed, src_hash || fn_id)`、64 スロット computed-goto ランナー（20M mod-LCG で `v1.4.3` の `24×` から `5.7×` へ約 4.2× 高速化）、二重 MBA エイリアス、アフィン・スタック符号化、`FPVM_STR` & `FPVM_HOSTCALL`、グローバル `_fv_m`/`vm_seed` なし）に、サイレントなアンチデバッグ汚染（`0xCC`/INT3 および Linux `TracerPid` 検査）を組み合わせます。
```bash
./judeccaFIR build app.jds --fir --shield=max -o app_max
./judeccaFIR build app.jds --with-stdlib --fir -o app_stdlib_vm
./judeccaFIR build app.jds --fir --shield=stealth -o app_stealth
```

### 4. 46 オペコード多態 VM シャッフル（`poly-vm <seed-hex>`）
`<seed-hex>` をシードとする **Fisher-Yates シャッフル** により、全 **46 個の VM オペコード** を決定論的に置換し、プログラムの意味を変えずにシード固有の VM 命令エンコーディングを生成します。
```bash
./judeccaFIR poly-vm "$SEED_HEX"
```

## ビルドメタデータ＆シンボル辞書オプション（`v1.2.9–v1.2.9.1`）

### バイナリメタデータ／ライセンス注記（`--embed-note` / `--embed-note-file`、`v1.2.9`）
実行動作に影響を与えることなく、ユーザー指定のメタデータやライセンス注記をコンパイル済み出力へ安全に埋め込みます。
- **ネイティブ ELF / PE / Mach-O**：末尾に `JNOTE1` トレーラとしてクリーンに付加されます。
- **WebAssembly 1.0（`--target wasm32`）**：標準 W3C カスタムセクション `"judecca.note"` として出力されます。

```bash
# テキストを直接指定
./judeccaFIR build app.jds --fir --embed-note "License: MIT; Build: 2026-01" -o app_noted

# ファイルから読み込み（ネイティブおよび --target wasm32 の双方に対応）
./judeccaFIR build examples/web_demo.jjs --target wasm32 --embed-note-file NOTICE.txt --web-out dist_web
```

### 内部シンボル辞書リマッパ（`--sym-dict <file>`、`v1.2.9.1`）
ユーザー指定の単語リストファイルを用いて、ソース内で宣言された内部 `fn` / `function` 名を 1 対 1 で `<dict_word>_<hex4>` へ書き換えます。
- コメントおよび文字列リテラルの外側のみを対象とします。
- エントリポイント（`main`、`fir_entry` など）および標準ライブラリ接頭辞は自動的に保持されます。
- 実行時のオーバーヘッドや動作の変化は一切ありません。

```bash
./judeccaFIR build app.jds --fir --sym-dict words.txt -o app_remapped
```

## 正直な脅威モデルとセキュリティ境界マトリクス（`v1.6.0`）

Judecca FIR はオフラインバイナリに不可能な保証を主張せず、**Variant Forge ＋ 3 つの正直なセキュリティ層** へ役割を分離しています。要件に合わせて適切な組み合わせを選択してください。

| 脅威シナリオ | 到達結果 | 適用層 / 機能 | 正直な運用指針 |
|---|---|---|---|
| **オフライン静的解析＆オープンソース「無料設計図」ツール**（IDA / Ghidra / `strings` / 自動アンパッカ / 公開ソース由来デオブファスケータ） | **公開ソース設計図の弱点を解消（クローズドソースのブラインド解析水準）＆ 64-bit 定数の代数・SMT 逆算を遮断（Tier 1 + Variant Forge `.jvar` / `--forge-seed`）** | **Tier 1**（`--fir` / `--fir --shield=max` / `--with-stdlib --fir`、`v1.5.1` `--fir-only`/`--fir-exclude`、`--vm-fast`、`--wrap-every-op`、`v1.6.0` `--anti-step`、`security-audit` / `--strict-secret-entropy`）＋ **Variant Forge（`.jvar` Mode A / Mode B）** または `--forge-seed` | 強化 Poly-VM v4 + MBA v2 により関数別 `HMAC-SHA256(seed, src_hash || fn_id)` 独立鍵、直接インライン x86-64 システムコール（`LD_PRELOAD` 耐性）、準同型アフィン・スタック `E(v) = (v * A + B) mod 2^64`、真の一方向 128-bit 定数比較（`_fv_owh128`）、算術・制御スーパーオペコード融合＋検証済み分岐レス二項高速パス、ループ認識型暗号化 `.rodata` ストリーム復号（`~4–6×`）、VM 内部符号化済み自己再帰、二重 MBA エイリアス、`FPVM_STR`/`FPVM_HOSTCALL`（`galaga.jds` 全 7/7 関数）、`g_fir_ok_seal`＋コールド `_fv_guard_*` を適用します。`v1.6.0` では `security-audit` / `--strict-secret-entropy` が `<= 16-bit` 低エントロピー機密比較（`W4001`/`E4001`）を事前に検出し、オプトイン `--anti-step`（`FIR_ANTI_STEP=1`）がコールド `_fv_guard_*` 単調クロック検査（Linux 直接 syscall `228` / Win32 `QPC`、`> 250 ms`）でシングルステップ・重量エミュレーション遅延を検知し `g_fir_ok_seal` を静かに汚染します。さらに **Variant Forge（`.jvar`）** を併用すると、VM ディスパッチ・トポロジ（`T0`–`T3`）、4..8 段符号化代数（`wrap_chain`、`v1.5.1` 既定の境界ラップで約 2.5× の変種ループ負荷を解消・`--wrap-every-op` オプトイン）、一方向ハッシュファミリ（`H0` SHA-256 / `H1` BLAKE2s-256 / `H2` ChaCha/ARX）＋2..8 回ミックスラウンド（`mix_chain`、標準暗号定数ゼロ）、バイトコード・フレーミング（`0..3`）、独自ワイヤ／コンテナ・マジック＋`hdr_perm` `0..5`（変種出力バイナリ内 `Judecca`/`FIR` 文字列 `0` 件）へ全面置換でき、オープンソースの「無料設計図」弱点を解消します。**正直な限界:** `--anti-step` や `security-audit` は動的ステップ解析や低エントロピー設計ミスへの耐性を高めますが、攻撃者 CPU 上でのローカル RAM 物理法則や極小ドメインのオフライン総当たり計算そのものを覆すことはできません。またオプトイン `--vm-fast` は関数実行中にスタック上に一時的な事前デコード・フレームを置き（定数は `E(c)` 維持、ハンドラポインタはマスク＆終了時 `memzero` 消去）、`--fir-only`/`--fir-exclude` で除外された関数は通常のネイティブ機械語で動作します — 要件に応じて Tier 2 Tardos 透かしおよび Tier 3 `--fir-enclave` を使用してください。 |
| **鍵・トークンなしでのオフライン抽出や Web クローン** | **遮断 — クライアント内復号鍵 0 B ＋ 128-bit Tardos 結託耐性透かし（Tier 2）** | **Tier 2**（`--external-key`、`--fir-lease` + `firl-serve` V5、WASM `--fir-shield` + `firl-web-serve` V5、`firl-trace-watermark`） | クライアントバイナリ・ブラウザファイル内に復号鍵が 1 バイトもなく、静的 `K_bin` はサーバー外へ出ません。`--external-key`（`FIR3` AEAD）は既定で `--key-out` と実行時 `FIR_EXEC_KEY` が必須、`--fir-lease`（`FBN5`）は独立 PIC Poly-VM v4 を直接インライン syscall＋エフェメラル X25519＋**128-bit Tardos 二重オペコード結託耐性フィンガープリント**（`ADD`/`ADD_B`、`XOR`/`XOR_B`、`SUB`/`SUB_B`）と `bin_id` 拘束 `FIR_USER_TOKEN` で配信、WASM `--fir-shield`（`FWM5`）は **233 B デコイ専用 `app.wasm`**＋エフェメラル X25519（`/lease` JSON に `session_key` 非送信）＋**128 か所のライブ Tardos 秘密ペア透かし** で保護します。**正直な限界:** ローカル RAM 実行コードはカスタムカーネル／`ptrace`／ブラウザ解析ツールを用いる正規ユーザーに依然ダンプされ得ます（`firl-trace-watermark` が単独漏洩・2 人結託漏洩の双方を整数 Z スコア `Z >= +3.80σ`・`libm` 不使用・誤告発ゼロで特定し、Poly-VM v4 がダンプ後の解析コストを引き上げます）。 |
| **正規ユーザーがクライアントで `gdb` / RAM ダンプして機密ロジックを抽出** | **遮断 — クライアント内機密コード 0 B ＋ 適応型プローブロックアウト（Tier 3）** | **Tier 3**（`--fir-enclave`、`--enclave-export`、`--enclave-sign-key-hex`、`firl-serve` X25519 RPC、`firl-web-serve` `POST /rpc`、`v1.6.0` `--enclave-probe-limit N`、`0600` 署名付き `.firsrv` v3） | 純粋な機密関数を `0600` `HMAC-SHA256` 署名付き `.firsrv` v3 バンドル（`FIR_ENCLAVE_FLAG_PUBLIC` 公開許可リスト付き、`--allow-fn` で絞り込み可、トークン／`user_id` 単位 RPC レート制限＋`v1.6.0` 適応型プローブロックアウト `--enclave-probe-limit N` 既定 `32`/60 秒：固有引数スイープ時に `ERR_PROBE_LOCKOUT` / HTTP `429` で段階ロックアウト、通常反復呼び出し無影響）へコンパイルし、サーバー側のゼロシステムコール・100 万命令フューエル制限サンドボックス上で実行します。クライアントバイナリには機密関数が **0 バイト** しか存在せず（認証済み RPC スタブのみ）、正規ユーザーが `gdb` を動かしても機密ロジックをダンプできず、`FIR_USER_TOKEN` 失効で即座に停止します。**正直な限界:** 適応型プローブロックアウトは短時間のオラクル収集を阻止しますが、極端に狭い入力空間（例：単一の `u8` 引数）への低速・分散ブラックボックス照会による数学的露出そのものは消せないため、広い入力・コンテキストとレート制限を併用して設計してください。 |
| **256-bit `--seed`（または鍛造コンパイラ・ドメイン）無しのソース流出** | **サイレントデコイ** | `forge-bind` + Personal Forge `.j9` + `--forge-seed` ドメイン結合 | 公式リリースバイナリは公開検証のため全ユーザーで 100% ビット同一（`B1 == B2`）です。一致する `--seed` が無い場合、あるいは `--forge-seed` プライベートコンパイラ（`my_judeccaFIR`）で封印された `.j9` が `my_judeccaFIR` 以外の環境へ持ち出された場合は（`.j9` と `--seed` の両方が漏洩しても）静かにデコイへコンパイル・展開されます（`--standard-domain` でオプトアウト可能）。 |
| **ソースコード＋コンパイラ本体の同時流出** | **2FA 無しで遮断** | `--2fa-local`（TOTP + PIN v3） / `--2fa-discord`（1 回限りの承認＋通知） | オフラインの RFC 6238 TOTP + 10,000 ラウンド PIN HMAC-SHA256（`--2fa-local`、PIN v3 強度ポリシー適用）、または Discord 上の帯域外 1 回限り承認（`--2fa-discord`、所有者へ通知）を通過しない限り保護ビルドは fail-closed で停止します。 |

## `v1.6.0` `.jds` 言語拡張・Ed25519 署名・実クロスコンパイル＆境界強化ツール

| 領域 | `v1.6.0` 新機能 / 正直なセキュリティ境界 |
|---|---|
| **`.jds` 言語拡張（`i64`・`f64`・大型配列・マルチファイル `import`・>65KB）** | ファーストクラス符号付き `i64`（`let x: i64 = -42;`、符号付き `< <= > >= / % >>`、`print(x)` -> `-42`、安全な 0 除算・UB なし `INT64_MIN`）および `libm` 依存ゼロの IEEE-754 `f64`（`let pi: f64 = 3.14;`、四則／比較／単項 `-`、`f64()`/`i64()`/`u64()` キャスト、`print(pi)` -> `3.14`）を追加し、既存の符号なし `word u64`/`u8` と 100% 後方互換を維持します。`N > 64` の固定長配列（最大 `65,536`、例：`[0; 1024]`、`[0.0; 4096]`）は `--with-stdlib` なしで境界チェック付きスタンドアロンバッファへ自動ローワリングされ（`N <= 64` はゼロヒープ SROA を維持）、相対 `import "rel/path.jds";`（パストラバーサル／循環拒否・ダイヤモンド重複除去）とチャンク正規化により従来の 65,534 バイト単一ファイル上限を撤廃しました。 |
| **内蔵 RFC 8032 Ed25519 署名＆`styx` 強化（H8＋マルチ IP 公平性）** | `sig-keygen` / `sig-sign` / `sig-verify`（`libc.so.6` のみ依存）によりリリースアーカイブおよび `SHA256SUMS.txt` の `.sig` 署名を検証できます。`styx` は `--pin-pubkey`・`--pin-sha256`・`--require-pinned-key`（`STYX_REQUIRE_PINNED=1`）、レジストリ Ed25519 署名検証、`~/.styx/trusted_keys` TOFU 不一致フェイルクローズ（`E5032`）、および `styx serve` の 128 クライアント上限・`/24` サブネット上限・スローヘッダ排除を実装しました。 |
| **実クロスコンパイル（`windows-x86_64` & `aarch64-linux`）** | `x86_64-w64-mingw32-gcc`（`FIR_CC_WINDOWS`）で実動作する Windows x86-64 PE32+ `.exe`（`--fir --shield=max` で Win32 `IsDebuggerPresent`/`CheckRemoteDebuggerPresent`＋`FNV-1a` 整合性検証付き）、`aarch64-linux-gnu-gcc`（`FIR_CC_AARCH64`）で実動作する ELF64 aarch64 を自動ビルドし、クロスコンパイラ不在時は導入案内を表示してフェイルクローズします（スタブコンテナ用 `--allow-experimental-stub` も維持）。 |
| **境界強化ツール（`security-audit`・`--enclave-probe-limit`・`--anti-step`）** | `judeccaFIR security-audit <file.jds> [--json]` および `--strict-secret-entropy` が Tier 1 オフラインビルドの `<= 16-bit` 機密比較（`W4001`/`E4001`）を検出して `>= 64-bit` 機密または Tier 3 `--fir-enclave` を推奨します。Tier 3 `--enclave-probe-limit N`（既定 `32`/60 秒）は固有引数スイープを `ERR_PROBE_LOCKOUT` / HTTP `429` で段階遮断し通常の反復呼び出しには影響しません。オプトイン `--anti-step`（`FIR_ANTI_STEP=1`）はコールド `_fv_guard_*` 単調クロック検査（Linux 直接 syscall `228` / Win32 `QPC`、`> 250 ms`）でシングルステップ・重量エミュレーション時に `g_fir_ok_seal` を静かに汚染します。*（正直な限界：動的ステップ解析・低エントロピー設計ミス・オラクル収集への防御を強化しますが、ローカル RAM 物理法則や極小ドメインのオフライン総当たり計算そのものを覆すものではありません。）* |

## `v1.5.2` `.jds` 表層言語の完全化・厳密診断＆ `--vm-fast` 保護下リーフヘルパー・インライン展開

| 領域 | `v1.5.2` 改善 / 正直なトレードオフ |
|---|---|
| **`--vm-fast` 保護下リーフヘルパー・インライン展開＆封印鍵スケジュールキャッシュ** | 小さな純粋保護ヘルパー関数を暗号化 Poly-VM バイトコード内の保護呼び出し元へ自動融合し、呼び出し `#0` で関数別アフィン鍵を封印キャッシュします。**関数を除外したり保護を弱めたりすることなく**、固定小数点マンデルブロ集合のようなヘルパー多用ワークロードをフル `--fir --vm-fast` のまま大幅に高速化します。*（正直なトレードオフ：定数は `E(c)` 維持、インライン化ヘルパーも暗号化 Poly-VM バイトコード内に留まり、ハンドラポインタはマスク＆終了時 `memzero` 消去を維持する一方、関数実行中はスタック上に一時的な事前デコード・フレームが存在します。）* |
| **`.jds` 表層言語の完全化（`runtime/fir_surface_desugar.c`）** | ゼロオーバーヘッド SROA による `struct`/`impl` メソッド（`self`・フィールド参照／書き換え・末尾カンマ；`word u64`＆`word u8`・ネイティブ・`--fir`・`--vm-fast`・Variant Forge 対応）、`enum`（`S::B`＆`S.B`）＋ `match`（式・文、`_`、`|`、末尾カンマ、単一評価 scrutinee）、スタック展開の境界安全な固定長配列（`N <= 64`）＋組み込み `bytes_new_u16`/`bytes_get_u16`/`bytes_set_u16`/`bytes_len_u16`（`--with-stdlib` 不要）、真の短絡評価 `&&`/`||`、`assert(cond)`（失敗行を `stderr` 出力して非ゼロ終了；ネイティブ＆`--fir`）、型認識 `print(...)`、および符号なしラップアラウンド `word u64`/`word u8` と安全な 0 除算（`7 / 0 == 0`）。 |
| **厳密な意味診断（`check` + `build` + `run`）** | 正確な `file:line:col` 構文エラー位置（従来の汎用 `1:1: surface normalization failed` を置換）、厳密な呼び出し引数個数チェック（`E3001`）、C コード生成前の `check` 段階での静的スコープ未定義変数チェック（`E3002`）。 |

## `v1.5.1` Poly-VM＆変種パフォーマンス・エンジン ＋ 選択的関数仮想化

| 領域 | `v1.5.1` 新機能 / 正直な速度 vs. セキュリティのトレードオフ |
|---|---|
| **境界ラップ準同型ホット ALU（既定 ON）＋ `--wrap-every-op`** | Variant Forge の 4..8 段 `wrap_chain` をバイトコード定数・エントリ／リターン ABI・比較オペランド・関数間境界に維持しつつ、ホットなスタック／ローカル ALU は準同型アフィン `E(v) = A*v + B`（**`_st[]`/`_loc[]` に平文ゼロ**）のまま演算し、約 2.5× の変種ループ負荷を解消します。すべての ALU 演算ごとにラップを復元したい場合は `--wrap-every-op`（オプトイン厳格モード）を指定してください。 |
| **エフェメラル事前デコード直接スレッド VM（`--vm-fast` / `FIR_VM_FAST=1`）** | ループ・再帰関数のバイトコードをトップレベル突入時に 1 度だけスタック局所テーブルへ復号し、暗号化即値 `E(c)` とマスク済みハンドラ・ディスパッチで実行、終了時に `memzero` で消去しつつ `_fv_owh128` とコールド直接 syscall `_fv_guard_*` を維持します。*正直なトレードオフ：* 定数は暗号化 `E(c)` のまま維持されハンドラポインタもマスク＆終了時消去されますが、関数実行中はスタック上に一時的な事前デコード・フレームが存在します。 |
| **算術スーパーオペコード融合＆検証済み分岐レス二項高速パス（常時 ON）** | 乱択 ISA 内で `MUL_IMM`・`ADD_IMM_S`・`MOD_IMM` を融合し、検証済み分岐レス高速パスで二項演算を処理することで、**セキュリティ低下ゼロ**のまま算術ループのディスパッチ回数を削減します。 |
| **選択的関数仮想化（`--fir-only` & `--fir-exclude`）** | `--fir-only <fn1,fn2,...>` および `--fir-exclude <fn1,fn2,...>` により、重い計算・描画ループを素のネイティブ C 速度で動かしながら指定した機密・ライセンス・アンチチート関数だけを同一バイナリ内で完全 Poly-VM＋Variant Forge に収容します。存在しない関数名をエラーとする**厳格なタイポ拒否**と**空シールド防止**を備えます。*正直なトレードオフ：* 除外された関数は通常のネイティブ機械語でコンパイルされるため、機密ロジックは必ず保護対象または Tier 3 `--fir-enclave` に含めてください。 |

## `v1.5.0` Judecca Variant Forge（`.jvar` Mode A & Mode B）

| 領域 | `v1.5.0` 改善・新機能 |
|---|---|
| **非公開ブループリント（`.jvar`、権限 `0600`）** | `judeccaFIR variant-init my_secret.jvar [--name ...] [--ext ...] [--dialect auto\|none] [--topology 0..3\|auto] [--hash 0..2\|auto] [--bc-framing 0..3\|auto] [--wrap-steps 4..8] [--mix-rounds 2..8]` により、シェル実行ゼロ・C コード注入ゼロの宣言的ブループリントを作成し、ご自身の `.jvar` に対する `B1 == B2` 不動点再現性を維持します。 |
| **Mode A — ドロップイン `.jds` セキュリティ変種** | `selfc build-standalone ./my_compiler --variant my_secret.jvar` は既存の `.jds`/`.jjs` ソースを 100% 互換のまま維持しつつ、**4 種の VM ディスパッチ・トポロジ**（`T0` computed-goto、`T1` 難読化アフィン switch ステートマシン、`T2` 2 段分割テーブル・スレッドディスパッチ、`T3` TOS レジスタキャッシュ型ハイブリッド VM — すべてスーパーオペコード・VM 内部符号化済み自己再帰・コールド `_fv_guard_*` を維持）、**4..8 段 `wrap_chain`**（`rotl`・`rotr`・`add`・`xor`・`odd-mul`・`xorshift`・`bswap`・`half-feistel`＋自動数学的逆変換）、**3 種の一方向ハッシュファミリ＋2..8 回のカスタム `mix_chain`**（`H0` 64 ラウンド Custom-IV SHA-256、`H1` 12 ラウンド Custom-IV BLAKE2s-256、`H2` 20 ラウンド Custom-IV ChaCha/ARX Davies-Meyer — 128-bit ダイジェスト、標準暗号定数ゼロ）、**4 種のバイトコード・フレーミング（`bc_framing` `0..3`）**、および **独自ワイヤ／コンテナ・マジック＋`hdr_perm` `0..5`**（変種出力バイナリ内 `Judecca`/`FIR` 文字列 `0` 件）を焼き込みます。 |
| **Mode B — 完全派生言語／方言生成** | `spawn-variant --variant my_secret.jvar --name nova --ext .nv --dialect auto --out-dir ./nova-lang` により、スタンドアロン `B1 == B2` セルフホスティング派生コンパイラ（`libc.so.6` のみ依存）＋切り離し済み `src/` ツリー＋スターターサンプル（`hello.nv`）＋コメント・文字列認識双方向マイグレータ（`nova migrate app.jds -o app.nv [--reverse]`）を一括生成。字句解析段階のキーワード対応付け（`strict_dialect = 1` 既定、`--compat-jds` 任意許可）によりネイティブ・Poly-VM・WASM・Tier 2 Tardos ストリーミング・Tier 3 エンクレーブ・OpenGL/Vulkan・LSP・TUI・ネイティブ Studio GUI がすべてそのまま動作します。 |
| **正直なセキュリティ境界** | オープンソースの「無料設計図」弱点を解消して **クローズドソースのブラインド解析水準** まで引き上げますが、攻撃者 CPU 上でのローカル RAM 動的解析や 8-bit 極小ドメイン総当たりは物理的・暗号学的限界として残ります（Tier 2 Tardos 透かしおよび Tier 3 `--fir-enclave` で対応）。詳細は **[Judecca Variant Forge](Variant-Forge-ja)** をご覧ください。 |

## `v1.4.16` 暗号的一方向定数比較（`_fv_owh128`）＆ 128-bit Tardos 結託耐性電子透かし

| 領域 | `v1.4.16` 改善・強化内容 |
|---|---|
| **真の一方向 128-bit カスタム IV SHA-256 定数比較（`_fv_owh128`）** | `v1.4.15` の段階的に逆算可能な 6 ラウンド全単射を **64 ラウンド Davies-Meyer カスタム IV SHA-256 一方向ハッシュ** へ置換（128-bit ダイジェスト、サイト固有ソルト、マスク済みラウンド定数、`--forge-seed` 合成カスタム IV — 標準 SHA-256 シグネチャゼロ；鍛造コンパイラの `--version` タグを `synth=W4H128` へ更新）。逆コンパイル済み C からでも高エントロピー 64-bit 定数を代数計算や SMT ソルバで逆算できず（`2^64` 総当たりが必要、衝突確率 `2^-128`）、ループ／再帰ベンチマークの速度低下は **`0%`** です。*（正直な注意点：`u8 == 173` のような極小 8-bit 入力は情報理論上 256 通りで総当たり可能です。）* |
| **128-bit Tardos 結託耐性フィンガープリント（`FBN5` ネイティブ & `FWM5` Web）** | ネイティブ `FBN5` の暗号化 Poly-VM バイトコード内（識別不能な二重オペコード変種 `ADD`/`ADD_B`、`XOR`/`XOR_B`、`SUB`/`SUB_B`）および Web `FWM5` WASM 内（128 か所のライブ秘密ペア）に **128 か所の二値 Tardos フィンガープリント** を埋め込みます。2 名の結託顧客（Alice＋Bob）がコピーを比較して異なるバイトをすべて消去・撹乱しても、実行可能性を保つ限り約 64 か所の一致位置が生存します。 |
| **整数 Z スコア告発器（`firl-trace-watermark`）** | 生存した Tardos フィンガープリント位置から単独漏洩および 2 人結託漏洩の双方を整数 Z スコア（`Z >= +3.80σ`、`libm` 不使用、無実ユーザーへの誤告発ゼロ）で帰属特定します。 |

## `v1.4.15` 手続き的コンパイラ合成・6 ラウンド非線形全単射定数比較＆スーパーオペコード融合

| 領域 | `v1.4.15` 改善・強化内容 |
|---|---|
| **手続き的パイプライン合成（`--forge-seed`）** | 固定 4 通り `F0..F3` 切替を置き換え、**6 種の全単射プリミティブ**（`rotl`、`xor`、`add`、自己逆元 `x^=(x>>S)`、`bswap64`、厳密逆元付き奇数 `mul`）から合成する **4 段可逆スタックラッパー（`WRAP`/`UNWRAP`）**、**6 ラウンド非線形全単射**、および **シード別に変化するスーパーオペコードマスク＆オペランド配置** をコンパイル時に合成し、公開ソース由来の固定テンプレート解析スクリプトを無効化します。 |
| **6 ラウンド非線形全単射定数比較（`FPVM_BIJ_EQ`/`NE`）** | サイト固有ソルト付きの衝突ゼロ保証 64-bit 全単射により `x == CONST` / `x != CONST` を `P_site(x) == P_site(CONST)` へ変換（公式ビルドおよび鍛造ビルド、Tier 1 および Tier 2 PIC の双方で有効）し、`CONST` も `E(CONST)` もバイトコードおよび CPU レジスタに一切出現させません。 |
| **スーパーオペコード融合** | 64 スロット乱択 ISA（Tier 1 および Tier 2 PIC）内でホットパターン（`loc = loc + 1`、`loc +/- CONST`、`if loc <= CONST`、`while loc_a < loc_b`）を融合し、ループ・再帰時の VM ディスパッチ負荷を削減しつつ `--forge-seed` ごとにオペランド配置を変化させます。 |
| **正直なセキュリティ境界** | 公開ソース由来の汎用ツールや線形・差分定数追跡を無効化し単体解析コストを専用の SMT／シンボリック解析レベルまで引き上げますが、オフラインバイナリは十分な時間と計算資源があれば原理的に解析可能です — 機密ロジックをクライアント RAM に一切載せてはならない場合は `--fir-enclave` を使用してください。 |

## `v1.4.14` VM 内部の符号化済み自己再帰

| 領域 | `v1.4.14` 改善・強化内容 |
|---|---|
| **準同型符号化済み内部コールフレーム・スタック（`_fr_pc`、`_fr_loc`、`_fr_lp`）** | 自己再帰する Poly-VM v4 関数を深さ `64` まで VM 内部で直接実行し、再帰境界をまたぐ C-ABI 呼び出し／再突入オーバーヘッド、呼び出しごとの鍵再構築、および引数・戻り値の平文復号を排除しました（再帰引数と中間戻り値を端から端まで準同型 `E(v)` 形式のまま維持）。 |
| **VM 内ガードサンプリング & フレーム消去** | 内部呼び出し `16,384` 回ごとに `_fv_guard_*` を定期実行し（検知時は `g_fir_ok_seal` と稼働中の `_A`/`_B` の双方を汚染）、終了時に内部コールフレームを消去します。 |
| **シームレスな C スタック・フォールバック** | 再帰の深さが `>= 64` に達した場合は、関数の意味論を変えることなく通常の C コールスタックへ透過的にフォールバックします。 |

## `v1.4.13` 再帰 Poly-VM v4 パフォーマンス修正

| 領域 | `v1.4.13` 改善・修正内容 |
|---|---|
| **アウトオブラインのコールドガード（`_fv_guard_*`）** | 関数ごとの直接システムコール `TracerPid` 検査および `FNV-1a-64` バイトコード整合性検証をアウトオブラインのコールドガード（`_fv_guard_*`）へ分離し、呼び出し `#0` で無条件実行したうえで以降は `4,096` 回ごとにサンプリング実行します（検知時は `g_fir_ok_seal` を恒久的に汚染）。 |
| **ループ認識型キーストリーム評価（`!has_loop`）** | ループを持たない直線・再帰関数（`!has_loop`）では、呼び出しごとの 264 B `_kp` 再構築・消去や未使用 `_lrem` スタックフレーム確保を省き、オンザフライで復号します。 |
| **再帰システムコール・ボトルネックの解消** | `--fir --shield=max` 下での `fib(34)` が数分から数ミリ秒で完了するようになり、ループスループットの劣化ゼロのまま呼び出し `#0`＋定期的なアンチデバッグ／整合性保護を維持します。 |

## `v1.4.12` ユーザー別構造固有コンパイラ（`--forge-seed`）

| 領域 | `v1.4.12` 機能・強化内容 |
|---|---|
| **公式再現ビルド & シード別不動点** | `--forge-seed` なしの公式リリースバイナリは公開 SHA-256 検証のため **100% ビット同一（`B1 == B2`）** を維持。`judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed <64-hex\|auto> [--key-out <path>]` でプライベートコンパイラを鍛造すると、コンパイル時構造プロファイルが `my_judeccaFIR` へ焼き込まれ、**そのシードでも `B1 == B2` 不動点再現性を検証します**。 |
| **VM スタック符号化ファミリ（`F0`–`F3`）** | 鍛造コンパイラに **4 種の全単射 VM スタック符号化ファミリ** から選択・焼き込み：`F0` 純アフィン、`F1` ビット回転アフィン、`F2` XOR サンドイッチ・アフィン、`F3` バイトスワップ XOR アフィン。 |
| **バイトコードストリーム復号（`F0`–`F3`）** | コンパイラ固有の乗数・回転を備えた **4 種のバイトコードストリーム復号式**（`F0`–`F3`）から選択。 |
| **MBA 代数恒等式（`F0`–`F3`）** | **4 種の MBA 代数恒等式ファミリ**（`F0`–`F3`）から選択。 |
| **整合シール導出 & アンチデバッグ順列（`F0`–`F3`、`P0`–`P5`）** | **4 種の `g_fir_ok_seal` 導出式**（`F0`–`F3`）＋ **6 種の直接システムコール・アンチデバッグ検査順列**（`P0`–`P5`）から選択。 |
| **WASM 定数分割（`F0`–`F2`）** | **3 種の WASM 定数分割ファミリ** から選択：`F0` XOR、`F1` ADD/SUB、`F2` 混合 XOR+ADD。 |
| **コンパイラ組み込みドメイン結合（`.j9` / `forge-bind`）** | `my_judeccaFIR` で封印した `.j9` は `my_judeccaFIR` でのみ開封でき、`.j9` と `--seed` の両方が漏洩しても公式 `judeccaFIR` や他の鍛造コンパイラでは静かにデコイを実行（`--standard-domain` でオプトアウト可能）。 |
| **Forge フィンガープリント & 既定安全 `--key-out`** | `--version` に非秘密の公開 Forge フィンガープリント（`judeccaFIR 1.4.12 (forge=<8-hex>, enc=F<n>, ks=F<n>, mba=F<n>, guard=P<n>)`）を表示。`--forge-seed auto` は既定で `--key-out <path>`（`0600`）が必須（`--print-key-unsafe` でオプトイン）。 |
| **正直な運用＆セキュリティ指針** | 鍛造した `my_judeccaFIR` は構造定数を内包するため **非公開ビルドツール** として扱い公開しないでください。構造固有コンパイラは公開ソース由来の汎用解析ツールを無効化し単体バイナリの解析コストを引き上げますが、専用のブラックボックス動的解析に対してローカル・オフライン実行バイナリを数学的に解読不能にするわけではありません — 脅威モデルに応じて **Tier 2 V5**（VM＋顧客別ライブ透かし）と **Tier 3**（`--fir-enclave`）を併用してください。 |

## `v1.4.11` セキュリティ強化＆コンパイラ修正

| 領域 | `v1.4.11` 強化・修正内容 |
|---|---|
| **Tier 1 Poly-VM v4** | 直接インライン x86-64 システムコール（`syscall`/`getenv`/`prctl`/`setrlimit` の `LD_PRELOAD` libc フック無効化）、準同型アフィン・スタック符号化 `E(v) = (v * A + B) mod 2^64`（`PUSH_U64`/`EQ`/`ADD`/`SUB` 中に定数を平文で実体化しない）、高速暗号化 `.rodata` ストリーム復号（`15×` から `~4–6×` へ速度復元）を導入。 |
| **Tier 2 ネイティブ・ストリーミング V5（`FBN5` `.firbin`）** | 配信ペイロードを平文 x86-64 から独立 PIC **Poly-VM v4** バイナリへ移行し、ランナーが直接インライン・システムコール（`mmap`/`mprotect`/`munmap`＋アンチデバッグ）を使用。`firl-serve` が顧客ストリームごとに **ライブ透かし**（`wm_bc_mask` バイトコード再マスク＋分割定数シェア）を刻印。 |
| **Web WASM V5（`FWM5` `.firwasm`）** | `loader.js`＋`firl-web-serve` が **エフェメラル X25519 鍵交換** を実施（HTTP `/lease` JSON に `session_key` は一切送信しないため保存済み HAR／プロキシログからのオフライン復号不可）。WASM 定数を分割・難読化し、`firl-web-serve` がサーバー RAM 上で `.wasm` に **ユーザー別ライブ 10 バイト SLEB128 分割定数透かし** を刻印。 |
| **フォレンジック漏洩追跡（`firl-trace-watermark`）** | 漏洩したネイティブ RAM ダンプまたは `.wasm` から埋め込み顧客透かしを抽出し、漏洩元の顧客トークンまたは `user_id` を特定して即時失効可能。*正直な注意点：*ローカル RAM 実行コードはカスタムカーネル／`ptrace`／ブラウザ解析ツールを用いる正規ユーザーに依然ダンプされ得ます（透かしは帰属追跡を、Poly-VM v4 はダンプ後の解析コスト上昇を提供。クライアント RAM に載せてはならないロジックには `--fir-enclave` を使用してください）。 |
| **Tier 3 エンクレーブのアカウント単位レート制限** | `firl-serve` と `firl-web-serve` が IP 制限に加え、トークン／`user_id` 単位の RPC レート制限＋高速列挙異常アラートを強制。 |
| **既定安全 `--key-out <path>`（`0600`）** | `--external-key` と自動生成 `--fir-enclave` 鍵は **既定で `--key-out <path>` を必須** とし、`--print-key-unsafe` 未指定時は秘密鍵を `stderr` へ出力しない。 |
| **2FA PIN v3** | キリル／ギリシャ類似文字の ASCII 正規化、拡張日付（英語月名・韓国語／CJK 日付・2 桁年・`2kYY`）、韓国語 2 バル式字母キーボード配列、逆順＋リート文字検出を追加し、ランダム強力 8 文字 PIN で誤拒否 `0 / 10,000`（自然な韓国語パスフレーズで `0 / 30`）を達成。 |

## `v1.4.10` セキュリティ強化＆コンパイラ修正

| 領域 | `v1.4.10` 強化・修正内容 |
|---|---|
| **Poly-VM v3（K1 オフライン強化）** | オンザフライ `.rodata` バイト復号で書き込み可能な平文 `_db` スタックバッファを廃止し、オフセット結合非線形即値＋`_ret_ok` センチネル検証（自動トレース／オラクル探索・線形差分リークを遮断）、非ゼロ整合シール `g_fir_ok_seal`＋関数ごとのインライン `TracerPid` 検査（1 回書き込みゼロ化防止）を追加。*正直な注意点：*オフライン自己完結バイナリはローカル実行されるため、専用動的・シンボリック解析ツールを用いる熟練解析者なら最終的に解析可能です。 |
| **エフェメラル・サーバーストリーミング V4（K2 & K4 — `K_bin` はサーバー外へ出ない）** | ネイティブ `--fir-lease` はサーバー側ホストの署名付き `.firbin` バンドル（`FBN4`）を生成して実行ごとに X25519 再暗号化ペイロードを配信（`op=0x03`、`F4` フレーミング；静的 `op=0x01` は `--allow-static-key-lease` 未指定時は無効）。WASM `--target wasm32 --fir-shield` はサーバー側ホストの署名付き `.firwasm` バンドル（`FWM4`、公開ウェブルートに静的 `payload.enc` なし）を生成し、`firl-web-serve` `POST /lease` がリクエストごとに新しい使い捨て `session_key`＋再暗号化ペイロードを返却（`Cache-Control: no-store`、静的 `K_bin` 非送信）。*正直な注意点：*エフェメラル配信でもローカル RAM 上で実行されるコードは正規ユーザーが `mmap`/`WebAssembly.instantiate` をフックして取得し得るため、クライアント RAM へ載せてはならないロジックには `--fir-enclave` を使用してください。 |
| **WASM Tier 3 エンクレーブ（`--target wasm32 --fir-enclave`）** | デコイ `app.wasm`＋RPC `loader.js` を生成し、純粋な機密関数を `firl-web-serve` `POST /rpc` で実行（**ブラウザ内の機密ロジック 0 バイト**）。 |
| **`--key-out <path>`（`0600`）** | `FIR_EXEC_KEY` / `FIRL_ENCLAVE_KEY_HEX` を `stderr` や CI ログに出さず `0600` ファイルへ直接書き出します。 |
| **`lease_proxy_example.py` 総時間制限＆スコープ分離** | 厳格な `3.0 s` 総時間デッドライン（分散スロードリップ枯渇対策）、`MAX_PER_IP = 4`、トークンごとの `:lease` / `:rpc` スコープ分離を強制。 |
| **2FA PIN 強化＆解除時のフルポリシー適用** | 不可視 Unicode `Cf` 拒否、内部空白／絵文字／区切り除去再検査、カレンダー日付・Dvorak／交互行配列・ブランド語・連続ハングル検出（非連続韓国語パスフレーズは許可）を追加し、OTP 鍵ファイル解除時にも完全な強度ポリシーを適用（`JUDECCA_2FA_ALLOW_LEGACY_PIN=1` でバイパス可）。 |

## `v1.4.9` セキュリティ強化＆コンパイラ修正

| 領域 | `v1.4.9` 強化・修正内容 |
|---|---|
| **バイナリ別導出 `FIR_EXEC_KEY`** | `--fir --external-key` はマスター鍵そのものではなくバイナリ固有の導出鍵 `K_ext = HMAC-SHA256(key, "JUDECCA-EXT-KEY-V3\0" || bin_id)` を出力・要求するようになり、マスター鍵再利用時でもモード間の鍵導出を防ぎます。 |
| **署名付き `.firsrv` v3 と旧 v1 廃止** | レガシー `.firsrv` v1 バンドルは無条件に拒否されます。`.firsrv` v3 バンドルは `HMAC-SHA256` で認証され（`--enclave-sign-key-hex` / `FIRL_ENCLAVE_KEY_HEX`、自動生成または `--fir-key-hex` から導出）、未署名 v2 は `--allow-unsigned-enclave` 未指定時は既定で拒否されます。 |
| **`--allow-fn` 仕様の明確化** | `--allow-fn <id>` はサーバー側で `FIR_ENCLAVE_FLAG_PUBLIC` 公開エクスポートとの積集合へ絞り込む許可リストであり、非公開関数へ広げるものではないことを正確に記述しました。 |
| **`word u8` `while` の 255 回上限を修正** | `max <N>` なしの全 `.jds` `while` ループ（`word u8` および `word u64` の両方）が `1,000,000,000` 上限＋早期 `:break;` へローワリングされます。 |
| **`/lease` vs `/rpc` ドメイン分離＆マルチスレッドプロキシ** | `firl-web-serve` `POST /rpc` は `/lease` の `"JUDECCA-WEB-LEASE-V3\0"` とは別の `"JUDECCA-WEB-RPC-V3\0"` を使用し、`lease_proxy_example.py` は IP 別同時接続上限付きの `ThreadingHTTPServer` を採用しました。 |
| **強度ベース 2FA PIN 検証＆既定厳格解除** | `forge-2fa-init` で前後空白パディング（` `・`\t`・`\r`・`\n`・`\v`・`\f`・`U+00A0`・`U+3000`）と制御文字を拒否、全角 ASCII・Latin-1 アクセント・結合記号（`U+0300..U+036F`）を正規化、キーボード配列および `Word+Year`/`Word+digits` を検出して実効エントロピー下限（`≥ 40` bit）を検証します。8 文字未満の旧 OTP 鍵ファイル開封は**既定で拒否**され、`JUDECCA_2FA_ALLOW_LEGACY_PIN=1` 設定時のみ移行を許可します。 |

## `v1.4.8` セキュリティ強化＆コンパイラ修正

| 領域 | `v1.4.8` 強化・修正内容 |
|---|---|
| **`bin_id` 単位のトークン ACL 拘束** | `firl-serve` は特定の `bin_id` に紐づけたトークン（`<user>:<token>@<bin_id>`、明示的ワイルドカード `@*`、または `--allow-unbound-tokens`）を必須とし、アプリ A 向けトークンによるアプリ B のリース取得・実行を防止します。 |
| **外部鍵のドメイン分離** | `--fir --external-key` は `K_bin` の導出に `"JUDECCA-EXT-KEY-V3\0"` を使用し、`--fir-lease` の `"JUDECCA-BIN-KEY-V3\0"` と暗号学的に分離しました。 |
| **エンクレーブ関数エクスポート許可リスト** | `.firsrv` v2 に `FIR_ENCLAVE_FLAG_PUBLIC` を記録し、既定ではトップレベル入口（`main` またはクライアントから呼ばれる境界関数）のみ外部呼び出し可（`--enclave-export <fn1,fn2>`、さらにサーバー側 `--allow-fn <id>` で公開エクスポートとの積集合へ絞り込み可）。単一の `u8` 引数のように入力空間が極端に狭い関数は正規呼び出し元でもブラックボックス総当たりされ得るため、広い入力・コンテキストとレート制限を前提に設計してください。 |
| **`.jds` `while` ループの 255 回上限を修正** | `max <N>` なしの `word u64` `.jds` `while` ループを `1,000,000,000` 上限＋早期 `:break;` へローワリングし、エンクレーブ／VM／ネイティブのいずれでも 255 回を超えて正確に動作（暴走ループは 255 回目で黙って戻らず 100 万命令フューエル制限へクリーンに到達）します。 |
| **`lease_proxy_example.py` の強化** | `Origin` ヘッダーを必須化（欠如・不一致時は `403`）し、セッションごとに明示的な `bin_id` 拘束（`SESSION_TOKENS` または `SESSION_TOKEN` + `ALLOWED_BIN_IDS`）を要求します。 |
| **2FA PIN リート文字拒否リスト & 厳格解除** | `forge-2fa-init` でリート文字（`@`/`4`→`a`、`3`→`e`、`1`/`!`→`i`/`l`、`0`→`o`、`$`/`5`→`s`、`7`→`t`）正規化＋拡張キーボード配列・定番パスワード拒否リストを適用。`JUDECCA_2FA_STRICT_PIN=1` 設定時は 8 文字未満の既存 OTP 鍵ファイル開封をフェイルクローズ拒否（未設定時は従来通り `stderr` 警告）します。 |

## `v1.4.7` セキュリティ・アーキテクチャ再設計（K1・K2・K4）

| 層 / 領域 | `v1.4.7` での刷新内容 |
|---|---|
| **Tier 1 — 強化 Poly-VM + MBA v2** | オフライン Linux の `--fir` / `--shield=max` / `--with-stdlib --fir` ビルドにおいて旧自己鍵付き `FIR2` 素 x86 ラッパーを置換：関数別独立鍵 `HMAC-SHA256(seed, src_hash || fn_id)`（グローバル `_fv_m`/`vm_seed` 廃止）、64 スロット computed-goto ランナー（`v1.4.3` 比 約 4.2× 高速化、20M mod-LCG で `24×`→`5.7×`）、二重 MBA エイリアス、アフィン・スタック符号化、`FPVM_STR` & `FPVM_HOSTCALL`（`galaga.jds` 全 7/7 関数）、サイレントなアンチデバッグ汚染。 |
| **Tier 2 — ネイティブ `--external-key`（`FIR3` AEAD）** | バイナリ内の復号鍵 0 バイト；SHA-256 CTR + Encrypt-then-MAC `HMAC-SHA256`（`FIR3`）で暗号化し、実行時に `FIR_EXEC_KEY` を要求。 |
| **Tier 2 — ネイティブ リース V3（`firl-serve` + `firl-keygen`）** | 純 C11 エフェメラル **X25519（RFC 7748）+ HKDF-SHA256（RFC 5869）+ AEAD** over TCP（静的 `AK`/`MK` なし、平文 `CHALLENGE`/`LEASE` なし、`FIR_LEASE` リプレイ不可）、失効可能なユーザー別 `FIR_USER_TOKEN`（`--user-tokens-file`）、バイナリ固有鍵 `K_bin = HMAC-SHA256(master_key, "JUDECCA-BIN-KEY-V3\0" || bin_id)`、および X25519 サーバー鍵ペア生成用の新サブコマンド `firl-keygen`。 |
| **Tier 2 — WASM `--fir-shield` V3（`JWE3` AEAD）** | **233 B のデコイ専用 `app.wasm`**（ユーザー関数・コード 0 B — `main` 再エクスポートや `global 0` パッチ不可）を配信し、本物の WASM を `payload.enc`（`JWE3` AEAD）へ暗号化して認証済み `/api/lease-proof` 背後の `firl-web-serve` V3 から `bin_id` 鍵で提供（`--seed` 省略時は `/dev/urandom` のランダム `forge_id`）。 |
| **Tier 3 — リモート・エンクレーブ（`--fir-enclave` & `POST /rpc`）** | 純粋な機密関数を `0600` `.firsrv` バンドルへコンパイルし、`firl-serve` / `firl-web-serve` 上のゼロシステムコール・100 万命令フューエル制限サンドボックスで実行。クライアント内機密コードは **0 バイト**（X25519 またはセッション HMAC 認証 RPC スタブのみ）、`FIR_USER_TOKEN` の失効で即座に停止。 |

## `v1.4.6` セキュリティ強化項目

| 領域 | 強化内容 |
|---|---|
| **`styx` `.versions` ストリーミング** | `pkg_versions_contains` が 4 MiB 上限なしの行単位ストリーミングへ変更され、読み取りエラー時はフェイルクローズ（`HTTP 500`）して巨大履歴による上書き回避を防止します。 |
| **`lease_proxy_example.py` 認証・配置** | `--fir-lease` 設定時（`--fir-shield` ビルドを含む）に生成され、既定で `127.0.0.1:19460` を使用します。`FIRL_PROOF_SECRET` と `SESSION_TOKEN` の両方なしでは起動を拒否し、Bearer／Cookie 認証を定数時間で検証します（不一致時は `401`）。公開ウェブルートからは配信しないでください。 |
| **2FA PIN 拒否リスト** | `forge-2fa-init` で `password*`、`qwerty*`、`abcd1234`、`123456*` などの推測しやすい定番パターンを追加で拒否します。 |

## `v1.4.5` セキュリティ強化項目

| 領域 | 強化内容 |
|---|---|
| **`--web-out` `loader.js` & HMAC-SHA256** | 旧 `proofMix` を削除し、`loader.js` が `/api/lease-proof`（`window.__JUDECCA_LEASE_PROOF_URL__` で上書き可能、`credentials: 'include'`）から署名済み証明（またはプロキシ経由リース）を取得するよう更新しました。`FIRL_PROOF_SECRET` は必ず認証済みバックエンドにのみ保持し、ブラウザ JS には埋め込まないでください。 |
| **`firl-serve` 旧リース廃止** | `--allow-legacy-lease` を削除しました。未認証の旧リースは許可されず、フラグ指定時は終了コード `2` を返します。 |
| **`styx` レジストリ強化** | 追記専用 `<name>.versions` 追跡を追加してバージョンのピンポン上書き（`0.1.0 → 0.1.1 → 0.1.0` は `HTTP 409 Conflict`）を防止し、最大同時ワーカー数を 64・IP あたり上限 4（`HTTP 429`）へ引き上げました。 |
| **2FA PIN 複雑性** | `forge-2fa-init` で反復・連番 PIN を拒否し、12 文字以上または 2 文字種以上（最小 8 文字）を必須化しました。8 文字未満の既存 OTP 鍵ファイル開封時は警告を出力します。 |
| **2FA 承認ブリッジの既定クローズ** | ネイティブ `judeccaFIR gui` と `fir_gui_server` の双方で、既定で `POST /request` に `X-Request-Token`（`JUDECCA_2FA_REQ_TOKEN` または起動時生成の 32 桁 16 進ランダムトークン）、`GET /poll` にリクエスト単位の 128 ビット `poll_secret` を必須化しました（`--allow-open-requests` で無効化可能）。 |

## `v1.4.4` セキュリティ強化項目

| 領域 | 強化内容 |
|---|---|
| **`firl-web-serve` `/lease` 証明** | サーバーシークレット付き **HMAC-SHA256**（`FIRL_PROOF_SECRET` / `--proof-secret` / 一時 CSPRNG）を必須化し、未認証の証明を拒否します。 |
| **`firl-serve` 並行処理** | アイドルタイムアウト付きのノンブロッキング並行 `poll()` ループを採用し、アイドル接続 DoS を緩和しました。 |
| **実験的クロスターゲット** | 非 Linux ネイティブ `--fir` クロスターゲット（`windows-x86_64`、`aarch64-linux`、`aarch64-macos`）は、`--allow-experimental-stub` を明示しない限り既定で拒否されます。 |
| **2FA PIN 長** | 2FA OTP 鍵ファイル初期化（`forge-2fa-init`）で PIN 最小長 **8 文字**を強制します。 |
| **`styx` レジストリ強化** | 同一バージョンのパッケージ上書きをブロック（`HTTP 409 Conflict`）し、slowloris アイドル停滞への耐性を強化しました。 |
| **レート制限のヘッダー信頼** | ループバック上でプロキシ信頼を明示的に有効化しない限り、偽装された `X-Forwarded-For` / `CF-Connecting-IP` ヘッダーを無視します。 |

## `v1.4.3` セキュリティ強化項目

| 領域 | 強化内容 |
|---|---|
| **`forge-seal` ナンス** | `.j9` 封印時のナンス生成を FNV-1a から鍵付き **HMAC-SHA256** へ置き換えました。 |
| **`.j9` 自動開封** | `build` と `run` が `.j9` 入力を自動で開封し、シード欠如または不一致時は静かにデコイをコンパイルします。 |
| **`--fir` メタデータ衛生** | ネイティブ `--fir` の `cc` 呼び出しで `-fno-ident -Wl,--build-id=none` を付与し、一時 C ファイルは `0600` で作成します。 |
| **リリースチェックサム** | `SHA256SUMS.txt` に相対ファイル名を採用し、`sha256sum -c` がそのまま通るようにしました。 |

## `v1.4.0` セキュリティ強化項目

| 領域 | 強化内容 |
|---|---|
| **ローカル GUI 専用 2FA 承認** | ネイティブ Studio（`judeccaFIR gui`）の 2FA 承認はローカル GUI ボタン操作のみに限定し、HTTP `/approve` および `/deny` エンドポイントは無効化して **`403`** を返します。 |
| **Studio HTTP リクエスト保護** | `Host` 許可リストを強制し、クロスオリジンの `Origin` / `Sec-Fetch-Site` ヘッダを遮断（**`403`**）、`Content-Type: application/json` を必須（**`415`**）とします。 |
| **PIN マスキング & 環境変数専用シークレット** | UI の PIN 入力をマスク表示し、`JUDECCA_2FA_PIN` および `JUDECCA_FORGE_SEED` を子プロセスの `argv` ではなく環境変数のみで受け渡します。 |
| **`O_NOFOLLOW` + プライベート `0700` `mkdtemp`** | プライベートな `0700` `mkdtemp` ディレクトリ内で `O_NOFOLLOW` を指定してファイルを開き、シンボリックリンク攻撃を防止します。 |
| **`SOCK_CLOEXEC` / `FD_CLOEXEC` & プロセスグループタイムアウト** | 子ビルドへのソケット・FD 継承を防ぎ、プロセスグループ単位のタイムアウトで応答のない子プロセスを確実に終了します。 |

## `v1.3.1` セキュリティ強化項目

| 領域 | 強化内容 |
|---|---|
| **ローカル 2FA PIN（`JUDECCA_2FA_PIN`）** | ローカル 2FA の PIN を CLI 引数ではなく環境変数 `JUDECCA_2FA_PIN` から読み取るようにし、プロセス一覧（`ps`）やシェル履歴への露出を防止。 |
| **アトミック `--enc-strings`** | `--enc-strings` の実行時文字列復号にスレッドセーフなアトミック同期を導入し、マルチスレッドバイナリでのデータ競合を解消。 |
| **エントリポイント `0xCC` 検知** | `--shield=max` / `--shield=stealth` のソフトウェアブレークポイント（`0xCC` / INT3）検査をプログラムのエントリポイントまで拡張。 |
| **`O_NOFOLLOW` & `/tmp` クリーンアップ** | 一時ファイルおよび機密パスのオープンに `O_NOFOLLOW` を適用してシンボリックリンク攻撃を防ぎ、`/tmp` 生成物の確実なクリーンアップを実施。 |

## `v1.2.7–v1.2.8` セキュリティ強化項目

| 領域 | 強化内容 |
|---|---|
| **HTTPS / TLS クライアント** | `libssl` 動的ロード時に `SSL_VERIFY_PEER` および `SSL_set1_host` による厳格な証明書・ホスト名検証を強制。 |
| **`styx` パッケージマネージャ** | Zip Slip 対策（展開前の `tar -tvzf` エントリ事前検証による `E5001`）、ロックファイルダイジェスト検証（`E5002`）、およびオプションインジェクションを防ぐ安全な `git clone --` を実装。 |
| **WASM `--fir-shield` & `--web-out`** | 非エクスポートの Private Global 0、`main` / `fir_entry` エクスポートの省略、`--web-out --fir-shield` でのブランド中立な `<title>Service</title>` およびサイレント fail-closed `loader.js`、レスポンシブなキャンバス既定値、さらに暗号化 `ui.enc`（AES-256-GCM）＋ユーザー設定可能なクリップボード権限パターンに対応。 |
| **動的 FFI（`ffi_*`）** | 動的ロードしたライブラリに不透明な 1 始まりのハンドルテーブルを採用し、UAF・二重 `dlclose`・意図しない `RTLD_DEFAULT` 参照を防止。 |
| **組み込み LSP 3.17（`judeccaFIR lsp`）** | 受信 JSON-RPC フレームに対し、JSON 再帰深度上限（`64`）およびメッセージサイズ上限（`32 MiB`）を強制。 |
| **HTTP / `FIRL:` リースサーバー** | リクエストスマグリング（`Transfer-Encoding` および重複 `Content-Length`）を拒否し、5 秒の Slowloris デッドライン、OS CSPRNG による IP 紐付けナンス、定数時間比較 `fir_ct_eq`、IP 単位のレート制限（HTTP `429`）を適用。 |
| **ネイティブランタイム & 一時ファイル保護** | `--fir-on-the-fly` バッファへの揮発ゼロ消去（`fir_secure_zero`）、`pthread` 共有状態の C11 `_Atomic` 同期、および `mkdtemp`（`0700`）によるプライベート `/tmp` ディレクトリ作成を実施。 |
