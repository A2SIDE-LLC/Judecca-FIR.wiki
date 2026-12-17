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

### `--fir --fir-key`로 빌드한 바이너리가 종료 코드 `5`로 즉시 종료됨
- **원인:** 실행 파일이 2-of-2 `FIRL:` 서버 리스에 바인딩되어 있으며 `FIR_LEASE`가 누락되었거나 변조·만료되었습니다.
- **해결:** 일치하는 `fir.key`로 새 리스 토큰을 발급해 실행하세요.
  ```bash
  FIR_LEASE=$(judecca fir-lease --fir-key fir.key --ttl 300) ./your_app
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
**Personal Forge (`FIRF1`)**가 `.j9` 페이로드를 특정 256-bit 시드에 묶기 때문입니다. 팀이나 CI에서 동일한 봉인 해제·빌드 환경을 공유하려면 64자리 16진 시드를 `.fir_forge.key`에 저장해 `./judeccaFIR forge-seal` / `forge-unseal`(또는 `--seed`)에 전달하세요.

### Judecca FIR는 외부 Rust 크레이트 의존성이 있나요?
**전혀 없습니다.** `v1.4.5` `main` 브랜치에는 **Rust 파일도 외부 크레이트도 0개**입니다. 단독 `judeccaFIR` 바이너리(`make download-seed`, `libc.so.6` 단일 의존성, Rust 문자열 `0`, `B1 == B2` 고정점 검증 완료)와 시스템 `cc`만으로 오프라인에서 바로 개발하고 자가 재빌드(`make selfhost`)할 수 있습니다.

### Judecca FIR는 상업적 용도로도 정말 무료인가요?
**네.** Judecca FIR는 **MIT 라이선스**로 배포됩니다.
