**日本語** · [English](JDS-Language-Reference) · [한국어](JDS-Language-Reference-ko)

# JDS 言語リファレンス（Tier 1 — Heaven）

`.jds` は Judecca FIR における人間向けのメイン構文です。Rust、TypeScript、C、または JavaScript を読んだことがあれば、5 分ほどで馴染めます。

---

## 1. ワード幅（`word u8;` vs `word u64;`）

デフォルトでは、`.jds` ファイルは **8 ビットの `word`**（`0..255`）を使用します。  
通常のアプリケーション、座標、色コード、大きな数値を扱う場合は、**1 行目**に **`word u64;`** を記述してください。

```rust
word u64;

fn main() -> word {
    let width: word = 480;
    let crimson: word = 0xC41A28;
    return width + crimson;
}
```

> **ヒント:** `E1001: ... 0..255` というエラーが出た場合は、ファイル先頭に `word u64;` を書き忘れています！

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

## 3. 関数と出力（`print`）

すべての引数と戻り値には型（通常は `word`）を明示する必要があります。

```rust
word u64;

fn add(a: word, b: word) -> word {
    return a + b;
}

// Recursion works out of the box
fn fact(n: word) -> word {
    if n <= 1 {
        return 1;
    } else {
        return n * fact(n - 1);
    }
}

print(add(10, 20));
print(fact(6));
```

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

### `match`
```rust
word u64;

fn enemy_points(kind: word) -> word {
    match kind {
        0 => 50,
        1 => 80,
        2 => 150,
        _ => 10,
    }
}
```

---

## 5. 演算子

| カテゴリ | 演算子 |
|---|---|
| 算術 | `+`, `-`, `*`, `/`, `%` |
| ビット | `&`, `|`, `^`, `<<`, `>>` |
| 比較 | `==`, `!=`, `<`, `<=`, `>`, `>=` |
| 論理 | `&&`, `||`, `!` |
| 複合代入 | `+=`, `-=`, `*=`, `/=`, `%=` |

> **補足:** ハードニングビルドでは、`0` による除算または剰余はクラッシュせず安全に `0` として評価されます。

---

## 6. 構造体・列挙型・`impl`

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
```

---

## 7. 構文横断インポート

`.jds` ファイルからは、`.jds`・`.jai`・`.jud`・`.j9` のいずれで書かれた関数も直接インポートできます。

```rust
import "math_util.jai";
import "secret.j9";
```

---

## 8. 予約語（変数名に使用不可）

以下のキーワードは変数名や引数名として使用しないでください。
`fn`, `let`, `mut`, `const`, `return`, `if`, `else`, `while`, `for`, `in`, `step`, `match`, `struct`, `enum`, `impl`, `type`, `word`, `print`, `import`, `dynamic`, `repeat`, `snapshot`, `true`, `false`, `break`, `continue`, `assert`。

*（例：`step` の代わりに `vel` や `stride` を使用してください。）*
