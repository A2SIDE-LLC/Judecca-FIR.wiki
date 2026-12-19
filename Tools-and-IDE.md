[日本語](Tools-and-IDE-ja) · **English** · [한국어](Tools-and-IDE-ko)

# Tools, IDE & Self-Hosting (`v1.4.16`)

## Built-In Native Compiler Studio (`judeccaFIR gui`) & Interactive Wizard (`judeccaFIR`)

Starting in `v1.3.3`–`v1.4.0`, `judeccaFIR` embeds a **Native OS Desktop Compiler Studio** and a **Beginner Interactive Terminal Wizard** directly inside the standalone binary — zero browser required and zero static GUI linkage (`ldd` still shows `libc.so.6` only; X11 + Cairo/PangoCairo are loaded via `dlopen` with bitmap fallback):

```bash
./judeccaFIR gui                # Native OS window (4 tabs: Workspace, Templates, 2FA, OTP & QR)
./judeccaFIR gui --size 1200x760
./judeccaFIR gui --web          # Localhost-only fallback for headless servers
./judeccaFIR                    # Interactive TTY wizard (auto-opens on TTY; non-TTY prints Usage:)
./judeccaFIR --help             # Full CLI help (-h / help)
```

> [!TIP]
> See **[Native Studio & Interactive Wizard](Native-Studio-and-Wizard)** for editor shortcuts (`Ctrl+S`/`Ctrl+B`/`Ctrl+R`), target selection, tiling WM responsiveness, and live 2FA/QR setup.

## Built-in Zero-Rust LSP 3.17 Server (`judeccaFIR lsp`)

`judeccaFIR` includes a built-in, zero-Rust **Language Server Protocol (LSP) 3.17** server communicating over **JSON-RPC 2.0 stdio** — ready for **VS Code**, **IntelliJ**, **Neovim**, and **Zed** with no external language server binary required:

```bash
./judeccaFIR lsp
```

### Supported LSP Capabilities
| Feature | Details |
|---|---|
| **Live Diagnostics** | Real-time syntax & semantic checks emitting `E1001`–`E1005` diagnostics on `didOpen` / `didChange` |
| **Hover (`textDocument/hover`)** | Type, signature, and built-in intrinsic documentation on hover |
| **Go to Definition (`textDocument/definition`)** | Jump directly to function, struct, and variable declarations |
| **Completion (`textDocument/completion`)** | Context-aware completion for keywords, user symbols, and stdlib built-ins |
| **Document Symbols (`textDocument/documentSymbol`)** | Outline tree of functions and declarations for editor breadcrumbs and symbol search |
| **Input Hardening (`v1.2.7–v1.2.8`)** | Enforces a JSON recursion depth cap (`64`) and a `32 MiB` message size limit on incoming JSON-RPC frames |

### Editor Setup (Neovim / Zed / IntelliJ / VS Code)
- **VS Code**: Automatically wired by the bundled `editors/vscode-judecca/` extension (`judeccaFIR lsp`).
- **Neovim (`nvim-lspconfig` / `vim.lsp.start`)**: Point `cmd = { "judeccaFIR", "lsp" }` for `.jds`, `.jjs`, `.jai`, `.jud`, and `.j9` buffers.
- **Zed / IntelliJ**: Configure a custom LSP server command `judeccaFIR lsp` over stdio.

## VS Code Extension (`editors/vscode-judecca/`)

The repository includes a ready-to-use VS Code extension supporting all 5 JUDECCA syntax tiers:
- TextMate syntax highlighting for `.jds`, `.jai`, `.jud`, and `.j9`
- Live diagnostics powered by `./judeccaFIR check <file> --json`
- Canonical formatting via `./judeccaFIR fmt <file> --write`
- Commands for transpiling between tiers and inspecting Ghost stealth files

### Structured JSON Diagnostics
```bash
./judeccaFIR check app.jds --json
# {"ok":true,"path":"app.jds","functions":["mix","main"],"digest":"c5f3cb6341fb5abc"}
```

## Automatic C Header FFI Binding Generator (`judeccaFIR bindgen`, `v1.3.0`)

Generate `.jds` dynamic FFI bindings directly from a C header file (`.h`) with zero external dependencies:

```bash
./judeccaFIR bindgen <header.h> <libname> [-o out.jds]

# Example: emit .jds bindings for a shared library header
./judeccaFIR bindgen /usr/include/math.h libm.so.6 -o math_ffi.jds
```

- Automatically parses C function declarations in `<header.h>` and generates `ffi_open` / `ffi_sym` / `ffi_call*` wrappers targeting `<libname>` while preserving zero static linkage (see [Dynamic FFI, OpenGL 3D & Vulkan](FFI-OpenGL-and-Vulkan)).
- Prints generated `.jds` output to stdout when `-o out.jds` is omitted.

## Web Studio (`tools/fir-studio/studio.py`)

A lightweight local web playground for writing code, live-transpiling across all 5 tiers, and running snippets in the browser:

```bash
python3 tools/fir-studio/studio.py
```

## Forensic Watermark Tracing (`judeccaFIR firl-trace-watermark`, `v1.4.11` / 128-Bit Tardos `v1.4.16`)

When distributing Tier 2 Native Streaming V5 (`FBN5`) or Web WASM V5 (`FWM5`) builds, `firl-serve` and `firl-web-serve` embed **128 binary Tardos collusion-resistant fingerprint sites** (`v1.4.16`: dual-opcode variants `ADD`/`ADD_B`, `XOR`/`XOR_B`, `SUB`/`SUB_B` inside encrypted `FBN5` Poly-VM bytecode; 128 live secret-pair sites inside `FWM5` WASM) into each delivered payload in server RAM. Even if two colluding customers (Alice + Bob) diff their copies and wipe/scramble every differing byte while preserving execution, the ~64 identical positions survive intact and `firl-trace-watermark` attributes both single leakers and 2-user colluders via integer Z-score (`Z >= +3.80σ`, zero `libm`, zero false accusations across innocent users) for immediate revocation:

```bash
./judeccaFIR firl-trace-watermark leaked_dump.bin --tokens tokens.txt
./judeccaFIR firl-trace-watermark leaked_app.wasm --users users.txt
```

## 100% Rust-Free Self-Hosting (`compiler-self/`) & Private Compiler Forging (`--forge-seed`)

As of `v1.4.16`, the `main` branch contains **0 Rust files** and the compiler core uses **0 LLVM**. The entire compiler is written in **20 pure `.jud` modules (865 compiled functions; runtime-verified Linux x86_64 ELF64 and WebAssembly 1.0 `.wasm`, plus experimental/stub container emitters for Windows PE32+ `.exe`, ARM64 Linux ELF64, and Apple Silicon ARM64 Mach-O)** that rebuild themselves into a byte-identical standalone binary (`libc.so.6` only; official builds without `--forge-seed` are 100% bit-identical for all users for public reproducible SHA-256 verification, while `--forge-seed` builds procedurally synthesize a structurally unique compile-time profile into a private compiler and still verify `B1 == B2` for your seed). *(Note: native Linux `--fir` and `--with-stdlib` builds lower code to temporary C (`0600`) and compile it using the system `cc`.)*

| Forensic Check | Verified Result (`v1.4.16`) |
|---|---|
| `ldd judeccaFIR` | `libc.so.6` only (zero static GUI/crypto/LLVM linkage) |
| `nm -C` Rust symbols | **0** (`865` pure `judecca_fn_*` functions) |
| `strings` Rust artifacts | **0** |
| Official self-rebuild fixed point (`B1 == B2`) | `sha256(B1) == sha256(B2)` = `40c6e547420d9ec432b308b666c0feb94f486513e627f6c3f19760f75b39323d` (bit-identical reproducible public build) |
| Forged compiler fixed point (`--forge-seed`) | `sha256(B1) == sha256(B2)` for your seed (structurally unique private build tool; do not publish) |
| `rustc`/`cargo` trap test (`exit 99`) | **0 invocations** |

### Rebuilding the Compiler, Forging a Private Compiler & Running the 8-Test Suite (Zero Rust)

```bash
make download-seed   # fetches v1.4.16 judeccaFIR standalone binary
make selfhost        # rebuilds ./judeccaFIR from compiler-self/*.jud (official B1 == B2)
make test            # runs tests/run_tests.sh (all 8 E2E tests in ~12s)

# Optional (v1.4.12+ / procedural synthesis in v1.4.15–v1.4.16): Forge your own structurally unique private compiler (do NOT publish ./my_judeccaFIR)
./judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed auto --key-out my_forge.seed
./my_judeccaFIR --version
# -> judeccaFIR 1.4.16 (forge=<8-hex>, synth=W4H128, ...)
```

> [!IMPORTANT]
> Treat `./my_judeccaFIR` as a **private build tool** (do not publish it, since it embeds your structural forge constants). See **[Personal Forge (`FIRF1`) & `--forge-seed`](Personal-Forge)** for `v1.4.15`–`v1.4.16` procedural pipeline synthesis (4-stage invertible `WRAP`/`UNWRAP` stack wrappers, `_fv_owh128` 128-bit Custom-IV SHA-256 custom IVs & masked round constants, seed-varied super-opcode masks & operand layouts), stream/MBA/seal/anti-debug/WASM families, and `.j9` compiler domain binding.

> [!NOTE]
> **Bootstrap Provenance:** The original Rust stage-0 compiler, independent semantic oracle (`oracle_run`), and 151 Cargo unit tests are preserved intact on the [`bootstrap-rust`](https://github.com/A2SIDE-LLC/Judecca-FIR/tree/bootstrap-rust) branch.

## License

Judecca FIR is released under the **MIT License** — completely free for personal, open-source, and commercial use.
