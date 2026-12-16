[日本語](Tools-and-IDE-ja) · [English](Tools-and-IDE) · **한국어**

# 도구, IDE 및 셀프 호스팅 (`v1.3.2`)

## 내장 Rust 0% LSP 3.17 서버 (`judeccaFIR lsp`)

`judeccaFIR`는 **JSON-RPC 2.0 stdio**로 통신하는 Rust 0% **Language Server Protocol (LSP) 3.17** 서버를 기본 내장합니다. 별도의 외부 언어 서버 바이너리 없이 **VS Code**, **IntelliJ**, **Neovim**, **Zed**에서 바로 사용할 수 있습니다.

```bash
./judeccaFIR lsp
```

### 지원 LSP 기능
| 기능 | 설명 |
|---|---|
| **실시간 진단 (Diagnostics)** | `didOpen` / `didChange` 시 문법·의미 검사를 수행하여 `E1001`–`E1005` 진단을 실시간 제공 |
| **호버 (`textDocument/hover`)** | 함수 시그니처, 타입 및 내장 함수 문서를 호버로 표시 |
| **정의 이동 (`textDocument/definition`)** | 함수, 구조체, 변수 선언 위치로 즉시 이동 |
| **자동 완성 (`textDocument/completion`)** | 키워드, 사용자 정의 심볼, 표준 라이브러리 내장 함수 자동 완성 |
| **문서 심볼 (`textDocument/documentSymbol`)** | 에디터 아웃라인 및 심볼 탐색용 함수·선언 트리 제공 |
| **입력 보안 강화 (`v1.2.7–v1.2.8`)** | 수신 JSON-RPC 프레임에 JSON 재귀 깊이 상한(`64`) 및 최대 메시지 크기 제한(`32 MiB`) 강제 |

### 에디터 연동 (VS Code / IntelliJ / Neovim / Zed)
- **VS Code**: 기본 제공되는 `editors/vscode-judecca/` 확장 프로그램이 `judeccaFIR lsp`와 자동 연동됩니다.
- **Neovim (`nvim-lspconfig` / `vim.lsp.start`)**: `.jds`, `.jjs`, `.jai`, `.jud`, `.j9` 파일에 `cmd = { "judeccaFIR", "lsp" }`를 지정합니다.
- **Zed / IntelliJ**: stdio 기반 커스텀 LSP 서버 명령으로 `judeccaFIR lsp`를 등록합니다.

## VS Code 확장 프로그램 (`editors/vscode-judecca/`)

저장소에는 JUDECCA의 5계층 문법을 모두 지원하는 바로 사용 가능한 VS Code 확장 프로그램이 포함되어 있습니다.
- `.jds`, `.jai`, `.jud`, `.j9`용 TextMate 문법 강조
- `./judeccaFIR check <file> --json` 기반 실시간 진단
- `./judeccaFIR fmt <file> --write` 기반 표준 포매팅
- 계층 간 트랜스파일 및 Ghost 스텔스 파일 검사 명령

### 구조화 JSON 진단
```bash
./judeccaFIR check app.jds --json
# {"ok":true,"path":"app.jds","functions":["mix","main"],"digest":"c5f3cb6341fb5abc"}
```

## C 헤더 자동 FFI 바인딩 생성기 (`judeccaFIR bindgen`, `v1.3.0`)

외부 도구 없이 C 헤더 파일(`.h`)로부터 `.jds` 동적 FFI 바인딩을 자동 생성합니다.

```bash
./judeccaFIR bindgen <header.h> <libname> [-o out.jds]

# 예: 공유 라이브러리 헤더로부터 .jds 바인딩 생성
./judeccaFIR bindgen /usr/include/math.h libm.so.6 -o math_ffi.jds
```

- `<header.h>`의 C 함수 선언을 자동 파싱하여 제로 정적 링크 아키텍처를 유지한 채 `<libname>` 대상 `ffi_open` / `ffi_sym` / `ffi_call*` 래퍼를 출력합니다 (상세: [동적 FFI, OpenGL 3D 및 Vulkan](FFI-OpenGL-and-Vulkan-ko)).
- `-o out.jds`를 생략하면 생성된 `.jds` 코드를 표준 출력으로 출력합니다.

## Web Studio (`tools/fir-studio/studio.py`)

브라우저에서 코드를 작성하고 5계층 전체로 실시간 트랜스파일하며 스니펫을 실행할 수 있는 경량 로컬 웹 플레이그라운드입니다.

```bash
python3 tools/fir-studio/studio.py
```

## 100% Rust-Free 셀프 호스팅 (`compiler-self/`)

`v1.3.2` 기준으로 `main` 브랜치에는 **Rust 파일이 0개**입니다. 전체 컴파일러가 **20개의 순수 `.jud` 모듈(860개 컴파일 함수, 5대 타깃: Linux x86_64 ELF64, Windows PE32+ `.exe`, ARM64 Linux ELF64, Apple Silicon ARM64 Mach-O, WebAssembly 1.0 `.wasm`)**로 작성되어 있으며, 바이트 단위로 동일한 단독 바이너리(`2.2 MB`, `libc.so.6` 단일 의존성)로 스스로 재빌드할 수 있습니다.

| 포렌식 검증 항목 | 검증 결과 (`v1.3.2`) |
|---|---|
| `ldd judeccaFIR` | `libc.so.6` 단일 의존성 |
| `nm -C` Rust 심볼 | **0** (순수 `judecca_fn_*` 함수 `860`개) |
| `strings` Rust 흔적 | **0** |
| 자가 재빌드 고정점 (`B1 == B2`) | `sha256(B1) == sha256(B2)` (`8db93567...`, 비트 단위 완전 일치) |
| `rustc`/`cargo` 트랩 테스트 (`exit 99`) | **호출 0회** |

### 컴파일러 재빌드 및 전체 8개 테스트 스위트 실행 (Rust 0%)

```bash
make download-seed   # fetches v1.3.2 judeccaFIR (2.2 MB)
make selfhost        # rebuilds ./judeccaFIR from compiler-self/*.jud
make test            # runs tests/run_tests.sh (all 8 E2E tests in ~12s)
```

> **부트스트랩 이력:** 원본 Rust 스테이지 0 컴파일러, 독립 시맨틱 오라클(`oracle_run`), 그리고 151개 Cargo 유닛 테스트는 [`bootstrap-rust`](https://github.com/A2SIDE-LLC/Judecca-FIR/tree/bootstrap-rust) 브랜치에 그대로 보존되어 있습니다.

## 라이선스

Judecca FIR는 **MIT 라이선스**로 배포되며 개인, 오픈소스, 상업적 용도 모두 완전 무료입니다.
