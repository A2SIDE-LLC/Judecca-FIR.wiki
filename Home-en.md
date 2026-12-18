[日本語](Home) · **English** · [한국어](Home-ko)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-light.svg" />
    <img alt="Judecca FIR" src="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" width="320" />
  </picture>
</p>

# Welcome to the Judecca FIR Wiki (`v1.4.11`)

**Judecca FIR** is an MIT-licensed, **0%-Rust self-hosting systems programming language** (standalone release binary identical for all users for reproducible verification, 20 `.jud` modules / `865` compiled functions, `B1 == B2` SHA-256 `1f3be7cce5494a7e5374cf9638f9c287208018a7fec5891a3c3470c968aeab63`, `libc.so.6` only, **0 LLVM in the compiler core**). *(Native Linux `--fir` and `--with-stdlib` builds lower code to temporary C (`0600`) compiled by the system `cc`.)*

It ships five interchangeable surface syntaxes, 256-bit `--seed` customization (**Personal Forge**), **3 honest security tiers** (**Tier 1 offline Hardened Poly-VM v4 + MBA v2, Tier 2 zero-embedded-key `FIR3` / Watermarked Ephemeral Streaming V5 (`FBN5` Poly-VM PIC / `FWM5` X25519 WASM, `firl-trace-watermark`), Tier 3 native & WASM `--fir-enclave` RPC + Offline/Discord 2FA**), runtime-verified **Linux x86-64** and **WebAssembly 1.0** targets (plus experimental/stub container emitters for Windows x86-64, Linux ARM64, and macOS ARM64, which require `--allow-experimental-stub`), a built-in **Native Compiler Studio (`judeccaFIR gui`)** and **Interactive Terminal Wizard (`judeccaFIR`)**, a **Package Manager (`styx`)**, and a native stdlib (dynamic FFI, OpenGL 3D, dynamic Vulkan 1.x, multithreading, JSON, HTTPS, and 60 FPS GUI) in one standalone binary.

> [!NOTE]
> **What does the name mean?**
> - **JUDECCA (`IX`, `.j9`)**: Named after the 9th and deepest circle of Hell in Dante's *Inferno* — directly beneath *Malebolge* (inspiration for *Malbolge*).
> - **FIR**: Officially **Forge-Isolated Release**. Unofficially: **F\*ck Illegal Reversers**.

> [!TIP]
> **New in `v1.4.11` (Poly-VM v4, Watermarked Streaming V5, `firl-trace-watermark`, Enclave Account Rate Limits, Default-Safe `--key-out` & 2FA PIN v3)**: (1) **Tier 1 Poly-VM v4** adds raw inline x86-64 syscalls (immune to `LD_PRELOAD` libc hooks on `syscall`/`getenv`/`prctl`/`setrlimit`), homomorphic affine stack encoding `E(v) = (v * A + B) mod 2^64` (constants never materialized in plaintext during `PUSH_U64`/`EQ`/`ADD`/`SUB`), and fast encrypted `.rodata` stream decryption restoring speed from `15×` down to `~4–6×`; (2) **Tier 2 Native Streaming V5 (`FBN5` `.firbin`)** streams a freestanding PIC **Poly-VM v4** binary (no longer plaintext x86-64) executed by a raw inline-syscall runner (`mmap`/`mprotect`/`munmap` + anti-debug), with `firl-serve` stamping a **per-customer live watermark** (`wm_bc_mask` bytecode re-masking + split-constant shares); (3) **Web WASM V5 (`FWM5` `.firwasm`)** performs **ephemeral X25519 key exchange** between `loader.js` and `firl-web-serve` (`session_key` is NEVER sent in the `/lease` JSON response — saved HAR/proxy logs cannot decrypt offline), splits/obfuscates WASM constants, and stamps a **per-user live 10-byte SLEB128 split-constant watermark** into the `.wasm` in server RAM; (4) **`firl-trace-watermark`** extracts the embedded customer watermark from a leaked native RAM dump or leaked `.wasm` to pinpoint the exact leaking customer token or `user_id` for immediate revocation; (5) **Tier 3 Enclave per-account rate limiting** (`firl-serve` and `firl-web-serve` enforce per-token / per-`user_id` RPC rate limits + rapid enumeration anomaly alerts in addition to IP limits) and **default-safe `--key-out <path>` (`0600`)** (required by default for `--external-key` and auto-generated `--fir-enclave` keys unless `--print-key-unsafe` is passed); (6) **2FA PIN v3** adds Cyrillic/Greek confusable normalization, expanded date variants (month names, Korean/CJK dates, 2-digit years, `2kYY`), Korean Dubeolsik Jamo keyboard walks, reversed+leet detection, and `0 / 10,000` false rejections on random strong 8-char PINs. *Honest caveat:* local RAM execution can still be dumped by a determined authorized user with custom kernel/`ptrace`/browser tooling (watermarking provides leak attribution and Poly-VM v4 raises reversing cost after a dump; use `--fir-enclave` when secret logic must never enter client RAM).
>
> **Previous in `v1.4.10` (Poly-VM v3, Ephemeral Server Streaming V4, WASM `--fir-enclave`, `--key-out`, Proxy Deadlines & Full 2FA PIN Policy)**: (1) **Poly-VM v3** eliminates the writable `_db` plaintext stack buffer via on-the-fly `.rodata` byte decryption, adds offset-bound non-linear immediates + `_ret_ok` sentinel guard (blocking automated trace/oracle probing and linear difference leaks), and adds non-zero `g_fir_ok_seal` + inline per-function `TracerPid` checks (blocking 1-write flag zeroing); (2) **Ephemeral Server Streaming V4 (`K_bin` never leaves the server)**: native `--fir-lease` emits a server-hosted signed `.firbin` (`FBN4`) bundle and streams X25519-re-encrypted payloads (`op=0x03`, `F4`; static `op=0x01` disabled unless `--allow-static-key-lease`), while WASM `--target wasm32 --fir-shield` emits a server-hosted signed `.firwasm` (`FWM4`, no static `payload.enc` in public webroot) with fresh one-time `session_key` + re-encrypted payload per `POST /lease` (`Cache-Control: no-store`); (3) **WASM `--target wasm32 --fir-enclave`** ships a decoy `app.wasm` + RPC `loader.js` executing secret functions on `firl-web-serve` `POST /rpc` (**0 bytes of secret logic in browser**); (4) **`--key-out <path>` (`0600`)** writes `FIR_EXEC_KEY`/`FIRL_ENCLAVE_KEY_HEX` to disk instead of `stderr`/CI logs, and `lease_proxy_example.py` enforces a strict `3.0 s` wall-clock deadline, `MAX_PER_IP = 4`, and `:lease`/`:rpc` scope separation; (5) **2FA PIN hardening** rejects invisible Unicode `Cf` chars, strips internal spaces/emojis/separators, detects calendar dates, Dvorak/alternating-row walks, brand/device stems, and sequential Hangul syllables (while accepting genuine Korean passphrases), and enforces the full strength policy on unlock (`JUDECCA_2FA_ALLOW_LEGACY_PIN=1` to bypass). See [3-Tier Security, Streaming V5 & Enclave](FIR2-Shield-and-Server-Lease) for the full architecture and honest threat model.

## Compilation & Protection Pipeline

```mermaid
flowchart LR
    S["Source (.jds / .jjs / .jai / .jud / .j9)"] --> F["Personal Forge & forge-bind"]
    F --> T["2FA Gate (Offline TOTP / Discord)"]
    T --> SH["3-Tier Security (Poly-VM v4 · Stream V5 · Enclave)"]
    SH --> OUT["Verified: Linux x64 · WASM32<br/>Experimental stubs: PE64 · ARM64 Linux/macOS"]
```

## `v1.4.11` Quick Overview

| Feature | Command | Highlights |
|---|---|---|
| **Native Studio GUI** | `./judeccaFIR gui` | Zero browser, `libc.so.6` only (`dlopen` X11 + Cairo/PangoCairo), code editor, target selection, live 2FA approvals, offline OTP/QR, responsive tiling WM layout |
| **Interactive Wizard** | `./judeccaFIR` | Auto-opens on TTY with no args (non-TTY prints `Usage:`), KO/EN/JA auto-detect (`L`), file picker, presets, `forge-bind` & 2FA setup |
| **CLI Help** | `./judeccaFIR --help` | Prints full command & flag usage cleanly (`-h` / `help`) |
| **Targets** | `--target <name>` | Verified: `linux-x86_64`, `wasm32` · Experimental/stub (require `--allow-experimental-stub`): `windows-x86_64`, `aarch64-linux`, `aarch64-macos` |

## Start Here (Beginner Path — No Rust Required)

1. **[Getting Started](Getting-Started)** — Download the `v1.4.11` `judeccaFIR` binary and run your first program in 60 seconds.
2. **[Native Studio & Interactive Wizard](Native-Studio-and-Wizard)** — Complete guide to `judeccaFIR gui` (4 tabs, shortcuts, offline QR/TOTP, tiling WMs) and the `judeccaFIR` terminal wizard.
3. **[Tutorials: Zero to Game](Tutorials-Zero-to-Game)** — 4 copy-paste tutorials from a 5-line calculator to a 25-line moving GUI app.
4. **[JDS Language Reference](JDS-Language-Reference)** — Complete cheat sheet for `.jds` syntax, types, loops, structs, and reserved keywords.
5. **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)** — Instant fixes for common compiler errors (`E1001`, `E2001`, `exit 5`) plus Studio/Wizard FAQs.

## Deep-Dive Guides

6. **[5-Tier Syntax Guide](5-Tier-Syntax)** — `.jds`, `.jai`, `.jud`, `.j9`, and Ghost stealth syntax + lossless transpilation.
7. **[Personal Forge (FIRF1)](Personal-Forge)** — Per-seed 256-bit customization, dual-layer `.j9` sealing (HMAC-SHA256 nonces, auto-unseal in `build`/`run` with silent decoy fallback), and `--forge-state`.
8. **[3-Tier Security, Streaming V5 & Enclave](FIR2-Shield-and-Server-Lease)** — Tier 1 Hardened Poly-VM v4 + MBA v2 (`--fir`), Tier 2 zero-key `FIR3` / Watermarked Streaming V5 (`FBN5` Poly-VM PIC / `FWM5` X25519 WASM, `firl-trace-watermark`), Tier 3 native & WASM `--fir-enclave` (`0600` `.firsrv` sandbox, per-account RPC rate limits), `forge-bind`, offline/Discord 2FA (PIN v3), and the Honest Threat Model.
9. **[Stdlib: f64, FS, Sockets & GUI](Stdlib-f64-and-GUI)** — Pure `.jds` 60 FPS GUI (`examples/galaga.jds`, no hand-written C), `f64` math, files, and TCP networking.
10. **[Concurrency, JSON & HTTP/HTTPS (TLS)](Concurrency-JSON-and-HTTP)** — Multithreading, atomics, mutexes, bounded MPMC channels, `.jds` string literals & JSON, and zero-link `dlopen(libssl)` HTTPS.
11. **[Dynamic FFI, OpenGL GPU 3D & Native Vulkan 1.x](FFI-OpenGL-and-Vulkan)** — Zero static linkage, Rust-style dynamic FFI (`ffi_*`), automatic C header `bindgen`, OpenGL 3D (`gl3d_*`), and dynamic Vulkan 1.x (`vk_*` & `vk3d_*`).
12. **[WebAssembly 1.0 (`--target wasm32`) & `.jjs` Web Frontend](WebAssembly-and-JJS)** — Zero-LLVM / Zero-Emscripten `.wasm` binary emitter (~455 B–955 B), JS-friendly `.jjs` syntax, `--web-out <dir>` bundler, plus 233 B decoy-only `app.wasm` + server-hosted `FWM5` X25519 `.firwasm` Streaming V5 with live watermarking (`--fir-shield`) & `--target wasm32 --fir-enclave` `POST /rpc` (`0 B` secret logic in browser).
13. **[Package Manager (`styx`)](Package-Manager)** — `judeccaFIR styx` (alias `pkg`), `judecca.toml` / `judecca.lock`, local & Git dependencies, `E5001` / `E5002` security checks.
14. **[Tools, IDE & Self-Hosting](Tools-and-IDE)** — Native Studio, Interactive Wizard, built-in LSP 3.17 server (`judeccaFIR lsp`), `bindgen`, `firl-keygen`, `firl-trace-watermark`, VS Code extension, and 0%-Rust `v1.4.11` self-rebuild (`B1 == B2` fixed-point).
