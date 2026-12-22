[日本語](Getting-Started-ja) · [English](Getting-Started) · **한국어**

# 시작하기 (`v1.5.2` — Rust 불필요)

## 사전 요구 사항

- **필수**:
  - 표준 C 컴파일러/링커(`cc` / `gcc` 또는 `clang`)가 설치된 Linux x86-64 환경. 네이티브 Linux `--fir` 및 `--with-stdlib` 빌드는 코드를 임시 C 파일(`0600`)로 내려보낸 뒤 `cc`로 컴파일·링크합니다.
  - **컴파일러 코어에는 Rust 툴체인(`rustc` / `cargo`)과 LLVM이 필요하지 않습니다.**
- **선택**:
  - `libSDL2-2.0.so.0` (Linux): 실시간 60 FPS GUI 창 출력용(`examples/galaga.jds`, 미설치 시 헤드리스 PPM 모드로 자동 전환).

## 1. `v1.5.2` 단독 컴파일러 다운로드

```bash
git clone https://github.com/A2SIDE-LLC/Judecca-FIR.git
cd Judecca-FIR
make download-seed
./judeccaFIR --version
# -> judeccaFIR 1.5.2
```

또는 Linux x86-64 릴리스 아카이브를 직접 내려받을 수 있습니다(`--forge-seed`·`--variant` 미지정 — 공개 재현 검증을 위해 모든 사용자에게 100% 비트 동일, `libc.so.6` 단일 의존성, Rust 문자열 `0`, `B1 == B2` SHA-256 `7d9c9f601aa740a3cba10706db2c610c33e006ef903ebb6abebc18e406231087`):

```bash
curl -LO https://github.com/A2SIDE-LLC/Judecca-FIR/releases/download/v1.5.2/judeccaFIR-v1.5.2-linux-x86_64.tar.gz
curl -LO https://github.com/A2SIDE-LLC/Judecca-FIR/releases/download/v1.5.2/SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt --ignore-missing
tar -xzf judeccaFIR-v1.5.2-linux-x86_64.tar.gz
```

> [!NOTE]
> 초기 Rust 스테이지 0 부트스트랩 시드가 필요하다면 [`bootstrap-rust`](https://github.com/A2SIDE-LLC/Judecca-FIR/tree/bootstrap-rust) 브랜치에서 확인할 수 있습니다.

## 2. 60초 퀵스타트

### CLI 없이 바로 시작하기: 네이티브 스튜디오 & 대화형 마법사 (`v1.5.2`)
```bash
# 내장 네이티브 데스크톱 컴파일러 스튜디오 실행 (브라우저 불필요, libc.so.6 단일 링크)
./judeccaFIR gui

# 또는 입문자용 대화형 터미널 마법사 실행 (TTY에서 인자 없이 자동 실행)
./judeccaFIR

# 전체 CLI 도움말 출력
./judeccaFIR --help
```

> [!TIP]
> 네이티브 스튜디오에는 64 KiB 코드 에디터(`Ctrl+S`/`Ctrl+B`/`Ctrl+R`), 타깃 선택(`linux-x86_64`와 `wasm32`는 런타임 검증 완료, 비-Linux 네이티브 타깃은 실험적/스텁), 실시간 `--2fa-discord` 승인, 오프라인 ISO/IEC 18004 QR 및 TOTP 검증기가 모두 들어 있습니다. 자세한 내용은 [네이티브 스튜디오 & 대화형 마법사](Native-Studio-and-Wizard-ko)를 참고하세요.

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

> [!TIP]
> **`v1.5.2` 신규 기능 (`.jds` 표층 언어 및 엄격한 의미 진단):** `.jds`에서 제로 오버헤드 SROA `struct`/`impl` 메서드(`self`, 필드 접근·수정, 후행 쉼표), `enum`(`S::B` & `S.B`) + `match`(표현식·문장, `_`, `|`, 후행 쉼표, 검사 대상 1회 평가), 스택 스칼라 확장 고정 배열(`[0; 8]`, `[1, 2, 3, 4]`, `a[i]`, `a[i] = v`, `a.len()`, 최대 `N <= 64`, 경계 안전)과 `--with-stdlib` 없이도 동작하는 내장 동적 버퍼 `bytes_new_u16`/`bytes_get_u16`/`bytes_set_u16`/`bytes_len_u16`, 진정한 단락 평가 `&&`/`||`, `assert(cond)`(네이티브 및 `--fir`), 타입 인식 `print(...)`(`print("hello")`는 텍스트, `print(n)`은 정수 출력)을 모두 지원합니다. `word u64`/`word u8`은 부호 없는 랩어라운드 산술과 안전한 0 나눗셈(`7 / 0 == 0`)을 따르며, `check`/`build`/`run`이 정확한 `file:line:col` 구문 오류, 엄격한 호출 인자 수 검사(`E3001`), 렉시컬 스코프 미정의 변수 검사(`E3002`)를 제공합니다. 자세한 내용은 [JDS 언어 레퍼런스](JDS-Language-Reference-ko)를 참고하세요.

### 타깃별 빌드 (`--fir` / `--target`)
```bash
# Linux ELF64 (런타임 검증 완료)
./judeccaFIR build hello.jds --fir -o hello_fir
./hello_fir; echo "exit=$?"
# exit=42

# Windows PE32+ (.exe) 컨테이너 출력 (실험적/스텁 — 전체 런타임 검증 미완료)
./judeccaFIR build hello.jds --fir --target windows-x86_64 --allow-experimental-stub -o hello.exe
file hello.exe
# hello.exe: PE32+ executable for MS Windows 6.00 (console), x86-64, 2 sections
```

<details>
<summary><strong>5대 타깃 전체 빌드 예제 (bash &amp; fish)</strong></summary>

**bash**
```bash
./judeccaFIR build hello.jds --fir --target linux-x86_64   -o hello_linux
./judeccaFIR build hello.jds --fir --target windows-x86_64 --allow-experimental-stub -o hello.exe
./judeccaFIR build hello.jds --fir --target aarch64-linux  --allow-experimental-stub -o hello_arm64
./judeccaFIR build hello.jds --fir --target aarch64-macos  --allow-experimental-stub -o hello_macos
./judeccaFIR build hello.jds       --target wasm32         -o hello.wasm
```

**fish**
```fish
./judeccaFIR build hello.jds --fir --target linux-x86_64 -o hello_linux_x86_64
for t in windows-x86_64 aarch64-linux aarch64-macos
    ./judeccaFIR build hello.jds --fir --target $t --allow-experimental-stub -o "hello_$t"
end
./judeccaFIR build hello.jds --target wasm32 -o hello.wasm
```

</details>

### Zero-LLVM WebAssembly 1.0 (`.wasm`) 브라우저 번들 빌드 (`--target wasm32`)
```bash
# 순수 .jds -> 약 455 B–955 B .wasm 바이너리
./judeccaFIR build examples/wasm_math.jds --target wasm32 -o wasm_math.wasm

# JS 친화적 .jjs -> app.wasm + loader.js + index.html
./judeccaFIR build examples/web_demo.jjs --target wasm32 --web-out dist_web
```

### 순수 `.jds` Galaga 아케이드 게임 빌드 및 실행 (직접 작성한 C 없음, 약 40 KB)
```bash
make galaga
./galaga
```

### 컴파일러 자체 재빌드 (Rust 0%) · 비공개 변형 생성 (`.jvar`) 및 전체 8개 테스트 실행
```bash
# 공식 비트 동일 재빌드 (B1 == B2) 및 테스트 스위트
make selfhost
make test

# Variant Forge: 비공개 0600 청사진 -> Mode A 컴파일러 또는 Mode B 파생 언어 생성
./judeccaFIR variant-init my_secret.jvar --topology auto --hash auto --bc-framing auto --wrap-steps 6 --mix-rounds 4
./judeccaFIR selfc build-standalone ./my_compiler --variant my_secret.jvar
./judeccaFIR spawn-variant --variant my_secret.jvar --name nova --ext .nv --dialect auto --out-dir ./nova-lang

# 또는 경량 --forge-seed 절차적 합성 (※ ./my_judeccaFIR는 외부 배포 금지)
./judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed auto --key-out my_forge.seed
./my_judeccaFIR --version
# -> judeccaFIR 1.5.2 (forge=<8-hex>, synth=W4H128, ...)
```

## 3. 실전 엔드투엔드 레시피 (`v1.5.2`)

### 레시피 1: 제로 정적 링크 Vulkan 3D 앱 (`vk3d_light` + `vk3d_open` + `vk3d_key_down`)

`libc.so.6`와 `libm.so.6`에만 링크하면서 방향성 조명과 ASCII 키보드 입력을 사용하는 하드웨어 가속 Vulkan 1.x 3D 앱을 빌드합니다.

```bash
cat > vk_scene.jds <<'JDS'
word u64;

fn main() -> word {
    vk3d_open(800, 600);
    vk3d_light(60, 100, 40);
    let angle: word = 0;
    let frame: word = 0;

    while frame < 240 {
        // ASCII 'q' (113), ESC (41), 또는 창 닫기 (255) 시 종료
        if vk3d_key_down(113) == 1 || vk3d_key(41) == 1 || vk3d_key(255) == 1 {
            break;
        }
        vk3d_begin(0x0F172A);
        vk3d_camera(0, 180, 420, angle, 0);
        vk3d_cube(0, 0, 0, 120, 0x38BDF8, 0x0284C7, 0x0369A1);
        if vk3d_present() == 1 {
            break;
        }
        angle = (angle + 15) % 3600;
        frame = frame + 1;
    }

    vk3d_close();
    return 0;
}
JDS

./judeccaFIR build vk_scene.jds --with-stdlib --function main -o vk_scene
ldd ./vk_scene                                    # -> libc.so.6, libm.so.6 단일 의존
JUDECCA_VK_DUMP_PPM=/tmp/vk_frame.ppm ./vk_scene  # 헤드리스 PPM 캡처 또는 실시간 창 실행
```

### 레시피 2: `bindgen` + FFI `f64`/버퍼로 C / Rust / Go `.so` 라이브러리 호출

임의의 C 헤더에서 동적 `.jds` 래퍼를 자동 생성하고(Rust `cdylib`, Go `-buildmode=c-shared` C-ABI `.so` 포함), 런타임에 IEEE-754 `f64` 값과 경계 검사 버퍼를 전달합니다.

```bash
# 1) C 헤더에서 .jds 동적 FFI 바인딩 자동 생성
./judeccaFIR bindgen /usr/include/math.h libm.so.6 -o math_ffi.jds

# 2) f64 C-ABI 함수 호출 및 불투명 경계 검사 C 버퍼 전달
cat > ffi_ext.jds <<'JDS'
word u64;

fn main() -> word {
    let libm: word = ffi_open("libm.so.6");
    let fn_cos: word = ffi_sym(libm, "cos");
    let zero_f64: word = ffi_f64_from_milli(0);
    let res_milli: word = ffi_f64_to_milli(ffi_call_f64_1(fn_cos, zero_f64)); // 1000
    ffi_close(libm);

    let buf: word = ffi_buf_alloc(64);
    ffi_buf_write_i64(buf, 0, res_milli);
    let ptr: word = ffi_buf_ptr(buf); // C / Rust / Go ffi_call* 심볼에 전달할 원시 포인터
    let out: word = ffi_buf_read_i64(buf, 0);
    ffi_buf_free(buf);
    if ptr == 0 { return 1; }
    return out;
}
JDS

./judeccaFIR run ffi_ext.jds --with-stdlib --function main --print-result
# Output: 1000
```

### 레시피 3: 하드닝된 상용 바이너리 (Tier 1 오프라인 / Tier 2 키 제로 / Tier 3 엔클레이브)

소스 바인딩, 오프라인 2FA 빌드 게이트, Tier 1 강화 Poly-VM + MBA v2(`--fir --shield=max`), 1:1 내부 심볼 사전 리매핑, 중립 `JNOTE1` 라이선스 트레일러를 결합합니다(클라이언트에 키나 비밀 로직을 절대 두면 안 될 때는 Tier 2 `--external-key` / `--fir-lease` 또는 Tier 3 `--fir-enclave`를 사용하세요):

```bash
# 운영 환경에서는 CSPRNG로 256비트 키 생성 (예: openssl rand -hex 32)
KEY="$(openssl rand -hex 32)"

# 1) 함수·리터럴 단위 비선형 SplitMix64 소스 바인딩
./judeccaFIR forge-bind hello.jds --key-hex "$KEY" -o hello.bound.jds

# 2) 오프라인 로컬 OTP 키 파일 초기화 (RFC 6238 TOTP + 10,000라운드 PIN HMAC-SHA256)
./judeccaFIR forge-2fa-init

# 3) 심볼 사전 및 라이선스 고지 파일 준비
printf 'alpha\nbravo\ncharlie\ndelta\n' > words.txt
printf 'License: Commercial; Build: v1.5.2\n' > NOTICE.txt

# 4) Tier 1 강화 네이티브 바이너리 빌드 (강화 Poly-VM v4 + MBA v2, 직접 인라인 syscall, 동형 아핀 스택)
./judeccaFIR build hello.jds --fir \
  --shield=max \
  --2fa-local \
  --sym-dict words.txt \
  --embed-note-file NOTICE.txt \
  -o app_release

# 선택 Tier 2 (내장 키 제로): --external-key --key-out ext.key 또는 --fir-lease (FBN5 Poly-VM PIC + firl-serve V5 + FIR_USER_TOKEN)
# 선택 Tier 3 (클라이언트 내 비밀 코드 0 B): --fir-enclave --key-out enc.key (0600 .firsrv 서버 샌드박스)
```

### 레시피 4: 하드닝된 WebAssembly 사이트 (Tier 2 WASM Shield V5 + `firl-web-serve` V5 + 엄격한 CSP)

인증된 `/api/lease-proof` 뒤의 오리진 고정 `firl-web-serve` V5(및 선택적 Tier 3 `POST /rpc` `.firsrv` 엔클레이브)와 `'unsafe-eval'` 없는 엄격한 CSP를 적용해 보호된 `.wasm` 번들(**사용자 함수 0 B인 233 B 디코이 전용 `app.wasm`** + 서버 호스팅 **`FWM5` X25519 `.firwasm`** · `v1.4.16` 128비트 Tardos 공모 저항 워터마킹 포함)을 배포합니다.

```bash
KEY="$(openssl rand -hex 32)"

# 1) Tier 2 실드 적용 WASM 번들 생성 (233 B 디코이 app.wasm + 서버 호스팅 FWM5 .firwasm, --seed 생략 시 난수 forge_id)
./judeccaFIR build examples/web_demo.jjs \
  --target wasm32 \
  --fir-shield \
  --web-out dist_web

# 2) 오리진 고정 firl-web-serve V5 서버 시작 (X25519 키 교환, 실시간 워터마크, /api/lease-proof, POST /rpc)
./judeccaFIR firl-web-serve \
  --bind 127.0.0.1:9444 \
  --key-hex "$KEY" \
  --origin https://app.example.com \
  --ttl 60 \
  --rate-limit 30
```

`dist_web/`를 서빙하는 리버스 프록시에 `'unsafe-eval'`이 없는 엄격한 CSP 헤더를 설정합니다(`'wasm-unsafe-eval'`은 WebAssembly 컴파일만 허용합니다):

```http
Content-Security-Policy: default-src 'self'; script-src 'self' 'wasm-unsafe-eval'; connect-src 'self' https://app.example.com; object-src 'none'; frame-ancestors 'none'; base-uri 'none'
```

## CLI 명령어 레퍼런스 (`judeccaFIR 1.5.2`)

| 명령어 | 설명 |
|---|---|
| `judeccaFIR` / `judeccaFIR wizard` | TTY에서 인자 없이 실행하면 대화형 터미널 마법사 자동 실행 (KO/EN/JA, `L` 전환; 비-TTY 스크립트에서는 `Usage:`만 출력) |
| `judeccaFIR gui [--size WxH] [--web [--port N]]` | 내장 네이티브 컴파일러 스튜디오 실행 (4개 탭, 코드 에디터, 5대 타깃 빌드, 실시간 2FA, 오프라인 QR/TOTP; 헤드리스 서버는 `--web`; 상세: [네이티브 스튜디오 & 대화형 마법사](Native-Studio-and-Wizard-ko)) |
| `judeccaFIR --help` / `-h` / `help` | 전체 CLI 사용법 출력 후 종료 코드 `0` 반환 |
| `judeccaFIR --version` | 단독 컴파일러 버전 출력 (`judeccaFIR 1.5.2`; `--forge-seed`·`--variant` 빌드에서는 비비밀 공개 지문 함께 표시) |
| `judeccaFIR init <dir>` | 새 `.jds` 스타터 프로젝트 스캐폴딩 생성 |
| `judeccaFIR styx <init\|add\|remove\|install\|list\|build\|run\|publish\|search>` | `judecca.toml` / `judecca.lock` 및 기본 레지스트리 `https://jud.a2side.com` 지원 제로 의존성 패키지 매니저 (호환 별칭 `pkg`, 상세: [패키지 매니저](Package-Manager-ko)) |
| `judeccaFIR lsp` | JSON-RPC 2.0 stdio 기반 Rust 0% 내장 LSP 3.17 서버 (진단 `E1001`–`E1005`, `E3001`/`E3002`, 호버, 정의 이동, 자동 완성, `documentSymbol`, 상세: [도구 및 IDE](Tools-and-IDE-ko)) |
| `judeccaFIR check <file> [--json]` | 문법·의미 검사(`v1.5.2`: 정확한 `file:line:col` 구문 오류 위치, `E3001` 호출 인자 수 검사, `E3002` 렉시컬 스코프 미정의 변수 검사) 및 IDE용 구조화 JSON 진단 정보 출력 |
| `judeccaFIR fmt <file> [-w\|--write]` | 표준 `.jds` 포매터 |
| `judeccaFIR run <file> [--with-stdlib] [--function <name>] [--print-result]` | `.jds` / `.jai` / `.jud` / `.j9` 컴파일 및 실행 (`.j9` 자동 해제, `v1.5.2` 엄격한 진단 적용; 내장 `bytes_*_u16`은 `--with-stdlib` 없이도 동작) |
| `judeccaFIR build <file> [--with-stdlib] [--function <name>] [--embed-note <text>\|--embed-note-file <path>] [--sym-dict <file>] -o <out>` | 네이티브 ELF64 실행 파일 빌드 (선택적으로 표준 라이브러리 런타임, `JNOTE1` 메타데이터 노트, 1:1 내부 심볼 사전 리매핑 적용) |
| `judeccaFIR build <file> --fir [--shield=max\|stealth] [--with-stdlib] [--fir-only <fn1,fn2,...> \| --fir-exclude <fn1,fn2,...>] [--vm-fast] [--wrap-every-op] [--external-key] [--key-out <path>] [--print-key-unsafe] [--fir-lease <host:port>] [--fir-on-the-fly] [--enc-strings] [--2fa-local\|--2fa-discord] [--target linux-x86_64\|windows-x86_64\|aarch64-linux\|aarch64-macos] [--allow-experimental-stub] -o <out>` | **Tier 1** 오프라인 Linux 빌드는 **강화 Poly-VM v4 + MBA v2 + `_fv_owh128`**(함수별 `HMAC-SHA256` 키, 직접 인라인 x86-64 시스템콜, 동형 아핀 스택 `E(v)=(v*A+B) mod 2^64`, `v1.4.16` 진정한 단방향 128비트 Custom-IV SHA-256 상수 비교, 산술·제어 슈퍼-옵코드 융합 + 검증된 분기 없는 이항 고속 경로, `v1.5.1` 경계 래핑 동형 핫 ALU 기본 ON + `--wrap-every-op`, 옵트인 `--vm-fast` / `FIR_VM_FAST=1` 임시 사전 디코드 직접 스레디드 VM — `v1.5.2`에서 암호화 Poly-VM 바이트코드 내 보호 리프 헬퍼 인라이닝 및 `#0`번째 호출 봉인 키 스케줄 캐시 추가 — 선택적 `--fir-only` / `--fir-exclude`(엄격한 오타 차단 & 빈 보호 대상 방지), 고속 암호화 `.rodata` 스트림 복호화 `~4–6×`, `FPVM_STR` & `FPVM_HOSTCALL`(`galaga.jds` 7/7 함수 전체), `g_fir_ok_seal` + 안티디버그)로 컴파일합니다. **Tier 2**는 내장 키 제로 `--external-key`(`FIR3` AEAD + 기본 필수 `--key-out`) 및 `--fir-lease`(워터마크 스트리밍 V5 `FBN5` Poly-VM PIC + `v1.4.16` 128비트 Tardos 공모 저항 핑거프린트 + 즉시 철회 `FIR_USER_TOKEN`)를 제공합니다. 비-Linux 네이티브 타깃은 `--allow-experimental-stub`이 필요하며 실험적/스텁 출력입니다(상세: [3티어 보안, 스트리밍 V5 & 엔클레이브](FIR2-Shield-and-Server-Lease-ko)). |
| `judeccaFIR build <file> --fir-enclave [--enclave-export <fn1,fn2>] [--enclave-sign-key-hex <hex>] [--key-out <path>] [--print-key-unsafe] -o <out>` | (`v1.4.7`+, **Tier 3**) 순수 비밀 함수를 `0600` `HMAC-SHA256` 서명 `.firsrv` v3 번들(`FIR_ENCLAVE_FLAG_PUBLIC` 공개 허용 목록 포함, 자동 생성 키는 `--print-key-unsafe` 미지정 시 `--key-out` 기본 필수, 구형 v1 제거, 미서명 v2는 `--allow-unsigned-enclave` 필요)로 컴파일해 `firl-serve` / `firl-web-serve`(제로 시스템콜·100만 명령 연료 제한 샌드박스 + 계정별 RPC 속도 제한)에서 실행하고, 클라이언트 바이너리에는 비밀 코드를 **0바이트**만 남김 |
| `judeccaFIR build <file.jds\|file.jjs> --target wasm32 [--fir-shield \| --fir-enclave] [-o <out.wasm> \| --web-out <dir>]` | Zero-LLVM WebAssembly 1.0 `.wasm` 바이너리(약 455 B–955 B) 또는 `app.wasm` + `loader.js` + `index.html` 번들 생성; `--fir-shield`(**Tier 2 V5**)는 **233 B 디코이 전용 `app.wasm`** + 서버 호스팅 `FWM5` X25519 `.firwasm` · `v1.4.16` 128비트 Tardos 공모 저항 워터마킹(`/lease` JSON에 `session_key` 미포함); `--fir-enclave`(**Tier 3**)는 브라우저 내 비밀 코드 0 B로 `firl-web-serve` `POST /rpc` 실행 (상세: [WebAssembly 1.0 및 `.jjs`](WebAssembly-and-JJS-ko)) |
| `judeccaFIR transpile <in> <jud\|j9\|ghost> <out>` | 문법 계층 간 무손실 변환 |
| `judeccaFIR forge-seal <real> <decoy> <seed64hex> <out.j9> [--standard-domain]` | 실행 가능한 디코이 `.j9` 내부에 실제 소스를 비가시적으로 봉인 (`v1.4.3`부터 키 기반 HMAC-SHA256 논스 사용; `v1.4.12`에서는 `--standard-domain` 미지정 시 단조 컴파일러 도메인에 바인딩) |
| `judeccaFIR forge-unseal <sealed.j9> <seed64hex> <out>` | `.j9` 봉인 해제 (소유자 시드일 경우 실제 소스, 그 외에는 디코이 복원) |
| `judeccaFIR forge-bind` / `forge-unbind` | (`v1.3.0`) 함수·리터럴 단위 비선형 `SplitMix64` 소스 바인딩 및 복원 |
| `judeccaFIR forge-2fa-init` | (`v1.3.0`) 오프라인 로컬 OTP 키 파일 초기화 (RFC 6238 TOTP + 10,000라운드 PIN HMAC-SHA256; `v1.4.11` PIN v3는 최소 8자, Unicode NFKC + 키릴/그리스 유사 문자 정규화, 비가시 `Cf`·제어 문자·앞뒤 공백 차단, 확장 날짜(영문 월 이름·한글/CJK 날짜·2자리 연도·`2kYY`), QWERTY/Dvorak/한글 두벌식 자모 키보드 워크, 역순+리트스피크 탐지, 유효 엔트로피 하한 `≥ 40`비트, 해제 시 전체 정책 강제(`JUDECCA_2FA_ALLOW_LEGACY_PIN=1`로만 마이그레이션 허용), 무작위 강력 8자 PIN 오탐 `0 / 10,000`을 적용; `--2fa-local` 또는 Discord `--2fa-discord`와 함께 사용) |
| `judeccaFIR poly-vm <seed-hex>` | (`v1.3.0`) `<seed-hex>` 기반 46-옵코드 Fisher-Yates 다형성 VM 순열 생성 |
| `judeccaFIR bindgen <header.h> <libname> [-o out.jds]` | (`v1.3.0`) C 헤더 파일에서 `.jds` 동적 FFI 바인딩 자동 생성 (상세: [동적 FFI, OpenGL 3D 및 Vulkan](FFI-OpenGL-and-Vulkan-ko)) |
| `judeccaFIR firl-keygen` | (`v1.4.7`) `firl-serve`용 X25519(RFC 7748) 서버 키쌍 생성 |
| `judeccaFIR firl-trace-watermark --dump <file> --key-hex <hex> --user-tokens-file <path>` | (`v1.4.11` / Tardos `v1.4.16`) 유출된 네이티브 RAM 덤프나 `.wasm` 파일에서 내장 고객 워터마크 또는 128비트 Tardos 공모 저항 핑거프린트를 추출해 단독 유출과 2인 공모 유출 모두 정수 Z-점수(`Z >= +3.80σ`, `libm` 미사용, 무고한 사용자 오탐 제로)로 특정해 즉시 철회 |
| `judeccaFIR firl-serve --bind <addr:port> ... [--user-tokens-file <path>] [--allow-unbound-tokens] [--allow-static-key-lease] [--enclave-sign-key-hex <hex>] [--allow-unsigned-enclave] [--allow-fn <id>] [--max-requests N]` | **워터마크 스트리밍 V5 & 엔클레이브** TCP 서버 시작 (임시 X25519 + HKDF-SHA256 + AEAD 기반 `v1.4.16` 128비트 Tardos 이중 옵코드 공모 저항 핑거프린트 포함 `FBN5` Poly-VM v4 PIC `.firbin` 스트리밍, `bin_id` 바인딩 토큰 ACL `<user>:<token>@<bin_id>` / `@*`, Tier 3 서명 `.firsrv` v3 엔클레이브 RPC(`--allow-fn`·토큰별 RPC 속도 제한 + 열거 이상 알림), 유휴 타임아웃 포함 논블로킹 `poll()` 루프) |
| `judeccaFIR firl-web-serve --bind <addr:port> ... --origin <origin> [--proof-secret <secret>] [--enclave-sign-key-hex <hex>] [--allow-unsigned-enclave] [--ttl <sec>] [--rate-limit <n>]` | 브라우저용 **스트리밍 V5 & 엔클레이브** 웹 서버 시작 (`FWM5` `.firwasm` 임시 X25519 키 교환(`/lease` JSON에 `session_key` 미포함) + `v1.4.16` 128개 실시간 Tardos 비밀-쌍 핑거프린트 사이트, `"JUDECCA-WEB-LEASE-V3\0"`, Tier 3 서명 `.firsrv` v3 `POST /rpc` `"JUDECCA-WEB-RPC-V3\0"`(`user_id`별 RPC 속도 제한 + 열거 이상 알림), 키드 **HMAC-SHA256** 증명 검증, OS CSPRNG IP 바인딩 난스, HTTP/FIRL 스머글링 차단, 상수 시간 `fir_ct_eq`, 5초 Slowloris 데드라인, IP별 HTTP 429 속도 제한) |
| `judeccaFIR variant-init <out.jvar> [--name ...] [--ext ...] [--dialect auto\|none] [--topology 0..3\|auto] [--hash 0..2\|auto] [--bc-framing 0..3\|auto] [--wrap-steps 4..8] [--mix-rounds 2..8]` | (`v1.5.0`) 비공개 `0600` 선언형 `.jvar` Variant Forge 청사진 생성 (셸 실행·C 코드 주입 없음; 상세: [Judecca Variant Forge](Variant-Forge-ko)) |
| `judeccaFIR spawn-variant --variant <file.jvar> --name <lang> --ext <.ext> [--dialect auto\|none] --out-dir <dir>` | (`v1.5.0`) Mode B: 독립형 `B1 == B2` 셀프 호스팅 파생 컴파일러(`libc.so.6` 단일 의존성), 분리된 `src/` 트리, 스타터 예제, 주석·문자열 인식 양방향 `migrate` 서브커맨드 생성 (`strict_dialect = 1` 기본값, `--compat-jds` 선택 허용) |
| `judeccaFIR selfc build-standalone <out> [--self-dir <dir>] [--driver-c <file>] [--variant <file.jvar>] [--forge-seed <64-hex\|auto>] [--key-out <path>] [--print-key-unsafe]` | `compiler-self/*.jud`로부터 `judeccaFIR` 자체를 Rust 0%로 재빌드(`B1 == B2`); `--variant`(`v1.5.0` Mode A) 또는 `--forge-seed`로 구조 고유 비공개 컴파일러 생성 (상세: [Variant Forge](Variant-Forge-ko), [Personal Forge](Personal-Forge-ko)) |
