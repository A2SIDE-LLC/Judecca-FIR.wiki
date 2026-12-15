[日本語](FIR2-Shield-and-Server-Lease-ja) · [English](FIR2-Shield-and-Server-Lease) · **한국어**

# FIR2 Shield 및 서버 리스 (`FIRL:` — `v1.2.6`)

`--fir`는 JUDECCA 프로그램을 **Linux x86-64 (ELF64)**, **Windows x86-64 (PE32+ `.exe`)**, **AArch64 Linux (정적 ELF64)**, 그리고 **Apple Silicon macOS (ARM64 Mach-O 64-bit)**용 보호된 단독 네이티브 실행 파일로 컴파일합니다. 순수 `.jud` 모듈에서 직접 생성되며 **Rust 0%, LLVM·MinGW·Xcode가 전혀 필요하지 않습니다**.

## FIR2 보호 아키텍처

1. **함수 단위 암호화 및 스택 소거**: 모든 함수 페이로드는 **Speck128/128-CTR**로 암호화되고 **64비트 Speck128 ARX MAC**으로 인증됩니다. 함수는 호출 시 스택 메모리에 온디맨드로 복호화되어 실행된 뒤 반환 시 즉시 소거됩니다.
2. **4-셰어 대수적 키 분할**: 복호화 키는 연속된 리터럴로 저장되지 않으며, 런타임에 4개의 대수적 셰어로부터 재구성됩니다.
3. **46-핸들러 상태 기반 MBA VM**: 23개 VM 연산 × 2개 다형성 호모폰 = 46개의 셔플된 핸들러와 `xorshift64*` 롤링 키스트림 상태 및 혼합 부울-산술(MBA) 수식을 갖추고 있습니다.
4. **디코이 볼트**: 인자 의존형 디코이 함수가 실제 코드와 교차 배치됩니다.

## 크로스 플랫폼 실행 파일 빌드 (`judeccaFIR 1.2.6`)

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

## `v1.2.6` 온더플라이 소거 및 강화된 리스 옵션

### 네이티브 휘발 소거 (`--fir-on-the-fly`) 및 WASM Shield (`--fir-shield`)
- **`--fir-on-the-fly`** (네이티브 `FIR2`): 함수 실행 직후 휘발성 메모리를 즉시 제로 와이프하는 엄격한 온더플라이 복호화 모드를 활성화합니다.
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
`--fir-shield` WebAssembly 앱을 위해 SplitMix64 증명 검증, IP 바인딩 CSPRNG 난스, Slowloris 3초 타임아웃을 갖춘 오리진 고정 `FIRL:` 리스를 발급합니다.
```bash
./judeccaFIR firl-web-serve \
  --bind 127.0.0.1:9444 \
  --key-hex "$KEY" \
  --origin https://app.example.com \
  --ttl 60 \
  --rate-limit 30
```
