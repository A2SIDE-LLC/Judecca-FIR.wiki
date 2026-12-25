[日本語](Troubleshooting-and-FAQ-ja) · [English](Troubleshooting-and-FAQ) · **한국어**

# 문제 해결 및 FAQ

## 자주 발생하는 컴파일러 오류

### `E1001: 0.1 word literal must be in 0..255`
- **원인:** 기본 워드 너비가 8비트(`%u8;`)이므로 `480`이나 `0xC41A28` 같은 값이 255를 초과합니다.
- **해결:** `.jds` 파일 첫 줄에 **`word u64;`**(`.jud` 파일에서는 `%u64;`)를 추가하세요.

### `E1001: expected expression (current token: Step / Word / Repeat)`
- **원인:** 예약어(예: `step`)를 변수나 매개변수 이름으로 사용했습니다.
- **해결:** 변수 이름을 변경하세요(예: `step` -> `vel` 또는 `stride`). 전체 예약어 목록은 [JDS 언어 레퍼런스](JDS-Language-Reference-ko)를 참고하세요.

### `E2001: branch stack types differ`
- **원인:** `if` 블록이 값을 반환하거나 스택에 값을 남겼지만 짝이 되는 `else` 분기가 없습니다.
- **해결:** 분기 내부에서 값을 변경하거나 반환할 때는 항상 `if { ... } else { ... }` 쌍으로 작성하세요.

### `E3001` — 함수 호출 인자 개수(arity) 불일치 (`v1.5.2`)
- **원인:** 선언된 매개변수 개수와 다르게 함수를 호출했습니다(예: `fn add(a: word, b: word)`에 `add(1)` 호출). `check`와 `build` 양쪽에서 엄격하게 차단됩니다.
- **해결:** 보고된 `file:line:col` 호출 지점에서 선언된 매개변수 개수와 인자 수를 맞추세요.

### `E3002` — 렉시컬 스코프에 없는 미정의 변수 (`v1.5.2`)
- **원인:** 현재 스코프에 선언되지 않은 식별자(예: `nope`)를 참조했습니다. C 코드젠 전에 `check` 단계에서 즉시 보고됩니다.
- **해결:** 보고된 `file:line:col` 위치에서 변수를 먼저 선언하거나 오타를 고치세요.

### 정확한 `file:line:col` 구문 오류 및 `assert(cond)` 실패 (`v1.5.2`)
- **구문 오류:** `v1.5.2`부터 `check`, `build`, `run`이 기존 범용 `1:1: surface normalization failed` 대신 정확한 `file:line:col` 위치를 출력합니다.
- **런타임 `assert(cond)`:** 조건이 `0`(거짓)이면 네이티브와 `--fir` 모두에서 실패한 줄을 `stderr`에 출력하고 0이 아닌 코드로 종료합니다.

### `W4001` / `E4001` — Tier 1 오프라인 빌드의 저엔트로피 비밀 비교 (`v1.6.0`)
- **원인:** `judeccaFIR security-audit` 또는 `--strict-secret-entropy` 빌드에서 `<= 16-bit` 상수 비밀 상등 비교(예: `u8 == 173`)가 감지되었습니다. 작은 입력 도메인의 오프라인 전수 탐색 수학 자체는 어떤 오프라인 난독화로도 깰 수 없습니다.
- **해결:** 최소 `>= 64-bit` 고엔트로피 비밀로 상향하거나, 해당 검증 로직을 서버 측 Tier 3 `--fir-enclave`로 옮기세요.

### `E5032` — `styx` Ed25519 공개키 / TOFU 핀 불일치 (`v1.6.0`)
- **원인:** 원격 `styx` 레지스트리가 제시한 Ed25519 공개키가 `--pin-pubkey` / `--pin-sha256` 또는 `~/.styx/trusted_keys`에 저장된 신뢰 키와 다릅니다. `styx`는 공급망 변조·MITM을 막기 위해 페일 클로즈로 중단합니다.
- **해결:** 레지스트리 운영자에게 키 교체 여부를 대역 외로 확인한 뒤, 정상적인 키 회전이라면 `--pin-pubkey` / `~/.styx/trusted_keys`를 새 공개키로 갱신하세요.

### 고정 크기 배열이 `N > 64`이거나 동적 크기가 필요할 때 (`v1.6.0`)
- **동작 (`v1.6.0`):** `N <= 64` 고정 배열(`[v; N]` / `[e0, ...]`)은 제로 힙 스택 스칼라 SROA를 유지하고, **`65 <= N <= 65,536`** 대형 고정 배열(예: `[0; 1024]`, `[0.0; 4096]`)은 `--with-stdlib` 없이도 경계 검사 독립 버퍼로 자동 내려갑니다.
- **동적 크기 또는 `65,536` 초과:** 런타임에 크기가 정해지는 버퍼에는 내장 **`bytes_new_u16` / `bytes_get_u16` / `bytes_set_u16` / `bytes_len_u16`**(`--with-stdlib` 불필요)를 사용하세요.

### `7 / 0`이 왜 `0`을 반환하고, 부호 있는 정수나 실수(`i64` / `f64`)는 어떻게 쓰나요? (`v1.6.0`)
- **부호 없는 `word u64;` / `word u8;`:** 기존과 100% 동일하게 **부호 없는 랩어라운드 산술**과 안전한 0 나눗셈(`7 / 0 == 0`)을 유지합니다.
- **일급 부호 있는 `i64` (`v1.6.0`):** 음수와 부호 있는 `< <= > >= / % >>`가 필요하면 `let x: i64 = -42;`처럼 선언하세요. `print(x)`가 `-42`를 출력하며 0 나눗셈·나머지 안전 반환(`0`)과 UB 없는 `INT64_MIN` 처리를 보장합니다.
- **일급 IEEE-754 `f64` (`v1.6.0`):** `let pi: f64 = 3.14;`처럼 선언해 `+ - * / == != < <= > >=`, 단항 `-`, `f64()`/`i64()`/`u64()` 캐스트, `print(pi)` -> `3.14`를 **`libm` 의존성 없이** 바로 쓸 수 있습니다.

### Tier 2 (`--external-key` / `--fir-lease`) 또는 Tier 3 (`--fir-enclave`) 바이너리가 종료 코드 `5` 또는 `ERR_PROBE_LOCKOUT` / HTTP `429`로 실패함
- **원인:**
  - Tier 2 `--external-key`(`FIR3` AEAD)에서는 `FIR_EXEC_KEY`가 누락되었거나 일치하지 않습니다(`v1.4.11`부터 `--key-out <path>`(`0600`)가 기본 필수이며 `--print-key-unsafe` 미지정 시 비밀 키를 `stderr`에 출력하지 않습니다. 마스터 키가 아니라 바이너리별 유도 키 `K_ext = HMAC-SHA256(key, "JUDECCA-EXT-KEY-V3\0" || bin_id)`를 전달해야 합니다).
  - Tier 2 `--fir-lease`(`firl-serve` V5 임시 X25519 + HKDF-SHA256 + AEAD 기반 워터마크 Poly-VM v4 PIC `FBN5` 스트리밍) 또는 Tier 3 `--fir-enclave`에서는 서버에 연결할 수 없거나 `FIR_USER_TOKEN`이 누락·철회되었거나 계정별 RPC 속도 제한에 걸렸거나 대상 `bin_id`에 바인딩되지 않았습니다(`v1.4.8`부터 `<user>:<token>@<bin_id>` 또는 `@*` 필수, 미바인딩 허용 시 `--allow-unbound-tokens`).
  - **Tier 3 적응형 프로브 잠금 (`v1.6.0`, `ERR_PROBE_LOCKOUT` / HTTP `429`):** `firl-serve` / `firl-web-serve`가 60초 창에서 고유 인자 열거 스윕(기본 `--enclave-probe-limit 32`)을 감지하면 단계적 임시 잠금을 적용합니다(정상적인 반복 호출에는 불이익이 없습니다). 정상 워크로드에서 고유 입력 폭이 더 넓다면 서버의 `--enclave-probe-limit N` 값을 조정하세요.
  - Tier 3 `.firsrv` v3에서는 서버에 일치하는 `HMAC-SHA256` 서명 키(`--enclave-sign-key-hex` / `FIRL_ENCLAVE_KEY_HEX`; 구형 v1은 거부, 미서명 v2는 `--allow-unsigned-enclave` 필요)가 설정되어 있고 호출할 함수가 공개 허용 목록(`FIR_ENCLAVE_FLAG_PUBLIC` / `--enclave-export`, 선택적으로 `--allow-fn`으로 좁힘)에 포함되었는지도 확인하세요.
- **해결:** `--external-key`에는 일치하는 `FIR_EXEC_KEY`를 전달하고, `--fir-lease` / `--fir-enclave`에서는 `firl-serve` V5 가동 상태와 `--user-tokens-file`에 등록된 유효한 `FIR_USER_TOKEN`을 확인하세요.
  ```bash
  FIR_EXEC_KEY="<64-hex-key>" ./your_ext_app
  FIR_USER_TOKEN="<active-user-token>" ./your_leased_app
  ```

### Linux에서 GUI 창이 열리지 않음
- **원인:** `libSDL2-2.0.so.0`이 설치되어 있지 않습니다.
- **해결:** SDL2를 설치하거나(Arch: `sudo pacman -S sdl2`, Debian/Ubuntu: `sudo apt install libsdl2-2.0-0`), `FIR_GUI_HEADLESS_PPM=/tmp/out.ppm ./your_app`로 헤드리스 테스트를 실행하세요.

### 헤드리스 서버 또는 Wayland / 타일링 WM에서 `judeccaFIR gui` 사용하기
- **헤드리스 서버(`$DISPLAY` 없음):** X11 창 대신 `./judeccaFIR gui --web --port 19455`로 로컬호스트 전용 컨트롤 센터를 실행하세요.
- **Wayland / 타일링 WM (Hyprland, Sway, i3):** `judeccaFIR gui`는 XWayland 위에서 동작하며 `ConfigureNotify` 크기 변경에 맞춰 4분할 컴팩트 창(`900x520`, `800x480`)까지 겹침 없이 자동 조정됩니다. 초기 크기를 지정하려면 `./judeccaFIR gui --size 1200x760`을 사용하세요.
- **Cairo/PangoCairo가 없는 최소 리눅스:** 내장 8×8 비트맵 렌더러로 자동 폴백합니다.

### Linux에서 Windows `.exe` 및 AArch64 Linux 크로스 컴파일하기 (`v1.6.0`)
- **실제 실행 가능 Windows `.exe` (`--target windows-x86_64`):** `x86_64-w64-mingw32-gcc`(또는 `FIR_CC_WINDOWS`)가 설치되어 있으면 `./judeccaFIR build app.jds --fir --shield=max --target windows-x86_64 -o app.exe`가 실제 실행 가능한 PE32+ `.exe`(Win32 `IsDebuggerPresent`/`CheckRemoteDebuggerPresent` + `FNV-1a` 무결성 포함)를 자동 빌드합니다.
- **실제 실행 가능 AArch64 Linux (`--target aarch64-linux`):** `aarch64-linux-gnu-gcc`(또는 `FIR_CC_AARCH64`)가 있으면 실제 실행 가능한 ELF64 aarch64 바이너리를 자동 빌드합니다.
- **크로스 컴파일러 미설치 시:** `v1.6.0`은 설치 안내와 함께 페일 클로즈로 종료합니다. 크로스 컴파일러 없이 스텁 컨테이너만 출력해야 한다면 `--allow-experimental-stub`을 명시하세요.

---

## 자주 묻는 질문 (FAQ)

### 터미널에서 `./judeccaFIR`를 실행하면 마법사가 열리는데, CI 스크립트에서는 안 열리나요?
의도된 동작입니다(`v1.3.4`+). 인자 없이 실행할 때 TTY 여부를 감지해, 대화형 터미널에서는 번호 선택 마법사(KO/EN/JA 자동 감지, `L`로 전환)를 열고 파이프·CI 스크립트 같은 비-TTY 환경에서는 `Usage:`만 깔끔하게 출력하고 종료합니다. 전체 CLI 도움말은 언제든 `./judeccaFIR --help`로 확인할 수 있습니다.

### 컴파일된 앱을 실행하려면 최종 사용자도 Rust를 설치해야 하나요?
**아니요.** `judeccaFIR build --fir`로 빌드한 실행 파일은 Rust 런타임 의존성이 전혀 없는 단독 네이티브 Linux ELF64, Windows PE32+ `.exe`, ARM64 Linux, Apple Silicon ARM64 Mach-O 바이너리입니다.

### 팀원이 같은 `.j9` 파일을 실행했는데 결과가 다른 이유는 무엇인가요?
**Personal Forge (`FIRF1`)**가 `.j9` 페이로드를 특정 256-bit 시드에 묶기 때문입니다. 또한 `v1.4.12`부터 `--forge-seed` 비공개 컴파일러(`my_judeccaFIR`)로 봉인한 `.j9`는 해당 단조 컴파일러의 도메인에도 바인딩되므로, 올바른 `--seed`를 전달하더라도 공식 `judeccaFIR`나 다른 단조 컴파일러에서는 조용히 디코이가 실행됩니다. 팀이나 CI에서 동일한 봉인 해제·빌드 환경을 공유하려면 64자리 16진 시드를 `.fir_forge.key`에 저장하고(필요 시 공유 `--forge-seed`로 동일 컴파일러를 재단조), 공식 `judeccaFIR`에서도 해제할 수 있어야 한다면 봉인 시 `--standard-domain`을 지정하세요.

### `--forge-seed` 또는 `--variant`(`.jvar`) 컴파일러를 공개해도 되나요?
**아니요.** `--forge-seed`·`--variant` 없이 빌드한 공식 릴리스 바이너리는 공개 검증을 위해 100% 비트 동일(`B1 == B2`, SHA-256 `308d6a18b7670c611a2732c0656a053ea65937593064537902556356441874a7`, 공식 `.sig` Ed25519 서명 검증 가능)하지만, `--variant my_secret.jvar`(Mode A), `spawn-variant`(Mode B), 또는 `--forge-seed`로 만든 비공개 컴파일러에는 나만의 구조 프로파일(VM 디스패치 토폴로지 `T0`–`T3`, 4..8단계 `wrap_chain`, 해시 패밀리 `H0`–`H2` + 2..8회 `mix_chain`, 바이트코드 프레이밍, 커스텀 와이어·컨테이너 매직 & `hdr_perm` `0..5`, `.j9` 도메인 바인딩)이 내장됩니다. `.jvar` 청사진(`0600`)과 생성한 컴파일러는 **비공개 빌드 도구**로 취급하고 외부에 배포하지 마세요. 정직한 보안 경계도 기억하세요. Variant Forge는 오픈소스의 "무료 설계도" 약점을 없애 **클로즈드소스 블라인드 역공학 수준**까지 끌어올리지만, 공격자 CPU에서의 로컬 RAM 동적 분석과 `u8 == 173` 같은 작은 8비트 입력은 물리적·암호학적 한계로 남습니다(`v1.6.0`의 `security-audit` / `--strict-secret-entropy`와 `--anti-step`이 실수·스텝 분석 방어를 강화합니다). 유출 귀속이나 클라이언트 RAM 내 비밀 로직 차단이 필요할 때는 Tier 2 V5(128비트 Tardos 워터마킹) 또는 Tier 3(`--fir-enclave`)를 선택하세요. 자세한 내용은 [Judecca Variant Forge](Variant-Forge-ko)를 참고하세요.

### `--fir-only` 또는 `--fir-exclude`를 썼을 때 빌드가 거부되는 이유는 무엇인가요?
`v1.5.1`의 **선택적 함수 가상화**는 두 가지 안전 장치를 엄격하게 강제합니다.
1. **엄격한 오타 차단**: `--fir-only <fn1,fn2,...>`나 `--fir-exclude <fn1,fn2,...>`에 적은 함수 이름은 모두 프로그램에 실제로 존재해야 합니다. 오타가 있으면 잘못된 함수 집합을 조용히 감싸는 대신 빌드를 오류로 중단합니다.
2. **빈 보호 대상 방지**: `--fir` 아래에서 최소 한 개 이상의 함수가 보호 대상으로 남아야 하며, `--fir-exclude` 실수로 무보호 네이티브 바이너리가 조용히 만들어지는 일을 막습니다.

### `--vm-fast`, `--wrap-every-op`, `--anti-step`, `--fir-only`/`--fir-exclude`는 언제 쓰면 좋나요?
- **기본값 (`v1.5.1`+)**: 경계 래핑 동형 핫 ALU(상수·ABI·비교·함수 간 경계에는 `wrap_chain`을 유지하고 `_st[]`/`_loc[]` 평문 제로를 지키면서 약 2.5× 변형 루프 부하 해소) + 상시 ON 산술 슈퍼-옵코드 융합(`MUL_IMM`, `ADD_IMM_S`, `MOD_IMM`) & 검증된 분기 없는 이항 고속 경로(보안 손실 제로).
- **`--wrap-every-op`**: 루프 처리량보다 모든 핫 ALU 연산별 4..8단계 `wrap_chain` 래핑을 원할 때 쓰는 옵트인 초강경 모드입니다.
- **`--anti-step` / `FIR_ANTI_STEP=1` (`v1.6.0`)**: 콜드 `_fv_guard_*` 경로 내부에서 단조 시계(Linux 직접 시스템콜 `228` / Win32 `QPC`)로 `> 250 ms` 단일 스텝·중량 에뮬레이션 지연을 감지해 `g_fir_ok_seal`을 조용히 오염시킵니다. 동적 스텝 분석 난이도를 높이지만, 지연이 큰 가상 환경이나 디버거 테스트 시에는 옵트인으로 제어하세요.
- **`--vm-fast` / `FIR_VM_FAST=1`**: 루프·재귀 디스패치 가속을 위한 옵트인 임시 사전 디코드 직접 스레디드 VM입니다(암호화된 `E(c)` 즉시값, 마스킹된 핸들러 디스패치, 반환 시 `memzero` 소거, `_fv_owh128` 및 콜드 `_fv_guard_*` 유지). **`v1.5.2`**부터 보호 리프 헬퍼 인라이닝과 `#0`번째 호출 봉인 키 스케줄 캐시까지 함께 적용해 헬퍼 집약 워크로드를 전체 `--fir --vm-fast` 상태에서 크게 가속합니다. *정직한 트레이드오프:* 함수 실행 중에는 스택에 임시 사전 디코드 프레임이 존재합니다.
- **`--fir-only` / `--fir-exclude`**: 게임·그래픽스·DSP·연산 루프처럼 핫 렌더링/수학 루프는 순수 네이티브 C 속도가 필요하고 비밀·라이선스·안티치트 함수만 전체 Poly-VM + Variant Forge 보호가 필요할 때 가장 적합합니다. *정직한 트레이드오프:* 제외된 함수는 일반 네이티브 기계어로 컴파일됩니다.

### Mode B 파생 컴파일러가 `.jds` 파일을 거부하는 이유는 무엇인가요?
Mode B(`spawn-variant --dialect auto`)는 방언 혼용 실수를 막기 위해 기본으로 **`strict_dialect = 1`**을 활성화해 순정 `.jds` 키워드를 거부합니다. 내장 주석·문자열 인식 마이그레이터(`./nova-lang/nova migrate app.jds -o app.nv`)로 깔끔하게 변환하거나, 순정 `.jds` 파일을 직접 컴파일해야 할 때는 `--compat-jds` 옵션을 전달하세요.

### `v1.6.0`의 3개 보안 티어 중 어떤 것을 선택해야 하나요?
- **Tier 1 (`--fir` / `--fir --shield=max` / `--with-stdlib --fir` + `--fir-only`/`--fir-exclude`, `--vm-fast`, `--wrap-every-op`, `v1.6.0` `--anti-step`, `security-audit` / `--strict-secret-entropy` + 권장 Variant Forge `--variant` / Mode B 또는 `--forge-seed` 비공개 컴파일러)**: 오프라인 강화 Poly-VM v4 + MBA v2(`LD_PRELOAD` 후킹 무력화 직접 인라인 x86-64 시스템콜, 동형 아핀 스택 `E(v) = (v * A + B) mod 2^64`, 진정한 단방향 128비트 상수 비교 `_fv_owh128` — Variant Forge에서는 표준 암호 상수 제로인 3종 패밀리 `H0` SHA-256 / `H1` BLAKE2s-256 / `H2` ChaCha/ARX + 2..8회 커스텀 `.jvar` 믹스 라운드로 확장 — 산술·제어 슈퍼-옵코드 융합 + 검증된 분기 없는 이항 고속 경로, 루프 인식 암호화 `.rodata` 스트림 복호화, 깊이 `64`까지 VM 내부 인코딩 자기 재귀, 아웃오브라인 콜드 가드 `_fv_guard_*`, `galaga.jds` 7/7 함수 전체; `.jvar` Variant Forge 결합 시 4종 VM 토폴로지 `T0`–`T3`, 기본 경계 래핑 4..8단계 `wrap_chain`(`--wrap-every-op` 옵트인), 4종 바이트코드 프레이밍, 커스텀 와이어·컨테이너 매직 + `hdr_perm` `0..5`, 출력 바이너리 내 `Judecca`/`FIR` 문자열 `0`개 적용). **Variant Forge는 오픈소스의 "무료 설계도" 약점을 없애 클로즈드소스 블라인드 역공학 수준으로 끌어올리며, `v1.6.0` `security-audit`와 `--anti-step`이 저엔트로피 실수 및 동적 스텝 분석 방어를 더합니다.** 정직한 한계: 공격자 CPU에서의 로컬 RAM 물리 법칙이나 작은 입력 도메인의 오프라인 전수 탐색 수학 자체를 깨지는 못합니다.
- **Tier 2 (`--external-key`, `--fir-lease`, WASM `--fir-shield`)**: 클라이언트 바이너리와 브라우저 파일 내 복호화 키 0바이트(워터마크 스트리밍 V5: `FBN5` Poly-VM v4 PIC `.firbin` + 직접 인라인 syscall 러너 + 128비트 Tardos 이중 옵코드 공모 저항 핑거프린트, `FWM5` `.firwasm` 임시 X25519(`/lease` JSON에 `session_key` 미포함) + 128개 실시간 Tardos 비밀-쌍 핑거프린트 사이트, Variant Forge 사용 시 커스텀 `.jvar` 매직 지원, `firl-trace-watermark` 정수 Z-점수 `Z >= +3.80σ` · `libm` 미사용 · 무고한 사용자 오탐 제로 기반 단독/2인 공모 포렌식 추적), 기본 필수 `--key-out <path>`(`0600`, `--print-key-unsafe` 명시 옵트인), 도메인 분리된 `--external-key`(`"JUDECCA-EXT-KEY-V3\0"`), `--user-tokens-file`의 `bin_id`별 토큰 ACL과 즉시 철회. 로컬 RAM 실행 코드는 맞춤형 커널/`ptrace`/브라우저 도구를 쓰는 인가된 사용자가 여전히 덤프할 수 있으나, 128비트 Tardos 워터마킹이 단독 유출과 2인 공모 유출 모두에 대한 귀속 추적을, Poly-VM v4 + Variant Forge가 덤프 후 역공학 비용 상승을 제공합니다.
- **Tier 3 (네이티브 `--fir-enclave` & WASM `--target wasm32 --fir-enclave` / `firl-web-serve` `POST /rpc`)**: 클라이언트 내 비밀 함수 **0바이트**. 순수 비밀 함수가 서버의 `0600` `HMAC-SHA256` 서명 `.firsrv` v3(`FIR_ENCLAVE_FLAG_PUBLIC` 공개 허용 목록 포함·`--allow-fn`으로 추가 축소 가능·제로 시스템콜·100만 명령 연료 제한 샌드박스·토큰/`user_id`별 RPC 속도 제한 + **`v1.6.0` 적응형 프로브 잠금 `--enclave-probe-limit N`**, 기본 `32`/60초, 고유 인자 열거 스윕 시 `ERR_PROBE_LOCKOUT` / HTTP `429`)에서 실행되므로, 인가된 사용자가 클라이언트에서 `gdb`를 실행해도 비밀 로직을 덤프할 수 없습니다. *(정직한 한계: 적응형 프로브 잠금은 단시간 오라클 수집을 막지만, 단일 `u8` 인자처럼 매우 좁은 도메인의 저속·분산 블랙박스 질의 노출 자체를 없앨 수는 없으므로 넓은 입력·컨텍스트와 속도 제한을 함께 설계하세요.)*

### Judecca FIR는 외부 Rust 크레이트 의존성이 있나요?
**전혀 없습니다.** `v1.6.0` `main` 브랜치에는 **Rust 파일도 외부 크레이트도 0개**입니다. 단독 `judeccaFIR` 바이너리(`make download-seed`, `libc.so.6` 단일 의존성, Rust 문자열 `0`, `B1 == B2` 고정점 검증 + Ed25519 `.sig` 검증 완료)와 시스템 `cc`만으로 오프라인에서 바로 개발하고 자가 재빌드(`make selfhost`)할 수 있습니다.

### Judecca FIR는 상업적 용도로도 정말 무료인가요?
**네.** Judecca FIR는 **MIT 라이선스**로 배포됩니다.
