[日本語](Stdlib-f64-and-GUI-ja) · [English](Stdlib-f64-and-GUI) · **한국어**

# 표준 라이브러리: `f64`, 파일시스템, TCP 소켓, GUI

> [!TIP]
> **`v1.6.0` 네이티브 `.jds` 내장 지원:** 기본 IEEE-754 **`f64`** 산술·비교·단항 `-`·`f64()`/`i64()`/`u64()` 캐스트·`print(pi)`(**`libm` 의존성 0**), 일급 부호 있는 **`i64`**, 그리고 최대 **`65,536`** 원소의 대형 고정 배열(`[0; 1024]`, `[0.0; 4096]`)은 이제 **`--with-stdlib` 없이** 바로 컴파일·실행됩니다(상세: [JDS 언어 레퍼런스](JDS-Language-Reference-ko)). `--with-stdlib`는 `fir_f64_sqrt`, 파일시스템, TCP/HTTPS, 동적 FFI, GUI/3D가 필요할 때 사용하세요.

Judecca FIR는 **Personal Forge로 셔플된 호스트콜 ID**(`FPVM_HOSTCALL` / `FIR_HOSTCALL`)를 갖춘 무의존성 C99 표준 라이브러리 런타임(`runtime/fir_stdlib_rt.c` / `runtime/fir_stdlib_bridge.c`)을 포함하여, 순수 `.jds` 프로그램만으로 부동소수점 연산, 파일 I/O, TCP 네트워킹, 60 FPS GUI 렌더링을 실행할 수 있습니다.

## 순수 `.jds` 내장 GUI 및 타이밍 함수

`--with-stdlib --fir`로 컴파일하면 아래 내장 함수들이 직접 Tier 1 강화 Poly-VM의 `FPVM_HOSTCALL` 명령어로 내려집니다(C 글루 코드 불필요; `examples/galaga.jds` **7/7 함수 전체**가 VM 안에서 컴파일·실행됩니다).

| 내장 함수 | 시그니처 | 설명 |
|---|---|---|
| `gui_open` | `gui_open(width, height)` | 60 FPS SDL2 창을 엽니다 (`FIR_GUI_HEADLESS_PPM` 설정 시 오프스크린 프레임버퍼 사용) |
| `gui_clear` | `gui_clear(rgb)` | 24비트 `0xRRGGBB` 색상으로 프레임버퍼를 채웁니다 |
| `gui_rect` | `gui_rect(x, y, w, h, rgb)` | 채워진 사각형을 그립니다 |
| `gui_pixel` | `gui_pixel(x, y, rgb)` | 단일 픽셀을 그립니다 |
| `gui_num` | `gui_num(x, y, value, rgb)` | 선명한 5×7 비트맵 정수를 렌더링합니다 (HUD 점수/웨이브 표시용) |
| `gui_present` | `gui_present()` | 프레임을 창에 출력하고 키보드/종료 이벤트를 폴링합니다 (헤드리스 모드에서는 PPM 저장) |
| `gui_key` | `gui_key(scancode) -> 0\|1` | 해당 SDL 스캔코드가 눌려 있으면 `1`을 반환합니다 (`80`=좌, `79`=우, `44`=Space, `20`=Q, `41`=ESC, `21`=R, `255`=창 닫기) |
| `gui_sleep` | `gui_sleep(ms)` | `ms` 밀리초 동안 대기합니다 |
| `gui_close` | `gui_close()` | 창을 닫고 프레임버퍼 리소스를 해제합니다 |

### 순수 `.jds` Galaga 예제 (직접 작성한 C 없음)

`examples/galaga.jds`는 100% `.jds`만으로 작성된 완전한 60 FPS Galaga 아케이드 게임입니다.

```bash
# Build a ~40 KB standalone Tier 1 protected Linux binary (7/7 functions in Poly-VM + MBA v2)
./judeccaFIR build examples/galaga.jds --with-stdlib --fir --function main -o galaga

# Play interactively (SDL2 window)
./galaga

# Or run a 90-frame headless smoke test & export a PPM screenshot
FIR_GUI_HEADLESS_PPM=/tmp/galaga.ppm ./galaga
```

## 전체 C99 표준 라이브러리 (`f64`, FS, TCP, GUI) 출력

`f64`, 파일시스템, TCP 소켓이 포함된 전체 셔플 C99 표준 라이브러리 런타임을 확인하거나 링크하려면 다음 명령을 실행하세요.

```bash
judecca fir-stdlib-emit -o fir_stdlib.c
```

### 제공되는 C99 런타임 API
- **IEEE-754 `f64` AOT**: `fir_f64_add`, `fir_f64_sub`, `fir_f64_mul`, `fir_f64_div`, `fir_f64_sqrt`, `fir_f64_ftoi`, `fir_f64_itof`, `fir_f64_cmp`, `fir_f64_unmask` (Speck128 마스킹된 double 상수)
- **파일시스템 (POSIX & Windows)**: `fir_fs_read`, `fir_fs_write`, `fir_fs_exists`, `fir_fs_size`
- **TCP 소켓 (BSD & Winsock2)**: `fir_net_listen`, `fir_net_accept`, `fir_net_connect`, `fir_net_send`, `fir_net_recv`, `fir_net_close`
- **GUI 캔버스**: `fir_gui_open`, `fir_gui_pixel`, `fir_gui_rect`, `fir_gui_save_ppm`, `fir_gui_close`, 그리고 `fir_hostcall_vm(...)`

## 관련 페이지

- **[동적 FFI, OpenGL GPU 3D 및 네이티브 Vulkan 1.x](FFI-OpenGL-and-Vulkan-ko)** — 제로 정적 링크 아키텍처 기반 Rust 스타일 동적 FFI(`ffi_*`), 하드웨어 가속 OpenGL 3D(`gl3d_*`), 동적 Vulkan 1.x(`vk_*` & `vk3d_*`).
