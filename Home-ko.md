[日本語](Home) · [English](Home-en) · **한국어**

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-light.svg" />
    <img alt="Judecca FIR" src="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" width="320" />
  </picture>
</p>

# Judecca FIR Wiki에 오신 것을 환영합니다 (`v1.4.2`)

**Judecca FIR**는 MIT 라이선스로 배포되는 **Rust 0% 셀프 호스팅 시스템 프로그래밍 언어**입니다(단독 바이너리, 20개 `.jud` 모듈 / `865`개 함수, `B1 == B2` SHA-256 `31f3e6845e454bd3f3615d696973e9acd08f27b8d67b89932e952e2eb25e3c29`, `libc.so.6` 단일 의존성, **LLVM 불필요**).

상호 변환 가능한 5가지 표층 문법, 빌더별 암호학적 개인화(**Personal Forge**), 경량 실행 파일 보호(**FIR2 Shield + `FIRL:` 2-of-2 서버 리스 + 오프라인/Discord 2FA**), **5대 타깃 직접 크로스 컴파일**(Linux/Windows x86-64 · ARM64 Linux/macOS · WebAssembly 1.0), 내장 **네이티브 컴파일러 스튜디오(`judeccaFIR gui`)** 및 **대화형 터미널 마법사(`judeccaFIR`)**, **패키지 매니저(`styx`)**, 그리고 네이티브 표준 라이브러리(동적 FFI · OpenGL 3D · 동적 Vulkan 1.x · 동시성 · JSON · HTTPS · 60 FPS GUI)를 바이너리 하나에 담았습니다.

> [!NOTE]
> **이름의 의미**
> - **JUDECCA (`IX`, `.j9`)**: 단테의 『신곡』 지옥편 제9권(가장 깊은 최하층)에서 유래했습니다. *Malbolge*의 영감이 된 *Malebolge* 바로 아래층입니다.
> - **FIR**: 공식 명칭은 **Forge-Isolated Release**, 비공식 명칭은 **F\*ck Illegal Reversers**입니다.

> [!TIP]
> **`v1.4.0` 주요 업데이트**: **Vulkan 3D(`vk3d_*`) 및 OpenGL 3D(`gl3d_*`) 완전 동등 API**(스왑체인 리사이즈, Wavefront `.obj` 메시, PNG/JPEG `dlopen` 텍스처, 하늘·안개·조명·블렌딩·와이어프레임·컬링, HUD 텍스트·스프라이트), **WASM Canvas 2D 신규 4종 호스트콜**(`web_circle`, `web_line`, `web_tri`, `web_alpha`), 그리고 **네이티브 스튜디오 보안 강화**(로컬 GUI 버튼 전용 2FA 승인, Host/Origin/Content-Type 검증, 환경 변수 전용 비밀 전달)가 적용되었습니다. 자세한 내용은 [동적 FFI, OpenGL 3D 및 Vulkan](FFI-OpenGL-and-Vulkan-ko)과 [네이티브 스튜디오 & 대화형 마법사](Native-Studio-and-Wizard-ko)를 참고하세요.

## 컴파일 및 보호 파이프라인

```mermaid
flowchart LR
    S["소스 (.jds / .jjs / .jai / .jud / .j9)"] --> F["Personal Forge & forge-bind"]
    F --> T["2FA 게이트 (오프라인 TOTP / Discord)"]
    T --> SH["FIR2 Shield & FIRL: 서버 리스"]
    SH --> OUT["5대 타깃 출력: Linux x64 · Windows .exe · ARM64 Linux · ARM64 macOS · WASM"]
```

## `v1.4.2` 한눈에 보기

| 기능 | 실행 명령 | 특징 |
|---|---|---|
| **네이티브 스튜디오 GUI** | `./judeccaFIR gui` | 브라우저 불필요 · `libc.so.6` 단일 링크(`dlopen` X11 + Cairo/PangoCairo), 코드 에디터, 5대 타깃 빌드, 실시간 2FA 승인, 오프라인 OTP/QR, 타일링 WM 반응형 지원 |
| **대화형 마법사** | `./judeccaFIR` | TTY에서 인자 없이 자동 실행(비-TTY에서는 `Usage:` 출력), KO/EN/JA 자동 감지(`L` 전환), 파일 선택기, 보호 프리셋, `forge-bind` & 2FA 설정 |
| **CLI 도움말** | `./judeccaFIR --help` | 전체 명령어 및 옵션 안내 출력 (`-h` / `help` 지원) |
| **5대 타깃 크로스 컴파일** | `--target <이름>` | `linux-x86_64`, `windows-x86_64`, `aarch64-linux`, `aarch64-macos`, `wasm32` |

## 시작하기 (입문 경로 — Rust 불필요)

1. **[시작하기 (Getting Started)](Getting-Started-ko)** — `v1.4.2` `judeccaFIR` 바이너리를 내려받고 60초 만에 첫 프로그램을 실행합니다.
2. **[네이티브 스튜디오 & 대화형 마법사](Native-Studio-and-Wizard-ko)** — `judeccaFIR gui`(4개 탭, 단축키, 오프라인 QR/TOTP, 타일링 WM 지원)와 `judeccaFIR` 터미널 마법사 사용법.
3. **[튜토리얼: 기초부터 게임 개발까지](Tutorials-Zero-to-Game-ko)** — 5줄짜리 계산기부터 25줄짜리 움직이는 GUI 앱까지 복사·붙여넣기로 따라 하는 4가지 튜토리얼.
4. **[JDS 언어 레퍼런스](JDS-Language-Reference-ko)** — `.jds` 문법, 타입, 반복문, 구조체, 예약어 핵심 치트시트.
5. **[문제 해결 및 FAQ](Troubleshooting-and-FAQ-ko)** — 자주 겪는 컴파일러 오류(`E1001`, `E2001`, `exit 5`)와 스튜디오/마법사 Q&A.

## 심화 가이드

6. **[5계층 문법 가이드](5-Tier-Syntax-ko)** — `.jds`, `.jai`, `.jud`, `.j9`, Ghost 스텔스 문법 및 무손실 트랜스파일.
7. **[Personal Forge (FIRF1)](Personal-Forge-ko)** — 사용자별 256비트 컴파일러 식별자, 무음 디코이 폴백이 적용된 이중 계층 `.j9` 봉인, 그리고 `--forge-state`.
8. **[FIR2 Shield 및 서버 리스](FIR2-Shield-and-Server-Lease-ko)** — 5대 타깃 Speck128 보호 바이너리 빌드, `firl-serve` 2-of-2 리스, `forge-bind`, 오프라인/Discord 2FA(스튜디오 실시간 승인 및 QR/TOTP 검증 포함), `--shield=max|stealth`, `poly-vm`, 정직한 위협 모델.
9. **[표준 라이브러리: f64, FS, 소켓, GUI](Stdlib-f64-and-GUI-ko)** — 순수 `.jds` 60 FPS GUI(`examples/galaga.jds`, C 코드 0줄), `f64` 수학 연산, 파일 I/O, TCP 네트워킹.
10. **[동시성, JSON 및 HTTP/HTTPS (TLS)](Concurrency-JSON-and-HTTP-ko)** — 멀티스레딩, 원자적 연산, 뮤텍스, 유계 MPMC 채널, `.jds` 문자열 리터럴 & JSON, `dlopen(libssl)` 기반 HTTPS.
11. **[동적 FFI, OpenGL GPU 3D 및 네이티브 Vulkan 1.x](FFI-OpenGL-and-Vulkan-ko)** — 제로 정적 링크 아키텍처, Rust 스타일 동적 FFI(`ffi_*`), C 헤더 자동 `bindgen`, OpenGL 3D(`gl3d_*`), 동적 Vulkan 1.x(`vk_*` & `vk3d_*`).
12. **[WebAssembly 1.0 (`--target wasm32`) 및 `.jjs` 웹 프론트엔드](WebAssembly-and-JJS-ko)** — Zero-LLVM / Zero-Emscripten `.wasm` 바이너리 에미터(약 455 B~955 B), JS 친화적 `.jjs` 문법, `--web-out <dir>` 번들러, Personal Forge 및 무음 도메인 디코이 게이트.
13. **[패키지 매니저 (`styx`)](Package-Manager-ko)** — `judeccaFIR styx`(호환 별칭 `pkg`), `judecca.toml` / `judecca.lock`, 로컬 및 Git 의존성 관리, `E5001` / `E5002` 보안 검증.
14. **[도구, IDE 및 셀프 호스팅](Tools-and-IDE-ko)** — 네이티브 스튜디오, 대화형 마법사, 내장 LSP 3.17 서버(`judeccaFIR lsp`), `bindgen`, VS Code 확장, Rust 0% `v1.4.2` 자가 재빌드(`B1 == B2` 고정점).
