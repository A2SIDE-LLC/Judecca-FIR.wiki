[日本語](FFI-OpenGL-and-Vulkan-ja) · [English](FFI-OpenGL-and-Vulkan) · **한국어**

# 동적 FFI, OpenGL GPU 3D 및 네이티브 Vulkan 1.x (`v1.3.2`)

`judeccaFIR 1.3.2`은 순수 `.jds` 프로그램에서 **Rust 스타일 동적 FFI(`ffi_*`)**, **C 헤더 자동 바인딩 생성기(`bindgen`)**, **하드웨어 가속 OpenGL 3D(`gl3d_*`)**, 그리고 **네이티브 동적 Vulkan 1.x(`vk_*` & `vk3d_*`)**를 지원합니다. **Rust 0%**, **사용자 C 코드 0줄**, 그리고 그래픽스/윈도잉 라이브러리에 대한 **정적 링크 제로**로 동작합니다.

---

## 1. 제로 정적 링크 아키텍처 (Zero Static Linkage)

Judecca FIR는 Rust의 **`libloading`** 및 **`ash`** 크레이트와 동일한 런타임 동적 로딩 철학을 따릅니다.

- 컴파일된 `.jds` 바이너리는 오직 **`libc.so.6`와 `libm.so.6`만** 정적 링크합니다(`ldd` 결과에 OpenGL, SDL2, Vulkan 직접 의존성이 남지 않습니다).
- 시스템 공유 라이브러리(`libGL.so.1`, `libSDL2-2.0.so.0`, `libvulkan.so.1` 또는 사용자가 지정한 `.so`)는 실행 시점에 `dlopen` / `dlsym`으로 동적 해석됩니다.
- GPU 드라이버가 다른 머신이나 헤드리스 서버에서도 동적 링커 시작 오류 없이 안전하게 실행됩니다. Vulkan ICD나 디스플레이 서버가 없을 경우 크래시하지 않고 초기화 함수가 `0`을 반환하거나 헤드리스 PPM 캡처 모드로 우아하게 폴백합니다.

```bash
./judeccaFIR build examples/vulkan_info.jds --with-stdlib --function main -o vulkan_info
ldd ./vulkan_info
# -> libc.so.6, libm.so.6만 표시 (libvulkan.so.1, libGL.so.1, libSDL2 정적 의존성 없음)
```

---

## 2. Rust 스타일 동적 FFI (`ffi_*`)

헤더 파일이나 링크 시점 `-l` 플래그 없이 임의의 공유 라이브러리 내 C ABI 함수를 런타임에 직접 호출할 수 있습니다.

| 내장 함수 | 시그니처 | 설명 |
|---|---|---|
| `ffi_open` | `ffi_open(lib) -> handle` | `dlopen`으로 공유 라이브러리를 엽니다 (실패 시 `0` 반환) |
| `ffi_sym` | `ffi_sym(handle, name) -> fn_ptr` | `dlsym`으로 심볼 주소를 조회합니다 (미발견 시 `0` 반환) |
| `ffi_call0` | `ffi_call0(fn_ptr) -> word` | 인자 0개인 C 함수를 호출하고 64비트 결과를 반환합니다 |
| `ffi_call1` | `ffi_call1(fn_ptr, a0) -> word` | 인자 1개인 C 함수를 호출합니다 |
| `ffi_call2` | `ffi_call2(fn_ptr, a0, a1) -> word` | 인자 2개인 C 함수를 호출합니다 |
| `ffi_call3` | `ffi_call3(fn_ptr, a0, a1, a2) -> word` | 인자 3개인 C 함수를 호출합니다 |
| `ffi_call4` | `ffi_call4(fn_ptr, a0, a1, a2, a3) -> word` | 인자 4개인 C 함수를 호출합니다 |
| `ffi_close` | `ffi_close(handle)` | `dlclose`로 공유 라이브러리 핸들을 닫습니다 |
| `ffi_call_f64_1` | `ffi_call_f64_1(fn_ptr, a0_bits) -> f64_bits` | (`v1.2.9`) IEEE-754 `f64` 비트 표현으로 인자 1개 `double -> double` C 함수를 호출합니다 |
| `ffi_call_f64_2` | `ffi_call_f64_2(fn_ptr, a0_bits, a1_bits) -> f64_bits` | (`v1.2.9`) IEEE-754 `f64` 비트 표현으로 인자 2개 `(double, double) -> double` C 함수를 호출합니다 |
| `ffi_f64_from_milli` | `ffi_f64_from_milli(milli) -> f64_bits` | (`v1.2.9`) 밀리 단위 정수(`x * 1000`)를 IEEE-754 `f64` 비트 표현으로 변환합니다 |
| `ffi_f64_to_milli` | `ffi_f64_to_milli(f64_bits) -> milli` | (`v1.2.9`) IEEE-754 `f64` 비트 표현을 밀리 단위 정수로 변환합니다 |
| `ffi_buf_alloc` | `ffi_buf_alloc(size_bytes) -> buf_handle` | (`v1.2.9`) 불투명 경계 검사 C 버퍼 핸들을 할당합니다 (최대 256개 활성 핸들, 실패 시 `0`) |
| `ffi_buf_free` | `ffi_buf_free(buf_handle)` | (`v1.2.9`) 불투명 C 버퍼 핸들을 해제하고 슬롯을 무효화합니다 |
| `ffi_buf_ptr` | `ffi_buf_ptr(buf_handle) -> ptr` | (`v1.2.9`) `ffi_call*`에 전달할 원시 C 포인터를 반환합니다 (유효하지 않으면 `0`) |
| `ffi_buf_write_i64` | `ffi_buf_write_i64(buf_handle, offset, val)` | (`v1.2.9`) C 버퍼의 바이트 오프셋 `offset`에 경계 검사 64비트 정수를 씁니다 |
| `ffi_buf_read_i64` | `ffi_buf_read_i64(buf_handle, offset) -> val` | (`v1.2.9`) C 버퍼의 바이트 오프셋 `offset`에서 경계 검사 64비트 정수를 읽습니다 |
| `ffi_buf_write_str` | `ffi_buf_write_str(buf_handle, offset, str)` | (`v1.2.9`) C 버퍼의 바이트 오프셋 `offset`에 경계 검사 NUL 종료 문자열을 씁니다 |

> **핸들 테이블 안전성 (`v1.2.7–v1.2.8`):** `ffi_open`은 원시 `dlopen` 포인터 대신 불투명 1-기반 핸들 테이블 인덱스를 반환합니다. 유효하지 않거나 이미 닫힌 핸들 또는 `0`은 `dlsym` / `dlclose` 호출 전에 거부되어 UAF, 이중 `dlclose`, 의도치 않은 `RTLD_DEFAULT` 심볼 조회를 방지합니다.

### 실행 가능한 `.jds` FFI 예제

```jds
// ffi_demo.jds
word u64;

fn main() -> word {
    let libc: word = ffi_open("libc.so.6");
    if libc == 0 {
        return 1;
    }

    // getpid() -> pid_t 동적 조회 및 호출
    let fn_getpid: word = ffi_sym(libc, "getpid");
    let pid: word = ffi_call0(fn_getpid);

    // strlen("judecca") -> 7 동적 조회 및 호출
    let fn_strlen: word = ffi_sym(libc, "strlen");
    let len: word = ffi_call1(fn_strlen, "judecca");

    ffi_close(libc);

    if pid == 0 {
        return 2;
    }
    return len;
}
```

```bash
./judeccaFIR run ffi_demo.jds --with-stdlib --function main --print-result
# Output: 7
```

### C 헤더 자동 FFI 바인딩 생성기 (`judeccaFIR bindgen`, `v1.3.0`)

`ffi_open` / `ffi_sym` / `ffi_call*` 래퍼를 수동으로 작성하는 대신, **`judeccaFIR bindgen`**으로 임의의 C 헤더 파일(`.h`)에서 `.jds` FFI 바인딩 모듈을 자동 생성할 수 있습니다.

```bash
./judeccaFIR bindgen <header.h> <libname> [-o out.jds]

# 예: C 헤더로부터 libm.so.6용 .jds 바인딩 생성
./judeccaFIR bindgen /usr/include/math.h libm.so.6 -o math_ffi.jds
```

- `<header.h>`의 C 함수 프로토타입을 파싱하여 `<libname>`을 동적 `ffi_*` 호출로 감싸는 `.jds` 래퍼를 즉시 생성합니다 (제로 정적 링크 아키텍처 유지).
- `-o out.jds`를 생략하면 생성된 `.jds` 바인딩을 표준 출력으로 출력합니다.

---

## 3. 하드웨어 가속 OpenGL 3D (`gl3d_*`)

`gl3d_*` 표준 라이브러리는 `libSDL2-2.0.so.0`와 `libGL.so.1`을 `dlopen`으로 동적 로드하여, 순수 `.jds` 코드만으로 깊이 버퍼(Z-buffer), 원근 카메라, 음영이 적용된 복셀/박스 지오메트리, 2D HUD 오버레이를 포함한 하드웨어 가속 3D 렌더링을 수행합니다.

| 내장 함수 | 시그니처 | 설명 |
|---|---|---|
| `gl3d_open` | `gl3d_open(width, height)` | SDL2 + OpenGL 3D 창과 Z-buffer 컨텍스트를 생성합니다 |
| `gl3d_begin` | `gl3d_begin(sky_rgb)` | 24비트 `0xRRGGBB` 하늘색으로 컬러 및 깊이 버퍼를 초기화합니다 |
| `gl3d_camera` | `gl3d_camera(x, y, z, yaw10, pitch10)` | 카메라 위치(고정소수점 단위)와 시선 각도(`yaw10`/`pitch10`, 0.1도 단위)를 설정합니다 |
| `gl3d_cube` | `gl3d_cube(x, y, z, size, top_rgb, side_rgb, bottom_rgb)` | 윗면/옆면/아랫면 색상이 구분된 음영 3D 큐브를 그립니다 |
| `gl3d_box` | `gl3d_box(x, y, z, w, h, d, top_rgb, side_rgb)` | 임의 크기의 3D 박스를 그립니다 (캐릭터 팔다리, 몹, 나무, 소품 등에 적합) |
| `gl3d_hud_rect` | `gl3d_hud_rect(x, y, w, h, rgb)` | 3D 장면 위에 2D HUD 사각형을 그립니다 (조준선, 체력, 핫바 등) |
| `gl3d_hud_num` | `gl3d_hud_num(x, y, value, rgb)` | HUD 위에 선명한 2D 비트맵 정수를 렌더링합니다 (FPS, 카운터, 점수 등) |
| `gl3d_fps` | `gl3d_fps() -> fps` | 활성 OpenGL 3D 창의 평활화된 초당 프레임 수(FPS)를 반환합니다 (`v1.2.6`) |
| `gl3d_present` | `gl3d_present() -> quit_req` | 버퍼를 스왑하고 입력 이벤트를 폴링합니다 (종료 요청 시 `1` 반환) |
| `gl3d_key` | `gl3d_key(scancode) -> 0\|1` | 해당 SDL 스캔코드가 눌려 있으면 `1` 반환 (`26`=W, `4`=A, `22`=S, `7`=D, `44`=Space, `41`=ESC, `255`=창 닫기, `254`=헤드리스) |
| `gl3d_close` | `gl3d_close()` | OpenGL 컨텍스트를 해제하고 창을 닫습니다 |

### 순수 `.jds` 3D 복셀 월드 (`examples/judecca_craft_gpu3d.jds`)

`examples/judecca_craft_gpu3d.jds`는 **100% `.jds`만으로** 작성된(C 코드 0줄, Rust 0%) 1인칭 3D 복셀 월드로, 절차적 지형, 나무, 동적 하늘/HUD, 블록 선택, 그리고 AI로 움직이는 몹들을 포함합니다.

```bash
./judeccaFIR build examples/judecca_craft_gpu3d.jds --with-stdlib --function main -o judecca_craft
./judecca_craft
```

---

## 4. 네이티브 동적 Vulkan 1.x (`vk_*` & `vk3d_*`)

Judecca FIR는 Rust의 `ash`처럼 `libvulkan.so.1`을 런타임에 동적 로드하여, 저수준 **디바이스 및 VRAM 프로브 API(`vk_*`)**와 **스왑체인 + 깊이 버퍼 + SPIR-V 1.0 그래픽스 파이프라인 3D 렌더러(`vk3d_*`)**를 모두 제공합니다.

### 4.1 디바이스 및 VRAM 프로브 API (`vk_*`)

| 내장 함수 | 시그니처 | 설명 |
|---|---|---|
| `vk_init` | `vk_init() -> 0\|1` | `libvulkan.so.1`을 로드하고 `VkInstance` 및 물리/논리 디바이스를 초기화합니다 (성공 시 `1`, ICD 미설치 시 `0`) |
| `vk_device_count` | `vk_device_count() -> count` | 열거된 Vulkan 물리 디바이스 개수를 반환합니다 |
| `vk_device_vendor` | `vk_device_vendor() -> vendor_id` | 활성 GPU의 PCI 벤더 ID를 반환합니다 (예: `0x10DE` NVIDIA, `0x1002` AMD, `0x8086` Intel) |
| `vk_device_api_ver` | `vk_device_api_ver() -> ver` | Vulkan API 버전을 `major * 100 + minor` 형식으로 반환합니다 (예: Vulkan 1.3은 `103`) |
| `vk_alloc_buf` | `vk_alloc_buf(size_bytes) -> handle` | GPU 상에 `VkDeviceMemory`가 바인딩된 `VkBuffer`를 할당합니다 (실패 시 `0`) |
| `vk_free_buf` | `vk_free_buf(handle)` | 할당된 GPU 버퍼와 디바이스 메모리를 해제합니다 |
| `vk_print_info` | `vk_print_info()` | 감지된 GPU 이름, 드라이버, 벤더 ID, Vulkan API 버전을 표준 출력으로 출력합니다 |
| `vk_shutdown` | `vk_shutdown()` | 논리 디바이스와 `VkInstance`를 파괴하고 `libvulkan.so.1`을 언로드합니다 |

#### `examples/vulkan_info.jds`

```jds
word u64;

// JUDECCA FIR Native Dynamic Vulkan 1.x Demo (Zero static libvulkan link, 0% Rust)
fn main() -> word {
    let ok = vk_init();
    if ok == 0 {
        vk_print_info();
        return 0;
    }

    vk_print_info();
    let api_ver = vk_device_api_ver();
    let buf = vk_alloc_buf(65536);
    if buf == 0 {
        vk_shutdown();
        return 0;
    }
    vk_free_buf(buf);
    vk_shutdown();
    api_ver
}
```

```bash
./judeccaFIR run examples/vulkan_info.jds --with-stdlib --function main --print-result
# GPU 정보를 출력하고 Vulkan 1.3 환경에서는 103(Vulkan ICD 미설치 시 0)을 반환합니다
```

### 4.2 스왑체인 + 깊이 버퍼 + SPIR-V 1.0 3D 렌더러 (`vk3d_*`)

`vk3d_*` 런타임은 `dlopen("libvulkan.so.1")` 위에 완전한 Vulkan 1.x 그래픽스 파이프라인(SDL2 Vulkan 서피스, `VkSwapchainKHR`, 깊이 어태치먼트 `VK_FORMAT_D32_SFLOAT`, 내장 SPIR-V 1.0 버텍스/프래그먼트 셰이더 모듈, 동적 버텍스 업로드)을 구성하면서도 `gl3d_*`와 동일한 직관적 API를 제공합니다.

| 내장 함수 | 시그니처 | 설명 |
|---|---|---|
| `vk3d_open` | `vk3d_open(width, height)` | Vulkan 인스턴스, 스왑체인, 깊이 버퍼, SPIR-V 1.0 그래픽스 파이프라인을 초기화합니다 |
| `vk3d_begin` | `vk3d_begin(sky_rgb)` | 24비트 `0xRRGGBB` 배경색으로 클리어하며 Vulkan 렌더 패스를 시작합니다 |
| `vk3d_camera` | `vk3d_camera(x, y, z, yaw10, pitch10)` | 3D 원근 카메라 위치와 시선 각도(`yaw10`/`pitch10`)를 갱신합니다 |
| `vk3d_cube` | `vk3d_cube(x, y, z, size, top_rgb, side_rgb, bottom_rgb)` | 현재 Vulkan 프레임 배치에 음영 3D 큐브를 추가합니다 |
| `vk3d_box` | `vk3d_box(x, y, z, w, h, d, top_rgb, side_rgb)` | 현재 Vulkan 프레임 배치에 임의 크기의 3D 박스를 추가합니다 |
| `vk3d_tri` | `vk3d_tri(...)` | (`v1.2.9`) 현재 Vulkan 프레임 배치에 임의의 3D 삼각형 프리미티브를 추가합니다 |
| `vk3d_light` | `vk3d_light(dx, dy, dz)` | (`v1.2.9`) 3D 셰이딩용 방향성 람베르트(Lambertian) 광원 벡터를 설정합니다 |
| `vk3d_load_spirv` | `vk3d_load_spirv(vert_spv, frag_spv) -> 0\|1` | (`v1.2.9`) 내장 셰이더를 커스텀 SPIR-V 바이너리로 교체합니다 (`0x07230203` 매직 및 4바이트 정렬 크기 검증) |
| `vk3d_hud_rect` | `vk3d_hud_rect(x, y, w, h, rgb)` | Vulkan 3D 장면 위에 2D HUD 사각형을 그립니다 (`v1.2.6`) |
| `vk3d_hud_num` | `vk3d_hud_num(x, y, value, rgb)` | Vulkan HUD 위에 선명한 2D 비트맵 정수를 렌더링합니다 (`v1.2.6`) |
| `vk3d_fps` | `vk3d_fps() -> fps` | 활성 Vulkan 3D 창의 평활화된 초당 프레임 수(FPS)를 반환합니다 (`v1.2.6`) |
| `vk3d_present` | `vk3d_present() -> quit_req` | 커맨드 버퍼를 제출하고 스왑체인 이미지를 표시하며 입력을 폴링합니다 (종료 시 `1`) |
| `vk3d_key` | `vk3d_key(scancode) -> 0\|1` | 지정한 SDL 스캔코드가 눌려 있으면 `1`을 반환합니다 |
| `vk3d_key_down` | `vk3d_key_down(ascii) -> 0\|1` | (`v1.2.9`) 지정한 ASCII 키가 현재 눌려 있으면 `1`을 반환합니다 |
| `vk3d_mouse_x` | `vk3d_mouse_x() -> x` | (`v1.2.9`) Vulkan 창 내부의 현재 마우스 커서 X 좌표를 반환합니다 |
| `vk3d_mouse_y` | `vk3d_mouse_y() -> y` | (`v1.2.9`) Vulkan 창 내부의 현재 마우스 커서 Y 좌표를 반환합니다 |
| `vk3d_mouse_btn` | `vk3d_mouse_btn() -> mask` | (`v1.2.9`) 현재 눌린 마우스 버튼 비트마스크를 반환합니다 |
| `vk3d_close` | `vk3d_close()` | 디바이스 유휴 대기 후 스왑체인/파이프라인/깊이 리소스를 해제하고 창을 닫습니다 |

#### `examples/vulkan_3d_demo.jds`

```jds
// examples/vulkan_3d_demo.jds
word u64;

fn main() -> word {
    vk3d_open(800, 600);
    let angle: word = 0;
    let frame: word = 0;

    while frame < 300 {
        if vk3d_key(41) == 1 || vk3d_key(255) == 1 {
            break;
        }
        vk3d_begin(0x1E293B);
        vk3d_camera(0, 180, 420, angle, 0);
        vk3d_cube(0, 0, 0, 120, 0x38BDF8, 0x0284C7, 0x0369A1);
        vk3d_box(0, 110, 0, 80, 40, 80, 0xFACC15, 0xCA8A04);
        if vk3d_present() == 1 {
            break;
        }
        angle = (angle + 15) % 3600;
        frame = frame + 1;
    }

    vk3d_close();
    return 0;
}
```

```bash
# Vulkan 지원 GPU(또는 Lavapipe 같은 소프트웨어 ICD)에서 빌드 및 실행
./judeccaFIR build examples/vulkan_3d_demo.jds --with-stdlib --function main -o vulkan_3d_demo
./vulkan_3d_demo
```

> **헤드리스 프레임 캡처 (`JUDECCA_VK_DUMP_PPM`):**
> 환경 변수 `JUDECCA_VK_DUMP_PPM=/tmp/vk_frame.ppm`을 설정하면 Vulkan으로 렌더링된 프레임버퍼를 호스트 메모리로 복사해 표준 `.ppm` 이미지로 자동 저장합니다. CI 자동 시각 검증이나 헤드리스 서버 환경에 이상적입니다.
> ```bash
> JUDECCA_VK_DUMP_PPM=/tmp/vk_frame.ppm ./vulkan_3d_demo
> ```

---

## 관련 페이지

- [표준 라이브러리: f64, FS, 소켓, GUI](Stdlib-f64-and-GUI-ko) — 2D 60 FPS GUI(`gui_*`), `f64` 수학 연산, 파일시스템, TCP 소켓
- [동시성, JSON 및 HTTP/HTTPS (TLS)](Concurrency-JSON-and-HTTP-ko) — 멀티스레딩, 원자적 연산, 채널, JSON, `dlopen(libssl)` HTTPS
- [시작하기 (Getting Started)](Getting-Started-ko) — `judeccaFIR 1.3.2` 다운로드 및 첫 프로그램 실행
