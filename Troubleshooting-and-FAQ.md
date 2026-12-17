[日本語](Troubleshooting-and-FAQ-ja) · **English** · [한국어](Troubleshooting-and-FAQ-ko)

# Troubleshooting & FAQ

## Common Compiler Errors

### `E1001: 0.1 word literal must be in 0..255`
- **Cause:** Default word width is 8-bit (`%u8;`), so numbers like `480` or `0xC41A28` exceed 255.
- **Fix:** Add **`word u64;`** on line 1 of your `.jds` file (or `%u64;` in `.jud`).

### `E1001: expected expression (current token: Step / Word / Repeat)`
- **Cause:** You used a reserved keyword as a variable or parameter name (e.g. `step`).
- **Fix:** Rename the variable (e.g. `step` -> `vel` or `stride`). See the keyword list in [JDS Language Reference](JDS-Language-Reference).

### `E2001: branch stack types differ`
- **Cause:** An `if` block returned or left a value on the stack without a matching `else` branch.
- **Fix:** Always pair `if { ... } else { ... }` when mutating or returning inside branches.

### Built `--fir --fir-key` binary exits immediately with code `5`
- **Cause:** The executable is bound to a 2-of-2 `FIRL:` server lease, and `FIR_LEASE` is missing, tampered, or expired.
- **Fix:** Issue a fresh lease token from the matching `fir.key`:
  ```bash
  FIR_LEASE=$(judecca fir-lease --fir-key fir.key --ttl 300) ./your_app
  ```

### GUI window doesn't open on Linux
- **Cause:** `libSDL2-2.0.so.0` is not installed.
- **Fix:** Install SDL2 (`sudo pacman -S sdl2` on Arch, `sudo apt install libsdl2-2.0-0` on Debian/Ubuntu), or test headlessly with `FIR_GUI_HEADLESS_PPM=/tmp/out.ppm ./your_app`.

### `judeccaFIR gui` on headless servers or Wayland / Tiling WMs
- **Headless server (no `$DISPLAY`):** Run `./judeccaFIR gui --web --port 19455` to start the localhost-only Control Center instead of opening an X11 window.
- **Wayland / Tiling WMs (Hyprland, Sway, i3):** `judeccaFIR gui` works over XWayland and handles dynamic `ConfigureNotify` resizing down to compact quarter-screen tiles (`900x520`, `800x480`). You can also set an explicit initial size with `./judeccaFIR gui --size 1200x760`.
- **Minimal Linux without Cairo/PangoCairo:** `judeccaFIR gui` automatically falls back to its built-in 8×8 bitmap renderer.

### Windows `.exe` cross-compile on Linux
- **Direct `--fir --target windows-x86_64`:** Emits Windows PE32+ `.exe` directly on Linux with **zero MinGW required** (`./judeccaFIR build app.jds --fir --target windows-x86_64 --allow-experimental-stub -o app.exe`).
- **Non-`--fir` C-linked builds:** Only required if manually cross-linking C runtime code with `x86_64-w64-mingw32-gcc`.

---

## Frequently Asked Questions

### Why does `./judeccaFIR` open an interactive wizard in my terminal, but not in CI scripts?
By design (`v1.3.4`+), `./judeccaFIR` with no arguments detects whether stdin/stdout is a TTY. Interactive terminals open the numbered wizard (with KO/EN/JA auto-detection; press `L` to switch), while non-TTY scripts and pipes print the standard `Usage:` summary and exit cleanly. Use `./judeccaFIR --help` to view full CLI help at any time.

### Do end-users need Rust installed to run my compiled app?
**No.** Executables built with `judeccaFIR build --fir` are standalone native Linux ELF64, Windows PE32+ `.exe`, ARM64 Linux, or Apple Silicon ARM64 Mach-O binaries with zero Rust runtime dependency.

### Why did my teammate get a different result from my `.j9` file?
Because **Personal Forge (`FIRF1`)** seals `.j9` payloads to a specific 256-bit seed. To share the same unseal/build identity across a team or CI, store one 64-hex seed in `.fir_forge.key` and pass it to `./judeccaFIR forge-seal` / `forge-unseal` (or `--seed`).

### Does Judecca FIR have any external Rust crate dependencies?
**Zero.** On `main` (`v1.4.5`), there are **0 Rust files** and **0 external crates**. Download the standalone `judeccaFIR` binary (`make download-seed`, `libc.so.6` only, `0` Rust strings, `B1 == B2` fixed-point verified) and rebuild offline with `make selfhost` using only your system C linker (`cc`).

### Is Judecca FIR truly free for commercial use?
**Yes.** Judecca FIR is licensed under the **MIT License**.
