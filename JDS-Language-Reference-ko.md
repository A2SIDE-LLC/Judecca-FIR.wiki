[日本語](JDS-Language-Reference-ja) · [English](JDS-Language-Reference) · **한국어**

# JDS 언어 레퍼런스 (Tier 1 — Heaven, `v1.5.2`)

`.jds`는 Judecca FIR에서 사람이 읽기 쉽게 설계된 기본 문법입니다. Rust, TypeScript, C 또는 JavaScript를 접해 보았다면 5분 만에 익숙해질 수 있습니다. **`v1.5.2`**의 표층 디슈거러(`runtime/fir_surface_desugar.c`)는 제로 오버헤드 SROA `struct`/`impl`, `enum`/`match`, 스택 확장 고정 배열(`N <= 64`) + 내장 `bytes_*_u16` 동적 버퍼, 진정한 단락 평가 `&&`/`||`, `assert(cond)`, 타입 인식 `print(...)`, 그리고 엄격한 의미 진단(`file:line:col`, `E3001`, `E3002`)을 모두 지원합니다.

---

## 1. 워드 너비와 부호 없는 산술 (`word u8;` vs `word u64;`)

기본적으로 `.jds` 파일은 **부호 없는 8비트 `word`**(`0..255`, 256 모듈로 랩어라운드 산술)를 사용합니다.  
일반 앱, 좌표, 색상 코드, 큰 숫자를 다루려면 **첫 줄**에 **`word u64;`**(**부호 없는 64비트 랩어라운드 산술**, `0..2^64-1`)를 선언하세요.

```rust
word u64;

fn main() -> word {
    let width: word = 480;
    let crimson: word = 0xC41A28;
    return width + crimson;
}
```

> **팁:** `E1001: ... 0..255` 오류가 발생했다면 파일 맨 위에 `word u64;`를 빠뜨린 것입니다!
>
> **산술 의미론:** `word u8;`과 `word u64;` 모두 **부호 없는 랩어라운드 산술**을 따릅니다(예: `0 - 1`은 `u8`에서 `255`, `u64`에서 `0xFFFF_FFFF_FFFF_FFFF`로 감싸집니다). `0`으로 나누기와 나머지는 크래시 없이 **안전하게 `0`을 반환**합니다(`7 / 0 == 0`, `7 % 0 == 0`).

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

## 3. 함수, 타입 인식 `print` 및 `assert` (`v1.5.2`)

모든 매개변수와 반환 타입에는 타입(보통 `word` 또는 선언한 `struct`)을 명시해야 합니다.

```rust
word u64;

fn add(a: word, b: word) -> word {
    return a + b;
}

// 재귀 호출 기본 지원
fn fact(n: word) -> word {
    if n <= 1 {
        return 1;
    } else {
        return n * fact(n - 1);
    }
}

fn main() -> word {
    print("hello");        // v1.5.2 타입 인식 print: 문자열 "hello" 그대로 출력
    print(add(10, 20));    // 정수 30 출력
    assert(fact(6) == 720); // 거짓이면 실패 줄을 stderr에 출력 후 0이 아닌 코드로 종료 (네이티브 & --fir)
    return 0;
}
```

- **타입 인식 `print(...)` (`v1.5.2`)**: `print("hello")`는 실제 문자열 텍스트(`hello`)를, `print(n)`은 정수 값을 출력합니다.
- **`assert(cond)` 내장 함수 (`v1.5.2`)**: `cond`가 `0`(거짓)이면 실패한 소스 줄을 `stderr`에 출력하고 0이 아닌 종료 코드로 즉시 종료합니다. 네이티브 빌드와 `--fir` Poly-VM 빌드 모두에서 똑같이 동작합니다.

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

### `match` (`v1.5.2` 표현식·문장, `_` 와일드카드, `|` 다중 패턴)
`match`는 표현식과 문장 형식을 모두 지원하며 `_` 와일드카드, `|` 다중 패턴, 후행 쉼표, `enum` 변형(`S::B` 및 `S.B`)을 사용할 수 있고, 검사 대상(scrutinee) 표현식을 **정확히 1회만 평가**합니다.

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

## 5. 연산자 및 단락 평가 의미론 (`v1.5.2`)

| 분류 | 연산자 |
|---|---|
| 산술 | `+`, `-`, `*`, `/`, `%` (부호 없는 랩어라운드; `x / 0 == 0`, `x % 0 == 0`) |
| 비트 | `&`, `|`, `^`, `<<`, `>>` |
| 비교 | `==`, `!=`, `<`, `<=`, `>`, `>=` |
| 논리 | `&&`, `||`, `!` (`v1.5.2` **진정한 단락 평가**) |
| 복합 대입 | `+=`, `-=`, `*=`, `/=`, `%=` |

> **참고 (`v1.5.2`):**
> - **진정한 단락 평가 `&&` 및 `||`**: 왼쪽 피연산자만으로 결과가 결정되면 오른쪽 피연산자는 **절대 평가하지 않습니다**.
> - **부호 없는 랩어라운드 & 안전한 나눗셈**: `word u64;`(및 `word u8;`)는 부호 없는 랩어라운드 산술을 따르며, `0`으로 나누거나 나머지를 구해도 크래시하지 않고 안전하게 `0`을 반환합니다(`7 / 0 == 0`).

---

## 6. 구조체, 열거형 및 `impl` 메서드 (제로 오버헤드 SROA, `v1.5.2`)

`struct` 값과 `impl` 메서드(`self`, 필드 읽기·수정, 후행 쉼표)는 `runtime/fir_surface_desugar.c`에서 **제로 오버헤드 SROA(Scalar Replacement of Aggregates)**로 변환되어 `word u64`·`word u8`, 네이티브, `--fir`, `--vm-fast`, Variant Forge 전반에서 그대로 동작합니다. `enum` 상수는 `S::B`와 `S.B` 표기를 모두 지원합니다.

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

## 7. 고정 크기 배열 (`N <= 64`) 및 내장 동적 버퍼 (`v1.5.2`)

### 스택 고정 크기 배열 (`N <= 64`, 경계 안전)
고정 크기 배열은 스택 위에서 스칼라로 펼쳐지며 경계 안전 인덱싱을 제공합니다(최대 **`N <= 64`**개 원소).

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

### 내장 동적 바이트 버퍼 (`bytes_*_u16` — `--with-stdlib` 불필요)
런타임에 크기가 결정되거나 `N > 64`인 버퍼에는 `bytes_new_u16` / `bytes_get_u16` / `bytes_set_u16` / `bytes_len_u16` 내장 함수를 사용하세요(`v1.5.2`에서는 **`--with-stdlib` 없이도** 동작합니다).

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

## 8. 엄격한 의미 진단 (`v1.5.2` — `check`, `build`, `run`)

- **정확한 `file:line:col` 구문 오류 위치**: 기존 범용 `1:1: surface normalization failed` 대신 정확한 파일·줄·열 위치를 보고합니다.
- **`E3001` (호출 인자 개수 검사)**: `fn add(a, b)`에 `add(1)`을 호출하는 등 인자 수 불일치를 `check`와 `build` 양쪽에서 잡아냅니다.
- **`E3002` (렉시컬 스코프 미정의 변수 검사)**: C 코드젠 전에 `check`에서 `nope` 같은 미정의 식별자를 즉시 보고합니다.

---

## 9. 교차 문법 임포트

`.jds` 파일에서는 `.jds`, `.jai`, `.jud`, `.j9` 중 어떤 문법으로 작성된 함수든 직접 임포트할 수 있습니다.

```rust
import "math_util.jai";
import "secret.j9";
```

---

## 10. 예약어 (변수 이름으로 사용 금지)

다음 키워드는 변수나 매개변수 이름으로 사용하지 마세요.
`fn`, `let`, `mut`, `const`, `return`, `if`, `else`, `while`, `for`, `in`, `step`, `match`, `struct`, `enum`, `impl`, `type`, `word`, `print`, `import`, `dynamic`, `repeat`, `snapshot`, `true`, `false`, `break`, `continue`, `assert`.

*(예: `step` 대신 `vel`이나 `stride`를 사용하세요!)*
