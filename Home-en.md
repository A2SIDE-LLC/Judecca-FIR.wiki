[日本語](Home) · **English** · [한국어](Home-ko)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-light.svg" />
    <img alt="Judecca FIR" src="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" width="320" />
  </picture>
</p>

# Welcome to the Judecca FIR Wiki (`v1.4.4`)

**Judecca FIR** is an MIT-licensed, **0%-Rust self-hosting systems programming language** (standalone release binary identical for all users for reproducible verification, 20 `.jud` modules / `865` compiled functions, `B1 == B2` SHA-256 `9abef2725bc52aa39e4c0df6e4c2bd5541b39a662a1579d9fce3e68b4df90c60`, `libc.so.6` only, **0 LLVM in the compiler core**). *(Native Linux `--fir` and `--with-stdlib` builds lower code to temporary C (`0600`) compiled by the system `cc`.)*

It ships five interchangeable surface syntaxes, 256-bit `--seed` customization (**Personal Forge**), lightweight executable protection (**FIR2 whole-blob container + `--with-stdlib --shield=max` 46-handler polymorphic stack-VM + `FIRL:` Server Lease + Offline/Discord 2FA**), runtime-verified **Linux x86-64** and **WebAssembly 1.0** targets (plus experimental/stub container emitters for Windows x86-64, Linux ARM64, and macOS ARM64, which require `--allow-experimental-stub`), a built-in **Native Compiler Studio (`judeccaFIR gui`)** and **Interactive Terminal Wizard (`judeccaFIR`)**, a **Package Manager (`styx`)**, and a native stdlib (dynamic FFI, OpenGL 3D, dynamic Vulkan 1.x, multithreading, JSON, HTTPS, and 60 FPS GUI) in one standalone binary.

> [!NOTE]
> **What does the name mean?**
> - **JUDECCA (`IX`, `.j9`)**: Named after the 9th and deepest circle of Hell in Dante's *Inferno* — directly beneath *Malebolge* (inspiration for *Malbolge*).
> - **FIR**: Officially **Forge-Isolated Release**. Unofficially: **F\*ck Illegal Reversers**.

> [!TIP]
> **New in `v1.4.4`**: `firl-web-serve` `/lease` proofs now require keyed **HMAC-SHA256** (`FIRL_PROOF_SECRET` / `--proof-secret` / ephemeral CSPRNG); `firl-serve` uses a non-blocking concurrent `poll()` loop with idle timeouts; non-Linux native `--fir` cross-targets are rejected by default unless `--allow-experimental-stub` is passed; 2FA OTP key file init (`forge-2fa-init`) enforces an **8-character** minimum PIN; `styx` registry blocks same-version overwrites (`HTTP 409 Conflict`) and hardens against slowloris stalls; rate limiting ignores spoofed `X-Forwarded-For` / `CF-Connecting-IP` unless loopback proxy trust is explicitly enabled. *(Previous `v1.4.3`: keyed HMAC-SHA256 nonces in `forge-seal`, auto `.j9` unsealing, `-fno-ident -Wl,--build-id=none`, and relative `SHA256SUMS.txt` filenames.)* See [FIR2 Shield & Server Lease](FIR2-Shield-and-Server-Lease) for the updated architecture and threat model.

## Compilation & Protection Pipeline

```mermaid
flowchart LR
    S["Source (.jds / .jjs / .jai / .jud / .j9)"] --> F["Personal Forge & forge-bind"]
    F --> T["2FA Gate (Offline TOTP / Discord)"]
    T --> SH["FIR2 Shield & FIRL: Lease"]
    SH --> OUT["Verified: Linux x64 · WASM32<br/>Experimental stubs: PE64 · ARM64 Linux/macOS"]
```

## `v1.4.4` Quick Overview

| Feature | Command | Highlights |
|---|---|---|
| **Native Studio GUI** | `./judeccaFIR gui` | Zero browser, `libc.so.6` only (`dlopen` X11 + Cairo/PangoCairo), code editor, target selection, live 2FA approvals, offline OTP/QR, responsive tiling WM layout |
| **Interactive Wizard** | `./judeccaFIR` | Auto-opens on TTY with no args (non-TTY prints `Usage:`), KO/EN/JA auto-detect (`L`), file picker, presets, `forge-bind` & 2FA setup |
| **CLI Help** | `./judeccaFIR --help` | Prints full command & flag usage cleanly (`-h` / `help`) |
| **Targets** | `--target <name>` | Verified: `linux-x86_64`, `wasm32` · Experimental/stub (require `--allow-experimental-stub`): `windows-x86_64`, `aarch64-linux`, `aarch64-macos` |

## Start Here (Beginner Path — No Rust Required)

1. **[Getting Started](Getting-Started)** — Download the `v1.4.4` `judeccaFIR` binary and run your first program in 60 seconds.
2. **[Native Studio & Interactive Wizard](Native-Studio-and-Wizard)** — Complete guide to `judeccaFIR gui` (4 tabs, shortcuts, offline QR/TOTP, tiling WMs) and the `judeccaFIR` terminal wizard.
3. **[Tutorials: Zero to Game](Tutorials-Zero-to-Game)** — 4 copy-paste tutorials from a 5-line calculator to a 25-line moving GUI app.
4. **[JDS Language Reference](JDS-Language-Reference)** — Complete cheat sheet for `.jds` syntax, types, loops, structs, and reserved keywords.
5. **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)** — Instant fixes for common compiler errors (`E1001`, `E2001`, `exit 5`) plus Studio/Wizard FAQs.

## Deep-Dive Guides

6. **[5-Tier Syntax Guide](5-Tier-Syntax)** — `.jds`, `.jai`, `.jud`, `.j9`, and Ghost stealth syntax + lossless transpilation.
7. **[Personal Forge (FIRF1)](Personal-Forge)** — Per-seed 256-bit customization, dual-layer `.j9` sealing (HMAC-SHA256 nonces, auto-unseal in `build`/`run` with silent decoy fallback), and `--forge-state`.
8. **[FIR2 Shield & Server Lease](FIR2-Shield-and-Server-Lease)** — Encrypted whole-blob `FIR2` container, `--shield=max` 46-handler polymorphic stack-VM (MBA + `volatile` split constants), `firl-serve` lease, `forge-bind`, offline/Discord 2FA, and the Honest Threat Model.
9. **[Stdlib: f64, FS, Sockets & GUI](Stdlib-f64-and-GUI)** — Pure `.jds` 60 FPS GUI (`examples/galaga.jds`, no hand-written C), `f64` math, files, and TCP networking.
10. **[Concurrency, JSON & HTTP/HTTPS (TLS)](Concurrency-JSON-and-HTTP)** — Multithreading, atomics, mutexes, bounded MPMC channels, `.jds` string literals & JSON, and zero-link `dlopen(libssl)` HTTPS.
11. **[Dynamic FFI, OpenGL GPU 3D & Native Vulkan 1.x](FFI-OpenGL-and-Vulkan)** — Zero static linkage, Rust-style dynamic FFI (`ffi_*`), automatic C header `bindgen`, OpenGL 3D (`gl3d_*`), and dynamic Vulkan 1.x (`vk_*` & `vk3d_*`).
12. **[WebAssembly 1.0 (`--target wasm32`) & `.jjs` Web Frontend](WebAssembly-and-JJS)** — Zero-LLVM / Zero-Emscripten `.wasm` binary emitter (~455 B–955 B), JS-friendly `.jjs` syntax, `--web-out <dir>` bundler, Personal Forge & silent domain-bound decoy gate.
13. **[Package Manager (`styx`)](Package-Manager)** — `judeccaFIR styx` (alias `pkg`), `judecca.toml` / `judecca.lock`, local & Git dependencies, `E5001` / `E5002` security checks.
14. **[Tools, IDE & Self-Hosting](Tools-and-IDE)** — Native Studio, Interactive Wizard, built-in LSP 3.17 server (`judeccaFIR lsp`), `bindgen`, VS Code extension, and 0%-Rust `v1.4.4` self-rebuild (`B1 == B2` fixed-point).
