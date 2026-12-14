[日本語](Personal-Forge-ja) · [English](Personal-Forge) · **한국어**

# Personal Forge (`FIRF1`)

**Personal Forge**는 봉인된 `.j9` 소스 파일과 `--with-stdlib` 호스트콜 배치를 **256-bit 암호 시드(64자리 16진수)** 에 묶는 기능입니다 (**Rust 0%**로 완결).

## `judecca-selfhost 1.0.0`에서의 `FIRF1` 동작 방식

순수 JUDECCA(`compiler-self/fir_forge_self.jud`)로 구현된 **Speck128/128-CTR** + **SplitMix64**를 사용합니다:
1. **이중 레이어 `.j9` 봉인 (`forge-seal` / `forge-unseal`)**: 진짜 소스를 비가시 Unicode Variation Selectors(`U+FE00..U+FE0F`) 안에 64-bit MAC과 함께 암호화해 숨기고, 겉면에는 정상 실행되는 가짜 미끼를 남깁니다.
2. **시드별 Stdlib 호스트콜 셔플 (`--seed`)**: 24개 표준 라이브러리 호스트콜(`f64`·FS·TCP·GUI) 순서를 시드마다 고유하게 섞습니다.
3. **런타임 오버헤드 0%**: 봉인 해제는 로드 시 약 18 µs만 소요되며 실행 중 성능 저하는 없습니다.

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
./judecca-selfhost forge-seal real.jud decoy.jud "$SEED_A" secret.j9

# 본인 시드 (SEED_A) -> 진짜 소스 (77) 복호화
./judecca-selfhost forge-unseal secret.j9 "$SEED_A" out_a.jud

# 타인 시드 (SEED_B) -> 에러 없이 조용히 가짜 미끼 (13) 반환
./judecca-selfhost forge-unseal secret.j9 "$SEED_B" out_b.jud
```

## 단독 컴파일러 자기 재빌드 (Rust 0%)

```bash
make selfhost
```

> **참고:** 역사적 시드 보관용 [`bootstrap-rust`](https://github.com/A2SIDE-LLC/Judecca-FIR/tree/bootstrap-rust) 브랜치에서도 `JUDECCA_FIR_FORGE_KEY`를 지원합니다.
