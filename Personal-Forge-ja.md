**日本語** · [English](Personal-Forge) · [한국어](Personal-Forge-ko)

# Personal Forge (`FIRF1`)

**Personal Forge** は、封入された `.j9` ソース、暗号化バイトコード／MBA エンコーディング、およびオペコード／ホストコール順列を **256-bit 暗号シード `--seed`（64 桁の 16 進数）** に紐づける仕組みです（**Rust 0%** で完結）。

> [!NOTE]
> 公開リリースバイナリ自体は、再現可能な SHA-256 を検証できるよう **全ユーザーで同一** です。固有性は各ユーザーが指定する 256-bit `--seed`（またはソースからのローカル再ビルド）によって得られます。

## `judeccaFIR 1.4.10` における `FIRF1` の仕組み

純粋 JUDECCA（`compiler-self/fir_forge_self.jud`）で実装された **Speck128/128-CTR** + **鍵付き HMAC-SHA256** ナンス（`v1.4.3` で FNV-1a から置き換え）+ **SplitMix64** を使用します：
1. **二重レイヤー `.j9` 封入（`forge-seal` / `forge-unseal`）**: 本物のソースを不可視の Unicode Variation Selectors（`U+FE00..U+FE0F`）内に 64-bit MAC 付きで暗号化封入し、表面には正常動作するデコイを残します。`v1.4.3` 以降、`build` と `run` は **`.j9` 入力を自動で開封** し、シードが欠如しているか誤っている場合は静かにデコイをコンパイルします。
2. **シード別 VM・MBA・ホストコール固有化（`--seed`）**: `v1.4.7` では `--seed` が Tier 1 強化 Poly-VM + MBA v2 の関数別独立鍵 `HMAC-SHA256(seed, src_hash || fn_id)`、24 個の標準ライブラリホストコール順列（`FPVM_HOSTCALL`）、および WASM `forge_id` を決定します（WASM `--fir-shield` で `--seed` 省略時は `/dev/urandom` のランダム `forge_id` を生成）。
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
make selfhost
```

> **補足:** 歴史的アーカイブである [`bootstrap-rust`](https://github.com/A2SIDE-LLC/Judecca-FIR/tree/bootstrap-rust) ブランチの stage-0 コンパイラでも `JUDECCA_FIR_FORGE_KEY` を利用できます。
