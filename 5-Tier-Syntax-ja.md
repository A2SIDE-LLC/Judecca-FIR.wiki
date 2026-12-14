**日本語** · [English](5-Tier-Syntax) · [한국어](5-Tier-Syntax-ko)

# 5 層構文ガイド

Judecca FIR は、同一の正規 `.jud` コアおよびバイトコード IR に正規化される **完全相互運用可能な 5 種類の表層構文** をサポートしています。どのティアからでも、他のティアで書かれた関数をインポートして呼び出すことができます。

## 5 層構文の概要

| ティア | 名称 | 拡張子 | 対象ユーザー | スタイル |
|---|---|---|---|---|
| **Tier 1** | **Heaven** | `.jds` | 人間の開発者 | Rust / TypeScript に近い親しみやすい構造化構文（`fn`, `let`, `if/else`, `while`, `for`, `struct`, `enum`, `match`） |
| **Tier 2** | **Purgatory** | `.jai` | AI エージェント / LLM | 曖昧さゼロの生成・AST 編集に適した S 式（Lisp 風）構文 |
| **Tier 3** | **Core** | `.jud` | コンパイラ・VM コア | スタックベースの後置記法（`%u8;` / `%u64;`、状態演算子 `~`、`snapshot`、自己書き換えスロット） |
| **Tier 4** | **Inferno** | `.j9` | 視覚的難読化 | 正規 `.jud` のルーン迷宮エンコーディング |
| **Tier 5** | **Ghost** | `.j9`（ステルス） | 不可視ステガノグラフィ | ゼロ幅文字 / 異体字セレクタによる不可視 Unicode エンコーディング |

## 並列比較例（`gcd`）

### Tier 1 — `.jds`（Heaven）
```rust
fn gcd(a: word, b: word) -> word {
    if b > 0 {
        return gcd(b, a % b);
    } else {
        return a;
    }
}
```

### Tier 2 — `.jai`（Purgatory）
```lisp
(judecca-ai 1
  (word u8)
  (fn gcd ((a word) (b word)) word
    (if (> b 0)
      (call gcd b (% a b))
      a)))
```

### Tier 3 — `.jud`（Core Stack）
```text
%u8;
:gcd<a:word b:word> -> word {
    b 0 > ?{ b a b % :gcd }:{ a };
};
```

## 可逆トランスパイル

単一のコマンドで、任意のファイルを別のティアへ相互変換できます。

```bash
judecca transpile app.jds --to jai -o app.jai
judecca transpile app.jds --to jud -o app.jud
judecca transpile app.jds --to j9 -o app.j9
judecca transpile app.jds --to j9-stealth -o app_ghost.j9
judecca transpile app_ghost.j9 --to jds -o restored.jds
```

## 64 ビットモード（`word u64;`）

デフォルトでは、`.jud` / `.jds` は 8 ビットの `word`（`%u8;`、`0..255`）で動作します。座標・RGB カラー・大きなカウンタなど 64 ビット符号なし整数全体を使うには、`.jds` ファイルの先頭に `word u64;`（`.jud` の場合は `%u64;`）を宣言してください。

```rust
word u64;
fn main() -> word {
    let color: word = 0xC41A28;
    return color;
}
```
