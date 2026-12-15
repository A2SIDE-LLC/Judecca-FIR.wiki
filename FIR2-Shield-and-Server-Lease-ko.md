[日本語](FIR2-Shield-and-Server-Lease-ja) · [English](FIR2-Shield-and-Server-Lease) · **한국어**

# FIR2 Shield 및 서버 리스 (`FIRL:`)

`--fir`는 JUDECCA 프로그램을 **Linux x86-64 (ELF64)**, **Windows x86-64 (PE32+ `.exe`)**, **AArch64 Linux (정적 ELF64)**, 그리고 **Apple Silicon macOS (ARM64 Mach-O 64-bit)**용 보호된 단독 네이티브 실행 파일로 컴파일합니다. 순수 `.jud` 모듈에서 직접 생성되며 **Rust 0%, LLVM·MinGW·Xcode가 전혀 필요하지 않습니다**.

## FIR2 보호 아키텍처

1. **함수 단위 암호화 및 스택 소거**: 모든 함수 페이로드는 **Speck128/128-CTR**로 암호화되고 **64비트 Speck128 ARX MAC**으로 인증됩니다. 함수는 호출 시 스택 메모리에 온디맨드로 복호화되어 실행된 뒤 반환 시 즉시 소거됩니다.
2. **4-셰어 대수적 키 분할**: 복호화 키는 연속된 리터럴로 저장되지 않으며, 런타임에 4개의 대수적 셰어로부터 재구성됩니다.
3. **46-핸들러 상태 기반 MBA VM**: 23개 VM 연산 × 2개 다형성 호모폰 = 46개의 셔플된 핸들러와 `xorshift64*` 롤링 키스트림 상태 및 혼합 부울-산술(MBA) 수식을 갖추고 있습니다.
4. **디코이 볼트**: 인자 의존형 디코이 함수가 실제 코드와 교차 배치됩니다.

## 크로스 플랫폼 실행 파일 빌드 (`judecca-selfhost 1.1.0`)

| 타깃 | 별칭 | 출력 형식 |
|---|---|---|
| `linux-x86_64` (기본값) | — | Linux x86-64 ELF64 |
| `windows-x86_64` | — | Windows x86-64 PE32+ (`.exe`) |
| `aarch64-linux` | `linux-arm64` | AArch64 정적 Linux ELF64 (순수 JUDECCA ARM64 백엔드) |
| `aarch64-macos` | `macos-arm64` | Apple Silicon ARM64 Mach-O 64-bit (순수 JUDECCA ARM64 백엔드) |

### Linux x86-64 ELF64
```bash
./judecca-selfhost build app.jds --fir -o app_linux
./app_linux
```

### Windows PE32+ `.exe` (Linux에서 직접 크로스 컴파일 — MinGW 불필요)
```bash
./judecca-selfhost build app.jds --fir --target windows-x86_64 -o app.exe
file app.exe
# app.exe: PE32+ executable for MS Windows 6.00 (console), x86-64, 2 sections
```

### AArch64 정적 Linux ELF64 (`--target aarch64-linux` / `linux-arm64`)
```bash
./judecca-selfhost build app.jds --fir --target aarch64-linux -o app_arm64_linux
# 별칭: --target linux-arm64
file app_arm64_linux
# app_arm64_linux: ELF 64-bit LSB executable, ARM aarch64, version 1 (SYSV), statically linked
```

### Apple Silicon ARM64 Mach-O 64-bit (`--target aarch64-macos` / `macos-arm64`)
```bash
./judecca-selfhost build app.jds --fir --target aarch64-macos -o app_arm64_macos
# 별칭: --target macos-arm64
file app_arm64_macos
# app_arm64_macos: Mach-O 64-bit arm64 executable
```

## 2-of-2 실시간 서버 리스 바인딩 (`firl-serve` + `--fir-lease`)

오프라인 실행을 암호학적으로 불가능하게 만들어야 하는 온라인 전용 또는 라이선스 소프트웨어의 경우, 빌드를 실시간 `FIRL:` TCP 리스 서버에 바인딩할 수 있습니다.

### 1단계: `FIRL:` 리스 서버 시작
```bash
KEY="$(printf '%02x' $(seq 1 32))"
./judecca-selfhost firl-serve --bind 127.0.0.1:9443 --key-hex "$KEY" &
```

### 2단계: 리스 바인딩 실행 파일 빌드
```bash
./judecca-selfhost build app.jds --fir \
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
