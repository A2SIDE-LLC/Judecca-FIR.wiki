[日本語](Home) · [English](Home-en) · **한국어**

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-light.svg" />
    <img alt="Judecca FIR" src="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" width="320" />
  </picture>
</p>

# Judecca FIR Wiki에 오신 것을 환영합니다 (`v1.3.1`)

**Judecca FIR**는 MIT 라이선스로 배포되는 **Rust 0% 셀프 호스팅 시스템 프로그래밍 언어**(`2.2 MB` 단독 바이너리, 20개 `.jud` 모듈 / `860`개 함수, `B1 == B2` 고정점 `31398123...`, `libc.so.6` 단일 의존성, **LLVM 불필요**)입니다. 상호 변환 가능한 5가지 표층 문법, 빌더별 암호학적 개인화(**Personal Forge**), 경량 실행 파일 보호(**FIR2 Shield + `FIRL:` 2-of-2 서버 리스 + `v1.3.0` 옵트인 보호 스위트**, Linux/Windows x86-64 · **ARM64 Linux/macOS** · **WebAssembly 1.0 (`WASM` / `.jjs`)** 5대 타깃 지원), 내장 **패키지 매니저(`styx`, 호환 별칭 `pkg`)**, 그리고 **Rust 스타일 동적 FFI(`ffi_*` & `bindgen`)·OpenGL GPU 3D(`gl3d_*`)·네이티브 동적 Vulkan 1.x(`vk_*` & `vk3d_*`)**·**동시성(멀티스레드·원자적 연산·뮤텍스·MPMC 채널)**·**JSON**·**HTTP/HTTPS (TLS)**·**IEEE-754 `f64`**·**파일시스템 I/O**·**TCP 소켓**·**60 FPS GUI 렌더링**을 지원하는 네이티브 표준 라이브러리를 중심으로 설계되었습니다.

> **이름의 의미**
> - **JUDECCA (`IX`, `.j9`)**: 단테의 『신곡』 지옥편 제9권(가장 깊은 최하층)에서 유래했습니다. *Malbolge*의 영감이 된 *Malebolge* 바로 아래층입니다.
> - **FIR**: 공식 명칭은 **Forge-Isolated Release**. 비공식 명칭은 **F\*ck Illegal Reversers**.

## 시작하기 (입문 경로 — Rust 불필요)

1. **[시작하기 (Getting Started)](Getting-Started-ko)** — `v1.3.1` `judeccaFIR` 바이너리(`2.2 MB`)를 내려받고 30초 만에 첫 프로그램을 실행합니다.
2. **[튜토리얼: 기초부터 게임 개발까지](Tutorials-Zero-to-Game-ko)** — 5줄짜리 계산기부터 25줄짜리 움직이는 GUI 앱까지 복사·붙여넣기로 따라 하는 4가지 튜토리얼.
3. **[JDS 언어 레퍼런스](JDS-Language-Reference-ko)** — `.jds` 문법, 타입, 반복문, 구조체, 예약어 핵심 치트시트.
4. **[문제 해결 및 FAQ](Troubleshooting-and-FAQ-ko)** — 자주 발생하는 컴파일러 오류(`E1001`, `E2001`, `exit 5`)의 즉각적인 해결 방법.

## 심화 가이드

5. **[5계층 문법 가이드](5-Tier-Syntax-ko)** — `.jds`, `.jai`, `.jud`, `.j9`, Ghost 스텔스 문법 및 무손실 트랜스파일.
6. **[Personal Forge (FIRF1)](Personal-Forge-ko)** — 사용자별 256비트 컴파일러 식별자, 무음 디코이 폴백이 적용된 이중 계층 `.j9` 봉인, 그리고 `--forge-state`.
7. **[FIR2 Shield 및 서버 리스](FIR2-Shield-and-Server-Lease-ko)** — Speck128 보호 Linux/Windows x86-64 및 **ARM64 Linux / Apple Silicon macOS** 바이너리 빌드, `firl-serve` 실시간 2-of-2 리스, `v1.3.0` 옵트인 보호 스위트(`forge-bind`, 오프라인/Discord 2FA, `--shield=max|stealth`, `poly-vm`), 그리고 `v1.3.1` 보안 강화(`JUDECCA_2FA_PIN`, 원자적 `--enc-strings`, 진입점 `0xCC` 검사, `O_NOFOLLOW` + `/tmp` 정리).
8. **[표준 라이브러리: f64, FS, 소켓, GUI](Stdlib-f64-and-GUI-ko)** — 순수 `.jds` 60 FPS GUI(`examples/galaga.jds`, C 코드 0줄), `f64` 수학 연산, 파일 I/O, TCP 네트워킹.
9. **[동시성, JSON 및 HTTP/HTTPS (TLS)](Concurrency-JSON-and-HTTP-ko)** — 멀티스레딩, 원자적 연산, 뮤텍스, 유계 MPMC 채널, `.jds` 문자열 리터럴 & JSON, `dlopen(libssl)` 기반 HTTPS.
10. **[동적 FFI, OpenGL GPU 3D 및 네이티브 Vulkan 1.x](FFI-OpenGL-and-Vulkan-ko)** — 제로 정적 링크 아키텍처, Rust 스타일 동적 FFI(`ffi_*`), C 헤더 자동 `bindgen`, 하드웨어 가속 OpenGL 3D(`gl3d_*`), 동적 Vulkan 1.x(`vk_*` & `vk3d_*`).
11. **[WebAssembly 1.0 (`--target wasm32`) 및 `.jjs` 웹 프론트엔드](WebAssembly-and-JJS-ko)** — Zero-LLVM / Zero-Emscripten `.wasm` 바이너리 에미터(약 455 B–955 B), JS 친화적 `.jjs` 문법, `--web-out <dir>` 번들러, Personal Forge 및 무음 도메인 디코이 게이트.
12. **[패키지 매니저 (`styx`)](Package-Manager-ko)** — `judeccaFIR styx` (호환 별칭 `pkg`), `judecca.toml` / `judecca.lock`, 로컬 및 Git 의존성 관리, `E5001` / `E5002` 보안 검증, `mymath` + `myapp` 실습.
13. **[도구, IDE 및 셀프 호스팅](Tools-and-IDE-ko)** — 내장 LSP 3.17 서버(`judeccaFIR lsp`), `judeccaFIR bindgen`, VS Code 확장 프로그램, `check --json`, `fmt`, `init`, 그리고 Rust 0% `v1.3.1` 자가 재빌드(`B1 == B2` 고정점 `31398123...`).
