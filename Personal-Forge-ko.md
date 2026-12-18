[日本語](Personal-Forge-ja) · [English](Personal-Forge) · **한국어**

# Personal Forge (`FIRF1`) & 구조 고유 컴파일러 (`--forge-seed`)

**Personal Forge**는 봉인된 `.j9` 소스 파일, 암호화된 바이트코드/MBA 인코딩, 옵코드/호스트콜 순열을 **256-bit 암호 시드 `--seed`(64자리 16진수)** 에 묶는 기능이며, **`v1.4.12`**부터는 `--forge-seed`로 **Rust 0%** 환경에서 나만의 **구조 고유 비공개 컴파일러**(`my_judeccaFIR`)를 직접 단조할 수 있습니다.

> [!NOTE]
> `--forge-seed` 없이 빌드한 공식 릴리스 바이너리 자체는 누구나 재현 가능한 SHA-256을 검증할 수 있도록 **모든 사용자에게 100% 비트 동일(`B1 == B2`)** 상태를 유지합니다. 고유성은 빌드별 256-bit `--seed`와 `v1.4.12`의 `--forge-seed` 비공개 컴파일러 단조(해당 시드에 대해서도 `B1 == B2` 고정점 재현성 검증)에서 나옵니다.

## 구조 고유 비공개 컴파일러 단조 (`v1.4.12+` `--forge-seed`)

```bash
# 256-bit forge 시드 자동 생성 (기본으로 0600 권한의 --key-out <path> 필수;
# stderr 출력을 의도적으로 허용할 때만 --print-key-unsafe 전달)
./judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed auto --key-out my_forge.seed

# 저장해 둔 64자리 16진 시드로 결정론적 재단조 (해당 시드에서도 B1 == B2 검증)
./judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed "$(cat my_forge.seed)"

# 비비밀 공개 Forge 지문 확인
./my_judeccaFIR --version
# -> judeccaFIR 1.4.13 (forge=<8-hex>, enc=F<n>, ks=F<n>, mba=F<n>, guard=P<n>)
```

### `my_judeccaFIR`에 내장되는 컴파일 시점 구조 프로파일

| 계층 | 내장되는 컴파일 시점 구조 변형 |
|---|---|
| **VM 스택 인코딩** | **4종 전단사 패밀리**: `F0` 순수 아핀, `F1` 비트 회전 아핀, `F2` XOR 샌드위치 아핀, `F3` 바이트 스왑 XOR 아핀 |
| **바이트코드 스트림 복호화** | **4종 수식 (`F0`–`F3`)** (컴파일러 고유 승수 및 회전) |
| **MBA 대수 항등식** | **4종 대수 항등식 패밀리 (`F0`–`F3`)** |
| **무결성 봉인 & 안티디버그** | **4종 `g_fir_ok_seal` 유도 수식 (`F0`–`F3`)** + **6종 직접 시스템콜 안티디버그 검사 순열 (`P0`–`P5`)** |
| **WASM 상수 분할** | **3종 패밀리**: `F0` XOR, `F1` ADD/SUB, `F2` 혼합 XOR+ADD |
| **`.j9` & `forge-bind` 도메인 바인딩** | 내장 컴파일러 도메인: `my_judeccaFIR`로 봉인한 `.j9`는 `my_judeccaFIR`에서만 해제되며, `.j9`와 `--seed`가 모두 유출돼도 공식 `judeccaFIR`나 다른 단조 컴파일러에서는 조용히 디코이를 실행(`--standard-domain`으로 옵트아웃 가능) |

> [!IMPORTANT]
> **정직한 보안 및 운영 가이드:**
> - 단조한 컴파일러 바이너리(`my_judeccaFIR`)에는 구조 단조 상수가 내장되므로 **비공개 빌드 도구**로 취급하고 **외부에 공개하거나 배포하지 마세요**. CI나 팀 환경에서 동일한 컴파일러를 결정론적으로 다시 단조하려면 `my_forge.seed`(`0600`)를 안전한 빌드 환경에 보관하세요.
> - 구조 고유 컴파일러 단조는 공개 소스 기반 자동 분석 도구를 무력화하고 단일 바이너리 역공학 비용을 높이지만, 전담 블랙박스 동적 분석 앞에서 로컬 오프라인 바이너리를 수학적으로 해독 불가하게 만들지는 않습니다. 위협 모델에 맞춰 **Tier 2 V5**(Poly-VM + 고객별 실시간 워터마크)와 **Tier 3**(`--fir-enclave`)를 함께 사용하세요. 자세한 내용은 [3티어 보안, 스트리밍 V5 & 엔클레이브](FIR2-Shield-and-Server-Lease-ko)를 참고하세요.

## `judeccaFIR 1.4.13`에서의 `FIRF1` 동작 방식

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
# 공식 재현 가능 빌드 (B1 == B2, 공개 릴리스 SHA-256과 일치)
make selfhost

# 구조 고유 비공개 컴파일러 단조 (지정한 --forge-seed에서도 B1 == B2 검증)
./judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed auto --key-out my_forge.seed
```

> **참고:** 역사적 시드 보관용 [`bootstrap-rust`](https://github.com/A2SIDE-LLC/Judecca-FIR/tree/bootstrap-rust) 브랜치에서도 `JUDECCA_FIR_FORGE_KEY`를 지원합니다.
