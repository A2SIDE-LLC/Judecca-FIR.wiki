[日本語](Home) · **English** · [한국어](Home-ko)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-light.svg" />
    <img alt="Judecca FIR" src="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" width="320" />
  </picture>
</p>

# Welcome to the Judecca FIR Wiki (`v1.4.2`)

**Judecca FIR** is an MIT-licensed, **0%-Rust self-hosting systems programming language** (standalone binary, 20 `.jud` modules / `865` compiled functions, `B1 == B2` SHA-256 `31f3e6845e454bd3f3615d696973e9acd08f27b8d67b89932e952e2eb25e3c29`, `libc.so.6` only, **no LLVM**).

It ships five interchangeable surface syntaxes, per-builder cryptographic personalization (**Personal Forge**), lightweight executable protection (**FIR2 Shield + `FIRL:` 2-of-2 Server Lease + Offline/Discord 2FA**), **5-target direct cross-compilation** (Linux/Windows x86-64, ARM64 Linux/macOS, WebAssembly 1.0), a built-in **Native Compiler Studio (`judeccaFIR gui`)** and **Interactive Terminal Wizard (`judeccaFIR`)**, a **Package Manager (`styx`)**, and a native stdlib (dynamic FFI, OpenGL 3D, dynamic Vulkan 1.x, multithreading, JSON, HTTPS, and 60 FPS GUI) in one standalone binary.

> [!NOTE]
> **What does the name mean?**
> - **JUDECCA (`IX`, `.j9`)**: Named after the 9th and deepest circle of Hell in Dante's *Inferno* — directly beneath *Malebolge* (inspiration for *Malbolge*).
> - **FIR**: Officially **Forge-Isolated Release**. Unofficially: **F\*ck Illegal Reversers**.

> [!TIP]
> **New in `v1.4.0`**: Full **Vulkan 3D (`vk3d_*`) & OpenGL 3D (`gl3d_*`) parity** (swapchain resize, Wavefront `.obj` meshes, PNG/JPEG `dlopen` textures, sky/fog/lighting/blending/wireframe/culling, HUD text & sprites), **4 new WASM Canvas 2D primitives** (`web_circle`, `web_line`, `web_tri`, `web_alpha`), and **Native Studio security hardening** (local GUI-only 2FA approvals, Host/Origin/Content-Type guards, env-only secrets). See [Dynamic FFI, OpenGL 3D & Vulkan](FFI-OpenGL-and-Vulkan) and [Native Studio & Interactive Wizard](Native-Studio-and-Wizard).

## Compilation & Protection Pipeline

```mermaid
flowchart LR
    S["Source (.jds / .jjs / .jai / .jud / .j9)"] --> F["Personal Forge & forge-bind"]
    F --> T["2FA Gate (Offline TOTP / Discord)"]
    T --> SH["FIR2 Shield & FIRL: Lease"]
    SH --> OUT["5 Native Targets: Linux x64 · Windows .exe · ARM64 Linux · ARM64 macOS · WASM"]
```

## `v1.4.2` Quick Overview

| Feature | Command | Highlights |
|---|---|---|
| **Native Studio GUI** | `./judeccaFIR gui` | Zero browser, `libc.so.6` only (`dlopen` X11 + Cairo/PangoCairo), code editor, 5-target cross-compile, live 2FA approvals, offline OTP/QR, responsive tiling WM layout |
| **Interactive Wizard** | `./judeccaFIR` | Auto-opens on TTY with no args (non-TTY prints `Usage:`), KO/EN/JA auto-detect (`L`), file picker, presets, `forge-bind` & 2FA setup |
| **CLI Help** | `./judeccaFIR --help` | Prints full command & flag usage cleanly (`-h` / `help`) |
| **5-Target Cross-Compile** | `--target <name>` | `linux-x86_64`, `windows-x86_64`, `aarch64-linux`, `aarch64-macos`, `wasm32` |

## Start Here (Beginner Path — No Rust Required)

1. **[Getting Started](Getting-Started)** — Download the `v1.4.2` `judeccaFIR` binary and run your first program in 60 seconds.
2. **[Native Studio & Interactive Wizard](Native-Studio-and-Wizard)** — Complete guide to `judeccaFIR gui` (4 tabs, shortcuts, offline QR/TOTP, tiling WMs) and the `judeccaFIR` terminal wizard.
3. **[Tutorials: Zero to Game](Tutorials-Zero-to-Game)** — 4 copy-paste tutorials from a 5-line calculator to a 25-line moving GUI app.
4. **[JDS Language Reference](JDS-Language-Reference)** — Complete cheat sheet for `.jds` syntax, types, loops, structs, and reserved keywords.
5. **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)** — Instant fixes for common compiler errors (`E1001`, `E2001`, `exit 5`) plus Studio/Wizard FAQs.

## Deep-Dive Guides

6. **[5-Tier Syntax Guide](5-Tier-Syntax)** — `.jds`, `.jai`, `.jud`, `.j9`, and Ghost stealth syntax + lossless transpilation.
7. **[Personal Forge (FIRF1)](Personal-Forge)** — Per-user 256-bit compiler identity, dual-layer `.j9` sealing with silent decoy fallback, and `--forge-state`.
8. **[FIR2 Shield & Server Lease](FIR2-Shield-and-Server-Lease)** — Speck128-protected binaries across 5 targets, `firl-serve` 2-of-2 leases, `forge-bind`, offline/Discord 2FA (with Studio live approval & QR/TOTP verifier), `--shield=max|stealth`, `poly-vm`, and the Honest Threat Model.
9. **[Stdlib: f64, FS, Sockets & GUI](Stdlib-f64-and-GUI)** — Pure `.jds` 60 FPS GUI (`examples/galaga.jds`, 0 lines of C), `f64` math, files, and TCP networking.
10. **[Concurrency, JSON & HTTP/HTTPS (TLS)](Concurrency-JSON-and-HTTP)** — Multithreading, atomics, mutexes, bounded MPMC channels, `.jds` string literals & JSON, and zero-link `dlopen(libssl)` HTTPS.
11. **[Dynamic FFI, OpenGL GPU 3D & Native Vulkan 1.x](FFI-OpenGL-and-Vulkan)** — Zero static linkage, Rust-style dynamic FFI (`ffi_*`), automatic C header `bindgen`, OpenGL 3D (`gl3d_*`), and dynamic Vulkan 1.x (`vk_*` & `vk3d_*`).
12. **[WebAssembly 1.0 (`--target wasm32`) & `.jjs` Web Frontend](WebAssembly-and-JJS)** — Zero-LLVM / Zero-Emscripten `.wasm` binary emitter (~455 B–955 B), JS-friendly `.jjs` syntax, `--web-out <dir>` bundler, Personal Forge & silent domain-bound decoy gate.
13. **[Package Manager (`styx`)](Package-Manager)** — `judeccaFIR styx` (alias `pkg`), `judecca.toml` / `judecca.lock`, local & Git dependencies, `E5001` / `E5002` security checks.
14. **[Tools, IDE & Self-Hosting](Tools-and-IDE)** — Native Studio, Interactive Wizard, built-in LSP 3.17 server (`judeccaFIR lsp`), `bindgen`, VS Code extension, and 0%-Rust `v1.4.2` self-rebuild (`B1 == B2` fixed-point).
