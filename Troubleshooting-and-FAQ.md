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

### Tier 2 (`--external-key` / `--fir-lease`) or Tier 3 (`--fir-enclave`) binary exits immediately with code `5`
- **Cause:**
  - For Tier 2 `--external-key` (`FIR3` AEAD), `FIR_EXEC_KEY` is missing or does not match — as of `v1.4.9`, pass the derived per-binary `K_ext = HMAC-SHA256(key, "JUDECCA-EXT-KEY-V3\0" || bin_id)` printed at build time (never the raw master key; zero key bytes are embedded in the binary).
  - For Tier 2 `--fir-lease` (`firl-serve` V3 ephemeral X25519 + HKDF-SHA256 + AEAD) or Tier 3 `--fir-enclave`, the server is unreachable, `FIR_USER_TOKEN` is missing/revoked in `--user-tokens-file`, or the token is not bound to the target `bin_id` (`<user>:<token>@<bin_id>` or `@*` required as of `v1.4.8`, unless `--allow-unbound-tokens` is passed; Lease V3 removes legacy plaintext `CHALLENGE`/`LEASE` and `FIR_LEASE` replay). For Tier 3 `.firsrv` v3 enclaves, also verify the server has the matching `HMAC-SHA256` signing key (`--enclave-sign-key-hex` / `FIRL_ENCLAVE_KEY_HEX`; legacy v1 is rejected and unsigned v2 requires `--allow-unsigned-enclave`) and the target function is exported (`FIR_ENCLAVE_FLAG_PUBLIC` / `--enclave-export`, optionally narrowed by `--allow-fn`).
- **Fix:** Provide the matching `FIR_EXEC_KEY` (for `--external-key`), or verify `firl-serve` V3 is running and pass an active `FIR_USER_TOKEN` listed in `--user-tokens-file`:
  ```bash
  FIR_EXEC_KEY="<64-hex-key>" ./your_ext_app
  FIR_USER_TOKEN="<active-user-token>" ./your_leased_app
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

### Which security tier should I choose in `v1.4.10`?
- **Tier 1 (`--fir` / `--fir --shield=max` / `--with-stdlib --fir`)**: Offline Hardened Poly-VM v3 + MBA v2 (`_db` removed via on-the-fly `.rodata` decryption, offset-bound immediates + `_ret_ok`, `g_fir_ok_seal` + inline `TracerPid`) (`5.7×` on 20M mod-LCG, `~4.2×` faster than `v1.4.3`, `galaga.jds` 7/7 functions). Raises static/automated reversing cost, though determined analysts with custom dynamic/symbolic tooling can still eventually reverse self-contained offline binaries.
- **Tier 2 (`--external-key`, `--fir-lease`, WASM `--fir-shield`)**: Zero decryption key bytes inside client binaries or browser files (Ephemeral Server Streaming V4 `FBN4` `.firbin` / `FWM4` `.firwasm` — static `K_bin` never leaves the server; 233 B decoy-only `app.wasm`, `Cache-Control: no-store`), `--key-out <path>` (`0600`), derived per-binary `--external-key` `FIR_EXEC_KEY` (`K_ext`, `"JUDECCA-EXT-KEY-V3\0"`), separate `/lease` vs `/rpc` web proof domains, and instant revocation with per-`bin_id` ACLs via `--user-tokens-file` / `FIR_USER_TOKEN`. Any code executed locally in user/browser RAM (even ephemerally streamed) can still be captured by an *authorized* user hooking `mmap`/`WebAssembly.instantiate`.
- **Tier 3 (native `--fir-enclave` & WASM `--target wasm32 --fir-enclave` / `firl-web-serve` `POST /rpc`)**: **0 bytes of secret functions** in the client; pure secret functions run server-side inside a `0600` `HMAC-SHA256`-signed `.firsrv` v3 zero-syscall, 1M-instruction fuel-limited sandbox with `FIR_ENCLAVE_FLAG_PUBLIC` export allowlist (optionally narrowed by `--allow-fn`). Even an authorized user running `gdb` on the client cannot dump the secret logic. *(Honest caveat: functions with a tiny input domain such as a single `u8` argument can still be enumerated by an authorized caller via black-box queries — design enclave interfaces around wide inputs/context and rate limits.)*

### Does Judecca FIR have any external Rust crate dependencies?
**Zero.** On `main` (`v1.4.10`), there are **0 Rust files** and **0 external crates**. Download the standalone `judeccaFIR` binary (`make download-seed`, `libc.so.6` only, `0` Rust strings, `B1 == B2` fixed-point verified) and rebuild offline with `make selfhost` using only your system C linker (`cc`).

### Is Judecca FIR truly free for commercial use?
**Yes.** Judecca FIR is licensed under the **MIT License**.
