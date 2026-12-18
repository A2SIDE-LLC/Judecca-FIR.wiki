[日本語](Home) · [English](Home-en) · **한국어**

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-light.svg" />
    <img alt="Judecca FIR" src="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" width="320" />
  </picture>
</p>

# Judecca FIR Wiki에 오신 것을 환영합니다 (`v1.4.12`)

**Judecca FIR**는 MIT 라이선스로 배포되는 **Rust 0% 셀프 호스팅 시스템 프로그래밍 언어**입니다(`--forge-seed` 없는 공식 단독 릴리스 바이너리는 공개 재현 검증을 위해 모든 사용자에게 100% 비트 동일, 20개 `.jud` 모듈 / `865`개 함수, `B1 == B2` SHA-256 `c30028a786b355e549845e0aa77d75e8f5044498a561d621324ec8469b93e0b6`, `libc.so.6` 단일 의존성, **컴파일러 코어 LLVM 미사용** — 여기에 선택적으로 `--forge-seed` 구조 고유 비공개 컴파일러 단조를 지원하며 해당 시드에서도 `B1 == B2`를 검증합니다). *(네이티브 Linux `--fir` 및 `--with-stdlib` 빌드는 코드를 임시 C(`0600`)로 내려보낸 뒤 시스템 `cc`로 컴파일합니다.)*

상호 변환 가능한 5가지 표층 문법, 256-bit `--seed` 기반 맞춤화 및 `--forge-seed` 비공개 컴파일러 단조(**Personal Forge**), **3단계 정직한 보안 아키텍처**(**Tier 1 오프라인 강화 Poly-VM v4 + MBA v2 · Tier 2 내장 키 제로 `FIR3` / 워터마크 임시 스트리밍 V5(`FBN5` Poly-VM PIC / `FWM5` X25519 WASM, `firl-trace-watermark`) · Tier 3 네이티브·WASM `--fir-enclave` RPC + 오프라인/Discord 2FA**), 런타임 검증이 완료된 **Linux x86-64** 및 **WebAssembly 1.0** 타깃(Windows x86-64, Linux ARM64, macOS ARM64용 실험적/스텁 컨테이너 출력 포함, `--allow-experimental-stub` 필요), 내장 **네이티브 컴파일러 스튜디오(`judeccaFIR gui`)** 및 **대화형 터미널 마법사(`judeccaFIR`)**, **패키지 매니저(`styx`)**, 그리고 네이티브 표준 라이브러리(동적 FFI · OpenGL 3D · 동적 Vulkan 1.x · 동시성 · JSON · HTTPS · 60 FPS GUI)를 바이너리 하나에 담았습니다.

> [!NOTE]
> **이름의 의미**
> - **JUDECCA (`IX`, `.j9`)**: 단테의 『신곡』 지옥편 제9권(가장 깊은 최하층)에서 유래했습니다. *Malbolge*의 영감이 된 *Malebolge* 바로 아래층입니다.
> - **FIR**: 공식 명칭은 **Forge-Isolated Release**, 비공식 명칭은 **F\*ck Illegal Reversers**입니다.

> [!TIP]
> **`v1.4.12` 주요 업데이트 (`--forge-seed` 사용자별 구조 고유 컴파일러)**: (1) `--forge-seed` 없이 빌드한 공식 릴리스 바이너리는 공개 SHA-256 재현 검증을 위해 **100% 비트 동일(`B1 == B2`)** 상태를 유지합니다. (2) `judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed <64-hex|auto> [--key-out <path>]`로 나만의 비공개 컴파일러를 단조하면 컴파일 시점 구조 프로파일이 `my_judeccaFIR`에 직접 구워지며(**해당 시드에서도 `B1 == B2` 고정점 재현성을 검증**): **4종 전단사 VM 스택 인코딩 패밀리**(`F0` 순수 아핀, `F1` 비트 회전 아핀, `F2` XOR 샌드위치 아핀, `F3` 바이트 스왑 XOR 아핀), **4종 바이트코드 스트림 복호화 수식**(`F0`–`F3`, 컴파일러 고유 승수/회전), **4종 MBA 대수 항등식 패밀리**(`F0`–`F3`), **4종 `g_fir_ok_seal` 유도 수식**(`F0`–`F3`) + **6종 직접 시스템콜 안티디버그 검사 순열**(`P0`–`P5`), **3종 WASM 상수 분할 패밀리**(`F0` XOR, `F1` ADD/SUB, `F2` 혼합 XOR+ADD), 그리고 **`.j9` / `forge-bind` 내장 컴파일러 도메인 바인딩**(`my_judeccaFIR`로 봉인한 `.j9`는 `.j9`와 `--seed`가 모두 유출돼도 `my_judeccaFIR`에서만 해제되고 공식 `judeccaFIR`나 다른 단조 컴파일러에서는 조용히 디코이 실행; `--standard-domain`으로 옵트아웃)이 적용됩니다. (3) `--version`은 비비밀 공개 Forge 지문(`judeccaFIR 1.4.12 (forge=<8-hex>, enc=F<n>, ks=F<n>, mba=F<n>, guard=P<n>)`)을 출력하며, `--forge-seed auto`는 기본으로 `--key-out <path>`(`0600`)가 필수입니다(`--print-key-unsafe` 옵트인). *정직한 보안·운영 안내:* 단조한 `my_judeccaFIR`는 구조 상수를 내장하므로 **비공개 빌드 도구**로 관리하고 배포하지 마세요. 구조 고유 컴파일러 단조는 공개 소스 기반 도구를 무력화하고 단일 바이너리 역공학 비용을 높이지만, 전담 블랙박스 동적 분석 앞에서 로컬 오프라인 바이너리를 수학적으로 해독 불가하게 만들지는 않습니다 — 위협 모델에 따라 Tier 2 V5(VM + 고객별 워터마크)와 Tier 3(`--fir-enclave`)를 함께 사용하세요. 자세한 내용은 [Personal Forge (FIRF1)](Personal-Forge-ko)와 [3티어 보안, 스트리밍 V5 & 엔클레이브](FIR2-Shield-and-Server-Lease-ko)를 참고하세요.
>
> **`v1.4.11` 업데이트 (Poly-VM v4 · 워터마크 스트리밍 V5 · `firl-trace-watermark` · 엔클레이브 계정 속도 제한 · 기본 안전 `--key-out` 및 2FA PIN v3)**: (1) **Tier 1 Poly-VM v4**가 직접 인라인 x86-64 시스템콜(`syscall`/`getenv`/`prctl`/`setrlimit`에 대한 `LD_PRELOAD` libc 후킹 무력화), 동형 아핀 스택 인코딩 `E(v) = (v * A + B) mod 2^64`(`PUSH_U64`/`EQ`/`ADD`/`SUB` 중 상수 평문 미노출), 고속 암호화 `.rodata` 스트림 복호화(`15×` → `~4–6×` 속도 복원)를 도입했습니다. (2) **Tier 2 네이티브 스트리밍 V5 (`FBN5` `.firbin`)**는 평문 x86-64 대신 독립형 PIC **Poly-VM v4** 바이너리를 스트리밍하고 러너가 직접 인라인 시스템콜(`mmap`/`mprotect`/`munmap` + 안티디버그)을 쓰며, `firl-serve`가 고객 스트림마다 **실시간 개별 워터마크**(`wm_bc_mask` 바이트코드 재마스킹 + 분할 상수 셰어)를 각인합니다. (3) **웹 WASM V5 (`FWM5` `.firwasm`)**는 `loader.js` + `firl-web-serve` 간 **임시 X25519 키 교환**으로 합의해 HTTP `/lease` JSON 응답에 `session_key`를 절대 포함하지 않으며(저장된 HAR/프록시 로그 오프라인 복호화 불가), WASM 상수를 분할·난독화하고 서버 RAM에서 `.wasm`에 **사용자별 실시간 10바이트 SLEB128 분할 상수 워터마크**를 각인합니다. (4) **`firl-trace-watermark`**가 유출된 네이티브 RAM 덤프나 `.wasm`에서 워터마크를 추출해 유출 고객 토큰 또는 `user_id`를 특정해 즉시 철회할 수 있게 합니다. (5) **Tier 3 엔클레이브 계정별 속도 제한**(`firl-serve`/`firl-web-serve`의 토큰·`user_id`별 RPC 속도 제한 + 고속 열거 이상 탐지 알림)과 **기본 안전 `--key-out <path>` (`0600`)**(`--external-key` 및 자동 생성 `--fir-enclave` 키는 `--print-key-unsafe` 미지정 시 `--key-out` 기본 필수)을 적용했습니다. (6) **2FA PIN v3**로 키릴/그리스 유사 문자 정규화, 확장 날짜(영문 월 이름·한글/CJK 날짜·2자리 연도·`2kYY`), 한글 두벌식 자모 키보드 워크, 역순+리트스피크 탐지를 추가하고 무작위 강력 8자 PIN 오탐 **`0 / 10,000`**을 달성했습니다. *정직한 한계:* 로컬 RAM 실행 코드는 맞춤형 커널/`ptrace`/브라우저 도구를 쓰는 인가된 사용자가 여전히 덤프할 수 있습니다(워터마크는 유출 귀속을, Poly-VM v4는 덤프 후 역공학 비용 상승을 제공하며, 비밀 로직이 클라이언트 RAM에 절대 들어가면 안 될 때는 `--fir-enclave`를 사용하세요).

## 컴파일 및 보호 파이프라인

```mermaid
flowchart LR
    S["소스 (.jds / .jjs / .jai / .jud / .j9)"] --> F["Personal Forge & forge-bind"]
    F --> T["2FA 게이트 (오프라인 TOTP / Discord)"]
    T --> SH["3티어 보안 (Poly-VM v4 · Stream V5 · Enclave)"]
    SH --> OUT["검증 완료: Linux x64 · WASM32<br/>실험적 스텁: PE64 · ARM64 Linux/macOS"]
```

## `v1.4.12` 한눈에 보기

| 기능 | 실행 명령 | 특징 |
|---|---|---|
| **네이티브 스튜디오 GUI** | `./judeccaFIR gui` | 브라우저 불필요 · `libc.so.6` 단일 링크(`dlopen` X11 + Cairo/PangoCairo), 코드 에디터, 타깃 선택, 실시간 2FA 승인, 오프라인 OTP/QR, 타일링 WM 반응형 지원 |
| **대화형 마법사** | `./judeccaFIR` | TTY에서 인자 없이 자동 실행(비-TTY에서는 `Usage:` 출력), KO/EN/JA 자동 감지(`L` 전환), 파일 선택기, 보호 프리셋, `forge-bind` & 2FA 설정 |
| **CLI 도움말** | `./judeccaFIR --help` | 전체 명령어 및 옵션 안내 출력 (`-h` / `help` 지원) |
| **타깃** | `--target <이름>` | 검증 완료: `linux-x86_64`, `wasm32` · 실험적/스텁 (`--allow-experimental-stub` 필요): `windows-x86_64`, `aarch64-linux`, `aarch64-macos` |

## 시작하기 (입문 경로 — Rust 불필요)

1. **[시작하기 (Getting Started)](Getting-Started-ko)** — `v1.4.12` `judeccaFIR` 바이너리를 내려받고 60초 만에 첫 프로그램을 실행합니다.
2. **[네이티브 스튜디오 & 대화형 마법사](Native-Studio-and-Wizard-ko)** — `judeccaFIR gui`(4개 탭, 단축키, 오프라인 QR/TOTP, 타일링 WM 지원)와 `judeccaFIR` 터미널 마법사 사용법.
3. **[튜토리얼: 기초부터 게임 개발까지](Tutorials-Zero-to-Game-ko)** — 5줄짜리 계산기부터 25줄짜리 움직이는 GUI 앱까지 복사·붙여넣기로 따라 하는 4가지 튜토리얼.
4. **[JDS 언어 레퍼런스](JDS-Language-Reference-ko)** — `.jds` 문법, 타입, 반복문, 구조체, 예약어 핵심 치트시트.
5. **[문제 해결 및 FAQ](Troubleshooting-and-FAQ-ko)** — 자주 겪는 컴파일러 오류(`E1001`, `E2001`, `exit 5`)와 스튜디오/마법사 Q&A.

## 심화 가이드

6. **[5계층 문법 가이드](5-Tier-Syntax-ko)** — `.jds`, `.jai`, `.jud`, `.j9`, Ghost 스텔스 문법 및 무손실 트랜스파일.
7. **[Personal Forge (FIRF1)](Personal-Forge-ko)** — `--forge-seed` 구조 고유 비공개 컴파일러 단조(`B1 == B2`, `F0`–`F3`, `P0`–`P5`, WASM `F0`–`F2`, 컴파일러 도메인 `.j9` 바인딩), 시드별 256-bit 맞춤화, 이중 계층 `.j9` 봉인(HMAC-SHA256 논스, `build`/`run` 자동 해제 및 무음 디코이 폴백), 그리고 `--forge-state`.
8. **[3티어 보안, 스트리밍 V5 & 엔클레이브](FIR2-Shield-and-Server-Lease-ko)** — Tier 1 강화 Poly-VM v4 + MBA v2(`--fir`), Tier 2 키 제로 `FIR3` / 워터마크 스트리밍 V5(`FBN5` Poly-VM PIC / `FWM5` X25519 WASM, `firl-trace-watermark`), Tier 3 네이티브·WASM `--fir-enclave`(`0600` `.firsrv` 샌드박스, 계정별 RPC 속도 제한), `forge-bind`, 오프라인/Discord 2FA(PIN v3), 정직한 위협 모델.
9. **[표준 라이브러리: f64, FS, 소켓, GUI](Stdlib-f64-and-GUI-ko)** — 순수 `.jds` 60 FPS GUI(`examples/galaga.jds`, 직접 작성한 C 없음), `f64` 수학 연산, 파일 I/O, TCP 네트워킹.
10. **[동시성, JSON 및 HTTP/HTTPS (TLS)](Concurrency-JSON-and-HTTP-ko)** — 멀티스레딩, 원자적 연산, 뮤텍스, 유계 MPMC 채널, `.jds` 문자열 리터럴 & JSON, `dlopen(libssl)` 기반 HTTPS.
11. **[동적 FFI, OpenGL GPU 3D 및 네이티브 Vulkan 1.x](FFI-OpenGL-and-Vulkan-ko)** — 제로 정적 링크 아키텍처, Rust 스타일 동적 FFI(`ffi_*`), C 헤더 자동 `bindgen`, OpenGL 3D(`gl3d_*`), 동적 Vulkan 1.x(`vk_*` & `vk3d_*`).
12. **[WebAssembly 1.0 (`--target wasm32`) 및 `.jjs` 웹 프론트엔드](WebAssembly-and-JJS-ko)** — Zero-LLVM / Zero-Emscripten `.wasm` 바이너리 에미터(약 455 B~955 B), JS 친화적 `.jjs` 문법, `--web-out <dir>` 번들러, 233 B 디코이 전용 `app.wasm` + 서버 호스팅 `FWM5` X25519 `.firwasm` 스트리밍 V5 및 실시간 워터마크(`--fir-shield`) & `--target wasm32 --fir-enclave` `POST /rpc`(브라우저 내 비밀 로직 `0 B`).
13. **[패키지 매니저 (`styx`)](Package-Manager-ko)** — `judeccaFIR styx`(호환 별칭 `pkg`), `judecca.toml` / `judecca.lock`, 로컬 및 Git 의존성 관리, `E5001` / `E5002` 보안 검증.
14. **[도구, IDE 및 셀프 호스팅](Tools-and-IDE-ko)** — 네이티브 스튜디오, 대화형 마법사, 내장 LSP 3.17 서버(`judeccaFIR lsp`), `bindgen`, `firl-keygen`, `firl-trace-watermark`, VS Code 확장, Rust 0% `v1.4.12` 자가 재빌드 및 `--forge-seed` 비공개 컴파일러 단조(`B1 == B2` 고정점).
