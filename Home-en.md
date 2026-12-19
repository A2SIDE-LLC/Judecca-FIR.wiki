[日本語](Home) · **English** · [한국어](Home-ko)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-light.svg" />
    <img alt="Judecca FIR" src="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" width="320" />
  </picture>
</p>

# Welcome to the Judecca FIR Wiki (`v1.4.16`)

**Judecca FIR** is an MIT-licensed, **0%-Rust self-hosting systems programming language** (official standalone release binary built without `--forge-seed` is 100% bit-identical for all users for public reproducible verification, 20 `.jud` modules / `865` compiled functions, `B1 == B2` SHA-256 `40c6e547420d9ec432b308b666c0feb94f486513e627f6c3f19760f75b39323d`, `libc.so.6` only, **0 LLVM in the compiler core** — plus optional `--forge-seed` procedural compiler synthesis that also verifies `B1 == B2` for your seed). *(Native Linux `--fir` and `--with-stdlib` builds lower code to temporary C (`0600`) compiled by the system `cc`.)*

It ships five interchangeable surface syntaxes, 256-bit `--seed` customization & `--forge-seed` private compiler forging (**Personal Forge**), **3 honest security tiers** (**Tier 1 offline Hardened Poly-VM v4 + MBA v2 + `_fv_owh128` one-way constant comparison, Tier 2 zero-embedded-key `FIR3` / Watermarked Ephemeral Streaming V5 (`FBN5` Poly-VM PIC / `FWM5` X25519 WASM, 128-bit Tardos collusion-resistant fingerprinting & `firl-trace-watermark`), Tier 3 native & WASM `--fir-enclave` RPC + Offline/Discord 2FA**), runtime-verified **Linux x86-64** and **WebAssembly 1.0** targets (plus experimental/stub container emitters for Windows x86-64, Linux ARM64, and macOS ARM64, which require `--allow-experimental-stub`), a built-in **Native Compiler Studio (`judeccaFIR gui`)** and **Interactive Terminal Wizard (`judeccaFIR`)**, a **Package Manager (`styx`)**, and a native stdlib (dynamic FFI, OpenGL 3D, dynamic Vulkan 1.x, multithreading, JSON, HTTPS, and 60 FPS GUI) in one standalone binary.

> [!NOTE]
> **What does the name mean?**
> - **JUDECCA (`IX`, `.j9`)**: Named after the 9th and deepest circle of Hell in Dante's *Inferno* — directly beneath *Malebolge* (inspiration for *Malbolge*).
> - **FIR**: Officially **Forge-Isolated Release**. Unofficially: **F\*ck Illegal Reversers**.

> [!TIP]
> **New in `v1.4.16` (Cryptographic One-Way Constant Comparison `_fv_owh128` & 128-Bit Tardos Collusion-Resistant Watermarking)**: (1) **True One-Way 128-Bit Custom-IV SHA-256 Constant Comparison (`_fv_owh128`)** replaces the step-by-step invertible 6-round bijection (`v1.4.15`) with a **64-round Davies-Meyer Custom-IV SHA-256 one-way hash** (128-bit digest, per-site salt, masked round constants & `--forge-seed`-synthesized custom IVs — zero standard SHA-256 signatures; forged `--version` tag upgraded to `synth=W4H128`). High-entropy 64-bit constants cannot be inverted algebraically or via SMT solvers even from decompiled C (`2^64` brute-force required, `2^-128` collision probability), with **`0%` slowdown** on loop/recursion benchmarks *(honest caveat: tiny 8-bit inputs such as `u8 == 173` remain brute-forceable over 256 values by information theory)*; (2) **128-Bit Tardos Collusion-Resistant Fingerprinting (`FBN5` Native & `FWM5` Web) + Z-Score Accuser (`firl-trace-watermark`)** embeds **128 binary Tardos fingerprint sites** inside Native `FBN5` encrypted Poly-VM bytecode (indistinguishable dual-opcode variants `ADD`/`ADD_B`, `XOR`/`XOR_B`, `SUB`/`SUB_B`) and Web `FWM5` WASM (128 live secret-pair sites). Even when two colluding customers (Alice + Bob) diff their copies and wipe/scramble every differing byte while preserving execution, the ~64 identical positions survive intact and `firl-trace-watermark` attributes both colluders via integer Z-score (`Z >= +3.80σ`, zero `libm`, zero false accusations across innocent users). See [Personal Forge (FIRF1)](Personal-Forge) and [3-Tier Security, Streaming V5 & Enclave](FIR2-Shield-and-Server-Lease).
>
> **Previous in `v1.4.15` (Procedural Compiler Synthesis, 6-Round Non-Linear Bijective Constant Comparison & Super-Opcode Fusion)**: (1) **Procedural Pipeline Synthesis (`--forge-seed`)** replaces the fixed 4-way `F0..F3` switch with compile-time synthesis of **4-stage invertible stack wrappers (`WRAP`/`UNWRAP`)** from 6 bijective primitives (`rotl`, `xor`, `add`, self-inverse `x^=(x>>S)`, `bswap64`, odd-`mul` with exact inverse), **6-round non-linear bijections**, and **seed-varied super-opcode masks & operand layouts** — defeating fixed-template scripts derived from public source; (2) **6-Round Non-Linear Bijective Constant Comparison (`FPVM_BIJ_EQ`/`NE`)** transforms `x == CONST` / `x != CONST` into `P_site(x) == P_site(CONST)` via a guaranteed collision-free 64-bit bijection with per-site salt (active on official and forged builds, Tier 1 and Tier 2 PIC) so neither `CONST` nor `E(CONST)` ever appears in bytecode or CPU registers (replaced by `_fv_owh128` in `v1.4.16`); (3) **Super-Opcode Fusion** fuses hot patterns (`loc = loc + 1`, `loc +/- CONST`, `if loc <= CONST`, `while loc_a < loc_b`) inside the 64-slot randomized ISA (Tier 1 and Tier 2 PIC), cutting VM dispatch overhead on loops and recursion while varying operand layouts per `--forge-seed`. See [Personal Forge (FIRF1)](Personal-Forge) and [3-Tier Security, Streaming V5 & Enclave](FIR2-Shield-and-Server-Lease).
>
> **Previous in `v1.4.14` (VM-Internal Encoded Self-Recursion)**: Self-recursive Poly-VM v4 functions execute up to depth `64` directly inside the VM via an internal homomorphically encoded call frame stack (`_fr_pc`, `_fr_loc`, `_fr_lp`), eliminating C-ABI call/re-entry overhead, per-call key reconstruction, and plaintext argument/return decoding across recursive boundaries (keeping recursive arguments and intermediate return values in homomorphic `E(v)` form end-to-end), with periodic in-VM `_fv_guard_*` checks every `16,384` internal calls (poisoning both `g_fir_ok_seal` and active `_A`/`_B`), frame scrubbing on exit, and seamless fallback to the C call stack for recursion depth `>= 64`. See [3-Tier Security, Streaming V5 & Enclave](FIR2-Shield-and-Server-Lease).
>
> **Earlier in `v1.4.13` (Recursive Poly-VM v4 Performance Fix)**: Moved per-function raw-syscall `TracerPid` + `FNV-1a-64` bytecode integrity verification into an out-of-line cold guard (`_fv_guard_*`) invoked unconditionally on call `#0` and sampled every `4,096` calls thereafter (permanently poisoning `g_fir_ok_seal` on detection), plus loop-aware keystream evaluation (`!has_loop` straight-line/recursive functions decrypt on the fly without per-call 264 B `_kp` rebuild/scrub or unused `_lrem` stack frame). Eliminates the recursive syscall bottleneck (`fib(34)` under `--fir --shield=max` now finishes in milliseconds instead of minutes) with zero regression on loop throughput and full call-`#0` + periodic anti-debug/integrity protection. See [3-Tier Security, Streaming V5 & Enclave](FIR2-Shield-and-Server-Lease).
>
> **Earlier in `v1.4.12` (`--forge-seed` Structurally Unique Per-User Compiler)**: Official release binaries (built without `--forge-seed`) remain **100% bit-identical (`B1 == B2`)** for public SHA-256 verification; forging your own private compiler via `judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed <64-hex|auto> [--key-out <path>]` bakes a compile-time structural profile directly into `my_judeccaFIR` while verifying `B1 == B2` for your seed (upgraded in `v1.4.15`–`v1.4.16` to procedural synthesis of 4-stage stack wrappers, `_fv_owh128` 128-bit Custom-IV SHA-256 custom IVs & masked round constants, and seed-varied super-opcode layouts alongside stream/MBA/seal/anti-debug/WASM families and `.j9` compiler domain binding). `--version` prints a non-secret public Forge Fingerprint (`judeccaFIR 1.4.16 (forge=<8-hex>, synth=W4H128, ...)`), and `--forge-seed auto` requires `--key-out <path>` (`0600`) by default (`--print-key-unsafe` opt-in). Treat `my_judeccaFIR` as a **private build tool** (do not publish it). See [Personal Forge (FIRF1)](Personal-Forge).

## Compilation & Protection Pipeline

```mermaid
flowchart LR
    S["Source (.jds / .jjs / .jai / .jud / .j9)"] --> F["Personal Forge & forge-bind"]
    F --> T["2FA Gate (Offline TOTP / Discord)"]
    T --> SH["3-Tier Security (Poly-VM v4 · Stream V5 · Enclave)"]
    SH --> OUT["Verified: Linux x64 · WASM32<br/>Experimental stubs: PE64 · ARM64 Linux/macOS"]
```

## `v1.4.16` Quick Overview

| Feature | Command | Highlights |
|---|---|---|
| **Native Studio GUI** | `./judeccaFIR gui` | Zero browser, `libc.so.6` only (`dlopen` X11 + Cairo/PangoCairo), code editor, target selection, live 2FA approvals, offline OTP/QR, responsive tiling WM layout |
| **Interactive Wizard** | `./judeccaFIR` | Auto-opens on TTY with no args (non-TTY prints `Usage:`), KO/EN/JA auto-detect (`L`), file picker, presets, `forge-bind` & 2FA setup |
| **CLI Help** | `./judeccaFIR --help` | Prints full command & flag usage cleanly (`-h` / `help`) |
| **Targets** | `--target <name>` | Verified: `linux-x86_64`, `wasm32` · Experimental/stub (require `--allow-experimental-stub`): `windows-x86_64`, `aarch64-linux`, `aarch64-macos` |

## Start Here (Beginner Path — No Rust Required)

1. **[Getting Started](Getting-Started)** — Download the `v1.4.16` `judeccaFIR` binary and run your first program in 60 seconds.
2. **[Native Studio & Interactive Wizard](Native-Studio-and-Wizard)** — Complete guide to `judeccaFIR gui` (4 tabs, shortcuts, offline QR/TOTP, tiling WMs) and the `judeccaFIR` terminal wizard.
3. **[Tutorials: Zero to Game](Tutorials-Zero-to-Game)** — 4 copy-paste tutorials from a 5-line calculator to a 25-line moving GUI app.
4. **[JDS Language Reference](JDS-Language-Reference)** — Complete cheat sheet for `.jds` syntax, types, loops, structs, and reserved keywords.
5. **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)** — Instant fixes for common compiler errors (`E1001`, `E2001`, `exit 5`) plus Studio/Wizard FAQs.

## Deep-Dive Guides

6. **[5-Tier Syntax Guide](5-Tier-Syntax)** — `.jds`, `.jai`, `.jud`, `.j9`, and Ghost stealth syntax + lossless transpilation.
7. **[Personal Forge (FIRF1)](Personal-Forge)** — `--forge-seed` procedural compiler synthesis (`B1 == B2`, 4-stage invertible `WRAP`/`UNWRAP` stack wrappers, `_fv_owh128` 128-bit Custom-IV SHA-256 custom IVs & masked round constants, `synth=W4H128`, seed-varied super-opcode masks & layouts, stream/MBA/seal/anti-debug/WASM families, compiler-domain `.j9` binding), per-seed 256-bit customization, dual-layer `.j9` sealing (HMAC-SHA256 nonces, auto-unseal in `build`/`run` with silent decoy fallback), and `--forge-state`.
8. **[3-Tier Security, Streaming V5 & Enclave](FIR2-Shield-and-Server-Lease)** — Tier 1 Hardened Poly-VM v4 + MBA v2 + `_fv_owh128` one-way constant comparison + super-opcode fusion (`--fir`), Tier 2 zero-key `FIR3` / Watermarked Streaming V5 (`FBN5` Poly-VM PIC / `FWM5` X25519 WASM, 128-bit Tardos collusion-resistant fingerprinting & `firl-trace-watermark` Z-score accuser), Tier 3 native & WASM `--fir-enclave` (`0600` `.firsrv` sandbox, per-account RPC rate limits), `forge-bind`, offline/Discord 2FA (PIN v3), and the Honest Threat Model.
9. **[Stdlib: f64, FS, Sockets & GUI](Stdlib-f64-and-GUI)** — Pure `.jds` 60 FPS GUI (`examples/galaga.jds`, no hand-written C), `f64` math, files, and TCP networking.
10. **[Concurrency, JSON & HTTP/HTTPS (TLS)](Concurrency-JSON-and-HTTP)** — Multithreading, atomics, mutexes, bounded MPMC channels, `.jds` string literals & JSON, and zero-link `dlopen(libssl)` HTTPS.
11. **[Dynamic FFI, OpenGL GPU 3D & Native Vulkan 1.x](FFI-OpenGL-and-Vulkan)** — Zero static linkage, Rust-style dynamic FFI (`ffi_*`), automatic C header `bindgen`, OpenGL 3D (`gl3d_*`), and dynamic Vulkan 1.x (`vk_*` & `vk3d_*`).
12. **[WebAssembly 1.0 (`--target wasm32`) & `.jjs` Web Frontend](WebAssembly-and-JJS)** — Zero-LLVM / Zero-Emscripten `.wasm` binary emitter (~455 B–955 B), JS-friendly `.jjs` syntax, `--web-out <dir>` bundler, plus 233 B decoy-only `app.wasm` + server-hosted `FWM5` X25519 `.firwasm` Streaming V5 with 128-bit Tardos collusion-resistant watermarking (`--fir-shield`) & `--target wasm32 --fir-enclave` `POST /rpc` (`0 B` secret logic in browser).
13. **[Package Manager (`styx`)](Package-Manager)** — `judeccaFIR styx` (alias `pkg`), `judecca.toml` / `judecca.lock`, local & Git dependencies, `E5001` / `E5002` security checks.
14. **[Tools, IDE & Self-Hosting](Tools-and-IDE)** — Native Studio, Interactive Wizard, built-in LSP 3.17 server (`judeccaFIR lsp`), `bindgen`, `firl-keygen`, `firl-trace-watermark`, VS Code extension, and 0%-Rust `v1.4.16` self-rebuild & `--forge-seed` procedural compiler synthesis (`B1 == B2` fixed-point).
