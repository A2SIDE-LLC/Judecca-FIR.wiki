[日本語](Personal-Forge-ja) · [English](Personal-Forge) · **한국어**

# Personal Forge (`FIRF1`), `--forge-seed` & Variant Forge (`v1.6.0`)

**Personal Forge**는 봉인된 `.j9` 소스 파일, 암호화된 바이트코드/MBA 인코딩, 옵코드/호스트콜 순열을 **256-bit 암호 시드 `--seed`(64자리 16진수)** 에 묶는 기능이며, `--forge-seed`는 **Rust 0%** 환경에서 **절차적 컴파일 시점 합성**을 적용한 나만의 **구조 고유 비공개 컴파일러**(`my_judeccaFIR`)를 단조합니다. 한 걸음 더 나아간 **Judecca Variant Forge(`.jvar`, `v1.5.0`+, `v1.5.1`–`v1.6.0` 고속화 및 경계 강화)**는 완전한 비공개 컴파일러·VM·파생 언어를 생성해 오픈소스의 "무료 설계도" 약점을 없앱니다(자세한 내용은 [Judecca Variant Forge](Variant-Forge-ko) 참고).

> [!NOTE]
> `--forge-seed`나 `--variant` 없이 빌드한 공식 릴리스 바이너리 자체는 누구나 재현 가능한 SHA-256과 내장 Ed25519 `.sig` 서명(`judeccaFIR sig-verify`)을 검증할 수 있도록 **모든 사용자에게 100% 비트 동일(`B1 == B2`, SHA-256 `308d6a18b7670c611a2732c0656a053ea65937593064537902556356441874a7`)** 상태를 유지합니다. 고유성은 빌드별 256-bit `--seed`, `--forge-seed` 비공개 컴파일러 단조, 그리고 `.jvar` Variant Forge(각각 해당 시드·청사진에 대한 `B1 == B2` 고정점 재현성 검증)에서 나옵니다.

## 구조 고유 비공개 컴파일러 단조 (`--forge-seed` & `--variant`)

```bash
# 256-bit forge 시드 자동 생성 (기본으로 0600 권한의 --key-out <path> 필수;
# stderr 출력을 의도적으로 허용할 때만 --print-key-unsafe 전달)
./judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed auto --key-out my_forge.seed

# 저장해 둔 64자리 16진 시드로 결정론적 재단조 (해당 시드에서도 B1 == B2 검증)
./judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed "$(cat my_forge.seed)"

# 비비밀 공개 Forge 지문 확인
./my_judeccaFIR --version
# -> judeccaFIR 1.6.0 (forge=<8-hex>, synth=W4H128, ...)

# 또는 Variant Forge(.jvar)로 커스텀 VM 토폴로지(T0–T3), 4..8단계 wrap_chain,
# H0–H2 해시 패밀리 + mix_chain, 커스텀 매직 및 Mode B 파생 언어 생성:
./judeccaFIR variant-init my_secret.jvar --topology auto --hash auto --bc-framing auto --wrap-steps 6 --mix-rounds 4
./judeccaFIR selfc build-standalone ./my_compiler --variant my_secret.jvar
```

### `my_judeccaFIR`에 절차적 합성되는 컴파일 시점 구조 프로파일 (`v1.6.0`)

| 계층 | 컴파일 시점 절차적 합성 및 구조 변형 |
|---|---|
| **VM 스택 래퍼 (`WRAP`/`UNWRAP`)** | **절차적 4단계 가역 스택 래퍼 합성**(`v1.4.15`+, 기존 고정 4종 `F0..F3` 분기 대체): **6종 전단사 프리미티브**(`rotl`, `xor`, `add`, 자기역원 `x^=(x>>S)`, `bswap64`, 정확한 역원이 있는 홀수 `mul`)로 4단계 가역 변환을 합성 |
| **단방향 128비트 Custom-IV SHA-256 (`_fv_owh128`)** | **`v1.4.16`**에서 `v1.4.15`의 가역 6라운드 전단사를 **64라운드 Davies-Meyer Custom-IV SHA-256 단방향 해시**로 교체(128비트 다이제스트, 사이트별 솔트, 마스킹 라운드 상수, `--forge-seed` 합성 커스텀 IV — 표준 SHA-256 시그니처 제로, `--version` 태그 `synth=W4H128`). 디컴파일된 C에서도 고엔트로피 64비트 상수의 대수·SMT 역산을 차단(`2^64` 전수 탐색 필요, 충돌 확률 `2^-128`, 루프·재귀 속도 저하 `0%`) |
| **슈퍼-옵코드 마스크 및 피연산자 배치** | 64-슬롯 무작위 ISA(Tier 1 및 Tier 2 PIC) 내부의 융합 핫 패턴(`loc = loc + 1`, `loc +/- CONST`, `if loc <= CONST`, `while loc_a < loc_b`)에 대한 시드별 마스크 및 피연산자 배치 |
| **바이트코드 스트림 복호화** | **4종 수식 (`F0`–`F3`)** (컴파일러 고유 승수 및 회전) |
| **MBA 대수 항등식** | **4종 대수 항등식 패밀리 (`F0`–`F3`)** |
| **무결성 봉인 & 안티디버그** | **4종 `g_fir_ok_seal` 유도 수식 (`F0`–`F3`)** + **6종 직접 시스템콜 안티디버그 검사 순열 (`P0`–`P5`)** |
| **WASM 상수 분할** | **3종 패밀리**: `F0` XOR, `F1` ADD/SUB, `F2` 혼합 XOR+ADD |
| **`.j9` & `forge-bind` 도메인 바인딩** | 내장 컴파일러 도메인: `my_judeccaFIR`로 봉인한 `.j9`는 `my_judeccaFIR`에서만 해제되며, `.j9`와 `--seed`가 모두 유출돼도 공식 `judeccaFIR`나 다른 단조 컴파일러에서는 조용히 디코이를 실행(`--standard-domain`으로 옵트아웃 가능) |

> [!IMPORTANT]
> **정직한 보안 및 운영 가이드:**
> - 단조한 컴파일러 바이너리(`my_judeccaFIR` 또는 `--variant` 바이너리)에는 구조 상수가 내장되므로 **비공개 빌드 도구**로 취급하고 **외부에 공개하거나 배포하지 마세요**. CI나 팀 환경에서 동일한 컴파일러를 결정론적으로 다시 단조하려면 `my_forge.seed` / `my_secret.jvar`(`0600`)를 안전한 빌드 환경에 보관하세요.
> - 절차적 파이프라인 합성 + `_fv_owh128`은 공개 소스 기반 고정 템플릿 스크립트와 고엔트로피 64비트 상수의 대수·SMT 역산을 차단하며(`2^64` 전수 탐색 필요), **Variant Forge(`.jvar`, `v1.5.0`+, `v1.5.1` 경계 래핑 핫 ALU로 약 2.5× 변형 루프 부하 해소)**는 오픈소스의 "무료 설계도" 약점을 없애 클로즈드소스 블라인드 역공학 수준으로 끌어올립니다. 그럼에도 공격자 CPU에서의 로컬 RAM 동적 분석과 `u8 == 173` 같은 작은 8비트 입력은 물리적·암호학적 한계로 남으므로, 비밀 로직이 클라이언트 RAM에 절대 들어가면 안 될 때는 **Tier 2 V5**(Poly-VM + 128비트 Tardos 공모 저항 워터마킹)와 **Tier 3**(`--fir-enclave`)를 함께 사용하세요. 자세한 내용은 [Judecca Variant Forge](Variant-Forge-ko)와 [3티어 보안, 스트리밍 V5 & 엔클레이브](FIR2-Shield-and-Server-Lease-ko)를 참고하세요.

## `judeccaFIR 1.6.0`에서의 `FIRF1` 동작 방식

순수 JUDECCA(`compiler-self/fir_forge_self.jud`)로 구현된 **Speck128/128-CTR** + **키 기반 HMAC-SHA256** 논스(`v1.4.3`에서 FNV-1a 대체) + **SplitMix64**를 사용합니다:
1. **이중 레이어 `.j9` 봉인 (`forge-seal` / `forge-unseal`)**: 진짜 소스를 비가시 Unicode Variation Selectors(`U+FE00..U+FE0F`) 안에 64-bit MAC과 함께 암호화해 숨기고, 겉면에는 정상 실행되는 가짜 미끼를 남깁니다. `v1.4.3`부터 `build`와 `run`은 **`.j9` 입력을 자동으로 해제**하며, 시드(또는 단조 컴파일러 도메인)가 없거나 틀리면 조용히 디코이를 컴파일합니다. 공식 `judeccaFIR`에서도 해제할 수 있는 이식형 `.j9`가 필요하면 봉인 시 `--standard-domain`을 지정하세요.
2. **시드별 VM · MBA · 호스트콜 맞춤화 (`--seed`)**: `--seed`는 Tier 1 강화 Poly-VM v4 + MBA v2의 함수별 독립 키 `HMAC-SHA256(seed, src_hash || fn_id)`, 24개 표준 라이브러리 호스트콜 순열(`FPVM_HOSTCALL`), 그리고 WASM `forge_id`를 결정합니다(WASM `--fir-shield` 빌드에서 `--seed`를 생략하면 `/dev/urandom` 난수 `forge_id`를 생성).
3. **봉인 해제 런타임 오버헤드 0%**: `.j9` 봉인 해제는 로드 시 약 18 µs만 소요되며 해제 자체의 실행 중 성능 저하는 없습니다.

## 256-bit 시드 생성 (개인 / 팀 공유)

```bash
# 랜덤 256-bit (64자리 16진수) 시드 생성 후 안전하게 보관
openssl rand -hex 32 > .fir_forge.key
SEED="$(cat .fir_forge.key)"
```

## 이중 레이어 `.j9` 봉인 (침묵 미끼 폴백)

```bash
printf '%%u8;
:main<> -> word { 77; };
' > real.jud
printf '%%u8;
:main<> -> word { 13; };
' > decoy.jud

SEED_A="$(printf '%064d' 0 | tr '0' '1')"
SEED_B="$(printf '%064d' 0 | tr '0' '2')"

# SEED_A 전용으로 real.jud를 decoy.jud 뒤에 비가시 봉인
./judeccaFIR forge-seal real.jud decoy.jud "$SEED_A" secret.j9

# 본인 시드 (SEED_A) -> 진짜 소스 (77) 복호화
./judeccaFIR forge-unseal secret.j9 "$SEED_A" out_a.jud

# 타인 시드 (SEED_B) -> 에러 없이 조용히 가짜 미끼 (13) 반환
./judeccaFIR forge-unseal secret.j9 "$SEED_B" out_b.jud
```

## 단독 컴파일러 자기 재빌드 (Rust 0%)

```bash
# 공식 재현 가능 빌드 (B1 == B2, 공개 릴리스 SHA-256 308d6a18b7670c611a2732c0656a053ea65937593064537902556356441874a7과 일치, Ed25519 .sig 검증 가능)
make selfhost

# 구조 고유 비공개 컴파일러 단조 (지정한 --forge-seed에서도 B1 == B2 검증)
./judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed auto --key-out my_forge.seed

# Variant Forge Mode A 컴파일러 또는 Mode B 완전 파생 언어 생성
./judeccaFIR variant-init my_secret.jvar --topology auto --hash auto --bc-framing auto --wrap-steps 6 --mix-rounds 4
./judeccaFIR selfc build-standalone ./my_compiler --variant my_secret.jvar
./judeccaFIR spawn-variant --variant my_secret.jvar --name nova --ext .nv --dialect auto --out-dir ./nova-lang
```

> **참고:** 역사적 시드 보관용 [`bootstrap-rust`](https://github.com/A2SIDE-LLC/Judecca-FIR/tree/bootstrap-rust) 브랜치에서도 `JUDECCA_FIR_FORGE_KEY`를 지원합니다.
