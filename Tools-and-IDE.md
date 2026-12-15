[日本語](Tools-and-IDE-ja) · **English** · [한국어](Tools-and-IDE-ko)

# Tools, IDE & Self-Hosting (`v1.3.0`)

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

## 100% Rust-Free Self-Hosting (`compiler-self/`)

As of `v1.3.0`, the `main` branch contains **0 Rust files**. The entire compiler is written in **20 pure `.jud` modules (860 compiled functions, 5 targets: Linux x86_64 ELF64, Windows PE32+ `.exe`, ARM64 Linux ELF64, Apple Silicon ARM64 Mach-O, and WebAssembly 1.0 `.wasm`)** that rebuild themselves into a byte-identical standalone binary (`2.2 MB`, `libc.so.6` only):

| Forensic Check | Verified Result (`v1.3.0`) |
|---|---|
| `ldd judeccaFIR` | `libc.so.6` only |
| `nm -C` Rust symbols | **0** (`860` pure `judecca_fn_*` functions) |
| `strings` Rust artifacts | **0** |
| Self-rebuild fixed point (`B1 == B2`) | `sha256(B1) == sha256(B2)` (`77900d6e...`, bit-identical) |
| `rustc`/`cargo` trap test (`exit 99`) | **0 invocations** |

### Rebuilding the Compiler & Running the 8-Test Suite (Zero Rust)

```bash
make download-seed   # fetches v1.3.0 judeccaFIR (2.2 MB)
make selfhost        # rebuilds ./judeccaFIR from compiler-self/*.jud
make test            # runs tests/run_tests.sh (all 8 E2E tests in ~12s)
```

> **Bootstrap Provenance:** The original Rust stage-0 compiler, independent semantic oracle (`oracle_run`), and 151 Cargo unit tests are preserved intact on the [`bootstrap-rust`](https://github.com/A2SIDE-LLC/Judecca-FIR/tree/bootstrap-rust) branch.

## License

Judecca FIR is released under the **MIT License** — completely free for personal, open-source, and commercial use.
