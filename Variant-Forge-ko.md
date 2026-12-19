[日本語](Variant-Forge-ja) · [English](Variant-Forge) · **한국어**

# Judecca Variant Forge (`v1.5.0` — `.jvar` Mode A & Mode B)

**Judecca Variant Forge**는 오픈소스 컴파일러·보호 도구의 고질적인 **"무료 설계도"** 약점을 정면으로 해결합니다. 공개 문서에 고정된 단일 VM 루프, 해시 함수, 컨테이너 매직, 문법으로만 바이너리를 찍어내는 대신, `v1.5.0`에서는 사용자 각자가 비공개 선언형 **`.jvar` 청사진**(`0600`)을 만들고 두 가지 모드 중 하나를 선택해 고유한 툴체인을 생성합니다.

- **Mode A — 드롭인 `.jds` 보안 변형 (`selfc build-standalone ... --variant`)**: 기존 `.jds`/`.jjs` 소스와 100% 호환되면서 컴파일러, VM 디스패치 토폴로지, 인코딩 대수, 단방향 해시 패밀리, 바이트코드 프레이밍, 와이어·컨테이너 매직을 구조적으로 재구성합니다(변형 출력 바이너리 내 `Judecca`/`FIR` 문자열 `0`개).
- **Mode B — 완전 파생 언어 / 방언 생성 (`spawn-variant`)**: 고유한 언어 이름, 확장자, 렉서 단계 방언 키워드, 독립 자가 재빌드 소스 트리, 스타터 예제, 주석·문자열 인식 마이그레이터를 갖춘 독립형 `B1 == B2` 셀프 호스팅 파생 컴파일러(`libc.so.6` 단일 의존성)를 생성합니다.

> [!IMPORTANT]
> **정직한 보안 포지셔닝:** Variant Forge는 공격자가 공개 소스에서 얻는 설계도 이점을 없애 오픈소스 빌드를 **클로즈드소스 블라인드 역공학 수준**까지 끌어올립니다. 다만 **공격자 CPU 위에서의 로컬 RAM 동적 분석**과 **초소형 도메인(8비트, 예: `u8 == 173`) 전수 탐색**은 여전히 물리적·암호학적 한계로 남습니다. 유출 귀속 추적이 필요하면 **Tier 2 128비트 Tardos 공모 저항 워터마킹**(`firl-trace-watermark`)을, 비밀 로직이 클라이언트 RAM에 절대 들어가면 안 될 때는 **Tier 3 `--fir-enclave`**를 함께 사용하세요.

---

## 1. 비공개 청사진 (`.jvar`, 권한 `0600`)

`.jvar` 파일은 `0600` 권한으로 생성되는 **선언형·제로 셸·제로 C-인젝션 DSL**입니다. 컴파일러는 셸을 호출하거나 신뢰할 수 없는 C 코드를 삽입하지 않고 `.jvar` 매개변수만 안전하게 파싱해 컴파일 시점 구조 선택자와 상수로 반영합니다.

```bash
./judeccaFIR variant-init my_secret.jvar \
  [--name <언어명>] \
  [--ext <.확장자>] \
  [--dialect auto|none] \
  [--topology 0..3|auto] \
  [--hash 0..2|auto] \
  [--bc-framing 0..3|auto] \
  [--wrap-steps 4..8] \
  [--mix-rounds 2..8]
```

### `variant-init` 매개변수

| 옵션 | 허용 값 | 설명 |
|---|---|---|
| `--name` | 예: `nova` | 파생 컴파일러 및 언어 이름 (Mode B) |
| `--ext` | 예: `.nv` | 파생 언어 소스 파일 확장자 (Mode B) |
| `--dialect` | `auto` \| `none` | 비공개 렉서 단계 키워드 매핑 생성(`auto`) 또는 순정 `.jds` 키워드 유지(`none`) |
| `--topology` | `0..3` \| `auto` | **4종 VM 디스패치 토폴로지**(`T0`–`T3`) 중 선택 |
| `--hash` | `0..2` \| `auto` | **3종 암호학적 단방향 해시 패밀리**(`H0`–`H2`) 중 선택 |
| `--bc-framing` | `0..3` \| `auto` | **4종 바이트코드 프레이밍 모드**(`0..3`) 중 선택 |
| `--wrap-steps` | `4..8` | 합성 가역 인코딩 체인(`wrap_chain`) 단계 수 |
| `--mix-rounds` | `2..8` | 단방향 해시에 겹치는 커스텀 `.jvar` 믹스 라운드(`mix_chain`) 횟수 |

> [!CAUTION]
> **운영 수칙:** `my_secret.jvar`(`0600`)는 오프라인 또는 접근 통제된 CI 시크릿에 보관하고, 공개 저장소에 커밋하거나 생성한 변형 컴파일러 바이너리를 외부에 배포하지 마세요. 공식 `v1.5.0` 릴리스 바이너리(`B1 == B2` SHA-256 `c35c0fbaf83ce9fd88e8733b333e41ca1c3ec94ca48cae8f25d941d3798bddad`)와 마찬가지로, 모든 변형 컴파일러도 해당 `.jvar` 기준으로 **`B1 == B2` 고정점 재현성**을 결정론적으로 검증합니다.

---

## 2. Mode A — 드롭인 `.jds` 보안 변형

기존 `.jds`와 `.jjs` 소스 파일을 단 한 줄도 바꾸지 않고 `.jvar` 청사진에서 바로 비공개 변형 컴파일러를 빌드합니다.

```bash
# 1) 비공개 0600 청사진 생성
./judeccaFIR variant-init my_secret.jvar \
  --topology auto --hash auto --bc-framing auto \
  --wrap-steps 6 --mix-rounds 4

# 2) 드롭인 보안 변형 컴파일러 빌드 (해당 .jvar에 대해 B1 == B2 검증)
./judeccaFIR selfc build-standalone ./my_compiler --variant my_secret.jvar

# 3) 기존 .jds / .jjs 프로젝트 그대로 컴파일 — 출력 바이너리 내 Judecca/FIR 문자열 0개
./my_compiler build app.jds --fir -o app_protected
./my_compiler build examples/web_demo.jjs --target wasm32 --fir-shield --web-out dist_web
```

### Mode A & Mode B 컴파일러에 내장되는 구조 변환

| 하위 계층 | Variant Forge 합성 내용 (`v1.5.0`) |
|---|---|
| **4종 VM 디스패치 토폴로지 (`--topology 0..3`)** | - **`T0`**: Computed-goto 스레디드 디스패치<br>- **`T1`**: 난독화 아핀 `switch` 상태 머신<br>- **`T2`**: 2단계 분할 테이블 스레디드 디스패치<br>- **`T3`**: TOS 레지스터 캐시 하이브리드 VM<br>*4종 토폴로지 모두 슈퍼-옵코드, VM 내부 인코딩 자기 재귀, 아웃오브라인 콜드 `_fv_guard_*`를 그대로 유지합니다.* |
| **4..8단계 합성 인코딩 대수 (`wrap_chain`)** | **`rotl`**, **`rotr`**, **`add`**, **`xor`**, **`odd-mul`**, **`xorshift`**, **`bswap`**, **`half-feistel`**에서 4~8단계 전단사를 합성하고 **자동 수학적 역변환**(`WRAP`/`UNWRAP`)을 생성합니다. |
| **3종 단방향 해시 패밀리 + 2..8회 커스텀 믹스 라운드 (`mix_chain`)** | - **`H0`**: 64라운드 Custom-IV SHA-256 (128비트 다이제스트)<br>- **`H1`**: 12라운드 Custom-IV BLAKE2s-256 (128비트 다이제스트)<br>- **`H2`**: 20라운드 Custom-IV ChaCha/ARX Davies-Meyer (128비트 다이제스트)<br>**2..8회 커스텀 `.jvar` 믹스 라운드(`mix_chain`)**와 결합하며 **표준 암호 상수가 전혀 남지 않습니다**(표준 SHA-256, BLAKE2s, ChaCha IV·매직 문자열 제로). |
| **4종 바이트코드 프레이밍 모드 (`bc_framing` `0..3`)** | 암호화된 바이트코드 프레이밍 구조를 변형해 순정 Judecca 기준으로 작성한 파서가 즉시 실패하도록 만듭니다. |
| **커스텀 와이어·컨테이너 매직 & 헤더 순열 (`hdr_perm` `0..5`)** | 공개 `FBN5` / `FWM5` / `FIR3` / `.j9` 도메인 식별자를 `.jvar`에서 유도한 비공개 와이어·컨테이너 매직과 순열화된 헤더 필드 배치(`hdr_perm` `0..5`)로 교체하며, 변형 출력 바이너리에 **`Judecca`/`FIR` 문자열을 `0`개**만 남깁니다. |

---

## 3. Mode B — 완전 파생 언어 / 방언 생성

동일한 `.jvar` 청사진에서 완전히 독립된 셀프 호스팅 파생 언어와 컴파일러를 생성합니다.

```bash
# 독립형 B1 == B2 파생 언어 생성 (예: 이름 "nova", 확장자 ".nv")
./judeccaFIR spawn-variant \
  --variant my_secret.jvar \
  --name nova \
  --ext .nv \
  --dialect auto \
  --out-dir ./nova-lang
```

### 생성되는 디렉터리 구조 (`./nova-lang/`)

| 출력 경로 | 포함 내용 |
|---|---|
| `./nova-lang/nova` | 독립형 **`B1 == B2` 셀프 호스팅 파생 컴파일러** (`libc.so.6` 단일 의존성, Rust 0%, 코어 LLVM 미사용) |
| `./nova-lang/src/` | 파생 툴체인을 독립적으로 발전시키고 자가 재빌드할 수 있는 **분리된 소스 트리** |
| `./nova-lang/hello.nv` | 생성한 방언으로 바로 실행해 볼 수 있는 스타터 예제 |
| `./nova-lang/nova migrate` | 내장 **주석·문자열 인식 양방향 마이그레이터** |

### 기존 코드 변환 및 방언 엄격 모드

```bash
# 기존 .jds 소스를 파생 방언으로 변환 (주석과 문자열 리터럴은 온전히 보존)
./nova-lang/nova migrate app.jds -o app.nv

# 필요하면 언제든 순정 .jds로 역변환 가능
./nova-lang/nova migrate app.nv -o app_roundtrip.jds --reverse

# 파생 언어로 실행 및 보안 빌드
./nova-lang/nova run ./nova-lang/hello.nv --function main --print-result
./nova-lang/nova build app.nv --fir -o app_nova_protected

# 선택: 파생 방언과 함께 순정 .jds 문법도 허용
./nova-lang/nova build legacy.jds --compat-jds --fir -o legacy_protected
```

- **렉서 단계 키워드 매핑 (`strict_dialect = 1` 기본값)**: 기본 설정에서는 순정 `.jds` 키워드를 거부해 의도치 않은 혼용을 즉시 잡아냅니다. 순정 `.jds` 파일을 함께 컴파일해야 할 때는 `--compat-jds`를 전달하세요.
- **전체 툴체인 기능 동등성**: 방언 매핑이 정규 IR로 내려가기 전 렉서 단계에서 깔끔하게 동작하므로 **모든 백엔드와 개발 도구가 파생 언어 그대로 동작합니다** — 네이티브 ELF64, Poly-VM(`T0`–`T3`), WebAssembly(`wasm32`), Tier 2 128비트 Tardos 스트리밍(커스텀 매직 적용 `FBN5`/`FWM5`), Tier 3 원격 엔클레이브(`--fir-enclave`), OpenGL 3D & Vulkan 3D, LSP 3.17(`nova lsp`), 대화형 TUI 마법사(`nova`), 네이티브 스튜디오 GUI(`nova gui`).

---

## 4. 정직한 위협 모델 비교

Judecca FIR는 공격자 CPU에서 실행되는 오프라인 코드가 수학적으로 해독 불가능하다고 과장하지 않습니다. 아래 표를 참고해 위협 모델에 맞는 계층을 조합하세요.

| 보호 계층 | 달라지는 점 / 방어 대상 | 정직한 잔여 한계 |
|---|---|---|
| **순정 오픈소스 Judecca (`v1.5.0`)** | 재현 가능한 공식 릴리스(`B1 == B2` SHA-256 `c35c0fbaf83ce9fd88e8733b333e41ca1c3ec94ca48cae8f25d941d3798bddad`); Poly-VM v4 + MBA v2 + `_fv_owh128` 128비트 단방향 상수 비교 + 슈퍼-옵코드 + 직접 시스템콜. 단순 디스어셈블과 고엔트로피 64비트 상수의 대수·SMT 역산을 차단. | **공개 "무료 설계도"**: 공격자가 공개 VM 루프, 와이어 매직(`FBN5`/`FWM5`/`FIR3`), 해시 구조를 읽고 범용 도구를 만들 수 있음. 로컬 RAM 동적 분석과 8비트 초소형 도메인 전수 탐색 가능. |
| **`--forge-seed` 절차적 합성** | 시드별 4단계 `WRAP`/`UNWRAP` 스택 래퍼, `_fv_owh128` 고유 IV·마스킹 라운드 상수(`synth=W4H128`), 시드별 슈퍼-옵코드 배치, 스트림/MBA/봉인/안티디버그/WASM 변형 및 `.j9` 컴파일러 도메인 바인딩 내장. 공개 소스 기반 고정 템플릿 스크립트 무력화. | VM 디스패치 토폴로지, 해시 패밀리(SHA-256), 공개 컨테이너 매직은 단일 구조 골격을 공유함. 로컬 RAM 동적 분석과 8비트 전수 탐색은 여전히 가능. |
| **`v1.5.0` Variant Forge (`.jvar` Mode A & Mode B)** | **오픈소스의 "무료 설계도" 약점 제거**: 비공개 VM 디스패치 토폴로지(`T0`–`T3`), 4..8단계 합성 인코딩 대수(`wrap_chain`), 3종 단방향 해시 패밀리(`H0`–`H2`) + 2..8회 커스텀 믹스 라운드(`mix_chain`, 표준 암호 상수 제로), 4종 바이트코드 프레이밍, 커스텀 와이어·컨테이너 매직 + `hdr_perm` `0..5`(출력 바이너리 내 `Judecca`/`FIR` 문자열 `0`개), 선택적 Mode B 비공개 언어 방언. **오픈소스를 클로즈드소스 블라인드 역공학 수준으로 끌어올림.** | **물리적·암호학적 한계는 남음**: 로컬 CPU와 OS를 장악한 공격자는 충분한 시간·연산 자원으로 블랙박스·로컬 RAM 동적 분석을 시도할 수 있고, 초소형 도메인(8비트, 예: `u8 == 173`) 비교는 정보 이론상 256개 값으로 전수 탐색 가능. |
| **Tier 2 — 워터마크 스트리밍 V5 (`--fir-lease` / WASM `--fir-shield`)** | **클라이언트 파일 내 복호화 키 `0`바이트**(`K_bin` 서버 외부 미유출, 임시 X25519, `bin_id` 바인딩 즉시 철회 `FIR_USER_TOKEN`). **128비트 Tardos 공모 저항 워터마킹**(`firl-trace-watermark`, `Z >= +3.80σ`, `libm` 미사용, 무고한 사용자 오탐 제로)으로 단독 유출과 2인 공모 유출을 모두 추적해 즉시 철회. `.jvar` 커스텀 매직과 호환. | 맞춤형 커널·`ptrace`·브라우저 후킹을 쓰는 인가된 사용자는 로컬 RAM에서 실행되는 코드를 여전히 덤프할 수 있음 — Tier 2는 포렌식 유출 귀속 + 즉시 철회 + Poly-VM 역공학 비용 상승을 제공. |
| **Tier 3 — 서버 측 원격 엔클레이브 (`--fir-enclave`)** | **비밀 함수 `0`바이트**가 클라이언트 바이너리나 브라우저 RAM에 들어감. 순수 비밀 로직은 서버의 제로 시스템콜·100만 명령 연료 제한 샌드박스(`0600` 서명 `.firsrv` v3)에서 `FIR_ENCLAVE_FLAG_PUBLIC` 허용 목록 및 계정별 RPC 속도 제한·고속 열거 탐지 알림과 함께 실행. | 입력 도메인이 매우 좁은 함수(예: 단일 `u8` 인자)는 인가된 호출자가 블랙박스 질의로 열거할 수 있으므로, 넓은 입력·컨텍스트와 속도 제한을 전제로 API를 설계해야 함. |

---

## 함께 보기

- [홈](Home-ko)
- [Personal Forge (FIRF1)](Personal-Forge-ko) — 경량 `--forge-seed` 합성과 이중 계층 `.j9` 봉인
- [3티어 보안, 스트리밍 V5 & 엔클레이브](FIR2-Shield-and-Server-Lease-ko) — Tier 1 / Tier 2 / Tier 3 전체 아키텍처 및 Tardos 유출 추적
- [시작하기](Getting-Started-ko) — `v1.5.0` 다운로드, 60초 퀵스타트 및 전체 CLI 레퍼런스
- [도구, IDE 및 셀프 호스팅](Tools-and-IDE-ko) — `B1 == B2` 자가 재빌드, 네이티브 스튜디오 및 LSP 3.17
- [문제 해결 및 FAQ](Troubleshooting-and-FAQ-ko) — 자주 겪는 오류 해결 및 보안 티어 선택 가이드
