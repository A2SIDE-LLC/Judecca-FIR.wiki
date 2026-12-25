[日本語](Tools-and-IDE-ja) · [English](Tools-and-IDE) · **한국어**

# 도구, IDE 및 셀프 호스팅 (`v1.6.0`)

## 내장 네이티브 컴파일러 스튜디오 (`judeccaFIR gui`) & 대화형 마법사 (`judeccaFIR`)

`v1.3.3`~`v1.4.0`부터 단독 바이너리 안에 **네이티브 데스크톱 컴파일러 스튜디오**와 **입문자용 대화형 터미널 마법사**가 기본 내장됩니다. 브라우저도, GUI 라이브러리 정적 링크도 필요 없습니다(`ldd`는 여전히 `libc.so.6`만 표시하며, X11과 Cairo/PangoCairo는 실행 시 `dlopen`으로 로드하고 미설치 시 비트맵으로 폴백합니다).

```bash
./judeccaFIR gui                # 네이티브 OS 창 (4개 탭: Workspace, Templates, 2FA, OTP & QR)
./judeccaFIR gui --size 1200x760
./judeccaFIR gui --web          # 헤드리스 서버용 로컬호스트 웹 모드
./judeccaFIR                    # 대화형 TTY 마법사 (TTY에서 자동 실행, 비-TTY는 Usage: 출력)
./judeccaFIR --help             # 전체 CLI 도움말 (-h / help)
```

> [!TIP]
> 에디터 단축키(`Ctrl+S`/`Ctrl+B`/`Ctrl+R`), 타깃 선택, 타일링 WM 반응형 레이아웃, 실시간 2FA 및 오프라인 QR/TOTP 검증은 **[네이티브 스튜디오 & 대화형 마법사](Native-Studio-and-Wizard-ko)**에서 자세히 확인할 수 있습니다.

## 내장 Rust 0% LSP 3.17 서버 (`judeccaFIR lsp`)

`judeccaFIR`는 **JSON-RPC 2.0 stdio**로 통신하는 Rust 0% **Language Server Protocol (LSP) 3.17** 서버를 기본 내장합니다. 별도의 외부 언어 서버 바이너리 없이 **VS Code**, **IntelliJ**, **Neovim**, **Zed**에서 바로 사용할 수 있습니다.

```bash
./judeccaFIR lsp
```

### 지원 LSP 기능
| 기능 | 설명 |
|---|---|
| **실시간 진단 (Diagnostics)** | `didOpen` / `didChange` 시 문법·의미 검사를 거쳐 `E1001`–`E1005` 및 엄격 진단(`file:line:col`, `E3001` 인자 수, `E3002` 미정의 변수)을 실시간 제공 |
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

저장소에는 JUDECCA의 5계층 문법을 모두 지원하는 VS Code 확장 프로그램이 기본 들어 있습니다.
- `.jds`, `.jai`, `.jud`, `.j9`용 TextMate 문법 강조
- `./judeccaFIR check <file> --json` 기반 실시간 진단
- `./judeccaFIR fmt <file> --write` 기반 표준 포매팅
- 계층 간 트랜스파일 및 Ghost 스텔스 파일 검사 명령

### 구조화 JSON 진단 및 엄격한 의미 검사 (`v1.5.2`)
```bash
./judeccaFIR check app.jds --json
# {"ok":true,"path":"app.jds","functions":["mix","main"],"digest":"c5f3cb6341fb5abc"}
```
`v1.5.2`에서는 `check`, `build`, `run`(`runtime/fir_surface_desugar.c` 연동)이 아래 검사를 엄격히 적용합니다.
- **정확한 `file:line:col` 구문 오류 위치** 출력(기존 범용 메시지 `1:1: surface normalization failed` 대체).
- **엄격한 호출 인자 개수 검사 (`E3001`)**: `fn add(a, b)`에 `add(1)`을 호출하는 등 인자 수 불일치를 `check`와 `build` 양쪽에서 감지합니다.
- **엄격한 렉시컬 스코프 미정의 변수 검사 (`E3002`)**: C 코드젠으로 넘어가기 전 `check` 단계에서 `nope` 같은 미정의 식별자를 즉시 보고합니다.

### 정적 저엔트로피 비밀 보안 감사 (`judeccaFIR security-audit`, `v1.6.0`)
`v1.6.0`에서는 Tier 1 오프라인 빌드에 들어가기 전에 `<= 16-bit` 비밀 상등 비교(`W4001` 경고 / `--strict-secret-entropy` 시 `E4001` 오류)를 사전에 찾아내는 정적 보안 감사 명령이 추가되었습니다.
```bash
./judeccaFIR security-audit app.jds
./judeccaFIR security-audit app.jds --json

# 빌드 시 저엔트로피 비밀 비교를 오류(E4001)로 강제 차단
./judeccaFIR build app.jds --fir --strict-secret-entropy -o app_hardened
```
- `u8 == 173` 같은 작은 도메인 비밀 검사는 오프라인 전수 탐색 수학 자체를 깰 수 없으므로, `>= 64-bit` 고엔트로피 비밀 사용 또는 서버 측 Tier 3 `--fir-enclave` 전환을 안내합니다.

## 내장 RFC 8032 Ed25519 릴리스 서명 (`sig-keygen` / `sig-sign` / `sig-verify`, `v1.6.0`)

외부 암호 라이브러리 없이(`libc.so.6` 단일 의존성) RFC 8032 Ed25519 키 생성, 아티팩트 서명, 검증을 기본 내장합니다. 공식 `v1.6.0` 릴리스 타르볼과 `SHA256SUMS.txt`는 모두 `.sig` 파일과 함께 배포됩니다.

```bash
# 1. Ed25519 키쌍 생성 (비밀키 0600)
./judeccaFIR sig-keygen --key-out release.sk --pub-out release.pk

# 2. 아티팩트 또는 SHA256SUMS.txt 서명
./judeccaFIR sig-sign   SHA256SUMS.txt release.sk SHA256SUMS.txt.sig

# 3. 공개키로 서명 검증 (변조 시 0이 아닌 코드로 페일 클로즈)
./judeccaFIR sig-verify SHA256SUMS.txt SHA256SUMS.txt.sig "$(cat release.pk)"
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

## 포렌식 워터마크 추적 (`judeccaFIR firl-trace-watermark`, `v1.4.11` / 128비트 Tardos `v1.4.16`)

Tier 2 네이티브 스트리밍 V5(`FBN5`) 또는 웹 WASM V5(`FWM5`) 빌드를 배포할 때 `firl-serve`와 `firl-web-serve`는 서버 RAM에서 각 페이로드에 **128개 이진 Tardos 공모 저항 핑거프린트 사이트**(`v1.4.16`: 암호화된 `FBN5` Poly-VM 바이트코드의 이중 옵코드 변형 `ADD`/`ADD_B`, `XOR`/`XOR_B`, `SUB`/`SUB_B`; `FWM5` WASM의 128개 실시간 비밀-쌍 사이트)를 각인합니다. 두 고객(Alice + Bob)이 공모해 사본을 비교하고 서로 다른 바이트를 모두 지우거나 뒤섞더라도 실행이 유지되는 한 약 64개의 동일 위치가 온전히 살아남으며, `firl-trace-watermark`가 단독 유출과 2인 공모 유출 모두 정수 Z-점수(`Z >= +3.80σ`, `libm` 미사용, 무고한 사용자 오탐 제로)로 특정해 즉시 폐기할 수 있습니다:

```bash
./judeccaFIR firl-trace-watermark leaked_dump.bin --tokens tokens.txt
./judeccaFIR firl-trace-watermark leaked_app.wasm --users users.txt
```

## 100% Rust-Free 셀프 호스팅 (`compiler-self/`), `--forge-seed` & Variant Forge (`v1.6.0`)

`v1.6.0` 기준으로 `main` 브랜치에는 **Rust 파일이 0개**이며 컴파일러 코어는 **LLVM 미사용**입니다. 전체 컴파일러가 **순수 `.jud` 모듈(런타임 검증이 완료된 Linux x86_64 ELF64 및 WebAssembly 1.0 `.wasm`, `v1.6.0` 실제 실행 가능 Windows PE32+ `.exe` 및 AArch64 Linux ELF64 크로스 컴파일, Apple Silicon ARM64 Mach-O용 실험적/스텁 컨테이너 출력)**로 작성되어, 바이트 단위로 동일한 단독 바이너리(`libc.so.6` 단일 의존성; `--forge-seed`·`--variant` 없는 공식 빌드는 공개 SHA-256 재현 검증을 위해 모든 사용자에게 100% 비트 동일하며, `--variant` `.jvar` Mode A/B 및 `--forge-seed` 빌드는 구조 고유 비공개 컴파일러를 합성하면서도 해당 청사진·시드의 `B1 == B2` 고정점을 검증)로 스스로 재빌드할 수 있습니다. *(참고: 네이티브 Linux `--fir` 및 `--with-stdlib` 빌드는 코드를 임시 C(`0600`)로 내려보낸 뒤 시스템 `cc`로 컴파일하며, 실제 Windows/AArch64 크로스 타깃은 `x86_64-w64-mingw32-gcc` / `aarch64-linux-gnu-gcc`를 사용합니다.)*

| 포렌식 검증 항목 | 검증 결과 (`v1.6.0`) |
|---|---|
| `ldd judeccaFIR` | `libc.so.6` 단일 의존성 (GUI·암호·Ed25519·LLVM 정적 링크 0) |
| `nm -C` Rust 심볼 | **0** (순수 `judecca_fn_*` 셀프 호스팅 함수) |
| `strings` Rust 흔적 | **0** |
| 공식 자가 재빌드 고정점 (`B1 == B2`) | `sha256(B1) == sha256(B2)` = `308d6a18b7670c611a2732c0656a053ea65937593064537902556356441874a7` (비트 단위 완전 일치 공개 재현 빌드 + Ed25519 `.sig` 서명 검증) |
| 단조 / 변형 컴파일러 고정점 (`--forge-seed` / `--variant`) | 지정 시드·`.jvar` 청사진별 `sha256(B1) == sha256(B2)` (구조 고유 비공개 빌드 도구 · 외부 배포 금지) |
| `rustc`/`cargo` 트랩 테스트 (`exit 99`) | **호출 0회** |

### 컴파일러 재빌드 · 변형 생성 및 전체 테스트 스위트 실행 (Rust 0%)

```bash
make download-seed   # v1.6.0 judeccaFIR 단독 바이너리 다운로드
make selfhost        # compiler-self/*.jud에서 ./judeccaFIR 자가 재빌드 (공식 B1 == B2)
make test            # tests/run_tests.sh 전체 E2E 테스트 실행

# Variant Forge: 비공개 0600 .jvar 청사진 -> Mode A 컴파일러 또는 Mode B 파생 언어 생성
./judeccaFIR variant-init my_secret.jvar --topology auto --hash auto --bc-framing auto --wrap-steps 6 --mix-rounds 4
./judeccaFIR selfc build-standalone ./my_compiler --variant my_secret.jvar
./judeccaFIR spawn-variant --variant my_secret.jvar --name nova --ext .nv --dialect auto --out-dir ./nova-lang

# v1.5.1–v1.6.0 선택적 함수 가상화, VM 성능 제어 및 경계 강화 (순정 및 변형 컴파일러 모두 지원)
./my_compiler build app.jds --fir --fir-only check_license,verify_key -o app_selective
./my_compiler build app.jds --fir --fir-exclude render_frame -o app_fast_render
./my_compiler build app.jds --fir --vm-fast -o app_vm_fast   # 보호 리프 헬퍼 인라이닝 & #0번째 호출 봉인 키 스케줄 캐시 포함
./my_compiler build app.jds --fir --strict-secret-entropy --anti-step -o app_guarded
./my_compiler build app.jds --fir --wrap-every-op -o app_wrap_all

# 또는 경량 --forge-seed 절차적 합성 (※ ./my_judeccaFIR는 외부 배포 금지)
./judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed auto --key-out my_forge.seed
./my_judeccaFIR --version
# -> judeccaFIR 1.6.0 (forge=<8-hex>, synth=W4H128, ...)
```

> [!IMPORTANT]
> `./my_judeccaFIR`, `./my_compiler`, 그리고 Mode B 파생 컴파일러에는 구조 상수가 내장되므로 **비공개 빌드 도구**로 관리하고 `.jvar` 청사진과 함께 외부에 배포하지 마세요. Mode A + Mode B 비공개 컴파일러·VM·파생 언어 생성(4종 VM 토폴로지 `T0`–`T3`, `v1.5.1` 기본 경계 래핑 4..8단계 `wrap_chain` & `--wrap-every-op` 옵트인, 3종 해시 패밀리 `H0`–`H2` + 2..8회 `mix_chain`, 4종 바이트코드 프레이밍, 커스텀 와이어·컨테이너 매직 및 `Judecca`/`FIR` 문자열 `0`개, 상시 ON 산술 슈퍼-옵코드 `MUL_IMM`/`ADD_IMM_S`/`MOD_IMM` & 분기 없는 고속 경로, 옵트인 `--vm-fast` / `FIR_VM_FAST=1`(`v1.5.2` 보호 리프 헬퍼 인라이닝 & `#0`번째 호출 봉인 키 스케줄 캐시 포함), 선택적 `--fir-only`/`--fir-exclude`와 정직한 속도 대 보안 트레이드오프)은 **[Judecca Variant Forge](Variant-Forge-ko)**를, `--forge-seed` 절차적 합성과 `.j9` 컴파일러 도메인 바인딩은 **[Personal Forge (`FIRF1`) & `--forge-seed`](Personal-Forge-ko)**를 참고하세요.

> [!NOTE]
> **부트스트랩 이력:** 원본 Rust 스테이지 0 컴파일러, 독립 시맨틱 오라클(`oracle_run`), 그리고 151개 Cargo 유닛 테스트는 [`bootstrap-rust`](https://github.com/A2SIDE-LLC/Judecca-FIR/tree/bootstrap-rust) 브랜치에 보존했습니다.

## 라이선스

Judecca FIR는 **MIT 라이선스**로 배포되며 개인, 오픈소스, 상업적 용도 모두 완전 무료입니다.
