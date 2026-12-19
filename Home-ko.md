[日本語](Home) · [English](Home-en) · **한국어**

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-light.svg" />
    <img alt="Judecca FIR" src="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" width="320" />
  </picture>
</p>

# Judecca FIR Wiki에 오신 것을 환영합니다 (`v1.4.16`)

**Judecca FIR**는 MIT 라이선스로 배포되는 **Rust 0% 셀프 호스팅 시스템 프로그래밍 언어**입니다(`--forge-seed` 없는 공식 단독 릴리스 바이너리는 공개 재현 검증을 위해 모든 사용자에게 100% 비트 동일, 20개 `.jud` 모듈 / `865`개 함수, `B1 == B2` SHA-256 `40c6e547420d9ec432b308b666c0feb94f486513e627f6c3f19760f75b39323d`, `libc.so.6` 단일 의존성, **컴파일러 코어 LLVM 미사용** — 여기에 선택적으로 `--forge-seed` 절차적 컴파일러 합성을 지원하며 해당 시드에서도 `B1 == B2`를 검증합니다). *(네이티브 Linux `--fir` 및 `--with-stdlib` 빌드는 코드를 임시 C(`0600`)로 내려보낸 뒤 시스템 `cc`로 컴파일합니다.)*

상호 변환 가능한 5가지 표층 문법, 256-bit `--seed` 기반 맞춤화 및 `--forge-seed` 비공개 컴파일러 단조(**Personal Forge**), **3단계 정직한 보안 아키텍처**(**Tier 1 오프라인 강화 Poly-VM v4 + MBA v2 + `_fv_owh128` 단방향 상수 비교 · Tier 2 내장 키 제로 `FIR3` / 워터마크 임시 스트리밍 V5(`FBN5` Poly-VM PIC / `FWM5` X25519 WASM, 128비트 Tardos 공모 저항 워터마킹 & `firl-trace-watermark`) · Tier 3 네이티브·WASM `--fir-enclave` RPC + 오프라인/Discord 2FA**), 런타임 검증이 완료된 **Linux x86-64** 및 **WebAssembly 1.0** 타깃(Windows x86-64, Linux ARM64, macOS ARM64용 실험적/스텁 컨테이너 출력 포함, `--allow-experimental-stub` 필요), 내장 **네이티브 컴파일러 스튜디오(`judeccaFIR gui`)** 및 **대화형 터미널 마법사(`judeccaFIR`)**, **패키지 매니저(`styx`)**, 그리고 네이티브 표준 라이브러리(동적 FFI · OpenGL 3D · 동적 Vulkan 1.x · 동시성 · JSON · HTTPS · 60 FPS GUI)를 바이너리 하나에 담았습니다.

> [!NOTE]
> **이름의 의미**
> - **JUDECCA (`IX`, `.j9`)**: 단테의 『신곡』 지옥편 제9권(가장 깊은 최하층)에서 유래했습니다. *Malbolge*의 영감이 된 *Malebolge* 바로 아래층입니다.
> - **FIR**: 공식 명칭은 **Forge-Isolated Release**, 비공식 명칭은 **F\*ck Illegal Reversers**입니다.

> [!TIP]
> **`v1.4.16` 주요 업데이트 (암호학적 단방향 상수 비교 `_fv_owh128` & 128비트 Tardos 공모 저항 워터마킹)**: (1) **진정한 단방향 128비트 Custom-IV SHA-256 상수 비교 (`_fv_owh128`)**는 `v1.4.15`의 단계별 역산 가능 6라운드 전단사를 **64라운드 Davies-Meyer Custom-IV SHA-256 단방향 해시**로 교체합니다(128비트 다이제스트, 사이트별 솔트, 마스킹 라운드 상수, `--forge-seed` 합성 커스텀 IV — 표준 SHA-256 시그니처 제로; 단조 컴파일러 `--version` 태그가 `synth=W4H128`로 갱신됨). 디컴파일된 C 코드에서도 고엔트로피 64비트 상수를 대수 계산이나 SMT 솔버로 역산할 수 없으며(`2^64` 전수 탐색 필요, 충돌 확률 `2^-128`), 루프·재귀 벤치마크에서 속도 저하는 **`0%`**입니다 *(정직한 한계: `u8 == 173` 같은 작은 8비트 입력은 정보 이론상 256개 값으로 전수 탐색 가능합니다)*. (2) **128비트 Tardos 공모 저항 핑거프린팅 (`FBN5` 네이티브 & `FWM5` 웹) + Z-점수 판별기 (`firl-trace-watermark`)**는 네이티브 `FBN5` 암호화 Poly-VM 바이트코드(구별 불가능한 이중 옵코드 변형 `ADD`/`ADD_B`, `XOR`/`XOR_B`, `SUB`/`SUB_B`)와 웹 `FWM5` WASM(128개 실시간 비밀-쌍 사이트)에 **128개 이진 Tardos 핑거프린트 사이트**를 내장합니다. 두 고객(Alice + Bob)이 공모해 사본을 비교하고 서로 다른 바이트를 모두 지우거나 뒤섞더라도 실행이 유지되는 한 약 64개의 동일 위치가 온전히 살아남으며, `firl-trace-watermark`가 정수 Z-점수(`Z >= +3.80σ`, `libm` 미사용, 무고한 사용자 오탐 제로)로 공모자 양쪽을 모두 특정합니다. 자세한 내용은 [Personal Forge (FIRF1)](Personal-Forge-ko)와 [3티어 보안, 스트리밍 V5 & 엔클레이브](FIR2-Shield-and-Server-Lease-ko)를 참고하세요.
>
> **`v1.4.15` 업데이트 (절차적 컴파일러 합성 · 6라운드 비선형 전단사 상수 비교 및 슈퍼-옵코드 융합)**: (1) **절차적 파이프라인 합성 (`--forge-seed`)**은 기존 고정 4종 `F0..F3` 분기를 대체해 6종 전단사 프리미티브(`rotl`, `xor`, `add`, 자기역원 `x^=(x>>S)`, `bswap64`, 정확한 역원이 있는 홀수 `mul`)로 구성한 **4단계 가역 스택 래퍼(`WRAP`/`UNWRAP`)**, **6라운드 비선형 전단사**, 그리고 **시드별로 달라지는 슈퍼-옵코드 마스크 및 피연산자 배치**를 컴파일 시점에 합성해 공개 소스 기반 고정 템플릿 스크립트를 무력화합니다. (2) **6라운드 비선형 전단사 상수 비교 (`FPVM_BIJ_EQ`/`NE`)**는 사이트별 솔트가 적용된 충돌 없는 64비트 전단사로 `x == CONST` / `x != CONST`를 `P_site(x) == P_site(CONST)`로 변환했습니다(`v1.4.16`에서 `_fv_owh128`로 대체). (3) **슈퍼-옵코드 융합**은 64-슬롯 무작위 ISA(Tier 1 및 Tier 2 PIC) 내부에서 핫 패턴(`loc = loc + 1`, `loc +/- CONST`, `if loc <= CONST`, `while loc_a < loc_b`)을 융합해 루프·재귀의 VM 디스패치 오버헤드를 낮추며 `--forge-seed`마다 피연산자 배치를 바꿉니다. 자세한 내용은 [Personal Forge (FIRF1)](Personal-Forge-ko)와 [3티어 보안, 스트리밍 V5 & 엔클레이브](FIR2-Shield-and-Server-Lease-ko)를 참고하세요.
>
> **`v1.4.14` 업데이트 (VM 내부 인코딩 자기 재귀)**: 자기 재귀하는 Poly-VM v4 함수를 깊이 `64`까지 내부 동형 인코딩 호출 프레임 스택(`_fr_pc`, `_fr_loc`, `_fr_lp`)으로 VM 안에서 직접 실행해, 재귀 경계를 넘나드는 C-ABI 호출·재진입 오버헤드, 호출별 키 재구축, 그리고 인자·반환값의 평문 복호화를 제거했습니다(재귀 인자와 중간 반환값을 끝까지 동형 `E(v)` 형태로 유지). 내부 호출 `16,384`회마다 주기적인 VM 내부 `_fv_guard_*` 검사(탐지 시 `g_fir_ok_seal`과 활성 `_A`/`_B` 모두 오염), 종료 시 프레임 소거, 그리고 재귀 깊이 `>= 64`에서의 일반 C 호출 스택 폴백을 지원합니다. 자세한 내용은 [3티어 보안, 스트리밍 V5 & 엔클레이브](FIR2-Shield-and-Server-Lease-ko)를 참고하세요.
>
> **`v1.4.13` 업데이트 (재귀 Poly-VM v4 성능 수정)**: 함수별 직접 시스템콜 `TracerPid` + `FNV-1a-64` 바이트코드 무결성 검증을 아웃오브라인 콜드 가드(`_fv_guard_*`)로 분리해 `#0`번째 호출에서 무조건 실행하고 이후 `4,096`회 호출마다 샘플링 검증(탐지 시 `g_fir_ok_seal` 영구 오염)하도록 개선했습니다. 또한 루프 인식 키스트림 평가를 도입해 루프가 없는 직선·재귀 함수(`!has_loop`)는 호출마다 264 B `_kp` 재구축·소거와 미사용 `_lrem` 스택 프레임 없이 즉석 복호화합니다. 루프 처리량 저하 없이 `#0`번째 호출 + 주기적 안티디버그·무결성 보호를 온전히 유지하면서 재귀 시스템콜 병목을 해소했습니다(`--fir --shield=max`에서 `fib(34)`가 수 분 대신 밀리초 단위로 완료). 자세한 내용은 [3티어 보안, 스트리밍 V5 & 엔클레이브](FIR2-Shield-and-Server-Lease-ko)를 참고하세요.
>
> **`v1.4.12` 업데이트 (`--forge-seed` 사용자별 구조 고유 컴파일러)**: `--forge-seed` 없이 빌드한 공식 릴리스 바이너리는 공개 SHA-256 재현 검증을 위해 **100% 비트 동일(`B1 == B2`)** 상태를 유지합니다. `judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed <64-hex|auto> [--key-out <path>]`로 나만의 비공개 컴파일러를 단조하면 해당 시드에서도 `B1 == B2` 고정점을 검증하면서 컴파일 시점 구조 프로파일이 `my_judeccaFIR`에 직접 구워집니다(`v1.4.15`–`v1.4.16`에서 4단계 스택 래퍼 · `_fv_owh128` 128비트 Custom-IV SHA-256 고유 IV 및 마스킹 라운드 상수 · 시드별 슈퍼-옵코드 배치의 절차적 합성으로 진화했으며 스트림/MBA/봉인/안티디버그/WASM 패밀리 및 `.j9` 컴파일러 도메인 바인딩도 함께 적용). `--version`은 비비밀 공개 Forge 지문(`judeccaFIR 1.4.16 (forge=<8-hex>, synth=W4H128, ...)`)을 출력하며, `--forge-seed auto`는 기본으로 `--key-out <path>`(`0600`)가 필수입니다(`--print-key-unsafe` 옵트인). `my_judeccaFIR`는 **비공개 빌드 도구**로 관리하고 배포하지 마세요. 자세한 내용은 [Personal Forge (FIRF1)](Personal-Forge-ko)를 참고하세요.

## 컴파일 및 보호 파이프라인

```mermaid
flowchart LR
    S["소스 (.jds / .jjs / .jai / .jud / .j9)"] --> F["Personal Forge & forge-bind"]
    F --> T["2FA 게이트 (오프라인 TOTP / Discord)"]
    T --> SH["3티어 보안 (Poly-VM v4 · Stream V5 · Enclave)"]
    SH --> OUT["검증 완료: Linux x64 · WASM32<br/>실험적 스텁: PE64 · ARM64 Linux/macOS"]
```

## `v1.4.16` 한눈에 보기

| 기능 | 실행 명령 | 특징 |
|---|---|---|
| **네이티브 스튜디오 GUI** | `./judeccaFIR gui` | 브라우저 불필요 · `libc.so.6` 단일 링크(`dlopen` X11 + Cairo/PangoCairo), 코드 에디터, 타깃 선택, 실시간 2FA 승인, 오프라인 OTP/QR, 타일링 WM 반응형 지원 |
| **대화형 마법사** | `./judeccaFIR` | TTY에서 인자 없이 자동 실행(비-TTY에서는 `Usage:` 출력), KO/EN/JA 자동 감지(`L` 전환), 파일 선택기, 보호 프리셋, `forge-bind` & 2FA 설정 |
| **CLI 도움말** | `./judeccaFIR --help` | 전체 명령어 및 옵션 안내 출력 (`-h` / `help` 지원) |
| **타깃** | `--target <이름>` | 검증 완료: `linux-x86_64`, `wasm32` · 실험적/스텁 (`--allow-experimental-stub` 필요): `windows-x86_64`, `aarch64-linux`, `aarch64-macos` |

## 시작하기 (입문 경로 — Rust 불필요)

1. **[시작하기 (Getting Started)](Getting-Started-ko)** — `v1.4.16` `judeccaFIR` 바이너리를 내려받고 60초 만에 첫 프로그램을 실행합니다.
2. **[네이티브 스튜디오 & 대화형 마법사](Native-Studio-and-Wizard-ko)** — `judeccaFIR gui`(4개 탭, 단축키, 오프라인 QR/TOTP, 타일링 WM 지원)와 `judeccaFIR` 터미널 마법사 사용법.
3. **[튜토리얼: 기초부터 게임 개발까지](Tutorials-Zero-to-Game-ko)** — 5줄짜리 계산기부터 25줄짜리 움직이는 GUI 앱까지 복사·붙여넣기로 따라 하는 4가지 튜토리얼.
4. **[JDS 언어 레퍼런스](JDS-Language-Reference-ko)** — `.jds` 문법, 타입, 반복문, 구조체, 예약어 핵심 치트시트.
5. **[문제 해결 및 FAQ](Troubleshooting-and-FAQ-ko)** — 자주 겪는 컴파일러 오류(`E1001`, `E2001`, `exit 5`)와 스튜디오/마법사 Q&A.

## 심화 가이드

6. **[5계층 문법 가이드](5-Tier-Syntax-ko)** — `.jds`, `.jai`, `.jud`, `.j9`, Ghost 스텔스 문법 및 무손실 트랜스파일.
7. **[Personal Forge (FIRF1)](Personal-Forge-ko)** — `--forge-seed` 절차적 컴파일러 합성(`B1 == B2`, 4단계 가역 `WRAP`/`UNWRAP` 스택 래퍼, `_fv_owh128` 128비트 Custom-IV SHA-256 고유 IV 및 마스킹 라운드 상수, `synth=W4H128`, 시드별 슈퍼-옵코드 마스크 및 배치, 스트림/MBA/봉인/안티디버그/WASM 패밀리, 컴파일러 도메인 `.j9` 바인딩), 시드별 256-bit 맞춤화, 이중 계층 `.j9` 봉인(HMAC-SHA256 논스, `build`/`run` 자동 해제 및 무음 디코이 폴백), 그리고 `--forge-state`.
8. **[3티어 보안, 스트리밍 V5 & 엔클레이브](FIR2-Shield-and-Server-Lease-ko)** — Tier 1 강화 Poly-VM v4 + MBA v2 + `_fv_owh128` 단방향 상수 비교 + 슈퍼-옵코드 융합(`--fir`), Tier 2 키 제로 `FIR3` / 워터마크 스트리밍 V5(`FBN5` Poly-VM PIC / `FWM5` X25519 WASM, 128비트 Tardos 공모 저항 워터마킹 & `firl-trace-watermark` Z-점수 판별기), Tier 3 네이티브·WASM `--fir-enclave`(`0600` `.firsrv` 샌드박스, 계정별 RPC 속도 제한), `forge-bind`, 오프라인/Discord 2FA(PIN v3), 정직한 위협 모델.
9. **[표준 라이브러리: f64, FS, 소켓, GUI](Stdlib-f64-and-GUI-ko)** — 순수 `.jds` 60 FPS GUI(`examples/galaga.jds`, 직접 작성한 C 없음), `f64` 수학 연산, 파일 I/O, TCP 네트워킹.
10. **[동시성, JSON 및 HTTP/HTTPS (TLS)](Concurrency-JSON-and-HTTP-ko)** — 멀티스레딩, 원자적 연산, 뮤텍스, 유계 MPMC 채널, `.jds` 문자열 리터럴 & JSON, `dlopen(libssl)` 기반 HTTPS.
11. **[동적 FFI, OpenGL GPU 3D 및 네이티브 Vulkan 1.x](FFI-OpenGL-and-Vulkan-ko)** — 제로 정적 링크 아키텍처, Rust 스타일 동적 FFI(`ffi_*`), C 헤더 자동 `bindgen`, OpenGL 3D(`gl3d_*`), 동적 Vulkan 1.x(`vk_*` & `vk3d_*`).
12. **[WebAssembly 1.0 (`--target wasm32`) 및 `.jjs` 웹 프론트엔드](WebAssembly-and-JJS-ko)** — Zero-LLVM / Zero-Emscripten `.wasm` 바이너리 에미터(약 455 B~955 B), JS 친화적 `.jjs` 문법, `--web-out <dir>` 번들러, 233 B 디코이 전용 `app.wasm` + 서버 호스팅 `FWM5` X25519 `.firwasm` 스트리밍 V5 및 128비트 Tardos 공모 저항 워터마킹(`--fir-shield`) & `--target wasm32 --fir-enclave` `POST /rpc`(브라우저 내 비밀 로직 `0 B`).
13. **[패키지 매니저 (`styx`)](Package-Manager-ko)** — `judeccaFIR styx`(호환 별칭 `pkg`), `judecca.toml` / `judecca.lock`, 로컬 및 Git 의존성 관리, `E5001` / `E5002` 보안 검증.
14. **[도구, IDE 및 셀프 호스팅](Tools-and-IDE-ko)** — 네이티브 스튜디오, 대화형 마법사, 내장 LSP 3.17 서버(`judeccaFIR lsp`), `bindgen`, `firl-keygen`, `firl-trace-watermark`, VS Code 확장, Rust 0% `v1.4.16` 자가 재빌드 및 `--forge-seed` 절차적 컴파일러 합성(`B1 == B2` 고정점).
