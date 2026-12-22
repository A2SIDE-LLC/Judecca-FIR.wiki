**日本語** · [English](JDS-Language-Reference) · [한국어](JDS-Language-Reference-ko)

# JDS 言語リファレンス（Tier 1 — Heaven、`v1.5.2`）

`.jds` は Judecca FIR における人間向けのメイン構文です。Rust、TypeScript、C、または JavaScript を読んだことがあれば、5 分ほどで馴染めます。**`v1.5.2`** では、表層デシュガラ（`runtime/fir_surface_desugar.c`）により、ゼロオーバーヘッド SROA による `struct`/`impl`、`enum`/`match`、スタック展開の固定長配列（`N <= 64`）＋組み込み `bytes_*_u16` 動的バッファ、真の短絡評価 `&&`/`||`、`assert(cond)`、型認識 `print(...)`、および厳密な意味診断（`file:line:col`、`E3001`、`E3002`）を完全サポートしています。

---

## 1. ワード幅と符号なし演算（`word u8;` vs `word u64;`）

デフォルトでは、`.jds` ファイルは **符号なし 8 ビットの `word`**（`0..255`、法 256 ラップアラウンド演算）を使用します。  
通常のアプリケーション、座標、色コード、大きな数値を扱う場合は、**1 行目**に **`word u64;`**（**符号なし 64 ビット・ラップアラウンド演算**、`0..2^64-1`）を記述してください。

```rust
word u64;

fn main() -> word {
    let width: word = 480;
    let crimson: word = 0xC41A28;
    return width + crimson;
}
```

> **ヒント:** `E1001: ... 0..255` というエラーが出た場合は、ファイル先頭に `word u64;` を書き忘れています！
>
> **算術セマンティクス:** `word u8;`・`word u64;` はいずれも**符号なしラップアラウンド演算**です（例：`0 - 1` は `u8` で `255`、`u64` で `0xFFFF_FFFF_FFFF_FFFF` へ折り返します）。0 除算・0 剰余はクラッシュせず**安全に `0` を返します**（`7 / 0 == 0`、`7 % 0 == 0`）。

---

## 2. 変数と定数

```rust
word u64;

const MAX_HP = 100;

fn example() -> word {
    let base: word = 42;        // immutable variable
    let mut hp: word = MAX_HP;  // mutable variable
    hp = hp - 15;
    hp += 5;                    // compound assignment (+=, -=, *=, /=, %=)
    return base + hp;
}
```

---

## 3. 関数・型認識 `print`・`assert`（`v1.5.2`）

すべての引数と戻り値には型（通常は `word` または宣言済みの `struct`）を明示する必要があります。

```rust
word u64;

fn add(a: word, b: word) -> word {
    return a + b;
}

// 再帰呼び出しはそのまま動作します
fn fact(n: word) -> word {
    if n <= 1 {
        return 1;
    } else {
        return n * fact(n - 1);
    }
}

fn main() -> word {
    print("hello");        // v1.5.2 型認識 print: 文字列 "hello" をそのまま出力
    print(add(10, 20));    // 整数 30 を出力
    assert(fact(6) == 720); // 偽なら失敗行を stderr へ出力し非ゼロ終了（ネイティブ＆--fir）
    return 0;
}
```

- **型認識 `print(...)`（`v1.5.2`）**: `print("hello")` は実際の文字列テキスト（`hello`）を、`print(n)` は整数値を出力します。
- **`assert(cond)` 組み込み（`v1.5.2`）**: `cond` が `0`（偽）のとき、失敗したソース行を `stderr` へ出力して非ゼロの終了コードで終了します。ネイティブビルドと `--fir` Poly-VM ビルドの双方で動作します。

---

## 4. 制御フロー

### `if` / `else`
`if` 内で値を返したり代入したりする場合は、両分岐のスタックバランスを保つため必ず `else` 節を併記してください。

```rust
word u64;

fn clamp(x: word, max_v: word) -> word {
    let mut out: word = x;
    if x > max_v {
        out = max_v;
    } else {
        out = x;
    }
    return out;
}
```

### `while` ループ
```rust
word u64;

fn sum_to(n: word) -> word {
    let mut i: word = 1;
    let mut total: word = 0;
    while i <= n {
        total += i;
        i += 1;
    }
    return total;
}
```
> **注記（`v1.4.8`–`v1.4.9`）:** `max <N>` を指定しないすべての `.jds` `while` ループ（`v1.4.8` の `word u64;` に続き、`v1.4.9` で `word u8;` も対応）は `1,000,000,000` 上限＋早期 `:break;` へローワリングされ、エンクレーブ／VM／ネイティブのいずれでも従来の 255 回上限なしで動作します（エンクレーブ内の暴走ループは 255 回目で黙って戻らず 100 万命令フューエル制限へクリーンに到達します）。

### `for` ループ（`..` と `step`）
```rust
word u64;

fn sum_even(limit: word) -> word {
    let mut s: word = 0;
    for i in 0..limit step 2 {
        s += i;
    }
    return s;
}
```

### `match`（`v1.5.2` 式・文・ワイルドカード `_`・マルチパターン `|`）
`match` は式としても文としても記述でき、`_` ワイルドカード、`|` マルチパターン、末尾カンマ、`enum` バリアント（`S::B` および `S.B`）に対応し、判定対象式（scrutinee）の**単一評価**を保証します。

```rust
word u64;

enum State {
    Idle,
    Moving,
    Attack,
    Dead,
}

fn enemy_points(s: word) -> word {
    let pts: word = match s {
        State::Idle | State::Moving => 50,
        State.Attack => 150,
        _ => 10,
    };
    return pts;
}
```

---

## 5. 演算子と短絡評価セマンティクス（`v1.5.2`）

| カテゴリ | 演算子 |
|---|---|
| 算術 | `+`, `-`, `*`, `/`, `%`（符号なしラップアラウンド；`x / 0 == 0`, `x % 0 == 0`） |
| ビット | `&`, `|`, `^`, `<<`, `>>` |
| 比較 | `==`, `!=`, `<`, `<=`, `>`, `>=` |
| 論理 | `&&`, `||`, `!`（`v1.5.2` **真の短絡評価**） |
| 複合代入 | `+=`, `-=`, `*=`, `/=`, `%=` |

> **補足（`v1.5.2`）:**
> - **真の短絡評価 `&&` / `||`**: 左辺だけで結果が確定する場合、右辺は**一切評価されません**。
> - **符号なしラップアラウンド＆安全な 0 除算**: `word u64;`（および `word u8;`）は符号なしラップアラウンド演算であり、`0` による除算または剰余はクラッシュせず安全に `0` を返します（`7 / 0 == 0`）。

---

## 6. 構造体・列挙型・`impl` メソッド（ゼロオーバーヘッド SROA、`v1.5.2`）

`struct` 値と `impl` メソッド（`self`・フィールド参照／書き換え・末尾カンマ）は `runtime/fir_surface_desugar.c` により**ゼロオーバーヘッド SROA（集約体のスカラー置換）**で展開され、`word u64`・`word u8`・ネイティブ・`--fir`・`--vm-fast`・Variant Forge のすべてでそのまま動作します。`enum` 定数は `S::B` と `S.B` の両記法に対応します。

```rust
word u64;

struct Point {
    x: word,
    y: word,
}

enum State {
    Idle,
    Moving,
    Dead,
}

impl Point {
    fn manhattan(self) -> word {
        return self.x + self.y;
    }
}

fn demo() -> word {
    let mut p = Point { x: 3, y: 4, };
    p.x = p.x + 1;
    let st: word = State::Moving;
    assert(st == State.Moving);
    return p.manhattan(); // 8
}
```

---

## 7. 固定長配列（`N <= 64`）＆ 組み込み動的バッファ（`v1.5.2`）

### スタック固定長配列（`N <= 64`・境界安全）
固定長配列はスタック上でスカラー展開され、境界安全な添字アクセスを提供します（最大 **`N <= 64`** 要素）。

```rust
word u64;

fn sum_arr() -> word {
    let mut a = [0; 8];
    let b: [word; 4] = [1, 2, 3, 4];
    a[0] = b[2];
    a[1] = b.len();
    return a[0] + a[1]; // 3 + 4 = 7
}
```

### 組み込み動的バイトバッファ（`bytes_*_u16` — `--with-stdlib` 不要）
実行時サイズや `N > 64` のバッファには、`bytes_new_u16` / `bytes_get_u16` / `bytes_set_u16` / `bytes_len_u16` 組み込み関数を使用できます（`v1.5.2` では **`--with-stdlib` なしでも**動作します）。

```rust
word u64;

fn buf_demo() -> word {
    let buf: word = bytes_new_u16(256);
    bytes_set_u16(buf, 10, 42);
    assert(bytes_len_u16(buf) == 256);
    return bytes_get_u16(buf, 10); // 42
}
```

---

## 8. 厳密な意味診断（`v1.5.2` — `check`・`build`・`run`）

- **正確な `file:line:col` 構文エラー位置**: 従来の汎用 `1:1: surface normalization failed` に代わり、正確なファイル・行・列を報告します。
- **`E3001`（呼び出し引数個数チェック）**: `fn add(a, b)` に対する `add(1)` のような引数不一致を `check` と `build` の双方で検出します。
- **`E3002`（静的スコープ未定義変数チェック）**: C コード生成前の `check` 段階で `nope` のような未定義識別子を検出します。

---

## 9. 構文横断インポート

`.jds` ファイルからは、`.jds`・`.jai`・`.jud`・`.j9` のいずれで書かれた関数も直接インポートできます。

```rust
import "math_util.jai";
import "secret.j9";
```

---

## 10. 予約語（変数名に使用不可）

以下のキーワードは変数名や引数名として使用しないでください。
`fn`, `let`, `mut`, `const`, `return`, `if`, `else`, `while`, `for`, `in`, `step`, `match`, `struct`, `enum`, `impl`, `type`, `word`, `print`, `import`, `dynamic`, `repeat`, `snapshot`, `true`, `false`, `break`, `continue`, `assert`。

*（例：`step` の代わりに `vel` や `stride` を使用してください。）*
