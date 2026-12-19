**日本語** · [English](Personal-Forge) · [한국어](Personal-Forge-ko)

# Personal Forge (`FIRF1`) & 構造固有コンパイラ (`--forge-seed`)

**Personal Forge** は、封入された `.j9` ソース、暗号化バイトコード／MBA エンコーディング、およびオペコード／ホストコール順列を **256-bit 暗号シード `--seed`（64 桁の 16 進数）** に紐づける仕組みです。さらに **`v1.4.12`–`v1.4.16`** からは `--forge-seed` により、**Rust 0%** のまま **手続き的コンパイル時合成** で自分専用の**構造固有プライベートコンパイラ**（`my_judeccaFIR`）を鍛造できます。

> [!NOTE]
> `--forge-seed` なしでビルドされた公式リリースバイナリ自体は、再現可能な SHA-256 を検証できるよう **全ユーザーで 100% ビット同一（`B1 == B2`）** を維持します。固有性はビルドごとの 256-bit `--seed` に加え、`v1.4.12`–`v1.4.16` では `--forge-seed` で鍛造するプライベートコンパイラ（ご自身のシードでも `B1 == B2` 不動点再現性を検証）によって得られます。

## 構造固有プライベートコンパイラの鍛造（`v1.4.12+` / `v1.4.15`–`v1.4.16` 手続き的合成）

```bash
# 256-bit forge シードを自動生成（既定で 0600 の --key-out <path> が必須。
# stderr 出力を明示的に許可する場合のみ --print-key-unsafe を指定）
./judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed auto --key-out my_forge.seed

# 保存済み 64 桁 16 進シードから決定論的に再鍛造（シード別 B1 == B2 を検証）
./judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed "$(cat my_forge.seed)"

# 非秘密の公開 Forge フィンガープリントを確認
./my_judeccaFIR --version
# -> judeccaFIR 1.4.16 (forge=<8-hex>, synth=W4H128, ...)
```

### `my_judeccaFIR` に手続き的合成されるコンパイル時構造プロファイル（`v1.4.16`）

| レイヤー | コンパイル時の手続き的合成 & 構造バリエーション |
|---|---|
| **VM スタックラッパー（`WRAP`/`UNWRAP`）** | **手続き的 4 段可逆スタックラッパー合成**（`v1.4.15`+、固定 4 通り `F0..F3` 切替を置換）：**6 種の全単射プリミティブ**（`rotl`、`xor`、`add`、自己逆元 `x^=(x>>S)`、`bswap64`、厳密逆元付き奇数 `mul`）から 4 段の可逆変換を合成 |
| **一方向 128-bit カスタム IV SHA-256（`_fv_owh128`）** | **`v1.4.16`** で `v1.4.15` の可逆 6 ラウンド全単射を **64 ラウンド Davies-Meyer カスタム IV SHA-256 一方向ハッシュ** へ置換（128-bit ダイジェスト、サイト固有ソルト、マスク済みラウンド定数、`--forge-seed` 合成カスタム IV — 標準 SHA-256 シグネチャゼロ、`--version` タグ `synth=W4H128`）。逆コンパイル済み C からでも高エントロピー 64-bit 定数を代数・SMT 逆算不可とし（`2^64` 総当たりが必要、衝突確率 `2^-128`）、ループ／再帰速度低下は `0%` |
| **スーパーオペコードマスク＆オペランド配置** | 64 スロット乱択 ISA（Tier 1 および Tier 2 PIC）内の融合ホットパターン（`loc = loc + 1`、`loc +/- CONST`、`if loc <= CONST`、`while loc_a < loc_b`）に対するシード別マスク＆オペランド配置 |
| **バイトコードストリーム復号** | **4 種の復号式（`F0`–`F3`）**（コンパイラ固有の乗数・回転） |
| **MBA 代数恒等式** | **4 種の代数恒等式ファミリ（`F0`–`F3`）** |
| **整合シール & アンチデバッグ** | **4 種の `g_fir_ok_seal` 導出式（`F0`–`F3`）** ＋ **6 種の直接システムコール・アンチデバッグ検査順列（`P0`–`P5`）** |
| **WASM 定数分割** | **3 種のファミリ**：`F0` XOR、`F1` ADD/SUB、`F2` 混合 XOR+ADD |
| **`.j9` & `forge-bind` ドメイン結合** | コンパイラ組み込みドメイン：`my_judeccaFIR` で封印した `.j9` は `my_judeccaFIR` でのみ開封され、`.j9` と `--seed` の両方が漏洩しても公式 `judeccaFIR` や他の鍛造コンパイラでは静かにデコイを実行（`--standard-domain` でオプトアウト可能） |

> [!IMPORTANT]
> **正直なセキュリティ＆運用指針：**
> - 鍛造したコンパイラバイナリ（`my_judeccaFIR`）には構造定数が埋め込まれるため、**非公開のビルドツール**として扱い、**公開・配布しないでください**。CI やチーム内で同一のコンパイラを決定論的に再鍛造するには、`my_forge.seed`（`0600`）を安全なビルド環境内に保管します。
> - 手続き的パイプライン合成＋`_fv_owh128` は公開ソース由来の固定テンプレート解析スクリプトと高エントロピー 64-bit 定数の代数・SMT 逆算を遮断します（`2^64` 総当たりが必要；`u8 == 173` のような極小 8-bit 入力は情報理論上 256 通りで総当たり可能）が、オフラインバイナリは十分な時間と計算資源があれば原理的に解析可能です。機密ロジックをクライアント RAM に一切載せてはならない場合は **Tier 2 V5**（Poly-VM＋128-bit Tardos 結託耐性電子透かし）や **Tier 3**（`--fir-enclave`）を併用してください。詳細は [3 層セキュリティ・ストリーミング V5・エンクレーブ](FIR2-Shield-and-Server-Lease-ja) を参照してください。

## `judeccaFIR 1.4.16` における `FIRF1` の仕組み

純粋 JUDECCA（`compiler-self/fir_forge_self.jud`）で実装された **Speck128/128-CTR** + **鍵付き HMAC-SHA256** ナンス（`v1.4.3` で FNV-1a から置き換え）+ **SplitMix64** を使用します：
1. **二重レイヤー `.j9` 封入（`forge-seal` / `forge-unseal`）**: 本物のソースを不可視の Unicode Variation Selectors（`U+FE00..U+FE0F`）内に 64-bit MAC 付きで暗号化封入し、表面には正常動作するデコイを残します。`v1.4.3` 以降、`build` と `run` は **`.j9` 入力を自動で開封** し、シード（または鍛造コンパイラ・ドメイン）が欠如・不一致の場合は静かにデコイをコンパイルします。公式 `judeccaFIR` でも開封できる `.j9` を作りたい場合は封印時に `--standard-domain` を指定してください。
2. **シード別 VM・MBA・ホストコール固有化（`--seed`）**: `--seed` が Tier 1 強化 Poly-VM v4 + MBA v2 の関数別独立鍵 `HMAC-SHA256(seed, src_hash || fn_id)`、24 個の標準ライブラリホストコール順列（`FPVM_HOSTCALL`）、および WASM `forge_id` を決定します（WASM `--fir-shield` で `--seed` 省略時は `/dev/urandom` のランダム `forge_id` を生成）。
3. **復号時の実行オーバーヘッド 0%**: `.j9` の開封は読み込み時の約 18 µs のみで、開封自体の実行時オーバーヘッドはありません。

## 256-bit シードの生成（個人 / チーム共有）

```bash
# ランダムな 256-bit（64文字16進数）シードを生成して秘密に保管
openssl rand -hex 32 > .fir_forge.key
SEED="$(cat .fir_forge.key)"
```

## 二重レイヤー `.j9` 封入（サイレントデコイ動作）

```bash
printf '%%u8;
:main<> -> word { 77; };
' > real.jud
printf '%%u8;
:main<> -> word { 13; };
' > decoy.jud

SEED_A="$(printf '%064d' 0 | tr '0' '1')"
SEED_B="$(printf '%064d' 0 | tr '0' '2')"

# SEED_A 用に real.jud を decoy.jud の裏へ不可視封入
./judeccaFIR forge-seal real.jud decoy.jud "$SEED_A" secret.j9

# 本人のシード (SEED_A) -> 本物のソース (77) を復号
./judeccaFIR forge-unseal secret.j9 "$SEED_A" out_a.jud

# 他人のシード (SEED_B) -> エラーを出さずデコイ (13) を返却
./judeccaFIR forge-unseal secret.j9 "$SEED_B" out_b.jud
```

## スタンドアロンコンパイラの自己再ビルド（Rust 0%）

```bash
# 公式の再現可能ビルド（B1 == B2、公開リリース SHA-256 と一致）
make selfhost

# 構造固有プライベートコンパイラの鍛造（指定 --forge-seed でも B1 == B2 を検証）
./judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed auto --key-out my_forge.seed
```

> **補足:** 歴史的アーカイブである [`bootstrap-rust`](https://github.com/A2SIDE-LLC/Judecca-FIR/tree/bootstrap-rust) ブランチの stage-0 コンパイラでも `JUDECCA_FIR_FORGE_KEY` を利用できます。
