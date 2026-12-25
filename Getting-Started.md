[日本語](Getting-Started-ja) · **English** · [한국어](Getting-Started-ko)

# Getting Started (`v1.6.0` — No Rust Required)

## Prerequisites

- **Required**:
  - Linux x86-64 with a standard C compiler/linker (`cc` / `gcc` or `clang`). Native Linux `--fir` and `--with-stdlib` builds lower code to temporary C files (`0600`) and compile/link them with `cc`; self-rebuilds link the thin OS driver.
  - **No Rust toolchain (`rustc` / `cargo`) and no LLVM required for the compiler core.**
- **Optional**:
  - `libSDL2-2.0.so.0` (Linux) for live 60 FPS GUI windows (`examples/galaga.jds`, falls back automatically to headless PPM mode if absent).
  - `x86_64-w64-mingw32-gcc` (or `FIR_CC_WINDOWS`) for real runnable Windows x86-64 PE32+ `.exe` cross-compilation (`--target windows-x86_64`).
  - `aarch64-linux-gnu-gcc` (or `FIR_CC_AARCH64`) for real runnable Linux AArch64 ELF64 cross-compilation (`--target aarch64-linux`).

## 1. Download & Verify the `v1.6.0` Standalone Compiler

```bash
git clone https://github.com/A2SIDE-LLC/Judecca-FIR.git
cd Judecca-FIR
make download-seed
./judeccaFIR --version
# -> judeccaFIR 1.6.0
```

Or download the standalone Linux x86-64 release archive directly (built without `--forge-seed` or `--variant` — 100% bit-identical for all users for public reproducible verification; `libc.so.6` only, `0` Rust strings, `B1 == B2` SHA-256 `308d6a18b7670c611a2732c0656a053ea65937593064537902556356441874a7`, accompanied by RFC 8032 Ed25519 `.sig` signatures):

```bash
curl -LO https://github.com/A2SIDE-LLC/Judecca-FIR/releases/download/v1.6.0/judeccaFIR-v1.6.0-linux-x86_64.tar.gz
curl -LO https://github.com/A2SIDE-LLC/Judecca-FIR/releases/download/v1.6.0/SHA256SUMS.txt
curl -LO https://github.com/A2SIDE-LLC/Judecca-FIR/releases/download/v1.6.0/SHA256SUMS.txt.sig
sha256sum -c SHA256SUMS.txt --ignore-missing
tar -xzf judeccaFIR-v1.6.0-linux-x86_64.tar.gz
# Optional: verify Ed25519 signature with the published release public key
./judeccaFIR sig-verify SHA256SUMS.txt SHA256SUMS.txt.sig <release-pubkey-hex>
```

> [!NOTE]
> Need the historical Rust stage-0 bootstrap seed? It is archived intact on the [`bootstrap-rust`](https://github.com/A2SIDE-LLC/Judecca-FIR/tree/bootstrap-rust) branch.

## 2. 60-Second Quickstart

### Zero-CLI Start: Native Compiler Studio & Interactive Wizard (`v1.6.0`)
```bash
# Open the built-in native desktop Compiler Studio (zero browser, libc.so.6 only)
./judeccaFIR gui

# Or launch the beginner interactive terminal wizard (auto-opens on TTY with no args)
./judeccaFIR

# Print full CLI help
./judeccaFIR --help
```

> [!TIP]
> The Native Studio includes a 64 KiB code editor (`Ctrl+S`/`Ctrl+B`/`Ctrl+R`), target selection (`linux-x86_64`, `wasm32`, plus real `windows-x86_64` & `aarch64-linux` cross-compiles when MinGW/AArch64 GCC is installed; `aarch64-macos` experimental/stub), live `--2fa-discord` approvals, and offline ISO/IEC 18004 QR + TOTP verification. See [Native Studio & Interactive Wizard](Native-Studio-and-Wizard) for full details.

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

> [!TIP]
> **New in `v1.6.0` (`.jds` Language Power-Up & Strict Diagnostics):** Alongside 100%-compatible unsigned `word u64`/`word u8`, `.jds` supports **first-class signed `i64`** (`let x: i64 = -42;`, signed `< <= > >= / % >>`, `print(x)` -> `-42`, safe div/mod-by-zero & UB-free `INT64_MIN`), **first-class zero-`libm` IEEE-754 `f64`** (`let pi: f64 = 3.14;`, `+ - * / == != < <= > >=`, unary `-`, `f64()`/`i64()`/`u64()` casts, `print(pi)` -> `3.14`), **large fixed arrays (`N > 64`, up to `65,536`)** (`[0; 1024]`, `[0.0; 4096]` lowering automatically to standalone bounds-checked buffers without `--with-stdlib`, while `N <= 64` retains zero-heap scalar SROA), **multi-file relative `import "rel/path.jds";`** (path-traversal/cycle rejection + diamond deduplication) & **>65KB chunked surface normalization**, plus SROA `struct`/`impl`, `enum`/`match`, built-in `bytes_*_u16`, true short-circuit `&&`/`||`, `assert(cond)`, type-aware `print(...)`, exact `file:line:col`, `E3001`, and `E3002`. See [JDS Language Reference](JDS-Language-Reference).

### Target Builds (`--fir` / `--target`)
```bash
# Linux ELF64 (runtime-verified)
./judeccaFIR build hello.jds --fir -o hello_fir
./hello_fir; echo "exit=$?"
# exit=42

# Real runnable Windows PE32+ (.exe) & Linux AArch64 ELF64 cross-compiles (v1.6.0)
# Automatically uses x86_64-w64-mingw32-gcc (FIR_CC_WINDOWS) / aarch64-linux-gnu-gcc (FIR_CC_AARCH64)
./judeccaFIR build hello.jds --fir --shield=max --target windows-x86_64 -o hello.exe
./judeccaFIR build hello.jds --fir --target aarch64-linux -o hello_arm64
file hello.exe hello_arm64
```

<details>
<summary><strong>All 5 targets (bash &amp; fish recipes)</strong></summary>

**bash**
```bash
./judeccaFIR build hello.jds --fir --target linux-x86_64   -o hello_linux
./judeccaFIR build hello.jds --fir --target windows-x86_64 -o hello.exe          # real PE32+ via MinGW-w64 (add --allow-experimental-stub for stub container)
./judeccaFIR build hello.jds --fir --target aarch64-linux  -o hello_arm64        # real ELF64 via aarch64-linux-gnu-gcc (add --allow-experimental-stub for stub container)
./judeccaFIR build hello.jds --fir --target aarch64-macos  --allow-experimental-stub -o hello_macos
./judeccaFIR build hello.jds       --target wasm32         -o hello.wasm
```

**fish**
```fish
./judeccaFIR build hello.jds --fir --target linux-x86_64   -o hello_linux_x86_64
./judeccaFIR build hello.jds --fir --target windows-x86_64 -o hello.exe
./judeccaFIR build hello.jds --fir --target aarch64-linux  -o hello_aarch64_linux
./judeccaFIR build hello.jds --fir --target aarch64-macos  --allow-experimental-stub -o hello_aarch64_macos
./judeccaFIR build hello.jds       --target wasm32         -o hello.wasm
```

</details>

### Build a Zero-LLVM WebAssembly 1.0 (`.wasm`) Browser Bundle (`--target wasm32`)
```bash
# Pure .jds -> ~455 B–955 B .wasm binary
./judeccaFIR build examples/wasm_math.jds --target wasm32 -o wasm_math.wasm

# JS-friendly .jjs -> app.wasm + loader.js + index.html
./judeccaFIR build examples/web_demo.jjs --target wasm32 --web-out dist_web
```

### Build & Play the Pure `.jds` Galaga Arcade Game (No Hand-Written C, ~40 KB)
```bash
make galaga
./galaga
```

### Rebuild the Compiler Itself (0% Rust), Spawn a Private Variant (`.jvar`) & Run All 8 Tests
```bash
# Official bit-identical rebuild (B1 == B2) & test suite
make selfhost
make test

# Variant Forge: private 0600 blueprint -> Mode A compiler or Mode B derivative language
./judeccaFIR variant-init my_secret.jvar --topology auto --hash auto --bc-framing auto --wrap-steps 6 --mix-rounds 4
./judeccaFIR selfc build-standalone ./my_compiler --variant my_secret.jvar
./judeccaFIR spawn-variant --variant my_secret.jvar --name nova --ext .nv --dialect auto --out-dir ./nova-lang

# Or lightweight --forge-seed procedural synthesis (do NOT publish ./my_judeccaFIR)
./judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed auto --key-out my_forge.seed
./my_judeccaFIR --version
# -> judeccaFIR 1.6.0 (forge=<8-hex>, synth=W4H128, ...)
```

## 3. Practical End-to-End Recipes (`v1.6.0`)

### Recipe 1: Zero-Linkage Vulkan 3D App (`vk3d_light` + `vk3d_open` + `vk3d_key_down`)

Build a hardware-accelerated Vulkan 1.x 3D app with directional lighting and ASCII keyboard input while linking only `libc.so.6` and `libm.so.6`:

```bash
cat > vk_scene.jds <<'JDS'
word u64;

fn main() -> word {
    vk3d_open(800, 600);
    vk3d_light(60, 100, 40);
    let angle: word = 0;
    let frame: word = 0;

    while frame < 240 {
        // Exit on ASCII 'q' (113), ESC (41), or window close (255)
        if vk3d_key_down(113) == 1 || vk3d_key(41) == 1 || vk3d_key(255) == 1 {
            break;
        }
        vk3d_begin(0x0F172A);
        vk3d_camera(0, 180, 420, angle, 0);
        vk3d_cube(0, 0, 0, 120, 0x38BDF8, 0x0284C7, 0x0369A1);
        if vk3d_present() == 1 {
            break;
        }
        angle = (angle + 15) % 3600;
        frame = frame + 1;
    }

    vk3d_close();
    return 0;
}
JDS

./judeccaFIR build vk_scene.jds --with-stdlib --function main -o vk_scene
ldd ./vk_scene                                    # -> libc.so.6, libm.so.6 only
JUDECCA_VK_DUMP_PPM=/tmp/vk_frame.ppm ./vk_scene  # Headless frame capture or live window
```

### Recipe 2: Calling C / Rust / Go `.so` Libraries via `bindgen` + FFI `f64` / Buffers

Generate dynamic `.jds` wrappers from any C header (including C-ABI `.so` libraries exported from Rust `cdylib` or Go `-buildmode=c-shared`), and pass IEEE-754 `f64` values or bounds-checked buffers at runtime:

```bash
# 1) Auto-generate .jds dynamic FFI bindings from a C header
./judeccaFIR bindgen /usr/include/math.h libm.so.6 -o math_ffi.jds

# 2) Call an f64 C-ABI function and pass an opaque bounds-checked C buffer
cat > ffi_ext.jds <<'JDS'
word u64;

fn main() -> word {
    let libm: word = ffi_open("libm.so.6");
    let fn_cos: word = ffi_sym(libm, "cos");
    let zero_f64: word = ffi_f64_from_milli(0);
    let res_milli: word = ffi_f64_to_milli(ffi_call_f64_1(fn_cos, zero_f64)); // 1000
    ffi_close(libm);

    let buf: word = ffi_buf_alloc(64);
    ffi_buf_write_i64(buf, 0, res_milli);
    let ptr: word = ffi_buf_ptr(buf); // Pass ptr to any C / Rust / Go ffi_call* symbol
    let out: word = ffi_buf_read_i64(buf, 0);
    ffi_buf_free(buf);
    if ptr == 0 { return 1; }
    return out;
}
JDS

./judeccaFIR run ffi_ext.jds --with-stdlib --function main --print-result
# Output: 1000
```

### Recipe 3: Hardened Commercial Binary (Tier 1 Offline / Tier 2 Zero-Key / Tier 3 Enclave)

Combine source binding, offline 2FA build gating, Tier 1 Hardened Poly-VM + MBA v2 (`--fir --shield=max`), 1:1 internal symbol remapping, and a neutral `JNOTE1` license trailer (or step up to Tier 2 `--external-key` / `--fir-lease` or Tier 3 `--fir-enclave` when keys or secret logic must stay off the client):

```bash
# Use a CSPRNG 256-bit key in production (e.g. openssl rand -hex 32)
KEY="$(openssl rand -hex 32)"

# 1) Bind source literals per function with nonlinear SplitMix64
./judeccaFIR forge-bind hello.jds --key-hex "$KEY" -o hello.bound.jds

# 2) Initialize the offline local OTP key file (RFC 6238 TOTP + 10,000-round PIN HMAC-SHA256)
./judeccaFIR forge-2fa-init

# 3) Prepare a symbol dictionary and neutral license notice
printf 'alpha\nbravo\ncharlie\ndelta\n' > words.txt
printf 'License: Commercial; Build: v1.6.0\n' > NOTICE.txt

# 4) Run static low-entropy secret audit (W4001/E4001) & build Tier 1 hardened binary (+ opt-in --anti-step)
./judeccaFIR security-audit hello.jds --json
./judeccaFIR build hello.jds --fir \
  --shield=max \
  --strict-secret-entropy \
  --anti-step \
  --2fa-local \
  --sym-dict words.txt \
  --embed-note-file NOTICE.txt \
  -o app_release

# Optional Tier 2 (zero embedded keys): --external-key --key-out ext.key or --fir-lease (FBN5 Poly-VM PIC + firl-serve V5 + FIR_USER_TOKEN)
# Optional Tier 3 (0 secret bytes in client): --fir-enclave --key-out enc.key (0600 .firsrv server sandbox)
```

### Recipe 4: Hardened WebAssembly Site (Tier 2 WASM Shield V5 + `firl-web-serve` V5 + Strict CSP)

Ship a shielded `.wasm` web bundle (**233 B decoy-only `app.wasm`** with 0 user functions + server-hosted **`FWM5` X25519 `.firwasm`** with `v1.4.16` 128-bit Tardos collusion-resistant watermarking) backed by an origin-pinned `firl-web-serve` V5 behind `/api/lease-proof` (and optional Tier 3 `POST /rpc` for `.firsrv` enclaves) with a strict Content Security Policy without `'unsafe-eval'`:

```bash
KEY="$(openssl rand -hex 32)"

# 1) Emit Tier 2 shielded WASM bundle (233 B decoy app.wasm + server-hosted FWM5 .firwasm, random forge_id if --seed omitted)
./judeccaFIR build examples/web_demo.jjs \
  --target wasm32 \
  --fir-shield \
  --web-out dist_web

# 2) Start the origin-pinned firl-web-serve V5 server (X25519 key exchange, live watermark, /api/lease-proof + POST /rpc)
./judeccaFIR firl-web-serve \
  --bind 127.0.0.1:9444 \
  --key-hex "$KEY" \
  --origin https://app.example.com \
  --ttl 60 \
  --rate-limit 30
```

Configure your reverse proxy serving `dist_web/` with a strict CSP header (no `'unsafe-eval'`; `'wasm-unsafe-eval'` permits WebAssembly compilation only):

```http
Content-Security-Policy: default-src 'self'; script-src 'self' 'wasm-unsafe-eval'; connect-src 'self' https://app.example.com; object-src 'none'; frame-ancestors 'none'; base-uri 'none'
```

## CLI Command Reference (`judeccaFIR 1.6.0`)

| Command | Description |
|---|---|
| `judeccaFIR` / `judeccaFIR wizard` | Auto-launches the interactive terminal wizard on a TTY (KO/EN/JA, `L` to switch); prints `Usage:` cleanly in non-TTY scripts |
| `judeccaFIR gui [--size WxH] [--web [--port N]]` | Launch the built-in Native Compiler Studio (4 tabs, code editor, 5-target build, live 2FA, offline QR/TOTP; `--web` for headless servers; see [Native Studio & Interactive Wizard](Native-Studio-and-Wizard)) |
| `judeccaFIR --help` / `-h` / `help` | Print full CLI usage and exit `0` |
| `judeccaFIR --version` | Print standalone compiler version (`judeccaFIR 1.6.0`, plus non-secret public Forge/Variant fingerprint on `--forge-seed`/`--variant` builds) |
| `judeccaFIR init <dir>` | Scaffold a new `.jds` starter project |
| `judeccaFIR styx <init\|add\|remove\|install\|list\|build\|run\|publish\|search\|serve>` | Zero-dependency package manager with `judecca.toml` / `judecca.lock`, default registry `https://jud.a2side.com`, `v1.6.0` Ed25519 pinning (`--pin-pubkey`, `--pin-sha256`, `--require-pinned-key`, `E5032` TOFU fail-closed), and multi-IP fairness in `styx serve` (alias `pkg`; see [Package Manager](Package-Manager)) |
| `judeccaFIR sig-keygen` / `sig-sign` / `sig-verify` | (`v1.6.0`) Built-in zero-dependency RFC 8032 Ed25519 keygen, artifact signing, and signature verification (`libc.so.6` ONLY; verifies `.sig` release signatures) |
| `judeccaFIR security-audit <file.jds> [--json]` | (`v1.6.0`) Static low-entropy secret detector (`W4001` / `E4001`) flagging `<= 16-bit` secret equality comparisons in Tier 1 offline builds and recommending `>= 64-bit` secrets or Tier 3 `--fir-enclave` |
| `judeccaFIR lsp` | Built-in zero-Rust LSP 3.17 server over JSON-RPC 2.0 stdio (diagnostics `E1001`–`E1005`, `E3001`/`E3002`, hover, definition, completion, `documentSymbol`; see [Tools & IDE](Tools-and-IDE)) |
| `judeccaFIR check <file> [--json]` | Validate syntax & semantics (exact `file:line:col` syntax locations, `E3001` call-site arity checks, `E3002` lexical-scope undefined variable checks, multi-file `import` validation) & emit structured JSON diagnostics for IDEs |
| `judeccaFIR fmt <file> [-w\|--write]` | Canonical `.jds` formatter |
| `judeccaFIR run <file> [--with-stdlib] [--function <name>] [--print-result]` | Compile & execute `.jds`/`.jai`/`.jud`/`.j9` (auto-unseals `.j9`; `v1.6.0` supports `i64`, zero-`libm` `f64`, arrays up to `65,536`, multi-file `import`, >65KB surface, and built-in `bytes_*_u16` without `--with-stdlib`) |
| `judeccaFIR build <file> [--with-stdlib] [--function <name>] [--embed-note <text>\|--embed-note-file <path>] [--sym-dict <file>] [--target ...] -o <out>` | Build native executable (`linux-x86_64`, real `windows-x86_64` PE32+ `.exe` via `x86_64-w64-mingw32-gcc` / `FIR_CC_WINDOWS`, real `aarch64-linux` ELF64 via `aarch64-linux-gnu-gcc` / `FIR_CC_AARCH64`, with optional stdlib runtime, `JNOTE1` metadata note, and 1:1 internal symbol dictionary remapping) |
| `judeccaFIR build <file> --fir [--shield=max\|stealth] [--with-stdlib] [--fir-only <fn1,fn2,...> \| --fir-exclude <fn1,fn2,...>] [--vm-fast] [--wrap-every-op] [--anti-step] [--strict-secret-entropy] [--external-key] [--key-out <path>] [--print-key-unsafe] [--fir-lease <host:port>] [--fir-on-the-fly] [--enc-strings] [--2fa-local\|--2fa-discord] [--target linux-x86_64\|windows-x86_64\|aarch64-linux\|aarch64-macos] [--allow-experimental-stub] -o <out>` | **Tier 1** offline builds compile into **Hardened Poly-VM v4 + MBA v2 + `_fv_owh128`** (per-fn `HMAC-SHA256` keys, raw inline x86-64 syscalls & Win32 `IsDebuggerPresent`/`CheckRemoteDebuggerPresent` + `FNV-1a` on Windows, homomorphic affine stack, `_fv_owh128` one-way constant comparison, super-opcode fusion + branchless fast path, boundary-wrapped homomorphic hot ALU + `--wrap-every-op`, opt-in `--vm-fast` with leaf-helper inlining & call-`#0` sealed cache, selective `--fir-only` / `--fir-exclude`, plus `v1.6.0` `--strict-secret-entropy` (`E4001`) and opt-in `--anti-step` / `FIR_ANTI_STEP=1` monotonic clock check in `_fv_guard_*`). **Tier 2** adds zero-embedded-key `--external-key` (`FIR3` AEAD + `--key-out`) and `--fir-lease` (Watermarked Streaming V5 `FBN5` Poly-VM PIC + 128-bit Tardos fingerprint + revocable `FIR_USER_TOKEN`). `windows-x86_64` and `aarch64-linux` cross-compile real runnable binaries automatically when MinGW-w64 / AArch64 GCC is installed (failing closed with guidance if absent; `--allow-experimental-stub` preserved for stub containers; `aarch64-macos` remains experimental/stub; see [3-Tier Security, Streaming V5 & Enclave](FIR2-Shield-and-Server-Lease)). |
| `judeccaFIR build <file> --fir-enclave [--enclave-export <fn1,fn2>] [--enclave-sign-key-hex <hex>] [--key-out <path>] [--print-key-unsafe] -o <out>` | (`v1.4.7`+, **Tier 3**) Compiles pure secret functions into a `0600` `HMAC-SHA256`-signed `.firsrv` v3 bundle (`FIR_ENCLAVE_FLAG_PUBLIC` export allowlist; auto-generated keys require `--key-out` by default unless `--print-key-unsafe`; legacy v1 removed, unsigned v2 requires `--allow-unsigned-enclave`) hosted on `firl-serve` / `firl-web-serve` (zero-syscall, 1M-instruction fuel-limited sandbox with per-account RPC rate limits & `v1.6.0` adaptive probe lockout `--enclave-probe-limit`) while leaving **0 bytes of secret logic** in the client binary |
| `judeccaFIR build <file.jds\|file.jjs> --target wasm32 [--fir-shield \| --fir-enclave] [-o <out.wasm> \| --web-out <dir>]` | Emit a Zero-LLVM WebAssembly 1.0 `.wasm` binary (~455 B–955 B) or `app.wasm` + `loader.js` + `index.html` bundle; `--fir-shield` (**Tier 2 V5**) ships a **233 B decoy-only `app.wasm`** + server-hosted `FWM5` X25519 `.firwasm` with `v1.4.16` 128-bit Tardos collusion-resistant watermarking (no `session_key` in `/lease` JSON); `--fir-enclave` (**Tier 3**) executes secret functions on `firl-web-serve` `POST /rpc` with 0 secret bytes in browser (see [WebAssembly 1.0 & `.jjs`](WebAssembly-and-JJS)) |
| `judeccaFIR transpile <in> <jud\|j9\|ghost> <out>` | Losslessly convert between syntax tiers |
| `judeccaFIR forge-seal <real> <decoy> <seed64hex> <out.j9> [--standard-domain]` | Seal real source invisibly inside a runnable decoy `.j9` (keyed HMAC-SHA256 nonces as of `v1.4.3`; domain-bound to your forged compiler in `v1.4.12` unless `--standard-domain` is passed) |
| `judeccaFIR forge-unseal <sealed.j9> <seed64hex> <out>` | Unseal `.j9` (real source on owner seed, decoy on any other seed) |
| `judeccaFIR forge-bind` / `forge-unbind` | (`v1.3.0`) Per-function, per-literal nonlinear `SplitMix64` source binding and restoration |
| `judeccaFIR forge-2fa-init` | (`v1.3.0`) Initialize offline local OTP key file (RFC 6238 TOTP + 10,000-round PIN HMAC-SHA256; `v1.4.11` PIN v3 enforces ≥8 chars, Unicode NFKC + Cyrillic/Greek confusable normalization, invisible `Cf`/control/whitespace-padding rejection, expanded date detection including month names, Korean/CJK dates, 2-digit years & `2kYY`, QWERTY/Dvorak/Korean Dubeolsik Jamo keyboard walks, reversed+leet detection, effective entropy floor `≥ 40` bits, full unlock enforcement unless `JUDECCA_2FA_ALLOW_LEGACY_PIN=1`, and `0 / 10,000` false rejections on random strong 8-char PINs; pair with `--2fa-local` or Discord `--2fa-discord`) |
| `judeccaFIR poly-vm <seed-hex>` | (`v1.3.0`) Generate a 46-opcode Fisher-Yates polymorphic VM permutation from `<seed-hex>` |
| `judeccaFIR bindgen <header.h> <libname> [-o out.jds]` | (`v1.3.0`) Automatically generate `.jds` dynamic FFI bindings from a C header file (see [Dynamic FFI, OpenGL 3D & Vulkan](FFI-OpenGL-and-Vulkan)) |
| `judeccaFIR firl-keygen` | (`v1.4.7`) Generate an X25519 (RFC 7748) server keypair for `firl-serve` |
| `judeccaFIR firl-trace-watermark --dump <file> --key-hex <hex> --user-tokens-file <path>` | (`v1.4.11` / Tardos `v1.4.16`) Extract embedded customer watermark or 128-bit Tardos collusion-resistant fingerprint from a leaked native RAM dump or leaked `.wasm` and attribute single leakers and 2-user colluders via integer Z-score (`Z >= +3.80σ`, zero `libm`, zero false accusations) |
| `judeccaFIR firl-serve --bind <addr:port> ... [--user-tokens-file <path>] [--allow-unbound-tokens] [--allow-static-key-lease] [--enclave-sign-key-hex <hex>] [--allow-unsigned-enclave] [--allow-fn <id>] [--enclave-probe-limit <N>] [--max-requests N]` | Start the **Watermarked Streaming V5 & Enclave** TCP server (`FBN5` Poly-VM v4 PIC `.firbin` streaming over ephemeral X25519 + HKDF-SHA256 + AEAD with `v1.4.16` 128-bit Tardos dual-opcode collusion-resistant fingerprinting, per-`bin_id` token ACLs `<user>:<token>@<bin_id>` / `@*`, Tier 3 signed `.firsrv` v3 enclave sandbox RPC with `--allow-fn`, per-token RPC rate limits, and `v1.6.0` adaptive probe lockout `--enclave-probe-limit N` (default `32`/60s, `ERR_PROBE_LOCKOUT`); non-blocking `poll()` loop with idle timeouts) |
| `judeccaFIR firl-web-serve --bind <addr:port> ... --origin <origin> [--proof-secret <secret>] [--enclave-sign-key-hex <hex>] [--allow-unsigned-enclave] [--enclave-probe-limit <N>] [--ttl <sec>] [--rate-limit <n>]` | Start the browser-facing **Streaming V5 & Enclave** server (`FWM5` `.firwasm` ephemeral X25519 key exchange with no `session_key` in `/lease` JSON and `v1.4.16` 128 live Tardos secret-pair fingerprint sites, `"JUDECCA-WEB-LEASE-V3\0"`, Tier 3 signed `.firsrv` v3 `POST /rpc` `"JUDECCA-WEB-RPC-V3\0"` with per-`user_id` RPC rate limits & `v1.6.0` adaptive probe lockout `--enclave-probe-limit N` (default `32`/60s, HTTP `429`), keyed **HMAC-SHA256** proof verification, OS CSPRNG IP-bound nonces, HTTP/FIRL smuggling rejection, constant-time `fir_ct_eq`, 5s Slowloris deadline, per-IP HTTP 429 rate limiting) |
| `judeccaFIR variant-init <out.jvar> [--name ...] [--ext ...] [--dialect auto\|none] [--topology 0..3\|auto] [--hash 0..2\|auto] [--bc-framing 0..3\|auto] [--wrap-steps 4..8] [--mix-rounds 2..8]` | (`v1.5.0`) Create a private `0600` declarative `.jvar` Variant Forge blueprint (zero shell / zero C injection; see [Judecca Variant Forge](Variant-Forge)) |
| `judeccaFIR spawn-variant --variant <file.jvar> --name <lang> --ext <.ext> [--dialect auto\|none] --out-dir <dir>` | (`v1.5.0`) Mode B: spawn a standalone `B1 == B2` self-hosted derivative compiler (`libc.so.6` only), detached `src/` tree, starter sample, and comment/string-aware bidirectional `migrate` subcommand (`strict_dialect = 1` default, `--compat-jds` opt-in) |
| `judeccaFIR selfc build-standalone <out> [--self-dir <dir>] [--driver-c <file>] [--variant <file.jvar>] [--forge-seed <64-hex\|auto>] [--key-out <path>] [--print-key-unsafe]` | Rebuild `judeccaFIR` itself from `compiler-self/*.jud` with 0% Rust (`B1 == B2`); with `--variant` (`v1.5.0` Mode A) or `--forge-seed`, bake a structurally unique private compiler profile (see [Variant Forge](Variant-Forge) and [Personal Forge](Personal-Forge)) |
