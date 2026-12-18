[日本語](Home) · [English](Home-en) · **한국어**

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-light.svg" />
    <img alt="Judecca FIR" src="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" width="320" />
  </picture>
</p>

# Judecca FIR Wiki에 오신 것을 환영합니다 (`v1.4.10`)

**Judecca FIR**는 MIT 라이선스로 배포되는 **Rust 0% 셀프 호스팅 시스템 프로그래밍 언어**입니다(재현 검증을 위해 모든 사용자에게 동일한 단독 릴리스 바이너리, 20개 `.jud` 모듈 / `865`개 함수, `B1 == B2` SHA-256 `5467e6275b51acf8326ee69d9e8dcc2b540b9b73dd3e18a2ad6ecc886af4892a`, `libc.so.6` 단일 의존성, **컴파일러 코어 LLVM 미사용**). *(네이티브 Linux `--fir` 및 `--with-stdlib` 빌드는 코드를 임시 C(`0600`)로 내려보낸 뒤 시스템 `cc`로 컴파일합니다.)*

상호 변환 가능한 5가지 표층 문법, 256-bit `--seed` 기반 맞춤화(**Personal Forge**), **3단계 정직한 보안 아키텍처**(**Tier 1 오프라인 강화 Poly-VM v3 + MBA v2 · Tier 2 내장 키 제로 `FIR3` / 임시 서버 스트리밍 V4(`FBN4`/`FWM4`, `K_bin`이 서버 밖으로 나가지 않음) · Tier 3 네이티브·WASM `--fir-enclave` RPC + 오프라인/Discord 2FA**), 런타임 검증이 완료된 **Linux x86-64** 및 **WebAssembly 1.0** 타깃(Windows x86-64, Linux ARM64, macOS ARM64용 실험적/스텁 컨테이너 출력 포함, `--allow-experimental-stub` 필요), 내장 **네이티브 컴파일러 스튜디오(`judeccaFIR gui`)** 및 **대화형 터미널 마법사(`judeccaFIR`)**, **패키지 매니저(`styx`)**, 그리고 네이티브 표준 라이브러리(동적 FFI · OpenGL 3D · 동적 Vulkan 1.x · 동시성 · JSON · HTTPS · 60 FPS GUI)를 바이너리 하나에 담았습니다.

> [!NOTE]
> **이름의 의미**
> - **JUDECCA (`IX`, `.j9`)**: 단테의 『신곡』 지옥편 제9권(가장 깊은 최하층)에서 유래했습니다. *Malbolge*의 영감이 된 *Malebolge* 바로 아래층입니다.
> - **FIR**: 공식 명칭은 **Forge-Isolated Release**, 비공식 명칭은 **F\*ck Illegal Reversers**입니다.

> [!TIP]
> **`v1.4.10` 주요 업데이트 (Poly-VM v3 · 임시 서버 스트리밍 V4 · WASM `--fir-enclave` · `--key-out` · 프록시 총 시간 제한 및 2FA PIN 전면 강화)**: (1) **Poly-VM v3**가 온더플라이 `.rodata` 바이트 복호화로 쓰기 가능한 평문 `_db` 스택 버퍼를 제거하고, 오프셋 결합 비선형 즉시값 + `_ret_ok` 센티넬 가드(자동 트레이스/오라클 탐색·선형 차분 유출 차단)와 비영 `g_fir_ok_seal` + 함수별 인라인 `TracerPid` 검사(1회 쓰기 플래그 0화 차단)를 도입했습니다. (2) **임시 서버 스트리밍 V4 (`K_bin` 서버 외부 미전송)**: 네이티브 `--fir-lease`는 서버 호스팅 서명 `.firbin`(`FBN4`)에서 실행마다 X25519 재암호화 페이로드를 스트리밍(`op=0x03`, `F4`; 정적 `op=0x01`은 `--allow-static-key-lease` 미지정 시 비활성화)하고, WASM `--target wasm32 --fir-shield`는 서버 호스팅 서명 `.firwasm`(`FWM4`, 공개 웹루트에 정적 `payload.enc` 없음)에서 `POST /lease`마다 새 일회용 `session_key` + 재암호화 페이로드를 반환(`Cache-Control: no-store`)합니다. (3) **WASM `--target wasm32 --fir-enclave`**가 디코이 `app.wasm` + RPC `loader.js`로 `firl-web-serve` `POST /rpc`에서 비밀 함수를 실행합니다(**브라우저 내 비밀 로직 0 B**). (4) **`--key-out <path>` (`0600`)**으로 `FIR_EXEC_KEY`/`FIRL_ENCLAVE_KEY_HEX`를 `stderr`/CI 로그 대신 파일에 저장하며, `lease_proxy_example.py`에 엄격한 `3.0 s` wall-clock 데드라인·`MAX_PER_IP = 4`·`:lease`/`:rpc` 스코프 분리를 적용했습니다. (5) **2FA PIN 강화**로 비가시 Unicode `Cf` 차단, 내부 공백/이모지/구분자 제거 재검사, 달력 날짜·Dvorak/교차 행 패턴·브랜드 단어·연속 한글 탐지(정상 한국어 패스프레이즈 통과), 해제 시 전체 정책 적용(`JUDECCA_2FA_ALLOW_LEGACY_PIN=1`로만 우회)을 완료했습니다. *정직한 한계:* 임시 스트리밍되더라도 사용자/브라우저 RAM에서 로컬 실행되는 코드는 인가된 사용자가 `mmap`/`WebAssembly.instantiate`를 후킹해 캡처할 수 있으므로 클라이언트 RAM에 절대 들어가면 안 되는 비밀 로직은 `--fir-enclave`를 사용하세요.
>
> **`v1.4.9` 업데이트 (바이너리별 유도 `FIR_EXEC_KEY` · 서명 `.firsrv` v3 · 전체 `while` 상한 수정 · 웹 증명 도메인 분리 및 2FA 강도 추정기)**: (1) `--fir --external-key`가 마스터 키 자체가 아니라 바이너리별 유도 키 `FIR_EXEC_KEY` = `K_ext = HMAC-SHA256(key, "JUDECCA-EXT-KEY-V3\0" || bin_id)`를 출력·요구합니다. (2) 구형 `.firsrv` v1을 제거하고 `HMAC-SHA256` 서명 `.firsrv` v3(`--enclave-sign-key-hex` / `FIRL_ENCLAVE_KEY_HEX`)를 도입했으며(미서명 v2는 `--allow-unsigned-enclave` 미지정 시 기본 거부), `--allow-fn <id>`는 `FIR_ENCLAVE_FLAG_PUBLIC` 공개 내보내기와의 교집합으로만 좁히는 서버 측 허용 목록(비공개 함수 확장 불가)임을 명확히 했습니다. (3) `max <N>`이 없는 모든 `.jds` `while` 반복문(`word u8`과 `word u64` 모두)을 `1,000,000,000` 상한 + 조기 `:break;`로 수정했습니다. (4) `firl-web-serve`가 `POST /rpc`(`"JUDECCA-WEB-RPC-V3\0"`)와 `/lease`(`"JUDECCA-WEB-LEASE-V3\0"`) 증명 도메인을 분리했고, `lease_proxy_example.py`가 IP별 동시 연결 상한을 갖춘 `ThreadingHTTPServer`를 사용합니다. (5) Unicode 정규화·앞뒤 공백/제어 문자 차단·키보드 패턴 및 `Word+Year`/`Word+digits` 탐지·유효 엔트로피 하한(`≥ 40`비트) 기반 2FA PIN 검사와, 기존 8자 미만 OTP 키 파일 기본 거부(`JUDECCA_2FA_ALLOW_LEGACY_PIN=1`로만 마이그레이션 허용)를 적용했습니다. *(`v1.4.8`: `bin_id` 토큰 ACL, `.firsrv` v2 `FIR_ENCLAVE_FLAG_PUBLIC`, `word u64` `while` 수정, 프록시 `Origin`/`bin_id` 검증; `v1.4.7`: Tier 1 Poly-VM + MBA v2(`5.7×`), Tier 2 키 제로 `FIR3` / X25519 리스 V3 / 233 B 디코이 WASM `JWE3`, Tier 3 `--fir-enclave` RPC.)* 전체 구조와 정직한 위협 모델은 [3티어 보안, 스트리밍 V4 & 엔클레이브](FIR2-Shield-and-Server-Lease-ko)를 참고하세요.

## 컴파일 및 보호 파이프라인

```mermaid
flowchart LR
    S["소스 (.jds / .jjs / .jai / .jud / .j9)"] --> F["Personal Forge & forge-bind"]
    F --> T["2FA 게이트 (오프라인 TOTP / Discord)"]
    T --> SH["3티어 보안 (Poly-VM v3 · Stream V4 · Enclave)"]
    SH --> OUT["검증 완료: Linux x64 · WASM32<br/>실험적 스텁: PE64 · ARM64 Linux/macOS"]
```

## `v1.4.10` 한눈에 보기

| 기능 | 실행 명령 | 특징 |
|---|---|---|
| **네이티브 스튜디오 GUI** | `./judeccaFIR gui` | 브라우저 불필요 · `libc.so.6` 단일 링크(`dlopen` X11 + Cairo/PangoCairo), 코드 에디터, 타깃 선택, 실시간 2FA 승인, 오프라인 OTP/QR, 타일링 WM 반응형 지원 |
| **대화형 마법사** | `./judeccaFIR` | TTY에서 인자 없이 자동 실행(비-TTY에서는 `Usage:` 출력), KO/EN/JA 자동 감지(`L` 전환), 파일 선택기, 보호 프리셋, `forge-bind` & 2FA 설정 |
| **CLI 도움말** | `./judeccaFIR --help` | 전체 명령어 및 옵션 안내 출력 (`-h` / `help` 지원) |
| **타깃** | `--target <이름>` | 검증 완료: `linux-x86_64`, `wasm32` · 실험적/스텁 (`--allow-experimental-stub` 필요): `windows-x86_64`, `aarch64-linux`, `aarch64-macos` |

## 시작하기 (입문 경로 — Rust 불필요)

1. **[시작하기 (Getting Started)](Getting-Started-ko)** — `v1.4.10` `judeccaFIR` 바이너리를 내려받고 60초 만에 첫 프로그램을 실행합니다.
2. **[네이티브 스튜디오 & 대화형 마법사](Native-Studio-and-Wizard-ko)** — `judeccaFIR gui`(4개 탭, 단축키, 오프라인 QR/TOTP, 타일링 WM 지원)와 `judeccaFIR` 터미널 마법사 사용법.
3. **[튜토리얼: 기초부터 게임 개발까지](Tutorials-Zero-to-Game-ko)** — 5줄짜리 계산기부터 25줄짜리 움직이는 GUI 앱까지 복사·붙여넣기로 따라 하는 4가지 튜토리얼.
4. **[JDS 언어 레퍼런스](JDS-Language-Reference-ko)** — `.jds` 문법, 타입, 반복문, 구조체, 예약어 핵심 치트시트.
5. **[문제 해결 및 FAQ](Troubleshooting-and-FAQ-ko)** — 자주 겪는 컴파일러 오류(`E1001`, `E2001`, `exit 5`)와 스튜디오/마법사 Q&A.

## 심화 가이드

6. **[5계층 문법 가이드](5-Tier-Syntax-ko)** — `.jds`, `.jai`, `.jud`, `.j9`, Ghost 스텔스 문법 및 무손실 트랜스파일.
7. **[Personal Forge (FIRF1)](Personal-Forge-ko)** — 시드별 256-bit 맞춤화, 이중 계층 `.j9` 봉인(HMAC-SHA256 논스, `build`/`run` 자동 해제 및 무음 디코이 폴백), 그리고 `--forge-state`.
8. **[3티어 보안, 스트리밍 V4 & 엔클레이브](FIR2-Shield-and-Server-Lease-ko)** — Tier 1 강화 Poly-VM v3 + MBA v2(`--fir`), Tier 2 키 제로 `FIR3` / 임시 서버 스트리밍 V4(`FBN4`/`FWM4`, `K_bin` 서버 전용), Tier 3 네이티브·WASM `--fir-enclave`(`0600` `.firsrv` 샌드박스), `forge-bind`, 오프라인/Discord 2FA, 정직한 위협 모델.
9. **[표준 라이브러리: f64, FS, 소켓, GUI](Stdlib-f64-and-GUI-ko)** — 순수 `.jds` 60 FPS GUI(`examples/galaga.jds`, 직접 작성한 C 없음), `f64` 수학 연산, 파일 I/O, TCP 네트워킹.
10. **[동시성, JSON 및 HTTP/HTTPS (TLS)](Concurrency-JSON-and-HTTP-ko)** — 멀티스레딩, 원자적 연산, 뮤텍스, 유계 MPMC 채널, `.jds` 문자열 리터럴 & JSON, `dlopen(libssl)` 기반 HTTPS.
11. **[동적 FFI, OpenGL GPU 3D 및 네이티브 Vulkan 1.x](FFI-OpenGL-and-Vulkan-ko)** — 제로 정적 링크 아키텍처, Rust 스타일 동적 FFI(`ffi_*`), C 헤더 자동 `bindgen`, OpenGL 3D(`gl3d_*`), 동적 Vulkan 1.x(`vk_*` & `vk3d_*`).
12. **[WebAssembly 1.0 (`--target wasm32`) 및 `.jjs` 웹 프론트엔드](WebAssembly-and-JJS-ko)** — Zero-LLVM / Zero-Emscripten `.wasm` 바이너리 에미터(약 455 B~955 B), JS 친화적 `.jjs` 문법, `--web-out <dir>` 번들러, 233 B 디코이 전용 `app.wasm` + 서버 호스팅 `FWM4` `.firwasm` 스트리밍 V4(`--fir-shield`) & `--target wasm32 --fir-enclave` `POST /rpc`(브라우저 내 비밀 로직 `0 B`).
13. **[패키지 매니저 (`styx`)](Package-Manager-ko)** — `judeccaFIR styx`(호환 별칭 `pkg`), `judecca.toml` / `judecca.lock`, 로컬 및 Git 의존성 관리, `E5001` / `E5002` 보안 검증.
14. **[도구, IDE 및 셀프 호스팅](Tools-and-IDE-ko)** — 네이티브 스튜디오, 대화형 마법사, 내장 LSP 3.17 서버(`judeccaFIR lsp`), `bindgen`, `firl-keygen`, VS Code 확장, Rust 0% `v1.4.10` 자가 재빌드(`B1 == B2` 고정점).
