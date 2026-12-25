**日本語** · [English](Stdlib-f64-and-GUI) · [한국어](Stdlib-f64-and-GUI-ko)

# 標準ライブラリ：`f64`・ファイルシステム・TCP ソケット・GUI

> [!TIP]
> **`v1.6.0` ネイティブ `.jds` 標準対応:** 基本的な IEEE-754 **`f64`** 四則演算・比較・単項 `-`・`f64()`/`i64()`/`u64()` キャスト・`print(pi)`（**`libm` 依存ゼロ**）、ファーストクラス符号付き **`i64`**、および最大 **`65,536`** 要素の大型固定長配列（`[0; 1024]`、`[0.0; 4096]`）は **`--with-stdlib` なし** で直接ビルド・実行できます（詳細：[JDS 言語リファレンス](JDS-Language-Reference-ja)）。`--with-stdlib` は `fir_f64_sqrt`、ファイルシステム、TCP/HTTPS、動的 FFI、GUI/3D が必要な場合に使用してください。

Judecca FIR には、**Personal Forge によってシャッフルされたホストコール ID**（`FPVM_HOSTCALL` / `FIR_HOSTCALL`）を備えた依存関係ゼロの C99 標準ライブラリランタイム（`runtime/fir_stdlib_rt.c` / `runtime/fir_stdlib_bridge.c`）が含まれており、純粋な `.jds` プログラムだけで浮動小数点演算・ファイル I/O・TCP ネットワーク通信・60 FPS GUI 描画を行えます。

## 純粋 `.jds` 組み込み GUI & タイミング関数

`--with-stdlib --fir` を付けてコンパイルすると、以下の組み込み関数が直接 Tier 1 強化 Poly-VM の `FPVM_HOSTCALL` 命令へとローワリングされます（C グルーコード不要、`examples/galaga.jds` 全 **7/7 関数**が VM 内で動作します）。

| 組み込み関数 | シグネチャ | 説明 |
|---|---|---|
| `gui_open` | `gui_open(width, height)` | 60 FPS の SDL2 ウィンドウを開く（`FIR_GUI_HEADLESS_PPM` 設定時はオフスクリーンフレームバッファを使用） |
| `gui_clear` | `gui_clear(rgb)` | 24 ビット `0xRRGGBB` カラーでフレームバッファを塗りつぶす |
| `gui_rect` | `gui_rect(x, y, w, h, rgb)` | 塗りつぶし矩形を描画する |
| `gui_pixel` | `gui_pixel(x, y, rgb)` | 1 ピクセルを描画する |
| `gui_num` | `gui_num(x, y, value, rgb)` | くっきりした 5×7 ビットマップ整数を描画する（HUD のスコア／ウェーブ表示向け） |
| `gui_present` | `gui_present()` | フレームをウィンドウに表示し、キーボード／終了イベントをポーリングする（ヘッドレス時は PPM を保存） |
| `gui_key` | `gui_key(scancode) -> 0\|1` | 指定の SDL スキャンコードが押されていれば `1` を返す（`80`=左、`79`=右、`44`=Space、`20`=Q、`41`=ESC、`21`=R、`255`=ウィンドウ終了） |
| `gui_sleep` | `gui_sleep(ms)` | `ms` ミリ秒スリープする |
| `gui_close` | `gui_close()` | ウィンドウを閉じてフレームバッファリソースを解放する |

### 純粋 `.jds` Galaga サンプル（手書き C 不要）

`examples/galaga.jds` は 100% `.jds` のみで書かれた完全な 60 FPS Galaga アーケードゲームです。

```bash
# Build a ~40 KB standalone Tier 1 protected Linux binary (7/7 functions in Poly-VM + MBA v2)
./judeccaFIR build examples/galaga.jds --with-stdlib --fir --function main -o galaga

# Play interactively (SDL2 window)
./galaga

# Or run a 90-frame headless smoke test & export a PPM screenshot
FIR_GUI_HEADLESS_PPM=/tmp/galaga.ppm ./galaga
```

## 完全な C99 標準ライブラリ（`f64`・FS・TCP・GUI）を出力する

`f64`・ファイルシステム・TCP ソケットを含む、シャッフル済みの完全な C99 標準ライブラリランタイムを確認またはリンクするには、以下を実行します。

```bash
judecca fir-stdlib-emit -o fir_stdlib.c
```

### 公開される C99 ランタイム API
- **IEEE-754 `f64` AOT**: `fir_f64_add`, `fir_f64_sub`, `fir_f64_mul`, `fir_f64_div`, `fir_f64_sqrt`, `fir_f64_ftoi`, `fir_f64_itof`, `fir_f64_cmp`, `fir_f64_unmask`（Speck128 マスク済み double 定数）
- **ファイルシステム（POSIX & Windows）**: `fir_fs_read`, `fir_fs_write`, `fir_fs_exists`, `fir_fs_size`
- **TCP ソケット（BSD & Winsock2）**: `fir_net_listen`, `fir_net_accept`, `fir_net_connect`, `fir_net_send`, `fir_net_recv`, `fir_net_close`
- **GUI キャンバス**: `fir_gui_open`, `fir_gui_pixel`, `fir_gui_rect`, `fir_gui_save_ppm`, `fir_gui_close`、および `fir_hostcall_vm(...)`

## 関連ページ

- **[動的 FFI・OpenGL GPU 3D・ネイティブ Vulkan 1.x](FFI-OpenGL-and-Vulkan-ja)** — ゼロ静的リンク設計による Rust 風動的 FFI（`ffi_*`）、ハードウェアアクセラレーション OpenGL 3D（`gl3d_*`）、動的 Vulkan 1.x（`vk_*` & `vk3d_*`）。
