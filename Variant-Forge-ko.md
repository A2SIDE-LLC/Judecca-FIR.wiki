[日本語](Variant-Forge-ja) · [English](Variant-Forge) · **한국어**

# Judecca Variant Forge (`v1.6.0` — `.jvar` Mode A & Mode B)

**Judecca Variant Forge**는 오픈소스 컴파일러·보호 도구의 고질적인 **"무료 설계도"** 약점을 정면으로 해결합니다. 공개 문서에 고정된 단일 VM 루프, 해시 함수, 컨테이너 매직, 문법으로만 바이너리를 찍어내는 대신, Judecca FIR(`v1.5.0`+, `v1.5.1`–`v1.6.0`에서 고속화 및 경계 강화)에서는 사용자 각자가 비공개 선언형 **`.jvar` 청사진**(`0600`)을 만들고 두 가지 모드 중 하나를 선택해 고유한 툴체인을 생성합니다.

- **Mode A — 드롭인 `.jds` 보안 변형 (`selfc build-standalone ... --variant`)**: 기존 `.jds`/`.jjs` 소스와 100% 호환되면서 컴파일러, VM 디스패치 토폴로지, 인코딩 대수, 단방향 해시 패밀리, 바이트코드 프레이밍, 와이어·컨테이너 매직을 구조적으로 재구성합니다(변형 출력 바이너리 내 `Judecca`/`FIR` 문자열 `0`개).
- **Mode B — 완전 파생 언어 / 방언 생성 (`spawn-variant`)**: 고유한 언어 이름, 확장자, 렉서 단계 방언 키워드, 독립 자가 재빌드 소스 트리, 스타터 예제, 주석·문자열 인식 마이그레이터를 갖춘 독립형 `B1 == B2` 셀프 호스팅 파생 컴파일러(`libc.so.6` 단일 의존성)를 생성합니다.

> [!IMPORTANT]
> **정직한 보안 포지셔닝:** Variant Forge는 공격자가 공개 소스에서 얻는 설계도 이점을 없애 오픈소스 빌드를 **클로즈드소스 블라인드 역공학 수준**까지 끌어올립니다. 다만 **공격자 CPU 위에서의 로컬 RAM 동적 분석**과 **초소형 도메인(8비트, 예: `u8 == 173`) 전수 탐색**은 여전히 물리적·암호학적 한계로 남습니다. 유출 귀속 추적이 필요하면 **Tier 2 128비트 Tardos 공모 저항 워터마킹**(`firl-trace-watermark`)을, 비밀 로직이 클라이언트 RAM에 절대 들어가면 안 될 때는 **Tier 3 `--fir-enclave`**를 함께 사용하세요.

---

## 1. 비공개 청사진 (`.jvar`, 권한 `0600`)

`.jvar` 파일은 `0600` 권한으로 생성되는 **선언형·제로 셸·제로 C-인젝션 DSL**입니다. 컴파일러는 셸을 호출하거나 신뢰할 수 없는 C 코드를 삽입하지 않고 `.jvar` 매개변수만 안전하게 파싱해 컴파일 시점 구조 선택자와 상수로 반영합니다.

```bash
./judeccaFIR variant-init my_secret.jvar \
  [--name <언어명>] \
  [--ext <.확장자>] \
  [--dialect auto|none] \
  [--topology 0..3|auto] \
  [--hash 0..2|auto] \
  [--bc-framing 0..3|auto] \
  [--wrap-steps 4..8] \
  [--mix-rounds 2..8]
```

### `variant-init` 매개변수

| 옵션 | 허용 값 | 설명 |
|---|---|---|
| `--name` | 예: `nova` | 파생 컴파일러 및 언어 이름 (Mode B) |
| `--ext` | 예: `.nv` | 파생 언어 소스 파일 확장자 (Mode B) |
| `--dialect` | `auto` \| `none` | 비공개 렉서 단계 키워드 매핑 생성(`auto`) 또는 순정 `.jds` 키워드 유지(`none`) |
| `--topology` | `0..3` \| `auto` | **4종 VM 디스패치 토폴로지**(`T0`–`T3`) 중 선택 |
| `--hash` | `0..2` \| `auto` | **3종 암호학적 단방향 해시 패밀리**(`H0`–`H2`) 중 선택 |
| `--bc-framing` | `0..3` \| `auto` | **4종 바이트코드 프레이밍 모드**(`0..3`) 중 선택 |
| `--wrap-steps` | `4..8` | 합성 가역 인코딩 체인(`wrap_chain`) 단계 수 |
| `--mix-rounds` | `2..8` | 단방향 해시에 겹치는 커스텀 `.jvar` 믹스 라운드(`mix_chain`) 횟수 |

> [!CAUTION]
> **운영 수칙:** `my_secret.jvar`(`0600`)는 오프라인 또는 접근 통제된 CI 시크릿에 보관하고, 공개 저장소에 커밋하거나 생성한 변형 컴파일러 바이너리를 외부에 배포하지 마세요. 공식 `v1.6.0` 릴리스 바이너리(`B1 == B2` SHA-256 `308d6a18b7670c611a2732c0656a053ea65937593064537902556356441874a7`, Ed25519 `.sig` 검증 가능)와 마찬가지로, 모든 변형 컴파일러도 해당 `.jvar` 기준으로 **`B1 == B2` 고정점 재현성**을 결정론적으로 검증합니다.

---

## 2. Mode A — 드롭인 `.jds` 보안 변형

기존 `.jds`와 `.jjs` 소스 파일을 단 한 줄도 바꾸지 않고 `.jvar` 청사진에서 바로 비공개 변형 컴파일러를 빌드합니다.

```bash
# 1) 비공개 0600 청사진 생성
./judeccaFIR variant-init my_secret.jvar \
  --topology auto --hash auto --bc-framing auto \
  --wrap-steps 6 --mix-rounds 4

# 2) 드롭인 보안 변형 컴파일러 빌드 (해당 .jvar에 대해 B1 == B2 검증)
./judeccaFIR selfc build-standalone ./my_compiler --variant my_secret.jvar

# 3) 기존 .jds / .jjs 프로젝트 그대로 컴파일 — 출력 바이너리 내 Judecca/FIR 문자열 0개
./my_compiler build app.jds --fir -o app_protected
./my_compiler build examples/web_demo.jjs --target wasm32 --fir-shield --web-out dist_web
```

### Mode A & Mode B 컴파일러에 내장되는 구조 변환

| 하위 계층 | Variant Forge 합성 내용 (`v1.6.0`) |
|---|---|
| **4종 VM 디스패치 토폴로지 (`--topology 0..3`)** | - **`T0`**: Computed-goto 스레디드 디스패치<br>- **`T1`**: 난독화 아핀 `switch` 상태 머신<br>- **`T2`**: 2단계 분할 테이블 스레디드 디스패치<br>- **`T3`**: TOS 레지스터 캐시 하이브리드 VM<br>*4종 토폴로지 모두 슈퍼-옵코드(`v1.5.1` `MUL_IMM`·`ADD_IMM_S`·`MOD_IMM` 및 검증된 분기 없는 이항 고속 경로 포함), VM 내부 인코딩 자기 재귀, 아웃오브라인 콜드 `_fv_guard_*`를 그대로 유지합니다.* |
| **4..8단계 합성 인코딩 대수 (`wrap_chain`) + `v1.5.1` 경계 래핑 핫 ALU** | **`rotl`**, **`rotr`**, **`add`**, **`xor`**, **`odd-mul`**, **`xorshift`**, **`bswap`**, **`half-feistel`**에서 4~8단계 전단사를 합성하고 **자동 수학적 역변환**(`WRAP`/`UNWRAP`)을 생성합니다. **`v1.5.1`**(기본 ON)에서는 `wrap_chain`을 **바이트코드 상수 · 진입/반환 ABI · 비교 피연산자 · 함수 간 경계**에 유지하면서 핫 스택/로컬 ALU는 동형 아핀 `E(v) = A*v + B`(**`_st[]`/`_loc[]` 평문 제로**) 상태로 처리해 약 2.5× 변형 루프 부하를 없앱니다. 원할 때 **`--wrap-every-op`**를 지정하면 모든 ALU 연산별 래핑으로 되돌릴 수 있습니다. |
| **3종 단방향 해시 패밀리 + 2..8회 커스텀 믹스 라운드 (`mix_chain`)** | - **`H0`**: 64라운드 Custom-IV SHA-256 (128비트 다이제스트)<br>- **`H1`**: 12라운드 Custom-IV BLAKE2s-256 (128비트 다이제스트)<br>- **`H2`**: 20라운드 Custom-IV ChaCha/ARX Davies-Meyer (128비트 다이제스트)<br>**2..8회 커스텀 `.jvar` 믹스 라운드(`mix_chain`)**와 결합하며 **표준 암호 상수가 전혀 남지 않습니다**(표준 SHA-256, BLAKE2s, ChaCha IV·매직 문자열 제로). |
| **4종 바이트코드 프레이밍 모드 (`bc_framing` `0..3`)** | 암호화된 바이트코드 프레이밍 구조를 변형해 순정 Judecca 기준으로 작성한 파서가 즉시 실패하도록 만듭니다. |
| **커스텀 와이어·컨테이너 매직 & 헤더 순열 (`hdr_perm` `0..5`)** | 공개 `FBN5` / `FWM5` / `FIR3` / `.j9` 도메인 식별자를 `.jvar`에서 유도한 비공개 와이어·컨테이너 매직과 순열화된 헤더 필드 배치(`hdr_perm` `0..5`)로 교체하며, 변형 출력 바이너리에 **`Judecca`/`FIR` 문자열을 `0`개**만 남깁니다. |

---

## 3. Mode B — 완전 파생 언어 / 방언 생성

동일한 `.jvar` 청사진에서 완전히 독립된 셀프 호스팅 파생 언어와 컴파일러를 생성합니다.

```bash
# 독립형 B1 == B2 파생 언어 생성 (예: 이름 "nova", 확장자 ".nv")
./judeccaFIR spawn-variant \
  --variant my_secret.jvar \
  --name nova \
  --ext .nv \
  --dialect auto \
  --out-dir ./nova-lang
```

### 생성되는 디렉터리 구조 (`./nova-lang/`)

| 출력 경로 | 포함 내용 |
|---|---|
| `./nova-lang/nova` | 독립형 **`B1 == B2` 셀프 호스팅 파생 컴파일러** (`libc.so.6` 단일 의존성, Rust 0%, 코어 LLVM 미사용) |
| `./nova-lang/src/` | 파생 툴체인을 독립적으로 발전시키고 자가 재빌드할 수 있는 **분리된 소스 트리** |
| `./nova-lang/hello.nv` | 생성한 방언으로 바로 실행해 볼 수 있는 스타터 예제 |
| `./nova-lang/nova migrate` | 내장 **주석·문자열 인식 양방향 마이그레이터** |

### 기존 코드 변환 및 방언 엄격 모드

```bash
# 기존 .jds 소스를 파생 방언으로 변환 (주석과 문자열 리터럴은 온전히 보존)
./nova-lang/nova migrate app.jds -o app.nv

# 필요하면 언제든 순정 .jds로 역변환 가능
./nova-lang/nova migrate app.nv -o app_roundtrip.jds --reverse

# 파생 언어로 실행 및 보안 빌드
./nova-lang/nova run ./nova-lang/hello.nv --function main --print-result
./nova-lang/nova build app.nv --fir -o app_nova_protected

# 선택: 파생 방언과 함께 순정 .jds 문법도 허용
./nova-lang/nova build legacy.jds --compat-jds --fir -o legacy_protected
```

- **렉서 단계 키워드 매핑 (`strict_dialect = 1` 기본값)**: 기본 설정에서는 순정 `.jds` 키워드를 거부해 의도치 않은 혼용을 즉시 잡아냅니다. 순정 `.jds` 파일을 함께 컴파일해야 할 때는 `--compat-jds`를 전달하세요.
- **전체 툴체인 및 `.jds` 표층 문법 동등성 (`v1.6.0`)**: 방언 매핑이 정규 IR로 내려가기 전 렉서 단계에서 깔끔하게 동작하므로 **모든 백엔드, 개발 도구, 그리고 `v1.5.2`–`v1.6.0` 표층 언어 기능(`runtime/fir_surface_desugar.c`: 일급 `i64` / `libm` 없는 `f64`, 제로 오버헤드 SROA `struct`/`impl`, `enum`/`match`, `N <= 64` 스칼라 SROA + `65..65,536` 대형 고정 배열, 내장 `bytes_*_u16`, 다중 파일 `import "rel/path.jds";` 및 >65KB 청크 정규화, 단락 평가 `&&`/`||`, `assert(cond)`, 타입 인식 `print`, 엄격한 `file:line:col` / `E3001` / `E3002` 및 `security-audit` `W4001`/`E4001` 진단)이 파생 언어 그대로 동작합니다** — 네이티브 ELF64, 실제 크로스 타깃(`windows-x86_64`, `aarch64-linux`), Poly-VM(`T0`–`T3` + `--anti-step`), WebAssembly(`wasm32`), 내장 Ed25519 서명(`sig-keygen`/`sig-sign`/`sig-verify`), Tier 2 128비트 Tardos 스트리밍(커스텀 매직 적용 `FBN5`/`FWM5`), Tier 3 원격 엔클레이브(`--fir-enclave` + `--enclave-probe-limit`), OpenGL 3D & Vulkan 3D, LSP 3.17(`nova lsp`), 대화형 TUI 마법사(`nova`), 네이티브 스튜디오 GUI(`nova gui`).

---

## 4. `v1.5.1`–`v1.6.0` 성능 제어, 선택적 함수 가상화 및 경계 강화

모든 Variant Forge 컴파일러(Mode A / Mode B)와 순정 `judeccaFIR 1.6.0`은 아래의 성능·선택적 보호·경계 강화 옵션을 지원하며, 각 옵션의 속도 대 보안 트레이드오프를 투명하게 공개합니다.

| 기능 / 플래그 | 기본값 | 동작 원리 | 정직한 속도 vs. 보안 트레이드오프 |
|---|---|---|---|
| **경계 래핑 동형 핫 ALU** + **`--wrap-every-op`** | 경계 래핑 **ON** (`--wrap-every-op` 옵트인) | 4..8단계 `wrap_chain`을 바이트코드 상수 · 진입/반환 ABI · 비교 피연산자 · 함수 간 경계에 유지하면서 핫 스택/로컬 ALU는 동형 아핀 `E(v) = A*v + B`(**`_st[]`/`_loc[]` 평문 제로**) 상태로 유지합니다. | `_st[]`/`_loc[]`에 평문을 전혀 드러내지 않고 약 2.5× 변형 루프 부하를 없앱니다. 핫 내부 루프 ALU가 매 연산 `wrap_chain` 대신 동형 아핀 `E(v)`를 쓰므로, 속도보다 모든 ALU 연산별 래핑을 원할 때 `--wrap-every-op`를 전달하세요. |
| **산술 슈퍼-옵코드 융합 (`MUL_IMM`, `ADD_IMM_S`, `MOD_IMM`) & 검증된 분기 없는 이항 고속 경로** | **상시 ON** | 무작위 ISA 안에서 즉시값 산술 패턴을 융합하고 검증된 분기 없는 경로로 이항 연산을 처리합니다. | **보안 손실 제로**로 산술 루프 디스패치 횟수를 줄입니다. |
| **임시 사전 디코드 직접 스레디드 VM (`--vm-fast` / `FIR_VM_FAST=1`) + `v1.5.2` 보호 리프 헬퍼 인라이닝 및 봉인 키 스케줄 캐시** | 옵트인 (기본 `OFF`) | 루프·재귀 함수 바이트코드를 최상위 진입 시 한 번만 스택 로컬 테이블로 디코드하고 암호화된 `E(c)` 즉시값과 마스킹된 핸들러 디스패치로 실행한 뒤 호출 `#0` 시 `g_fir_ok_seal`에 결합된 원자적 봉인 캐시(`_fc.dt[]`)로 보관(Tier 2 PIC는 반환 시 소거)하며 `_fv_owh128`과 콜드 직접 시스템콜 `_fv_guard_*`를 유지합니다. **`v1.5.2`**에서는 작고 순수한 보호 헬퍼 함수를 암호화된 Poly-VM 바이트코드 내 보호 호출자로 자동 융합하고 `#0`번째 호출에서 함수별 아핀 키를 봉인 캐싱합니다. | **헬퍼 함수를 제외하거나 보호를 약화하지 않고도** 루프·재귀 및 고정소수점 망델브로 집합 같은 헬퍼 집약 워크로드를 전체 `--fir --vm-fast` 상태에서 크게 가속합니다. **트레이드오프:** 상수는 암호화된 `E(c)`로 유지되고 인라인 헬퍼도 암호화 Poly-VM 바이트코드 안에 머물며 핸들러 포인터도 마스킹 및 종료 소거되지만, 함수 실행 중에는 스택에 임시 사전 디코드 프레임이 존재합니다. 매 페치 복호화가 필요하면 끄고, 비밀 로직이 클라이언트 RAM에 아예 들어가면 안 될 때는 Tier 3 `--fir-enclave`를 사용하세요. |
| **선택적 함수 가상화 (`--fir-only <fn1,fn2,...>` & `--fir-exclude <fn1,fn2,...>`)** | 기본 전체 함수 보호 | 핫 연산·렌더링 루프는 순수 네이티브 C 속도로 돌리고 선택한 비밀·라이선스·안티치트 함수만 동일 바이너리 안에서 전체 Poly-VM + Variant Forge로 감쌉니다. **엄격한 오타 차단**(존재하지 않는 함수명이 있으면 오류)과 **빈 보호 대상 방지**를 내장합니다. | 비비밀 핫 루프에서 1× 네이티브 속도를 얻으면서 비밀 함수에는 전체 Variant 보호를 적용합니다. **트레이드오프:** 제외된 함수는 일반 네이티브 기계어로 컴파일되므로 비비밀 핫 루프만 제외하고 모든 비밀·라이선스·안티치트 로직은 보호 목록에 남겨 두세요. |
| **경계 강화 도구 (`security-audit` / `--strict-secret-entropy` & `--anti-step` / `FIR_ANTI_STEP=1`, `v1.6.0`)** | `security-audit` 온디맨드 / `--strict-secret-entropy`·`--anti-step` 옵트인 | `security-audit`와 `--strict-secret-entropy`는 Tier 1 빌드의 `<= 16-bit` 저엔트로피 비밀 비교(`W4001`/`E4001`)를 사전 차단합니다. `--anti-step`은 콜드 `_fv_guard_*`에 단조 시계 검사(Linux 직접 syscall `228` / Win32 `QPC`, `> 250 ms`)를 넣어 단일 스텝·중량 에뮬레이션 시 `g_fir_ok_seal`을 조용히 오염시킵니다. | 정상 실행 오버헤드는 사실상 0이며 동적 스텝 분석과 저엔트로피 실수 방어를 강화합니다. **정직한 한계:** 클록을 가상화하거나 로컬 RAM 물리 법칙을 이용하는 공격이나 작은 입력 도메인의 오프라인 전수 탐색 수학 자체를 깨지는 못합니다. |

```bash
# 기본 v1.6.0 변형 빌드 (경계 래핑 핫 ALU + 산술 슈퍼-옵코드 ON)
./my_compiler build app.jds --fir -o app_fast_variant

# v1.6.0 경계 강화: 저엔트로피 비밀 차단 + 타이밍 이상 안티스텝 가드
./my_compiler security-audit app.jds
./my_compiler build app.jds --fir --strict-secret-entropy --anti-step -o app_guarded

# 옵트인 초강경 모드: 모든 산술 ALU 연산마다 4..8단계 wrap_chain 복원
./my_compiler build app.jds --fir --wrap-every-op -o app_wrap_every_op

# 옵트인 --vm-fast (또는 FIR_VM_FAST=1): 임시 사전 디코드 직접 스레디드 VM + 보호 리프 헬퍼 인라이닝 & #0번째 호출 봉인 키 스케줄 캐시
./my_compiler build app.jds --fir --vm-fast -o app_vm_fast

# 선택적 가상화: 비밀 함수는 전체 Poly-VM + Variant Forge, 핫 루프는 순수 네이티브 C 속도
./my_compiler build app.jds --fir --fir-only check_license,verify_key -o app_selective
./my_compiler build app.jds --fir --fir-exclude render_frame,physics_step -o app_fast_render
```

---

## 5. 정직한 위협 모델 비교

Judecca FIR는 공격자 CPU에서 실행되는 오프라인 코드가 수학적으로 해독 불가능하다고 과장하지 않습니다. 아래 표를 참고해 위협 모델에 맞는 계층을 조합하세요.

| 보호 계층 | 달라지는 점 / 방어 대상 | 정직한 잔여 한계 |
|---|---|---|
| **순정 오픈소스 Judecca (`v1.6.0`)** | 재현 가능한 공식 릴리스(`B1 == B2` SHA-256 `308d6a18b7670c611a2732c0656a053ea65937593064537902556356441874a7`, Ed25519 `.sig` 서명); Poly-VM v4 + MBA v2 + `_fv_owh128` 128비트 단방향 상수 비교 + 산술·제어 슈퍼-옵코드 + 검증된 분기 없는 이항 고속 경로 + 직접 시스템콜 + 선택 `--vm-fast` / `--fir-only` / `--fir-exclude` + `v1.6.0` `security-audit` / `--anti-step`. 단순 디스어셈블과 고엔트로피 64비트 상수의 대수·SMT 역산을 차단. | **공개 "무료 설계도"**: 공격자가 공개 VM 루프, 와이어 매직(`FBN5`/`FWM5`/`FIR3`), 해시 구조를 읽고 범용 도구를 만들 수 있음. 로컬 RAM 동적 분석과 8비트 초소형 도메인 전수 탐색 가능(`--vm-fast` 및 제외 함수에는 위에 명시된 트레이드오프 적용). |
| **`--forge-seed` 절차적 합성** | 시드별 4단계 `WRAP`/`UNWRAP` 스택 래퍼, `_fv_owh128` 고유 IV·마스킹 라운드 상수(`synth=W4H128`), 시드별 슈퍼-옵코드 배치, 스트림/MBA/봉인/안티디버그/WASM 변형 및 `.j9` 컴파일러 도메인 바인딩 내장. 공개 소스 기반 고정 템플릿 스크립트 무력화. | VM 디스패치 토폴로지, 해시 패밀리(SHA-256), 공개 컨테이너 매직은 단일 구조 골격을 공유함. 로컬 RAM 동적 분석과 8비트 전수 탐색은 여전히 가능. |
| **Variant Forge (`.jvar` Mode A & Mode B, `v1.5.0`–`v1.6.0`)** | **오픈소스의 "무료 설계도" 약점 제거**: 비공개 VM 디스패치 토폴로지(`T0`–`T3`), 4..8단계 합성 인코딩 대수(`wrap_chain`, 기본 경계 래핑으로 약 2.5× 변형 루프 부하 해소 · `--wrap-every-op` 옵트인), 3종 단방향 해시 패밀리(`H0`–`H2`) + 2..8회 커스텀 믹스 라운드(`mix_chain`, 표준 암호 상수 제로), 4종 바이트코드 프레이밍, 커스텀 와이어·컨테이너 매직 + `hdr_perm` `0..5`(출력 바이너리 내 `Judecca`/`FIR` 문자열 `0`개), 선택적 Mode B 비공개 언어 방언 + `v1.6.0` `security-audit` / `--anti-step`. **오픈소스를 클로즈드소스 블라인드 역공학 수준으로 끌어올림.** | **물리적·암호학적 한계는 남음**: 로컬 CPU와 OS를 장악한 공격자는 충분한 시간·연산 자원으로 블랙박스·로컬 RAM 동적 분석을 시도할 수 있고, 초소형 도메인(8비트, 예: `u8 == 173`) 비교는 정보 이론상 256개 값으로 전수 탐색 가능. |
| **Tier 2 — 워터마크 스트리밍 V5 (`--fir-lease` / WASM `--fir-shield`)** | **클라이언트 파일 내 복호화 키 `0`바이트**(`K_bin` 서버 외부 미유출, 임시 X25519, `bin_id` 바인딩 즉시 철회 `FIR_USER_TOKEN`). **128비트 Tardos 공모 저항 워터마킹**(`firl-trace-watermark`, `Z >= +3.80σ`, `libm` 미사용, 무고한 사용자 오탐 제로)으로 단독 유출과 2인 공모 유출을 모두 추적해 즉시 철회. `.jvar` 커스텀 매직과 호환. | 맞춤형 커널·`ptrace`·브라우저 후킹을 쓰는 인가된 사용자는 로컬 RAM에서 실행되는 코드를 여전히 덤프할 수 있음 — Tier 2는 포렌식 유출 귀속 + 즉시 철회 + Poly-VM 역공학 비용 상승을 제공. |
| **Tier 3 — 서버 측 원격 엔클레이브 (`--fir-enclave`)** | **비밀 함수 `0`바이트**가 클라이언트 바이너리나 브라우저 RAM에 들어감. 순수 비밀 로직은 서버의 제로 시스템콜·100만 명령 연료 제한 샌드박스(`0600` 서명 `.firsrv` v3)에서 `FIR_ENCLAVE_FLAG_PUBLIC` 허용 목록, 계정별 RPC 속도 제한 및 `v1.6.0` 적응형 프로브 잠금(`--enclave-probe-limit N`, 기본 `32`/60초, 고유 인자 스윕 시 `ERR_PROBE_LOCKOUT` / HTTP `429`)과 함께 실행. | 단시간 오라클 수집은 막지만, 입력 도메인이 매우 좁은 함수(예: 단일 `u8` 인자)의 저속·분산 블랙박스 질의 노출 자체는 수학적으로 남으므로 넓은 입력·컨텍스트와 속도 제한을 함께 설계해야 함. |

---

## 함께 보기

- [홈](Home-ko)
- [Personal Forge (FIRF1)](Personal-Forge-ko) — 경량 `--forge-seed` 합성과 이중 계층 `.j9` 봉인
- [3티어 보안, 스트리밍 V5 & 엔클레이브](FIR2-Shield-and-Server-Lease-ko) — Tier 1 / Tier 2 / Tier 3 전체 아키텍처 및 Tardos 유출 추적
- [시작하기](Getting-Started-ko) — `v1.6.0` 다운로드, 60초 퀵스타트 및 전체 CLI 레퍼런스
- [도구, IDE 및 셀프 호스팅](Tools-and-IDE-ko) — `B1 == B2` 자가 재빌드, 네이티브 스튜디오 및 LSP 3.17
- [문제 해결 및 FAQ](Troubleshooting-and-FAQ-ko) — 자주 겪는 오류 해결 및 보안 티어 선택 가이드
