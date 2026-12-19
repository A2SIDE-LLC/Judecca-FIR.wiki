[日本語](FFI-OpenGL-and-Vulkan-ja) · **English** · [한국어](FFI-OpenGL-and-Vulkan-ko)

# Dynamic FFI, OpenGL GPU 3D & Native Vulkan 1.x (`v1.5.0`)

`judeccaFIR 1.5.0` brings **Rust-style dynamic FFI (`ffi_*`)**, **automatic C header binding generation (`bindgen`)**, **hardware-accelerated OpenGL 3D (`gl3d_*`)**, and **native dynamic Vulkan 1.x (`vk_*` & `vk3d_*`)** to pure `.jds` programs (and `v1.5.0` Mode B spawned derivative languages via [Variant Forge](Variant-Forge)) — with **0% Rust**, **0 lines of user C**, and **zero static linkage** to graphics or windowing libraries.

---

## 1. Zero Static Linkage Architecture

Judecca FIR follows the same runtime-loading philosophy as Rust's **`libloading`** and **`ash`** crates:

- Every compiled `.jds` binary links **only** `libc.so.6` and `libm.so.6` (`ldd` shows no hard dependency on OpenGL, SDL2, or Vulkan).
- System shared libraries (`libGL.so.1`, `libSDL2-2.0.so.0`, `libvulkan.so.1`, or any user-specified `.so`) are resolved dynamically at runtime via `dlopen` / `dlsym`.
- Binaries remain portable across machines with different GPU drivers or headless servers: if a Vulkan ICD or display server is unavailable, initialization fails gracefully (returning `0` or falling back to headless PPM capture) instead of crashing at dynamic-linker startup.

```mermaid
flowchart LR
    SRC[".jds Source"] --> COMP["judeccaFIR --with-stdlib"]
    COMP --> BIN["Zero-Static-Dep Binary (libc.so.6 + libm.so.6)"]
    BIN --> DL["Runtime dlopen / dlsym"]
    DL --> VK["libvulkan.so.1"]
    DL --> GL["libGL.so.1"]
    DL --> SDL["libSDL2-2.0.so.0"]
    DL --> IMG["libpng16.so / libjpeg.so"]
```

```bash
./judeccaFIR build examples/vulkan_info.jds --with-stdlib --function main -o vulkan_info
ldd ./vulkan_info
# -> libc.so.6, libm.so.6 only (no libvulkan.so.1, libGL.so.1, libSDL2, libpng16, or libjpeg static dependency)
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

## 3. Hardware-Accelerated OpenGL 3D (`gl3d_*` — `v1.4.0` Parity)

The `gl3d_*` stdlib module dynamically loads `libSDL2-2.0.so.0`, `libGL.so.1`, and optional image codecs (`libpng16` / `libjpeg`) via `dlopen` to provide hardware-accelerated 3D rendering with full `v1.4.0` parity alongside `vk3d_*`: depth buffer (Z-buffer), perspective & look-at cameras, fog, lighting, alpha blending, wireframe mode, procedural primitives, Wavefront `.obj` meshes, textures, and a 2D HUD overlay directly from pure `.jds`.

| Category | Built-in | Description |
|---|---|---|
| **Window & Frame** | `gl3d_open(w, h)` · `gl3d_begin(sky_rgb)` · `gl3d_present() -> quit` · `gl3d_close()` | Creates the SDL2 + OpenGL 3D window/Z-buffer context, clears framebuffers, swaps/polls events, and cleans up |
| **Window Metrics** | `gl3d_width() -> w` · `gl3d_height() -> h` · `gl3d_fps() -> fps` | (`v1.4.0`) Queries live resizable viewport dimensions and smoothed FPS counter |
| **Camera & World** | `gl3d_camera(x, y, z, yaw10, pitch10)` · `gl3d_look_at(...)` · `gl3d_fov(deg)` · `gl3d_fog(...)` | Sets Euler or look-at camera transform, vertical field of view, and distance fog |
| **Lighting & State** | `gl3d_light(dx, dy, dz)` · `gl3d_blend(mode)` · `gl3d_wireframe(on)` | Configures directional lighting, alpha blending, and wireframe polygon rendering |
| **3D Primitives** | `gl3d_cube` · `gl3d_box` · `gl3d_tri` · `gl3d_sphere` · `gl3d_plane` · `gl3d_cylinder` · `gl3d_line` · `gl3d_grid` | Draws shaded cubes, boxes, triangles, spheres, planes, cylinders, 3D lines, and reference grids |
| **Wavefront `.obj` Meshes** | `gl3d_mesh_load(path) -> id` · `gl3d_mesh_draw(id, ...)` · `gl3d_mesh_free(id)` | (`v1.4.0`) Loads, draws, and frees Wavefront `.obj` 3D meshes |
| **Textures** | `gl3d_tex_load(path) -> id` · `gl3d_tex_checker(...) -> id` · `gl3d_tex_bind(id)` · `gl3d_tex_free(id)` | (`v1.4.0`) Loads PNG/JPEG (via `dlopen`) or PPM/BMP/TGA textures, generates procedural checkerboards, and binds/frees texture handles |
| **2D HUD & Input** | `gl3d_hud_rect` · `gl3d_hud_num` · `gl3d_hud_text` · `gl3d_key` · `gl3d_key_down` · `gl3d_mouse_x/y/btn` | Renders 2D HUD rectangles, bitmap integers, and text; reads SDL scancodes, ASCII keys, and mouse position/buttons |

### Pure `.jds` 3D Voxel World (`examples/judecca_craft_gpu3d.jds`) & `gl3d_showcase.jds`

`examples/judecca_craft_gpu3d.jds` is a complete first-person 3D voxel world written **100% in `.jds`** (no hand-written C, 0% Rust), and `examples/gl3d_showcase.jds` demonstrates the full `v1.4.0` OpenGL 3D parity feature set:

<details>
<summary><strong>Build &amp; run recipes (bash &amp; fish) for <code>examples/gl3d_showcase.jds</code></strong></summary>

**bash**
```bash
# Build and run the v1.4.0 OpenGL 3D showcase
./judeccaFIR build examples/gl3d_showcase.jds --with-stdlib --function main -o gl3d_showcase
./gl3d_showcase

# Or build the pure .jds voxel world
./judeccaFIR build examples/judecca_craft_gpu3d.jds --with-stdlib --function main -o judecca_craft
./judecca_craft
```

**fish**
```fish
# Build and run the v1.4.0 OpenGL 3D showcase
./judeccaFIR build examples/gl3d_showcase.jds --with-stdlib --function main -o gl3d_showcase
./gl3d_showcase

# Or build the pure .jds voxel world
./judeccaFIR build examples/judecca_craft_gpu3d.jds --with-stdlib --function main -o judecca_craft
./judecca_craft
```

</details>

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

### 4.2 Swapchain + Depth Buffer + SPIR-V 1.0 3D Renderer (`vk3d_*` — `v1.4.0`)

The `vk3d_*` runtime builds a complete Vulkan 1.x graphics pipeline on top of `dlopen("libvulkan.so.1")` — including an SDL2 Vulkan surface, resizable `VkSwapchainKHR`, depth attachment (`VK_FORMAT_D32_SFLOAT`), embedded SPIR-V 1.0 vertex/fragment shader modules, dynamic vertex upload, Wavefront `.obj` meshes, PNG/JPEG (`dlopen`) + PPM/BMP/TGA textures, sky/fog/materials/lighting, and 2D HUD text & sprites — while mirroring the ergonomic `gl3d_*` call surface:

| Category | Built-in | Description |
|---|---|---|
| **Window & Swapchain Resize** | `vk3d_open(w, h)` · `vk3d_begin(sky_rgb)` · `vk3d_present() -> quit` · `vk3d_close()` · `vk3d_width()` · `vk3d_height()` · `vk3d_fps()` | Initializes Vulkan instance, resizable swapchain, depth buffer, and SPIR-V 1.0 pipeline; manages frame submission, live viewport dimensions, FPS counter, and cleanup |
| **Camera & World** | `vk3d_camera(x, y, z, yaw10, pitch10)` · `vk3d_look_at(...)` · `vk3d_fov(deg)` · `vk3d_sky(...)` · `vk3d_fog(...)` | Configures Euler or look-at perspective cameras, vertical FOV, sky gradient/backdrop, and distance fog |
| **Materials, Lighting & State** | `vk3d_material(...)` · `vk3d_light(dx, dy, dz)` · `vk3d_light_set(...)` · `vk3d_blend(mode)` · `vk3d_wireframe(on)` · `vk3d_cull(mode)` | Controls surface material properties, directional/multi-light parameters, alpha blending, wireframe rendering, and face culling |
| **Primitives** | `vk3d_cube` · `vk3d_box` · `vk3d_tri` · `vk3d_sphere` · `vk3d_plane` · `vk3d_cylinder` · `vk3d_line` · `vk3d_grid` | Appends shaded cubes, boxes, arbitrary triangles, spheres, planes, cylinders, 3D lines, and reference grids to the current Vulkan frame batch |
| **Wavefront `.obj` Meshes** | `vk3d_mesh_load(path) -> id` · `vk3d_mesh_draw(id, ...)` · `vk3d_mesh_free(id)` | (`v1.4.0`) Loads, renders, and frees Wavefront `.obj` 3D meshes |
| **Textures** | `vk3d_tex_load(path) -> id` · `vk3d_tex_checker(...) -> id` · `vk3d_tex_bind(id)` · `vk3d_tex_free(id)` | (`v1.4.0`) Loads PNG/JPEG (via `dlopen` `libpng16`/`libjpeg`) as well as built-in PPM/BMP/TGA decoders, generates procedural checkerboards, and binds/frees GPU texture handles |
| **HUD & Custom SPIR-V** | `vk3d_hud_rect` · `vk3d_hud_num` · `vk3d_hud_text` · `vk3d_hud_sprite` · `vk3d_load_spirv(vert_spv, frag_spv) -> 0\|1` | Renders 2D HUD rectangles, bitmap integers, text, and textured sprites; hot-swaps custom SPIR-V binaries (validating `0x07230203` magic and 4-byte alignment) |
| **Input** | `vk3d_key(scancode)` · `vk3d_key_down(ascii)` · `vk3d_mouse_x()` · `vk3d_mouse_y()` · `vk3d_mouse_btn()` | Reads SDL scancodes, held ASCII keys, mouse cursor coordinates, and active mouse button bitmask |

#### `v1.4.0` Showcase (`examples/vk3d_showcase.jds`)

<details>
<summary><strong>Build &amp; run recipes (bash &amp; fish) for <code>examples/vk3d_showcase.jds</code></strong></summary>

**bash**
```bash
# Build and run the v1.4.0 Vulkan 3D showcase (hardware GPU or software ICD such as Lavapipe)
./judeccaFIR build examples/vk3d_showcase.jds --with-stdlib --function main -o vk3d_showcase
./vk3d_showcase

# Headless CI frame capture
JUDECCA_VK_DUMP_PPM=/tmp/vk3d_showcase.ppm ./vk3d_showcase
```

**fish**
```fish
# Build and run the v1.4.0 Vulkan 3D showcase (hardware GPU or software ICD such as Lavapipe)
./judeccaFIR build examples/vk3d_showcase.jds --with-stdlib --function main -o vk3d_showcase
./vk3d_showcase

# Headless CI frame capture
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
- [Getting Started](Getting-Started) — Download `judeccaFIR 1.5.0` and run your first program
