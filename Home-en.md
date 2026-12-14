[日本語](Home) · **English** · [한국어](Home-ko)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-light.svg" />
    <img alt="Judecca FIR" src="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" width="320" />
  </picture>
</p>

# Welcome to the Judecca FIR Wiki (`v1.0.0`)

**Judecca FIR** is an MIT-licensed, **0%-Rust self-hosting systems programming language** (`1.9 MB` standalone binary, `libc.so.6` only, **no LLVM**) built around five interchangeable surface syntaxes, per-builder cryptographic personalization (**Personal Forge**), lightweight executable protection (**FIR2 Shield + `FIRL:` 2-of-2 Server Lease**), and a native stdlib supporting **IEEE-754 `f64`**, **filesystem I/O**, **TCP sockets**, and **60 FPS GUI rendering**.

> **What does the name mean?**
> - **JUDECCA (`IX`, `.j9`)**: Named after the 9th and deepest circle of Hell in Dante's *Inferno* — directly beneath *Malebolge* (inspiration for *Malbolge*).
> - **FIR**: Officially **Forge-Isolated Release**. Unofficially: **F\*ck Illegal Reversers**.

## Start Here (Beginner Path — No Rust Required)

1. **[Getting Started](Getting-Started)** — Download the `v1.0.0` `judecca-selfhost` binary (`1.9 MB`) and run your first program in 30 seconds.
2. **[Tutorials: Zero to Game](Tutorials-Zero-to-Game)** — 4 copy-paste tutorials from a 5-line calculator to a 25-line moving GUI app.
3. **[JDS Language Reference](JDS-Language-Reference)** — Complete cheat sheet for `.jds` syntax, types, loops, structs, and reserved keywords.
4. **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)** — Instant fixes for common compiler errors (`E1001`, `E2001`, `exit 5`).

## Deep-Dive Guides

5. **[5-Tier Syntax Guide](5-Tier-Syntax)** — `.jds`, `.jai`, `.jud`, `.j9`, and Ghost stealth syntax + lossless transpilation.
6. **[Personal Forge (FIRF1)](Personal-Forge)** — Per-user 256-bit compiler identity, dual-layer `.j9` sealing with silent decoy fallback, and `--forge-state`.
7. **[FIR2 Shield & Server Lease](FIR2-Shield-and-Server-Lease)** — Building ~15–18 KB Speck128-protected Linux ELF64 & Windows PE32+ `.exe` binaries and live `firl-serve` 2-of-2 leases.
8. **[Stdlib: f64, FS, Sockets & GUI](Stdlib-f64-and-GUI)** — Pure `.jds` 60 FPS GUI (`examples/galaga.jds`, 0 lines of C), `f64` math, files, and TCP networking.
9. **[Tools, IDE & Self-Hosting](Tools-and-IDE)** — VS Code extension, `check --json`, `fmt`, `init`, and 0%-Rust `v1.0.0` self-rebuild (`sha256(a) == sha256(b)`).
