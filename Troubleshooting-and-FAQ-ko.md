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

### Tier 2 (`--external-key` / `--fir-lease`) 또는 Tier 3 (`--fir-enclave`) 바이너리가 종료 코드 `5`로 즉시 종료됨
- **원인:**
  - Tier 2 `--external-key`(`FIR3` AEAD)에서는 `FIR_EXEC_KEY`가 누락되었거나 일치하지 않습니다(`v1.4.11`부터 `--key-out <path>`(`0600`)가 기본 필수이며 `--print-key-unsafe` 미지정 시 비밀 키를 `stderr`에 출력하지 않습니다. 마스터 키가 아니라 바이너리별 유도 키 `K_ext = HMAC-SHA256(key, "JUDECCA-EXT-KEY-V3\0" || bin_id)`를 전달해야 합니다).
  - Tier 2 `--fir-lease`(`firl-serve` V5 임시 X25519 + HKDF-SHA256 + AEAD 기반 워터마크 Poly-VM v4 PIC `FBN5` 스트리밍) 또는 Tier 3 `--fir-enclave`에서는 서버에 연결할 수 없거나 `FIR_USER_TOKEN`이 누락·철회되었거나 계정별 RPC 속도 제한에 걸렸거나 대상 `bin_id`에 바인딩되지 않았습니다(`v1.4.8`부터 `<user>:<token>@<bin_id>` 또는 `@*` 필수, 미바인딩 허용 시 `--allow-unbound-tokens`). Tier 3 `.firsrv` v3에서는 서버에 일치하는 `HMAC-SHA256` 서명 키(`--enclave-sign-key-hex` / `FIRL_ENCLAVE_KEY_HEX`; 구형 v1은 거부, 미서명 v2는 `--allow-unsigned-enclave` 필요)가 설정되어 있고 호출할 함수가 공개 허용 목록(`FIR_ENCLAVE_FLAG_PUBLIC` / `--enclave-export`, 선택적으로 `--allow-fn`으로 좁힘)에 포함되었는지도 확인하세요.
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

### Linux에서 Windows `.exe` 크로스 컴파일하기
- **`--fir --target windows-x86_64` 직접 빌드:** MinGW 없이 리눅스에서 바로 Windows PE32+ `.exe`를 생성합니다(`./judeccaFIR build app.jds --fir --target windows-x86_64 --allow-experimental-stub -o app.exe`).
- **`--fir` 없는 C 런타임 수동 크로스 링크 시에만** `x86_64-w64-mingw32-gcc`가 필요합니다.

---

## 자주 묻는 질문 (FAQ)

### 터미널에서 `./judeccaFIR`를 실행하면 마법사가 열리는데, CI 스크립트에서는 안 열리나요?
의도된 동작입니다(`v1.3.4`+). 인자 없이 실행할 때 TTY 여부를 감지해, 대화형 터미널에서는 번호 선택 마법사(KO/EN/JA 자동 감지, `L`로 전환)를 열고 파이프·CI 스크립트 같은 비-TTY 환경에서는 `Usage:`만 깔끔하게 출력하고 종료합니다. 전체 CLI 도움말은 언제든 `./judeccaFIR --help`로 확인할 수 있습니다.

### 컴파일된 앱을 실행하려면 최종 사용자도 Rust를 설치해야 하나요?
**아니요.** `judeccaFIR build --fir`로 빌드한 실행 파일은 Rust 런타임 의존성이 전혀 없는 단독 네이티브 Linux ELF64, Windows PE32+ `.exe`, ARM64 Linux, Apple Silicon ARM64 Mach-O 바이너리입니다.

### 팀원이 같은 `.j9` 파일을 실행했는데 결과가 다른 이유는 무엇인가요?
**Personal Forge (`FIRF1`)**가 `.j9` 페이로드를 특정 256-bit 시드에 묶기 때문입니다. 또한 `v1.4.12`부터 `--forge-seed` 비공개 컴파일러(`my_judeccaFIR`)로 봉인한 `.j9`는 해당 단조 컴파일러의 도메인에도 바인딩되므로, 올바른 `--seed`를 전달하더라도 공식 `judeccaFIR`나 다른 단조 컴파일러에서는 조용히 디코이가 실행됩니다. 팀이나 CI에서 동일한 봉인 해제·빌드 환경을 공유하려면 64자리 16진 시드를 `.fir_forge.key`에 저장하고(필요 시 공유 `--forge-seed`로 동일 컴파일러를 재단조), 공식 `judeccaFIR`에서도 해제할 수 있어야 한다면 봉인 시 `--standard-domain`을 지정하세요.

### `--forge-seed`로 단조한 컴파일러(`my_judeccaFIR`)를 공개해도 되나요?
**아니요.** `--forge-seed` 없이 빌드한 공식 릴리스 바이너리는 공개 검증을 위해 100% 비트 동일(`B1 == B2`)하지만, `judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed <64-hex|auto> [--key-out <path>]`로 단조한 바이너리에는 나만의 컴파일 시점 절차적 합성 프로파일(`v1.4.15`–`v1.4.16` 6종 전단사 프리미티브 기반 4단계 가역 `WRAP`/`UNWRAP` 스택 래퍼, `_fv_owh128` 128비트 Custom-IV SHA-256용 고유 IV 및 마스킹 라운드 상수 — `--version` 태그 `synth=W4H128` — 시드별 슈퍼-옵코드 마스크 및 피연산자 배치, 스트림·MBA·봉인 `F0`–`F3`, 안티디버그 `P0`–`P5`, WASM `F0`–`F2` 상수 분할, `.j9` 도메인 바인딩)이 내장됩니다. `my_judeccaFIR`는 **비공개 빌드 도구**로 취급하고 배포하지 마세요. 아울러 `_fv_owh128`은 디컴파일된 C 코드에서도 고엔트로피 64비트 상수의 대수·SMT 역산을 차단하지만(`2^64` 전수 탐색 필요; `u8 == 173` 같은 작은 8비트 입력은 정보 이론상 256개 값으로 전수 탐색 가능), 오프라인 바이너리는 충분한 시간과 연산 자원이 있으면 본질적으로 역공학 가능하므로 비밀 로직이 클라이언트 RAM에 절대 들어가면 안 될 때는 Tier 2 V5 또는 Tier 3(`--fir-enclave`)를 선택하세요.

### `v1.4.16`의 3개 보안 티어 중 어떤 것을 선택해야 하나요?
- **Tier 1 (`--fir` / `--fir --shield=max` / `--with-stdlib --fir` + 선택적 `--forge-seed` 비공개 컴파일러)**: 오프라인 강화 Poly-VM v4 + MBA v2(`LD_PRELOAD` 후킹 무력화 직접 인라인 x86-64 시스템콜, 동형 아핀 스택 `E(v) = (v * A + B) mod 2^64`, `v1.4.16` 진정한 단방향 128비트 Custom-IV SHA-256 상수 비교 `_fv_owh128` — `v1.4.15`의 가역 6라운드 전단사를 64라운드 Davies-Meyer Custom-IV SHA-256 단방향 해시로 교체해 128비트 다이제스트·사이트별 솔트·마스킹 라운드 상수·`--forge-seed` 합성 커스텀 IV로 표준 SHA-256 시그니처 제로 및 루프·재귀 속도 저하 `0%`, `v1.4.15` 슈퍼-옵코드 융합(`loc = loc + 1` · `loc +/- CONST` · `if loc <= CONST` · `while loc_a < loc_b`), 루프 인식 암호화 `.rodata` 스트림 복호화 — 루프 함수 `~4–6×` 캐시 키스트림 및 `!has_loop` 직선·재귀 함수 즉석 복호화, VM 내부 인코딩 자기 재귀 — 내부 동형 인코딩 프레임 `_fr_pc`/`_fr_loc`/`_fr_lp`로 깊이 `64`까지 재귀 인자와 중간 반환값을 끝까지 `E(v)` 형태로 VM 내부 직접 실행·내부 호출 `16,384`회마다 `_fv_guard_*` 실행으로 `g_fir_ok_seal`과 활성 `_A`/`_B` 모두 오염·종료 시 프레임 소거·깊이 `>= 64`에서 C 호출 스택 폴백, 오프셋 결합 즉시값 + `_ret_ok`, `g_fir_ok_seal` + `#0`번째 호출 및 `4,096`회 호출마다 `TracerPid` + `FNV-1a-64` 무결성 검증을 실행하는 아웃오브라인 콜드 가드 `_fv_guard_*`, `galaga.jds` 7/7 함수 전체; `--forge-seed`와 결합해 4단계 가역 스택 래퍼·`_fv_owh128` 고유 IV 및 마스킹 라운드 상수·시드별 슈퍼-옵코드 배치를 절차적 합성). 고엔트로피 64비트 상수 비교는 디컴파일된 C에서도 대수·SMT 역산을 차단하지만(`2^64` 전수 탐색 필요, 충돌 확률 `2^-128`; `u8 == 173` 같은 작은 8비트 입력은 정보 이론상 256개 값으로 전수 탐색 가능), 오프라인 바이너리는 충분한 시간과 연산 자원이 있으면 본질적으로 역공학 가능합니다.
- **Tier 2 (`--external-key`, `--fir-lease`, WASM `--fir-shield`)**: 클라이언트 바이너리와 브라우저 파일 내 복호화 키 0바이트(워터마크 스트리밍 V5: `FBN5` Poly-VM v4 PIC `.firbin` + 직접 인라인 syscall 러너 + `v1.4.16` 128비트 Tardos 이중 옵코드 공모 저항 핑거프린트, `FWM5` `.firwasm` 임시 X25519(`/lease` JSON에 `session_key` 미포함) + `v1.4.16` 128개 실시간 Tardos 비밀-쌍 핑거프린트 사이트, `firl-trace-watermark` 정수 Z-점수 `Z >= +3.80σ` · `libm` 미사용 · 무고한 사용자 오탐 제로 기반 단독/2인 공모 포렌식 추적), 기본 필수 `--key-out <path>`(`0600`, `--print-key-unsafe` 명시 옵트인), 도메인 분리된 `--external-key`(`"JUDECCA-EXT-KEY-V3\0"`), `--user-tokens-file`의 `bin_id`별 토큰 ACL과 즉시 철회. 로컬 RAM 실행 코드는 맞춤형 커널/`ptrace`/브라우저 도구를 쓰는 인가된 사용자가 여전히 덤프할 수 있으나, 128비트 Tardos 워터마킹이 단독 유출과 2인 공모 유출 모두에 대한 귀속 추적을, Poly-VM v4가 덤프 후 역공학 비용 상승을 제공합니다.
- **Tier 3 (네이티브 `--fir-enclave` & WASM `--target wasm32 --fir-enclave` / `firl-web-serve` `POST /rpc`)**: 클라이언트 내 비밀 함수 **0바이트**. 순수 비밀 함수가 서버의 `0600` `HMAC-SHA256` 서명 `.firsrv` v3(`FIR_ENCLAVE_FLAG_PUBLIC` 공개 허용 목록 포함·`--allow-fn`으로 추가 축소 가능·제로 시스템콜·100만 명령 연료 제한 샌드박스·**토큰/`user_id`별 RPC 속도 제한 + 고속 열거 이상 탐지 알림**)에서 실행되므로, 인가된 사용자가 클라이언트에서 `gdb`를 실행해도 비밀 로직을 덤프할 수 없습니다. *(정직한 한계: 단일 `u8` 인자처럼 입력 도메인이 매우 좁은 함수는 인가된 호출자가 블랙박스 질의로 전수 열거할 수 있으므로 넓은 입력·컨텍스트와 속도 제한을 전제로 설계하세요.)*

### Judecca FIR는 외부 Rust 크레이트 의존성이 있나요?
**전혀 없습니다.** `v1.4.16` `main` 브랜치에는 **Rust 파일도 외부 크레이트도 0개**입니다. 단독 `judeccaFIR` 바이너리(`make download-seed`, `libc.so.6` 단일 의존성, Rust 문자열 `0`, `B1 == B2` 고정점 검증 완료)와 시스템 `cc`만으로 오프라인에서 바로 개발하고 자가 재빌드(`make selfhost`)할 수 있습니다.

### Judecca FIR는 상업적 용도로도 정말 무료인가요?
**네.** Judecca FIR는 **MIT 라이선스**로 배포됩니다.
