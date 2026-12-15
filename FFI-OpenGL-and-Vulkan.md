[日本語](FFI-OpenGL-and-Vulkan-ja) · **English** · [한국어](FFI-OpenGL-and-Vulkan-ko)

# Dynamic FFI, OpenGL GPU 3D & Native Vulkan 1.x (`v1.3.0`)

`judeccaFIR 1.3.0` brings **Rust-style dynamic FFI (`ffi_*`)**, **automatic C header binding generation (`bindgen`)**, **hardware-accelerated OpenGL 3D (`gl3d_*`)**, and **native dynamic Vulkan 1.x (`vk_*` & `vk3d_*`)** to pure `.jds` programs — with **0% Rust**, **0 lines of user C**, and **zero static linkage** to graphics or windowing libraries.

---

## 1. Zero Static Linkage Architecture

Judecca FIR follows the same runtime-loading philosophy as Rust's **`libloading`** and **`ash`** crates:

- Every compiled `.jds` binary links **only** `libc.so.6` and `libm.so.6` (`ldd` shows no hard dependency on OpenGL, SDL2, or Vulkan).
- System shared libraries (`libGL.so.1`, `libSDL2-2.0.so.0`, `libvulkan.so.1`, or any user-specified `.so`) are resolved dynamically at runtime via `dlopen` / `dlsym`.
- Binaries remain portable across machines with different GPU drivers or headless servers: if a Vulkan ICD or display server is unavailable, initialization fails gracefully (returning `0` or falling back to headless PPM capture) instead of crashing at dynamic-linker startup.

```bash
./judeccaFIR build examples/vulkan_info.jds --with-stdlib --function main -o vulkan_info
ldd ./vulkan_info
# -> libc.so.6, libm.so.6 only (no libvulkan.so.1, libGL.so.1, or libSDL2 static dependency)
```

---

## 2. Rust-Style Dynamic FFI (`ffi_*`)

Call arbitrary C ABI functions from any shared library at runtime without header files or link-time `-l` flags:

| Built-in | Signature | Description |
|---|---|---|
| `ffi_open` | `ffi_open(lib) -> handle` | Opens a shared library via `dlopen` (returns `0` on failure) |
| `ffi_sym` | `ffi_sym(handle, name) -> fn_ptr` | Resolves a symbol address via `dlsym` (returns `0` if not found) |
| `ffi_call0` | `ffi_call0(fn_ptr) -> word` | Invokes a 0-argument C function and returns its 64-bit result |
| `ffi_call1` | `ffi_call1(fn_ptr, a0) -> word` | Invokes a 1-argument C function |
| `ffi_call2` | `ffi_call2(fn_ptr, a0, a1) -> word` | Invokes a 2-argument C function |
| `ffi_call3` | `ffi_call3(fn_ptr, a0, a1, a2) -> word` | Invokes a 3-argument C function |
| `ffi_call4` | `ffi_call4(fn_ptr, a0, a1, a2, a3) -> word` | Invokes a 4-argument C function |
| `ffi_close` | `ffi_close(handle)` | Closes the shared library handle via `dlclose` |
| `ffi_call_f64_1` | `ffi_call_f64_1(fn_ptr, a0_bits) -> f64_bits` | (`v1.2.9`) Invokes a 1-argument `double -> double` C function using IEEE-754 `f64` bit patterns |
| `ffi_call_f64_2` | `ffi_call_f64_2(fn_ptr, a0_bits, a1_bits) -> f64_bits` | (`v1.2.9`) Invokes a 2-argument `(double, double) -> double` C function using IEEE-754 `f64` bit patterns |
| `ffi_f64_from_milli` | `ffi_f64_from_milli(milli) -> f64_bits` | (`v1.2.9`) Converts a milli-scaled integer (`x * 1000`) into an IEEE-754 `f64` bit pattern |
| `ffi_f64_to_milli` | `ffi_f64_to_milli(f64_bits) -> milli` | (`v1.2.9`) Converts an IEEE-754 `f64` bit pattern back into a milli-scaled integer |
| `ffi_buf_alloc` | `ffi_buf_alloc(size_bytes) -> buf_handle` | (`v1.2.9`) Allocates a zeroed, bounds-checked C buffer in the opaque handle table (max 256 live handles; `0` on failure) |
| `ffi_buf_free` | `ffi_buf_free(buf_handle)` | (`v1.2.9`) Frees an opaque C buffer handle and invalidates the slot |
| `ffi_buf_ptr` | `ffi_buf_ptr(buf_handle) -> ptr` | (`v1.2.9`) Returns the raw C pointer of a live buffer handle for passing to `ffi_call*` (`0` if invalid) |
| `ffi_buf_write_i64` | `ffi_buf_write_i64(buf_handle, offset, val)` | (`v1.2.9`) Bounds-checked 64-bit integer write at byte `offset` in a C buffer |
| `ffi_buf_read_i64` | `ffi_buf_read_i64(buf_handle, offset) -> val` | (`v1.2.9`) Bounds-checked 64-bit integer read at byte `offset` from a C buffer |
| `ffi_buf_write_str` | `ffi_buf_write_str(buf_handle, offset, str)` | (`v1.2.9`) Bounds-checked NUL-terminated string write at byte `offset` in a C buffer |

> **Handle Table Safety (`v1.2.7–v1.2.8`):** `ffi_open` returns opaque 1-based handle table indices rather than raw `dlopen` pointers. Invalid, closed, or zero handles are rejected before reaching `dlsym` / `dlclose`, preventing use-after-free, double-`dlclose`, and unintended `RTLD_DEFAULT` symbol resolution.

### Complete Runnable `.jds` FFI Example

```jds
// ffi_demo.jds
word u64;

fn main() -> word {
    let libc: word = ffi_open("libc.so.6");
    if libc == 0 {
        return 1;
    }

    // Resolve and call getpid() -> pid_t
    let fn_getpid: word = ffi_sym(libc, "getpid");
    let pid: word = ffi_call0(fn_getpid);

    // Resolve and call strlen("judecca") -> 7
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

### Automatic C Header Binding Generator (`judeccaFIR bindgen`, `v1.3.0`)

Instead of hand-writing `ffi_open` / `ffi_sym` / `ffi_call*` wrappers, use **`judeccaFIR bindgen`** to automatically generate a `.jds` FFI binding module directly from any C header file (`.h`):

```bash
./judeccaFIR bindgen <header.h> <libname> [-o out.jds]

# Example: generate .jds bindings from a C header for libm.so.6
./judeccaFIR bindgen /usr/include/math.h libm.so.6 -o math_ffi.jds
```

- Parses C function prototypes in `<header.h>` and emits ready-to-use `.jds` wrappers targeting `<libname>` via dynamic `ffi_*` calls (still preserving zero static linkage).
- Omit `-o out.jds` to print the generated `.jds` bindings directly to stdout.

---

## 3. Hardware-Accelerated OpenGL 3D (`gl3d_*`)

The `gl3d_*` stdlib module dynamically loads `libSDL2-2.0.so.0` and `libGL.so.1` via `dlopen` to provide hardware-accelerated 3D rendering with a depth buffer (Z-buffer), perspective camera, shaded voxel/box geometry, and a 2D HUD overlay directly from pure `.jds`.

| Built-in | Signature | Description |
|---|---|---|
| `gl3d_open` | `gl3d_open(width, height)` | Creates an SDL2 + OpenGL 3D window and Z-buffer context |
| `gl3d_begin` | `gl3d_begin(sky_rgb)` | Clears color and depth buffers with 24-bit `0xRRGGBB` sky color |
| `gl3d_camera` | `gl3d_camera(x, y, z, yaw10, pitch10)` | Sets camera position (fixed-point units) and orientation (`yaw10`/`pitch10` in tenths of a degree) |
| `gl3d_cube` | `gl3d_cube(x, y, z, size, top_rgb, side_rgb, bottom_rgb)` | Draws a shaded 3D cube with distinct top, side, and bottom colors |
| `gl3d_box` | `gl3d_box(x, y, z, w, h, d, top_rgb, side_rgb)` | Draws an arbitrary 3D box (ideal for character limbs, mobs, trees, and props) |
| `gl3d_hud_rect` | `gl3d_hud_rect(x, y, w, h, rgb)` | Draws a 2D HUD rectangle over the 3D scene (crosshair, hearts, hotbar) |
| `gl3d_hud_num` | `gl3d_hud_num(x, y, value, rgb)` | Renders a crisp 2D bitmap integer on the HUD (FPS, counters, score) |
| `gl3d_fps` | `gl3d_fps() -> fps` | Returns the smoothed frames-per-second counter for the active OpenGL 3D window (`v1.2.6`) |
| `gl3d_present` | `gl3d_present() -> quit_req` | Swaps buffers and polls input events; returns `1` if quit was requested |
| `gl3d_key` | `gl3d_key(scancode) -> 0\|1` | Returns `1` if SDL scancode is pressed (`26`=W, `4`=A, `22`=S, `7`=D, `44`=Space, `41`=ESC, `255`=Close, `254`=Headless) |
| `gl3d_close` | `gl3d_close()` | Destroys the OpenGL context and closes the window |

### Pure `.jds` 3D Voxel World (`examples/judecca_craft_gpu3d.jds`)

`examples/judecca_craft_gpu3d.jds` is a complete first-person 3D voxel world written **100% in `.jds`** (0 lines of C, 0% Rust) featuring procedural terrain, trees, dynamic sky/HUD, block selection, and animated mobs with AI:

```bash
./judeccaFIR build examples/judecca_craft_gpu3d.jds --with-stdlib --function main -o judecca_craft
./judecca_craft
```

---

## 4. Native Dynamic Vulkan 1.x (`vk_*` & `vk3d_*`)

Judecca FIR loads `libvulkan.so.1` dynamically at runtime (just like Rust's `ash`), exposing both a low-level **Device & VRAM Probe API (`vk_*`)** and a full **Swapchain + Depth Buffer + SPIR-V 1.0 Graphics Pipeline 3D Renderer (`vk3d_*`)**.

### 4.1 Device & VRAM Probe API (`vk_*`)

| Built-in | Signature | Description |
|---|---|---|
| `vk_init` | `vk_init() -> 0\|1` | Loads `libvulkan.so.1`, creates `VkInstance`, and selects a physical/logical device (`1` on success, `0` if no Vulkan ICD) |
| `vk_device_count` | `vk_device_count() -> count` | Returns the number of enumerated Vulkan physical devices |
| `vk_device_vendor` | `vk_device_vendor() -> vendor_id` | Returns the PCI vendor ID of the active GPU (e.g. `0x10DE` NVIDIA, `0x1002` AMD, `0x8086` Intel) |
| `vk_device_api_ver` | `vk_device_api_ver() -> ver` | Returns the Vulkan API version encoded as `major * 100 + minor` (e.g. `103` for Vulkan 1.3) |
| `vk_alloc_buf` | `vk_alloc_buf(size_bytes) -> handle` | Allocates a `VkBuffer` backed by `VkDeviceMemory` on the GPU (returns `0` on failure) |
| `vk_free_buf` | `vk_free_buf(handle)` | Frees a previously allocated GPU buffer and its device memory |
| `vk_print_info` | `vk_print_info()` | Prints detected GPU name, driver, vendor ID, and Vulkan API version to stdout |
| `vk_shutdown` | `vk_shutdown()` | Destroys the logical device, `VkInstance`, and unloads `libvulkan.so.1` |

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
# Prints GPU info and returns e.g. 103 (Vulkan 1.3), or 0 if no Vulkan ICD is present
```

### 4.2 Swapchain + Depth Buffer + SPIR-V 1.0 3D Renderer (`vk3d_*`)

The `vk3d_*` runtime builds a complete Vulkan 1.x graphics pipeline on top of `dlopen("libvulkan.so.1")` — including an SDL2 Vulkan surface, `VkSwapchainKHR`, depth attachment (`VK_FORMAT_D32_SFLOAT`), embedded SPIR-V 1.0 vertex/fragment shader modules, and dynamic vertex upload — while mirroring the ergonomic `gl3d_*` call surface:

| Built-in | Signature | Description |
|---|---|---|
| `vk3d_open` | `vk3d_open(width, height)` | Initializes Vulkan instance, swapchain, depth buffer, and SPIR-V 1.0 graphics pipeline |
| `vk3d_begin` | `vk3d_begin(sky_rgb)` | Begins a Vulkan render pass cleared to 24-bit `0xRRGGBB` sky color and resets depth buffer |
| `vk3d_camera` | `vk3d_camera(x, y, z, yaw10, pitch10)` | Updates the 3D perspective camera transform (position + `yaw10`/`pitch10`) |
| `vk3d_cube` | `vk3d_cube(x, y, z, size, top_rgb, side_rgb, bottom_rgb)` | Appends a shaded 3D cube to the current Vulkan frame batch |
| `vk3d_box` | `vk3d_box(x, y, z, w, h, d, top_rgb, side_rgb)` | Appends an arbitrary 3D box to the current Vulkan frame batch |
| `vk3d_tri` | `vk3d_tri(...)` | (`v1.2.9`) Appends an arbitrary 3D triangle primitive to the current Vulkan frame batch |
| `vk3d_light` | `vk3d_light(dx, dy, dz)` | (`v1.2.9`) Sets the directional Lambertian light vector for 3D shading |
| `vk3d_load_spirv` | `vk3d_load_spirv(vert_spv, frag_spv) -> 0\|1` | (`v1.2.9`) Overrides the built-in shaders with custom SPIR-V binaries (validates `0x07230203` magic and 4-byte aligned size) |
| `vk3d_hud_rect` | `vk3d_hud_rect(x, y, w, h, rgb)` | Draws a 2D HUD rectangle over the Vulkan 3D scene (`v1.2.6`) |
| `vk3d_hud_num` | `vk3d_hud_num(x, y, value, rgb)` | Renders a crisp 2D bitmap integer on the Vulkan HUD (`v1.2.6`) |
| `vk3d_fps` | `vk3d_fps() -> fps` | Returns the smoothed frames-per-second counter for the active Vulkan 3D window (`v1.2.6`) |
| `vk3d_present` | `vk3d_present() -> quit_req` | Submits the command buffer, presents the swapchain image, and polls input (`1` on quit) |
| `vk3d_key` | `vk3d_key(scancode) -> 0\|1` | Returns `1` if the given SDL scancode is currently pressed |
| `vk3d_key_down` | `vk3d_key_down(ascii) -> 0\|1` | (`v1.2.9`) Returns `1` if the given ASCII key is currently held down |
| `vk3d_mouse_x` | `vk3d_mouse_x() -> x` | (`v1.2.9`) Returns the current mouse cursor X coordinate in the Vulkan window |
| `vk3d_mouse_y` | `vk3d_mouse_y() -> y` | (`v1.2.9`) Returns the current mouse cursor Y coordinate in the Vulkan window |
| `vk3d_mouse_btn` | `vk3d_mouse_btn() -> mask` | (`v1.2.9`) Returns the active mouse button bitmask |
| `vk3d_close` | `vk3d_close()` | Waits for device idle, destroys swapchain/pipeline/depth resources, and closes the window |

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
# Build & run interactively on a Vulkan-capable GPU (or software ICD such as Lavapipe)
./judeccaFIR build examples/vulkan_3d_demo.jds --with-stdlib --function main -o vulkan_3d_demo
./vulkan_3d_demo
```

> **Headless Frame Capture (`JUDECCA_VK_DUMP_PPM`):**
> Set `JUDECCA_VK_DUMP_PPM=/tmp/vk_frame.ppm` to copy the rendered Vulkan framebuffer back to host memory and write a standard `.ppm` image automatically — ideal for automated CI visual verification and headless servers:
> ```bash
> JUDECCA_VK_DUMP_PPM=/tmp/vk_frame.ppm ./vulkan_3d_demo
> ```

---

## Related Pages

- [Stdlib: f64, FS, Sockets & GUI](Stdlib-f64-and-GUI) — 2D 60 FPS GUI (`gui_*`), `f64` math, filesystem, and TCP sockets
- [Concurrency, JSON & HTTP/HTTPS (TLS)](Concurrency-JSON-and-HTTP) — Multithreading, atomics, channels, JSON, and `dlopen(libssl)` HTTPS
- [Getting Started](Getting-Started) — Download `judeccaFIR 1.3.0` and run your first program
