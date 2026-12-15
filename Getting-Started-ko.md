[日本語](Getting-Started-ja) · [English](Getting-Started) · **한국어**

# 시작하기 (`v1.3.0` — Rust 불필요)

## 사전 요구 사항

- **필수**:
  - 네이티브 실행 파일 링크 및 자가 재빌드를 위한 표준 C 링커(`cc` / `gcc` 또는 `clang`)가 설치된 Linux x86-64 환경.
  - **Rust 툴체인(`rustc` / `cargo`)과 LLVM은 필요하지 않습니다.**
- **선택**:
  - `libSDL2-2.0.so.0` (Linux): 실시간 60 FPS GUI 창 출력용(`examples/galaga.jds`, 미설치 시 헤드리스 PPM 모드로 자동 전환).

## 1. `v1.3.0` 단독 컴파일러 다운로드 (2.2 MB)

```bash
git clone https://github.com/A2SIDE-LLC/Judecca-FIR.git
cd Judecca-FIR
make download-seed
./judeccaFIR --version
# -> judeccaFIR 1.3.0
```

또는 Linux x86-64 릴리스 아카이브를 직접 내려받을 수 있습니다(`2.2 MB`, `libc.so.6` 단일 의존성, Rust 문자열 `0`, `B1 == B2` 고정점 `77900d6e...`):

```bash
curl -LO https://github.com/A2SIDE-LLC/Judecca-FIR/releases/download/v1.3.0/judeccaFIR-v1.3.0-linux-x86_64.tar.gz
tar -xzf judeccaFIR-v1.3.0-linux-x86_64.tar.gz
```

> **참고:** 초기 Rust 스테이지 0 부트스트랩 시드가 필요하다면 [`bootstrap-rust`](https://github.com/A2SIDE-LLC/Judecca-FIR/tree/bootstrap-rust) 브랜치에 그대로 보관되어 있습니다.

## 2. 60초 퀵스타트

### `.jds` 프로그램 실행하기
```bash
cat > hello.jds <<'JDS'
word u8;

fn mix(a: word, b: word) -> word {
    return (a + b * 2) % 251;
}

fn main() -> word {
    return mix(8, 17);
}
JDS

./judeccaFIR check hello.jds --json
./judeccaFIR run hello.jds --function main --print-result
# Output: 42
```

### 보호된 약 15 KB Linux ELF64 또는 Windows PE32+ `.exe` 컴파일 (`--fir`)
```bash
# Linux ELF64
./judeccaFIR build hello.jds --fir -o hello_fir
./hello_fir; echo "exit=$?"
# exit=42

# Cross-compile Windows PE32+ (.exe) directly on Linux — no MinGW needed!
./judeccaFIR build hello.jds --fir --target windows-x86_64 -o hello.exe
file hello.exe
# hello.exe: PE32+ executable for MS Windows 6.00 (console), x86-64, 2 sections
```

### Zero-LLVM WebAssembly 1.0 (`.wasm`) 브라우저 번들 빌드 (`--target wasm32`)
```bash
# 순수 .jds -> 약 455 B–955 B .wasm 바이너리
./judeccaFIR build examples/wasm_math.jds --target wasm32 -o wasm_math.wasm

# JS 친화적 .jjs -> app.wasm + loader.js + index.html
./judeccaFIR build examples/web_demo.jjs --target wasm32 --web-out dist_web
```

### C 코드 0줄 순수 `.jds` Galaga 아케이드 게임 빌드 및 실행 (약 40 KB)
```bash
make galaga
./galaga
```

### 컴파일러 자체 재빌드 (Rust 0%) 및 전체 8개 테스트 실행
```bash
make selfhost
make test
```

## CLI 명령어 레퍼런스 (`judeccaFIR 1.3.0`)

| 명령어 | 설명 |
|---|---|
| `judeccaFIR --version` | 단독 컴파일러 버전 출력 (`judeccaFIR 1.3.0`) |
| `judeccaFIR init <dir>` | 새 `.jds` 스타터 프로젝트 스캐폴딩 생성 |
| `judeccaFIR styx <init\|add\|remove\|install\|list\|build\|run\|publish\|search>` | `judecca.toml` / `judecca.lock` 및 기본 레지스트리 `https://jud.a2side.com` 지원 제로 의존성 패키지 매니저 (호환 별칭 `pkg`, 상세: [패키지 매니저](Package-Manager-ko)) |
| `judeccaFIR lsp` | JSON-RPC 2.0 stdio 기반 Rust 0% 내장 LSP 3.17 서버 (진단 `E1001`–`E1005`, 호버, 정의 이동, 자동 완성, `documentSymbol`, 상세: [도구 및 IDE](Tools-and-IDE-ko)) |
| `judeccaFIR check <file> [--json]` | 문법 검사 및 IDE용 구조화 JSON 진단 정보 출력 |
| `judeccaFIR fmt <file> [-w\|--write]` | 표준 `.jds` 포매터 |
| `judeccaFIR run <file> [--with-stdlib] [--function <name>] [--print-result]` | `.jds` / `.jai` / `.jud` / `.j9` 컴파일 및 실행 |
| `judeccaFIR build <file> [--with-stdlib] [--function <name>] [--embed-note <text>\|--embed-note-file <path>] [--sym-dict <file>] -o <out>` | 네이티브 ELF64 실행 파일 빌드 (선택적으로 표준 라이브러리 런타임, `JNOTE1` 메타데이터 노트, 1:1 내부 심볼 사전 리매핑 적용) |
| `judeccaFIR build <file> --fir [--fir-on-the-fly] [--shield=max\|stealth] [--enc-strings] [--2fa-local\|--2fa-discord] [--target linux-x86_64\|windows-x86_64\|aarch64-linux\|aarch64-macos] [--fir-lease <host:port> --fir-key-hex <64-hex>] -o <out>` | FIR2 Speck128으로 보호된 Linux/Windows x86-64, AArch64 Linux ELF64 또는 Apple Silicon ARM64 Mach-O 바이너리 빌드 (`--fir-on-the-fly`로 네이티브 휘발 소거, `--shield=max\|stealth`로 컴파일 타임 XOR 문자열 암호화 + 런타임 `0xCC`/INT3·`TracerPid` 무음 디코이 가드 활성화, 상세: [FIR2 Shield 및 서버 리스](FIR2-Shield-and-Server-Lease-ko)) |
| `judeccaFIR build <file.jds\|file.jjs> --target wasm32 [--fir-shield] [-o <out.wasm> \| --web-out <dir>]` | Zero-LLVM WebAssembly 1.0 `.wasm` 바이너리(약 455 B–955 B) 또는 `app.wasm` + `loader.js` + `index.html` 번들 생성 (`--fir-shield`로 옵트인 Speck128/128 온더플라이 복호화 + 제로 와이프 활성화, 상세: [WebAssembly 1.0 및 `.jjs`](WebAssembly-and-JJS-ko)) |
| `judeccaFIR transpile <in> <jud\|j9\|ghost> <out>` | 문법 계층 간 무손실 변환 |
| `judeccaFIR forge-seal <real> <decoy> <seed64hex> <out.j9>` | 실행 가능한 디코이 `.j9` 내부에 실제 소스를 비가시적으로 봉인 |
| `judeccaFIR forge-unseal <sealed.j9> <seed64hex> <out>` | `.j9` 봉인 해제 (소유자 시드일 경우 실제 소스, 그 외에는 디코이 복원) |
| `judeccaFIR forge-bind` / `forge-unbind` | (`v1.3.0`) 함수·리터럴 단위 비선형 `SplitMix64` 소스 바인딩 및 복원 |
| `judeccaFIR forge-2fa-init` | (`v1.3.0`) 오프라인 로컬 2FA 볼트 초기화 (RFC 6238 TOTP + 10,000라운드 PIN HMAC-SHA256; `--2fa-local` 또는 Discord `--2fa-discord`와 함께 사용) |
| `judeccaFIR poly-vm <seed-hex>` | (`v1.3.0`) `<seed-hex>` 기반 46-옵코드 Fisher-Yates 다형성 VM 순열 생성 |
| `judeccaFIR bindgen <header.h> <libname> [-o out.jds]` | (`v1.3.0`) C 헤더 파일에서 `.jds` 동적 FFI 바인딩 자동 생성 (상세: [동적 FFI, OpenGL 3D 및 Vulkan](FFI-OpenGL-and-Vulkan-ko)) |
| `judeccaFIR firl-serve --bind <addr:port> --key-hex <64-hex> [--require-nonce] [--max-requests N]` | `FIRL:` 2-of-2 TCP 리스 서버 시작 (`--require-nonce`로 세션 난스 필수 검증) |
| `judeccaFIR firl-web-serve --bind <addr:port> --key-hex <64-hex> --origin <origin> [--ttl <sec>] [--rate-limit <n>]` | 브라우저용 `FIRL:` 웹 리스 서버 시작 (SplitMix64 증명, OS CSPRNG IP 바인딩 난스, HTTP/FIRL 스머글링 차단, 상수 시간 `fir_ct_eq`, 5초 Slowloris 데드라인, IP별 HTTP 429 속도 제한) |
| `judeccaFIR selfc build-standalone <out> [--self-dir <dir>] [--driver-c <file>]` | `compiler-self/*.jud`로부터 `judeccaFIR` 자체를 Rust 0%로 재빌드 |
