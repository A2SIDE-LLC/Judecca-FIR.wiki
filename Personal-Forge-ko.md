[日本語](Personal-Forge-ja) · [English](Personal-Forge) · **한국어**

# Personal Forge (`FIRF1`)

**Personal Forge**는 컴파일된 모든 `judecca` 바이너리를 빌드한 사용자나 팀에 맞춰 암호학적으로 고유하게 개인화하여, 복사·붙여넣기 소스 유출과 범용 언패커 스크립트를 무력화합니다.

## 동작 방식

`cargo build`를 실행하면 `build.rs`가 다음 순서대로 256비트 포지 시드를 읽어 들입니다.
1. 환경 변수 `JUDECCA_FIR_FORGE_KEY` (16진수 64자리)
2. 저장소 루트의 로컬 파일 `.fir_forge.key` (gitignore 대상)
3. 둘 다 없으면 OS CSPRNG(`/dev/urandom`)에서 자동 생성 (임시 고유 빌더 생성)

`build.rs`는 **Speck128/128** + **SplitMix64**를 사용해 빌더별 고유 식별 정보 3가지를 `judecca` 바이너리에 직접 각인합니다.
- **`FIR_FORGE_ID`** (`FIRF-XXXXXXXX`) — 빌더 고유 지문
- **`FIR_FORGE_STATE_BIAS` & `FIR_FORGE_EPOCH_BIAS`** — `--forge-state`용 고유 초기 컨텍스트
- **`FIR_FORGE_ISA_SEED`** — `FIR2` VM 옵코드 셔플링 및 `fir_stdlib` 호스트콜 테이블에 혼합

## 재현 가능한 팀 / CI 빌더

팀원이나 CI 서버 간에 완전히 동일한 빌더를 공유하려면 다음과 같이 진행합니다.

```bash
# 1. Generate a team forge key once (keep it secret!)
./target/release/judecca forge-keygen -o .fir_forge.key

# 2. Rebuild (or pass via env var in CI)
JUDECCA_FIR_FORGE_KEY=$(cat .fir_forge.key) cargo build --release
./target/release/judecca forge-info
```

## 이중 계층 키 기반 Ghost `.j9` (`forge-seal`)

**Speck128/128-CTR + Speck128 CBC-MAC64**를 사용해 유니코드 이체자 선택자(`U+FE00..U+FE0F`, `U+2060` 프레이밍)로 인코딩하여, **실제 소스**를 **실행 가능한 디코이 소스** 안에 보이지 않게 봉인할 수 있습니다.

```bash
./target/release/judecca forge-seal real.jds --decoy decoy.jds -o secret.j9
```

| `secret.j9` 실행 주체 | 동작 결과 |
|---|---|
| **본인 빌더 (`FIR_FORGE_SEED` 일치)** | MAC64 인증 성공 -> `real.jds` 복호화 및 실행 |
| **타인의 빌더 (시드 불일치)** | MAC64 조용히 실패 -> 숨겨진 계층을 제거하고 **오류 없이** `decoy.jds` 실행 |
| **보이는 텍스트를 직접 타이핑해 복사한 경우** | 이체자 선택자가 유실됨 -> `decoy.jds` 실행 |
| **포터블 모드 (`JUDECCA_PORTABLE=1`)** | 포지 봉인 해제 우회 -> 보이는 `decoy.jds` 실행 |

## 포지 키 기반 상태 시맨틱 (`--forge-state`)

JUDECCA의 상태 의존 연산자(`~`)를 사용하는 `.jud` 프로그램을 `--forge-state`와 함께 실행하면, 빌더에 각인된 바이어스 값으로 `(state, epoch)`가 초기화됩니다.

```bash
# Same exact source code: %u8; 10 5 ~ !;
./builder-A run state.jud --forge-state   # e.g. 41
./builder-B run state.jud --forge-state   # e.g. 204
./builder-A run state.jud                 # standard portable mode: 15
```

## 오버헤드

`--release` 벤치마크 결과 (50회 반복, 중앙값):
- 이중 계층 `.j9` 봉인 해제 오버헤드: 소스 로드 시 최초 1회 **`+0.018 ms` (18 µs)**
- 컴파일된 바이너리 런타임 오버헤드: **`0%`** (모든 개인화는 컴파일 시점에 각인됨)
