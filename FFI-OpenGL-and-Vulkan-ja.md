**日本語** · [English](FFI-OpenGL-and-Vulkan) · [한국어](FFI-OpenGL-and-Vulkan-ko)

# 動的 FFI・OpenGL GPU 3D・ネイティブ Vulkan 1.x（`v1.5.2`）

`judeccaFIR 1.5.2` では、純粋な `.jds` プログラム（および [Variant Forge](Variant-Forge-ja) `v1.5.2` Mode B 派生言語）から **Rust 風の動的 FFI（`ffi_*`）**、**C ヘッダ自動バインディング生成（`bindgen`）**、**ハードウェアアクセラレーション対応 OpenGL 3D（`gl3d_*`）**、および **ネイティブ動的 Vulkan 1.x（`vk_*` & `vk3d_*`）** を利用できます。**Rust 0%**、**ユーザー側 手書き C なし**、そしてグラフィックス／ウィンドウライブラリへの **静的リンクゼロ** で動作します。

---

## 1. ゼロ静的リンク設計（Zero Static Linkage）

Judecca FIR は、Rust の **`libloading`** や **`ash`** クレートと同様の動的ロード設計を採用しています。

- コンパイル済みの `.jds` バイナリが静的リンクするのは **`libc.so.6` と `libm.so.6` のみ** です（`ldd` に OpenGL・SDL2・Vulkan への直接依存は現れません）。
- システム共有ライブラリ（`libGL.so.1`、`libSDL2-2.0.so.0`、`libvulkan.so.1`、あるいは任意の `.so`）は、実行時に `dlopen` / `dlsym` で動的に解決されます。
- GPU ドライバ環境が異なるマシンやヘッドレスサーバー上でも安全に起動できます。Vulkan ICD やディスプレイが存在しない場合でも、動的リンカ起動時にクラッシュせず、初期化関数が `0` を返すかヘッドレス PPM 出力へフォールバックします。

```mermaid
flowchart LR
    SRC[".jds ソース"] --> COMP["judeccaFIR --with-stdlib"]
    COMP --> BIN["ゼロ静的依存バイナリ (libc.so.6 + libm.so.6)"]
    BIN --> DL["実行時 dlopen / dlsym"]
    DL --> VK["libvulkan.so.1"]
    DL --> GL["libGL.so.1"]
    DL --> SDL["libSDL2-2.0.so.0"]
    DL --> IMG["libpng16.so / libjpeg.so"]
```

```bash
./judeccaFIR build examples/vulkan_info.jds --with-stdlib --function main -o vulkan_info
ldd ./vulkan_info
# -> libc.so.6 と libm.so.6 のみ（libvulkan.so.1 / libGL.so.1 / libSDL2 / libpng16 / libjpeg への静的依存なし）
```

---

## 2. Rust 風 動的 FFI（`ffi_*`）

ヘッダファイルやリンク時の `-l` フラグなしで、任意の共有ライブラリの C ABI 関数を実行時に直接呼び出せます。

| 組み込み関数 | シグネチャ | 説明 |
|---|---|---|
| `ffi_open` | `ffi_open(lib) -> handle` | `dlopen` で共有ライブラリを開く（失敗時は `0`） |
| `ffi_sym` | `ffi_sym(handle, name) -> fn_ptr` | `dlsym` でシンボルアドレスを解決する（未検出時は `0`） |
| `ffi_call0` | `ffi_call0(fn_ptr) -> word` | 引数 0 個の C 関数を呼び出し 64 ビット結果を返す |
| `ffi_call1` | `ffi_call1(fn_ptr, a0) -> word` | 引数 1 個の C 関数を呼び出す |
| `ffi_call2` | `ffi_call2(fn_ptr, a0, a1) -> word` | 引数 2 個の C 関数を呼び出す |
| `ffi_call3` | `ffi_call3(fn_ptr, a0, a1, a2) -> word` | 引数 3 個の C 関数を呼び出す |
| `ffi_call4` | `ffi_call4(fn_ptr, a0, a1, a2, a3) -> word` | 引数 4 個の C 関数を呼び出す |
| `ffi_close` | `ffi_close(handle)` | `dlclose` で共有ライブラリハンドルを閉じる |
| `ffi_call_f64_1` | `ffi_call_f64_1(fn_ptr, a0_bits) -> f64_bits` | （`v1.2.9`）IEEE-754 `f64` ビット表現で 1 引数 `double -> double` の C 関数を呼び出す |
| `ffi_call_f64_2` | `ffi_call_f64_2(fn_ptr, a0_bits, a1_bits) -> f64_bits` | （`v1.2.9`）IEEE-754 `f64` ビット表現で 2 引数 `(double, double) -> double` の C 関数を呼び出す |
| `ffi_f64_from_milli` | `ffi_f64_from_milli(milli) -> f64_bits` | （`v1.2.9`）ミリ単位の整数（`x * 1000`）を IEEE-754 `f64` ビット表現へ変換 |
| `ffi_f64_to_milli` | `ffi_f64_to_milli(f64_bits) -> milli` | （`v1.2.9`）IEEE-754 `f64` ビット表現をミリ単位の整数へ変換 |
| `ffi_buf_alloc` | `ffi_buf_alloc(size_bytes) -> buf_handle` | （`v1.2.9`）不透明な境界チェック付き C バッファハンドルを確保（最大 256 同時ハンドル、失敗時 `0`） |
| `ffi_buf_free` | `ffi_buf_free(buf_handle)` | （`v1.2.9`）不透明 C バッファハンドルを解放しスロットを無効化 |
| `ffi_buf_ptr` | `ffi_buf_ptr(buf_handle) -> ptr` | （`v1.2.9`）`ffi_call*` へ渡すための生 C ポインタを取得（無効時は `0`） |
| `ffi_buf_write_i64` | `ffi_buf_write_i64(buf_handle, offset, val)` | （`v1.2.9`）C バッファのバイト位置 `offset` へ境界チェック付き 64 ビット整数を書き込み |
| `ffi_buf_read_i64` | `ffi_buf_read_i64(buf_handle, offset) -> val` | （`v1.2.9`）C バッファのバイト位置 `offset` から境界チェック付き 64 ビット整数を読み出し |
| `ffi_buf_write_str` | `ffi_buf_write_str(buf_handle, offset, str)` | （`v1.2.9`）C バッファのバイト位置 `offset` へ境界チェック付き NUL 終端文字列を書き込み |

> **ハンドルテーブルによる安全性（`v1.2.7–v1.2.8`）:** `ffi_open` は生の `dlopen` ポインタではなく、不透明な 1 始まりのハンドルテーブルインデックスを返します。無効・クローズ済み・`0` のハンドルは `dlsym` / `dlclose` 前に拒否されるため、UAF・二重 `dlclose`・意図しない `RTLD_DEFAULT` 解決を防止します。

### 実行可能な `.jds` FFI サンプル

```jds
// ffi_demo.jds
word u64;

fn main() -> word {
    let libc: word = ffi_open("libc.so.6");
    if libc == 0 {
        return 1;
    }

    // getpid() -> pid_t を動的解決して呼び出し
    let fn_getpid: word = ffi_sym(libc, "getpid");
    let pid: word = ffi_call0(fn_getpid);

    // strlen("judecca") -> 7 を動的解決して呼び出し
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

### C ヘッダ自動 FFI バインディング生成（`judeccaFIR bindgen`、`v1.3.0`）

`ffi_open` / `ffi_sym` / `ffi_call*` のラッパーを手書きする代わりに、**`judeccaFIR bindgen`** を使って任意の C ヘッダファイル（`.h`）から `.jds` FFI バインディングを自動生成できます。

```bash
./judeccaFIR bindgen <header.h> <libname> [-o out.jds]

# 例: C ヘッダから libm.so.6 向けの .jds バインディングを生成
./judeccaFIR bindgen /usr/include/math.h libm.so.6 -o math_ffi.jds
```

- `<header.h>` 内の C 関数プロトタイプを解析し、`<libname>` を動的 `ffi_*` 呼び出しで扱う `.jds` ラッパーを自動出力します（ゼロ静的リンク設計を維持）。
- `-o out.jds` を省略すると、生成された `.jds` バインディングが標準出力へ出力されます。

---

## 3. ハードウェアアクセラレーション OpenGL 3D（`gl3d_*` — `v1.4.0` パリティ）

`gl3d_*` 標準ライブラリは `libSDL2-2.0.so.0`、`libGL.so.1`、および任意の画像デコーダ（`libpng16` / `libjpeg`）を `dlopen` で動的ロードし、純粋な `.jds` から `vk3d_*` と完全パリティの `v1.4.0` 3D 描画機能（深度バッファ、透視投影・Look-At カメラ、フォグ、ライティング、アルファブレンド、ワイヤーフレーム、基本 3D プリミティブ、Wavefront `.obj` メッシュ、テクスチャ、2D HUD オーバーレイ）をハードウェアアクセラレーションで実行できます。

| カテゴリ | 組み込み関数 | 説明 |
|---|---|---|
| **ウィンドウ & フレーム** | `gl3d_open(w, h)` · `gl3d_begin(sky_rgb)` · `gl3d_present() -> quit` · `gl3d_close()` | SDL2 + OpenGL 3D ウィンドウと Z バッファを作成し、クリア・スワップ・イベント処理・破棄を実行 |
| **ウィンドウサイズ & FPS** | `gl3d_width() -> w` · `gl3d_height() -> h` · `gl3d_fps() -> fps` | （`v1.4.0`）リサイズ可能なビューポートの現在寸法と平滑化 FPS カウンタを取得 |
| **カメラ & ワールド** | `gl3d_camera(x, y, z, yaw10, pitch10)` · `gl3d_look_at(...)` · `gl3d_fov(deg)` · `gl3d_fog(...)` | オイラー角／Look-At カメラ変換、垂直視野角（FOV）、距離フォグを設定 |
| **照明 & 描画状態** | `gl3d_light(dx, dy, dz)` · `gl3d_blend(mode)` · `gl3d_wireframe(on)` | 平行光源、アルファブレンディング、ワイヤーフレーム描画を制御 |
| **3D プリミティブ** | `gl3d_cube` · `gl3d_box` · `gl3d_tri` · `gl3d_sphere` · `gl3d_plane` · `gl3d_cylinder` · `gl3d_line` · `gl3d_grid` | 陰影付きキューブ・ボックス・三角形・球・平面・円柱・3D ライン・グリッドを描画 |
| **Wavefront `.obj` メッシュ** | `gl3d_mesh_load(path) -> id` · `gl3d_mesh_draw(id, ...)` · `gl3d_mesh_free(id)` | （`v1.4.0`）Wavefront `.obj` 3D メッシュの読み込み・描画・解放 |
| **テクスチャ** | `gl3d_tex_load(path) -> id` · `gl3d_tex_checker(...) -> id` · `gl3d_tex_bind(id)` · `gl3d_tex_free(id)` | （`v1.4.0`）PNG/JPEG（`dlopen`）や PPM/BMP/TGA テクスチャの読み込み、チェッカーボード生成、バインド・解放 |
| **2D HUD & 入力** | `gl3d_hud_rect` · `gl3d_hud_num` · `gl3d_hud_text` · `gl3d_key` · `gl3d_key_down` · `gl3d_mouse_x/y/btn` | 2D HUD 矩形・ビットマップ整数・テキストを描画し、SDL スキャンコード・ASCII キー・マウス座標／ボタンを取得 |

### 純粋 `.jds` 3D ボクセルワールド（`examples/judecca_craft_gpu3d.jds`）& `gl3d_showcase.jds`

`examples/judecca_craft_gpu3d.jds` は **100% `.jds` のみ**（手書き C なし、Rust 0%）で書かれた一人称 3D ボクセルワールドであり、`examples/gl3d_showcase.jds` では `v1.4.0` OpenGL 3D パリティ機能をまとめて試せます。

<details>
<summary><strong><code>examples/gl3d_showcase.jds</code> のビルド＆実行レシピ（bash &amp; fish）</strong></summary>

**bash**
```bash
# v1.4.0 OpenGL 3D ショーケースをビルド＆実行
./judeccaFIR build examples/gl3d_showcase.jds --with-stdlib --function main -o gl3d_showcase
./gl3d_showcase

# 純粋 .jds 3D ボクセルワールドをビルド＆実行
./judeccaFIR build examples/judecca_craft_gpu3d.jds --with-stdlib --function main -o judecca_craft
./judecca_craft
```

**fish**
```fish
# v1.4.0 OpenGL 3D ショーケースをビルド＆実行
./judeccaFIR build examples/gl3d_showcase.jds --with-stdlib --function main -o gl3d_showcase
./gl3d_showcase

# 純粋 .jds 3D ボクセルワールドをビルド＆実行
./judeccaFIR build examples/judecca_craft_gpu3d.jds --with-stdlib --function main -o judecca_craft
./judecca_craft
```

</details>

---

## 4. ネイティブ動的 Vulkan 1.x（`vk_*` & `vk3d_*`）

Judecca FIR は Rust の `ash` と同様に `libvulkan.so.1` を実行時に動的ロードし、低レベルの **デバイス＆VRAM プローブ API（`vk_*`）** と、**スワップチェーン＋深度バッファ＋SPIR-V 1.0 グラフィックスパイプラインを備えた 3D レンダラ（`vk3d_*`）** の両方を提供します。

### 4.1 デバイス＆VRAM プローブ API（`vk_*`）

| 組み込み関数 | シグネチャ | 説明 |
|---|---|---|
| `vk_init` | `vk_init() -> 0\|1` | `libvulkan.so.1` をロードし、`VkInstance` と物理／論理デバイスを初期化（成功時 `1`、ICD 不在時 `0`） |
| `vk_device_count` | `vk_device_count() -> count` | 検出された Vulkan 物理デバイス数を返す |
| `vk_device_vendor` | `vk_device_vendor() -> vendor_id` | アクティブ GPU の PCI ベンダー ID を返す（例：`0x10DE` NVIDIA、`0x1002` AMD、`0x8086` Intel） |
| `vk_device_api_ver` | `vk_device_api_ver() -> ver` | Vulkan API バージョンを `major * 100 + minor` 形式で返す（例：Vulkan 1.3 なら `103`） |
| `vk_alloc_buf` | `vk_alloc_buf(size_bytes) -> handle` | GPU 上に `VkDeviceMemory` 付きの `VkBuffer` を確保する（失敗時 `0`） |
| `vk_free_buf` | `vk_free_buf(handle)` | 確保済みの GPU バッファとデバイスメモリを解放する |
| `vk_print_info` | `vk_print_info()` | 検出された GPU 名・ドライバ・ベンダー ID・Vulkan API バージョンを標準出力に表示 |
| `vk_shutdown` | `vk_shutdown()` | 論理デバイス・`VkInstance` を破棄し `libvulkan.so.1` をアンロード |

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
# GPU 情報を表示し、Vulkan 1.3 環境なら 103（Vulkan ICD 不在時は 0）を返します
```

### 4.2 スワップチェーン＋深度バッファ＋SPIR-V 1.0 3D レンダラ（`vk3d_*` — `v1.4.0`）

`vk3d_*` ランタイムは `dlopen("libvulkan.so.1")` 上に完全な Vulkan 1.x グラフィックスパイプラインを構築します。SDL2 Vulkan サーフェス、リサイズ対応 `VkSwapchainKHR`、深度アタッチメント（`VK_FORMAT_D32_SFLOAT`）、組み込み SPIR-V 1.0 頂点／フラグメントシェーダ、動的頂点バッファ転送、Wavefront `.obj` メッシュ、PNG/JPEG（`dlopen`）＋PPM/BMP/TGA テクスチャ、空・フォグ・マテリアル・ライティング、2D HUD テキスト＆スプライトを内包しつつ、`gl3d_*` と同じ直感的な API で描画できます。

| カテゴリ | 組み込み関数 | 説明 |
|---|---|---|
| **ウィンドウ & スワップチェーンリサイズ** | `vk3d_open(w, h)` · `vk3d_begin(sky_rgb)` · `vk3d_present() -> quit` · `vk3d_close()` · `vk3d_width()` · `vk3d_height()` · `vk3d_fps()` | Vulkan インスタンス・リサイズ対応スワップチェーン・深度バッファ・SPIR-V 1.0 パイプラインを初期化し、フレーム送信・現在寸法・FPS 取得・破棄を管理 |
| **カメラ & ワールド** | `vk3d_camera(x, y, z, yaw10, pitch10)` · `vk3d_look_at(...)` · `vk3d_fov(deg)` · `vk3d_sky(...)` · `vk3d_fog(...)` | オイラー角／Look-At 透視投影カメラ、垂直 FOV、空の背景、距離フォグを設定 |
| **マテリアル・照明 & 状態** | `vk3d_material(...)` · `vk3d_light(dx, dy, dz)` · `vk3d_light_set(...)` · `vk3d_blend(mode)` · `vk3d_wireframe(on)` · `vk3d_cull(mode)` | 表面マテリアル、平行／複数光源設定、アルファブレンディング、ワイヤーフレーム描画、背面カリングを制御 |
| **3D プリミティブ** | `vk3d_cube` · `vk3d_box` · `vk3d_tri` · `vk3d_sphere` · `vk3d_plane` · `vk3d_cylinder` · `vk3d_line` · `vk3d_grid` | 陰影付きキューブ・ボックス・任意三角形・球・平面・円柱・3D ライン・グリッドを現在の Vulkan フレームバッチへ追加 |
| **Wavefront `.obj` メッシュ** | `vk3d_mesh_load(path) -> id` · `vk3d_mesh_draw(id, ...)` · `vk3d_mesh_free(id)` | （`v1.4.0`）Wavefront `.obj` 3D メッシュの読み込み・描画・解放 |
| **テクスチャ** | `vk3d_tex_load(path) -> id` · `vk3d_tex_checker(...) -> id` · `vk3d_tex_bind(id)` · `vk3d_tex_free(id)` | （`v1.4.0`）`dlopen`（`libpng16` / `libjpeg`）による PNG/JPEG および内蔵 PPM/BMP/TGA デコーダで読み込み、チェッカーボード生成、バインド・解放 |
| **HUD & カスタム SPIR-V** | `vk3d_hud_rect` · `vk3d_hud_num` · `vk3d_hud_text` · `vk3d_hud_sprite` · `vk3d_load_spirv(vert_spv, frag_spv) -> 0\|1` | 2D HUD 矩形・ビットマップ整数・テキスト・スプライトを描画し、カスタム SPIR-V バイナリへ切替（`0x07230203` マジックと 4 バイト境界サイズを検証） |
| **入力** | `vk3d_key(scancode)` · `vk3d_key_down(ascii)` · `vk3d_mouse_x()` · `vk3d_mouse_y()` · `vk3d_mouse_btn()` | SDL スキャンコード、ASCII キー押下状態、マウスカーソル座標、ボタンビットマスクを取得 |

#### `v1.4.0` ショーケース（`examples/vk3d_showcase.jds`）

<details>
<summary><strong><code>examples/vk3d_showcase.jds</code> のビルド＆実行レシピ（bash &amp; fish）</strong></summary>

**bash**
```bash
# v1.4.0 Vulkan 3D ショーケースをビルド＆実行（ハードウェア GPU または Lavapipe などのソフトウェア ICD）
./judeccaFIR build examples/vk3d_showcase.jds --with-stdlib --function main -o vk3d_showcase
./vk3d_showcase

# ヘッドレス CI 向けフレームキャプチャ
JUDECCA_VK_DUMP_PPM=/tmp/vk3d_showcase.ppm ./vk3d_showcase
```

**fish**
```fish
# v1.4.0 Vulkan 3D ショーケースをビルド＆実行（ハードウェア GPU または Lavapipe などのソフトウェア ICD）
./judeccaFIR build examples/vk3d_showcase.jds --with-stdlib --function main -o vk3d_showcase
./vk3d_showcase

# ヘッドレス CI 向けフレームキャプチャ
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
# Vulkan 対応 GPU（または Lavapipe などのソフトウェア ICD）でビルド＆実行
./judeccaFIR build examples/vulkan_3d_demo.jds --with-stdlib --function main -o vulkan_3d_demo
./vulkan_3d_demo
```

> **ヘッドレスフレーム出力（`JUDECCA_VK_DUMP_PPM`）:**
> 環境変数 `JUDECCA_VK_DUMP_PPM=/tmp/vk_frame.ppm` を設定すると、Vulkan でレンダリングしたフレームバッファをホストメモリへ読み戻して標準 `.ppm` 画像として自動保存できます。CI での自動ビジュアル検証やヘッドレスサーバー環境に最適です。
> ```bash
> JUDECCA_VK_DUMP_PPM=/tmp/vk_frame.ppm ./vulkan_3d_demo
> ```

---

## 関連ページ

- [標準ライブラリ：f64・FS・ソケット・GUI](Stdlib-f64-and-GUI-ja) — 2D 60 FPS GUI（`gui_*`）、`f64` 数値計算、ファイル操作、TCP ソケット
- [並行処理・JSON・HTTP/HTTPS (TLS)](Concurrency-JSON-and-HTTP-ja) — マルチスレッド、アトミック、チャネル、JSON、`dlopen(libssl)` HTTPS
- [はじめに (Getting Started)](Getting-Started-ja) — `judeccaFIR 1.5.2` のダウンロードと最初のプログラム実行
