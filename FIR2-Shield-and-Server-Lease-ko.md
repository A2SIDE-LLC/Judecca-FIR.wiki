[日本語](FIR2-Shield-and-Server-Lease-ja) · [English](FIR2-Shield-and-Server-Lease) · **한국어**

# FIR2 Shield 및 서버 리스 (`FIRL:` — `v1.4.0`)

`--fir`는 JUDECCA 프로그램을 **Linux x86-64 (ELF64)**, **Windows x86-64 (PE32+ `.exe`)**, **AArch64 Linux (정적 ELF64)**, 그리고 **Apple Silicon macOS (ARM64 Mach-O 64-bit)**용 보호된 단독 네이티브 실행 파일로 컴파일합니다. 순수 `.jud` 모듈에서 직접 생성되며 **Rust 0%, LLVM·MinGW·Xcode가 전혀 필요하지 않습니다**.

## FIR2 보호 아키텍처

```mermaid
flowchart TD
    SRC["소스 (.jds / .j9) + forge-bind"] --> GATE["2FA 게이트 (--2fa-local TOTP+PIN / --2fa-discord / Studio 03 2FA)"]
    GATE --> BUILD["FIR2 컴파일러 (Speck128/128-CTR + 4분할 키 + 46핸들러 MBA VM)"]
    BUILD --> BIN["보호 바이너리 (--shield=max|stealth + --enc-strings)"]
    BIN --> RUN{"런타임 검증"}
    RUN -- "온라인 리스 통과 (--fir-lease)" --> EXEC["온디맨드 복호화 -> 실행 -> 스택 소거"]
    RUN -- "변조 / 디버거 감지 (0xCC / TracerPid)" --> DECOY["무음 디코이 경로"]
    RUN -- "리스 없음 / 만료" --> FAIL["페일 클로즈 (exit 5)"]
```

1. **함수 단위 암호화 및 스택 소거**: 모든 함수 페이로드는 **Speck128/128-CTR**로 암호화되고 **64비트 Speck128 ARX MAC**으로 인증됩니다. 함수는 호출 시 스택 메모리에 온디맨드로 복호화되어 실행된 뒤 반환 시 즉시 소거됩니다.
2. **4-셰어 대수적 키 분할**: 복호화 키는 연속된 리터럴로 저장되지 않으며, 런타임에 4개의 대수적 셰어로부터 재구성됩니다.
3. **46-핸들러 상태 기반 MBA VM**: 23개 VM 연산 × 2개 다형성 호모폰 = 46개의 셔플된 핸들러와 `xorshift64*` 롤링 키스트림 상태 및 혼합 부울-산술(MBA) 수식을 갖추고 있습니다.
4. **디코이 함수 풀**: 인자 의존형 디코이 함수가 실제 코드와 교차 배치됩니다.

## 크로스 플랫폼 실행 파일 빌드 (`judeccaFIR 1.4.0`)

| 타깃 | 별칭 | 출력 형식 |
|---|---|---|
| `linux-x86_64` (기본값) | — | Linux x86-64 ELF64 |
| `windows-x86_64` | — | Windows x86-64 PE32+ (`.exe`) |
| `aarch64-linux` | `linux-arm64` | AArch64 정적 Linux ELF64 (순수 JUDECCA ARM64 백엔드) |
| `aarch64-macos` | `macos-arm64` | Apple Silicon ARM64 Mach-O 64-bit (순수 JUDECCA ARM64 백엔드) |

### Linux x86-64 ELF64
```bash
./judeccaFIR build app.jds --fir -o app_linux
./app_linux
```

### Windows PE32+ `.exe` (Linux에서 직접 크로스 컴파일 — MinGW 불필요)
```bash
./judeccaFIR build app.jds --fir --target windows-x86_64 -o app.exe
file app.exe
# app.exe: PE32+ executable for MS Windows 6.00 (console), x86-64, 2 sections
```

### AArch64 정적 Linux ELF64 (`--target aarch64-linux` / `linux-arm64`)
```bash
./judeccaFIR build app.jds --fir --target aarch64-linux -o app_arm64_linux
# 별칭: --target linux-arm64
file app_arm64_linux
# app_arm64_linux: ELF 64-bit LSB executable, ARM aarch64, version 1 (SYSV), statically linked
```

### Apple Silicon ARM64 Mach-O 64-bit (`--target aarch64-macos` / `macos-arm64`)
```bash
./judeccaFIR build app.jds --fir --target aarch64-macos -o app_arm64_macos
# 별칭: --target macos-arm64
file app_arm64_macos
# app_arm64_macos: Mach-O 64-bit arm64 executable
```

## 2-of-2 실시간 서버 리스 바인딩 (`firl-serve` + `--fir-lease`)

오프라인 실행을 암호학적으로 불가능하게 만들어야 하는 온라인 전용 또는 라이선스 소프트웨어의 경우, 빌드를 실시간 `FIRL:` TCP 리스 서버에 바인딩할 수 있습니다.

### 1단계: `FIRL:` 리스 서버 시작
```bash
KEY="$(printf '%02x' $(seq 1 32))"
./judeccaFIR firl-serve --bind 127.0.0.1:9443 --key-hex "$KEY" &
```

### 2단계: 리스 바인딩 실행 파일 빌드
```bash
./judeccaFIR build app.jds --fir \
  --fir-lease 127.0.0.1:9443 \
  --fir-key-hex "$KEY" \
  -o app_leased
```

### 3단계: 온라인 통과 및 오프라인 차단 검증
```bash
./app_leased; echo "server ON exit=$?"    # -> runs normally (e.g. exit=42)
# Stop firl-serve, then run again:
./app_leased; echo "server OFF exit=$?"   # -> exit=5 (denied; missing second key share)
```

- **프로토콜 형식**: `FIRL:` + 44바이트 바이너리 페이로드(`version`, `expires_at_unix`, `session_nonce`, `key_share`, `Speck128-MAC64`)의 16진수 인코딩.
- **보안 특성**: 마스터 키를 보유한 서버의 유효한 실시간 `FIRL:` 응답 없이는 두 번째 키 셰어가 바이너리 어디에도 존재하지 않습니다.

## 온더플라이 소거 및 강화된 리스 옵션

### 네이티브 휘발 소거 (`--fir-on-the-fly`) 및 WASM Shield (`--fir-shield`)
- **`--fir-on-the-fly`** (네이티브 `FIR2`): 함수 실행 직후 휘발성 메모리를 `fir_secure_zero`로 즉시 제로 와이프하는 엄격한 온더플라이 복호화 모드를 활성화합니다.
  ```bash
  ./judeccaFIR build app.jds --fir --fir-on-the-fly -o app_otf
  ```
- **`--fir-shield`** (`--target wasm32`): WebAssembly 선형 메모리에서 Speck128/128 온더플라이 복호화를 수행하고, 완료 즉시 메모리와 키 레지스터를 제로 와이프하는 옵트인 보호 기능입니다 (상세: [WebAssembly 1.0 및 `.jjs`](WebAssembly-and-JJS-ko)).
  ```bash
  ./judeccaFIR build examples/web_demo.jjs --target wasm32 --fir-shield --web-out dist_web
  ```

### 난스 필수 TCP 리스 (`firl-serve --require-nonce`)
재전송 공격을 차단하기 위해 모든 TCP 리스 클라이언트에 새로운 세션 난스를 필수로 요구합니다.
```bash
./judeccaFIR firl-serve --bind 127.0.0.1:9443 --key-hex "$KEY" --require-nonce
```

### 브라우저용 웹 리스 서버 (`firl-web-serve`)
`--fir-shield` WebAssembly 앱을 위해 SplitMix64 증명 검증, OS CSPRNG IP 바인딩 난스, HTTP/FIRL 스머글링 차단, 상수 시간 `fir_ct_eq`, IP별 속도 제한(HTTP `429`), 5초 Slowloris 데드라인을 갖춘 오리진 고정 `FIRL:` 리스를 발급합니다.
```bash
./judeccaFIR firl-web-serve \
  --bind 127.0.0.1:9444 \
  --key-hex "$KEY" \
  --origin https://app.example.com \
  --ttl 60 \
  --rate-limit 30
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
- **로컬 오프라인 2FA (`forge-2fa-init` + `--2fa-local`)**: **RFC 6238 TOTP**와 **10,000라운드 PIN HMAC-SHA256** 기반 OTP 키 파일을 결합한 오프라인 2FA 검증입니다.
  ```bash
  # 오프라인 TOTP + 10,000라운드 PIN HMAC-SHA256 기반 OTP 키 파일 초기화
  ./judeccaFIR forge-2fa-init

  # 로컬 오프라인 2FA 검증 필수화 (PIN은 JUDECCA_2FA_PIN 환경 변수로 전달)
  ./judeccaFIR build app.jds --fir --2fa-local -o app_2fa
  ```
- **네이티브 스튜디오 실시간 2FA & 오프라인 QR (`judeccaFIR gui`, `v1.3.3`~`v1.4.0`)**:
  - **`03 2FA` 탭**: `--2fa-discord 127.0.0.1:19455`와 호환되는 실시간 승인 대기열(원클릭 **승인 / 거부** + Forge 공유 시드 교체기)을 지원합니다.
  - **`04 OTP & QR` 탭**: Google Authenticator / Authy / 1Password용 100% 오프라인 **ISO/IEC 18004 QR 코드** 생성과 **실시간 6자리 TOTP 검증기**를 제공합니다.
- **Discord Bot 2FA (`--2fa-discord` + `tools/judecca_discord_2fa_bot.py`)**: 기본 제공 컴패니언 봇(`tools/judecca_discord_2fa_bot.py`)과 연동해 Discord에서 대화형 승인을 받습니다.
  ```bash
  # 컴패니언 Discord 2FA 봇 실행
  python3 tools/judecca_discord_2fa_bot.py

  # 보호 빌드 시 Discord 2FA 승인 필수화
  ./judeccaFIR build app.jds --fir --2fa-discord -o app_discord_2fa
  ```

### 3. Shield 프로파일 (`--shield=max` / `--shield=stealth`) 및 문자열 암호화 (`--enc-strings`)
네이티브 보호 바이너리를 위한 옵트인 컴파일 타임·런타임 강화 프로파일입니다.
- **`--enc-strings`**: 컴파일 시점에 문자열 리터럴을 XOR 암호화하여 바이너리에 평문 문자열이 노출되지 않도록 합니다.
- **`--shield=max` / `--shield=stealth`**: `--enc-strings`에 더해 런타임 **`0xCC` (INT3) 브레이크포인트** 및 Linux **`TracerPid`** 디버거 탐지 가드를 활성화합니다. 디버깅이나 변조가 감지되면 진단 메시지를 출력하지 않고 **무음 디코이(silent decoy)** 경로로 조용히 분기합니다.
```bash
./judeccaFIR build app.jds --fir --shield=max -o app_max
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

## 정직한 위협 모델 및 보안 경계 매트릭스

Judecca FIR는 오프라인 정적 추출, 무단 재배포, 빌드 자산 유출을 실질적으로 차단하도록 설계되었으나, 클라이언트 하드웨어와 커널을 완전히 통제하는 공격자에 대해 불가능한 보장을 주장하지는 않습니다. 배포 환경에 맞춰 아래 경계를 기준으로 보호 계층을 조합하십시오.

| 위협 시나리오 | 방어 결과 | 적용 제어 기능 | 운영 지침 |
|---|---|---|---|
| **오프라인 정적 분석** (IDA, Ghidra, `strings`, 범용 언패커) | **차단 (Blocked)** | `--fir` + `--shield=max` + `FIRL:` 2-of-2 | 함수 단위 Speck128/128-CTR 암호화, 4-셰어 키 분할, 46-핸들러 MBA VM, XOR 문자열 암호화(`--enc-strings`), 서버 측 두 번째 키 셰어가 오프라인 정적 복원을 차단합니다. |
| **개인 컴파일러 시드 없는 소스 코드 유출** | **무음 디코이 (Silent decoy)** | `forge-bind` + Personal Forge `.j9` | 소유자의 256비트 포지 키·시드가 없으면 비선형 `SplitMix64` 바인딩과 봉인된 `.j9` 아티팩트는 경고 메시지 없이 그럴듯한 디코이 로직으로 실행·복원됩니다. |
| **소스 코드 + 컴파일러 바이너리 동시 유출** | **2FA 없이 차단 (Blocked without 2FA)** | `--2fa-local` (TOTP + PIN) / `--2fa-discord` (1회성 2-of-2 승인 + 알림) | 오프라인 RFC 6238 TOTP + 10,000라운드 PIN HMAC-SHA256(`--2fa-local`) 또는 대역 외 1회성 Discord 승인(`--2fa-discord`, 소유자 알림 포함)을 통과하지 못하면 보호 빌드가 fail-closed로 중단됩니다. |
| **무단 웹 복제** (`wget`, 미러링, 크로스 오리진 임베딩) | **무음 디코이 (`4040`)** | `--fir-shield` + `firl-web-serve` + `ui.enc` + 엄격한 CSP | 오리진 고정 `firl-web-serve`가 비인가 `Origin`을 거부하며, `--fir-shield` / `fir_decoy_guard`는 `ui.enc`(AES-256-GCM)를 복호화하지 않고 조용히 디코이 코드 `4040`으로 분기합니다. 엄격한 CSP가 스크립트 주입을 제한합니다. |
| **커널 / 하이퍼바이저 / 하드웨어 디버거를 보유한 인가 사용자** | **분석 비용 증폭만 가능 (Cost-amplified only)** | `--fir-on-the-fly` + `--shield=max` (`0xCC`/`TracerPid`) + `poly-vm` | **클라이언트 CPU에서 100% 수학적 분석 불가능성은 주장하지 않습니다.** 이 계층들은 리버싱 비용을 높이고 평문 상주 시간을 줄여 주지만, 대체 불가능한 비밀 키와 결제·권위 상태는 반드시 서버 측 API에 유지해야 합니다. |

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
