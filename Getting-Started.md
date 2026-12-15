[日本語](Getting-Started-ja) · **English** · [한국어](Getting-Started-ko)

# Getting Started (`v1.3.0` — No Rust Required)

## Prerequisites

- **Required**:
  - Linux x86-64 with a standard C linker (`cc` / `gcc` or `clang`) for linking native executables and self-rebuilds.
  - **No Rust toolchain (`rustc` / `cargo`) and no LLVM required.**
- **Optional**:
  - `libSDL2-2.0.so.0` (Linux) for live 60 FPS GUI windows (`examples/galaga.jds`, falls back automatically to headless PPM mode if absent).

## 1. Download the `v1.3.0` Standalone Compiler (2.2 MB)

```bash
git clone https://github.com/A2SIDE-LLC/Judecca-FIR.git
cd Judecca-FIR
make download-seed
./judeccaFIR --version
# -> judeccaFIR 1.3.0
```

Or download the standalone Linux x86-64 release archive directly (`2.2 MB`, `libc.so.6` only, `0` Rust strings, `B1 == B2` fixed-point `77900d6e...`):

```bash
curl -LO https://github.com/A2SIDE-LLC/Judecca-FIR/releases/download/v1.3.0/judeccaFIR-v1.3.0-linux-x86_64.tar.gz
tar -xzf judeccaFIR-v1.3.0-linux-x86_64.tar.gz
```

> **Note:** Need the historical Rust stage-0 bootstrap seed? It is archived intact on the [`bootstrap-rust`](https://github.com/A2SIDE-LLC/Judecca-FIR/tree/bootstrap-rust) branch.

## 2. 60-Second Quickstart

### Run a `.jds` Program
```bash
cat > hello.jds <<'JDS'
word u8;

fn mix(a: word, b: word) -> word {
    return (a + b * 2) % 251;
}

fn main() -> word {
    return mix(8, 17);
}
JDS

./judeccaFIR check hello.jds --json
./judeccaFIR run hello.jds --function main --print-result
# Output: 42
```

### Compile a Protected ~15 KB Linux ELF64 or Windows PE32+ `.exe` (`--fir`)
```bash
# Linux ELF64
./judeccaFIR build hello.jds --fir -o hello_fir
./hello_fir; echo "exit=$?"
# exit=42

# Cross-compile Windows PE32+ (.exe) directly on Linux — no MinGW needed!
./judeccaFIR build hello.jds --fir --target windows-x86_64 -o hello.exe
file hello.exe
# hello.exe: PE32+ executable for MS Windows 6.00 (console), x86-64, 2 sections
```

### Build a Zero-LLVM WebAssembly 1.0 (`.wasm`) Browser Bundle (`--target wasm32`)
```bash
# Pure .jds -> ~455 B–955 B .wasm binary
./judeccaFIR build examples/wasm_math.jds --target wasm32 -o wasm_math.wasm

# JS-friendly .jjs -> app.wasm + loader.js + index.html
./judeccaFIR build examples/web_demo.jjs --target wasm32 --web-out dist_web
```

### Build & Play the 0-Line-C Pure `.jds` Galaga Arcade Game (~40 KB)
```bash
make galaga
./galaga
```

### Rebuild the Compiler Itself (0% Rust) & Run All 8 Tests
```bash
make selfhost
make test
```

## CLI Command Reference (`judeccaFIR 1.3.0`)

| Command | Description |
|---|---|
| `judeccaFIR --version` | Print standalone compiler version (`judeccaFIR 1.3.0`) |
| `judeccaFIR init <dir>` | Scaffold a new `.jds` starter project |
| `judeccaFIR styx <init\|add\|remove\|install\|list\|build\|run\|publish\|search>` | Zero-dependency package manager with `judecca.toml` / `judecca.lock` and default registry `https://jud.a2side.com` (alias `pkg`; see [Package Manager](Package-Manager)) |
| `judeccaFIR lsp` | Built-in zero-Rust LSP 3.17 server over JSON-RPC 2.0 stdio (diagnostics `E1001`–`E1005`, hover, definition, completion, `documentSymbol`; see [Tools & IDE](Tools-and-IDE)) |
| `judeccaFIR check <file> [--json]` | Validate syntax & emit structured JSON diagnostics for IDEs |
| `judeccaFIR fmt <file> [-w\|--write]` | Canonical `.jds` formatter |
| `judeccaFIR run <file> [--with-stdlib] [--function <name>] [--print-result]` | Compile & execute `.jds`/`.jai`/`.jud`/`.j9` |
| `judeccaFIR build <file> [--with-stdlib] [--function <name>] [--embed-note <text>\|--embed-note-file <path>] [--sym-dict <file>] -o <out>` | Build native ELF64 executable (with optional stdlib runtime, `JNOTE1` metadata note, and 1:1 internal symbol dictionary remapping) |
| `judeccaFIR build <file> --fir [--fir-on-the-fly] [--shield=max\|stealth] [--enc-strings] [--2fa-local\|--2fa-discord] [--target linux-x86_64\|windows-x86_64\|aarch64-linux\|aarch64-macos] [--fir-lease <host:port> --fir-key-hex <64-hex>] -o <out>` | Build FIR2 Speck128-protected Linux/Windows x86-64, AArch64 Linux ELF64, or Apple Silicon ARM64 Mach-O binary (`--fir-on-the-fly` enables native volatile wipe; `--shield=max\|stealth` adds compile-time XOR string encryption + runtime `0xCC`/INT3 & `TracerPid` silent-decoy guard; see [FIR2 Shield & Server Lease](FIR2-Shield-and-Server-Lease)) |
| `judeccaFIR build <file.jds\|file.jjs> --target wasm32 [--fir-shield] [-o <out.wasm> \| --web-out <dir>]` | Emit a Zero-LLVM WebAssembly 1.0 `.wasm` binary (~455 B–955 B) or full `app.wasm` + `loader.js` + `index.html` bundle (`--fir-shield` adds opt-in Speck128/128 on-the-fly decrypt + zero-wipe; see [WebAssembly 1.0 & `.jjs`](WebAssembly-and-JJS)) |
| `judeccaFIR transpile <in> <jud\|j9\|ghost> <out>` | Losslessly convert between syntax tiers |
| `judeccaFIR forge-seal <real> <decoy> <seed64hex> <out.j9>` | Seal real source invisibly inside a runnable decoy `.j9` |
| `judeccaFIR forge-unseal <sealed.j9> <seed64hex> <out>` | Unseal `.j9` (real source on owner seed, decoy on any other seed) |
| `judeccaFIR forge-bind` / `forge-unbind` | (`v1.3.0`) Per-function, per-literal nonlinear `SplitMix64` source binding and restoration |
| `judeccaFIR forge-2fa-init` | (`v1.3.0`) Initialize offline local 2FA vault (RFC 6238 TOTP + 10,000-round PIN HMAC-SHA256; pair with `--2fa-local` or Discord `--2fa-discord`) |
| `judeccaFIR poly-vm <seed-hex>` | (`v1.3.0`) Generate a 46-opcode Fisher-Yates polymorphic VM permutation from `<seed-hex>` |
| `judeccaFIR bindgen <header.h> <libname> [-o out.jds]` | (`v1.3.0`) Automatically generate `.jds` dynamic FFI bindings from a C header file (see [Dynamic FFI, OpenGL 3D & Vulkan](FFI-OpenGL-and-Vulkan)) |
| `judeccaFIR firl-serve --bind <addr:port> --key-hex <64-hex> [--require-nonce] [--max-requests N]` | Start the `FIRL:` 2-of-2 TCP lease server (`--require-nonce` enforces per-session nonces) |
| `judeccaFIR firl-web-serve --bind <addr:port> --key-hex <64-hex> --origin <origin> [--ttl <sec>] [--rate-limit <n>]` | Start the browser-facing `FIRL:` Web lease server (SplitMix64 proof, OS CSPRNG IP-bound nonces, HTTP/FIRL smuggling rejection, constant-time `fir_ct_eq`, 5s Slowloris deadline, per-IP HTTP 429 rate limiting) |
| `judeccaFIR selfc build-standalone <out> [--self-dir <dir>] [--driver-c <file>]` | Rebuild `judeccaFIR` itself from `compiler-self/*.jud` with 0% Rust |
