<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-light.svg" />
    <img alt="Judecca FIR" src="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" width="320" />
  </picture>
</p>

# Welcome to the Judecca FIR Wiki

**Judecca FIR** is an MIT-licensed, zero-dependency Rust programming language and self-hosting compiler built around five interchangeable surface syntaxes, per-builder cryptographic personalization (**Personal Forge**), lightweight executable protection (**FIR2 Shield + FIRL Server Lease**), and a native C99 runtime supporting **IEEE-754 `f64`**, **filesystem I/O**, **TCP sockets**, and **60 FPS GUI rendering**.

## Feature Overview

| Capability | Details |
|---|---|
| **5-Tier Multi-Syntax** | `.jds` (Rust-like), `.jai` (AI S-expression), `.jud` (Core Stack), `.j9` (Rune Maze), Ghost (Zero-Width Stealth) — 100% lossless inter-tier transpilation & cross-syntax imports |
| **Personal Forge (`FIRF1`)** | Every `cargo build` bakes a unique 256-bit builder seed (`build.rs`) personalizing dual-layer `.j9` sealing, `--forge-state` initial bias, and VM ISA/hostcall shuffling |
| **FIR2 Shield (`--fir`)** | Speck128/128-CTR per-function encryption & immediate wipe, 64-bit ARX MAC, 4-share algebraic key splitting, 46-handler stateful MBA VM, decoy functions, ~18 KB executables |
| **Server Lease (`FIRL:`)** | 2-of-2 cryptographic lease binding (`fir-keygen`, `fir-lease --ttl`, `--fir-key`) — offline or expired runs exit cleanly with code 5 |
| **Native Stdlib + `f64`** | IEEE-754 `f64` AOT + Speck128 constant unmasking, POSIX/Win32 FS, BSD/Winsock2 TCP sockets, 60 FPS SDL2/X11/Win32 GUI (`examples/galaga.jds` = 0 lines of C, ~43 KB binary) |
| **Cross-Platform Targets** | Linux x86-64 ELF64 & Windows x86-64 PE64 (`.exe` via `x86_64-w64-mingw32-gcc`) |
| **Self-Hosting Compiler** | 600+ self-compiled functions (`B1 == B2 == B3` byte-identical fixed point) |

## Documentation Pages

1. **[Getting Started](Getting-Started)** — Installation, prerequisites, 60-second quickstart, and complete CLI reference.
2. **[5-Tier Syntax Guide](5-Tier-Syntax)** — Side-by-side comparison of `.jds`, `.jai`, `.jud`, `.j9`, and Ghost stealth syntax.
3. **[Personal Forge (FIRF1)](Personal-Forge)** — Per-user compiler identity, dual-layer `.j9` sealing with silent decoy fallback, and `--forge-state`.
4. **[FIR2 Shield & Server Lease](FIR2-Shield-and-Server-Lease)** — Building ~18 KB Speck128-protected Linux/Windows binaries and 2-of-2 `FIRL:` server leases.
5. **[Stdlib: f64, FS, Sockets & GUI](Stdlib-f64-and-GUI)** — Writing pure `.jds` GUI apps (including the 0-line-C Galaga arcade game), `f64` math, files, and TCP networking.
6. **[Tools, IDE & Self-Hosting](Tools-and-IDE)** — VS Code extension, JSON diagnostics, Web Studio, and compiler bootstrap.
