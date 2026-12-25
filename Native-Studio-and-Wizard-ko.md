[日本語](Native-Studio-and-Wizard-ja) · [English](Native-Studio-and-Wizard) · **한국어**

# 네이티브 컴파일러 스튜디오 & 대화형 마법사 (`v1.6.0`)

`v1.3.3`~`v1.4.0`부터 `judeccaFIR` 단일 바이너리 안에 **네이티브 데스크톱 컴파일러 스튜디오(`judeccaFIR gui`)**와 **입문자용 대화형 터미널 마법사(`judeccaFIR`)**가 기본 내장됩니다. 브라우저도 필요 없고, GUI 라이브러리 정적 링크도 없습니다(`ldd judeccaFIR`는 여전히 `libc.so.6` 하나에만 의존합니다).

> [!TIP]
> Judecca FIR가 처음이라면 터미널에서 인자 없이 `./judeccaFIR`를 실행해 대화형 마법사를 시작하거나, `./judeccaFIR gui`로 코드 에디터·5대 타깃 크로스 컴파일·오프라인 OTP/QR 도구가 통합된 네이티브 스튜디오를 바로 열어 보세요.

---

## 구조 및 작업 흐름

```mermaid
flowchart LR
    A["judeccaFIR 단일 바이너리 (libc.so.6만 링크)"] --> B["judeccaFIR gui (네이티브 OS 창)"]
    A --> C["judeccaFIR gui --web (헤드리스 로컬호스트)"]
    A --> D["judeccaFIR / wizard (대화형 TTY 마법사)"]
    B --> E["런타임 dlopen: X11 + Cairo / PangoCairo (비트맵 폴백)"]
    B --> F["01 Workspace · 02 Templates · 03 2FA · 04 OTP & QR"]
    F --> G["5대 타깃: Linux x64 · Windows .exe · ARM64 Linux · ARM64 macOS · WASM"]
```

---

## 1. 내장 네이티브 컴파일러 스튜디오 (`judeccaFIR gui`)

```bash
# 네이티브 데스크톱 컴파일러 스튜디오 열기
./judeccaFIR gui

# 초기 창 크기 지정 (플로팅/타일링 WM 모두 지원)
./judeccaFIR gui --size 1200x760

# 디스플레이가 없는 헤드리스 서버용 로컬호스트 웹 모드
./judeccaFIR gui --web --port 19455
```

### 제로 정적 GUI 링크
- 컴파일 시점에 `judeccaFIR`가 정적 링크하는 라이브러리는 **`libc.so.6`뿐**입니다.
- 실행 시 `judeccaFIR gui`가 `libX11.so.6`과 Cairo/PangoCairo를 `dlopen`으로 동적 로드해 선명한 안티앨리어싱 UI와 **한국어 / 영어 / 일본어** 글꼴(`IBM Plex Sans KR` / `Noto Sans CJK` / `JetBrains Mono`)을 렌더링합니다.
- 최소 구성 리눅스 환경에 Cairo/PangoCairo가 없으면 내장 8×8 비트맵 렌더러로 자동 폴백해 안정적으로 실행됩니다.
- 그래픽 환경이 없는 서버에서는 `--web` 옵션으로 `127.0.0.1` 전용 컨트롤 센터를 띄울 수 있습니다.

### 타일링 WM 반응형 레이아웃
`ConfigureNotify` 창 크기 변경 이벤트를 실시간으로 처리해 카드 높이, 사이드바 간격, 에디터/콘솔 영역, QR 패널을 동적으로 조정합니다.
- **타일링 WM**(Hyprland, Sway, i3): 절반 분할(`900x1040`)은 물론 4분할 컴팩트 창(`900x520`, `800x480`)에서도 UI 요소가 겹치지 않습니다.
- **플로팅 창**: 기본 `1120x720` 또는 `--size WxH`로 원하는 크기를 지정할 수 있습니다.
- **실시간 언어 전환**: 사이드바에서 재시작 없이 **KO | EN | JA**를 즉시 전환합니다.

### 스튜디오 4개 탭 구성

| 탭 | 주요 기능 |
|---|---|
| **`01 Workspace`** | 폴더 탐색기(`..`, 하위 디렉터리, `+ New File`), 64 KiB 코드 에디터(문법 강조, 자동 들여쓰기, 마우스 클릭 커서 이동, 휠 스크롤), **5대 타깃 크로스 컴파일**(`Linux x64`, `Windows .exe`, `ARM64`, `macOS`, `WASM`), 프리셋 3종 + 세부 보안 토글 5종(`--print-result`, `forge-bind`, `--enc-strings`, `--shield=max`, `--fir`), 출력 경로 편집, 원클릭 `Check` / `Build` / `Run` |
| **`02 Templates`** | 바로 실행해 볼 수 있는 입문 템플릿과 퀵스타트 예제를 클릭 한 번으로 `01 Workspace` 에디터에 불러와 수정·빌드 |
| **`03 2FA`** | `judeccaFIR build --2fa-discord 127.0.0.1:19455`와 연동되는 실시간 2FA 빌드 승인 대기열(원클릭 **승인 / 거부** + 테스트 요청) 및 **Forge 공유 시드 교체기(Seed Rotator)**. `v1.4.5`부터 기본 닫힘(`X-Request-Token` 및 요청별 128비트 `poll_secret` 필수, 아래 참고). |
| **`04 OTP & QR`** | Google Authenticator / Authy / 1Password용 100% 오프라인 **ISO/IEC 18004 QR 코드** 생성, OTP 키 파일 경로·라벨·PIN 편집, **실시간 6자리 TOTP 검증기** |

### 에디터 단축키 (`01 Workspace`)

| 단축키 | 동작 |
|---|---|
| `Ctrl+S` | 현재 열린 파일 저장 |
| `Ctrl+B` | 선택한 타깃과 보안 옵션으로 빌드 |
| `Ctrl+R` | 현재 파일 실행 후 콘솔 패널에 결과 출력 |
| `방향키` / `Home` / `End` / `PgUp` / `PgDn` | 커서 및 화면 이동 |
| 마우스 클릭 / 스크롤 휠 | 클릭 위치로 커서 이동 / 에디터·파일 목록 스크롤 |

<details>
<summary><strong>셸별 실행 예제 (bash &amp; fish) — 네이티브 스튜디오 &amp; 실시간 2FA 승인</strong></summary>

**bash**
```bash
# 1) 원하는 창 크기로 네이티브 스튜디오 실행
./judeccaFIR gui --size 1200x760

# 2) 다른 터미널에서 스튜디오의 03 2FA 탭 승인을 요구하는 빌드 실행
./judeccaFIR build hello.jds --fir --2fa-discord 127.0.0.1:19455 -o hello_approved
```

**fish**
```fish
# 1) 원하는 창 크기로 네이티브 스튜디오 실행
./judeccaFIR gui --size 1200x760

# 2) 스튜디오의 03 2FA 탭 승인을 요구하는 빌드 실행
./judeccaFIR build hello.jds --fir --2fa-discord 127.0.0.1:19455 -o hello_approved
```

</details>

> [!NOTE]
> **2FA 승인 브리지 기본 닫힘 (`v1.4.5`):** 네이티브 `judeccaFIR gui`와 `fir_gui_server`(`--web`)는 기본으로 `POST /request`에 `X-Request-Token`(`JUDECCA_2FA_REQ_TOKEN` 또는 시작 시 생성되는 32자리 16진수 난수 토큰), `GET /poll`에 요청별 128비트 `poll_secret`을 요구합니다. 해제하려면 `--allow-open-requests`를 명시적으로 전달하세요.

---

## 2. 입문자용 대화형 터미널 마법사 (`judeccaFIR` / `judeccaFIR wizard`)

대화형 터미널(TTY)에서 인자 없이 `./judeccaFIR`를 실행하면 번호 선택 방식의 **대화형 터미널 마법사**가 자동으로 열립니다.

> [!NOTE]
> CI 파이프라인, 셸 스크립트, 파이프처럼 TTY가 아닌 환경에서는 마법사가 뜨지 않고 기존처럼 `Usage:` 안내만 깔끔하게 출력하고 종료합니다.

```bash
# TTY에서 인자 없이 실행하면 마법사 자동 시작
./judeccaFIR

# 마법사 명시 실행
./judeccaFIR wizard

# 전체 CLI 도움말 출력 (종료 코드 0)
./judeccaFIR --help
./judeccaFIR -h
./judeccaFIR help
```

### 마법사 주요 기능
- **KO / EN / JA 자동 감지**: 시스템 로캘에 맞춰 언어를 자동 선택하며, 어느 화면에서나 **`L`** 키로 즉시 전환할 수 있습니다.
- **원클릭 퀵스타트**: 예제 `.jds` 파일을 생성하고 몇 초 만에 실행 결과를 확인합니다.
- **폴더 파일 선택기**: 경로를 직접 입력하지 않고 디렉터리를 탐색해 `.jds` / `.jjs` / `.jai` / `.jud` / `.j9` 파일을 선택합니다.
- **보호 프리셋**: 기본 빌드, Tier 1 오프라인 강화(`--fir`, Poly-VM v4 + MBA v2), 최대 강화(`--fir --shield=max --enc-strings`) 중 선택합니다.
- **`forge-bind` & 2FA 안내 설정**: 소스 리터럴 바인딩과 오프라인 TOTP + PIN 2FA 키 초기화를 단계별로 진행합니다.

---

## 3. 타깃 출력 지원 표

네이티브 스튜디오(`01 Workspace`)와 CLI(`--target <이름>`) 모두 리눅스 x86-64 `judeccaFIR` 바이너리 하나로 아래 타깃을 출력합니다(컴파일러 코어 LLVM 미사용, 네이티브 Linux `--fir` / `--with-stdlib` 빌드는 임시 C `0600`을 시스템 `cc`로 컴파일).

| 타깃 옵션 | 출력 형식 | 상태 및 특징 |
|---|---|---|
| `linux-x86_64` | Linux ELF64 | **런타임 검증 완료** 기본 네이티브 타깃 (`--fir` 적용 시 Tier 1 Poly-VM v4 + MBA v2 사용) |
| `windows-x86_64` | Windows PE32+ `.exe` | **실제 실행 가능 크로스 컴파일 (`v1.6.0`)** — `x86_64-w64-mingw32-gcc` / `FIR_CC_WINDOWS` (`--fir --shield=max` 시 Win32 안티디버그 + `FNV-1a` 무결성 포함; 스텁은 `--allow-experimental-stub`) |
| `aarch64-linux` | ARM64 Linux ELF64 | **실제 실행 가능 크로스 컴파일 (`v1.6.0`)** — `aarch64-linux-gnu-gcc` / `FIR_CC_AARCH64` (스텁은 `--allow-experimental-stub`) |
| `aarch64-macos` | Apple Silicon ARM64 Mach-O | **실험적 / 스텁** 컨테이너 출력 (`--allow-experimental-stub` 필요) |
| `wasm32` | WebAssembly 1.0 `.wasm` | **런타임 검증 완료** (약 455 B~955 B 바이너리 또는 `--web-out <dir>` 웹 번들) |

---

## 4. `v1.4.0` 네이티브 스튜디오 보안 강화

`judeccaFIR 1.4.0`는 네이티브 스튜디오(`judeccaFIR gui`)와 로컬 2FA·빌드 실행기를 브라우저 CSRF, DNS 리바인딩, 심볼릭 링크 경합, FD 누수, 비밀 값 노출로부터 보호하도록 전면 강화했습니다.

| 보안 항목 | `v1.4.0` 동작 |
|---|---|
| **로컬 GUI 버튼 전용 2FA 승인** | `03 2FA` 탭의 승인은 로컬 GUI 버튼 클릭으로만 처리되며, HTTP `/approve` 및 `/deny` 엔드포인트는 비활성화되어 항상 **`403 Forbidden`**을 반환합니다. |
| **HTTP 요청 방어** | `Host` 허용 목록(`127.0.0.1` / `localhost`)을 강제하고, 크로스 오리진 `Origin` 및 `Sec-Fetch-Site` 요청을 차단(**`403`**)하며, `Content-Type: application/json`이 아닌 요청은 거부(**`415`**)합니다. |
| **PIN 마스킹 & 환경 변수 전용 비밀 전달** | UI에서 PIN 입력을 마스킹 처리하고, 비밀 값은 자식 프로세스의 `argv`에 절대 넘기지 않고 오직 `JUDECCA_2FA_PIN` / `JUDECCA_FORGE_SEED` 환경 변수로만 전달합니다. |
| **안전한 임시 경로 & 심볼릭 링크 방어** | 비공개 **`0700`** `mkdtemp` 디렉터리 내부에서 **`O_NOFOLLOW`**로 임시·민감 파일을 열어 심볼릭 링크 공격을 차단합니다. |
| **FD 격리 & 프로세스 그룹 타임아웃** | 소켓과 파일 디스크립터에 **`SOCK_CLOEXEC` / `FD_CLOEXEC`**을 적용해 자식 프로세스 상속을 막고, **프로세스 그룹 타임아웃**으로 응답 없는 자식 작업을 확실히 종료합니다. |

---

## 관련 문서

- [시작하기 (Getting Started)](Getting-Started-ko) — `v1.6.0` 다운로드 및 60초 퀵스타트
- [3티어 보안, 스트리밍 V5 & 엔클레이브](FIR2-Shield-and-Server-Lease-ko) — Tier 1 Poly-VM v4 + MBA v2(`--fir`), Tier 2 `--external-key --key-out` / 네이티브 스트리밍 V5(`FBN5`), Tier 3 `--fir-enclave` 상세 가이드
- [도구, IDE 및 셀프 호스팅](Tools-and-IDE-ko) — 내장 LSP 3.17 서버, `bindgen`, VS Code 확장, Rust 0% 자가 재빌드
