[日本語](FIR2-Shield-and-Server-Lease-ja) · [English](FIR2-Shield-and-Server-Lease) · **한국어**

# FIR2 Shield 및 서버 리스 (`FIRL:` — `v1.4.6`)

`--fir`는 JUDECCA 프로그램을 **Linux x86-64 (ELF64)**용 보호된 단독 네이티브 실행 파일(및 WebAssembly용 `--target wasm32 --fir-shield`)로 컴파일합니다. 비-Linux 네이티브 타깃(**Windows x86-64 (PE32+ `.exe`)**, **AArch64 Linux (정적 ELF64)**, **Apple Silicon macOS (ARM64 Mach-O 64-bit)**)은 현재 유효한 컨테이너/파일 형식 출력을 생성하는 **실험적/스텁** 수준이며, `v1.4.4`부터 **`--allow-experimental-stub`을 명시하지 않으면 기본 거부**됩니다. 전체 런타임 검증은 Linux x86-64와 WASM32에 집중되어 있습니다. 컴파일러 코어는 **Rust 0% · LLVM 미사용**이며, 네이티브 Linux `--fir` 빌드는 코드를 임시 C 파일(`0600`)로 내려보낸 뒤 시스템 `cc`(GCC/Clang 등)로 `-fno-ident -Wl,--build-id=none` 옵션을 붙여 컴파일합니다(`v1.4.3` 기준).

## FIR2 보호 아키텍처

```mermaid
flowchart TD
    SRC["소스 (.jds / .j9) + forge-bind"] --> GATE["2FA 게이트 (--2fa-local TOTP+PIN / --2fa-discord / Studio 03 2FA)"]
    GATE --> BUILD["FIR2 컨테이너 + --shield=max (46핸들러 Poly-VM + MBA)"]
    BUILD --> BIN["보호 바이너리 (--shield=max|stealth + --enc-strings)"]
    BIN --> RUN{"런타임 검증"}
    RUN -- "온라인 리스 통과 (--fir-lease)" --> EXEC["전체 블롭 복호화 -> 실행 -> 소거"]
    RUN -- "변조 / 디버거 감지 (0xCC / TracerPid)" --> DECOY["무음 디코이 경로"]
    RUN -- "리스 없음 / 만료" --> FAIL["페일 클로즈 (exit 5)"]
```

1. **암호화된 전체 블롭 `FIR2` 컨테이너 및 소거**: `--fir`는 페이로드를 암호화된 **전체 블롭(whole-blob) `FIR2` 컨테이너**로 감쌉니다(실행 시 복호화하고 종료 후 소거하며, **아직** 함수별 개별 복호화는 지원하지 않습니다).
2. **4-셰어 키 분할**: 컨테이너 키는 연속된 리터럴로 저장하지 않고 4개의 대수적 셰어로 나누어 런타임에 재구성합니다.
3. **46-핸들러 다형성 스택 VM (`--with-stdlib --shield=max`)**: `--with-stdlib --shield=max` C 경로 **전용**(단독 `--fir`에서는 **미동작**). 대상 함수를 빌드마다 무작위화된 **46-핸들러 다형성 스택 VM**(`fir_poly_vm_build_map`을 통한 옵코드 순열화 + XOR 스트림 마스킹 바이트코드)으로 내리고, **MBA(Mixed Boolean-Arithmetic)** 및 `volatile` 분할 상수 인코딩을 적용해 원본 상수가 `.text`/`.rodata`에 평문 즉시값으로 노출되지 않게 합니다. 촘촘한 산술 루프에서 **약 21× 실행 시간 오버헤드**가 발생합니다(독립 `v1.4.3` 테스트 실측).
4. **디코이 함수 풀**: 인자와 검사 결과에 의존하는 디코이 함수가 실제 코드와 교차 배치됩니다.

## 크로스 플랫폼 실행 파일 빌드 (`judeccaFIR 1.4.6`)

| 타깃 | 별칭 | 출력 형식 | 상태 |
|---|---|---|---|
| `linux-x86_64` (기본값) | — | Linux x86-64 ELF64 | 런타임 검증 완료 |
| `windows-x86_64` | — | Windows x86-64 PE32+ (`.exe`) | 실험적 / 스텁 (`--allow-experimental-stub` 필요) |
| `aarch64-linux` | `linux-arm64` | AArch64 정적 Linux ELF64 | 실험적 / 스텁 (`--allow-experimental-stub` 필요) |
| `aarch64-macos` | `macos-arm64` | Apple Silicon ARM64 Mach-O 64-bit | 실험적 / 스텁 (`--allow-experimental-stub` 필요) |

### Linux x86-64 ELF64
```bash
./judeccaFIR build app.jds --fir -o app_linux
./app_linux
```

### Windows PE32+ `.exe` (실험적 / 스텁 컨테이너 출력)
```bash
./judeccaFIR build app.jds --fir --target windows-x86_64 --allow-experimental-stub -o app.exe
file app.exe
# app.exe: PE32+ executable for MS Windows 6.00 (console), x86-64, 2 sections
```

### AArch64 정적 Linux ELF64 (`--target aarch64-linux` / `linux-arm64`)
```bash
./judeccaFIR build app.jds --fir --target aarch64-linux --allow-experimental-stub -o app_arm64_linux
# 별칭: --target linux-arm64
file app_arm64_linux
# app_arm64_linux: ELF 64-bit LSB executable, ARM aarch64, version 1 (SYSV), statically linked
```

### Apple Silicon ARM64 Mach-O 64-bit (`--target aarch64-macos` / `macos-arm64`)
```bash
./judeccaFIR build app.jds --fir --target aarch64-macos --allow-experimental-stub -o app_arm64_macos
# 별칭: --target macos-arm64
file app_arm64_macos
# app_arm64_macos: Mach-O 64-bit arm64 executable
```

## 실시간 서버 리스 바인딩 (`firl-serve` + `--fir-lease`)

가벼운 오프라인 재사용을 막기 위해 빌드를 실시간 `FIRL:` TCP 리스 서버(`firl-serve`; `v1.4.4`부터 유휴 타임아웃 포함 논블로킹 동시 `poll()` 루프로 유휴 연결 DoS 완화, `v1.4.5`에서 `--allow-legacy-lease` 제거되어 미인증 레거시 리스 차단 및 플래그 전달 시 종료 코드 `2` 반환)에 바인딩할 수 있습니다.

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
- **배포 및 범위 안내**: 현재 프로토콜은 **루프백/TLS 프록시 구성**을 전제로 가벼운 오프라인 재사용을 막습니다(오프라인 또는 만료 시 종료 코드 `5`로 페일 클로즈). 유효한 리스를 받은 인가 실행 중의 메모리 덤프까지 단독으로 막지는 않으며, 더 강한 온라인 전용 보장(사용자 바인딩 인증 + 비정적 키 셰어)을 위한 재설계가 예정되어 있습니다.

## 온더플라이 소거 및 강화된 리스 옵션

### 네이티브 휘발 소거 (`--fir-on-the-fly`) 및 WASM Shield (`--fir-shield`)
- **`--fir-on-the-fly`** (네이티브 `FIR2`): 실행 직후 복호화된 전체 블롭 버퍼를 `fir_secure_zero`로 휘발성 제로 와이프합니다(참고: 현재 `FIR2`는 전체 블롭 컨테이너이며 함수별 개별 복호화는 아직 지원하지 않습니다).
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
`--fir-shield` WebAssembly 앱을 위해 서버 비밀 기반 키드 **HMAC-SHA256** `/lease` 증명 검증(`FIRL_PROOF_SECRET` / `--proof-secret` / 임시 CSPRNG; `v1.4.4`부터 미인증 증명 거부), OS CSPRNG IP 바인딩 난스, HTTP/FIRL 스머글링 차단, 상수 시간 `fir_ct_eq`, IP별 속도 제한(HTTP `429`; 루프백에서 프록시 신뢰를 명시하지 않는 한 위조된 `X-Forwarded-For` / `CF-Connecting-IP` 무시), 5초 Slowloris 데드라인을 갖춘 오리진 고정 `FIRL:` 리스를 발급합니다.
```bash
./judeccaFIR firl-web-serve \
  --bind 127.0.0.1:9444 \
  --key-hex "$KEY" \
  --origin https://app.example.com \
  --ttl 60 \
  --rate-limit 30
```

> **`v1.4.5` `--web-out` `loader.js` 안내**: 구형 `proofMix`가 제거되었습니다. 이제 `loader.js`는 `/api/lease-proof`(`window.__JUDECCA_LEASE_PROOF_URL__`로 재정의 가능, `credentials: 'include'`)에서 서명된 증명(또는 프록시 리스)을 받아옵니다. `FIRL_PROOF_SECRET`은 반드시 인증된 백엔드에만 보관하고 브라우저 JS에는 **절대** 포함하지 마세요.
>
> **`v1.4.6` `lease_proxy_example.py` 안내**: `--fir-lease`가 설정될 때(`--fir-shield` 빌드 포함) 생성됩니다. 기본 `127.0.0.1:19460`에서 동작하며, `FIRL_PROOF_SECRET`과 `SESSION_TOKEN`이 모두 없으면 시작을 거부하고 Bearer/쿠키 인증을 상수 시간으로 검증합니다(불일치 시 `401`). 공개 웹루트에서는 **절대** 제공하지 마세요.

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
- **로컬 오프라인 2FA (`forge-2fa-init` + `--2fa-local`)**: **RFC 6238 TOTP**와 **10,000라운드 PIN HMAC-SHA256** 기반 OTP 키 파일을 결합한 오프라인 2FA 검증입니다(`v1.4.4`부터 PIN 최소 길이 **8자** 강제; `v1.4.5`부터 반복·연속 PIN을 거부하고 12자 이상 또는 2종 이상 문자 조합을 요구하며, 기존 8자 미만 OTP 키 파일 해제 시 경고 기록; `v1.4.6`부터 `password*`, `qwerty*`, `abcd1234`, `123456*` 등 흔히 예측 가능한 패턴 추가 거부).
  ```bash
  # 오프라인 TOTP + 10,000라운드 PIN HMAC-SHA256 기반 OTP 키 파일 초기화
  ./judeccaFIR forge-2fa-init

  # 로컬 오프라인 2FA 검증 필수화 (PIN은 JUDECCA_2FA_PIN 환경 변수로 전달)
  ./judeccaFIR build app.jds --fir --2fa-local -o app_2fa
  ```
- **네이티브 스튜디오 실시간 2FA & 오프라인 QR (`judeccaFIR gui`, `v1.3.3`~`v1.4.0`)**:
  - **`03 2FA` 탭**: `--2fa-discord 127.0.0.1:19455`와 호환되는 실시간 승인 대기열(원클릭 **승인 / 거부** + Forge 공유 시드 교체기)을 지원합니다. `v1.4.5`부터 네이티브 `judeccaFIR gui`와 `fir_gui_server` 승인 브리지는 **기본 닫힘(default-closed)**으로 동작하며, `POST /request`에 `X-Request-Token`(`JUDECCA_2FA_REQ_TOKEN` 또는 시작 시 생성되는 32자리 16진수 난수 토큰), `GET /poll`에 요청별 128비트 `poll_secret`을 요구합니다(`--allow-open-requests`로 해제 가능).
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
- **`--shield=max` / `--shield=stealth`**: `--with-stdlib` C 경로 **전용**(단독 `--fir`에서는 **미동작**). 대상 함수를 빌드마다 무작위화된 **46-핸들러 다형성 스택 VM**(`fir_poly_vm_build_map` 기반 옵코드 순열화 + XOR 스트림 마스킹 바이트코드)으로 내리고 **MBA(Mixed Boolean-Arithmetic)** 및 `volatile` 분할 상수 인코딩을 적용합니다. 여기에 `--enc-strings`와 런타임 **`0xCC` (INT3) 브레이크포인트** / Linux **`TracerPid`** 탐지 가드를 결합해, 디버깅이나 변조가 감지되면 조용히 디코이 경로로 분기합니다. 촘촘한 산술 루프에서 **약 21× 실행 시간 오버헤드**가 추가됩니다(독립 `v1.4.3` 테스트 실측).
```bash
./judeccaFIR build app.jds --with-stdlib --shield=max -o app_max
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
| **오프라인 정적 분석** (IDA, Ghidra, `strings`, 자동 스캐너) | **정적 비용 상승 / 리스 게이팅** | `--fir` / `--with-stdlib --shield=max` + `FIRL:` 리스 | 암호화된 전체 블롭 `FIR2` 컨테이너, 4-셰어 키 분할, 46-핸들러 다형성 스택 VM(`fir_poly_vm_build_map`, `--with-stdlib --shield=max` 전용), MBA + `volatile` 분할 상수, XOR 문자열 암호화(`--enc-strings`)가 원본 상수의 `.text`/`.rodata` 평문 노출을 막고 가벼운 정적·자동 역공학 비용을 높입니다. 참고: **오프라인 `--fir` 및 `--shield=max` 바이너리는 실행 없이도 정적으로 언팩·디버추얼라이즈할 수 있습니다**(복호화 키/마스크가 바이너리 내부에 있고 순열 알고리즘이 오픈소스이기 때문). |
| **256-bit `--seed` 없는 소스 코드 유출** | **무음 디코이 (Silent decoy)** | `forge-bind` + Personal Forge `.j9` | 공개 릴리스 바이너리는 모든 사용자에게 동일하며, 고유성은 256-bit `--seed`(또는 로컬 재빌드)에서 나옵니다. 일치하는 시드가 없으면 봉인된 `.j9`(`v1.4.3`부터 HMAC-SHA256 논스)는 `build`/`run` 시 조용히 디코이 로직으로 컴파일·해제됩니다. |
| **소스 코드 + 컴파일러 바이너리 동시 유출** | **2FA 없이 차단 (Blocked without 2FA)** | `--2fa-local` (TOTP + PIN) / `--2fa-discord` (1회성 승인 + 알림) | 오프라인 RFC 6238 TOTP + 10,000라운드 PIN HMAC-SHA256(`--2fa-local`) 또는 대역 외 1회성 Discord 승인(`--2fa-discord`, 소유자 알림 포함)을 통과하지 못하면 보호 빌드가 fail-closed로 중단됩니다. |
| **무단 웹 복제** (`wget`, 미러링, 크로스 오리진 임베딩) | **무음 디코이 (`4040`)** | `--fir-shield` + `firl-web-serve` + `ui.enc` + 엄격한 CSP | 오리진 고정 `firl-web-serve`가 비인가 `Origin`을 거부하며, `--fir-shield` / `fir_decoy_guard`는 `ui.enc`(AES-256-GCM)를 복호화하지 않고 조용히 디코이 코드 `4040`으로 분기합니다. 엄격한 CSP가 스크립트 주입을 제한합니다. |
| **동적 분석 / 메모리 덤프 / 디버거를 보유한 숙련 공격자** | **분석 비용 증폭만 가능 (Cost-amplified only)** | `--fir-on-the-fly` + `--with-stdlib --shield=max` (`0xCC`/`TracerPid`) + `poly-vm` | **자체 포함된 오프라인 바이너리는 모두 사용자 공간에서 실행됩니다.** 동적 분석이나 메모리 덤프를 활용하는 공격자는 실행 중 동작을 여전히 관찰할 수 있으며, **오프라인 `--fir` 및 `--shield=max` 바이너리는 실행 없이도 정적으로 언팩·디버추얼라이즈할 수 있습니다**(키/마스크가 바이너리 내부에 있고 순열 알고리즘이 오픈소스이기 때문). `--shield=max`는 수학적으로 깨지지 않는 DRM이 아니라 가벼운 정적·자동 역공학 비용을 높이는 장치(촘촘한 산술 루프에서 **약 21× 실행 시간 오버헤드**, 독립 `v1.4.3` 테스트 실측)이므로, 대체 불가능한 비밀 키와 결제·권위 상태는 반드시 서버 측 API에 유지해야 합니다. |

## `v1.4.6` 보안 강화 내역

| 영역 | 강화 조치 |
|---|---|
| **`styx` `.versions` 스트리밍** | `pkg_versions_contains`가 4 MiB 상한 없이 `.versions`를 한 줄씩 스트리밍하고 읽기 오류 시 페일 클로즈(`HTTP 500`)로 동작해 대용량 이력 덮어쓰기 우회를 차단합니다. |
| **`lease_proxy_example.py` 인증 및 배치** | `--fir-lease`가 설정될 때(`--fir-shield` 빌드 포함) 생성되며 기본 `127.0.0.1:19460`에서 동작합니다. `FIRL_PROOF_SECRET`과 `SESSION_TOKEN`이 모두 없으면 시작을 거부하고 Bearer/쿠키 인증을 상수 시간으로 검증합니다(불일치 시 `401`). 공개 웹루트에서 제공하지 마세요. |
| **2FA PIN 차단 목록** | `forge-2fa-init`는 `password*`, `qwerty*`, `abcd1234`, `123456*` 등 흔히 예측 가능한 패턴을 추가로 거부합니다. |

## `v1.4.5` 보안 강화 내역

| 영역 | 강화 조치 |
|---|---|
| **`--web-out` `loader.js` & HMAC-SHA256** | 구형 `proofMix`를 제거하고, `loader.js`가 `/api/lease-proof`(`window.__JUDECCA_LEASE_PROOF_URL__`로 재정의 가능, `credentials: 'include'`)에서 서명된 증명(또는 프록시 리스)을 받아오도록 수정했습니다. `FIRL_PROOF_SECRET`은 반드시 인증된 백엔드에만 보관하고 브라우저 JS에 포함하지 마세요. |
| **`firl-serve` 레거시 리스 제거** | `--allow-legacy-lease`를 제거했습니다. 미인증 레거시 리스는 허용하지 않으며, 해당 플래그를 전달하면 종료 코드 `2`를 반환합니다. |
| **`styx` 레지스트리 강화** | 추가 전용 `<name>.versions` 추적을 도입해 버전 핑퐁 덮어쓰기(`0.1.0 → 0.1.1 → 0.1.0` 시 `HTTP 409 Conflict`)를 막고, 최대 동시 워커를 64개(IP당 상한 4개, 초과 시 `HTTP 429`)로 높였습니다. |
| **2FA PIN 복잡도** | `forge-2fa-init`는 반복·연속 PIN을 거부하고 12자 이상 또는 2종 이상 문자 조합(최소 8자)을 요구합니다. 기존 8자 미만 OTP 키 파일을 열 때는 경고를 기록합니다. |
| **2FA 승인 브리지 기본 닫힘** | 네이티브 `judeccaFIR gui`와 `fir_gui_server` 모두 기본으로 `POST /request`에 `X-Request-Token`(`JUDECCA_2FA_REQ_TOKEN` 또는 시작 시 생성되는 32자리 16진수 난수 토큰), `GET /poll`에 요청별 128비트 `poll_secret`을 요구합니다(`--allow-open-requests`로 해제 가능). |

## `v1.4.4` 보안 강화 내역

| 영역 | 강화 조치 |
|---|---|
| **`firl-web-serve` `/lease` 증명** | 서버 비밀 기반 키드 **HMAC-SHA256**(`FIRL_PROOF_SECRET` / `--proof-secret` / 임시 CSPRNG)을 필수화하여 미인증 증명을 거부합니다. |
| **`firl-serve` 동시성** | 유휴 타임아웃이 있는 논블로킹 동시 `poll()` 루프를 적용해 유휴 연결 DoS를 완화합니다. |
| **실험적 크로스 타깃** | 비-Linux 네이티브 `--fir` 크로스 타깃(`windows-x86_64`, `aarch64-linux`, `aarch64-macos`)은 `--allow-experimental-stub`을 명시하지 않으면 기본 거부됩니다. |
| **2FA PIN 길이** | 2FA OTP 키 파일 초기화(`forge-2fa-init`)에서 최소 **8자** PIN 길이를 강제합니다. |
| **`styx` 레지스트리 강화** | 동일 버전 패키지 덮어쓰기를 차단(`HTTP 409 Conflict`)하고 slowloris 유휴 지연 공격을 방어합니다. |
| **속도 제한 헤더 신뢰** | 루프백에서 프록시 신뢰를 명시적으로 활성화하지 않는 한 위조된 `X-Forwarded-For` / `CF-Connecting-IP` 헤더를 무시합니다. |

## `v1.4.3` 보안 강화 내역

| 영역 | 강화 조치 |
|---|---|
| **`forge-seal` 논스** | `.j9` 봉인 시 논스 생성을 FNV-1a에서 키 기반 **HMAC-SHA256**으로 교체했습니다. |
| **`.j9` 자동 해제** | `build`와 `run`이 `.j9` 입력을 자동으로 해제하며, 시드가 없거나 틀리면 조용히 디코이를 컴파일합니다. |
| **`--fir` 메타데이터 위생** | 네이티브 `--fir`의 `cc` 호출에 `-fno-ident -Wl,--build-id=none`을 적용하고 임시 C 파일은 `0600`으로 생성합니다. |
| **릴리스 체크섬** | `SHA256SUMS.txt`에 상대 파일명을 사용해 `sha256sum -c`가 바로 동작하도록 개선했습니다. |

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
