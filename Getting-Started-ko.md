[日本語](Getting-Started-ja) · [English](Getting-Started) · **한국어**

# 시작하기 (`v1.2.0` — Rust 불필요)

## 사전 요구 사항

- **필수**:
  - 네이티브 실행 파일 링크 및 자가 재빌드를 위한 표준 C 링커(`cc` / `gcc` 또는 `clang`)가 설치된 Linux x86-64 환경.
  - **Rust 툴체인(`rustc` / `cargo`)과 LLVM은 필요하지 않습니다.**
- **선택**:
  - `libSDL2-2.0.so.0` (Linux): 실시간 60 FPS GUI 창 출력용(`examples/galaga.jds`, 미설치 시 헤드리스 PPM 모드로 자동 전환).

## 1. `v1.2.0` 단독 컴파일러 다운로드 (2.0 MB)

```bash
git clone https://github.com/A2SIDE-LLC/Judecca-FIR.git
cd Judecca-FIR
make download-seed
./judeccaFIR --version
# -> judeccaFIR 1.2.0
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

## CLI 명령어 레퍼런스 (`judeccaFIR 1.2.0`)

| 명령어 | 설명 |
|---|---|
| `judeccaFIR --version` | 단독 컴파일러 버전 출력 (`judeccaFIR 1.2.0`) |
| `judeccaFIR init <dir>` | 새 `.jds` 스타터 프로젝트 스캐폴딩 생성 |
| `judeccaFIR pkg <init\|add\|remove\|install\|list\|build\|run>` | `judecca.toml` / `judecca.lock` 기반 제로 의존성 패키지 매니저 (상세: [패키지 매니저](Package-Manager-ko)) |
| `judeccaFIR check <file> [--json]` | 문법 검사 및 IDE용 구조화 JSON 진단 정보 출력 |
| `judeccaFIR fmt <file> [-w\|--write]` | 표준 `.jds` 포매터 |
| `judeccaFIR run <file> [--with-stdlib] [--function <name>] [--print-result]` | `.jds` / `.jai` / `.jud` / `.j9` 컴파일 및 실행 |
| `judeccaFIR build <file> [--with-stdlib] [--function <name>] -o <out>` | 네이티브 ELF64 실행 파일 빌드 (선택적으로 표준 라이브러리 런타임 포함) |
| `judeccaFIR build <file> --fir [--target linux-x86_64\|windows-x86_64\|aarch64-linux\|aarch64-macos] [--fir-lease <host:port> --fir-key-hex <64-hex>] -o <out>` | FIR2 Speck128으로 보호된 Linux/Windows x86-64, AArch64 Linux ELF64 또는 Apple Silicon ARM64 Mach-O 바이너리 빌드 |
| `judeccaFIR build <file.jds\|file.jjs> --target wasm32 [-o <out.wasm> \| --web-out <dir>]` | Zero-LLVM WebAssembly 1.0 `.wasm` 바이너리(약 455 B–955 B) 또는 `app.wasm` + `loader.js` + `index.html` 번들 생성 (상세: [WebAssembly 1.0 및 `.jjs`](WebAssembly-and-JJS-ko)) |
| `judeccaFIR transpile <in> <jud\|j9\|ghost> <out>` | 문법 계층 간 무손실 변환 |
| `judeccaFIR forge-seal <real> <decoy> <seed64hex> <out.j9>` | 실행 가능한 디코이 `.j9` 내부에 실제 소스를 비가시적으로 봉인 |
| `judeccaFIR forge-unseal <sealed.j9> <seed64hex> <out>` | `.j9` 봉인 해제 (소유자 시드일 경우 실제 소스, 그 외에는 디코이 복원) |
| `judeccaFIR firl-serve --bind <addr:port> --key-hex <64-hex> [--max-requests N]` | `FIRL:` 2-of-2 TCP 리스 서버 시작 |
| `judeccaFIR selfc build-standalone <out> [--self-dir <dir>] [--driver-c <file>]` | `compiler-self/*.jud`로부터 `judeccaFIR` 자체를 Rust 0%로 재빌드 |
