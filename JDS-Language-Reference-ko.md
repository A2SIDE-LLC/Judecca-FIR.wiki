[日本語](JDS-Language-Reference-ja) · [English](JDS-Language-Reference) · **한국어**

# JDS 언어 레퍼런스 (Tier 1 — Heaven)

`.jds`는 Judecca FIR에서 사람이 읽기 쉽게 설계된 기본 문법입니다. Rust, TypeScript, C 또는 JavaScript를 접해 보았다면 5분 만에 익숙해질 수 있습니다.

---

## 1. 워드 너비 (`word u8;` vs `word u64;`)

기본적으로 `.jds` 파일은 **8비트 `word`**(`0..255`)를 사용합니다.  
일반 앱, 좌표, 색상 코드, 큰 숫자를 다루려면 **첫 줄**에 **`word u64;`**를 선언하세요.

```rust
word u64;

fn main() -> word {
    let width: word = 480;
    let crimson: word = 0xC41A28;
    return width + crimson;
}
```

> **팁:** `E1001: ... 0..255` 오류가 발생했다면 파일 맨 위에 `word u64;`를 빠뜨린 것입니다!

---

## 2. 변수와 상수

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

## 3. 함수와 출력 (`print`)

모든 매개변수와 반환 타입에는 타입(보통 `word`)을 명시해야 합니다.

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

## 4. 제어 흐름

### `if` / `else`
`if` 내부에서 값을 반환하거나 대입할 때는 양쪽 분기의 스택 균형을 유지하도록 반드시 `else` 분기를 함께 작성하세요.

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

### `while` 반복문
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
> **참고 (`v1.4.8`–`v1.4.9`):** `max <N>`을 지정하지 않은 모든 `.jds` `while` 반복문(`v1.4.8`의 `word u64;`에 이어 `v1.4.9`에서 `word u8;`까지 모두 포함)이 `1,000,000,000` 상한 + 조기 `:break;`로 내려가므로 엔클레이브·VM·네이티브 모두 기존 255회 상한 없이 정확히 동작합니다(엔클레이브의 폭주 루프도 255회째에 조용히 반환하지 않고 100만 명령 연료 한도에 깔끔히 도달합니다).

### `for` 반복문 (`..` 및 `step`)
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

## 5. 연산자

| 분류 | 연산자 |
|---|---|
| 산술 | `+`, `-`, `*`, `/`, `%` |
| 비트 | `&`, `|`, `^`, `<<`, `>>` |
| 비교 | `==`, `!=`, `<`, `<=`, `>`, `>=` |
| 논리 | `&&`, `||`, `!` |
| 복합 대입 | `+=`, `-=`, `*=`, `/=`, `%=` |

> **참고:** 강화(hardened) 빌드에서는 `0`으로 나누거나 나머지를 구해도 크래시하지 않고 안전하게 `0`으로 평가됩니다.

---

## 6. 구조체, 열거형 및 `impl`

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

## 7. 교차 문법 임포트

`.jds` 파일에서는 `.jds`, `.jai`, `.jud`, `.j9` 중 어떤 문법으로 작성된 함수든 직접 임포트할 수 있습니다.

```rust
import "math_util.jai";
import "secret.j9";
```

---

## 8. 예약어 (변수 이름으로 사용 금지)

다음 키워드는 변수나 매개변수 이름으로 사용하지 마세요.
`fn`, `let`, `mut`, `const`, `return`, `if`, `else`, `while`, `for`, `in`, `step`, `match`, `struct`, `enum`, `impl`, `type`, `word`, `print`, `import`, `dynamic`, `repeat`, `snapshot`, `true`, `false`, `break`, `continue`, `assert`.

*(예: `step` 대신 `vel`이나 `stride`를 사용하세요!)*
