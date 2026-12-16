**日本語** · [English](FFI-OpenGL-and-Vulkan) · [한국어](FFI-OpenGL-and-Vulkan-ko)

# 動的 FFI・OpenGL GPU 3D・ネイティブ Vulkan 1.x（`v1.3.9`）

`judeccaFIR 1.3.9` では、純粋な `.jds` プログラムから **Rust 風の動的 FFI（`ffi_*`）**、**C ヘッダ自動バインディング生成（`bindgen`）**、**ハードウェアアクセラレーション対応 OpenGL 3D（`gl3d_*`）**、および **ネイティブ動的 Vulkan 1.x（`vk_*` & `vk3d_*`）** を利用できます。**Rust 0%**、**ユーザー側 C コード 0 行**、そしてグラフィックス／ウィンドウライブラリへの **静的リンクゼロ** で動作します。

---

## 1. ゼロ静的リンク設計（Zero Static Linkage）

Judecca FIR は、Rust の **`libloading`** や **`ash`** クレートと同様の動的ロード設計を採用しています。

- コンパイル済みの `.jds` バイナリが静的リンクするのは **`libc.so.6` と `libm.so.6` のみ** です（`ldd` に OpenGL・SDL2・Vulkan への直接依存は現れません）。
- システム共有ライブラリ（`libGL.so.1`、`libSDL2-2.0.so.0`、`libvulkan.so.1`、あるいは任意の `.so`）は、実行時に `dlopen` / `dlsym` で動的に解決されます。
- GPU ドライバ環境が異なるマシンやヘッドレスサーバー上でも安全に起動できます。Vulkan ICD やディスプレイが存在しない場合でも、動的リンカ起動時にクラッシュせず、初期化関数が `0` を返すかヘッドレス PPM 出力へフォールバックします。

```bash
./judeccaFIR build examples/vulkan_info.jds --with-stdlib --function main -o vulkan_info
ldd ./vulkan_info
# -> libc.so.6 と libm.so.6 のみ（libvulkan.so.1 / libGL.so.1 / libSDL2 への静的依存なし）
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

## 3. ハードウェアアクセラレーション OpenGL 3D（`gl3d_*`）

`gl3d_*` 標準ライブラリは `libSDL2-2.0.so.0` と `libGL.so.1` を `dlopen` で動的ロードし、純粋な `.jds` から深度バッファ（Z バッファ）付きの 3D 描画、透視投影カメラ、陰影付きボクセル／直方体ジオメトリ、2D HUD オーバーレイを直接実行できます。

| 組み込み関数 | シグネチャ | 説明 |
|---|---|---|
| `gl3d_open` | `gl3d_open(width, height)` | SDL2 + OpenGL 3D ウィンドウと Z バッファコンテキストを作成 |
| `gl3d_begin` | `gl3d_begin(sky_rgb)` | 24 ビット `0xRRGGBB` の空色でカラー＆深度バッファをクリア |
| `gl3d_camera` | `gl3d_camera(x, y, z, yaw10, pitch10)` | カメラ位置（固定小数点単位）と向き（`yaw10` / `pitch10` は 0.1 度単位）を設定 |
| `gl3d_cube` | `gl3d_cube(x, y, z, size, top_rgb, side_rgb, bottom_rgb)` | 上面・側面・底面の色を指定して陰影付き 3D キューブを描画 |
| `gl3d_box` | `gl3d_box(x, y, z, w, h, d, top_rgb, side_rgb)` | 任意サイズの 3D ボックスを描画（キャラクターの四肢、モブ、樹木などに最適） |
| `gl3d_hud_rect` | `gl3d_hud_rect(x, y, w, h, rgb)` | 3D シーン上に 2D HUD 矩形を描画（クロスヘア、ライフ、ホットバーなど） |
| `gl3d_hud_num` | `gl3d_hud_num(x, y, value, rgb)` | HUD 上にくっきりした 2D ビットマップ整数を描画（FPS、スコアなど） |
| `gl3d_fps` | `gl3d_fps() -> fps` | アクティブな OpenGL 3D ウィンドウの平滑化 FPS カウンタを返す（`v1.2.6`） |
| `gl3d_present` | `gl3d_present() -> quit_req` | フレームを表示し入力イベントをポーリング（終了要求時は `1`） |
| `gl3d_key` | `gl3d_key(scancode) -> 0\|1` | 指定の SDL スキャンコードが押されていれば `1`（`26`=W, `4`=A, `22`=S, `7`=D, `44`=Space, `41`=ESC, `255`=終了, `254`=ヘッドレス） |
| `gl3d_close` | `gl3d_close()` | OpenGL コンテキストを破棄してウィンドウを閉じる |

### 純粋 `.jds` 3D ボクセルワールド（`examples/judecca_craft_gpu3d.jds`）

`examples/judecca_craft_gpu3d.jds` は **100% `.jds` のみ**（C コード 0 行、Rust 0%）で書かれた一人称 3D ボクセルワールドです。地形生成、樹木、昼夜変化する空と HUD、ブロック選択、そして AI で動き回るモブを備えています。

```bash
./judeccaFIR build examples/judecca_craft_gpu3d.jds --with-stdlib --function main -o judecca_craft
./judecca_craft
```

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

### 4.2 スワップチェーン＋深度バッファ＋SPIR-V 1.0 3D レンダラ（`vk3d_*`）

`vk3d_*` ランタイムは `dlopen("libvulkan.so.1")` 上に完全な Vulkan 1.x グラフィックスパイプラインを構築します。SDL2 Vulkan サーフェス、`VkSwapchainKHR`、深度アタッチメント（`VK_FORMAT_D32_SFLOAT`）、組み込み SPIR-V 1.0 頂点／フラグメントシェーダ、動的頂点バッファ転送を内包しつつ、`gl3d_*` と同じ直感的な API で描画できます。

| 組み込み関数 | シグネチャ | 説明 |
|---|---|---|
| `vk3d_open` | `vk3d_open(width, height)` | Vulkan インスタンス・スワップチェーン・深度バッファ・SPIR-V 1.0 パイプラインを初期化 |
| `vk3d_begin` | `vk3d_begin(sky_rgb)` | 24 ビット `0xRRGGBB` の背景色でクリアしつつ Vulkan レンダーパスを開始 |
| `vk3d_camera` | `vk3d_camera(x, y, z, yaw10, pitch10)` | 3D 透視投影カメラの位置と向き（`yaw10` / `pitch10`）を更新 |
| `vk3d_cube` | `vk3d_cube(x, y, z, size, top_rgb, side_rgb, bottom_rgb)` | 現在の Vulkan フレームバッチに陰影付き 3D キューブを追加 |
| `vk3d_box` | `vk3d_box(x, y, z, w, h, d, top_rgb, side_rgb)` | 現在の Vulkan フレームバッチに任意サイズの 3D ボックスを追加 |
| `vk3d_tri` | `vk3d_tri(...)` | （`v1.2.9`）現在の Vulkan フレームバッチに任意の 3D 三角形プリミティブを追加 |
| `vk3d_light` | `vk3d_light(dx, dy, dz)` | （`v1.2.9`）3D シェーディング用の平行ランバート光源方向ベクトルを設定 |
| `vk3d_load_spirv` | `vk3d_load_spirv(vert_spv, frag_spv) -> 0\|1` | （`v1.2.9`）組み込みシェーダをカスタム SPIR-V バイナリで上書き（`0x07230203` マジックと 4 バイト境界サイズを検証） |
| `vk3d_hud_rect` | `vk3d_hud_rect(x, y, w, h, rgb)` | Vulkan 3D シーン上に 2D HUD 矩形を描画（`v1.2.6`） |
| `vk3d_hud_num` | `vk3d_hud_num(x, y, value, rgb)` | Vulkan HUD 上に 2D ビットマップ整数を描画（`v1.2.6`） |
| `vk3d_fps` | `vk3d_fps() -> fps` | アクティブな Vulkan 3D ウィンドウの平滑化 FPS カウンタを返す（`v1.2.6`） |
| `vk3d_present` | `vk3d_present() -> quit_req` | コマンドバッファを送信しスワップチェーンを表示、入力をポーリング（終了要求時は `1`） |
| `vk3d_key` | `vk3d_key(scancode) -> 0\|1` | 指定の SDL スキャンコードが押されていれば `1` を返す |
| `vk3d_key_down` | `vk3d_key_down(ascii) -> 0\|1` | （`v1.2.9`）指定の ASCII キーが押下中なら `1` を返す |
| `vk3d_mouse_x` | `vk3d_mouse_x() -> x` | （`v1.2.9`）Vulkan ウィンドウ内の現在のマウス X 座標を返す |
| `vk3d_mouse_y` | `vk3d_mouse_y() -> y` | （`v1.2.9`）Vulkan ウィンドウ内の現在のマウス Y 座標を返す |
| `vk3d_mouse_btn` | `vk3d_mouse_btn() -> mask` | （`v1.2.9`）押下中のマウスボタンのビットマスクを返す |
| `vk3d_close` | `vk3d_close()` | デバイス待機後にスワップチェーン・パイプライン・深度リソースを破棄して終了 |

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
- [はじめに (Getting Started)](Getting-Started-ja) — `judeccaFIR 1.3.9` のダウンロードと最初のプログラム実行
