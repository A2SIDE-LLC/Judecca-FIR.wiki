[日本語](FIR2-Shield-and-Server-Lease-ja) · [English](FIR2-Shield-and-Server-Lease) · **한국어**

# 3티어 보안 아키텍처, 스트리밍 V5, 원격 엔클레이브 & Variant Forge (`v1.6.0`)

`--fir`는 JUDECCA 프로그램을 **Linux x86-64 (ELF64)**용 보호된 단독 네이티브 실행 파일(및 WebAssembly용 `--target wasm32 --fir-shield`)로 컴파일합니다. **`v1.6.0`부터 `--target windows-x86_64`와 `--target aarch64-linux`(별칭 `linux-arm64`)는 실제 실행 가능한 크로스 컴파일을 지원합니다.** `x86_64-w64-mingw32-gcc`(또는 `FIR_CC_WINDOWS`)가 설치되어 있으면 실제 실행 가능한 **Windows x86-64 PE32+ `.exe`**(`--fir --shield=max`에서는 Win32 `IsDebuggerPresent` / `CheckRemoteDebuggerPresent` 안티디버그 + `FNV-1a` 바이트코드 무결성 검증 포함)를 자동 빌드하고, `aarch64-linux-gnu-gcc`(또는 `FIR_CC_AARCH64`)가 있으면 실제 실행 가능한 **AArch64 Linux ELF64**를 빌드합니다. 해당 크로스 컴파일러가 없으면 설치 안내와 함께 페일 클로즈로 종료하며, 스텁 컨테이너 생성이 꼭 필요할 때는 `--allow-experimental-stub`을 유지합니다. **Apple Silicon macOS (ARM64 Mach-O 64-bit)**는 여전히 실험적/스텁 컨테이너 출력 수준이며 `--allow-experimental-stub` 없이는 기본 거부됩니다. 컴파일러 코어는 **Rust 0% · LLVM 미사용**이며, 네이티브 Linux `--fir` 빌드는 코드를 임시 C 파일(`0600`)로 내려보낸 뒤 시스템 `cc`(GCC/Clang 등)로 `-fno-ident -Wl,--build-id=none` 옵션을 붙여 컴파일합니다(`v1.4.3` 기준).

## 3단계 정직한 보안 티어 & Variant Forge (`v1.6.0`)

**`v1.4.7`**에서는 오프라인 Linux 빌드의 기존 자체 키 `FIR2` 전체 블롭 평문 x86 래퍼를 **세 가지 명확하고 정직한 보안 티어**로 재설계해, 실제 위협 모델에 맞는 보호 수준을 직접 선택할 수 있습니다.

```mermaid
flowchart TD
    SRC["소스 (.jds / .jjs / .j9) + forge-bind"] --> GATE["2FA 게이트 (--2fa-local TOTP+PIN v3 / --2fa-discord / Studio 03 2FA)"]
    GATE --> T1["Tier 1: 오프라인 강화<br/>--fir / --shield=max / --with-stdlib --fir<br/>64-슬롯 Poly-VM v4 + MBA v2 (직접 syscall · 동형 아핀 스택)"]
    GATE --> T2["Tier 2: 내장 키 제로 & 워터마크 스트리밍 V5<br/>--external-key (FIR3 + --key-out) · --fir-lease (FBN5 Poly-VM PIC)<br/>WASM --fir-shield (233 B 디코이 + FWM5 X25519 + 실시간 워터마크)"]
    GATE --> T3["Tier 3: 서버 측 원격 엔클레이브<br/>네이티브 --fir-enclave & WASM --target wasm32 --fir-enclave<br/>0600 .firsrv 샌드박스 + 계정별 속도 제한 (클라이언트 비밀 코드 0 B)"]
```

| 티어 | 모드 / 플래그 | 키 및 코드 위치 | 정직한 보안 경계 |
|---|---|---|---|
| **Tier 1 — 오프라인 강화** | `--fir`, `--fir --shield=max`, `--with-stdlib --fir`, `--fir-only` / `--fir-exclude`, `--vm-fast`, `--wrap-every-op`, `v1.6.0` `--anti-step` / `FIR_ANTI_STEP=1`, `security-audit` / `--strict-secret-entropy` (+ 선택적 `--forge-seed` 또는 `--variant` `.jvar` 비공개 컴파일러) | Poly-VM v4 + MBA v2 + `_fv_owh128` 단방향 상수 비교 + 산술·제어 슈퍼-옵코드 융합 + 검증된 분기 없는 이항 고속 경로 안에 함수별 `HMAC-SHA256` 키를 포함한 단독 오프라인 바이너리(**Variant Forge(`.jvar`)** 사용 시 비공개 VM 토폴로지 `T0`–`T3`, `v1.5.1` 기본 경계 래핑 4..8단계 `wrap_chain`(약 2.5× 변형 루프 부하 해소, `--wrap-every-op` 옵트인), 3종 해시 패밀리 `H0`–`H2` + 2..8회 `mix_chain`, 4종 바이트코드 프레이밍, 커스텀 와이어·컨테이너 매직 + `hdr_perm` `0..5` 및 `Judecca`/`FIR` 문자열 `0`개 적용; 또는 `--forge-seed` 4단계 `WRAP`/`UNWRAP` & `synth=W4H128`; `v1.6.0` `--anti-step` 옵트인 시 콜드 `_fv_guard_*` 단조 시계 검사 추가) | **Variant Forge는 오픈소스의 "무료 설계도" 약점을 없애 클로즈드소스 블라인드 역공학 수준으로 끌어올리며**, 디컴파일된 C 코드에서도 고엔트로피 64비트 상수 비교의 대수·SMT 역산을 차단합니다(`2^64` 전수 탐색 필요, 충돌 확률 `2^-128`, 루프·재귀 속도 저하 `0%`). `v1.6.0`의 `security-audit` / `--strict-secret-entropy`는 Tier 1 오프라인 빌드의 `<= 16-bit` 저엔트로피 비밀 비교(`W4001`/`E4001`)를 사전에 잡아내고, `--anti-step`은 단일 스텝 디버깅·중량 에뮬레이션 지연(`> 250 ms`)을 탐지해 `g_fir_ok_seal`을 조용히 오염시킵니다. **정직한 한계:** 이러한 경계 강화 도구는 동적 스텝 분석과 저엔트로피 실수 비용을 크게 높이지만 로컬 RAM 물리 법칙이나 작은 입력 도메인의 오프라인 전수 탐색 수학 자체를 깨지는 못합니다. 또한 옵트인 `--vm-fast`는 함수 실행 중 스택에 임시 사전 디코드 테이블을 두고(상수는 `E(c)` 유지, 핸들러 포인터는 마스킹·`memzero` 소거), `--fir-only`/`--fir-exclude`로 제외한 함수는 일반 네이티브 코드로 실행됩니다 — 유출 귀속에는 Tier 2 Tardos 워터마킹을, 클라이언트 RAM 내 비밀 로직 차단에는 Tier 3 `--fir-enclave`를 사용하세요. |
| **Tier 2 — 외부 키 및 워터마크 임시 스트리밍 V5** | `--fir --external-key` (`--key-out` 기본 필수), `--fir --fir-lease` (`FBN5` Poly-VM v4 PIC `.firbin`) + `firl-serve` V5, WASM `--fir-shield` (`FWM5` X25519 `.firwasm`) + `firl-web-serve` V5, `firl-trace-watermark` | 클라이언트/브라우저 내 복호화 키 **0바이트** (`233 B` 디코이 `app.wasm`); 정적 **`K_bin`은 서버 밖으로 나가지 않으며**, WASM `session_key`도 임시 X25519 유도(`/lease` JSON 미전송), 모든 스트림에 **128비트 Tardos 공모 저항 핑거프린트** 각인 | 오프라인 정적 추출을 차단하고 사용자별 즉시 철회(`--user-tokens-file`)를 지원합니다. 로컬 RAM 실행 코드는 맞춤형 커널/`ptrace`/브라우저 도구를 쓰는 인가된 사용자가 여전히 덤프할 수 있으나, 128비트 Tardos 워터마킹이 단독 유출과 2인 공모 유출 모두 정수 Z-점수(`Z >= +3.80σ`, `libm` 미사용, 무고한 사용자 오탐 제로)로 특정하고 Poly-VM v4가 덤프 후 역공학 비용 상승을 제공합니다. |
| **Tier 3 — 서버 측 원격 엔클레이브** | `--fir-enclave` (네이티브 & `--target wasm32 --fir-enclave`), `--enclave-export`, `--enclave-sign-key-hex`, `--key-out` (자동 생성 키 기본 필수), `firl-serve` (`--allow-fn`, `v1.6.0` `--enclave-probe-limit N`), `firl-web-serve` `POST /rpc`, `0600` 서명 `.firsrv` v3 | 클라이언트 내 비밀 함수 **0바이트**; `FIR_ENCLAVE_FLAG_PUBLIC`이 표시된 진입점만 서버의 제로 시스템콜·100만 명령 연료 제한 샌드박스에서 실행(**토큰/`user_id`별 RPC 속도 제한 + `v1.6.0` 적응형 프로브 잠금 `--enclave-probe-limit N`, 기본 `32`/60초**) | 인가된 사용자가 클라이언트에서 `gdb`를 돌려도 비밀 로직을 덤프할 수 없으며, `FIR_USER_TOKEN` 철회 시 실행이 즉시 중단됩니다. `v1.6.0` 적응형 프로브 잠금은 고유 인자 열거 스윕(예: 8비트 `0..255` 오라클 수집)을 `ERR_PROBE_LOCKOUT` / HTTP `429`로 단계 차단하면서도 정상적인 반복 호출에는 불이익을 주지 않습니다. *정직한 한계:* 매우 좁은 입력 도메인을 장기 저속으로 분산 질의하는 수학적 오라클 노출 자체는 없앨 수 없으므로 넓은 입력·컨텍스트와 속도 제한을 함께 설계하세요. |

### Tier 1 — 오프라인 강화 (`--fir` / `--fir --shield=max` / `--with-stdlib --fir`)
오프라인 Linux 빌드에서 `v1.4.7`은 기존 자체 키 `FIR2` 평문 x86 래퍼를 **강화 다형성 VM + MBA v2**로 교체했습니다.
1. **함수별 독립 키**: 각 함수가 `HMAC-SHA256(seed, src_hash || fn_id)`로 독립 키를 유도하며, 전역 `_fv_m`이나 `vm_seed`가 없습니다.
2. **64-슬롯 computed-goto 러너**: **`v1.4.3` 대비 약 4.2× 빠름** (`20M` mod-LCG 촘촘한 루프에서 `24×` → `5.7×`).
3. **이중 MBA 별칭 & 아핀 스택 인코딩**: 이중 Mixed Boolean-Arithmetic 별칭과 아핀(affine) 스택 인코딩으로 연산과 스택 흐름을 감춥니다.
4. **`FPVM_STR` & `FPVM_HOSTCALL`**: 문자열 암호화와 표준 라이브러리 호스트콜을 VM에서 직접 처리하여 **`examples/galaga.jds` 7/7 함수 전체**를 VM 안에서 컴파일·실행합니다.
5. **Poly-VM v4 강화 · 단방향 상수 비교 및 슈퍼-옵코드 융합 (`v1.4.10`–`v1.4.16`)**: **루프 인식 암호화 `.rodata` 스트림 복호화**로 평문 `_db` 스택 버퍼를 제거하면서 루프 함수에는 고속 `~4–6×` 캐시 키스트림을 유지하고, 루프가 없는 직선·재귀 함수(`!has_loop`)는 호출마다 264 B `_kp` 재구축·소거 및 미사용 `_lrem` 스택 프레임 없이 즉석 복호화합니다. `v1.4.16`에서는 **진정한 단방향 128비트 Custom-IV SHA-256 상수 비교 (`_fv_owh128`)**(`v1.4.15`의 단계별 역산 가능 6라운드 전단사를 64라운드 Davies-Meyer Custom-IV SHA-256 단방향 해시로 교체 — 128비트 다이제스트, 사이트별 솔트, 마스킹 라운드 상수, `--forge-seed` 합성 커스텀 IV로 표준 SHA-256 시그니처 제로; 공식·단조 빌드 및 Tier 1·Tier 2 PIC 모두에서 디컴파일된 C에서도 고엔트로피 64비트 상수의 대수·SMT 역산을 차단하며 `2^64` 전수 탐색 필요 · 충돌 확률 `2^-128`, 루프·재귀 속도 저하 `0%`)를 적용하고 `v1.4.15`의 **슈퍼-옵코드 융합**(64-슬롯 무작위 ISA의 Tier 1·Tier 2 PIC 내부에서 `loc = loc + 1`, `loc +/- CONST`, `if loc <= CONST`, `while loc_a < loc_b`를 융합해 루프·재귀의 VM 디스패치 오버헤드를 낮추고 `--forge-seed`마다 피연산자 배치를 변경)과 함께 동작합니다. 여기에 `v1.4.14`의 **VM 내부 인코딩 자기 재귀**가 더해져 자기 재귀 함수를 깊이 `64`까지 내부 동형 인코딩 호출 프레임 스택(`_fr_pc`, `_fr_loc`, `_fr_lp`)으로 VM 안에서 직접 실행하며, 재귀 경계의 C-ABI 호출·재진입 오버헤드, 호출별 키 재구축, 인자·반환값 평문 복호화를 제거합니다(재귀 인자와 중간 반환값을 끝까지 동형 `E(v)` 형태로 유지, 내부 호출 `16,384`회마다 `_fv_guard_*` 실행으로 `g_fir_ok_seal`과 활성 `_A`/`_B` 모두 오염, 종료 시 프레임 소거, 깊이 `>= 64`에서 일반 C 호출 스택으로 매끄럽게 폴백). 또한 **직접 인라인 x86-64 시스템콜**(`syscall`/`getenv`/`prctl`/`setrlimit`에 대한 `LD_PRELOAD` libc 후킹 무력화), **동형 아핀 스택 인코딩** `E(v) = (v * A + B) mod 2^64`, 오프셋 결합 비선형 즉시값 + `_ret_ok` 센티넬 가드, 그리고 비영 무결성 봉인 `g_fir_ok_seal` + 아웃오브라인 콜드 가드(`_fv_guard_*`, `#0`번째 호출 무조건 실행 및 이후 `4,096`회 호출마다 직접 시스템콜 `TracerPid` + `FNV-1a-64` 바이트코드 무결성 검증, 탐지 시 `g_fir_ok_seal` 영구 오염)를 적용합니다.
6. **절차적 파이프라인 합성 (`--forge-seed`) & Variant Forge (`.jvar`)**: `judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed <64-hex|auto> [--key-out <path>]`로 개인 컴파일러를 단조하면 해당 시드에 대한 `B1 == B2` 고정점 재현성을 검증하면서 컴파일 시점 구조 프로파일이 `my_judeccaFIR`에 절차적으로 합성됩니다(4단계 `WRAP`/`UNWRAP` 스택 래퍼, `_fv_owh128` 고유 IV 및 마스킹 라운드 상수 `synth=W4H128`, 시드별 슈퍼-옵코드 배치, 스트림/MBA/봉인/안티디버그/WASM 패밀리, `.j9` 도메인 바인딩). 완전한 구조·와이어 포맷 독립성이 필요하면 **Variant Forge (`v1.5.0`+)**(`variant-init`, Mode A `--variant my_secret.jvar`, Mode B `spawn-variant`)로 **4종 VM 디스패치 토폴로지(`T0`–`T3`)**, **4..8단계 인코딩 대수(`wrap_chain`)**, **3종 단방향 해시 패밀리(`H0` SHA-256 / `H1` BLAKE2s-256 / `H2` ChaCha/ARX) + 2..8회 커스텀 `.jvar` 믹스 라운드(`mix_chain`, 표준 암호 상수 제로)**, **4종 바이트코드 프레이밍 모드**, **커스텀 와이어·컨테이너 매직 + `hdr_perm` `0..5`**(변형 출력 바이너리 내 `Judecca`/`FIR` 문자열 `0`개), 그리고 선택적 비공개 방언 키워드까지 맞춤 구성해 오픈소스를 클로즈드소스 블라인드 역공학 수준으로 끌어올립니다. `my_judeccaFIR`와 `--variant` 컴파일러는 **비공개 빌드 도구**로 취급하고 배포하지 마세요. 자세한 내용은 [Judecca Variant Forge](Variant-Forge-ko)와 [Personal Forge (FIRF1)](Personal-Forge-ko)를 참고하세요.
7. **`v1.5.1`–`v1.5.2` 성능 엔진 및 선택적 함수 가상화**:
   - **경계 래핑 동형 핫 ALU (기본 ON) + `--wrap-every-op` (옵트인 초강경 모드)**: Variant Forge의 4..8단계 `wrap_chain`을 바이트코드 상수·진입/반환 ABI·비교 피연산자·함수 간 경계에 유지하면서 핫 스택/로컬 ALU는 동형 아핀 `E(v) = A*v + B`(**`_st[]`/`_loc[]` 평문 제로**)로 처리해 약 2.5× 변형 루프 부하를 없앱니다. 모든 ALU 연산별 래핑을 원하면 `--wrap-every-op`를 전달하세요.
   - **임시 사전 디코드 직접 스레디드 VM (`--vm-fast` / `FIR_VM_FAST=1`) + `v1.5.2` 보호 리프 헬퍼 인라이닝 및 봉인 키 스케줄 캐시**: 루프·재귀 함수 바이트코드를 최상위 진입 시 한 번만 스택 로컬 테이블로 디코드하고 암호화된 `E(c)` 즉시값과 마스킹된 핸들러 디스패치로 실행한 뒤 호출 `#0` 시 `g_fir_ok_seal`에 결합된 원자적 봉인 캐시(`_fc.dt[]`)로 보관(Tier 2 PIC는 반환 시 소거)하며 `_fv_owh128`과 콜드 직접 시스템콜 `_fv_guard_*`를 유지합니다. **`v1.5.2`**에서는 작고 순수한 보호 헬퍼 함수를 암호화된 Poly-VM 바이트코드 내 보호 호출자로 자동 융합하고 `#0`번째 호출에서 함수별 아핀 키를 봉인 캐싱해, 함수를 제외하거나 보호 강도를 낮추지 않고도 고정소수점 망델브로 집합 같은 헬퍼 집약 워크로드를 전체 `--fir --vm-fast` 상태에서 크게 가속합니다. *(정직한 트레이드오프: 상수는 `E(c)`로 유지되고 인라인 헬퍼도 암호화된 Poly-VM 바이트코드 안에 머물며 핸들러 포인터는 마스킹·종료 소거되지만, 함수 실행 중에는 스택에 임시 사전 디코드 프레임이 존재합니다.)*
   - **산술 슈퍼-옵코드 융합 (`MUL_IMM`, `ADD_IMM_S`, `MOD_IMM`) & 검증된 분기 없는 이항 고속 경로 (상시 ON)**: **보안 손실 제로**로 산술 루프 디스패치 횟수를 줄입니다.
   - **선택적 함수 가상화 (`--fir-only <fn1,fn2,...>` & `--fir-exclude <fn1,fn2,...>`)**: 핫 연산·렌더링 루프는 순수 네이티브 C 속도로 돌리고 선택한 비밀·라이선스·안티치트 함수만 동일 바이너리 안에서 전체 Poly-VM + Variant Forge로 감싸며, **엄격한 오타 차단**(존재하지 않는 함수명이 있으면 오류)과 **빈 보호 대상 방지**를 내장합니다. *(정직한 트레이드오프: 제외된 함수는 일반 네이티브 기계어로 컴파일되므로 비비밀 핫 루프만 제외하세요.)*
   - **`--fir` 환경 `.jds` 표층 언어 완전 호환 (`v1.5.2`–`v1.6.0`)**: `runtime/fir_surface_desugar.c`가 제로 오버헤드 SROA `struct`/`impl`, `enum`(`S::B` & `S.B`) + `match`, 스택 스칼라 확장 고정 배열(`N <= 64`, 경계 안전) + **`v1.6.0` 대형 고정 배열(`65..65,536`, `--with-stdlib` 불필요)** + 내장 `bytes_*_u16` 동적 버퍼, **`v1.6.0` 일급 부호 있는 `i64` 및 `libm` 없는 IEEE-754 `f64`**, **`v1.6.0` 다중 파일 `import "rel/path.jds";` 및 65KB 초과 청크 정규화**, 진정한 단락 평가 `&&`/`||`, `assert(cond)`, 타입 인식 `print(...)`을 네이티브와 `--fir`/`--vm-fast`/Variant Forge 모두에서 일관되게 내려보냅니다.
8. **`v1.6.0` 경계 강화 도구 (`security-audit`, `--strict-secret-entropy`, `--anti-step`)**:
   - **정적 저엔트로피 비밀 검사 (`judeccaFIR security-audit <file.jds> [--json]` & `--strict-secret-entropy`)**: Tier 1 오프라인 빌드에서 `<= 16-bit` 비밀 상등 비교(`W4001` 경고 / `--strict-secret-entropy` 시 `E4001` 빌드 차단)를 정적으로 감지하고, `>= 64-bit` 고엔트로피 비밀 사용 또는 Tier 3 `--fir-enclave` 전환을 안내합니다.
   - **옵트인 타이밍 이상 안티스텝 가드 (`--anti-step` / `FIR_ANTI_STEP=1`)**: 콜드 `_fv_guard_*` 경로 내부에서 단조 시계(Linux 직접 시스템콜 `228` `clock_gettime` / Windows `QueryPerformanceCounter`)를 확인해 `> 250 ms` 단일 스텝 디버깅이나 중량 에뮬레이션 지연을 탐지하면 `g_fir_ok_seal`을 조용히 오염시킵니다. *(정직한 한계: 동적 스텝 분석 난이도를 높이는 방어 계층이며, 클록을 가상화하거나 로컬 RAM을 직접 읽는 공격자의 물리 법칙 자체를 무력화하지는 못합니다.)*

> **정직한 위협 모델 (Tier 1):** `_fv_owh128` 기반 고엔트로피 64비트 상수 비교는 디컴파일된 C에서도 대수·SMT 역산을 차단하지만(`2^64` 전수 탐색 필요, 충돌 확률 `2^-128`), `u8 == 173` 같은 작은 8비트 입력은 정보 이론상 256개 값으로 전수 탐색 가능하므로 `security-audit` / `--strict-secret-entropy`로 사전 차단하세요. `--anti-step`은 단일 스텝 디버깅·중량 에뮬레이션 지연을 조용히 오염시키지만 로컬 RAM 물리 법칙 자체를 깨지는 못하며, `--vm-fast`는 실행 중 스택에 임시 사전 디코드 프레임을 두고(상수는 `E(c)` 유지, 핸들러 포인터는 마스킹·종료 소거), `--fir-only`/`--fir-exclude` 제외 함수는 일반 네이티브 코드로 실행됩니다 — 비밀 로직이 클라이언트 RAM에 절대 들어가면 안 될 때는 Tier 2 V5 및 Tier 3(`--fir-enclave`)를 사용하세요.

## 크로스 플랫폼 실행 파일 빌드 (`judeccaFIR 1.6.0`)

| 타깃 | 별칭 | 출력 형식 | 상태 |
|---|---|---|---|
| `linux-x86_64` (기본값) | — | Linux x86-64 ELF64 | 런타임 검증 완료 |
| `windows-x86_64` | — | Windows x86-64 PE32+ (`.exe`) | **실제 실행 가능 크로스 컴파일 (`v1.6.0`)** — `x86_64-w64-mingw32-gcc` / `FIR_CC_WINDOWS` (`--fir --shield=max` 시 Win32 안티디버그 + `FNV-1a` 무결성 포함; 스텁은 `--allow-experimental-stub`) |
| `aarch64-linux` | `linux-arm64` | AArch64 Linux ELF64 | **실제 실행 가능 크로스 컴파일 (`v1.6.0`)** — `aarch64-linux-gnu-gcc` / `FIR_CC_AARCH64` (스텁은 `--allow-experimental-stub`) |
| `aarch64-macos` | `macos-arm64` | Apple Silicon ARM64 Mach-O 64-bit | 실험적 / 스텁 (`--allow-experimental-stub` 필요) |

### Linux x86-64 ELF64
```bash
./judeccaFIR build app.jds --fir --shield=max --anti-step -o app_linux
./app_linux
```

### Windows PE32+ `.exe` (실제 크로스 컴파일 — `v1.6.0`)
`x86_64-w64-mingw32-gcc`(또는 `FIR_CC_WINDOWS`)가 설치되어 있으면 실제 실행 가능한 Windows PE32+ `.exe`를 자동 컴파일합니다. `--fir --shield=max`에서는 Win32 `IsDebuggerPresent` / `CheckRemoteDebuggerPresent` 안티디버그와 `FNV-1a` 바이트코드 무결성 검증이 포함되며, `--anti-step`에서는 Win32 `QueryPerformanceCounter`(`QPC`) 기반 타이밍 이상 가드가 결합됩니다. 크로스 컴파일러가 없으면 설치 안내와 함께 페일 클로즈로 종료합니다.
```bash
# 실제 실행 가능한 Windows x86-64 PE32+ .exe 빌드
./judeccaFIR build app.jds --fir --shield=max --target windows-x86_64 -o app.exe
file app.exe
# app.exe: PE32+ executable (console) x86-64, for MS Windows

# 크로스 컴파일러 없이 스텁 컨테이너만 생성해야 하는 경우
./judeccaFIR build app.jds --fir --target windows-x86_64 --allow-experimental-stub -o app_stub.exe
```

### AArch64 Linux ELF64 (`--target aarch64-linux` / `linux-arm64` — `v1.6.0`)
`aarch64-linux-gnu-gcc`(또는 `FIR_CC_AARCH64`)가 설치되어 있으면 실제 실행 가능한 ELF64 aarch64 바이너리를 자동 컴파일합니다. 크로스 컴파일러가 없으면 설치 안내와 함께 페일 클로즈로 종료합니다.
```bash
# 실제 실행 가능한 AArch64 Linux ELF64 빌드 (별칭: --target linux-arm64)
./judeccaFIR build app.jds --fir --target aarch64-linux -o app_arm64_linux
file app_arm64_linux
# app_arm64_linux: ELF 64-bit LSB executable, ARM aarch64, version 1 (SYSV)

# 스텁 컨테이너만 생성해야 하는 경우
./judeccaFIR build app.jds --fir --target aarch64-linux --allow-experimental-stub -o app_arm64_stub
```

### Apple Silicon ARM64 Mach-O 64-bit (`--target aarch64-macos` / `macos-arm64`)
```bash
./judeccaFIR build app.jds --fir --target aarch64-macos --allow-experimental-stub -o app_arm64_macos
# 별칭: --target macos-arm64
file app_arm64_macos
# app_arm64_macos: Mach-O 64-bit arm64 executable
```

## Tier 2 — 외부 키 (`FIR3` AEAD) & 워터마크 임시 스트리밍 V5 (`K_bin` & `session_key` 보호)

Tier 2는 **클라이언트 바이너리와 브라우저 파일 내부에 복호화 키 바이트를 단 1바이트도 포함하지 않습니다.**

### 네이티브 외부 키 모드 (`--fir --external-key`, `FIR3` AEAD)
실행 페이로드를 **`FIR3` AEAD**(`SHA-256 CTR` + Encrypt-then-MAC `HMAC-SHA256`)로 암호화하며, 바이너리별 유도 키 `FIR_EXEC_KEY` = `K_ext = HMAC-SHA256(key, "JUDECCA-EXT-KEY-V3\0" || bin_id)`를 출력·요구합니다(`--fir-lease`의 `"JUDECCA-BIN-KEY-V3\0"`과 도메인 분리). `v1.4.11`부터 **`--key-out <path>`(`0600`) 지정이 기본 필수**이며 `--print-key-unsafe`를 명시하지 않으면 비밀 키를 `stderr`에 출력하지 않습니다.

```bash
./judeccaFIR build app.jds --fir --external-key --key-out app_ext.key -o app_ext
FIR_EXEC_KEY="$(cat app_ext.key)" ./app_ext
```

### 네이티브 워터마크 스트리밍 V5 (`firl-keygen` + `firl-serve` V5 + `--fir-lease` + `firl-trace-watermark`)
`v1.4.11`에서 임시 서버 스트리밍 V4(`v1.4.10`)를 순수 C11 기반 **워터마크 스트리밍 V5**로 강화했으며, **`v1.4.16`**에서 워터마킹을 **128비트 Tardos 공모 저항 핑거프린팅**으로 업그레이드했습니다. `--fir-lease`는 서버 호스팅 서명 `.firbin` 번들(`FBN5`)을 생성하며, 스트리밍 페이로드는 평문 x86-64가 아닌 독립형 PIC **Poly-VM v4** 바이너리입니다(`_fv_owh128` 단방향 상수 비교와 슈퍼-옵코드 융합 포함). 러너는 **직접 인라인 시스템콜**(`mmap`/`mprotect`/`munmap` + 안티디버그)로 실행하고(`op=0x03`, `F4` 프레이밍; **정적 `K_bin`은 서버 밖으로 나가지 않으며**, 정적 키 리스 `op=0x01`은 `--allow-static-key-lease` 미지정 시 기본 비활성화), `firl-serve`가 암호화된 Poly-VM 바이트코드 내부에 구별 불가능한 이중 옵코드 변형(`ADD`/`ADD_B`, `XOR`/`XOR_B`, `SUB`/`SUB_B`)으로 **128개 이진 Tardos 핑거프린트 사이트**(실시간 `wm_bc_mask` 재마스킹 병행)를 각인합니다. 두 고객(Alice + Bob)이 공모해 사본을 비교하고 서로 다른 바이트를 모두 지우거나 뒤섞더라도 실행이 유지되는 한 약 64개의 동일 위치가 온전히 살아남으며, `firl-trace-watermark`가 정수 Z-점수(`Z >= +3.80σ`, `libm` 미사용, 무고한 사용자 오탐 제로)로 공모자 양쪽을 모두 특정합니다.
- **임시 X25519(RFC 7748) + HKDF-SHA256(RFC 5869) + AEAD** TCP 통신: 바이너리 내 정적 `AK`/`MK` 제거, 평문 `CHALLENGE`/`LEASE` 제거, `FIR_LEASE` 재전송 차단.
- **즉시 철회 가능한 `bin_id` 바인딩 토큰 (`FIR_USER_TOKEN` + `--user-tokens-file`, `v1.4.8` ACL)**: 실행마다 사용자별 `FIR_USER_TOKEN`을 검증하며 `--user-tokens-file`에서 토큰을 빼면 즉시 차단됩니다. `v1.4.8`부터 `firl-serve`는 특정 `bin_id`에 바인딩된 토큰(`<user>:<token>@<bin_id>`, 명시적 와일드카드 `@*`, 또는 `--allow-unbound-tokens`)을 요구해 앱 A용 토큰으로 앱 B를 리스하거나 호출하는 행위를 막습니다.
- **바이너리별 키 격리**: 고유 키 `K_bin = HMAC-SHA256(master_key, "JUDECCA-BIN-KEY-V3\0" || bin_id)`를 유도해 바이너리 L1이 노출되어도 바이너리 L2에 대한 정보는 전혀 드러나지 않습니다.
- **X25519 키쌍 생성 (`firl-keygen`) & 포렌식 유출 추적 (`firl-trace-watermark`)**: `firl-keygen`으로 키쌍을 만들고, 유출된 네이티브 RAM 덤프에 `firl-trace-watermark`를 실행해 고객 워터마크를 추출하고 유출 고객 토큰을 특정해 즉시 철회할 수 있습니다.
- **논블로킹 동시성**: 유휴 타임아웃 포함 `poll()` 루프(`v1.4.4`)와 `--allow-legacy-lease` 영구 제거(`v1.4.5`, 종료 코드 `2`)를 유지합니다.

```bash
# 1단계: X25519 서버 키쌍 생성 (전체 firl-serve V5 옵션은 ./judeccaFIR --help 참고)
./judeccaFIR firl-keygen

# 2단계: --lease-bundle app_leased.firbin --user-tokens-file tokens.txt로 firl-serve V5 실행
# 3단계: 스트리밍 V5 실행 파일 빌드 후 FIR_USER_TOKEN으로 실행
./judeccaFIR build app.jds --fir --fir-lease 127.0.0.1:9443 -o app_leased
FIR_USER_TOKEN="<user-token>" ./app_leased; echo "server ON exit=$?"
# 서버 종료 또는 FIR_USER_TOKEN 누락·철회 시 -> 페일 클로즈 (exit=5)

# 4단계: 유출된 네이티브 RAM 덤프에서 유출 고객 토큰 추적
./judeccaFIR firl-trace-watermark --dump leaked_ram.bin --key-hex "$KEY" --user-tokens-file tokens.txt
```

### WASM Shield V5 (`--target wasm32 --fir-shield` + `firl-web-serve` V5)
- **233 B 디코이 전용 `app.wasm`**만 배포합니다(**사용자 함수·코드 0바이트** — `main` 재익스포트나 `global 0` 1바이트 패치가 원천 불가).
- `v1.4.11`부터 WASM 상수가 분할·난독화된 서버 호스팅 서명 `.firwasm` 번들(`FWM5`, 공개 웹루트에 정적 `payload.enc` 미배치)을 생성하고, `loader.js` + `firl-web-serve`가 **임시 X25519 키 교환**을 거쳐 세션 키를 합의합니다(HTTP `/lease` JSON 응답에 `session_key`가 **절대 포함되지 않으므로** 저장된 HAR/프록시 로그로 오프라인 복호화 불가; `Cache-Control: no-store`; `/lease`의 `"JUDECCA-WEB-LEASE-V3\0"`과 `POST /rpc`의 `"JUDECCA-WEB-RPC-V3\0"` 도메인 분리 유지).
- `firl-web-serve`가 서버 RAM에서 `.wasm`에 **128개 실시간 Tardos 비밀-쌍 핑거프린트 사이트**(`v1.4.16`, `v1.4.11`의 사용자별 10바이트 SLEB128 워터마크를 강화)를 각인하며, 단독 유출과 2인 공모 유출(사본을 비교해 다른 바이트를 지우거나 뒤섞은 경우 포함) 모두 `firl-trace-watermark`가 정수 Z-점수(`Z >= +3.80σ`, `libm` 미사용, 무고한 사용자 오탐 제로)로 유출 `user_id`를 정확히 특정해 즉시 철회할 수 있습니다.
- `--seed`를 생략하면 `/dev/urandom` 난수 `forge_id`를 생성합니다.
- 서버 비밀 기반 키드 **HMAC-SHA256** `/lease` 증명 검증(`FIRL_PROOF_SECRET` / `--proof-secret` / 임시 CSPRNG), OS CSPRNG IP 바인딩 난스, HTTP/FIRL 스머글링 차단, 상수 시간 `fir_ct_eq`, IP별 속도 제한(HTTP `429`; 루프백 프록시 신뢰 미설정 시 위조 `X-Forwarded-For` / `CF-Connecting-IP` 무시), 5초 Slowloris 데드라인을 그대로 유지합니다.

```bash
./judeccaFIR build examples/web_demo.jjs --target wasm32 --fir-shield --web-out dist_web
./judeccaFIR firl-trace-watermark --dump leaked.wasm --key-hex "$KEY" --user-tokens-file users.txt
```

> **`v1.4.5` `--web-out` `loader.js` 안내**: 구형 `proofMix`가 제거되었습니다. 이제 `loader.js`는 `/api/lease-proof`(`window.__JUDECCA_LEASE_PROOF_URL__`로 재정의 가능, `credentials: 'include'`)에서 서명된 증명(또는 프록시 리스)을 받아옵니다. `FIRL_PROOF_SECRET`은 반드시 인증된 백엔드에만 보관하고 브라우저 JS에는 **절대** 포함하지 마세요.
>
> **`v1.4.6`–`v1.6.0` `lease_proxy_example.py` 안내**: `--fir-lease`가 설정될 때(`--fir-shield` 빌드 포함) 생성됩니다. 기본 `127.0.0.1:19460`에서 동작하며, 필수 자격 증명이 없으면 시작을 거부하고 Bearer/쿠키 인증을 상수 시간으로 검증합니다(불일치 시 `401`). `v1.4.8`부터는 일치하는 `Origin` 헤더가 필수(누락·불일치 시 `403`)이며 `SESSION_TOKENS` 또는 `SESSION_TOKEN` + `ALLOWED_BIN_IDS`로 사용자별 `bin_id` 바인딩을 명시해야 하고, `v1.4.9`부터 `ThreadingHTTPServer`로 동작하며, 엄격한 `3.0 s` 전체 요청 wall-clock 데드라인(분산 slow-drip 고갈 방어)·`MAX_PER_IP = 4`·토큰별 `:lease` / `:rpc` 스코프 분리를 강제합니다. 공개 웹루트에서는 **절대** 제공하지 마세요.
>
> **정직한 한계 (Tier 2):** 로컬 RAM 실행 코드는 맞춤형 커널/`ptrace`/브라우저 도구를 쓰는 **인가된 사용자**가 여전히 덤프할 수 있습니다. 128비트 Tardos 워터마킹은 단독 유출과 2인 공모 유출 모두에 대한 귀속 추적(`firl-trace-watermark` 정수 Z-점수 `Z >= +3.80σ`)을, Poly-VM v4는 덤프 후 역공학 비용 상승을 제공합니다. 비밀 로직이 클라이언트 RAM에 절대 들어가면 안 될 때는 **Tier 3**(네이티브 또는 WASM `--fir-enclave`)을 사용하세요.

### 네이티브 휘발 소거 (`--fir-on-the-fly`)
실행 직후 복호화된 런타임 버퍼를 `fir_secure_zero`로 휘발성 제로 와이프합니다.
```bash
./judeccaFIR build app.jds --fir --fir-on-the-fly -o app_otf
```

## Tier 3 — 서버 측 원격 엔클레이브 (`--fir-enclave` & `firl-web-serve` `POST /rpc`)

인가된 사용자라도 **비밀 로직이 클라이언트 RAM에 절대 올라가면 안 될 때** 사용합니다.
- **`--fir-enclave`**는 순수 비밀 함수를 **`0600` `HMAC-SHA256` 서명 `.firsrv` v3 바이트코드 번들**(`--enclave-sign-key-hex` / `FIRL_ENCLAVE_KEY_HEX`; 자동 생성 키는 `--print-key-unsafe` 미지정 시 `--key-out <path>`(`0600`) 기본 필수; 구형 v1 무조건 거부, 미서명 v2는 `--allow-unsigned-enclave` 미지정 시 기본 거부)로 컴파일해 `firl-serve`(네이티브 X25519 인증 RPC) 또는 `firl-web-serve`(`"JUDECCA-WEB-RPC-V3\0"` 세션 HMAC 인증 **`POST /rpc`**)에서 호스팅합니다. `v1.4.11`의 IP 및 토큰/`user_id`별 RPC 속도 제한에 더해, **`v1.6.0`에서는 적응형 프로브 잠금(`--enclave-probe-limit N`, 기본 `32`/60초)**을 기본 적용합니다. 60초 창 안에서 서로 다른 고유 인자를 연속으로 훑는 열거 스윕(예: 8비트 `0..255` 오라클 수집)을 탐지하면 단계적 임시 잠금(`ERR_PROBE_LOCKOUT` / HTTP `429`)을 발동하며, 같은 인자를 반복 호출하는 정상 트래픽에는 불이익을 주지 않습니다.
- **함수 공개 허용 목록 (`v1.4.8`–`v1.4.9`)**: `.firsrv` v2/v3가 `FIR_ENCLAVE_FLAG_PUBLIC`을 기록하며, 기본으로는 최상위 진입점(`main` 또는 클라이언트가 호출하는 경계 함수)만 외부 호출을 허용합니다(빌드 시 `--enclave-export <fn1,fn2>`로 지정; 서버 측 `--allow-fn <id>`는 공개 내보내기와의 교집합으로 더 좁히는 허용 목록이며 비공개 함수를 확장하지 않습니다).
- 서버는 **제로 시스템콜·100만 명령 연료 제한 샌드박스** 안에서 `.firsrv` 함수를 실행합니다(`v1.4.9`부터 `max <N>`이 없는 **모든** `.jds` `while` 반복문(`word u8`과 `word u64` 모두)이 `1,000,000,000` 상한 + 조기 `:break;`로 내려가므로 엔클레이브·VM·네이티브 모두 255회를 넘어 정확히 동작하며, 폭주 루프도 255회째에 조용히 반환하지 않고 100만 명령 연료 한도에 깔끔히 도달합니다).
- 클라이언트 바이너리에는 **비밀 함수가 0바이트**만 남고 X25519(또는 웹 세션 HMAC) 인증 RPC 스텁만 들어 있습니다. 인가된 사용자가 클라이언트에서 `gdb`를 돌려도 비밀 로직을 덤프할 수 없으며 `FIR_USER_TOKEN`을 철회하면 실행이 즉시 중단됩니다.

> **정직한 한계 (Tier 3):** `--enclave-probe-limit`는 단시간 오라클 열거 스윕을 효과적으로 차단하지만, 서버 엔클레이브 내부라도 입력 도메인이 매우 좁은 함수(예: 단일 `u8` 인자)를 여러 계정에 걸쳐 장시간 천천히 질의하는 수학적 오라클 노출 자체를 없앨 수는 없습니다. 엔클레이브 인터페이스는 넓은 입력·컨텍스트와 서버 측 속도 제한·프로브 잠금을 함께 전제로 설계하세요.

```bash
# 네이티브 클라이언트 + 0600 서명 .firsrv v3 서버 번들 (--key-out으로 0600 파일에 키 저장)
./judeccaFIR build app.jds --fir-enclave [--enclave-export fn1,fn2] --key-out enclave.key -o app_enclave

# 적응형 프로브 잠금(60초당 고유 인자 32개 기본, 필요 시 조정)으로 firl-serve / firl-web-serve 실행
./judeccaFIR firl-serve --enclave-bundle app_enclave.firsrv --enclave-probe-limit 32 ...

# WASM Tier 3 엔클레이브 (디코이 app.wasm + RPC loader.js -> firl-web-serve POST /rpc; 브라우저 내 비밀 코드 0 B)
./judeccaFIR build examples/web_demo.jjs --target wasm32 --fir-enclave --web-out dist_enclave
```

## `v1.3.0` 옵트인 보호 스위트 (Opt-In Protection Suite)

`judeccaFIR 1.3.0`은 `--fir`, Personal Forge, `FIRL:` 리스와 깔끔하게 결합되는 4가지 옵트인 보호 계층을 추가합니다.

### 1. 함수·리터럴 단위 비선형 소스 바인딩 (`forge-bind` / `forge-unbind`)
**함수별·리터럴별 비선형 `SplitMix64`** 변환으로 `.jds` 소스를 암호학적으로 바인딩하고, 일치하는 키로 원본 소스를 정확히 복원합니다.
```bash
# 함수 및 리터럴 단위 비선형 SplitMix64 소스 바인딩 적용
./judeccaFIR forge-bind app.jds --key-hex "$KEY" -o app.bound.jds

# 일치하는 키로 원본 소스 복원
./judeccaFIR forge-unbind app.bound.jds --key-hex "$KEY" -o app.restored.jds
```

### 2. 로컬 오프라인 2FA (`forge-2fa-init`, `--2fa-local`), Discord Bot 2FA 및 네이티브 스튜디오 (`--2fa-discord`)
민감한 포지·빌드 작업에 완전 오프라인, 내장 **네이티브 스튜디오(`judeccaFIR gui`)**, 또는 Discord 대역 외(out-of-band) 2단계 인증을 적용할 수 있습니다.
- **로컬 오프라인 2FA (`forge-2fa-init` + `--2fa-local`)**: **RFC 6238 TOTP**와 **10,000라운드 PIN HMAC-SHA256** 기반 OTP 키 파일을 결합한 오프라인 2FA 검증입니다(`v1.4.4`부터 PIN 최소 길이 **8자** 강제; `v1.4.5`부터 반복·연속 PIN 거부 및 12자 이상 또는 2종 이상 문자 조합 요구; `v1.4.6`부터 흔한 패턴 거부; `v1.4.8`부터 리트스피크 치환 `@`/`4`→`a`, `3`→`e`, `1`/`!`→`i`/`l`, `0`→`o`, `$`/`5`→`s`, `7`→`t` 정규화 및 확장 키보드·흔한 비밀번호 차단 목록을 적용하며, 기존 8자 미만 OTP 키 파일 해제 시 `JUDECCA_2FA_STRICT_PIN=1`로 페일 클로즈 거부; `v1.4.9`부터 앞뒤 공백 패딩(` `, `\t`, `\r`, `\n`, `\v`, `\f`, `U+00A0`, `U+3000`)과 제어 문자를 거부하고 전각 ASCII · Latin-1 악센트 · 결합 기호(`U+0300..U+036F`)를 정규화하며, 가로/세로/대각선/Shift 키보드 패턴 및 `Word+Year`/`Word+digits` 구조를 탐지해 유효 엔트로피 하한(`≥ 40`비트)을 검증하는 강도 기반 검사기로 업그레이드했으며, 기존 8자 미만 OTP 키 파일 해제는 **기본 거부**되고 `JUDECCA_2FA_ALLOW_LEGACY_PIN=1` 설정 시에만 마이그레이션을 허용합니다; `v1.4.10`부터 비가시 Unicode `Cf` 거부, 내부 공백/이모지/구분자 제거 재검사, 달력 날짜·Dvorak/교차 행 패턴·브랜드 단어·연속 한글 탐지(정상 한국어 패스프레이즈 통과)를 추가하고 OTP 키 파일 해제 시에도 전체 강도 정책을 적용합니다; `v1.4.11` PIN v3에서는 키릴/그리스 유사 문자 ASCII 정규화, 확장 날짜(영문 월 이름·한글/CJK 날짜·2자리 연도·`2kYY`), 한글 두벌식 자모 키보드 워크, 역순+리트스피크 탐지를 추가하고 무작위 강력 8자 PIN 오탐 `0 / 10,000`을 달성했습니다).
  ```bash
  # 오프라인 TOTP + 10,000라운드 PIN HMAC-SHA256 기반 OTP 키 파일 초기화
  ./judeccaFIR forge-2fa-init

  # 로컬 오프라인 2FA 검증 필수화 (PIN은 JUDECCA_2FA_PIN 환경 변수로 전달)
  ./judeccaFIR build app.jds --fir --2fa-local -o app_2fa
  ```
- **네이티브 스튜디오 실시간 2FA & 오프라인 QR (`judeccaFIR gui`, `v1.3.3`~`v1.4.0`)**:
  - **`03 2FA` 탭**: `--2fa-discord 127.0.0.1:19455`와 호환되는 실시간 승인 대기열(원클릭 **승인 / 거부** + Forge 공유 시드 교체기)을 지원합니다. `v1.4.5`부터 네이티브 `judeccaFIR gui`와 `fir_gui_server` 승인 브리지는 **기본 닫힘(default-closed)**으로 동작하며, `POST /request`에 `X-Request-Token`(`JUDECCA_2FA_REQ_TOKEN` 또는 시작 시 생성되는 32자리 16진수 난수 토큰), `GET /poll`에 요청별 128비트 `poll_secret`을 요구합니다(`--allow-open-requests`로 해제 가능).
  - **`04 OTP & QR` 탭**: Google Authenticator / Authy / 1Password용 100% 오프라인 **ISO/IEC 18004 QR 코드** 생성과 **실시간 6자리 TOTP 검증기**를 제공합니다.
- **Discord Bot 2FA (`--2fa-discord` + `tools/judecca_discord_2fa_bot.py`)**: 기본 제공 컴패니언 봇(`tools/judecca_discord_2fa_bot.py`)과 연동해 Discord에서 대화형 승인을 받습니다.
  ```bash
  # 컴패니언 Discord 2FA 봇 실행
  python3 tools/judecca_discord_2fa_bot.py

  # 보호 빌드 시 Discord 2FA 승인 필수화
  ./judeccaFIR build app.jds --fir --2fa-discord -o app_discord_2fa
  ```

### 3. Shield 프로파일 (`--shield=max` / `--shield=stealth`) 및 문자열 암호화 (`--enc-strings`)
Tier 1과 결합되는 옵트인 컴파일 타임·런타임 강화 프로파일입니다(`v1.4.7`).
- **`--enc-strings`**: 컴파일 시점에 문자열 리터럴을 암호화(Tier 1 VM 내 `FPVM_STR` / XOR 마스킹)해 바이너리에 평문 문자열이 남지 않게 합니다.
- **`--shield=max` / `--shield=stealth`**: **Tier 1 강화 다형성 VM + MBA v2**(함수별 독립 키 `HMAC-SHA256(seed, src_hash || fn_id)`, 64-슬롯 computed-goto 러너(`20M` mod-LCG `v1.4.3` 대비 약 4.2× 빠른 `5.7×` vs `24×`), 이중 MBA 별칭, 아핀 스택 인코딩, `FPVM_STR` & `FPVM_HOSTCALL`, 전역 `_fv_m`/`vm_seed` 없음)에 무음 안티디버그 오염(`0xCC`/INT3 및 Linux `TracerPid` 검사)을 결합합니다.
```bash
./judeccaFIR build app.jds --fir --shield=max -o app_max
./judeccaFIR build app.jds --with-stdlib --fir -o app_stdlib_vm
./judeccaFIR build app.jds --fir --shield=stealth -o app_stealth
```

### 4. 46-옵코드 다형성 VM 순열 (`poly-vm <seed-hex>`)
`<seed-hex>`를 시드로 사용하는 **Fisher-Yates 셔플**로 전체 **46개 VM 옵코드**를 결정론적으로 재배열하여, 동일한 런타임 의미를 유지하면서도 시드별 고유 VM 명령어 인코딩을 생성합니다.
```bash
./judeccaFIR poly-vm "$SEED_HEX"
```

## 빌드 메타데이터 및 심볼 사전 옵션 (`v1.2.9–v1.2.9.1`)

### 바이너리 메타데이터 / 라이선스 노트 (`--embed-note` / `--embed-note-file`, `v1.2.9`)
런타임 동작에 영향을 주지 않고 사용자 지정 메타데이터 또는 라이선스 문구를 컴파일된 출력물에 깔끔하게 첨부합니다.
- **네이티브 ELF / PE / Mach-O**: 파일 끝에 `JNOTE1` 트레일러로 추가됩니다.
- **WebAssembly 1.0 (`--target wasm32`)**: 표준 W3C 커스텀 섹션 `"judecca.note"`로 출력됩니다.

```bash
# 인라인 텍스트 지정
./judeccaFIR build app.jds --fir --embed-note "License: MIT; Build: 2026-01" -o app_noted

# 파일에서 읽기 (네이티브 및 --target wasm32 모두 지원)
./judeccaFIR build examples/web_demo.jjs --target wasm32 --embed-note-file NOTICE.txt --web-out dist_web
```

### 내부 심볼 사전 리매퍼 (`--sym-dict <file>`, `v1.2.9.1`)
사용자가 제공한 단어 목록 파일을 이용해 선언된 내부 `fn` / `function` 이름을 `<dict_word>_<hex4>` 형식으로 1:1 치환합니다.
- 주석과 문자열 리터럴 바깥의 식별자만 안전하게 변환합니다.
- 진입점(`main`, `fir_entry` 등)과 표준 라이브러리 접두사는 자동으로 보존됩니다.
- 런타임 성능 저하나 동작 변화가 전혀 없습니다.

```bash
./judeccaFIR build app.jds --fir --sym-dict words.txt -o app_remapped
```

## 정직한 위협 모델 및 보안 경계 매트릭스 (`v1.6.0`)

Judecca FIR는 오프라인 바이너리에 불가능한 보장을 주장하지 않고 **Variant Forge + 세 가지 정직한 보안 티어**로 경계를 나눕니다. 배포 환경과 위협 모델에 맞는 조합을 선택하세요.

| 위협 시나리오 | 방어 결과 | 적용 티어 / 기능 | 정직한 운영 지침 |
|---|---|---|---|
| **오프라인 정적 분석 & 오픈소스 "무료 설계도" 기반 도구** (IDA, Ghidra, `strings`, 자동 언패커, 공개 소스 기반 역난독화 도구) | **공개 소스 설계도 약점 제거(클로즈드소스 블라인드 역공학 수준) 및 64비트 상수의 대수·SMT 역산 차단 (Tier 1 + Variant Forge `.jvar` / `--forge-seed`)** | **Tier 1** (`--fir` / `--fir --shield=max` / `--with-stdlib --fir`, `v1.5.1` `--fir-only`/`--fir-exclude`, `--vm-fast`, `--wrap-every-op`, `v1.6.0` `--anti-step`, `security-audit` / `--strict-secret-entropy`) + **Variant Forge (`.jvar` Mode A / Mode B)** 또는 `--forge-seed` | 강화 Poly-VM v4 + MBA v2는 함수별 독립 키 `HMAC-SHA256(seed, src_hash || fn_id)`, 직접 인라인 x86-64 시스템콜(`LD_PRELOAD` 무력화), 동형 아핀 스택 `E(v) = (v * A + B) mod 2^64`, 진정한 단방향 128비트 상수 비교(`_fv_owh128`), 산술·제어 슈퍼-옵코드 융합 + 검증된 분기 없는 이항 고속 경로, 루프 인식 암호화 `.rodata` 스트림 복호화(`~4–6×`), VM 내부 인코딩 자기 재귀, 이중 MBA 별칭, `FPVM_STR`/`FPVM_HOSTCALL`(`galaga.jds` 7/7 함수), `g_fir_ok_seal` + 콜드 `_fv_guard_*`를 적용합니다. `v1.6.0`에서는 `security-audit` / `--strict-secret-entropy`가 `<= 16-bit` 저엔트로피 비밀 비교(`W4001`/`E4001`)를 사전에 잡아내고, 옵트인 `--anti-step`(`FIR_ANTI_STEP=1`)이 콜드 `_fv_guard_*` 단조 시계 검사(Linux 직접 시스템콜 `228` / Win32 `QPC`, `> 250 ms`)로 단일 스텝 디버깅·중량 에뮬레이션 지연을 탐지해 `g_fir_ok_seal`을 조용히 오염시킵니다. 여기에 **Variant Forge(`.jvar`)**를 결합하면 VM 디스패치 토폴로지(`T0`–`T3`), 4..8단계 인코딩 대수(`wrap_chain`, `v1.5.1` 기본 경계 래핑으로 약 2.5× 변형 루프 부하 해소 · `--wrap-every-op` 옵트인), 단방향 해시 패밀리(`H0` SHA-256 / `H1` BLAKE2s-256 / `H2` ChaCha/ARX) + 2..8회 믹스 라운드(`mix_chain`, 표준 암호 상수 제로), 바이트코드 프레이밍(`0..3`), 커스텀 와이어·컨테이너 매직 + `hdr_perm` `0..5`(변형 출력 바이너리 내 `Judecca`/`FIR` 문자열 `0`개)까지 교체해 오픈소스의 "무료 설계도" 약점을 없앱니다. **정직한 한계:** `--anti-step`과 `security-audit`는 동적 스텝 분석과 저엔트로피 실수에 대한 방어를 강화하지만, 공격자 CPU에서의 로컬 RAM 물리 법칙이나 작은 입력 도메인의 오프라인 전수 탐색 수학 자체를 깨지는 못합니다. 또한 옵트인 `--vm-fast`는 실행 중 스택에 임시 사전 디코드 프레임을 두고(상수는 `E(c)` 유지, 핸들러 포인터는 마스킹·`memzero` 소거), `--fir-only`/`--fir-exclude`로 제외한 함수는 일반 네이티브 코드로 실행됩니다 — 필요에 따라 Tier 2 Tardos 워터마킹과 Tier 3 `--fir-enclave`를 사용하세요. |
| **키·토큰 없이 오프라인 추출 또는 웹 복제 시도** | **차단 — 클라이언트 내 복호화 키 0 B + 128비트 Tardos 공모 저항 워터마킹 (Tier 2)** | **Tier 2** (`--external-key`, `--fir-lease` + `firl-serve` V5, WASM `--fir-shield` + `firl-web-serve` V5, `firl-trace-watermark`) | 클라이언트 바이너리와 브라우저 파일 내부에 복호화 키가 1바이트도 없으며 정적 `K_bin`은 서버 밖으로 나가지 않습니다. `--external-key`(`FIR3` AEAD)는 기본 `--key-out`과 실행 시 `FIR_EXEC_KEY`가 필수이며, `--fir-lease`(`FBN5`)는 독립형 PIC Poly-VM v4를 직접 인라인 syscall + 임시 X25519 + **128비트 Tardos 이중 옵코드 공모 저항 핑거프린트**(`ADD`/`ADD_B`, `XOR`/`XOR_B`, `SUB`/`SUB_B`)와 `bin_id` 바인딩 `FIR_USER_TOKEN` ACL로 스트리밍합니다. WASM `--fir-shield`(`FWM5`)는 **233 B 디코이 전용 `app.wasm`** + 임시 X25519 키 교환(`/lease` JSON에 `session_key` 미포함) + **128개 실시간 Tardos 비밀-쌍 핑거프린트 사이트**로 보호합니다. **정직한 한계:** 로컬 RAM 실행 코드는 맞춤형 커널/`ptrace`/브라우저 도구를 쓰는 인가된 사용자가 여전히 덤프할 수 있습니다(`firl-trace-watermark`가 단독 유출과 2인 공모 유출 모두 정수 Z-점수 `Z >= +3.80σ` · `libm` 미사용 · 무고한 사용자 오탐 제로로 특정하고, Poly-VM v4가 덤프 후 역공학 비용 상승을 제공합니다). |
| **인가된 사용자가 클라이언트에서 `gdb` / RAM 덤프로 비밀 로직 추출 시도** | **차단 — 클라이언트 내 비밀 코드 0 B + 적응형 프로브 잠금 (Tier 3)** | **Tier 3** (`--fir-enclave`, `--enclave-export`, `--enclave-sign-key-hex`, `firl-serve` X25519 RPC, `firl-web-serve` `POST /rpc`, `v1.6.0` `--enclave-probe-limit N`, `0600` 서명 `.firsrv` v3) | 순수 비밀 함수를 `0600` `HMAC-SHA256` 서명 `.firsrv` v3 번들(`FIR_ENCLAVE_FLAG_PUBLIC` 공개 허용 목록 포함, `--allow-fn`으로 추가 축소 가능, 토큰/`user_id`별 RPC 속도 제한 + `v1.6.0` 적응형 프로브 잠금 `--enclave-probe-limit N` 기본 `32`/60초: 고유 인자 열거 스윕 탐지 시 `ERR_PROBE_LOCKOUT` / HTTP `429` 단계적 임시 잠금, 정상 반복 호출 무불이익)로 컴파일해 서버의 제로 시스템콜·100만 명령 연료 제한 샌드박스에서 실행합니다. 클라이언트에는 비밀 함수가 **0바이트**뿐이며(인증된 RPC 스텁만 포함) 인가된 사용자가 `gdb`를 돌려도 비밀 로직을 덤프할 수 없고 `FIR_USER_TOKEN` 철회 시 즉시 차단됩니다. **정직한 한계:** 적응형 프로브 잠금은 단시간 오라클 수집을 막지만, 입력 도메인이 매우 좁은 함수(예: 단일 `u8` 인자)의 저속·분산 블랙박스 질의 노출 자체를 수학적으로 없앨 수는 없으므로 넓은 입력·컨텍스트와 속도 제한을 함께 설계하세요. |
| **256-bit `--seed` (또는 단조 컴파일러 도메인) 없는 소스 유출** | **무음 디코이** | `forge-bind` + Personal Forge `.j9` + `--forge-seed` 도메인 바인딩 | 공식 릴리스 바이너리는 공개 검증을 위해 모든 사용자에게 100% 비트 동일(`B1 == B2`)합니다. 일치하는 `--seed`가 없거나, `--forge-seed` 비공개 컴파일러(`my_judeccaFIR`)로 봉인한 `.j9`가 `my_judeccaFIR` 밖으로 유출되면(`.j9`와 `--seed`가 모두 유출돼도) 조용히 디코이 로직으로 컴파일·해제됩니다(`--standard-domain`으로 옵트아웃 가능). |
| **소스 코드 + 컴파일러 바이너리 동시 유출** | **2FA 없이 차단** | `--2fa-local` (TOTP + PIN v3) / `--2fa-discord` (1회성 승인 + 알림) | 오프라인 RFC 6238 TOTP + 10,000라운드 PIN HMAC-SHA256(`--2fa-local`, PIN v3 강도 정책 적용) 또는 대역 외 1회성 Discord 승인(`--2fa-discord`, 소유자 알림 포함)을 통과하지 못하면 보호 빌드가 fail-closed로 중단됩니다. |

## `v1.6.0` `.jds` 언어 확장 · Ed25519 서명 · 실제 크로스 타깃 및 경계 강화 도구

| 영역 | `v1.6.0` 신규 기능 / 정직한 보안 경계 |
|---|---|
| **`.jds` 언어 확장 (`i64`, `f64`, 대형 배열, 다중 파일 `import`, >65KB)** | 일급 부호 있는 `i64`(`let x: i64 = -42;`, 부호 있는 `< <= > >= / % >>`, `print(x)` -> `-42`, 안전한 0 나눗셈·UB 없는 `INT64_MIN`) 및 `libm` 의존성 0의 IEEE-754 `f64`(`let pi: f64 = 3.14;`, 산술/비교/단항 `-`, `f64()`/`i64()`/`u64()` 캐스트, `print(pi)` -> `3.14`)을 지원하며 기존 부호 없는 `word u64`/`u8`과 100% 하위 호환됩니다. `N > 64` 고정 배열(최대 `65,536`, 예: `[0; 1024]`, `[0.0; 4096]`)은 `--with-stdlib` 없이 경계 검사 독립 버퍼로 자동 내려가며(`N <= 64`는 제로 힙 스칼라 SROA 유지), 상대 경로 `import "rel/path.jds";`(경로 순회·순환 차단, 다이아몬드 중복 제거)와 청크 정규화로 구형 65,534바이트 단일 파일 상한을 해제했습니다. |
| **내장 RFC 8032 Ed25519 서명 & `styx` 보안 강화 (H8 + 멀티 IP 공정성)** | `sig-keygen` / `sig-sign` / `sig-verify`로 외부 의존성 없이(`libc.so.6` 단일) 릴리스 아카이브와 `SHA256SUMS.txt`의 `.sig` 서명을 검증합니다. `styx`는 `--pin-pubkey`, `--pin-sha256`, `--require-pinned-key`(`STYX_REQUIRE_PINNED=1`), 레지스트리 Ed25519 서명 검증, `~/.styx/trusted_keys` TOFU 불일치 페일 클로즈(`E5032`), 그리고 `styx serve`의 128 클라이언트 상한 · `/24` 서브넷 상한 · 느린 헤더 퇴거를 적용합니다. |
| **실제 크로스 타깃 (`windows-x86_64` & `aarch64-linux`)** | `x86_64-w64-mingw32-gcc`(`FIR_CC_WINDOWS`)로 실제 실행 가능한 Windows x86-64 PE32+ `.exe`(`--fir --shield=max` 시 Win32 `IsDebuggerPresent`/`CheckRemoteDebuggerPresent` + `FNV-1a` 무결성 포함), `aarch64-linux-gnu-gcc`(`FIR_CC_AARCH64`)로 실제 실행 가능한 ELF64 aarch64를 자동 컴파일하며 크로스 컴파일러 부재 시 안내와 함께 페일 클로즈합니다(`--allow-experimental-stub`은 스텁 컨테이너용으로 유지). |
| **경계 강화 도구 (`security-audit`, `--enclave-probe-limit`, `--anti-step`)** | `judeccaFIR security-audit <file.jds> [--json]` 및 `--strict-secret-entropy`가 Tier 1 오프라인 빌드의 `<= 16-bit` 비밀 비교(`W4001`/`E4001`)를 사전 검출해 `>= 64-bit` 비밀 또는 Tier 3 `--fir-enclave`를 권장합니다. Tier 3 `--enclave-probe-limit N`(기본 `32`/60초)은 고유 인자 열거 스윕을 `ERR_PROBE_LOCKOUT` / HTTP `429`로 단계 차단하며 정상 반복 호출에는 불이익을 주지 않습니다. 옵트인 `--anti-step`(`FIR_ANTI_STEP=1`)은 콜드 `_fv_guard_*` 단조 시계 검사(Linux 직접 시스템콜 `228` / Win32 `QPC`, `> 250 ms`)로 단일 스텝·중량 에뮬레이션 시 `g_fir_ok_seal`을 조용히 오염시킵니다. *(정직한 한계: 동적 스텝 분석·저엔트로피 실수·오라클 수집을 방어하지만 로컬 RAM 물리 법칙이나 작은 입력 도메인의 오프라인 전수 탐색 수학 자체를 깨지는 못합니다.)* |

## `v1.5.2` `.jds` 표층 언어 완성 · 엄격한 의미 진단 및 `--vm-fast` 보호 리프 헬퍼 인라이닝

| 영역 | `v1.5.2` 개선 / 정직한 트레이드오프 |
|---|---|
| **`--vm-fast` 보호 리프 헬퍼 인라이닝 및 봉인 키 스케줄 캐시** | 작고 순수한 보호 헬퍼 함수를 암호화된 Poly-VM 바이트코드 내 보호 호출자로 자동 융합하고 `#0`번째 호출에서 함수별 아핀 키를 봉인 캐싱해, **함수를 제외하거나 보호 강도를 낮추지 않고도** 고정소수점 망델브로 집합 같은 헬퍼 집약 워크로드를 전체 `--fir --vm-fast` 상태에서 크게 가속합니다. *(정직한 트레이드오프: 상수는 `E(c)` 유지, 인라인 헬퍼도 암호화 Poly-VM 바이트코드 유지, 핸들러 포인터 마스킹·`memzero` 소거를 지키되 함수 실행 중 스택에 임시 사전 디코드 프레임이 존재합니다.)* |
| **`.jds` 표층 언어 완성 (`runtime/fir_surface_desugar.c`)** | 제로 오버헤드 SROA `struct`/`impl` 메서드(`self`, 필드 접근·수정, 후행 쉼표; `word u64`·`word u8`·네이티브·`--fir`·`--vm-fast`·Variant Forge 지원), `enum`(`S::B` & `S.B`) + `match`(표현식·문장, `_`, `|`, 후행 쉼표, 검사 대상 1회 평가), 스택 스칼라 확장 고정 배열(`N <= 64`, 경계 안전) + 내장 `bytes_new_u16`/`bytes_get_u16`/`bytes_set_u16`/`bytes_len_u16`(`--with-stdlib` 불필요), 진정한 단락 평가 `&&`/`||`, `assert(cond)`(실패 줄 `stderr` 출력 후 비정상 종료; 네이티브 & `--fir`), 타입 인식 `print(...)`, 부호 없는 랩어라운드 `word u64`/`word u8` 및 안전한 0 나눗셈(`7 / 0 == 0`). |
| **엄격한 의미 진단 (`check` + `build` + `run`)** | 정확한 `file:line:col` 구문 오류 위치(기존 범용 `1:1: surface normalization failed` 대체), 엄격한 호출 인자 개수 검사(`E3001`), C 코드젠 전 `check` 단계 렉시컬 스코프 미정의 변수 검사(`E3002`). |

## `v1.5.1` Poly-VM · 변형 성능 엔진 및 선택적 함수 가상화

| 영역 | `v1.5.1` 신규 기능 / 정직한 속도 vs. 보안 트레이드오프 |
|---|---|
| **경계 래핑 동형 핫 ALU (기본 ON) + `--wrap-every-op`** | Variant Forge의 4..8단계 `wrap_chain`을 바이트코드 상수·진입/반환 ABI·비교 피연산자·함수 간 경계에 유지하면서 핫 스택/로컬 ALU는 동형 아핀 `E(v) = A*v + B`(**`_st[]`/`_loc[]` 평문 제로**)로 처리해 약 2.5× 변형 루프 부하를 없앱니다. 모든 ALU 연산별 래핑을 원할 때 `--wrap-every-op`(옵트인 초강경 모드)를 전달하세요. |
| **임시 사전 디코드 직접 스레디드 VM (`--vm-fast` / `FIR_VM_FAST=1`)** | 루프·재귀 함수 바이트코드를 최상위 진입 시 한 번만 스택 로컬 테이블로 디코드하고 암호화된 `E(c)` 즉시값과 마스킹된 핸들러 디스패치로 실행한 뒤 호출 `#0` 시 `g_fir_ok_seal`에 결합된 원자적 봉인 캐시(`_fc.dt[]`)로 보관(Tier 2 PIC는 반환 시 소거)하며 `_fv_owh128`과 콜드 직접 시스템콜 `_fv_guard_*`를 유지합니다. *정직한 트레이드오프:* 상수는 암호화된 `E(c)`로 유지되고 핸들러 포인터도 마스킹 및 종료 소거되지만, 함수 실행 중에는 스택 위에 임시 사전 디코드 프레임이 존재합니다. |
| **산술 슈퍼-옵코드 융합 & 검증된 분기 없는 이항 고속 경로 (상시 ON)** | 무작위 ISA 안에서 `MUL_IMM`, `ADD_IMM_S`, `MOD_IMM`을 융합하고 검증된 분기 없는 고속 경로를 적용해 **보안 손실 제로**로 산술 루프 디스패치 횟수를 줄입니다. |
| **선택적 함수 가상화 (`--fir-only` & `--fir-exclude`)** | `--fir-only <fn1,fn2,...>` 및 `--fir-exclude <fn1,fn2,...>`로 핫 연산·렌더링 루프는 순수 네이티브 C 속도로 돌리면서 선택한 비밀·라이선스·안티치트 함수만 동일 바이너리 안에서 전체 Poly-VM + Variant Forge로 감싸며, **엄격한 오타 차단**(존재하지 않는 함수명 오류)과 **빈 보호 대상 방지**를 강제합니다. *정직한 트레이드오프:* 제외된 함수는 일반 네이티브 기계어로 컴파일되므로 민감한 로직은 반드시 보호 대상 목록 또는 Tier 3 `--fir-enclave`에 포함하세요. |

## `v1.5.0` Judecca Variant Forge (`.jvar` Mode A & Mode B)

| 영역 | `v1.5.0` 개선 / 신규 기능 |
|---|---|
| **비공개 청사진 (`.jvar`, 권한 `0600`)** | `judeccaFIR variant-init my_secret.jvar [--name ...] [--ext ...] [--dialect auto\|none] [--topology 0..3\|auto] [--hash 0..2\|auto] [--bc-framing 0..3\|auto] [--wrap-steps 4..8] [--mix-rounds 2..8]`로 셸 실행·C 코드 주입이 전혀 없는 선언형 청사진을 생성하며, 해당 `.jvar`에 대한 `B1 == B2` 고정점 재현성을 유지합니다. |
| **Mode A — 드롭인 `.jds` 보안 변형** | `selfc build-standalone ./my_compiler --variant my_secret.jvar`는 기존 `.jds`/`.jjs` 소스 호환성을 100% 유지하면서 **4종 VM 디스패치 토폴로지**(`T0` computed-goto, `T1` 난독화 아핀 switch 상태 머신, `T2` 2단계 분할 테이블 스레디드 디스패치, `T3` TOS 레지스터 캐시 하이브리드 VM — 모두 슈퍼-옵코드·VM 내부 인코딩 자기 재귀·콜드 `_fv_guard_*` 유지), **4..8단계 `wrap_chain`**(`rotl`, `rotr`, `add`, `xor`, `odd-mul`, `xorshift`, `bswap`, `half-feistel` + 자동 수학적 역변환), **3종 단방향 해시 패밀리 + 2..8회 커스텀 `mix_chain`**(`H0` 64라운드 Custom-IV SHA-256, `H1` 12라운드 Custom-IV BLAKE2s-256, `H2` 20라운드 Custom-IV ChaCha/ARX Davies-Meyer — 128비트 다이제스트, 표준 암호 상수 제로), **4종 바이트코드 프레이밍(`bc_framing` `0..3`)**, **커스텀 와이어·컨테이너 매직 + `hdr_perm` `0..5`**(변형 출력 바이너리 내 `Judecca`/`FIR` 문자열 `0`개)를 내장합니다. |
| **Mode B — 완전 파생 언어 / 방언 생성** | `spawn-variant --variant my_secret.jvar --name nova --ext .nv --dialect auto --out-dir ./nova-lang`으로 독립형 `B1 == B2` 셀프 호스팅 파생 컴파일러(`libc.so.6` 단일 의존성) + 분리된 `src/` 트리 + 스타터 예제(`hello.nv`) + 주석·문자열 인식 양방향 마이그레이터(`nova migrate app.jds -o app.nv [--reverse]`)를 생성하며, 렉서 단계 키워드 매핑(`strict_dialect = 1` 기본값, `--compat-jds` 선택 허용)으로 네이티브·Poly-VM·WASM·Tier 2 Tardos 스트리밍·Tier 3 엔클레이브·OpenGL/Vulkan·LSP·TUI·네이티브 스튜디오 GUI를 모두 유지합니다. |
| **정직한 보안 경계** | 오픈소스의 "무료 설계도" 약점을 없애 **클로즈드소스 블라인드 역공학 수준**으로 끌어올리지만, 공격자 CPU에서의 로컬 RAM 동적 분석과 8비트 초소형 도메인 전수 탐색은 여전히 물리적·암호학적 한계로 남습니다(Tier 2 Tardos 워터마킹 및 Tier 3 `--fir-enclave`로 대응). 자세한 내용은 **[Judecca Variant Forge](Variant-Forge-ko)**를 참고하세요. |

## `v1.4.16` 암호학적 단방향 상수 비교 (`_fv_owh128`) & 128비트 Tardos 공모 저항 워터마킹

| 영역 | `v1.4.16` 개선 / 강화 내역 |
|---|---|
| **진정한 단방향 128비트 Custom-IV SHA-256 상수 비교 (`_fv_owh128`)** | `v1.4.15`의 단계별 역산 가능 6라운드 전단사를 **64라운드 Davies-Meyer Custom-IV SHA-256 단방향 해시**로 교체했습니다(128비트 다이제스트, 사이트별 솔트, 마스킹 라운드 상수, `--forge-seed` 합성 커스텀 IV — 표준 SHA-256 시그니처 제로; 단조 컴파일러 `--version` 태그가 `synth=W4H128`로 갱신됨). 디컴파일된 C 코드에서도 고엔트로피 64비트 상수를 대수 계산이나 SMT 솔버로 역산할 수 없으며(`2^64` 전수 탐색 필요, 충돌 확률 `2^-128`), 루프·재귀 벤치마크에서 속도 저하는 **`0%`**입니다. *(정직한 한계: `u8 == 173` 같은 작은 8비트 입력은 정보 이론상 256개 값으로 전수 탐색 가능합니다.)* |
| **128비트 Tardos 공모 저항 핑거프린팅 (`FBN5` 네이티브 & `FWM5` 웹)** | 네이티브 `FBN5` 암호화 Poly-VM 바이트코드(구별 불가능한 이중 옵코드 변형 `ADD`/`ADD_B`, `XOR`/`XOR_B`, `SUB`/`SUB_B`)와 웹 `FWM5` WASM(128개 실시간 비밀-쌍 사이트)에 **128개 이진 Tardos 핑거프린트 사이트**를 내장합니다. 두 고객(Alice + Bob)이 공모해 사본을 비교하고 서로 다른 바이트를 모두 지우거나 뒤섞더라도 실행이 유지되는 한 약 64개의 동일 위치가 온전히 살아남습니다. |
| **정수 Z-점수 판별기 (`firl-trace-watermark`)** | 살아남은 Tardos 핑거프린트 위치를 집계해 단독 유출과 2인 공모 유출 모두 정수 Z-점수(`Z >= +3.80σ`, `libm` 미사용, 무고한 사용자 오탐 제로)로 특정합니다. |

## `v1.4.15` 절차적 컴파일러 합성 · 6라운드 비선형 전단사 상수 비교 및 슈퍼-옵코드 융합

| 영역 | `v1.4.15` 개선 / 강화 내역 |
|---|---|
| **절차적 파이프라인 합성 (`--forge-seed`)** | 고정 4종 `F0..F3` 분기를 대체해 **6종 전단사 프리미티브**(`rotl`, `xor`, `add`, 자기역원 `x^=(x>>S)`, `bswap64`, 정확한 역원이 있는 홀수 `mul`)로 구성한 **4단계 가역 스택 래퍼(`WRAP`/`UNWRAP`)**, **6라운드 비선형 전단사**, 그리고 **시드별로 달라지는 슈퍼-옵코드 마스크 및 피연산자 배치**를 컴파일 시점에 합성해 공개 소스 기반 고정 템플릿 스크립트를 무력화합니다. |
| **6라운드 비선형 전단사 상수 비교 (`FPVM_BIJ_EQ`/`NE`)** | 사이트별 솔트가 적용된 충돌 없는 64비트 전단사로 `x == CONST` / `x != CONST`를 `P_site(x) == P_site(CONST)`로 변환(공식 빌드와 단조 빌드, Tier 1과 Tier 2 PIC 모두 적용)해 `CONST`나 `E(CONST)`가 바이트코드나 CPU 레지스터에 전혀 나타나지 않도록 막습니다. |
| **슈퍼-옵코드 융합** | 64-슬롯 무작위 ISA(Tier 1 및 Tier 2 PIC 모두) 내부에서 핫 패턴(`loc = loc + 1`, `loc +/- CONST`, `if loc <= CONST`, `while loc_a < loc_b`)을 융합해 루프와 재귀의 VM 디스패치 오버헤드를 줄이면서 `--forge-seed`마다 피연산자 배치를 바꿉니다. |
| **정직한 보안 경계** | 공개 소스 기반 범용 도구와 선형·차분 상수 추적을 무력화해 단일 바이너리 역공학 난이도를 전담 SMT/심볼릭 분석 수준으로 끌어올리지만, 오프라인 바이너리는 충분한 시간과 연산 자원이 있으면 본질적으로 역공학 가능합니다 — 비밀 로직이 클라이언트 RAM에 절대 들어가면 안 될 때는 `--fir-enclave`를 사용하세요. |

## `v1.4.14` VM 내부 인코딩 자기 재귀

| 영역 | `v1.4.14` 개선 / 강화 내역 |
|---|---|
| **내부 동형 인코딩 호출 프레임 스택 (`_fr_pc`, `_fr_loc`, `_fr_lp`)** | 자기 재귀하는 Poly-VM v4 함수를 깊이 `64`까지 VM 내부에서 직접 실행해, 재귀 경계를 넘나드는 C-ABI 호출·재진입 오버헤드, 호출별 키 재구축, 그리고 인자·반환값의 평문 복호화를 제거했습니다(재귀 인자와 중간 반환값을 끝까지 동형 `E(v)` 형태로 유지). |
| **VM 내부 가드 샘플링 및 프레임 소거** | 내부 호출 `16,384`회마다 `_fv_guard_*`를 주기적으로 실행하고(탐지 시 `g_fir_ok_seal`과 활성 `_A`/`_B`를 모두 오염), 종료 시 내부 호출 프레임을 소거합니다. |
| **자연스러운 C 스택 폴백** | 재귀 깊이가 `>= 64`에 도달하면 함수 동작을 바꾸지 않고 일반 C 호출 스택으로 매끄럽게 폴백합니다. |

## `v1.4.13` 재귀 Poly-VM v4 성능 수정

| 영역 | `v1.4.13` 개선 / 수정 내역 |
|---|---|
| **아웃오브라인 콜드 가드 (`_fv_guard_*`)** | 함수별 직접 시스템콜 `TracerPid` 검사 및 `FNV-1a-64` 바이트코드 무결성 검증을 아웃오브라인 콜드 가드(`_fv_guard_*`)로 분리해 `#0`번째 호출에서 무조건 실행하고 이후 `4,096`회 호출마다 샘플링 검증합니다(탐지 시 `g_fir_ok_seal` 영구 오염). |
| **루프 인식 키스트림 평가 (`!has_loop`)** | 루프가 없는 직선·재귀 함수(`!has_loop`)는 호출마다 264 B `_kp` 재구축·소거 및 미사용 `_lrem` 스택 프레임 할당을 생략하고 즉석으로 복호화합니다. |
| **재귀 시스템콜 병목 해소** | `--fir --shield=max` 환경에서 `fib(34)`가 수 분 대신 밀리초 단위로 완료되며, 루프 처리량 저하 없이 `#0`번째 호출 + 주기적 안티디버그·무결성 보호를 온전히 유지합니다. |

## `v1.4.12` 사용자별 구조 고유 컴파일러 (`--forge-seed`)

| 영역 | `v1.4.12` 기능 / 강화 내역 |
|---|---|
| **공식 재현 빌드 & 시드별 고정점** | `--forge-seed` 없는 공식 릴리스 바이너리는 공개 SHA-256 검증을 위해 **100% 비트 동일(`B1 == B2`)** 상태를 유지합니다. `judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed <64-hex\|auto> [--key-out <path>]`로 비공개 컴파일러를 단조하면 컴파일 시점 구조 프로파일이 `my_judeccaFIR`에 직접 내장되며 **해당 시드에 대해서도 `B1 == B2` 고정점 재현성을 검증합니다**. |
| **VM 스택 인코딩 패밀리 (`F0`–`F3`)** | 단조 컴파일러에 **4종 전단사 VM 스택 인코딩 패밀리** 중 하나를 선택·내장합니다: `F0` 순수 아핀, `F1` 비트 회전 아핀, `F2` XOR 샌드위치 아핀, `F3` 바이트 스왑 XOR 아핀. |
| **바이트코드 스트림 복호화 (`F0`–`F3`)** | 컴파일러 고유 승수·회전을 적용한 **4종 바이트코드 스트림 복호화 수식**(`F0`–`F3`) 중 하나를 선택합니다. |
| **MBA 대수 항등식 (`F0`–`F3`)** | **4종 MBA 대수 항등식 패밀리**(`F0`–`F3`) 중 하나를 선택합니다. |
| **무결성 봉인 유도 & 안티디버그 순서 (`F0`–`F3`, `P0`–`P5`)** | **4종 `g_fir_ok_seal` 유도 수식**(`F0`–`F3`) + **6종 직접 시스템콜 안티디버그 검사 순열**(`P0`–`P5`)을 선택합니다. |
| **WASM 상수 분할 (`F0`–`F2`)** | **3종 WASM 상수 분할 패밀리** 중 하나를 선택합니다: `F0` XOR, `F1` ADD/SUB, `F2` 혼합 XOR+ADD. |
| **내장 컴파일러 도메인 바인딩 (`.j9` / `forge-bind`)** | `my_judeccaFIR`로 봉인한 `.j9`는 `my_judeccaFIR`에서만 해제됩니다. `.j9`와 `--seed`가 모두 유출돼도 공식 `judeccaFIR`나 다른 단조 컴파일러에서는 조용히 디코이를 실행합니다(`--standard-domain`으로 옵트아웃). |
| **Forge 지문 & 기본 안전 `--key-out`** | `--version`이 비비밀 공개 Forge 지문(`judeccaFIR 1.4.12 (forge=<8-hex>, enc=F<n>, ks=F<n>, mba=F<n>, guard=P<n>)`)을 출력합니다. `--forge-seed auto`는 기본으로 `--key-out <path>`(`0600`)가 필수입니다(`--print-key-unsafe` 옵트인). |
| **정직한 운영 및 보안 가이드** | 단조한 `my_judeccaFIR`에는 구조 단조 상수가 내장되므로 **비공개 빌드 도구**로 취급하고 외부에 배포하지 마세요. 구조 고유 컴파일러 단조는 공개 소스 기반 도구를 무력화하고 단일 바이너리 역공학 비용을 높이지만, 전담 블랙박스 동적 분석 앞에서 로컬 오프라인 바이너리를 수학적으로 해독 불가하게 만들지는 않습니다 — 위협 모델에 따라 **Tier 2 V5**(VM + 고객별 워터마크)와 **Tier 3**(`--fir-enclave`)를 함께 활용하세요. |

## `v1.4.11` 보안 강화 및 컴파일러 수정

| 영역 | `v1.4.11` 강화 / 수정 내역 |
|---|---|
| **Tier 1 Poly-VM v4** | 직접 인라인 x86-64 시스템콜(`syscall`/`getenv`/`prctl`/`setrlimit` 대상 `LD_PRELOAD` libc 후킹 무력화), 동형 아핀 스택 인코딩 `E(v) = (v * A + B) mod 2^64`(`PUSH_U64`/`EQ`/`ADD`/`SUB` 중 상수 평문 미노출), 고속 암호화 `.rodata` 스트림 복호화(`15×` → `~4–6×` 속도 복원)를 도입했습니다. |
| **Tier 2 네이티브 스트리밍 V5 (`FBN5` `.firbin`)** | 스트리밍 페이로드를 평문 x86-64에서 독립형 PIC **Poly-VM v4** 바이너리로 전환하고 러너가 직접 인라인 시스템콜(`mmap`/`mprotect`/`munmap` + 안티디버그)을 쓰며, `firl-serve`가 고객 스트림마다 **실시간 개별 워터마크**(`wm_bc_mask` 바이트코드 재마스킹 + 분할 상수 셰어)를 각인합니다. |
| **웹 WASM V5 (`FWM5` `.firwasm`)** | `loader.js` + `firl-web-serve`가 **임시 X25519 키 교환**을 적용해 HTTP `/lease` JSON 응답에 `session_key`를 절대 포함하지 않습니다(저장된 HAR/프록시 로그 오프라인 복호화 차단). WASM 상수를 분할·난독화하고 `firl-web-serve`가 서버 RAM에서 `.wasm`에 **사용자별 실시간 10바이트 SLEB128 분할 상수 워터마크**를 각인합니다. |
| **포렌식 유출 추적 (`firl-trace-watermark`)** | 유출된 네이티브 RAM 덤프나 `.wasm` 파일에서 내장 고객 워터마크를 추출해 유출 고객 토큰 또는 `user_id`를 정확히 특정해 즉시 철회할 수 있습니다. *정직한 한계:* 로컬 RAM 실행 코드는 맞춤형 커널/`ptrace`/브라우저 도구를 쓰는 인가된 사용자가 여전히 덤프할 수 있습니다(워터마크는 유출 귀속 추적을, Poly-VM v4는 덤프 후 역공학 비용 상승을 제공합니다. 비밀 로직이 클라이언트 RAM에 절대 들어가면 안 될 때는 `--fir-enclave`를 사용하세요). |
| **Tier 3 엔클레이브 계정별 속도 제한** | `firl-serve`와 `firl-web-serve`가 IP 제한에 더해 토큰/`user_id`별 RPC 속도 제한 및 고속 열거 이상 탐지 알림을 강제합니다. |
| **기본 안전 `--key-out <path>` (`0600`)** | `--external-key`와 자동 생성 `--fir-enclave` 키는 **기본으로 `--key-out <path>`가 필수**이며 `--print-key-unsafe` 미지정 시 비밀 키를 `stderr`에 출력하지 않습니다. |
| **2FA PIN v3** | 키릴/그리스 유사 문자 ASCII 정규화, 확장 달력 날짜(영문 월 이름·한글/CJK 날짜·2자리 연도·`2kYY`), 한글 두벌식 자모 키보드 워크, 역순+리트스피크 탐지를 추가하고 무작위 강력 8자 PIN 오탐 `0 / 10,000`(정상 한국어 패스프레이즈 `0 / 30`)을 달성했습니다. |

## `v1.4.10` 보안 강화 및 컴파일러 수정

| 영역 | `v1.4.10` 강화 / 수정 내역 |
|---|---|
| **Poly-VM v3 (K1 오프라인 강화)** | 온더플라이 `.rodata` 바이트 복호화로 쓰기 가능한 평문 `_db` 스택 버퍼를 제거하고, 오프셋 결합 비선형 즉시값 + `_ret_ok` 센티넬 가드(자동 트레이스/오라클 탐색·선형 차분 유출 차단)와 비영 무결성 봉인 `g_fir_ok_seal` + 함수별 인라인 `TracerPid` 검사(1회 쓰기 플래그 0화 차단)를 도입했습니다. *정직한 한계:* 외부 비밀 없이 로컬 실행되는 오프라인 바이너리는 맞춤형 동적·심볼릭 도구를 쓰는 숙련 분석가라면 결국 역공학할 수 있습니다. |
| **임시 서버 스트리밍 V4 (K2 & K4 — `K_bin` 서버 외부 미전송)** | 네이티브 `--fir-lease`는 서버 호스팅 서명 `.firbin` 번들(`FBN4`)을 생성해 실행마다 X25519 재암호화 페이로드를 스트리밍합니다(`op=0x03`, `F4` 프레이밍; 정적 `op=0x01`은 `--allow-static-key-lease` 미지정 시 비활성화). WASM `--target wasm32 --fir-shield`는 서버 호스팅 서명 `.firwasm` 번들(`FWM4`, 공개 웹루트에 정적 `payload.enc` 없음)을 생성하고 `firl-web-serve` `POST /lease`가 요청마다 새 일회용 `session_key` + 재암호화 페이로드를 반환합니다(`Cache-Control: no-store`, 정적 `K_bin` 미전송). *정직한 한계:* 임시 스트리밍되더라도 사용자/브라우저 RAM에서 로컬 실행되는 코드는 인가된 사용자가 `mmap`/`WebAssembly.instantiate`를 후킹해 캡처할 수 있으므로 클라이언트 RAM에 절대 들어가면 안 되는 로직은 `--fir-enclave`를 사용하세요. |
| **WASM Tier 3 엔클레이브 (`--target wasm32 --fir-enclave`)** | 디코이 `app.wasm` + RPC `loader.js`를 생성해 순수 비밀 함수를 `firl-web-serve` `POST /rpc`에서 실행합니다(**브라우저 내 비밀 로직 0바이트**). |
| **`--key-out <path>` (`0600`)** | `FIR_EXEC_KEY` / `FIRL_ENCLAVE_KEY_HEX`를 `stderr`/CI 로그 대신 `0600` 파일로 직접 기록합니다. |
| **`lease_proxy_example.py` 데드라인 & 스코프 분리** | 엄격한 `3.0 s` 전체 요청 wall-clock 데드라인(분산 slow-drip 고갈 방어), `MAX_PER_IP = 4`, 토큰별 `:lease` / `:rpc` 스코프 분리를 적용했습니다. |
| **2FA PIN 강화 및 해제 시 전체 정책 적용** | 비가시 Unicode `Cf` 차단, 내부 공백/이모지/구분자 제거 재검사, 달력 날짜·Dvorak/교차 행 패턴·브랜드 단어·연속 한글 탐지(정상 한국어 패스프레이즈 통과)를 추가하고 OTP 키 파일 해제 시에도 전체 강도 정책을 강제합니다(`JUDECCA_2FA_ALLOW_LEGACY_PIN=1`로만 우회). |

## `v1.4.9` 보안 강화 및 컴파일러 수정

| 영역 | `v1.4.9` 강화 / 수정 내역 |
|---|---|
| **바이너리별 유도 `FIR_EXEC_KEY`** | `--fir --external-key`가 마스터 키 자체가 아니라 바이너리별 유도 키 `K_ext = HMAC-SHA256(key, "JUDECCA-EXT-KEY-V3\0" || bin_id)`를 출력·요구하므로, 운영자가 마스터 키를 재사용하더라도 모드 간 키 유도를 차단합니다. |
| **서명된 `.firsrv` v3 및 구형 v1 제거** | 레거시 `.firsrv` v1 번들은 무조건 거부되며, `.firsrv` v3 번들은 `HMAC-SHA256`으로 인증됩니다(`--enclave-sign-key-hex` / `FIRL_ENCLAVE_KEY_HEX`, 자동 생성 또는 `--fir-key-hex`에서 유도). 미서명 v2는 `--allow-unsigned-enclave`를 전달하지 않으면 기본 거부됩니다. |
| **`--allow-fn` 동작 설명 정확화** | `--allow-fn <id>`는 서버 측에서 `FIR_ENCLAVE_FLAG_PUBLIC` 공개 내보내기와의 교집합으로만 좁히는 허용 목록이며 비공개 함수를 확장하지 않음을 정확히 반영했습니다. |
| **`word u8` `while` 255회 상한 수정** | `max <N>`이 없는 모든 `.jds` `while` 반복문(`word u8`과 `word u64` 모두)이 이제 `1,000,000,000` 상한 + 조기 `:break;`로 내려갑니다. |
| **`/lease` vs `/rpc` 도메인 분리 및 멀티스레드 프록시** | `firl-web-serve` `POST /rpc`는 `/lease`의 `"JUDECCA-WEB-LEASE-V3\0"`과 분리된 `"JUDECCA-WEB-RPC-V3\0"`을 사용하며, `lease_proxy_example.py`는 IP별 동시 연결 상한을 갖춘 `ThreadingHTTPServer`를 사용합니다. |
| **강도 기반 2FA PIN 검사 및 기본 엄격 해제** | `forge-2fa-init`가 앞뒤 공백 패딩(` `, `\t`, `\r`, `\n`, `\v`, `\f`, `U+00A0`, `U+3000`)과 제어 문자를 거부하고, 전각 ASCII · Latin-1 악센트 · 결합 기호(`U+0300..U+036F`)를 정규화하며, 키보드 패턴 및 `Word+Year`/`Word+digits`를 탐지해 유효 엔트로피(`≥ 40`비트)를 검증합니다. 기존 8자 미만 OTP 키 파일 해제는 **기본 거부**되며 `JUDECCA_2FA_ALLOW_LEGACY_PIN=1` 설정 시에만 마이그레이션을 허용합니다. |

## `v1.4.8` 보안 강화 및 컴파일러 수정

| 영역 | `v1.4.8` 강화 / 수정 내역 |
|---|---|
| **`bin_id`별 토큰 ACL 바인딩** | `firl-serve`는 특정 `bin_id`에 바인딩된 토큰(`<user>:<token>@<bin_id>`, 명시적 와일드카드 `@*`, 또는 `--allow-unbound-tokens`)을 요구해 앱 A용 토큰이 앱 B를 리스하거나 호출하지 못하게 차단합니다. |
| **외부 키 도메인 분리** | `--fir --external-key`는 `K_bin` 유도에 `"JUDECCA-EXT-KEY-V3\0"`을 사용해 `--fir-lease`의 `"JUDECCA-BIN-KEY-V3\0"`과 암호학적으로 분리했습니다. |
| **엔클레이브 함수 공개 허용 목록** | `.firsrv` v2가 `FIR_ENCLAVE_FLAG_PUBLIC`을 기록하며, 기본으로는 최상위 진입점(`main` 또는 클라이언트가 호출하는 경계 함수)만 외부 호출을 허용합니다(`--enclave-export <fn1,fn2>`, 서버 측 `--allow-fn <id>`로 공개 내보내기와의 교집합으로 추가 축소 가능). 단, 단일 `u8` 인자처럼 입력 도메인이 매우 좁은 함수는 인가된 호출자가 블랙박스 질의로 전수 열거할 수 있으므로 넓은 입력·컨텍스트와 속도 제한을 전제로 설계하세요. |
| **`.jds` `while` 반복문 255회 상한 수정** | `max <N>`이 없는 `word u64` `.jds` `while` 반복문이 `1,000,000,000` 상한 + 조기 `:break;`로 내려가므로 엔클레이브·VM·네이티브 모두 255회를 넘어 정확히 동작하며, 폭주 루프도 255회째에 조용히 반환하지 않고 100만 명령 연료 한도에 깔끔히 도달합니다. |
| **`lease_proxy_example.py` 강화** | `Origin` 헤더를 필수화(누락 또는 불일치 시 `403`)하고, 세션마다 명시적인 사용자별 `bin_id` 바인딩(`SESSION_TOKENS` 또는 `SESSION_TOKEN` + `ALLOWED_BIN_IDS`)을 요구합니다. |
| **2FA PIN 리트스피크 차단 목록 & 엄격 해제** | `forge-2fa-init`가 리트스피크(`@`/`4`→`a`, `3`→`e`, `1`/`!`→`i`/`l`, `0`→`o`, `$`/`5`→`s`, `7`→`t`)를 정규화해 확장 키보드·흔한 비밀번호를 차단합니다. `JUDECCA_2FA_STRICT_PIN=1` 설정 시 기존 8자 미만 OTP 키 파일 해제를 페일 클로즈로 거부합니다(미설정 시 하위 호환을 위해 `stderr` 경고 유지). |

## `v1.4.7` 보안 아키텍처 재설계 (K1, K2, K4)

| 티어 / 영역 | `v1.4.7` 개선 내용 |
|---|---|
| **Tier 1 — 강화 Poly-VM + MBA v2** | 오프라인 Linux `--fir` / `--shield=max` / `--with-stdlib --fir` 빌드에서 기존 자체 키 `FIR2` 평문 x86 래퍼를 교체: 함수별 독립 키 `HMAC-SHA256(seed, src_hash || fn_id)`(전역 `_fv_m`/`vm_seed` 제거), 64-슬롯 computed-goto 러너(`v1.4.3` 대비 약 4.2× 빠름, `20M` mod-LCG `24×`→`5.7×`), 이중 MBA 별칭, 아핀 스택 인코딩, `FPVM_STR` & `FPVM_HOSTCALL`(`galaga.jds` 7/7 함수), 무음 안티디버그 오염. |
| **Tier 2 — 네이티브 `--external-key` (`FIR3` AEAD)** | 바이너리 내 복호화 키 0바이트; SHA-256 CTR + Encrypt-then-MAC `HMAC-SHA256`(`FIR3`)으로 암호화하고 실행 시 `FIR_EXEC_KEY` 요구. |
| **Tier 2 — 네이티브 리스 V3 (`firl-serve` + `firl-keygen`)** | 순수 C11 임시 **X25519(RFC 7748) + HKDF-SHA256(RFC 5869) + AEAD** over TCP(정적 `AK`/`MK` 없음, 평문 `CHALLENGE`/`LEASE` 없음, `FIR_LEASE` 재전송 차단), 즉시 철회 가능한 `FIR_USER_TOKEN`(`--user-tokens-file`), 바이너리별 고유 키 `K_bin = HMAC-SHA256(master_key, "JUDECCA-BIN-KEY-V3\0" || bin_id)`, X25519 서버 키쌍 생성용 `firl-keygen` 서브커맨드 추가. |
| **Tier 2 — WASM `--fir-shield` V3 (`JWE3` AEAD)** | **233 B 디코이 전용 `app.wasm`**(사용자 함수·코드 0 B — `main` 재익스포트·`global 0` 패치 불가)을 배포하고 실제 WASM을 `payload.enc`(`JWE3` AEAD)로 암호화해 `/api/lease-proof` 뒤의 `firl-web-serve` V3에서 `bin_id` 키로 제공(`--seed` 생략 시 `/dev/urandom` 난수 `forge_id`). |
| **Tier 3 — 원격 엔클레이브 (`--fir-enclave` & `POST /rpc`)** | 순수 비밀 함수를 `0600` `.firsrv` 번들로 컴파일해 `firl-serve` / `firl-web-serve`의 제로 시스템콜·100만 명령 연료 제한 샌드박스에서 실행. 클라이언트 내 비밀 코드 **0바이트**(X25519 또는 세션 HMAC RPC 스텁만 포함), `FIR_USER_TOKEN` 철회 시 즉시 중단. |

## `v1.4.6` 보안 강화 내역

| 영역 | 강화 조치 |
|---|---|
| **`styx` `.versions` 스트리밍** | `pkg_versions_contains`가 4 MiB 상한 없이 `.versions`를 한 줄씩 스트리밍하고 읽기 오류 시 페일 클로즈(`HTTP 500`)로 동작해 대용량 이력 덮어쓰기 우회를 차단합니다. |
| **`lease_proxy_example.py` 인증 및 배치** | `--fir-lease`가 설정될 때(`--fir-shield` 빌드 포함) 생성되며 기본 `127.0.0.1:19460`에서 동작합니다. `FIRL_PROOF_SECRET`과 `SESSION_TOKEN`이 모두 없으면 시작을 거부하고 Bearer/쿠키 인증을 상수 시간으로 검증합니다(불일치 시 `401`). 공개 웹루트에서 제공하지 마세요. |
| **2FA PIN 차단 목록** | `forge-2fa-init`는 `password*`, `qwerty*`, `abcd1234`, `123456*` 등 흔히 예측 가능한 패턴을 추가로 거부합니다. |

## `v1.4.5` 보안 강화 내역

| 영역 | 강화 조치 |
|---|---|
| **`--web-out` `loader.js` & HMAC-SHA256** | 구형 `proofMix`를 제거하고, `loader.js`가 `/api/lease-proof`(`window.__JUDECCA_LEASE_PROOF_URL__`로 재정의 가능, `credentials: 'include'`)에서 서명된 증명(또는 프록시 리스)을 받아오도록 수정했습니다. `FIRL_PROOF_SECRET`은 반드시 인증된 백엔드에만 보관하고 브라우저 JS에 포함하지 마세요. |
| **`firl-serve` 레거시 리스 제거** | `--allow-legacy-lease`를 제거했습니다. 미인증 레거시 리스는 허용하지 않으며, 해당 플래그를 전달하면 종료 코드 `2`를 반환합니다. |
| **`styx` 레지스트리 강화** | 추가 전용 `<name>.versions` 추적을 도입해 버전 핑퐁 덮어쓰기(`0.1.0 → 0.1.1 → 0.1.0` 시 `HTTP 409 Conflict`)를 막고, 최대 동시 워커를 64개(IP당 상한 4개, 초과 시 `HTTP 429`)로 높였습니다. |
| **2FA PIN 복잡도** | `forge-2fa-init`는 반복·연속 PIN을 거부하고 12자 이상 또는 2종 이상 문자 조합(최소 8자)을 요구합니다. 기존 8자 미만 OTP 키 파일을 열 때는 경고를 기록합니다. |
| **2FA 승인 브리지 기본 닫힘** | 네이티브 `judeccaFIR gui`와 `fir_gui_server` 모두 기본으로 `POST /request`에 `X-Request-Token`(`JUDECCA_2FA_REQ_TOKEN` 또는 시작 시 생성되는 32자리 16진수 난수 토큰), `GET /poll`에 요청별 128비트 `poll_secret`을 요구합니다(`--allow-open-requests`로 해제 가능). |

## `v1.4.4` 보안 강화 내역

| 영역 | 강화 조치 |
|---|---|
| **`firl-web-serve` `/lease` 증명** | 서버 비밀 기반 키드 **HMAC-SHA256**(`FIRL_PROOF_SECRET` / `--proof-secret` / 임시 CSPRNG)을 필수화하여 미인증 증명을 거부합니다. |
| **`firl-serve` 동시성** | 유휴 타임아웃이 있는 논블로킹 동시 `poll()` 루프를 적용해 유휴 연결 DoS를 완화합니다. |
| **실험적 크로스 타깃** | 비-Linux 네이티브 `--fir` 크로스 타깃(`windows-x86_64`, `aarch64-linux`, `aarch64-macos`)은 `--allow-experimental-stub`을 명시하지 않으면 기본 거부됩니다. |
| **2FA PIN 길이** | 2FA OTP 키 파일 초기화(`forge-2fa-init`)에서 최소 **8자** PIN 길이를 강제합니다. |
| **`styx` 레지스트리 강화** | 동일 버전 패키지 덮어쓰기를 차단(`HTTP 409 Conflict`)하고 slowloris 유휴 지연 공격을 방어합니다. |
| **속도 제한 헤더 신뢰** | 루프백에서 프록시 신뢰를 명시적으로 활성화하지 않는 한 위조된 `X-Forwarded-For` / `CF-Connecting-IP` 헤더를 무시합니다. |

## `v1.4.3` 보안 강화 내역

| 영역 | 강화 조치 |
|---|---|
| **`forge-seal` 논스** | `.j9` 봉인 시 논스 생성을 FNV-1a에서 키 기반 **HMAC-SHA256**으로 교체했습니다. |
| **`.j9` 자동 해제** | `build`와 `run`이 `.j9` 입력을 자동으로 해제하며, 시드가 없거나 틀리면 조용히 디코이를 컴파일합니다. |
| **`--fir` 메타데이터 위생** | 네이티브 `--fir`의 `cc` 호출에 `-fno-ident -Wl,--build-id=none`을 적용하고 임시 C 파일은 `0600`으로 생성합니다. |
| **릴리스 체크섬** | `SHA256SUMS.txt`에 상대 파일명을 사용해 `sha256sum -c`가 바로 동작하도록 개선했습니다. |

## `v1.4.0` 보안 강화 내역

| 영역 | 강화 조치 |
|---|---|
| **로컬 GUI 전용 2FA 승인** | 네이티브 스튜디오(`judeccaFIR gui`) 2FA 승인은 로컬 GUI 버튼 클릭으로만 허용하며, HTTP `/approve` 및 `/deny` 엔드포인트는 비활성화되어 **`403`**을 반환합니다. |
| **스튜디오 HTTP 요청 검증** | `Host` 허용 목록을 강제하고, 크로스 오리진 `Origin` / `Sec-Fetch-Site` 헤더를 차단(**`403`**)하며, `Content-Type: application/json`을 요구(**`415`**)합니다. |
| **PIN 마스킹 & 환경 변수 전용 비밀 전달** | UI에서 PIN 입력을 마스킹하고 `JUDECCA_2FA_PIN`과 `JUDECCA_FORGE_SEED`를 자식 프로세스의 `argv`가 아닌 환경 변수로만 전달합니다. |
| **`O_NOFOLLOW` + 비공개 `0700` `mkdtemp`** | 비공개 `0700` `mkdtemp` 디렉터리 내부에서 `O_NOFOLLOW`로 임시·민감 파일을 열어 심볼릭 링크 공격을 차단합니다. |
| **`SOCK_CLOEXEC` / `FD_CLOEXEC` & 프로세스 그룹 타임아웃** | 자식 빌드로의 소켓·FD 상속을 차단하고, 프로세스 그룹 타임아웃으로 응답 없는 자식 프로세스를 깔끔하게 종료합니다. |

## `v1.3.1` 보안 강화 내역

| 영역 | 강화 조치 |
|---|---|
| **로컬 2FA PIN (`JUDECCA_2FA_PIN`)** | 로컬 2FA PIN을 CLI 인자 대신 `JUDECCA_2FA_PIN` 환경 변수에서 읽도록 하여 프로세스 목록(`ps`) 및 셸 히스토리 노출을 방지합니다. |
| **원자적 `--enc-strings`** | `--enc-strings` 런타임 문자열 복호화에 스레드 안전한 원자적(atomic) 동기화를 적용하여 멀티스레드 바이너리의 데이터 경합을 제거합니다. |
| **진입점 `0xCC` 검사** | `--shield=max` / `--shield=stealth`의 소프트웨어 브레이크포인트(`0xCC` / INT3) 검사를 프로그램 진입점까지 확장합니다. |
| **`O_NOFOLLOW` 및 `/tmp` 정리** | 임시 및 민감 경로를 `O_NOFOLLOW`로 열어 심볼릭 링크 공격을 차단하고 `/tmp` 아티팩트의 확실한 정리를 보장합니다. |

## `v1.2.7–v1.2.8` 보안 강화 내역

| 영역 | 강화 조치 |
|---|---|
| **HTTPS / TLS 클라이언트** | `libssl` 동적 로드 시 `SSL_VERIFY_PEER` 및 `SSL_set1_host`를 통한 엄격한 인증서·호스트명 검증을 강제합니다. |
| **`styx` 패키지 매니저** | Zip Slip 방지(압축 해제 전 `tar -tvzf` 사전 검증을 통한 `E5001`), 락파일 다이제스트 검증(`E5002`), 옵션 인젝션을 막는 안전한 `git clone --`을 적용합니다. |
| **WASM `--fir-shield` & `--web-out`** | 비공개(비-익스포트) Private Global 0, `main` / `fir_entry` 익스포트 생략, `--web-out --fir-shield`에서의 브랜드 중립 `<title>Service</title>` 및 무음 fail-closed `loader.js`, 반응형 캔버스 기본값, 그리고 암호화된 `ui.enc` (AES-256-GCM) + 사용자 설정 가능 클립보드 권한 패턴을 지원합니다. |
| **동적 FFI (`ffi_*`)** | 동적 로드 라이브러리에 불투명 1-기반 핸들 테이블을 사용하여 UAF, 이중 `dlclose`, 의도치 않은 `RTLD_DEFAULT` 조회를 방지합니다. |
| **내장 LSP 3.17 (`judeccaFIR lsp`)** | 수신 JSON-RPC 프레임에 JSON 재귀 깊이 상한(`64`)과 최대 메시지 크기 제한(`32 MiB`)을 강제합니다. |
| **HTTP / `FIRL:` 리스 서버** | 요청 스머글링(`Transfer-Encoding` 및 중복 `Content-Length`)을 거부하고, 5초 Slowloris 데드라인, OS CSPRNG 기반 IP 바인딩 난스, 상수 시간 비교 `fir_ct_eq`, IP별 속도 제한(HTTP `429`)을 적용합니다. |
| **네이티브 런타임 및 임시 파일 보안** | `--fir-on-the-fly` 버퍼의 휘발성 제로 와이프(`fir_secure_zero`), `pthread` 공유 상태의 C11 `_Atomic` 동기화, `mkdtemp` (`0700`) 기반 비공개 `/tmp` 디렉터리 생성을 적용합니다. |
