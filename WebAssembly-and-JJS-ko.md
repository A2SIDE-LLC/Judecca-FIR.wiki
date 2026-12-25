[日本語](WebAssembly-and-JJS-ja) · [English](WebAssembly-and-JJS) · **한국어**

# WebAssembly 1.0 (`--target wasm32`) 및 `.jjs` 웹 프론트엔드 (`v1.6.0`)

`judeccaFIR 1.6.0`은 Linux x86-64 ELF64, Windows PE32+ `.exe`, ARM64 Linux ELF64, Apple Silicon ARM64 Mach-O에 이은 **다섯 번째 네이티브 타깃**으로 **WebAssembly 1.0(`.wasm`)**을 지원하며, JavaScript 친화적인 **`.jjs`** 웹 프론트엔드(및 [Variant Forge](Variant-Forge-ko) Mode B 파생 언어 완전 지원), 단일 명령 브라우저 번들러 **`--web-out <dir>`**, `--forge-seed` **3종 WASM 상수 분할 패밀리**(`F0` XOR, `F1` ADD/SUB, `F2` 혼합 XOR+ADD) 및 **`v1.5.0`–`v1.6.0` Variant Forge 커스텀 와이어·컨테이너 매직**, Tier 2 **`--fir-shield` 스트리밍 V5 (서버 호스팅 `FWM5` X25519 `.firwasm` + 233 B 디코이 전용 `app.wasm` + 128비트 Tardos 공모 저항 워터마킹, `session_key` JSON 미포함) + `firl-web-serve` V5**, 그리고 Tier 3 **`--target wasm32 --fir-enclave` (`POST /rpc` + `v1.6.0` 적응형 프로브 잠금 `--enclave-probe-limit`, 브라우저 내 비밀 로직 0 B)**을 제공합니다.

---

## 1. Zero-Rust / Zero-LLVM / Zero-Emscripten WASM 1.0 에미터

Judecca FIR는 순수 `.jud` 컴파일러 백엔드에서 표준 **WebAssembly 1.0** 바이너리 모듈을 직접 생성합니다.

- **외부 툴체인 불필요**: Rust(`wasm32-unknown-unknown` / `wasm-pack`), LLVM, Emscripten, `wasm-ld`, Node/npm 번들러가 전혀 필요하지 않습니다.
- **초경량 바이너리**: 일반적인 모듈이 **약 455 B – 955 B** 크기의 `.wasm` 바이너리로 직접 출력됩니다.
- **타깃 별칭 지원**: `--target wasm32`, `--target wasm`, `--target wasm32-unknown-unknown` 모두 사용할 수 있습니다.
- **이중 문법 지원**: 표준 Rust 스타일 **`.jds`**와 JS 친화적 **`.jjs`** 소스 파일 모두 `.wasm`으로 컴파일됩니다.

```bash
# .jds에서 약 455 B–955 B 크기의 단독 WebAssembly 1.0 바이너리 직접 생성
./judeccaFIR build examples/wasm_math.jds --target wasm32 -o wasm_math.wasm

# 지원하는 타깃 별칭:
#   --target wasm32
#   --target wasm
#   --target wasm32-unknown-unknown
```

---

## 2. `.jjs` JS 친화적 웹 문법

`.jds`와 함께 `judeccaFIR 1.6.0`은 익숙한 JavaScript 스타일 문법의 **`.jjs`** 파일을 지원하며, 이를 WebAssembly 1.0으로 직접 컴파일합니다.

- **선언 및 함수**: `function name(a, b) { ... }`, `let x = ...;`, `const C = ...;`
- **제어문**: `if (...) { ... } else { ... }`, `while (...) { ... }`, `for (let i = 0; i < n; i = i + 1) { ... }`

### 내장 웹 · Canvas 2D · 보안 인트린식

| 내장 함수 | 시그니처 | 설명 |
|---|---|---|
| `web_clear` | `web_clear(rgb)` | 24비트 RGB 16진수 색상(예: `0x0b1020`)으로 `<canvas>` 전체를 지움 |
| `web_rect` | `web_rect(x, y, w, h, rgb)` | `(x, y)` 위치에 크기 `(w, h)`와 24비트 RGB 색상으로 채워진 사각형 그리기 |
| `web_circle` | `web_circle(x, y, r, rgb)` | (`v1.4.0`) 중심 `(x, y)`, 반지름 `r`, 24비트 RGB 색상으로 채워진 원 그리기 |
| `web_line` | `web_line(x1, y1, x2, y2, w, rgb)` | (`v1.4.0`) `(x1, y1)`에서 `(x2, y2)`까지 선 굵기 `w`와 24비트 RGB 색상으로 직선 그리기 |
| `web_tri` | `web_tri(x1, y1, x2, y2, x3, y3, rgb)` | (`v1.4.0`) 세 꼭짓점과 24비트 RGB 색상으로 채워진 삼각형 그리기 |
| `web_alpha` | `web_alpha(a_255)` | (`v1.4.0`) 이후 Canvas 2D 그리기에 적용할 전역 투명도(`0`=완전 투명, `255`=완전 불투명) 설정 |
| `web_log` | `web_log(value)` | 64비트 정수 값을 브라우저/호스트 콘솔에 출력 |
| `web_domain_hash` | `web_domain_hash() -> u64` | 현재 브라우저 호스트명의 64비트 FNV-1a 해시 반환 |
| `web_arr_set` | `web_arr_set(idx, val)` | (`v1.2.9`) WASM 선형 메모리(`4096..36856`)의 4096-슬롯 경계 검사 64비트 배열에 값 쓰기 |
| `web_arr_get` | `web_arr_get(idx) -> u64` | (`v1.2.9`) WASM 선형 메모리(`4096..36856`)의 4096-슬롯 경계 검사 64비트 배열에서 값 읽기 |
| `web_slot_add` | `web_slot_add(slot, delta) -> u64` | (`v1.2.9`) 상태 슬롯에 대해 Read-Modify-Write 덧셈(`slot += delta`) 수행 |
| `fir_decoy_guard` | `fir_decoy_guard(expected_hash) -> u64` | 현재 도메인 해시가 `expected_hash`와 일치하면 `1`, 불일치하면 예외 없이 조용히 `0` 반환 |
| `fir_forge_id` | `fir_forge_id() -> u64` | 현재 `.wasm` 빌드에 내장된 64비트 Personal Forge(`FIRF1`) 식별자 반환 |

### `v1.4.0` Canvas 2D 신규 도형 예제 (`web_circle`, `web_line`, `web_tri`, `web_alpha`)

```js
function draw_badge() {
    web_clear(0x0b1020);
    web_alpha(255);
    web_tri(160, 40, 260, 200, 60, 200, 0x38bdf8);   // 불투명 시안 삼각형
    web_line(60, 220, 260, 220, 4, 0xf59e0b);        // 4px 골드 밑줄
    web_alpha(140);                                  // 약 55% 반투명
    web_circle(160, 145, 52, 0xe2e8f0);              // 반투명 원 오버레이
    web_alpha(255);
}
```

### 자동 호스트 입력 슬롯 · WebGL2 · 커스텀 섹션 (`v1.2.9`)

- **마우스/키보드 자동 호스트 입력 바인딩**: `loader.js`는 브라우저의 포인터 및 키보드 상태를 고정 상태 슬롯에 자동 반영하여 `.jjs`/WASM에서 바로 읽을 수 있습니다.
  - `slot 2` = `mouse_x`
  - `slot 3` = `mouse_y`
  - `slot 12` = `last_key_code`
  - `slot 13` = `mouse_down`
- **옵트인 WebGL2 렌더링**: `loader.js` 로드 전에 `window.FIR_WEBGL2 = true`를 설정하면 기본 Canvas 2D 대신 WebGL2 렌더링 경로를 사용합니다.
- **W3C WASM 커스텀 섹션 (`"judecca.note"`)**: `--target wasm32` 빌드 시 `--embed-note <text>` 또는 `--embed-note-file <path>`를 지정하면 실행에 영향을 주지 않는 표준 W3C WebAssembly 커스텀 섹션 `"judecca.note"`로 메타데이터나 라이선스 문구를 삽입할 수 있습니다.

---

## 3. `--web-out <dir>` 브라우저 번들 생성기

`--target wasm32`와 `--web-out <dir>`을 함께 지정하면 바로 서빙할 수 있는 최소 브라우저 번들이 한 번에 생성됩니다.

```bash
./judeccaFIR build examples/web_demo.jjs --target wasm32 --web-out dist_web
```

`dist_web/` 디렉터리에 제로 의존성 파일 3개가 생성됩니다.

| 파일 | 역할 |
|---|---|
| `app.wasm` | 컴파일된 WebAssembly 1.0 바이너리 (약 455 B – 955 B) |
| `loader.js` | Canvas 2D(`web_clear`, `web_rect`), `web_log`, `web_domain_hash` 호스트 임포트를 `fir_entry(domain_hash)`에 연결하는 최소 로더 |
| `index.html` | `<canvas>`만으로 구성된 최소 호스트 HTML 페이지 |

정적 HTTP 서버로 즉시 미리 볼 수 있습니다.

```bash
python3 -m http.server -d dist_web 8080
# 브라우저에서 http://localhost:8080 열기
```

---

## 4. Personal Forge (`FIRF1`) 및 무음 도메인 바인딩 디코이 게이트

### 빌드별 고유 `.wasm` (`JUDECCA_FIR_FORGE_KEY` & `fir_forge_id()`)

모든 WebAssembly 빌드는 **Personal Forge(`FIRF1`)**와 통합됩니다.

- 빌드 시 `--seed` / `JUDECCA_FIR_FORGE_KEY`(64자리 16진수 / 256비트 키)를 설정하면 빌드별 상수 난독화와 빌더 고유 식별자가 적용됩니다. `v1.4.7`의 `--fir-shield` 빌드에서 `--seed`를 생략하면 `/dev/urandom` 난수 `forge_id`가 자동 생성됩니다.
- **`v1.4.12`**부터 **`--forge-seed`**로 단조한 비공개 컴파일러(`./my_judeccaFIR`)로 빌드하면 **3종 WASM 상수 분할 패밀리**(`F0` XOR, `F1` ADD/SUB, `F2` 혼합 XOR+ADD) 중 하나가 컴파일러의 WASM 에미터에 직접 내장됩니다(상세: [Personal Forge (FIRF1)](Personal-Forge-ko)).
- 동일한 `.jds` / `.jjs` 소스라도 `JUDECCA_FIR_FORGE_KEY`가 다르면 **런타임 동작은 동일하지만 암호학적으로 고유한 `.wasm` 바이너리**가 생성됩니다.
- WebAssembly 모듈 내부에서 `fir_forge_id()`를 호출해 현재 빌드의 Forge 지문을 읽을 수 있습니다.

```bash
JUDECCA_FIR_FORGE_KEY="0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef" \
  ./judeccaFIR build examples/web_demo.jjs --target wasm32 --web-out dist_web
```

### 무음 도메인 바인딩 디코이 게이트 (`fir_entry` & `fir_decoy_guard`)

`loader.js`는 `window.location.hostname`을 64비트 FNV-1a로 해시하여 내보낸 `fir_entry(domain_hash)` 진입점에 전달합니다. 코드에서 `fir_decoy_guard(expected_hash)`를 호출하면 예외나 경고 없이 도메인 인가를 검증할 수 있습니다.

- **인가된 도메인**(예: `"localhost"` = `0xdb3f053403ad937a`): `fir_decoy_guard`가 `1`을 반환하고 실제 애플리케이션을 실행합니다.
- **비인가/복제된 도메인**: `fir_decoy_guard`가 예외 없이 조용히 `0`을 반환하므로, 그럴듯한 디코이 화면과 디코이 상태 코드를 출력하도록 분기할 수 있습니다.

---

## 5. Tier 2 WASM Shield V5 (`--fir-shield`), `firl-web-serve` V5 및 Tier 3 `--fir-enclave` (`v1.6.0`)

### Tier 2 — `--fir-shield` 스트리밍 V5 (233 B 디코이 전용 `app.wasm` + `FWM5` X25519 `.firwasm` + 128비트 Tardos 워터마크)

**`v1.4.7`–`v1.6.0`**의 `--target wasm32 --fir-shield`는 브라우저 배포 파일에서 복호화 키를 완전히 제거합니다(**브라우저 파일 내 복호화 키 0바이트**; `.jvar` Variant Forge 컴파일러로 빌드하면 `FWM5` 매직과 헤더 배치도 `.jvar` 기반 커스텀 와이어·컨테이너 매직과 `hdr_perm` `0..5`로 교체됩니다):

- **233 B 디코이 전용 `app.wasm`**: 비인가 브라우저에 내려가는 `app.wasm`에는 **사용자 함수와 코드가 0바이트**만 들어 있으므로 `main` 재익스포트나 `global 0` 1바이트 패치가 원천적으로 불가능합니다.
- **서버 호스팅 `.firwasm` (`FWM5`, `v1.4.11`+)**: WASM 상수를 분할·난독화한 서명 `.firwasm` 번들을 서버에 호스팅하며(`v1.4.12` `--forge-seed` 컴파일러 사용 시 **3종 내장 상수 분할 패밀리** `F0` XOR / `F1` ADD/SUB / `F2` 혼합 XOR+ADD 적용; 공개 웹루트에 정적 `payload.enc` 미배치), `loader.js`와 `firl-web-serve`가 **임시 X25519 키 교환**을 거쳐 세션 키를 합의합니다(HTTP `/lease` JSON 응답에 `session_key`가 **절대 포함되지 않으므로** 저장된 HAR/프록시 로그로 오프라인 복호화 불가; `Cache-Control: no-store`, 정적 `K_bin` 미전송).
- **128비트 Tardos 공모 저항 워터마크 (`firl-trace-watermark`, `v1.4.16`)**: `firl-web-serve`가 서버 RAM에서 `.wasm`에 **128개 실시간 Tardos 비밀-쌍 핑거프린트 사이트**를 각인합니다(`v1.4.11`의 사용자별 10바이트 SLEB128 분할 상수 워터마크를 강화). 두 고객(Alice + Bob)이 공모해 사본을 비교하고 서로 다른 바이트를 모두 지우거나 뒤섞더라도 실행이 유지되는 한 약 64개의 동일 위치가 온전히 살아남으며, `judeccaFIR firl-trace-watermark`가 단독 유출과 2인 공모 유출 모두 정수 Z-점수(`Z >= +3.80σ`, `libm` 미사용, 무고한 사용자 오탐 제로)로 유출 `user_id`를 특정해 즉시 철회할 수 있습니다.
- **난수 `forge_id`**: `--seed`를 생략하면 빌드마다 `/dev/urandom`에서 새 `forge_id`를 생성합니다.
- **브랜드 중립 및 무음 fail-closed 번들**: `--web-out --fir-shield`는 브랜드 중립적인 `<title>Service</title>`, 반응형 `<canvas>` 기본값, 거절 시 진단 정보를 노출하지 않고 조용히 멈추는 fail-closed `loader.js`, 그리고 선택적 암호화 `ui.enc`(AES-256-GCM)를 생성합니다.

```bash
./judeccaFIR build examples/web_demo.jjs --target wasm32 --fir-shield --web-out dist_web
./judeccaFIR firl-trace-watermark --dump leaked.wasm --key-hex "$KEY" --user-tokens-file users.txt
```

> **정직한 한계 (Tier 2):** 로컬 RAM에서 실행되는 WASM 코드는 맞춤형 브라우저/DevTools 도구를 쓰는 **인가된 사용자**가 여전히 덤프할 수 있습니다. 128비트 Tardos 워터마킹은 단독 유출과 2인 공모 유출 모두에 대한 `user_id` 귀속 추적(`firl-trace-watermark` 정수 Z-점수 `Z >= +3.80σ`)과 즉시 철회를 제공하며, 비밀 로직이 브라우저 RAM에 절대 들어가면 안 될 때는 아래의 **Tier 3 (`--target wasm32 --fir-enclave` / `POST /rpc`)**를 사용하세요.

### `firl-web-serve` V5 (브라우저용 스트리밍 V5 & Tier 3 `POST /rpc` 엔클레이브)

`--fir-shield`와 `firl-web-serve` V5를 결합해 인증된 `/api/lease-proof` 뒤에서 X25519 암호화 + 사용자별 실시간 워터마크가 적용된 `FWM5` `.firwasm` 모듈을 스트리밍하고, 필요 시 Tier 3 `.firsrv` v3 번들을 `POST /rpc`로 호스팅할 수 있습니다.

```bash
KEY="$(printf '%02x' $(seq 1 32))"
./judeccaFIR firl-web-serve \
  --bind 127.0.0.1:9444 \
  --key-hex "$KEY" \
  --origin https://app.example.com \
  --ttl 60 \
  --rate-limit 30
```

- **`--origin <origin>`**: 엄격한 CORS / `Origin` 헤더 검증으로 비인가 오리진의 리스 요청을 차단합니다.
- **`--ttl <seconds>`**: 짧은 리스 유효 기간을 지정합니다.
- **`--rate-limit <req/min>`**: IP별 속도 제한(HTTP `429` 응답)으로 자동 수집을 억제합니다.
- **보안 강화 (`v1.2.7–v1.6.0`)**: HTTP/FIRL 요청 스머글링(`Transfer-Encoding` 및 중복 `Content-Length`)을 거부하고, **5초 Slowloris 데드라인**, 서버 비밀 기반 키드 **HMAC-SHA256** `/lease` 증명(`FIRL_PROOF_SECRET` / `--proof-secret` / 임시 CSPRNG; `v1.4.4`부터 미인증 증명 거부; `v1.4.9`부터 `/lease`의 `"JUDECCA-WEB-LEASE-V3\0"`과 `POST /rpc`의 `"JUDECCA-WEB-RPC-V3\0"` 증명 도메인 분리), **OS CSPRNG IP 바인딩 난스**, 루프백 프록시 신뢰 미설정 시 위조 `X-Forwarded-For` / `CF-Connecting-IP` 무시, **`user_id`별 RPC 속도 제한 + `v1.6.0` 적응형 프로브 잠금(`--enclave-probe-limit N`, 기본 `32`/60초, 고유 인자 열거 스윕 시 HTTP `429`, 정상 반복 호출 무불이익)**, 상수 시간 비교 **`fir_ct_eq`**를 강제합니다.
- **백엔드 증명 엔드포인트 (`v1.4.5` `--web-out` `loader.js`)**: 구형 `proofMix`를 제거하고, `loader.js`가 `/api/lease-proof`(`window.__JUDECCA_LEASE_PROOF_URL__`로 재정의 가능, `credentials: 'include'`)에서 서명된 증명(또는 프록시 리스)을 받아옵니다. `FIRL_PROOF_SECRET`은 반드시 인증된 백엔드에만 보관하고 브라우저 JS에는 **절대** 포함하지 마세요.
- **리스 프록시 예제 (`v1.4.6`–`v1.6.0` `lease_proxy_example.py`)**: `--fir-lease`가 설정될 때(`--fir-shield` 빌드 포함) 생성됩니다. 기본 `127.0.0.1:19460`에서 동작하며 Bearer/쿠키 인증을 상수 시간으로 검증하고(불일치 시 `401`), `v1.4.8`부터 일치하는 `Origin` 헤더를 필수로 요구(누락·불일치 시 `403`)하며 `SESSION_TOKENS` 또는 `SESSION_TOKEN` + `ALLOWED_BIN_IDS`로 사용자별 `bin_id` 바인딩을 명시해야 하고, `v1.4.9`부터 `ThreadingHTTPServer`로 동작하며, 엄격한 `3.0 s` 전체 요청 wall-clock 데드라인(분산 slow-drip 고갈 방어)·`MAX_PER_IP = 4`·토큰별 `:lease` / `:rpc` 스코프 분리를 강제합니다. 공개 웹루트에서는 **절대** 제공하지 마세요.
- **Tier 3 — 서버 측 웹 원격 엔클레이브 (`--target wasm32 --fir-enclave` + `firl-web-serve` `POST /rpc`, `v1.4.10`–`v1.6.0`)**: 디코이 `app.wasm` + RPC `loader.js`를 생성하며, 순수 비밀 함수를 `0600` `HMAC-SHA256` 서명 `.firsrv` v3 바이트코드 번들(`--enclave-sign-key-hex` / `FIRL_ENCLAVE_KEY_HEX`; 자동 생성 키는 `--print-key-unsafe` 미지정 시 `--key-out <path>`(`0600`) 기본 필수; 구형 v1 제거, 미서명 v2는 `--allow-unsigned-enclave` 미지정 시 기본 거부; `FIR_ENCLAVE_FLAG_PUBLIC` 공개 허용 목록을 빌드 시 `--enclave-export <fn1,fn2>`로 지정하고 서버 측 `--allow-fn <id>`로 공개 내보내기와의 교집합으로 더 좁힐 수 있으며 비공개 함수로는 확장 불가)로 컴파일해 `firl-web-serve`의 **제로 시스템콜·100만 명령 연료 제한 샌드박스**에서 실행합니다(**`user_id`별 RPC 속도 제한 + `v1.6.0` 적응형 프로브 잠금 `--enclave-probe-limit N` 기본 `32`/60초, 고유 인자 스윕 시 HTTP `429`** 적용). 브라우저에는 `"JUDECCA-WEB-RPC-V3\0"` 세션 HMAC 인증 `POST /rpc` 스텁만 전달되므로 **비밀 함수가 0바이트**도 브라우저에 도달하지 않습니다. *(정직한 한계: 적응형 프로브 잠금은 단시간 오라클 수집을 막지만, 단일 `u8` 인자처럼 매우 좁은 입력 도메인의 저속·분산 블랙박스 질의 노출 자체를 없앨 수는 없으므로 넓은 입력·컨텍스트와 속도 제한을 함께 설계하세요.)*
- 네이티브 Tier 2 워터마크 스트리밍 V5(`firl-serve` + `firl-keygen` + `firl-trace-watermark`)와 Tier 3 `--fir-enclave`는 [3티어 보안, 스트리밍 V5 & 엔클레이브](FIR2-Shield-and-Server-Lease-ko)를 참고하세요.

---

## 6. 순수 예제

### 예제 A: 순수 `.jds` 수학 모듈 (`examples/wasm_math.jds`)

Rust 0% · LLVM 0%로 `fib(20)`과 결정론적 비트 체크섬을 계산하는 순수 `.jds` 모듈입니다.

```jds
// JUDECCA FIR - Pure .jds WebAssembly 1.0 Math Demo
// Computes Fibonacci(20) + deterministic bitwise checksum with zero Rust / zero LLVM.

fn fib(n: u64) -> u64 {
    if n <= 1 {
        return n;
    }
    let mut a: u64 = 0;
    let mut b: u64 = 1;
    let mut i: u64 = 2;
    while i <= n {
        let next: u64 = a + b;
        a = b;
        b = next;
        i = i + 1;
    }
    return b;
}

fn checksum(limit: u64) -> u64 {
    let mut acc: u64 = 0;
    let mut i: u64 = 1;
    while i <= limit {
        let term: u64 = (i * i) ^ (i << 3);
        acc = (acc + term) & 0xffff;
        i = i + 1;
    }
    return acc;
}

fn main() -> u64 {
    let f20: u64 = fib(20);
    let chk: u64 = checksum(16);
    let result: u64 = f20 * 1000 + chk;
    web_log(result);
    return result;
}
```

빌드:

```bash
./judeccaFIR build examples/wasm_math.jds --target wasm32 -o wasm_math.wasm
```

### 예제 B: 무음 디코이 게이트가 적용된 순수 `.jjs` Canvas 2D 데모 (`examples/web_demo.jjs`)

`localhost`에서는 JUDECCA 엠블럼을 렌더링하고, 비인가 도메인에서는 오류를 발생시키지 않고 조용히 디코이 패턴을 렌더링합니다.

```js
// JUDECCA FIR - Pure .jjs WebAssembly 1.0 Canvas 2D Demo with Silent Decoy Gate
// Authorized domain: "localhost" (FNV-1a 64-bit = 0xdb3f053403ad937a)
// On an unauthorized domain, silently renders a decoy pattern and returns a decoy code.

const AUTH_DOMAIN_HASH = 0xdb3f053403ad937a;

function draw_judecca_emblem(ox, oy) {
    // Crisp dark slate backdrop + geometric JUDECCA emblem bars
    web_clear(0x0b1020);

    // Outer frame
    web_rect(ox - 20, oy - 20, 440, 260, 0x131c31);
    web_rect(ox - 16, oy - 16, 432, 252, 0x0f172a);

    // Ascending cyan/gold accent blocks
    for (let i = 0; i < 8; i = i + 1) {
        let bx = ox + i * 50;
        let bh = 36 + i * 20;
        let by = oy + 200 - bh;
        let color = 0x38bdf8;
        if ((i & 1) == 1) {
            color = 0xf59e0b;
        }
        web_rect(bx, by, 34, bh, color);
    }

    // Center emblem crest ("J" + FIR seal bar)
    web_rect(ox + 150, oy + 24, 100, 14, 0xe2e8f0);
    web_rect(ox + 193, oy + 38, 14, 72, 0xe2e8f0);
    web_rect(ox + 158, oy + 96, 49, 14, 0xe2e8f0);
    web_rect(ox + 158, oy + 76, 14, 20, 0x22d3ee);
    return 1001;
}

function draw_decoy_pattern(ox, oy) {
    // Silent decoy: muted broken blocks, zero errors thrown
    web_clear(0x141414);
    for (let i = 0; i < 4; i = i + 1) {
        let bx = ox + i * 95;
        let by = oy + 60 + (i * 19);
        web_rect(bx, by, 48, 22, 0x3f3f46);
    }
    return 4040;
}

function main() {
    let ok = fir_decoy_guard(AUTH_DOMAIN_HASH);
    if (ok == 1) {
        let code = draw_judecca_emblem(200, 140);
        web_log(code);
        return code;
    } else {
        let decoy = draw_decoy_pattern(180, 160);
        web_log(decoy);
        return decoy;
    }
}
```

빌드 및 미리 보기:

```bash
./judeccaFIR build examples/web_demo.jjs --target wasm32 --web-out dist_web
python3 -m http.server -d dist_web 8080
```

---

## 관련 페이지

- [시작하기 (Getting Started)](Getting-Started-ko) — `judeccaFIR 1.6.0` 다운로드 및 첫 프로그램 실행
- [Judecca Variant Forge (`.jvar`)](Variant-Forge-ko) — 커스텀 와이어·컨테이너 매직, 비공개 VM 토폴로지 및 Mode B WASM 파생 언어
- [Personal Forge (FIRF1)](Personal-Forge-ko) — 빌더별 256비트 식별자 및 무음 디코이 보호
- [3티어 보안, 스트리밍 V5 & 엔클레이브](FIR2-Shield-and-Server-Lease-ko) — Tier 1 Poly-VM v4 + MBA v2, Tier 2 `FIR3` / 워터마크 스트리밍 V5(`FBN5`/`FWM5`, `firl-trace-watermark`), Tier 3 `--fir-enclave`
- [도구, IDE 및 셀프 호스팅](Tools-and-IDE-ko) — VS Code 확장 프로그램, `check --json`, `fmt`, Rust 0% 자가 재빌드
