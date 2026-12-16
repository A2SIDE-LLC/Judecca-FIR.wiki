[日本語](Home) · **English** · [한국어](Home-ko)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-light.svg" />
    <img alt="Judecca FIR" src="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" width="320" />
  </picture>
</p>

# Welcome to the Judecca FIR Wiki (`v1.3.1`)

**Judecca FIR** is an MIT-licensed, **0%-Rust self-hosting systems programming language** (`2.2 MB` standalone binary, 20 `.jud` modules / `860` functions, `B1 == B2` fixed-point `31398123...`, `libc.so.6` only, **no LLVM**) built around five interchangeable surface syntaxes, per-builder cryptographic personalization (**Personal Forge**), lightweight executable protection (**FIR2 Shield + `FIRL:` 2-of-2 Server Lease + `v1.3.0` Opt-In Protection Suite** across **5 native targets**: Linux/Windows x86-64, **ARM64 Linux/macOS**, and **WebAssembly 1.0 (`WASM` / `.jjs`)**), a built-in **Package Manager (`styx`, alias `pkg`)**, and a native stdlib supporting **Rust-style dynamic FFI (`ffi_*` & `bindgen`), OpenGL GPU 3D (`gl3d_*`), native dynamic Vulkan 1.x (`vk_*` & `vk3d_*`)**, **multithreading, atomics, mutexes, MPMC channels, JSON, HTTP/HTTPS (TLS)**, **IEEE-754 `f64`**, **filesystem I/O**, **TCP sockets**, and **60 FPS GUI rendering**.

> **What does the name mean?**
> - **JUDECCA (`IX`, `.j9`)**: Named after the 9th and deepest circle of Hell in Dante's *Inferno* — directly beneath *Malebolge* (inspiration for *Malbolge*).
> - **FIR**: Officially **Forge-Isolated Release**. Unofficially: **F\*ck Illegal Reversers**.

## Start Here (Beginner Path — No Rust Required)

1. **[Getting Started](Getting-Started)** — Download the `v1.3.1` `judeccaFIR` binary (`2.2 MB`) and run your first program in 30 seconds.
2. **[Tutorials: Zero to Game](Tutorials-Zero-to-Game)** — 4 copy-paste tutorials from a 5-line calculator to a 25-line moving GUI app.
3. **[JDS Language Reference](JDS-Language-Reference)** — Complete cheat sheet for `.jds` syntax, types, loops, structs, and reserved keywords.
4. **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)** — Instant fixes for common compiler errors (`E1001`, `E2001`, `exit 5`).

## Deep-Dive Guides

5. **[5-Tier Syntax Guide](5-Tier-Syntax)** — `.jds`, `.jai`, `.jud`, `.j9`, and Ghost stealth syntax + lossless transpilation.
6. **[Personal Forge (FIRF1)](Personal-Forge)** — Per-user 256-bit compiler identity, dual-layer `.j9` sealing with silent decoy fallback, and `--forge-state`.
7. **[FIR2 Shield & Server Lease](FIR2-Shield-and-Server-Lease)** — Building Speck128-protected Linux/Windows x86-64 and **ARM64 Linux / Apple Silicon macOS** binaries, live `firl-serve` 2-of-2 leases, the `v1.3.0` Opt-In Protection Suite (`forge-bind`, offline/Discord 2FA, `--shield=max|stealth`, `poly-vm`), and `v1.3.1` security hardening (`JUDECCA_2FA_PIN`, atomic `--enc-strings`, entry-point `0xCC` check, `O_NOFOLLOW` + `/tmp` cleanup).
8. **[Stdlib: f64, FS, Sockets & GUI](Stdlib-f64-and-GUI)** — Pure `.jds` 60 FPS GUI (`examples/galaga.jds`, 0 lines of C), `f64` math, files, and TCP networking.
9. **[Concurrency, JSON & HTTP/HTTPS (TLS)](Concurrency-JSON-and-HTTP)** — Multithreading, atomics, mutexes, bounded MPMC channels, `.jds` string literals & JSON, and zero-link `dlopen(libssl)` HTTPS.
10. **[Dynamic FFI, OpenGL GPU 3D & Native Vulkan 1.x](FFI-OpenGL-and-Vulkan)** — Zero static linkage, Rust-style dynamic FFI (`ffi_*`), automatic C header `bindgen`, hardware-accelerated OpenGL 3D (`gl3d_*`), and dynamic Vulkan 1.x (`vk_*` & `vk3d_*`).
11. **[WebAssembly 1.0 (`--target wasm32`) & `.jjs` Web Frontend](WebAssembly-and-JJS)** — Zero-LLVM / Zero-Emscripten `.wasm` binary emitter (~455 B–955 B), JS-friendly `.jjs` syntax, `--web-out <dir>` bundler, Personal Forge & silent domain-bound decoy gate.
12. **[Package Manager (`styx`)](Package-Manager)** — `judeccaFIR styx` (alias `pkg`), `judecca.toml` / `judecca.lock`, local & Git dependencies, `E5001` / `E5002` security checks, and `mymath` + `myapp` walkthrough.
13. **[Tools, IDE & Self-Hosting](Tools-and-IDE)** — Built-in LSP 3.17 server (`judeccaFIR lsp`), `judeccaFIR bindgen`, VS Code extension, `check --json`, `fmt`, `init`, and 0%-Rust `v1.3.1` self-rebuild (`B1 == B2` fixed-point `31398123...`).
