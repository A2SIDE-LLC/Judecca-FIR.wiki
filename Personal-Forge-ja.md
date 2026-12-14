**日本語** · [English](Personal-Forge) · [한국어](Personal-Forge-ko)

# Personal Forge (`FIRF1`)

**Personal Forge** は、コンパイルされたすべての `judecca` バイナリを、それをビルドしたユーザーやチーム固有の暗号学的アイデンティティで個別化する仕組みです。コピー＆ペーストによるソース盗用や汎用アンパッカースクリプトを無効化します。

## 仕組み

`cargo build` を実行すると、`build.rs` は以下の優先順位で 256 ビットのフォージシードを読み込みます。
1. 環境変数 `JUDECCA_FIR_FORGE_KEY`（16 進数 64 文字）
2. リポジトリルートのローカルファイル `.fir_forge.key`（gitignore 対象）
3. いずれも指定されない場合は OS の CSPRNG（`/dev/urandom`）から自動生成（一時的な固有ビルダーを作成）

**Speck128/128** + **SplitMix64** を用いて、`build.rs` はビルダー固有の 3 つの識別情報を `judecca` バイナリへ直接焼き込みます。
- **`FIR_FORGE_ID`**（`FIRF-XXXXXXXX`）— ビルダー固有のフィンガープリント
- **`FIR_FORGE_STATE_BIAS` & `FIR_FORGE_EPOCH_BIAS`** — `--forge-state` 用の固有初期コンテキスト
- **`FIR_FORGE_ISA_SEED`** — `FIR2` VM オペコードのシャッフルおよび `fir_stdlib` ホストコールテーブルへ混合

## チーム / CI 向け再現可能ビルダー

チームメンバーや CI サーバー間で完全に同一のビルダーを共有する手順は以下の通りです。

```bash
# 1. Generate a team forge key once (keep it secret!)
./target/release/judecca forge-keygen -o .fir_forge.key

# 2. Rebuild (or pass via env var in CI)
JUDECCA_FIR_FORGE_KEY=$(cat .fir_forge.key) cargo build --release
./target/release/judecca forge-info
```

## 二重層キー付き Ghost `.j9`（`forge-seal`）

**Speck128/128-CTR + Speck128 CBC-MAC64** を用い、Unicode 異体字セレクタ（`U+FE00..U+FE0F`、`U+2060` でフレーミング）としてエンコードすることで、**本物のソース**を**実行可能なデコイソース**の内部へ不可視封印できます。

```bash
./target/release/judecca forge-seal real.jds --decoy decoy.jds -o secret.j9
```

| `secret.j9` を実行する主体 | 動作 |
|---|---|
| **自分のビルダー（`FIR_FORGE_SEED` が一致）** | MAC64 認証に成功 -> `real.jds` を復号して実行 |
| **他人のビルダー（シードが異なる）** | MAC64 認証がサイレントに失敗 -> 隠し層を除去し、**エラーゼロ**で `decoy.jds` を実行 |
| **可視テキストを手入力でコピーした場合** | 異体字セレクタが失われる -> `decoy.jds` を実行 |
| **ポータブルモード（`JUDECCA_PORTABLE=1`）** | フォージ解除をバイパス -> 可視の `decoy.jds` を実行 |

## フォージ鍵付き状態セマンティクス（`--forge-state`）

JUDECCA の状態依存演算子（`~`）を使用する `.jud` プログラムで `--forge-state` を付けて実行すると、`(state, epoch)` がビルダーに焼き込まれたバイアス値で初期化されます。

```bash
# Same exact source code: %u8; 10 5 ~ !;
./builder-A run state.jud --forge-state   # e.g. 41
./builder-B run state.jud --forge-state   # e.g. 204
./builder-A run state.jud                 # standard portable mode: 15
```

## オーバーヘッド

`--release` でのベンチマーク結果（50 回試行、中央値）:
- 二重層 `.j9` の封印解除オーバーヘッド: ソース読み込み時に一度だけ **`+0.018 ms`（18 µs）**
- コンパイル済みバイナリの実行時オーバーヘッド: **`0%`**（すべてのパーソナライズはコンパイル時に焼き込まれます）
