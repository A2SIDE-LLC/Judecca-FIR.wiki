[日本語](Tools-and-IDE-ja) · [English](Tools-and-IDE) · **한국어**

# 도구, IDE 및 셀프 호스팅 (`v1.2.0`)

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

## Web Studio (`tools/fir-studio/studio.py`)

브라우저에서 코드를 작성하고 5계층 전체로 실시간 트랜스파일하며 스니펫을 실행할 수 있는 경량 로컬 웹 플레이그라운드입니다.

```bash
python3 tools/fir-studio/studio.py
```

## 100% Rust-Free 셀프 호스팅 (`compiler-self/`)

`v1.2.0` 기준으로 `main` 브랜치에는 **Rust 파일이 0개**입니다. 전체 컴파일러가 **20개의 순수 `.jud` 모듈(860개 컴파일 함수, 5대 타깃: Linux x86_64 ELF64, Windows PE32+ `.exe`, ARM64 Linux ELF64, Apple Silicon ARM64 Mach-O, WebAssembly 1.0 `.wasm`)**로 작성되어 있으며, 바이트 단위로 동일한 단독 바이너리(`2.0 MB`, `libc.so.6` 단일 의존성)로 스스로 재빌드할 수 있습니다.

| 포렌식 검증 항목 | 검증 결과 (`v1.2.0`) |
|---|---|
| `ldd judeccaFIR` | `libc.so.6` 단일 의존성 |
| `nm -C` Rust 심볼 | **0** (순수 `judecca_fn_*` 함수 `860`개) |
| `strings` Rust 흔적 | **0** |
| 자가 재빌드 고정점 (`a -> b`) | `sha256(a) == sha256(b)` (비트 단위 완전 일치) |
| `rustc`/`cargo` 트랩 테스트 (`exit 99`) | **호출 0회** |

### 컴파일러 재빌드 및 전체 8개 테스트 스위트 실행 (Rust 0%)

```bash
make download-seed   # fetches v1.2.0 judeccaFIR (2.0 MB)
make selfhost        # rebuilds ./judeccaFIR from compiler-self/*.jud
make test            # runs tests/run_tests.sh (all 8 E2E tests in ~12s)
```

> **부트스트랩 이력:** 원본 Rust 스테이지 0 컴파일러, 독립 시맨틱 오라클(`oracle_run`), 그리고 151개 Cargo 유닛 테스트는 [`bootstrap-rust`](https://github.com/A2SIDE-LLC/Judecca-FIR/tree/bootstrap-rust) 브랜치에 그대로 보존되어 있습니다.

## 라이선스

Judecca FIR는 **MIT 라이선스**로 배포되며 개인, 오픈소스, 상업적 용도 모두 완전 무료입니다.
