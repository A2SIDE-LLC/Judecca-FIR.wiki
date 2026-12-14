[日本語](5-Tier-Syntax-ja) · [English](5-Tier-Syntax) · **한국어**

# 5계층 문법 가이드

Judecca FIR는 동일한 표준 `.jud` 코어 및 바이트코드 IR로 정규화되는 **완전 상호 운용 가능한 5가지 표층 문법**을 지원합니다. 어떤 계층에서든 다른 계층으로 작성된 함수를 임포트해 호출할 수 있습니다.

## 5계층 문법 개요

| 계층 | 이름 | 확장자 | 대상 사용자 | 스타일 |
|---|---|---|---|---|
| **Tier 1** | **Heaven** | `.jds` | 사람 개발자 | 친숙한 Rust/TypeScript 스타일 구조화 문법 (`fn`, `let`, `if/else`, `while`, `for`, `struct`, `enum`, `match`) |
| **Tier 2** | **Purgatory** | `.jai` | AI 에이전트 / LLM | 모호성 없는 생성과 AST 편집에 적합한 S-표현식(Lisp 스타일) 문법 |
| **Tier 3** | **Core** | `.jud` | 컴파일러 및 VM 코어 | 스택 기반 후위 표기법 (`%u8;` / `%u64;`, 상태 연산자 `~`, `snapshot`, 자기 수정 슬롯) |
| **Tier 4** | **Inferno** | `.j9` | 시각적 난독화 | 표준 `.jud`의 룬 미로 인코딩 |
| **Tier 5** | **Ghost** | `.j9` (스텔스) | 비가시 스테가노그래피 | 영폭 문자 / 이체자 선택자(Variation Selector) 기반 비가시 유니코드 인코딩 |

## 나란히 비교하기 (`gcd`)

### Tier 1 — `.jds` (Heaven)
```rust
fn gcd(a: word, b: word) -> word {
    if b > 0 {
        return gcd(b, a % b);
    } else {
        return a;
    }
}
```

### Tier 2 — `.jai` (Purgatory)
```lisp
(judecca-ai 1
  (word u8)
  (fn gcd ((a word) (b word)) word
    (if (> b 0)
      (call gcd b (% a b))
      a)))
```

### Tier 3 — `.jud` (Core Stack)
```text
%u8;
:gcd<a:word b:word> -> word {
    b 0 > ?{ b a b % :gcd }:{ a };
};
```

## 무손실 트랜스파일

단일 명령으로 어떤 파일이든 다른 계층으로 변환할 수 있습니다.

```bash
judecca transpile app.jds --to jai -o app.jai
judecca transpile app.jds --to jud -o app.jud
judecca transpile app.jds --to j9 -o app.j9
judecca transpile app.jds --to j9-stealth -o app_ghost.j9
judecca transpile app_ghost.j9 --to jds -o restored.jds
```

## 64비트 모드 (`word u64;`)

기본적으로 `.jud`/`.jds`는 8비트 `word`(`%u8;`, `0..255`)로 동작합니다. 좌표, RGB 색상, 큰 카운터 등 전체 64비트 부호 없는 정수를 사용하려면 `.jds` 파일 맨 위에 `word u64;`(`.jud`에서는 `%u64;`)를 선언하세요.

```rust
word u64;
fn main() -> word {
    let color: word = 0xC41A28;
    return color;
}
```
