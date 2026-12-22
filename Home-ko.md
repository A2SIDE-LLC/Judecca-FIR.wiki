[日本語](Home) · [English](Home-en) · **한국어**

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-light.svg" />
    <img alt="Judecca FIR" src="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" width="320" />
  </picture>
</p>

# Judecca FIR Wiki에 오신 것을 환영합니다 (`v1.5.2`)

**Judecca FIR**는 MIT 라이선스로 배포되는 **Rust 0% 셀프 호스팅 시스템 프로그래밍 언어**입니다(`--forge-seed`·`--variant` 없는 공식 단독 릴리스 바이너리는 공개 재현 검증을 위해 모든 사용자에게 100% 비트 동일, 20개 `.jud` 모듈 / `865`개 함수, `B1 == B2` SHA-256 `7d9c9f601aa740a3cba10706db2c610c33e006ef903ebb6abebc18e406231087`, `libc.so.6` 단일 의존성, **컴파일러 코어 LLVM 미사용** — 여기에 **Judecca Variant Forge(`.jvar`)**와 `--forge-seed` 절차적 컴파일러 합성을 지원하며 해당 청사진·시드에서도 `B1 == B2`를 검증합니다). *(네이티브 Linux `--fir` 및 `--with-stdlib` 빌드는 코드를 임시 C(`0600`)로 내려보낸 뒤 시스템 `cc`로 컴파일합니다.)*

상호 변환 가능한 5가지 표층 문법, 완성도 높은 **`v1.5.2` `.jds` 표층 언어 및 엄격한 의미 진단**(제로 오버헤드 SROA `struct`/`impl`, `enum`/`match`, 고정 배열 `N <= 64` + 내장 `bytes_*_u16`, 단락 평가 `&&`/`||`, `assert(cond)`, 타입 인식 `print`, 정확한 `file:line:col`·`E3001`·`E3002`), **Variant Forge(`.jvar` Mode A 드롭인 보안 변형 & Mode B 완전 파생 언어 생성)**, **`v1.5.1`–`v1.5.2` Poly-VM 성능 엔진 및 선택적 함수 가상화**(경계 래핑 동형 핫 ALU + `--wrap-every-op`, 상시 ON 산술 슈퍼-옵코드 `MUL_IMM`/`ADD_IMM_S`/`MOD_IMM` & 분기 없는 고속 경로, 옵트인 `--vm-fast` 사전 디코드 직접 스레디드 VM + `v1.5.2` 보호 리프 헬퍼 인라이닝 및 `#0`번째 호출 봉인 키 스케줄 캐시, `--fir-only`/`--fir-exclude`), 256-bit `--seed` 기반 맞춤화 및 `--forge-seed` 비공개 컴파일러 단조(**Personal Forge**), **3단계 정직한 보안 아키텍처**(**Tier 1 오프라인 강화 Poly-VM v4 + MBA v2 + `_fv_owh128` 단방향 상수 비교 · Tier 2 내장 키 제로 `FIR3` / 워터마크 임시 스트리밍 V5(`FBN5` Poly-VM PIC / `FWM5` X25519 WASM, 128비트 Tardos 공모 저항 워터마킹 & `firl-trace-watermark`) · Tier 3 네이티브·WASM `--fir-enclave` RPC + 오프라인/Discord 2FA**), 런타임 검증이 완료된 **Linux x86-64** 및 **WebAssembly 1.0** 타깃(Windows x86-64, Linux ARM64, macOS ARM64용 실험적/스텁 컨테이너 출력 포함, `--allow-experimental-stub` 필요), 내장 **네이티브 컴파일러 스튜디오(`judeccaFIR gui`)** 및 **대화형 터미널 마법사(`judeccaFIR`)**, **패키지 매니저(`styx`)**, 그리고 네이티브 표준 라이브러리(동적 FFI · OpenGL 3D · 동적 Vulkan 1.x · 동시성 · JSON · HTTPS · 60 FPS GUI)를 바이너리 하나에 담았습니다.

> [!NOTE]
> **이름의 의미**
> - **JUDECCA (`IX`, `.j9`)**: 단테의 『신곡』 지옥편 제9권(가장 깊은 최하층)에서 유래했습니다. *Malbolge*의 영감이 된 *Malebolge* 바로 아래층입니다.
> - **FIR**: 공식 명칭은 **Forge-Isolated Release**, 비공식 명칭은 **F\*ck Illegal Reversers**입니다.

> [!TIP]
> **`v1.5.2` 주요 업데이트 (`.jds` 표층 언어 완성 · 엄격한 의미 진단 및 `--vm-fast` 보호 리프 헬퍼 인라이닝)**: (1) **`.jds` 표층 언어 완성 (`runtime/fir_surface_desugar.c`)**: 제로 오버헤드 SROA 기반 `struct`/`impl` 메서드(`self`, 필드 접근·수정, 후행 쉼표; `word u64`·`word u8`·네이티브·`--fir`·`--vm-fast`·Variant Forge 전반 지원), `enum`(`S::B` & `S.B`) + `match`(표현식·문장, `_` 와일드카드, `|` 다중 패턴, 후행 쉼표, 검사 대상 1회 평가), 스택 스칼라 확장 경계 안전 고정 배열(`[0; 8]`, `[1, 2, 3, 4]`, `a[i]`, `a[i] = v`, `a.len()`, 최대 `N <= 64`) + `--with-stdlib` 없이도 동작하는 내장 동적 버퍼 `bytes_new_u16`/`bytes_get_u16`/`bytes_set_u16`/`bytes_len_u16`, 진정한 단락 평가 `&&`/`||`, `assert(cond)`(거짓 시 실패 줄을 `stderr`에 출력하고 0이 아닌 코드로 종료; 네이티브 & `--fir`), 타입 인식 `print(...)`(`print("hello")`는 텍스트 `hello`, `print(n)`은 정수 출력), 그리고 부호 없는 랩어라운드 `word u64`/`word u8`과 안전한 0 나눗셈(`7 / 0 == 0`)을 명확히 지원합니다. (2) **엄격한 의미 진단 (`check` + `build` + `run`)**: 정확한 `file:line:col` 구문 오류 위치(기존 범용 `1:1: surface normalization failed` 대체), 엄격한 호출 인자 개수 검사(`E3001`), 그리고 C 코드젠 전에 `check`에서 바로 잡는 렉시컬 스코프 미정의 변수 검사(`E3002`)를 도입했습니다. (3) **`--vm-fast` 보호 리프 헬퍼 인라이닝 및 봉인 키 스케줄 캐시**: 작고 순수한 보호 헬퍼 함수를 암호화된 Poly-VM 바이트코드 내 보호 호출자로 자동 융합하고 `#0`번째 호출에서 함수별 아핀 키를 봉인 캐싱해, 함수를 제외하거나 보호 강도를 낮추지 않고도 고정소수점 망델브로 집합 같은 헬퍼 집약 워크로드를 크게 가속합니다. 자세한 내용은 **[JDS 언어 레퍼런스](JDS-Language-Reference-ko)**, **[3티어 보안, 스트리밍 V5 & 엔클레이브](FIR2-Shield-and-Server-Lease-ko)**, **[Judecca Variant Forge](Variant-Forge-ko)**를 참고하세요.
>
> **`v1.5.1` 업데이트 (Poly-VM · 변형 성능 엔진 및 선택적 함수 가상화)**: 속도 대 보안 트레이드오프를 투명하게 공개한 4가지 새 성능·선택적 보호 기능을 추가했습니다. (1) **경계 래핑 동형 핫 ALU (기본 ON) + `--wrap-every-op` (옵트인 초강경 모드)**는 Variant Forge의 4..8단계 `wrap_chain`을 바이트코드 상수·진입/반환 ABI·비교 피연산자·함수 간 경계에 그대로 유지하면서 핫 스택/로컬 ALU는 동형 아핀 `E(v) = A*v + B`(**`_st[]`/`_loc[]` 평문 제로**) 상태로 처리해 약 2.5× 변형 루프 부하를 없앱니다(`--wrap-every-op`로 모든 ALU 래핑 복원 가능). (2) **임시 사전 디코드 직접 스레디드 VM (`--vm-fast` / `FIR_VM_FAST=1`)**는 루프·재귀 함수 바이트코드를 최상위 진입 시 한 번만 스택 로컬 테이블로 디코드하고 암호화된 `E(c)` 즉시값과 마스킹된 핸들러 디스패치로 실행한 뒤 호출 `#0` 시 `g_fir_ok_seal`에 결합된 원자적 봉인 캐시(`_fc.dt[]`)로 보관(Tier 2 PIC는 반환 시 소거)하며 `_fv_owh128`과 콜드 직접 시스템콜 `_fv_guard_*`를 유지합니다 *(정직한 트레이드오프: 상수는 `E(c)`로 암호화되고 핸들러 포인터도 마스킹 및 종료 소거되지만, 함수 실행 중에는 스택에 임시 사전 디코드 프레임이 존재합니다)*. (3) **산술 슈퍼-옵코드 융합 (`MUL_IMM`, `ADD_IMM_S`, `MOD_IMM`) & 검증된 분기 없는 이항 고속 경로 (상시 ON)**는 **보안 손실 제로**로 산술 루프 디스패치 횟수를 줄입니다. (4) **선택적 함수 가상화 (`--fir-only <fn1,fn2,...>` & `--fir-exclude <fn1,fn2,...>`)**는 핫 연산·렌더링 루프를 순수 네이티브 C 속도로 돌리면서 선택한 비밀·라이선스·안티치트 함수만 동일 바이너리 안에서 전체 Poly-VM + Variant Forge로 감싸며, 엄격한 오타 차단과 빈 보호 대상 방지 규칙을 적용합니다 *(정직한 트레이드오프: 제외된 함수는 일반 네이티브 기계어로 컴파일됩니다)*. 자세한 내용은 **[3티어 보안, 스트리밍 V5 & 엔클레이브](FIR2-Shield-and-Server-Lease-ko)**와 **[Judecca Variant Forge](Variant-Forge-ko)**를 참고하세요.
>
> **`v1.5.0` 업데이트 (Judecca Variant Forge — `.jvar` Mode A 보안 변형 & Mode B 완전 파생 언어 생성)**: 사용자 각자가 비공개 `0600` 선언형 `.jvar` 청사진(`variant-init`, 셸 실행·C 주입 없음)으로 자신만의 고유한 컴파일러·VM·파생 언어를 생성할 수 있게 해 오픈소스의 "무료 설계도" 약점을 없애고 **클로즈드소스 블라인드 역공학 수준**으로 끌어올립니다(해당 `.jvar`에서도 `B1 == B2` 고정점 재현성 유지). (1) **Mode A (`selfc build-standalone ./my_compiler --variant my_secret.jvar`)**는 기존 `.jds`/`.jjs` 소스와 100% 호환되면서 **4종 VM 디스패치 토폴로지**(`T0` computed-goto, `T1` 난독화 아핀 switch 상태 머신, `T2` 2단계 분할 테이블 스레디드 디스패치, `T3` TOS 레지스터 캐시 하이브리드 VM — 모두 슈퍼-옵코드·VM 내부 인코딩 자기 재귀·콜드 `_fv_guard_*` 유지), **4..8단계 합성 인코딩 대수**(`wrap_chain`: `rotl`, `rotr`, `add`, `xor`, `odd-mul`, `xorshift`, `bswap`, `half-feistel` + 자동 수학적 역변환), **3종 암호학적 단방향 해시 패밀리 + 2..8회 커스텀 `.jvar` 믹스 라운드**(`H0` 64라운드 Custom-IV SHA-256, `H1` 12라운드 Custom-IV BLAKE2s-256, `H2` 20라운드 Custom-IV ChaCha/ARX Davies-Meyer — 128비트 다이제스트, 표준 암호 상수 제로), **4종 바이트코드 프레이밍 모드(`bc_framing` `0..3`)**, 그리고 `FBN5`/`FWM5`/`FIR3`/`.j9` 도메인을 대체하는 **커스텀 와이어·컨테이너 매직 + 헤더 필드 순열(`hdr_perm` `0..5`)**을 적용해 변형 출력 바이너리의 `Judecca`/`FIR` 문자열을 **`0`개**로 만듭니다. (2) **Mode B (`spawn-variant --variant my_secret.jvar --name nova --ext .nv --dialect auto --out-dir ./nova-lang`)**는 독립형 `B1 == B2` 셀프 호스팅 파생 컴파일러(`libc.so.6` 단일 의존성) + 분리된 `src/` 소스 트리 + 스타터 예제(`hello.nv`) + 주석·문자열 인식 양방향 마이그레이터(`nova migrate app.jds -o app.nv [--reverse]`)를 생성하며, 렉서 단계 키워드 매핑(`strict_dialect = 1` 기본값, `--compat-jds` 선택 허용)으로 네이티브·Poly-VM·WASM·Tier 2 Tardos 스트리밍·Tier 3 엔클레이브·OpenGL/Vulkan·LSP·TUI·네이티브 스튜디오 GUI를 그대로 지원합니다. *(정직한 한계: 공격자 CPU에서의 로컬 RAM 동적 분석과 8비트 초소형 도메인 전수 탐색은 물리적·암호학적 한계로 남으므로, 필요에 따라 Tier 2 Tardos 워터마킹과 Tier 3 `--fir-enclave`를 함께 사용하세요.)* 자세한 내용은 **[Judecca Variant Forge](Variant-Forge-ko)**를 참고하세요.
>
> **`v1.4.16` 업데이트 (암호학적 단방향 상수 비교 `_fv_owh128` & 128비트 Tardos 공모 저항 워터마킹)**: (1) **진정한 단방향 128비트 Custom-IV SHA-256 상수 비교 (`_fv_owh128`)**는 `v1.4.15`의 단계별 역산 가능 6라운드 전단사를 **64라운드 Davies-Meyer Custom-IV SHA-256 단방향 해시**로 교체합니다(128비트 다이제스트, 사이트별 솔트, 마스킹 라운드 상수, `--forge-seed` 합성 커스텀 IV — 표준 SHA-256 시그니처 제로; 단조 컴파일러 `--version` 태그가 `synth=W4H128`로 갱신됨). 디컴파일된 C 코드에서도 고엔트로피 64비트 상수를 대수 계산이나 SMT 솔버로 역산할 수 없으며(`2^64` 전수 탐색 필요, 충돌 확률 `2^-128`), 루프·재귀 벤치마크에서 속도 저하는 **`0%`**입니다 *(정직한 한계: `u8 == 173` 같은 작은 8비트 입력은 정보 이론상 256개 값으로 전수 탐색 가능합니다)*. (2) **128비트 Tardos 공모 저항 핑거프린팅 (`FBN5` 네이티브 & `FWM5` 웹) + Z-점수 판별기 (`firl-trace-watermark`)**는 네이티브 `FBN5` 암호화 Poly-VM 바이트코드(구별 불가능한 이중 옵코드 변형 `ADD`/`ADD_B`, `XOR`/`XOR_B`, `SUB`/`SUB_B`)와 웹 `FWM5` WASM(128개 실시간 비밀-쌍 사이트)에 **128개 이진 Tardos 핑거프린트 사이트**를 내장합니다. 두 고객(Alice + Bob)이 공모해 사본을 비교하고 서로 다른 바이트를 모두 지우거나 뒤섞더라도 실행이 유지되는 한 약 64개의 동일 위치가 온전히 살아남으며, `firl-trace-watermark`가 정수 Z-점수(`Z >= +3.80σ`, `libm` 미사용, 무고한 사용자 오탐 제로)로 공모자 양쪽을 모두 특정합니다. 자세한 내용은 [Personal Forge (FIRF1)](Personal-Forge-ko)와 [3티어 보안, 스트리밍 V5 & 엔클레이브](FIR2-Shield-and-Server-Lease-ko)를 참고하세요.
>
> **`v1.4.15` 업데이트 (절차적 컴파일러 합성 · 6라운드 비선형 전단사 상수 비교 및 슈퍼-옵코드 융합)**: (1) **절차적 파이프라인 합성 (`--forge-seed`)**은 기존 고정 4종 `F0..F3` 분기를 대체해 6종 전단사 프리미티브(`rotl`, `xor`, `add`, 자기역원 `x^=(x>>S)`, `bswap64`, 정확한 역원이 있는 홀수 `mul`)로 구성한 **4단계 가역 스택 래퍼(`WRAP`/`UNWRAP`)**, **6라운드 비선형 전단사**, 그리고 **시드별로 달라지는 슈퍼-옵코드 마스크 및 피연산자 배치**를 컴파일 시점에 합성해 공개 소스 기반 고정 템플릿 스크립트를 무력화합니다. (2) **6라운드 비선형 전단사 상수 비교 (`FPVM_BIJ_EQ`/`NE`)**는 사이트별 솔트가 적용된 충돌 없는 64비트 전단사로 `x == CONST` / `x != CONST`를 `P_site(x) == P_site(CONST)`로 변환했습니다(`v1.4.16`에서 `_fv_owh128`로 대체). (3) **슈퍼-옵코드 융합**은 64-슬롯 무작위 ISA(Tier 1 및 Tier 2 PIC) 내부에서 핫 패턴(`loc = loc + 1`, `loc +/- CONST`, `if loc <= CONST`, `while loc_a < loc_b`)을 융합해 루프·재귀의 VM 디스패치 오버헤드를 낮추며 `--forge-seed`마다 피연산자 배치를 바꿉니다. 자세한 내용은 [Personal Forge (FIRF1)](Personal-Forge-ko)와 [3티어 보안, 스트리밍 V5 & 엔클레이브](FIR2-Shield-and-Server-Lease-ko)를 참고하세요.
>
> **`v1.4.14` 업데이트 (VM 내부 인코딩 자기 재귀)**: 자기 재귀하는 Poly-VM v4 함수를 깊이 `64`까지 내부 동형 인코딩 호출 프레임 스택(`_fr_pc`, `_fr_loc`, `_fr_lp`)으로 VM 안에서 직접 실행해, 재귀 경계를 넘나드는 C-ABI 호출·재진입 오버헤드, 호출별 키 재구축, 그리고 인자·반환값의 평문 복호화를 제거했습니다(재귀 인자와 중간 반환값을 끝까지 동형 `E(v)` 형태로 유지). 내부 호출 `16,384`회마다 주기적인 VM 내부 `_fv_guard_*` 검사(탐지 시 `g_fir_ok_seal`과 활성 `_A`/`_B` 모두 오염), 종료 시 프레임 소거, 그리고 재귀 깊이 `>= 64`에서의 일반 C 호출 스택 폴백을 지원합니다. 자세한 내용은 [3티어 보안, 스트리밍 V5 & 엔클레이브](FIR2-Shield-and-Server-Lease-ko)를 참고하세요.
>
> **`v1.4.13` 업데이트 (재귀 Poly-VM v4 성능 수정)**: 함수별 직접 시스템콜 `TracerPid` + `FNV-1a-64` 바이트코드 무결성 검증을 아웃오브라인 콜드 가드(`_fv_guard_*`)로 분리해 `#0`번째 호출에서 무조건 실행하고 이후 `4,096`회 호출마다 샘플링 검증(탐지 시 `g_fir_ok_seal` 영구 오염)하도록 개선했습니다. 또한 루프 인식 키스트림 평가를 도입해 루프가 없는 직선·재귀 함수(`!has_loop`)는 호출마다 264 B `_kp` 재구축·소거와 미사용 `_lrem` 스택 프레임 없이 즉석 복호화합니다. 루프 처리량 저하 없이 `#0`번째 호출 + 주기적 안티디버그·무결성 보호를 온전히 유지하면서 재귀 시스템콜 병목을 해소했습니다(`--fir --shield=max`에서 `fib(34)`가 수 분 대신 밀리초 단위로 완료). 자세한 내용은 [3티어 보안, 스트리밍 V5 & 엔클레이브](FIR2-Shield-and-Server-Lease-ko)를 참고하세요.
>
> **`v1.4.12` 업데이트 (`--forge-seed` 사용자별 구조 고유 컴파일러)**: `--forge-seed` 없이 빌드한 공식 릴리스 바이너리는 공개 SHA-256 재현 검증을 위해 **100% 비트 동일(`B1 == B2`)** 상태를 유지합니다. `judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed <64-hex|auto> [--key-out <path>]`로 나만의 비공개 컴파일러를 단조하면 해당 시드에서도 `B1 == B2` 고정점을 검증하면서 컴파일 시점 구조 프로파일이 `my_judeccaFIR`에 직접 구워집니다(`v1.4.15`–`v1.4.16`에서 4단계 스택 래퍼 · `_fv_owh128` 128비트 Custom-IV SHA-256 고유 IV 및 마스킹 라운드 상수 · 시드별 슈퍼-옵코드 배치의 절차적 합성으로 진화했으며 스트림/MBA/봉인/안티디버그/WASM 패밀리 및 `.j9` 컴파일러 도메인 바인딩도 함께 적용). `--version`은 비비밀 공개 Forge 지문(`judeccaFIR 1.5.2 (forge=<8-hex>, synth=W4H128, ...)`)을 출력하며, `--forge-seed auto`는 기본으로 `--key-out <path>`(`0600`)가 필수입니다(`--print-key-unsafe` 옵트인). `my_judeccaFIR`는 **비공개 빌드 도구**로 관리하고 배포하지 마세요. 자세한 내용은 [Personal Forge (FIRF1)](Personal-Forge-ko)를 참고하세요.

## 컴파일 및 보호 파이프라인

```mermaid
flowchart LR
    S["소스 (.jds / .jjs / .jai / .jud / .j9 / 파생 언어)"] --> F["Personal Forge & Variant Forge (.jvar)"]
    F --> T["2FA 게이트 (오프라인 TOTP / Discord)"]
    T --> SH["3티어 보안 (Poly-VM v4 T0–T3 · 선택적 가상화 · Stream V5 · Enclave)"]
    SH --> OUT["검증 완료: Linux x64 · WASM32<br/>실험적 스텁: PE64 · ARM64 Linux/macOS"]
```

## `v1.5.2` 한눈에 보기

| 기능 | 실행 명령 | 특징 |
|---|---|---|
| **`.jds` 표층 언어 완성 & 엄격 진단 (`v1.5.2`)** | `check` / `build` / `run` | SROA `struct`/`impl`, `enum`/`match`(`S::B`/`S.B`/`|`/`_`), 고정 배열 `N <= 64` + 내장 `bytes_*_u16`, 단락 평가 `&&`/`||`, `assert(cond)`, 타입 인식 `print`, 정확한 `file:line:col` · `E3001` · `E3002` |
| **선택적 가상화 & VM 성능 (`v1.5.1`–`v1.5.2`)** | `--fir-only` / `--fir-exclude` / `--vm-fast` / `--wrap-every-op` | 경계 래핑 동형 핫 ALU(약 2.5× 변형 루프 부하 해소), 상시 ON `MUL_IMM`/`ADD_IMM_S`/`MOD_IMM` + 분기 없는 고속 경로, 옵트인 `--vm-fast`(`v1.5.2` 보호 리프 헬퍼 인라이닝 & `#0`번째 호출 봉인 키 캐시), 선택적 네이티브 속도 핫 루프 + 비밀 함수 전용 Poly-VM |
| **Variant Forge (`.jvar`)** | `./judeccaFIR variant-init` / `spawn-variant` | 비공개 `0600` 청사진 -> Mode A 드롭인 보안 변형(`T0`–`T3`, `wrap_chain`, `H0`–`H2` + `mix_chain`, 커스텀 매직, `Judecca`/`FIR` 문자열 `0`개) 또는 Mode B 독립 `B1 == B2` 파생 언어 + `migrate` |
| **네이티브 스튜디오 GUI** | `./judeccaFIR gui` | 브라우저 불필요 · `libc.so.6` 단일 링크(`dlopen` X11 + Cairo/PangoCairo), 코드 에디터, 타깃 선택, 실시간 2FA 승인, 오프라인 OTP/QR, 타일링 WM 반응형 지원 |
| **대화형 마법사** | `./judeccaFIR` | TTY에서 인자 없이 자동 실행(비-TTY에서는 `Usage:` 출력), KO/EN/JA 자동 감지(`L` 전환), 파일 선택기, 보호 프리셋, `forge-bind` & 2FA 설정 |
| **CLI 도움말** | `./judeccaFIR --help` | 전체 명령어 및 옵션 안내 출력 (`-h` / `help` 지원) |
| **타깃** | `--target <이름>` | 검증 완료: `linux-x86_64`, `wasm32` · 실험적/스텁 (`--allow-experimental-stub` 필요): `windows-x86_64`, `aarch64-linux`, `aarch64-macos` |

## 시작하기 (입문 경로 — Rust 불필요)

1. **[시작하기 (Getting Started)](Getting-Started-ko)** — `v1.5.2` `judeccaFIR` 바이너리를 내려받고 60초 만에 첫 프로그램을 실행합니다.
2. **[네이티브 스튜디오 & 대화형 마법사](Native-Studio-and-Wizard-ko)** — `judeccaFIR gui`(4개 탭, 단축키, 오프라인 QR/TOTP, 타일링 WM 지원)와 `judeccaFIR` 터미널 마법사 사용법.
3. **[튜토리얼: 기초부터 게임 개발까지](Tutorials-Zero-to-Game-ko)** — 5줄짜리 계산기부터 25줄짜리 움직이는 GUI 앱까지 복사·붙여넣기로 따라 하는 4가지 튜토리얼.
4. **[JDS 언어 레퍼런스](JDS-Language-Reference-ko)** — `.jds` 문법, 타입, 반복문, SROA 구조체, `enum`/`match`, 배열 `N <= 64`, `bytes_*_u16`, `assert`, 예약어 핵심 치트시트.
5. **[문제 해결 및 FAQ](Troubleshooting-and-FAQ-ko)** — 자주 겪는 컴파일러 오류(`E1001`, `E2001`, `E3001`, `E3002`, `exit 5`)와 스튜디오/마법사 Q&A.

## 심화 가이드

6. **[Judecca Variant Forge (`.jvar` Mode A & Mode B)](Variant-Forge-ko)** — 비공개 `0600` `.jvar` 청사진(`variant-init`), Mode A 드롭인 보안 변형(`T0`–`T3` VM 토폴로지, 4..8단계 `wrap_chain`, `H0`–`H2` 해시 패밀리 + 2..8회 `mix_chain`, 4종 바이트코드 프레이밍, 커스텀 와이어·컨테이너 매직 & `Judecca`/`FIR` 문자열 `0`개), Mode B 완전 파생 언어 생성(`spawn-variant`, 분리된 `src/`, 주석·문자열 인식 `migrate`), 정직한 위협 모델 비교.
7. **[5계층 문법 가이드](5-Tier-Syntax-ko)** — `.jds`, `.jai`, `.jud`, `.j9`, Ghost 스텔스 문법 및 무손실 트랜스파일.
8. **[Personal Forge (FIRF1)](Personal-Forge-ko)** — `--forge-seed` 절차적 컴파일러 합성(`B1 == B2`, 4단계 가역 `WRAP`/`UNWRAP` 스택 래퍼, `_fv_owh128` 128비트 Custom-IV SHA-256 고유 IV 및 마스킹 라운드 상수, `synth=W4H128`, 시드별 슈퍼-옵코드 마스크 및 배치, 스트림/MBA/봉인/안티디버그/WASM 패밀리, 컴파일러 도메인 `.j9` 바인딩), 시드별 256-bit 맞춤화, 이중 계층 `.j9` 봉인(HMAC-SHA256 논스, `build`/`run` 자동 해제 및 무음 디코이 폴백), 그리고 `--forge-state`.
9. **[3티어 보안, 스트리밍 V5 & 엔클레이브](FIR2-Shield-and-Server-Lease-ko)** — Tier 1 강화 Poly-VM v4 + MBA v2 + `_fv_owh128` 단방향 상수 비교 + 슈퍼-옵코드 융합(`--fir`), Tier 2 키 제로 `FIR3` / 워터마크 스트리밍 V5(`FBN5` Poly-VM PIC / `FWM5` X25519 WASM, 128비트 Tardos 공모 저항 워터마킹 & `firl-trace-watermark` Z-점수 판별기), Tier 3 네이티브·WASM `--fir-enclave`(`0600` `.firsrv` 샌드박스, 계정별 RPC 속도 제한), `forge-bind`, 오프라인/Discord 2FA(PIN v3), 정직한 위협 모델.
10. **[표준 라이브러리: f64, FS, 소켓, GUI](Stdlib-f64-and-GUI-ko)** — 순수 `.jds` 60 FPS GUI(`examples/galaga.jds`, 직접 작성한 C 없음), `f64` 수학 연산, 파일 I/O, TCP 네트워킹.
11. **[동시성, JSON 및 HTTP/HTTPS (TLS)](Concurrency-JSON-and-HTTP-ko)** — 멀티스레딩, 원자적 연산, 뮤텍스, 유계 MPMC 채널, `.jds` 문자열 리터럴 & JSON, `dlopen(libssl)` 기반 HTTPS.
12. **[동적 FFI, OpenGL GPU 3D 및 네이티브 Vulkan 1.x](FFI-OpenGL-and-Vulkan-ko)** — 제로 정적 링크 아키텍처, Rust 스타일 동적 FFI(`ffi_*`), C 헤더 자동 `bindgen`, OpenGL 3D(`gl3d_*`), 동적 Vulkan 1.x(`vk_*` & `vk3d_*`).
13. **[WebAssembly 1.0 (`--target wasm32`) 및 `.jjs` 웹 프론트엔드](WebAssembly-and-JJS-ko)** — Zero-LLVM / Zero-Emscripten `.wasm` 바이너리 에미터(약 455 B~955 B), JS 친화적 `.jjs` 문법, `--web-out <dir>` 번들러, 233 B 디코이 전용 `app.wasm` + 서버 호스팅 `FWM5` X25519 `.firwasm` 스트리밍 V5 및 128비트 Tardos 공모 저항 워터마킹(`--fir-shield`) & `--target wasm32 --fir-enclave` `POST /rpc`(브라우저 내 비밀 로직 `0 B`).
14. **[패키지 매니저 (`styx`)](Package-Manager-ko)** — `judeccaFIR styx`(호환 별칭 `pkg`), `judecca.toml` / `judecca.lock`, 로컬 및 Git 의존성 관리, `E5001` / `E5002` 보안 검증.
15. **[도구, IDE 및 셀프 호스팅](Tools-and-IDE-ko)** — 네이티브 스튜디오, 대화형 마법사, 내장 LSP 3.17 서버(`judeccaFIR lsp`), `bindgen`, `firl-keygen`, `firl-trace-watermark`, VS Code 확장, Rust 0% `v1.5.2` 자가 재빌드, Variant Forge(`.jvar`) 및 `--forge-seed` 절차적 컴파일러 합성(`B1 == B2` 고정점).
