[日本語](FFI-OpenGL-and-Vulkan-ja) · [English](FFI-OpenGL-and-Vulkan) · **한국어**

# 동적 FFI, OpenGL GPU 3D 및 네이티브 Vulkan 1.x (`v1.5.1`)

`judeccaFIR 1.5.1`은 순수 `.jds` 프로그램(및 [Variant Forge](Variant-Forge-ko) `v1.5.1` Mode B 파생 언어)에서 **Rust 스타일 동적 FFI(`ffi_*`)**, **C 헤더 자동 바인딩 생성기(`bindgen`)**, **하드웨어 가속 OpenGL 3D(`gl3d_*`)**, 그리고 **네이티브 동적 Vulkan 1.x(`vk_*` & `vk3d_*`)**를 지원합니다. **Rust 0%**, **사용자 직접 작성한 C 없음**, 그리고 그래픽스/윈도잉 라이브러리에 대한 **정적 링크 제로**로 동작합니다.

---

## 1. 제로 정적 링크 아키텍처 (Zero Static Linkage)

Judecca FIR는 Rust의 **`libloading`** 및 **`ash`** 크레이트와 동일한 런타임 동적 로딩 철학을 따릅니다.

- 컴파일된 `.jds` 바이너리는 오직 **`libc.so.6`와 `libm.so.6`만** 정적 링크합니다(`ldd` 결과에 OpenGL, SDL2, Vulkan 직접 의존성이 남지 않습니다).
- 시스템 공유 라이브러리(`libGL.so.1`, `libSDL2-2.0.so.0`, `libvulkan.so.1` 또는 사용자가 지정한 `.so`)는 실행 시점에 `dlopen` / `dlsym`으로 동적 해석됩니다.
- GPU 드라이버가 다른 머신이나 헤드리스 서버에서도 동적 링커 시작 오류 없이 안전하게 실행됩니다. Vulkan ICD나 디스플레이 서버가 없을 경우 크래시하지 않고 초기화 함수가 `0`을 반환하거나 헤드리스 PPM 캡처 모드로 우아하게 폴백합니다.

```mermaid
flowchart LR
    SRC[".jds 소스"] --> COMP["judeccaFIR --with-stdlib"]
    COMP --> BIN["제로 정적 링크 바이너리 (libc.so.6 + libm.so.6)"]
    BIN --> DL["런타임 dlopen / dlsym"]
    DL --> VK["libvulkan.so.1"]
    DL --> GL["libGL.so.1"]
    DL --> SDL["libSDL2-2.0.so.0"]
    DL --> IMG["libpng16.so / libjpeg.so"]
```

```bash
./judeccaFIR build examples/vulkan_info.jds --with-stdlib --function main -o vulkan_info
ldd ./vulkan_info
# -> libc.so.6, libm.so.6만 표시 (libvulkan.so.1, libGL.so.1, libSDL2, libpng16, libjpeg 정적 의존성 없음)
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

## 3. 하드웨어 가속 OpenGL 3D (`gl3d_*` — `v1.4.0` 완전 동등 API)

`gl3d_*` 표준 라이브러리는 `libSDL2-2.0.so.0`, `libGL.so.1`, 그리고 선택적 이미지 코덱(`libpng16` / `libjpeg`)을 `dlopen`으로 동적 로드해, 순수 `.jds` 코드만으로 `vk3d_*`와 완전히 동등한 `v1.4.0` 3D 렌더링 기능(깊이 버퍼, 원근·Look-At 카메라, 안개, 조명, 알파 블렌딩, 와이어프레임, 기본 3D 도형, Wavefront `.obj` 메시, 텍스처, 2D HUD 오버레이)을 하드웨어 가속으로 실행합니다.

| 분류 | 내장 함수 | 설명 |
|---|---|---|
| **창 & 프레임** | `gl3d_open(w, h)` · `gl3d_begin(sky_rgb)` · `gl3d_present() -> quit` · `gl3d_close()` | SDL2 + OpenGL 3D 창/Z-buffer 컨텍스트 생성, 프레임버퍼 초기화, 스왑 및 입력 폴링, 리소스 정리 |
| **창 크기 & FPS** | `gl3d_width() -> w` · `gl3d_height() -> h` · `gl3d_fps() -> fps` | (`v1.4.0`) 실시간 창 크기(가로/세로)와 평활화된 FPS 카운터 조회 |
| **카메라 & 월드** | `gl3d_camera(x, y, z, yaw10, pitch10)` · `gl3d_look_at(...)` · `gl3d_fov(deg)` · `gl3d_fog(...)` | 오일러 또는 Look-At 카메라 변환, 수직 시야각(FOV), 거리 기반 안개(Fog) 설정 |
| **조명 & 렌더 상태** | `gl3d_light(dx, dy, dz)` · `gl3d_blend(mode)` · `gl3d_wireframe(on)` | 방향성 광원, 알파 블렌딩, 와이어프레임 폴리곤 모드 제어 |
| **3D 프리미티브** | `gl3d_cube` · `gl3d_box` · `gl3d_tri` · `gl3d_sphere` · `gl3d_plane` · `gl3d_cylinder` · `gl3d_line` · `gl3d_grid` | 음영 큐브, 박스, 삼각형, 구, 평면, 원기둥, 3D 선분, 기준 그리드 렌더링 |
| **Wavefront `.obj` 메시** | `gl3d_mesh_load(path) -> id` · `gl3d_mesh_draw(id, ...)` · `gl3d_mesh_free(id)` | (`v1.4.0`) Wavefront `.obj` 3D 메시 로드, 그리기, 해제 |
| **텍스처** | `gl3d_tex_load(path) -> id` · `gl3d_tex_checker(...) -> id` · `gl3d_tex_bind(id)` · `gl3d_tex_free(id)` | (`v1.4.0`) PNG/JPEG(`dlopen`) 및 PPM/BMP/TGA 텍스처 로드, 절차적 체커보드 생성, 바인딩 및 해제 |
| **2D HUD & 입력** | `gl3d_hud_rect` · `gl3d_hud_num` · `gl3d_hud_text` · `gl3d_key` · `gl3d_key_down` · `gl3d_mouse_x/y/btn` | 2D HUD 사각형, 비트맵 정수, 텍스트 렌더링; SDL 스캔코드, ASCII 키, 마우스 좌표 및 버튼 조회 |

### 순수 `.jds` 3D 복셀 월드 (`examples/judecca_craft_gpu3d.jds`) 및 `gl3d_showcase.jds`

`examples/judecca_craft_gpu3d.jds`는 **100% `.jds`만으로** 작성된(직접 작성한 C 없음, Rust 0%) 1인칭 3D 복셀 월드이며, `examples/gl3d_showcase.jds`는 `v1.4.0` OpenGL 3D 동등 API 전체 기능을 한 번에 보여줍니다.

<details>
<summary><strong><code>examples/gl3d_showcase.jds</code> 빌드 및 실행 레시피 (bash &amp; fish)</strong></summary>

**bash**
```bash
# v1.4.0 OpenGL 3D 쇼케이스 빌드 및 실행
./judeccaFIR build examples/gl3d_showcase.jds --with-stdlib --function main -o gl3d_showcase
./gl3d_showcase

# 순수 .jds 3D 복셀 월드 빌드 및 실행
./judeccaFIR build examples/judecca_craft_gpu3d.jds --with-stdlib --function main -o judecca_craft
./judecca_craft
```

**fish**
```fish
# v1.4.0 OpenGL 3D 쇼케이스 빌드 및 실행
./judeccaFIR build examples/gl3d_showcase.jds --with-stdlib --function main -o gl3d_showcase
./gl3d_showcase

# 순수 .jds 3D 복셀 월드 빌드 및 실행
./judeccaFIR build examples/judecca_craft_gpu3d.jds --with-stdlib --function main -o judecca_craft
./judecca_craft
```

</details>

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

### 4.2 스왑체인 + 깊이 버퍼 + SPIR-V 1.0 3D 렌더러 (`vk3d_*` — `v1.4.0`)

`vk3d_*` 런타임은 `dlopen("libvulkan.so.1")` 위에 완전한 Vulkan 1.x 그래픽스 파이프라인(SDL2 Vulkan 서피스, 자동 리사이즈 `VkSwapchainKHR`, 깊이 어태치먼트 `VK_FORMAT_D32_SFLOAT`, 내장 SPIR-V 1.0 버텍스/프래그먼트 셰이더, 동적 버텍스 업로드, Wavefront `.obj` 메시, PNG/JPEG `dlopen` + PPM/BMP/TGA 텍스처, 하늘·안개·재질·조명, 2D HUD 텍스트 및 스프라이트)을 구성하면서도 `gl3d_*`와 동일한 직관적 API를 제공합니다.

| 분류 | 내장 함수 | 설명 |
|---|---|---|
| **창 & 스왑체인 리사이즈** | `vk3d_open(w, h)` · `vk3d_begin(sky_rgb)` · `vk3d_present() -> quit` · `vk3d_close()` · `vk3d_width()` · `vk3d_height()` · `vk3d_fps()` | Vulkan 인스턴스, 리사이즈 지원 스왑체인, 깊이 버퍼, SPIR-V 1.0 파이프라인을 초기화하고 프레임 제출·실시간 창 크기·FPS 조회·정리를 처리 |
| **카메라 & 월드** | `vk3d_camera(x, y, z, yaw10, pitch10)` · `vk3d_look_at(...)` · `vk3d_fov(deg)` · `vk3d_sky(...)` · `vk3d_fog(...)` | 오일러 및 Look-At 원근 카메라, 수직 시야각(FOV), 하늘 배경, 거리 기반 안개(Fog) 설정 |
| **재질·조명 & 상태** | `vk3d_material(...)` · `vk3d_light(dx, dy, dz)` · `vk3d_light_set(...)` · `vk3d_blend(mode)` · `vk3d_wireframe(on)` · `vk3d_cull(mode)` | 표면 재질, 방향성/다중 광원 설정, 알파 블렌딩, 와이어프레임, 페이스 컬링(Culling) 제어 |
| **3D 프리미티브** | `vk3d_cube` · `vk3d_box` · `vk3d_tri` · `vk3d_sphere` · `vk3d_plane` · `vk3d_cylinder` · `vk3d_line` · `vk3d_grid` | 음영 큐브, 박스, 임의 삼각형, 구, 평면, 원기둥, 3D 선분, 기준 그리드를 현재 프레임 배치에 추가 |
| **Wavefront `.obj` 메시** | `vk3d_mesh_load(path) -> id` · `vk3d_mesh_draw(id, ...)` · `vk3d_mesh_free(id)` | (`v1.4.0`) Wavefront `.obj` 3D 메시 로드, 렌더링, 해제 |
| **텍스처** | `vk3d_tex_load(path) -> id` · `vk3d_tex_checker(...) -> id` · `vk3d_tex_bind(id)` · `vk3d_tex_free(id)` | (`v1.4.0`) `dlopen`(`libpng16`/`libjpeg`) 기반 PNG/JPEG 및 내장 PPM/BMP/TGA 디코더로 텍스처 로드, 체커보드 생성, 바인딩 및 해제 |
| **HUD & 커스텀 SPIR-V** | `vk3d_hud_rect` · `vk3d_hud_num` · `vk3d_hud_text` · `vk3d_hud_sprite` · `vk3d_load_spirv(vert_spv, frag_spv) -> 0\|1` | 2D HUD 사각형, 비트맵 정수, 텍스트, 스프라이트 렌더링; 커스텀 SPIR-V 바이너리 교체(`0x07230203` 매직 및 4바이트 정렬 검증) |
| **입력** | `vk3d_key(scancode)` · `vk3d_key_down(ascii)` · `vk3d_mouse_x()` · `vk3d_mouse_y()` · `vk3d_mouse_btn()` | SDL 스캔코드, ASCII 키 눌림 상태, 마우스 커서 좌표 및 버튼 비트마스크 조회 |

#### `v1.4.0` 쇼케이스 (`examples/vk3d_showcase.jds`)

<details>
<summary><strong><code>examples/vk3d_showcase.jds</code> 빌드 및 실행 레시피 (bash &amp; fish)</strong></summary>

**bash**
```bash
# v1.4.0 Vulkan 3D 쇼케이스 빌드 및 실행 (하드웨어 GPU 또는 Lavapipe 소프트웨어 ICD)
./judeccaFIR build examples/vk3d_showcase.jds --with-stdlib --function main -o vk3d_showcase
./vk3d_showcase

# 헤드리스 CI 프레임 캡처
JUDECCA_VK_DUMP_PPM=/tmp/vk3d_showcase.ppm ./vk3d_showcase
```

**fish**
```fish
# v1.4.0 Vulkan 3D 쇼케이스 빌드 및 실행 (하드웨어 GPU 또는 Lavapipe 소프트웨어 ICD)
./judeccaFIR build examples/vk3d_showcase.jds --with-stdlib --function main -o vk3d_showcase
./vk3d_showcase

# 헤드리스 CI 프레임 캡처
env JUDECCA_VK_DUMP_PPM=/tmp/vk3d_showcase.ppm ./vk3d_showcase
```

</details>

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
- [시작하기 (Getting Started)](Getting-Started-ko) — `judeccaFIR 1.5.1` 다운로드 및 첫 프로그램 실행
