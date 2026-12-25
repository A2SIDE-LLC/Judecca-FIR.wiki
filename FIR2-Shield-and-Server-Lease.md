[日本語](FIR2-Shield-and-Server-Lease-ja) · **English** · [한국어](FIR2-Shield-and-Server-Lease-ko)

# 3-Tier Security Architecture, Streaming V5, Remote Enclave & Variant Forge (`v1.6.0`)

`--fir` compiles JUDECCA programs into protected native executables for **Linux x86-64 (ELF64)**, real runnable **Windows x86-64 (PE32+ `.exe`)** via `x86_64-w64-mingw32-gcc` (or `FIR_CC_WINDOWS`, including `--fir --shield=max` with Win32 `IsDebuggerPresent` / `CheckRemoteDebuggerPresent` + `FNV-1a` integrity in `v1.6.0`), and real runnable **AArch64 Linux (ELF64)** via `aarch64-linux-gnu-gcc` (or `FIR_CC_AARCH64`), plus `--target wasm32 --fir-shield` for WebAssembly. If the target cross-compiler is absent, `windows-x86_64` and `aarch64-linux` fail closed with installation guidance (`--allow-experimental-stub` is preserved when you explicitly want a stub container). **Apple Silicon macOS (`aarch64-macos`)** remains an experimental/stub container emitter requiring `--allow-experimental-stub`. The compiler core uses **0% Rust and 0 LLVM**; native `--fir` builds lower code to temporary C (`0600`) and compile it using `cc` (or the target cross-compiler) with `-fno-ident -Wl,--build-id=none` (as of `v1.4.3`).

## 3 Honest Security Tiers & Variant Forge (`v1.6.0`)

In **`v1.4.7`**, Judecca FIR replaces the legacy self-keyed `FIR2` whole-blob plain-x86 wrapper for offline Linux builds with **three explicit security tiers** — each documented with its exact cryptographic mechanism and honest boundary:

```mermaid
flowchart TD
    SRC["Source (.jds / .jjs / .j9) + forge-bind"] --> GATE["2FA Gate (--2fa-local TOTP+PIN v3 / --2fa-discord / Studio 03 2FA)"]
    GATE --> T1["Tier 1: Offline Hardened<br/>--fir / --shield=max / --with-stdlib --fir<br/>64-Slot Poly-VM v4 + MBA v2 (Raw Syscalls · Homomorphic Affine Stack)"]
    GATE --> T2["Tier 2: Zero Embedded Keys & Watermarked Streaming V5<br/>--external-key (FIR3 + --key-out) · --fir-lease (FBN5 Poly-VM PIC)<br/>WASM --fir-shield (233 B Decoy + FWM5 X25519 + Live Watermark)"]
    GATE --> T3["Tier 3: Server-Side Remote Enclave<br/>Native --fir-enclave & WASM --target wasm32 --fir-enclave<br/>0600 .firsrv Sandbox + Per-Account Rate Limits (0 Secret Bytes in Client)"]
```

| Tier | Mode / Flags | Key & Code Placement | Honest Boundary |
|---|---|---|---|
| **Tier 1 — Offline Hardened** | `--fir`, `--fir --shield=max`, `--with-stdlib --fir`, `--fir-only` / `--fir-exclude`, `--vm-fast`, `--wrap-every-op`, `v1.6.0` `--anti-step` (`FIR_ANTI_STEP=1`), `security-audit` / `--strict-secret-entropy` (+ optional `--forge-seed` or `--variant` `.jvar` private compiler) | Self-contained offline binary with per-function `HMAC-SHA256` keys inside Poly-VM v4 + MBA v2 + `_fv_owh128` one-way constant comparison + arithmetic & control super-opcode fusion + verified branchless binary fast path + opt-in `--anti-step` monotonic clock check in `_fv_guard_*` (with **Variant Forge (`.jvar`)**, private VM dispatch topology `T0`–`T3`, 4..8-step `wrap_chain` boundary-wrapped by default in `v1.5.1` to eliminate the ~2.5× Variant loop penalty with `--wrap-every-op` opt-in, 3 hash families `H0`–`H2` + 2..8 `mix_chain` rounds, 4 bytecode framings, custom wire/container magics + `hdr_perm` `0..5` & `0` `Judecca`/`FIR` strings; or `--forge-seed` 4-stage `WRAP`/`UNWRAP` & `synth=W4H128`) | **Variant Forge eliminates the open-source "free blueprint" weakness**, raising open-source builds up to **closed-source blind-reversing parity**; high-entropy 64-bit constant comparisons resist algebraic and SMT inversion even from decompiled C (`2^64` brute-force required, `2^-128` collision probability, `0%` loop/recursion slowdown); `security-audit` / `--strict-secret-entropy` catch `<= 16-bit` secret mistakes (`W4001`/`E4001`) and opt-in `--anti-step` detects single-stepping / heavy emulation slowdowns (`> 250 ms`). **Honest limit:** `--anti-step` and `security-audit` harden against dynamic stepping and low-entropy mistakes without breaking local-RAM physics or tiny-domain offline brute-force math; opt-in `--vm-fast` retains a sealed pre-decoded table in Tier 1 RAM across calls (Tier 2 PIC wipes its stack-local frame on return), and functions excluded via `--fir-only`/`--fir-exclude` run as ordinary native machine code — use Tier 2 Tardos watermarking for leak attribution and Tier 3 `--fir-enclave` when secret logic must never enter client RAM. |
| **Tier 2 — External-Key & Watermarked Ephemeral Streaming V5** | `--fir --external-key` (`--key-out` required by default), `--fir --fir-lease` (`FBN5` Poly-VM v4 PIC `.firbin`) + `firl-serve` V5, WASM `--fir-shield` (`FWM5` X25519 `.firwasm`) + `firl-web-serve` V5, `firl-trace-watermark` | **0 decryption key bytes** in client/browser (`233 B` decoy `app.wasm`); static **`K_bin` never leaves the server**, WASM `session_key` is derived via ephemeral X25519 (never in `/lease` JSON), and every stream carries a **128-bit Tardos collusion-resistant fingerprint** | Stops offline static extraction and supports instant per-user revocation (`--user-tokens-file`). Local RAM execution can still be dumped by a determined *authorized* user with custom kernel/`ptrace`/browser tooling; 128-bit Tardos watermarking attributes single leakers and 2-user colluders via integer Z-score (`Z >= +3.80σ`, zero `libm`, zero false accusations across innocent users) and Poly-VM v4 raises reversing cost after a dump. |
| **Tier 3 — Server-Side Remote Enclave** | `--fir-enclave` (native & `--target wasm32 --fir-enclave`), `--enclave-export`, `--enclave-sign-key-hex`, `--key-out` (required by default for auto-generated keys), `firl-serve` (`--allow-fn`, `v1.6.0` `--enclave-probe-limit`), `firl-web-serve` `POST /rpc`, `0600` signed `.firsrv` v3 | **0 bytes of secret functions** in client; only `FIR_ENCLAVE_FLAG_PUBLIC` entrypoints run on the server in a zero-syscall, 1M-instruction fuel-limited sandbox with **per-token / per-`user_id` RPC rate limits, rapid enumeration anomaly alerts & `v1.6.0` adaptive probe lockout (`--enclave-probe-limit N`, default `32`/60s)** | Even an authorized user running `gdb` on the client cannot dump the secret logic, and revoking `FIR_USER_TOKEN` halts execution immediately. Adaptive probe lockout hardens against unique-argument oracle scraping (`ERR_PROBE_LOCKOUT` / HTTP `429`) without penalizing normal repeated calls. *Honest caveat:* functions with a tiny input domain (e.g., a single `u8` argument) remain mathematically small — design enclave interfaces around wide inputs/context and rate limits. |

### Tier 1 — Offline Hardened (`--fir` / `--fir --shield=max` / `--with-stdlib --fir`)
For offline Linux builds, `v1.4.7` replaces the legacy self-keyed `FIR2` plain-x86 wrapper with **Hardened Polymorphic VM + MBA v2**:
1. **Per-Function Independent Keys**: Each function derives its own key using `HMAC-SHA256(seed, src_hash || fn_id)` with **no global `_fv_m` or `vm_seed`**.
2. **64-Slot Computed-Goto Runners**: **`~4.2×` faster than `v1.4.3`** (`5.7×` vs `24×` overhead on a 20M mod-LCG loop).
3. **Dual MBA Aliases & Affine Stack Encoding**: Applies dual Mixed Boolean-Arithmetic aliases and affine stack encoding to conceal arithmetic and stack operations.
4. **`FPVM_STR` & `FPVM_HOSTCALL`**: Encrypts strings and routes stdlib hostcalls directly through the VM — compiling **7/7 functions of `examples/galaga.jds`** inside the VM.
5. **Poly-VM v4 Hardening, One-Way Constant Comparison & Fusion (`v1.4.10`–`v1.4.16`)**: Eliminates the writable `_db` plaintext stack buffer via **loop-aware encrypted `.rodata` stream decryption** (fast `~4–6×` cached keystream for loop functions; `!has_loop` straight-line/recursive functions decrypt on the fly without per-call 264 B `_kp` rebuild/scrub or unused `_lrem` stack frame), applies **true one-way 128-bit Custom-IV SHA-256 constant comparison (`_fv_owh128`, `v1.4.16`)** replacing `v1.4.15`'s step-by-step invertible 6-round bijection with a 64-round Davies-Meyer Custom-IV SHA-256 one-way hash (128-bit digest, per-site salt, masked round constants & `--forge-seed`-synthesized custom IVs — zero standard SHA-256 signatures; active on both official and forged builds, Tier 1 and Tier 2 PIC) so high-entropy 64-bit constants cannot be inverted algebraically or via SMT solvers even from decompiled C (`2^64` brute-force required, `2^-128` collision probability, `0%` slowdown on loop/recursion benchmarks), performs **super-opcode fusion (`v1.4.15`)** for hot patterns (`loc = loc + 1`, `loc +/- CONST`, `if loc <= CONST`, `while loc_a < loc_b`) inside the 64-slot randomized ISA (Tier 1 and Tier 2 PIC, cutting VM dispatch overhead while varying operand layouts per `--forge-seed`), executes **self-recursive functions up to depth `64` directly inside the VM** via an internal homomorphically encoded call frame stack (`_fr_pc`, `_fr_loc`, `_fr_lp`, `v1.4.14`) that eliminates C-ABI call/re-entry overhead, per-call key reconstruction, and plaintext argument/return decoding across recursive boundaries (keeping recursive arguments and intermediate return values in homomorphic `E(v)` form end-to-end, running in-VM `_fv_guard_*` every `16,384` internal calls to poison both `g_fir_ok_seal` and active `_A`/`_B`, scrubbing frames on exit, and falling back seamlessly to the C call stack at depth `>= 64`), uses **raw inline x86-64 syscalls** (immune to `LD_PRELOAD` libc hooks on `syscall`/`getenv`/`prctl`/`setrlimit`), applies **homomorphic affine stack encoding** `E(v) = (v * A + B) mod 2^64`, enforces offset-bound non-linear immediates + `_ret_ok` sentinel guard, and checks non-zero intact seal `g_fir_ok_seal` + out-of-line cold guard (`_fv_guard_*`) running raw-syscall `TracerPid` + `FNV-1a-64` bytecode integrity verification unconditionally on call `#0` and sampled every `4,096` calls thereafter (permanently poisoning `g_fir_ok_seal` on detection) alongside silent anti-debug taint corruption.
6. **Procedural Pipeline Synthesis (`--forge-seed`) & Variant Forge (`.jvar`)**: Forging your own private compiler (`judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed <64-hex|auto> [--key-out <path>]`) synthesizes a compile-time structural profile into `my_judeccaFIR` while still verifying `B1 == B2` fixed-point reproducibility for your seed (4-stage `WRAP`/`UNWRAP` wrappers, `_fv_owh128` custom IVs & masked round constants `synth=W4H128`, seed-varied super-opcode layouts, stream/MBA/seal/anti-debug/WASM families, and `.j9` domain binding). For full structural and wire-format independence, **Variant Forge (`v1.5.0`+)** (`variant-init`, Mode A `--variant my_secret.jvar`, Mode B `spawn-variant`) additionally customizes the **4 VM dispatch topologies (`T0`–`T3`)**, **4..8-step encoding algebra (`wrap_chain`)**, **3 one-way hash families (`H0` SHA-256 / `H1` BLAKE2s-256 / `H2` ChaCha/ARX) + 2..8 custom `.jvar` mix rounds (`mix_chain`)** with zero standard crypto constants, **4 bytecode framing modes**, **custom wire/container magics + `hdr_perm` `0..5`** (`0` `Judecca`/`FIR` strings in variant output binaries), and optional private language dialect keywords — raising open-source up to closed-source blind-reversing parity. Treat `my_judeccaFIR` and any `--variant` compiler as **private build tools** (do not publish them). See [Judecca Variant Forge](Variant-Forge) and [Personal Forge (FIRF1)](Personal-Forge).
7. **`v1.5.1`–`v1.5.2` Performance Engine & Selective Function Virtualization**:
   - **Boundary-Wrapped Homomorphic Hot ALU (default ON) + `--wrap-every-op` (opt-in paranoia)**: Keeps Variant Forge's 4..8-stage `wrap_chain` on bytecode constants, entry/return ABI, compare operands, and cross-call boundaries while hot stack/local ALU stays in homomorphic affine `E(v) = A*v + B` (**zero plaintext in `_st[]`/`_loc[]`**), eliminating the ~2.5× Variant loop penalty. Pass `--wrap-every-op` to restore per-ALU wrapping when explicitly desired.
   - **Ephemeral Pre-Decoded Direct-Threaded VM (`--vm-fast` / `FIR_VM_FAST=1`) + `v1.5.2` Shielded Leaf-Helper Inlining & Sealed Key-Schedule Cache**: Decodes loop/recursive function bytecode once on top-level entry into a stack-local table with encrypted `E(c)` immediates and masked handler dispatch, wiped with `memzero` on return, while preserving `_fv_owh128` and cold direct-syscall `_fv_guard_*`. In **`v1.5.2`**, `--vm-fast` automatically fuses small pure shielded helper functions into shielded callers inside encrypted Poly-VM bytecode and caches sealed per-function affine keys on call `#0`, dramatically accelerating helper-heavy workloads (like fixed-point Mandelbrot) under full `--fir --vm-fast` without excluding functions or weakening protection. *(Honest trade-off: while constants remain encrypted `E(c)`, inlined helpers remain inside encrypted Poly-VM bytecode, and handler pointers remain XOR-masked and coupled to `g_fir_ok_seal`, Tier 1 `--vm-fast` retains that sealed pre-decoded table in process RAM across calls (Tier 2 PIC wipes its stack-local frame on return).)*
   - **Arithmetic Super-Opcode Fusion (`MUL_IMM`, `ADD_IMM_S`, `MOD_IMM`) & Verified Branchless Binary Fast Path (always ON)**: Cuts arithmetic loop dispatch count with **zero security loss**.
   - **Selective Function Virtualization (`--fir-only <fn1,fn2,...>` & `--fir-exclude <fn1,fn2,...>`)**: Runs hot compute/render loops at raw native C speed while wrapping only selected secret/license/anti-cheat functions in full Poly-VM + Variant Forge inside the same binary, with **strict typo rejection** (errors if a listed function does not exist) and **non-empty shield enforcement**. *(Honest trade-off: excluded functions compile as ordinary native machine code — exclude only non-secret hot loops.)*
   - **`.jds` Surface Language Completeness under `--fir` (`v1.5.2`–`v1.6.0`)**: `runtime/fir_surface_desugar.c` lowers first-class signed `i64` & zero-`libm` IEEE-754 `f64`, `struct`/`impl` methods via zero-overhead SROA, `enum` (`S::B` & `S.B`) + `match`, stack scalar-expanded fixed arrays (`N <= 64`) + automatic large bounds-checked buffers (`N > 64`, up to `65,536`, without `--with-stdlib`) + built-in `bytes_*_u16`, multi-file relative `import` & >65KB chunked normalization, true short-circuit `&&`/`||`, `assert(cond)`, and type-aware `print(...)` across both native and `--fir`/`--vm-fast`/Variant Forge builds.
8. **`v1.6.0` Boundary Hardening Tools (`security-audit`, `--strict-secret-entropy`, `--anti-step`)**:
   - **Static Low-Entropy Secret Detector (`judeccaFIR security-audit <file.jds> [--json]` & `--strict-secret-entropy`)**: Detects `<= 16-bit` secret equality comparisons in Tier 1 offline builds (`W4001` warning, or `E4001` build failure under `--strict-secret-entropy`) and recommends `>= 64-bit` secrets or Tier 3 `--fir-enclave`.
   - **Opt-In Timing-Anomaly Anti-Step Guard (`--anti-step` / `FIR_ANTI_STEP=1`)**: Runs a monotonic clock check inside out-of-line cold `_fv_guard_*` (direct Linux syscall `228` `clock_gettime` / Win32 `QueryPerformanceCounter`) detecting single-stepping or heavy emulation slowdowns (`> 250 ms`) and silently poisoning `g_fir_ok_seal`.
   - *Honest boundary:* `--anti-step` and `security-audit` harden against dynamic stepping and accidental low-entropy mistakes without claiming to break local-RAM physics or tiny-domain offline brute-force math.

> **Honest threat model (Tier 1):** High-entropy 64-bit constant comparisons under `_fv_owh128` cannot be inverted algebraically or via SMT solvers even from decompiled C (`2^64` brute-force required, `2^-128` collision probability), while tiny 8-bit inputs such as `u8 == 173` remain brute-forceable over 256 values by information theory, Tier 1 `--vm-fast` keeps a masked/sealed pre-decoded table in process RAM across calls (Tier 2 PIC wipes its stack-local table on return), excluded functions under `--fir-only`/`--fir-exclude` run as standard native code, and offline self-contained binaries remain fundamentally reversible with sufficient time/compute — use Tier 2 V5 and Tier 3 (`--fir-enclave`) when secret logic must never enter client RAM.

## Building Cross-Platform Executables (`judeccaFIR 1.6.0`)

| Target | Alias | Output Format | Status |
|---|---|---|---|
| `linux-x86_64` (default) | — | Linux x86-64 ELF64 | Runtime-verified |
| `windows-x86_64` | — | Windows x86-64 PE32+ (`.exe`) | **Real runnable binary (`v1.6.0`)** via `x86_64-w64-mingw32-gcc` (`FIR_CC_WINDOWS`), incl. `--fir --shield=max` Win32 `IsDebuggerPresent`/`CheckRemoteDebuggerPresent` + `FNV-1a` (`--allow-experimental-stub` preserved for stub containers) |
| `aarch64-linux` | `linux-arm64` | AArch64 Linux ELF64 | **Real runnable binary (`v1.6.0`)** via `aarch64-linux-gnu-gcc` (`FIR_CC_AARCH64`; fails closed with guidance if absent; `--allow-experimental-stub` preserved for stub containers) |
| `aarch64-macos` | `macos-arm64` | Apple Silicon ARM64 Mach-O 64-bit | Experimental / stub (requires `--allow-experimental-stub`) |

### Linux x86-64 ELF64
```bash
./judeccaFIR build app.jds --fir --anti-step -o app_linux
./app_linux
```

### Real Runnable Windows PE32+ `.exe` (`v1.6.0` — MinGW-w64)
```bash
# Automatically invokes x86_64-w64-mingw32-gcc (or FIR_CC_WINDOWS); fails closed with guidance if absent
# --fir --shield=max includes Win32 IsDebuggerPresent/CheckRemoteDebuggerPresent + FNV-1a integrity (plus Win32 QPC under --anti-step)
./judeccaFIR build app.jds --fir --shield=max --target windows-x86_64 -o app.exe
file app.exe
# Optional stub container fallback without MinGW-w64:
./judeccaFIR build app.jds --fir --target windows-x86_64 --allow-experimental-stub -o app_stub.exe
```

### Real Runnable AArch64 Linux ELF64 (`v1.6.0` — `--target aarch64-linux` / `linux-arm64`)
```bash
# Automatically invokes aarch64-linux-gnu-gcc (or FIR_CC_AARCH64); fails closed with guidance if absent
./judeccaFIR build app.jds --fir --target aarch64-linux -o app_arm64_linux
# Alias: --target linux-arm64
file app_arm64_linux
# Optional stub container fallback without AArch64 GCC:
./judeccaFIR build app.jds --fir --target aarch64-linux --allow-experimental-stub -o app_arm64_stub
```

### Apple Silicon ARM64 Mach-O 64-bit (`--target aarch64-macos` / `macos-arm64`)
```bash
./judeccaFIR build app.jds --fir --target aarch64-macos --allow-experimental-stub -o app_arm64_macos
# Alias: --target macos-arm64
file app_arm64_macos
# app_arm64_macos: Mach-O 64-bit arm64 executable
```

## Tier 2 — External-Key (`FIR3` AEAD) & Watermarked Ephemeral Streaming V5 (`K_bin` & `session_key` Protected)

Tier 2 guarantees **zero decryption key bytes inside the client binary or browser files**.

### Native External-Key Mode (`--fir --external-key`, `FIR3` AEAD)
Encrypts the binary payload with **`FIR3` AEAD** (`SHA-256 CTR` + Encrypt-then-MAC `HMAC-SHA256`), and outputs/expects the derived per-binary `FIR_EXEC_KEY` = `K_ext = HMAC-SHA256(key, "JUDECCA-EXT-KEY-V3\0" || bin_id)` (never the master key itself; domain-separated from `--fir-lease`'s `"JUDECCA-BIN-KEY-V3\0"`). As of `v1.4.11`, **`--key-out <path>` (`0600`) is required by default** (refusing to print secrets to `stderr` unless `--print-key-unsafe` is explicitly passed):

```bash
./judeccaFIR build app.jds --fir --external-key --key-out app_ext.key -o app_ext
FIR_EXEC_KEY="$(cat app_ext.key)" ./app_ext
```

### Native Watermarked Streaming V5 (`firl-keygen` + `firl-serve` V5 + `--fir-lease` + `firl-trace-watermark`)
`v1.4.11` upgrades Ephemeral Server Streaming V4 (`v1.4.10`) to **Watermarked Streaming V5** in pure C11, and **`v1.4.16`** upgrades its watermarking to **128-bit Tardos collusion-resistant fingerprinting**: `--fir-lease` emits a server-hosted signed `.firbin` bundle (`FBN5`) whose streamed payload is a freestanding PIC **Poly-VM v4** binary (no longer plaintext x86-64; carrying `_fv_owh128` one-way constant comparison and super-opcode fusion), executed by a **raw inline-syscall runner** (`mmap`/`mprotect`/`munmap` + anti-debug) over ephemeral X25519 (`op=0x03`, `F4` framing; **static `K_bin` never leaves the server**, and legacy static key lease `op=0x01` is disabled by default unless `--allow-static-key-lease` is passed). `firl-serve` embeds **128 binary Tardos fingerprint sites** inside encrypted Poly-VM bytecode via indistinguishable dual-opcode variants (`ADD`/`ADD_B`, `XOR`/`XOR_B`, `SUB`/`SUB_B`) alongside live `wm_bc_mask` re-masking: even when two colluding customers (Alice + Bob) diff their copies and wipe/scramble every differing byte while preserving execution, the ~64 identical positions survive intact and `firl-trace-watermark` attributes both colluders via integer Z-score (`Z >= +3.80σ`, zero `libm`, zero false accusations across innocent users):
- **Ephemeral X25519 (RFC 7748) + HKDF-SHA256 (RFC 5869) + AEAD** over TCP — eliminates static `AK`/`MK` inside the binary, eliminates plaintext `CHALLENGE`/`LEASE`, and blocks `FIR_LEASE` replay.
- **Revocable Per-`bin_id` Tokens (`FIR_USER_TOKEN` + `--user-tokens-file`, ACL Binding in `v1.4.8`)**: Every execution authenticates with a per-user `FIR_USER_TOKEN`; removing a token from `--user-tokens-file` revokes access immediately. As of `v1.4.8`, `firl-serve` requires tokens bound to specific `bin_id`(s) (`<user>:<token>@<bin_id>`, explicit `@*` wildcard, or `--allow-unbound-tokens`), preventing a token for app A from leasing or invoking app B.
- **Per-Binary Key Isolation**: Derives unique per-binary keys `K_bin = HMAC-SHA256(master_key, "JUDECCA-BIN-KEY-V3\0" || bin_id)` so compromising binary L1 reveals zero information about binary L2.
- **X25519 Keypair Generator (`firl-keygen`) & Forensic Leak Tracing (`firl-trace-watermark`)**: Generate X25519 server keypairs with `firl-keygen`, and run `firl-trace-watermark` on a leaked native RAM dump to extract the customer watermark and pinpoint the exact leaking customer token for immediate revocation.
- **Non-blocking Concurrency**: Retains the `poll()` loop with idle timeouts (`v1.4.4`) and permanent removal of `--allow-legacy-lease` (`v1.4.5`, exit code `2`).

```bash
# Step 1: Generate X25519 server keypair (see ./judeccaFIR --help for full firl-serve V5 options)
./judeccaFIR firl-keygen

# Step 2: Start firl-serve V5 with --lease-bundle app_leased.firbin --user-tokens-file tokens.txt
# Step 3: Build a Streaming V5 executable and run with FIR_USER_TOKEN
./judeccaFIR build app.jds --fir --fir-lease 127.0.0.1:9443 -o app_leased
FIR_USER_TOKEN="<user-token>" ./app_leased; echo "server ON exit=$?"
# Offline server or missing/revoked FIR_USER_TOKEN -> fails closed (exit=5)

# Step 4: Trace a leaked native RAM dump back to the leaking customer token
./judeccaFIR firl-trace-watermark --dump leaked_ram.bin --key-hex "$KEY" --user-tokens-file tokens.txt
```

### WASM Shield V5 (`--target wasm32 --fir-shield` + `firl-web-serve` V5)
- Ships a **233 B decoy-only `app.wasm`** with **zero user functions or code in `app.wasm`** — re-exporting `main` or patching 1 byte of `global 0` is impossible.
- As of `v1.4.11`, emits a server-hosted signed `.firwasm` bundle (`FWM5`, no static `payload.enc` in public webroot) with **split/obfuscated WASM constants**. `loader.js` and `firl-web-serve` perform **ephemeral X25519 key exchange** (`session_key` is NEVER sent in the HTTP `/lease` JSON response — saved HAR/proxy logs cannot decrypt offline; `Cache-Control: no-store`; `/lease` proof domain `"JUDECCA-WEB-LEASE-V3\0"` remains separate from `POST /rpc`'s `"JUDECCA-WEB-RPC-V3\0"`).
- `firl-web-serve` embeds **128 live Tardos secret-pair fingerprint sites** (`v1.4.16`, upgrading `v1.4.11`'s per-user live 10-byte SLEB128 watermark) into the `.wasm` in server RAM, traceable via `firl-trace-watermark` to attribute both single leakers and 2-user colluders (even after diffing and wiping/scrambling differing bytes) via integer Z-score (`Z >= +3.80σ`, zero `libm`, zero false accusations across innocent users).
- Generates a random `/dev/urandom` `forge_id` when `--seed` is omitted.
- Retains keyed **HMAC-SHA256** `/lease` proof verification (`FIRL_PROOF_SECRET` / `--proof-secret` / ephemeral CSPRNG), OS CSPRNG IP-bound nonces, HTTP/FIRL smuggling rejection, constant-time `fir_ct_eq`, per-IP rate limiting (HTTP `429`; ignores spoofed `X-Forwarded-For` / `CF-Connecting-IP` unless loopback proxy trust is enabled), and a 5-second Slowloris deadline.

```bash
./judeccaFIR build examples/web_demo.jjs --target wasm32 --fir-shield --web-out dist_web
./judeccaFIR firl-trace-watermark --dump leaked.wasm --key-hex "$KEY" --user-tokens-file users.txt
```

> **`v1.4.5` `--web-out` `loader.js` note**: Legacy `proofMix` has been removed. `loader.js` fetches signed proofs (or proxied leases) from `/api/lease-proof` (override via `window.__JUDECCA_LEASE_PROOF_URL__`, using `credentials: 'include'`). Keep `FIRL_PROOF_SECRET` strictly on the authenticated backend and **never** embed it in browser JS.
>
> **`v1.4.6`–`v1.6.0` `lease_proxy_example.py` note**: Emitted whenever `--fir-lease` is configured (including `--fir-shield` builds). It defaults to `127.0.0.1:19460`, refuses to start without required credentials, verifies Bearer/cookie auth in constant time (`401` otherwise), requires a matching `Origin` header (`403` when missing or mismatched) plus explicit per-user `bin_id` binding (`SESSION_TOKENS` or `SESSION_TOKEN` + `ALLOWED_BIN_IDS`) as of `v1.4.8`, runs on `ThreadingHTTPServer` as of `v1.4.9`, and enforces a strict `3.0 s` total-request wall-clock deadline (defeating distributed slow-drip exhaustion), `MAX_PER_IP = 4`, and per-token `:lease` / `:rpc` scope separation. Do **not** serve it from a public webroot.
>
> **Honest caveat (Tier 2):** Local RAM execution can still be dumped by a determined *authorized* user with custom kernel/`ptrace`/browser tooling. 128-bit Tardos watermarking provides collusion-resistant leak attribution (`firl-trace-watermark` attributes single leakers and 2-user colluders via `Z >= +3.80σ`) and Poly-VM v4 raises reversing cost after a dump; use **Tier 3** (`--fir-enclave`, native or WASM) when secret logic must never enter client RAM.

### Native Volatile Wipe (`--fir-on-the-fly`)
Wipes decoded runtime buffers with volatile zero-wipe (`fir_secure_zero`) after execution:
```bash
./judeccaFIR build app.jds --fir --fir-on-the-fly -o app_otf
```

## Tier 3 — Server-Side Remote Enclave (`--fir-enclave` & `firl-web-serve` `POST /rpc`)

When secret logic must **never enter client RAM** even for authorized users:
- **`--fir-enclave`** compiles pure secret functions into a **`0600` `HMAC-SHA256`-signed `.firsrv` v3 bytecode bundle** (`--enclave-sign-key-hex` / `FIRL_ENCLAVE_KEY_HEX`; auto-generated keys require `--key-out <path>` (`0600`) by default unless `--print-key-unsafe` is passed; legacy v1 is unconditionally rejected and unsigned v2 is rejected by default unless `--allow-unsigned-enclave` is passed) hosted on `firl-serve` (native X25519-authenticated RPC) or `firl-web-serve` (**`POST /rpc`** with `"JUDECCA-WEB-RPC-V3\0"` session-HMAC authentication), enforcing **per-token / per-`user_id` RPC rate limits + rapid enumeration anomaly alerts** in addition to IP limits (`v1.4.11`).
- **Function Export Allowlist (`v1.4.8`–`v1.4.9`)**: `.firsrv` v2/v3 records `FIR_ENCLAVE_FLAG_PUBLIC`; by default only top-level entrypoints (`main` or client-called boundaries) are externally callable (`--enclave-export <fn1,fn2>` to customize at build time; `--allow-fn <id>` is a narrowing server-side allowlist intersected with `FIR_ENCLAVE_FLAG_PUBLIC` public exports — it never widens private functions).
- **Adaptive Probe Lockout (`--enclave-probe-limit N`, default `32`/60s, `v1.6.0`)**: Detects unique-argument enumeration sweeps (e.g., 8-bit `0..255` oracle scraping) and applies progressive temporary lockout (`ERR_PROBE_LOCKOUT` on TCP / HTTP `429` on Web `POST /rpc`) without penalizing normal repeated calls.
- The server executes `.firsrv` functions inside a **zero-syscall, 1M-instruction fuel-limited sandbox** (as of `v1.4.9`, **all** `.jds` `while` loops without `max <N>` — both `word u8` and `word u64` — lower with a `1,000,000,000` bound + early `:break;`, so enclave/VM/native loops run accurately past 255 iterations and hit the 1M-step fuel limit cleanly on runaway loops instead of silently returning iteration 255).
- The client binary contains **0 bytes of the secret functions** — only X25519-authenticated (or session-HMAC-authenticated for web) RPC stubs.
- Even an authorized user running `gdb` on the client cannot dump the secret logic, and revoking `FIR_USER_TOKEN` stops execution immediately.

> **Honest caveat (Tier 3):** `--enclave-probe-limit` hardens against automated unique-argument oracle scraping, while tiny input domains (e.g., a single `u8` argument) remain mathematically small — design enclave interfaces around wide inputs/context and rate limits.

```bash
# Native client stub + 0600 signed .firsrv v3 server bundle (--key-out writes key to 0600 file)
./judeccaFIR build app.jds --fir-enclave [--enclave-export fn1,fn2] --key-out enclave.key -o app_enclave

# WASM Tier 3 enclave (decoy app.wasm + RPC loader.js -> firl-web-serve POST /rpc; 0 secret bytes in browser)
./judeccaFIR build examples/web_demo.jjs --target wasm32 --fir-enclave --web-out dist_enclave
```

## `v1.3.0` Opt-In Protection Suite

`judeccaFIR 1.3.0` adds four opt-in protection layers that compose cleanly with `--fir`, Personal Forge, and `FIRL:` leases:

### 1. Per-Function Nonlinear Source Binding (`forge-bind` / `forge-unbind`)
Cryptographically bind `.jds` source code to a forge key using **per-function, per-literal nonlinear `SplitMix64`** transformations, and restore the exact original source when authorized:
```bash
# Bind source literals per function and per literal with nonlinear SplitMix64 mixing
./judeccaFIR forge-bind app.jds --key-hex "$KEY" -o app.bound.jds

# Restore original source with the matching key
./judeccaFIR forge-unbind app.bound.jds --key-hex "$KEY" -o app.restored.jds
```

### 2. Local Offline 2FA (`forge-2fa-init`, `--2fa-local`), Discord Bot 2FA & Native Studio (`--2fa-discord`)
Gate sensitive forge and build operations with two-factor authentication — either completely offline, via the built-in **Native Studio (`judeccaFIR gui`)**, or via out-of-band Discord approval:
- **Local Offline 2FA (`forge-2fa-init` + `--2fa-local`)**: Initializes an offline OTP key file combining **RFC 6238 TOTP** with a **10,000-round PIN HMAC-SHA256** key derivation (enforcing a minimum PIN length of **8 characters** as of `v1.4.4`; in `v1.4.5`, rejects repeated/sequential PINs and requires either ≥12 characters or ≥2 character classes; in `v1.4.6`, rejects common predictable patterns; in `v1.4.8`, adds leetspeak normalization `@`/`4`→`a`, `3`→`e`, `1`/`!`→`i`/`l`, `0`→`o`, `$`/`5`→`s`, `7`→`t` plus an expanded keyboard/common password denylist, and `JUDECCA_2FA_STRICT_PIN=1` fails closed on legacy `<8`-char files; in `v1.4.9`, upgraded to a strength-based PIN estimator that rejects leading/trailing whitespace padding (` `, `\t`, `\r`, `\n`, `\v`, `\f`, `U+00A0`, `U+3000`) and control characters, normalizes fullwidth ASCII / Latin-1 accents / combining diacritics (`U+0300..U+036F`), detects horizontal/vertical/diagonal/shifted keyboard walks and `Word+Year`/`Word+digits` patterns, enforces an effective entropy floor (`≥ 40` bits), and rejects legacy `<8`-char OTP key files **by default** unless `JUDECCA_2FA_ALLOW_LEGACY_PIN=1` is set; in `v1.4.10`, rejects invisible Unicode `Cf` format characters, strips internal spaces/emojis/separators to catch obfuscated weak patterns, detects calendar dates, Dvorak/alternating-row walks, brand/device stems, and sequential Hangul syllables while accepting genuine non-sequential Korean passphrases, and enforces the full strength policy on unlock unless `JUDECCA_2FA_ALLOW_LEGACY_PIN=1`; in `v1.4.11` PIN v3, adds Cyrillic/Greek confusable-to-ASCII normalization, expanded date variants including English month names, Korean/CJK dates, 2-digit years, and `2kYY`, Korean Dubeolsik Jamo keyboard walks, reversed+leet detection, and `0 / 10,000` false rejections on random strong 8-char PINs).
  ```bash
  # Initialize the offline TOTP + 10,000-round PIN HMAC-SHA256 OTP key file
  ./judeccaFIR forge-2fa-init

  # Require local offline 2FA verification (pass PIN via JUDECCA_2FA_PIN env var)
  ./judeccaFIR build app.jds --fir --2fa-local -o app_2fa
  ```
- **Native Studio Live 2FA & Offline QR (`judeccaFIR gui`, `v1.3.3`–`v1.4.0`)**:
  - **`03 2FA` tab**: Built-in approval listener compatible with `--2fa-discord 127.0.0.1:19455` (1-click **Approve / Deny** + Active Forge Share Seed Rotator). As of `v1.4.5`, both native `judeccaFIR gui` and `fir_gui_server` approval bridges are **default-closed**, requiring `X-Request-Token` (from `JUDECCA_2FA_REQ_TOKEN` or a startup-generated 32-hex random token) on `POST /request` and a per-request 128-bit `poll_secret` on `GET /poll` (opt-out via `--allow-open-requests`).
  - **`04 OTP & QR` tab**: Generates 100% offline **ISO/IEC 18004 QR codes** for Google Authenticator / Authy / 1Password and includes a **live 6-digit TOTP verifier**.
- **Discord Bot 2FA (`--2fa-discord` + `tools/judecca_discord_2fa_bot.py`)**: Pairs the compiler with the bundled Discord 2FA companion bot (`tools/judecca_discord_2fa_bot.py`) for interactive out-of-band approval.
  ```bash
  # Run the companion Discord 2FA bot
  python3 tools/judecca_discord_2fa_bot.py

  # Require Discord 2FA approval during protected builds
  ./judeccaFIR build app.jds --fir --2fa-discord -o app_discord_2fa
  ```

### 3. Shield Profiles (`--shield=max` / `--shield=stealth`) & String Encryption (`--enc-strings`)
Opt-in compile-time and runtime hardening profiles composing with Tier 1 (`v1.4.7`):
- **`--enc-strings`**: Encrypts string literals at compile time (`FPVM_STR` inside Tier 1 VM / XOR masking) so plaintext strings are not exposed statically in the output binary.
- **`--shield=max` / `--shield=stealth`**: Activates the **Tier 1 Hardened Polymorphic VM + MBA v2** (per-function `HMAC-SHA256(seed, src_hash || fn_id)` independent keys, 64-slot computed-goto runners at `5.7×` vs `24×` in `v1.4.3` on 20M mod-LCG, dual MBA aliases, affine stack encoding, `FPVM_STR` & `FPVM_HOSTCALL`, no global `_fv_m`/`vm_seed`) combined with silent anti-debug taint corruption (`0xCC`/INT3 and Linux `TracerPid` inspection).
```bash
./judeccaFIR build app.jds --fir --shield=max -o app_max
./judeccaFIR build app.jds --with-stdlib --fir -o app_stdlib_vm
./judeccaFIR build app.jds --fir --shield=stealth -o app_stealth
```

### 4. Polymorphic 46-Opcode VM Permutation (`poly-vm <seed-hex>`)
Deterministically permute all **46 VM opcodes** via a **Fisher-Yates shuffle** keyed by `<seed-hex>`, producing a unique per-seed VM instruction encoding with identical runtime semantics:
```bash
./judeccaFIR poly-vm "$SEED_HEX"
```

## Build Metadata & Symbol Dictionary Options (`v1.2.9–v1.2.9.1`)

### Binary Metadata / License Note (`--embed-note` / `--embed-note-file`, `v1.2.9`)
Attach a neutral, user-supplied metadata or license note directly to compiled outputs without altering runtime behavior:
- **Native ELF / PE / Mach-O**: Appended cleanly as a `JNOTE1` trailer.
- **WebAssembly 1.0 (`--target wasm32`)**: Emitted as a standard W3C custom section named `"judecca.note"`.

```bash
# Inline note text
./judeccaFIR build app.jds --fir --embed-note "License: MIT; Build: 2026-01" -o app_noted

# Load note from a file (works for native and --target wasm32)
./judeccaFIR build examples/web_demo.jjs --target wasm32 --embed-note-file NOTICE.txt --web-out dist_web
```

### Internal Symbol Dictionary Remapper (`--sym-dict <file>`, `v1.2.9.1`)
Rewrite declared internal `fn` / `function` identifiers 1:1 to `<dict_word>_<hex4>` using a user-supplied word list file:
- Operates outside comments and string literals only.
- Automatically preserves entrypoints (`main`, `fir_entry`, etc.) and standard library prefixes.
- Produces zero runtime overhead or semantic change.

```bash
./judeccaFIR build app.jds --fir --sym-dict words.txt -o app_remapped
```

## Honest Threat Model & Security Boundaries Matrix (`v1.6.0`)

Judecca FIR separates its protection into **Variant Forge + three honest tiers** rather than making impossible claims about offline binaries. Use the matrix below to choose the exact combination your threat model requires:

| Threat Scenario | Outcome | Active Tier / Controls | Honest Operational Guidance |
|---|---|---|---|
| **Offline static analysis & open-source "free blueprint" tooling** (IDA, Ghidra, `strings`, automated unpackers, public-source deobfuscators) | **Public-source blueprint eliminated (closed-source blind-reversing parity) & algebraic/SMT inversion of 64-bit constants defeated (Tier 1 + Variant Forge `.jvar` / `--forge-seed`)** | **Tier 1** (`--fir` / `--fir --shield=max` / `--with-stdlib --fir`, plus `v1.5.1` `--fir-only`/`--fir-exclude`, `--vm-fast`, `--wrap-every-op`) + **Variant Forge (`.jvar` Mode A / Mode B)** or `--forge-seed` | Hardened Poly-VM v4 + MBA v2 uses per-function `HMAC-SHA256(seed, src_hash || fn_id)` keys, raw inline x86-64 syscalls (`LD_PRELOAD` immune), homomorphic affine stack `E(v) = (v * A + B) mod 2^64`, true one-way 128-bit constant comparison (`_fv_owh128`), arithmetic & control super-opcode fusion + verified branchless binary fast path, loop-aware encrypted `.rodata` stream decryption (`~4–6×`), VM-internal encoded self-recursion, dual MBA aliases, `FPVM_STR`/`FPVM_HOSTCALL` (`galaga.jds` 7/7 functions), and `g_fir_ok_seal` + cold `_fv_guard_*`. Adding **Variant Forge (`.jvar`)** further replaces the VM dispatch topology (`T0`–`T3`), 4..8-step encoding algebra (`wrap_chain`, boundary-wrapped by default in `v1.5.1` to eliminate the ~2.5× Variant loop penalty with `--wrap-every-op` opt-in), one-way hash family (`H0` SHA-256 / `H1` BLAKE2s-256 / `H2` ChaCha/ARX) + 2..8 mix rounds (`mix_chain`, zero standard crypto constants), bytecode framing (`0..3`), and wire/container magics + `hdr_perm` `0..5` (`0` `Judecca`/`FIR` strings in variant output binaries) — eliminating the open-source "free blueprint" weakness to reach closed-source blind-reversing parity. **Honest limit:** local-RAM dynamic analysis on an attacker's CPU and tiny 8-bit inputs (such as `u8 == 173`) remain physical/cryptographic limits; opt-in `--vm-fast` holds an ephemeral pre-decoded frame on the stack during function execution (constants stay `E(c)`, handler pointers are masked and wiped with `memzero` on exit), and functions excluded via `--fir-only`/`--fir-exclude` run as standard native code — use Tier 2 Tardos watermarking and Tier 3 `--fir-enclave` when required. |
| **Offline binary or web bundle extraction without keys/tokens** | **Blocked — 0 key bytes in client + 128-bit Tardos watermarking (Tier 2)** | **Tier 2** (`--external-key`, `--fir-lease` + `firl-serve` V5, WASM `--fir-shield` + `firl-web-serve` V5, `firl-trace-watermark`) | Zero decryption key bytes exist inside the client binary or browser files; static `K_bin` never leaves the server. `--external-key` (`FIR3` AEAD) requires `--key-out` by default and `FIR_EXEC_KEY` at runtime; `--fir-lease` (`FBN5`) streams a freestanding PIC Poly-VM v4 binary via raw inline syscalls + ephemeral X25519 with **128-bit Tardos dual-opcode collusion-resistant fingerprinting** (`ADD`/`ADD_B`, `XOR`/`XOR_B`, `SUB`/`SUB_B`) and revocable per-`bin_id` `FIR_USER_TOKEN` ACLs; WASM `--fir-shield` (`FWM5`) ships a **233 B decoy-only `app.wasm`** + ephemeral X25519 key exchange (no `session_key` in `/lease` JSON) + **128 live Tardos secret-pair fingerprint sites**. **Honest limit:** local RAM execution can still be dumped by a determined *authorized* user with custom kernel/`ptrace`/browser tooling — `firl-trace-watermark` attributes both single leakers and 2-user colluders (even after diffing & wiping/scrambling differing bytes) via integer Z-score (`Z >= +3.80σ`, zero `libm`, zero false accusations) and Poly-VM v4 raises reversing cost after a dump. |
| **Authorized client with `gdb` / RAM dump trying to extract secret logic** | **Blocked — 0 secret bytes in client (Tier 3)** | **Tier 3** (`--fir-enclave`, `--enclave-export`, `--enclave-sign-key-hex`, `firl-serve` X25519 RPC, `firl-web-serve` `POST /rpc`, `0600` signed `.firsrv` v3) | Pure secret functions are compiled into a `0600` `HMAC-SHA256`-signed `.firsrv` v3 bundle (with `FIR_ENCLAVE_FLAG_PUBLIC` export allowlist, optionally narrowed by `--allow-fn`, and per-token / per-`user_id` RPC rate limits + rapid enumeration alerts) executed server-side in a zero-syscall, 1M-instruction fuel-limited sandbox. Client binaries contain **0 bytes of the secret functions** (authenticated RPC stubs only), so even an authorized user running `gdb` on the client cannot dump the secret logic, and revoking `FIR_USER_TOKEN` stops execution immediately. **Honest limit:** functions with a tiny input domain (e.g., a single `u8` argument) can still be enumerated by an authorized caller via black-box queries — design enclave interfaces around wide inputs/context and rate limits. |
| **Source code theft without 256-bit `--seed` (or forged compiler domain)** | **Silent decoy** | `forge-bind` + Personal Forge `.j9` + `--forge-seed` domain binding | Official release binaries are 100% bit-identical (`B1 == B2`) for public verification. Without the matching `--seed` — or when sealed by a `--forge-seed` private compiler (`my_judeccaFIR`), even if both `.j9` AND `--seed` leak without `my_judeccaFIR` — sealed `.j9` files silently compile/unseal into the decoy logic (`--standard-domain` opts out). |
| **Source + compiler binary theft** | **Blocked without 2FA** | `--2fa-local` (TOTP + PIN v3) / `--2fa-discord` (1-time approval + alert) | Protected builds fail closed unless verified via offline RFC 6238 TOTP + 10,000-round PIN HMAC-SHA256 (`--2fa-local`, enforcing PIN v3 strength policy) or interactive out-of-band Discord approval (`--2fa-discord`, which alerts the owner). |

## `v1.6.0` `.jds` Language Power-Up, Built-In Ed25519 Signing, `styx` Hardening, Real Cross-Targets & Boundary Hardening Tools

| Area | `v1.6.0` Improvement / Honest Boundary |
|---|---|
| **`.jds` Language Power-Up** | First-class signed **`i64`** (`let x: i64 = -42;`, signed `< <= > >= / % >>`, `print(x)` -> `-42`, safe div/mod-by-zero & UB-free `INT64_MIN`), zero-`libm` IEEE-754 **`f64`** (`let pi: f64 = 3.14;`, `+ - * / == != < <= > >=`, unary `-`, `f64()`/`i64()`/`u64()` casts, `print(pi)` -> `3.14`), **large fixed arrays (`N > 64`, up to `65,536`)** lowering automatically to standalone bounds-checked buffers without `--with-stdlib` (`N <= 64` keeps zero-heap scalar SROA), **multi-file relative `import "rel/path.jds";`** (path-traversal/cycle rejection + diamond deduplication), and **chunked >65KB surface normalization** lifting the old 65,534-byte limit — 100% backward compatible with unsigned `word u64`/`u8`. |
| **Built-In RFC 8032 Ed25519 Release Signing (`sig-keygen`, `sig-sign`, `sig-verify`)** | Zero-dependency signing (`libc.so.6` ONLY); official release tarballs and `SHA256SUMS.txt` ship with `.sig` files verifiable with `judeccaFIR sig-verify`. |
| **`styx` Hardening (H8 + Multi-IP Fairness)** | `--pin-pubkey`, `--pin-sha256`, `--require-pinned-key` (`STYX_REQUIRE_PINNED=1`), Ed25519 registry signature verification, `~/.styx/trusted_keys` TOFU mismatch fail-closed (`E5032`), plus 128-client cap, `/24`-subnet cap, and slow-header eviction in `styx serve`. |
| **Real Cross-Targets (`windows-x86_64` & `aarch64-linux`)** | Automatically cross-compiles real runnable Windows x86-64 PE32+ `.exe` via `x86_64-w64-mingw32-gcc` / `FIR_CC_WINDOWS` (including `--fir --shield=max` with Win32 `IsDebuggerPresent` / `CheckRemoteDebuggerPresent` + `FNV-1a` integrity) and real ELF64 aarch64 via `aarch64-linux-gnu-gcc` / `FIR_CC_AARCH64`, failing closed with guidance if absent (`--allow-experimental-stub` preserved for stub containers). |
| **Static Low-Entropy Secret Audit (`security-audit` & `--strict-secret-entropy`)** | Static detector (`W4001` / `E4001`) flagging `<= 16-bit` secret equality comparisons in Tier 1 offline builds and recommending `>= 64-bit` secrets or Tier 3 `--fir-enclave`. |
| **Tier 3 Adaptive Probe Lockout (`--enclave-probe-limit N`, default `32`/60s)** | Detects unique-argument enumeration sweeps (e.g., 8-bit `0..255` oracle scraping) and applies progressive temporary lockout (`ERR_PROBE_LOCKOUT` / HTTP `429`) without penalizing normal repeated calls. |
| **Opt-In Timing-Anomaly Anti-Step Guard (`--anti-step` / `FIR_ANTI_STEP=1`)** | Monotonic clock check inside cold `_fv_guard_*` (direct Linux syscall `228` / Win32 `QPC`) detecting single-stepping or heavy emulation slowdowns (`> 250 ms`) and silently poisoning `g_fir_ok_seal`. *Honest boundary:* `--anti-step`, `security-audit`, and `--enclave-probe-limit` harden against dynamic stepping, low-entropy mistakes, and oracle scraping without claiming to break local-RAM physics or tiny-domain offline brute-force math. |

## `v1.5.2` `.jds` Surface Language Completeness, Strict Diagnostics & `--vm-fast` Shielded Leaf-Helper Inlining

| Area | `v1.5.2` Improvement / Honest Trade-Off |
|---|---|
| **`--vm-fast` Shielded Leaf-Helper Inlining & Sealed Key-Schedule Cache** | Automatically fuses small pure shielded helper functions into shielded callers inside encrypted Poly-VM bytecode and caches sealed per-function affine keys on call `#0`, dramatically accelerating helper-heavy workloads (like fixed-point Mandelbrot) under full `--fir --vm-fast` **without excluding functions or weakening protection**. *(Honest trade-off: retains `--vm-fast`'s ephemeral pre-decoded stack frame during execution while keeping constants as `E(c)`, inlined helpers inside encrypted Poly-VM bytecode, and handler pointers masked and `memzero`-wiped on exit.)* |
| **`.jds` Surface Language Completeness (`runtime/fir_surface_desugar.c`)** | Zero-overhead SROA `struct`/`impl` methods (`self`, field access/mutation, trailing commas across `word u64`/`word u8`, native, `--fir`, `--vm-fast`, and Variant Forge), `enum` (`S::B` & `S.B`) + `match` (expression & statement, `_`, `|`, trailing commas, single-eval scrutinee), stack scalar-expanded fixed arrays (`N <= 64`, bounds-safe) + built-in `bytes_new_u16`/`bytes_get_u16`/`bytes_set_u16`/`bytes_len_u16` (works without `--with-stdlib`), true short-circuit `&&`/`||`, `assert(cond)` (prints failing line to `stderr` and exits non-zero; native & `--fir`), type-aware `print(...)`, and unsigned wraparound `word u64`/`word u8` with safe div-by-zero (`7 / 0 == 0`). |
| **Strict Semantic Diagnostics (`check` + `build` + `run`)** | Exact `file:line:col` syntax error locations (replacing generic `1:1: surface normalization failed`), strict call-site arity checks (`E3001`), and strict lexical-scope undefined variable checks (`E3002`) caught before C codegen. |

## `v1.5.1` Poly-VM & Variant Performance Engine + Selective Function Virtualization

| Area | `v1.5.1` Feature / Honest Speed vs. Security Trade-Off |
|---|---|
| **Boundary-Wrapped Homomorphic Hot ALU (default ON) + `--wrap-every-op`** | Keeps Variant Forge's 4..8-stage `wrap_chain` on bytecode constants, entry/return ABI, compare operands, and cross-call boundaries while hot stack/local ALU stays in homomorphic affine `E(v) = A*v + B` (**zero plaintext in `_st[]`/`_loc[]`**), eliminating the ~2.5× Variant loop penalty. Pass `--wrap-every-op` (opt-in paranoia) to restore per-ALU wrapping when explicitly desired. |
| **Ephemeral Pre-Decoded Direct-Threaded VM (`--vm-fast` / `FIR_VM_FAST=1`)** | Decodes loop/recursive function bytecode once on top-level entry into a stack-local table with encrypted `E(c)` immediates and masked handler dispatch, wiped with `memzero` on return while preserving `_fv_owh128` and cold direct-syscall `_fv_guard_*`. *Honest trade-off:* while constants remain encrypted `E(c)` and handler pointers remain XOR-masked and coupled to `g_fir_ok_seal`, Tier 1 `--vm-fast` retains that sealed pre-decoded table in process RAM across calls (Tier 2 PIC wipes its stack-local frame on return). |
| **Arithmetic Super-Opcode Fusion & Verified Branchless Binary Fast Path (always ON)** | Fuses `MUL_IMM`, `ADD_IMM_S`, and `MOD_IMM` inside the randomized ISA and executes binary ops on a verified branchless fast path, cutting arithmetic loop dispatch count with **zero security loss**. |
| **Selective Function Virtualization (`--fir-only` & `--fir-exclude`)** | `--fir-only <fn1,fn2,...>` and `--fir-exclude <fn1,fn2,...>` run hot compute/render loops at raw native C speed while wrapping only selected secret/license/anti-cheat functions in full Poly-VM + Variant Forge inside the same binary, enforcing **strict typo rejection** (errors if a listed function does not exist) and **non-empty shield enforcement**. *Honest trade-off:* excluded functions compile as ordinary native machine code — keep all sensitive logic in the shielded set or Tier 3 `--fir-enclave`. |

## `v1.5.0` Judecca Variant Forge (`.jvar` Mode A & Mode B)

| Area | `v1.5.0` Improvement / Feature |
|---|---|
| **Private Blueprint (`.jvar`, mode `0600`)** | `judeccaFIR variant-init my_secret.jvar [--name ...] [--ext ...] [--dialect auto\|none] [--topology 0..3\|auto] [--hash 0..2\|auto] [--bc-framing 0..3\|auto] [--wrap-steps 4..8] [--mix-rounds 2..8]` creates a declarative zero-shell, zero-C-injection blueprint that preserves `B1 == B2` fixed-point reproducibility for your `.jvar`. |
| **Mode A — Drop-in `.jds` Security Variant** | `selfc build-standalone ./my_compiler --variant my_secret.jvar` keeps existing `.jds`/`.jjs` source 100% compatible while baking in **4 VM dispatch topologies** (`T0` computed-goto, `T1` obfuscated affine switch state-machine, `T2` 2-stage split-table threaded dispatch, `T3` TOS-register-cached hybrid VM — all preserving super-opcodes, VM-internal encoded self-recursion, and cold `_fv_guard_*`), **4..8-step `wrap_chain`** (`rotl`, `rotr`, `add`, `xor`, `odd-mul`, `xorshift`, `bswap`, `half-feistel` + automatic mathematical inversion), **3 one-way hash families + 2..8 custom `mix_chain` rounds** (`H0` 64-round Custom-IV SHA-256, `H1` 12-round Custom-IV BLAKE2s-256, `H2` 20-round Custom-IV ChaCha/ARX Davies-Meyer — 128-bit digests, zero standard crypto constants), **4 bytecode framing modes (`bc_framing` `0..3`)**, and **custom wire/container magics + `hdr_perm` `0..5`** (`0` `Judecca`/`FIR` strings in variant output binaries). |
| **Mode B — Full Derivative Language / Dialect Spawn** | `spawn-variant --variant my_secret.jvar --name nova --ext .nv --dialect auto --out-dir ./nova-lang` spawns a standalone `B1 == B2` self-hosted derivative compiler (`libc.so.6` only) + detached `src/` tree + starter sample (`hello.nv`) + comment/string-aware bidirectional migrator (`nova migrate app.jds -o app.nv [--reverse]`), with lexer-stage keyword mapping (`strict_dialect = 1` default, `--compat-jds` opt-in) preserving native, Poly-VM, WASM, Tier 2 Tardos streaming, Tier 3 enclave, OpenGL/Vulkan, LSP, TUI, and Native Studio GUI. |
| **Honest Security Boundary** | Eliminates the open-source "free blueprint" weakness to reach **closed-source blind-reversing parity**, while local-RAM dynamic analysis on an attacker's CPU and tiny 8-bit domain brute-force remain physical/cryptographic limits (addressed by Tier 2 Tardos watermarking and Tier 3 `--fir-enclave`). See **[Judecca Variant Forge](Variant-Forge)**. |

## `v1.4.16` Cryptographic One-Way Constant Comparison (`_fv_owh128`) & 128-Bit Tardos Collusion-Resistant Watermarking

| Area | `v1.4.16` Improvement / Hardening |
|---|---|
| **True One-Way 128-Bit Custom-IV SHA-256 Constant Comparison (`_fv_owh128`)** | Replaces the step-by-step invertible 6-round bijection (`v1.4.15`) with a **64-round Davies-Meyer Custom-IV SHA-256 one-way hash** (128-bit digest, per-site salt, masked round constants & `--forge-seed`-synthesized custom IVs — zero standard SHA-256 signatures; forged `--version` tag upgraded to `synth=W4H128`). High-entropy 64-bit constants cannot be inverted algebraically or via SMT solvers even from decompiled C (`2^64` brute-force required, `2^-128` collision probability), with **`0%` slowdown** on loop/recursion benchmarks. *(Honest caveat: tiny 8-bit inputs such as `u8 == 173` remain brute-forceable over 256 values by information theory.)* |
| **128-Bit Tardos Collusion-Resistant Fingerprinting (`FBN5` Native & `FWM5` Web)** | Embeds **128 binary Tardos fingerprint sites** inside Native `FBN5` encrypted Poly-VM bytecode (indistinguishable dual-opcode variants `ADD`/`ADD_B`, `XOR`/`XOR_B`, `SUB`/`SUB_B`) and Web `FWM5` WASM (128 live secret-pair sites). Even when two colluding customers (Alice + Bob) diff their copies and wipe/scramble every differing byte while preserving execution, the ~64 identical positions survive intact. |
| **Integer Z-Score Accuser (`firl-trace-watermark`)** | Attributes both single leakers and 2-user colluders from surviving Tardos fingerprint sites via an integer Z-score (`Z >= +3.80σ`, zero `libm`, zero false accusations across innocent users). |

## `v1.4.15` Procedural Compiler Synthesis, 6-Round Non-Linear Bijective Constant Comparison & Super-Opcode Fusion

| Area | `v1.4.15` Improvement / Hardening |
|---|---|
| **Procedural Pipeline Synthesis (`--forge-seed`)** | Replaces the fixed 4-way `F0..F3` switch with compile-time synthesis of **4-stage invertible stack wrappers (`WRAP`/`UNWRAP`)** from **6 bijective primitives** (`rotl`, `xor`, `add`, self-inverse `x^=(x>>S)`, `bswap64`, and odd-`mul` with exact inverse), **6-round non-linear bijections**, and **seed-varied super-opcode masks & operand layouts** — defeating fixed-template scripts derived from public source. |
| **6-Round Non-Linear Bijective Constant Comparison (`FPVM_BIJ_EQ`/`NE`)** | Transforms `x == CONST` / `x != CONST` into `P_site(x) == P_site(CONST)` using a guaranteed collision-free 64-bit bijection with per-site salt (active on both official and forged builds, Tier 1 and Tier 2 PIC) so neither `CONST` nor `E(CONST)` ever appears in bytecode or CPU registers. |
| **Super-Opcode Fusion** | Fuses hot patterns (`loc = loc + 1`, `loc +/- CONST`, `if loc <= CONST`, `while loc_a < loc_b`) inside the 64-slot randomized ISA (both Tier 1 and Tier 2 PIC), cutting VM dispatch overhead on loops and recursion while varying operand layouts per `--forge-seed`. |
| **Honest Security Boundary** | Defeats public-source generic tools and linear/differential constant tracing, raising single-binary reversing to dedicated SMT/symbolic effort, while offline binaries remain fundamentally reversible with sufficient time/compute — use `--fir-enclave` when secret logic must never enter client RAM. |

## `v1.4.14` VM-Internal Encoded Self-Recursion

| Area | `v1.4.14` Improvement / Hardening |
|---|---|
| **Encoded Internal Call Frame Stack (`_fr_pc`, `_fr_loc`, `_fr_lp`)** | Self-recursive Poly-VM v4 functions execute up to depth `64` directly inside the VM, eliminating C-ABI call/re-entry overhead, per-call key reconstruction, and plaintext argument/return decoding across recursive boundaries (keeping recursive arguments and intermediate return values in homomorphic `E(v)` form end-to-end). |
| **In-VM Guard Sampling & Frame Scrubbing** | Runs periodic in-VM `_fv_guard_*` checks every `16,384` internal calls (poisoning both `g_fir_ok_seal` and active `_A`/`_B` on detection) and scrubs internal call frames on exit. |
| **Seamless C-Stack Fallback** | Recursion depth `>= 64` falls back transparently to the C call stack without changing function semantics. |

## `v1.4.13` Recursive Poly-VM v4 Performance Fix

| Area | `v1.4.13` Improvement / Fix |
|---|---|
| **Out-of-Line Cold Guard (`_fv_guard_*`)** | Moved per-function raw-syscall `TracerPid` + `FNV-1a-64` bytecode integrity verification into an out-of-line cold guard (`_fv_guard_*`) invoked unconditionally on call `#0` and sampled every `4,096` calls thereafter (permanently poisoning `g_fir_ok_seal` on detection). |
| **Loop-Aware Keystream Evaluation (`!has_loop`)** | Straight-line and recursive functions (`!has_loop`) decrypt on the fly without per-call 264 B `_kp` rebuild/scrub or unused `_lrem` stack frame allocation. |
| **Recursive Syscall Bottleneck Eliminated** | `fib(34)` under `--fir --shield=max` now finishes in milliseconds instead of minutes, with zero regression on loop throughput and full call-`#0` + periodic anti-debug/integrity protection. |

## `v1.4.12` Structurally Unique Per-User Compiler (`--forge-seed`)

| Area | `v1.4.12` Feature / Hardening |
|---|---|
| **Reproducible Official Release & Per-Seed Fixed Point** | Official release binaries built without `--forge-seed` remain **100% bit-identical (`B1 == B2`)** for public SHA-256 verification. Forging a private compiler via `judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed <64-hex\|auto> [--key-out <path>]` bakes a compile-time structural profile directly into `my_judeccaFIR` while **still verifying `B1 == B2` fixed-point reproducibility for your seed**. |
| **VM Stack Encoding Families (`F0`–`F3`)** | Selects from **4 bijective VM stack encoding families** baked into the forged compiler: `F0` pure affine, `F1` bit-rotated affine, `F2` XOR-sandwich affine, `F3` byte-swapped XOR affine. |
| **Bytecode Stream Decryption (`F0`–`F3`)** | Selects from **4 bytecode stream decryption formulas** (`F0`–`F3`) parameterized with compiler-unique multipliers and rotations. |
| **MBA Algebraic Identities (`F0`–`F3`)** | Selects from **4 MBA algebraic identity families** (`F0`–`F3`). |
| **Seal Derivation & Anti-Debug Order (`F0`–`F3`, `P0`–`P5`)** | Selects from **4 `g_fir_ok_seal` derivation formulas** (`F0`–`F3`) + **6 raw-syscall anti-debug check permutations** (`P0`–`P5`). |
| **WASM Constant Splitting (`F0`–`F2`)** | Selects from **3 WASM constant-splitting families**: `F0` XOR, `F1` ADD/SUB, `F2` mixed XOR+ADD. |
| **Baked-In Compiler Domain Binding (`.j9` / `forge-bind`)** | A `.j9` sealed by `my_judeccaFIR` only unlocks on `my_judeccaFIR` — even if both `.j9` AND `--seed` leak, official `judeccaFIR` or another forged compiler silently executes the decoy (`--standard-domain` opts out). |
| **Forge Fingerprint & Default-Safe `--key-out`** | `--version` prints a non-secret public Forge Fingerprint (`judeccaFIR 1.4.12 (forge=<8-hex>, enc=F<n>, ks=F<n>, mba=F<n>, guard=P<n>)`). `--forge-seed auto` requires `--key-out <path>` (`0600`) by default (`--print-key-unsafe` opt-in). |
| **Honest Operational & Security Guidance** | Treat `my_judeccaFIR` as a **private build tool** (do not publish it, since it embeds your structural forge constants). Forging a structurally unique compiler breaks public-source-derived tooling and increases single-binary reversing cost, while **not** making a local offline binary mathematically unbreakable against dedicated black-box dynamic analysis — use **Tier 2 V5** (VM + customer watermarking) and **Tier 3** (`--fir-enclave`) according to threat model. |

## `v1.4.11` Security Hardening & Compiler Fixes

| Area | `v1.4.11` Hardening / Fix |
|---|---|
| **Tier 1 Poly-VM v4** | Added raw inline x86-64 syscalls (immune to `LD_PRELOAD` libc hooks on `syscall`/`getenv`/`prctl`/`setrlimit`), homomorphic affine stack encoding `E(v) = (v * A + B) mod 2^64` (constants never materialized in plaintext during `PUSH_U64`/`EQ`/`ADD`/`SUB`), and fast encrypted `.rodata` stream decryption restoring speed from `15×` down to `~4–6×`. |
| **Tier 2 Native Streaming V5 (`FBN5` `.firbin`)** | Streamed payload is now a freestanding PIC **Poly-VM v4** binary (no longer plaintext x86-64), executed by a raw inline-syscall runner (`mmap`/`mprotect`/`munmap` + anti-debug), while `firl-serve` stamps a **per-customer live watermark** (`wm_bc_mask` bytecode re-masking + split-constant shares) into every customer's stream. |
| **Web WASM V5 (`FWM5` `.firwasm`)** | `loader.js` + `firl-web-serve` perform **ephemeral X25519 key exchange** (`session_key` is NEVER sent in the HTTP `/lease` JSON response — saved HAR/proxy logs cannot decrypt offline), WASM constants are split/obfuscated, and `firl-web-serve` stamps a **per-user live 10-byte SLEB128 split-constant watermark** into the `.wasm` in server RAM. |
| **Forensic Leak Tracing (`firl-trace-watermark`)** | Extracts the embedded customer watermark from a leaked native RAM dump or leaked `.wasm` and pinpoints the exact leaking customer token or `user_id` for immediate revocation. *Honest caveat:* local RAM execution can still be dumped by a determined authorized user with custom kernel/`ptrace`/browser tooling (watermarking provides leak attribution + Poly-VM v4 raises reversing cost after a dump; use `--fir-enclave` when secret logic must never enter client RAM). |
| **Tier 3 Enclave Per-Account Rate Limiting** | `firl-serve` and `firl-web-serve` enforce per-token / per-`user_id` RPC rate limits + rapid enumeration anomaly alerts (in addition to IP limits). |
| **Default-Safe `--key-out <path>` (`0600`)** | `--external-key` and auto-generated `--fir-enclave` keys now **require `--key-out <path>` by default** (refusing to print secrets to `stderr` unless `--print-key-unsafe` is explicitly passed). |
| **2FA PIN v3** | Cyrillic/Greek confusable-to-ASCII normalization, expanded date variants (month names, Korean/CJK dates, 2-digit years, `2kYY`), Korean Dubeolsik Jamo keyboard walks, reversed+leet detection, and `0 / 10,000` false rejections on random strong 8-char PINs (`0 / 30` on natural Korean passphrases). |

## `v1.4.10` Security Hardening & Compiler Fixes

| Area | `v1.4.10` Hardening / Fix |
|---|---|
| **Poly-VM v3 (K1 Offline Hardening)** | Eliminated the writable `_db` plaintext stack buffer via on-the-fly `.rodata` byte decryption, added offset-bound non-linear immediates + `_ret_ok` sentinel guard (blocking automated trace/oracle probing and linear difference leaks), and introduced non-zero intact seal `g_fir_ok_seal` + inline per-function `TracerPid` check (blocking 1-write flag zeroing). *Honest caveat:* offline self-contained binaries still execute locally without external secrets, so determined analysts with custom dynamic/symbolic tooling can eventually reverse them. |
| **Ephemeral Server Streaming V4 (K2 & K4 — `K_bin` Never Leaves Server)** | Native `--fir-lease` emits a server-hosted signed `.firbin` bundle (`FBN4`) and streams ephemerally X25519-re-encrypted payloads (`op=0x03`, `F4` framing) per execution (static key lease `op=0x01` disabled by default unless `--allow-static-key-lease`). Web WASM `--target wasm32 --fir-shield` emits a server-hosted signed `.firwasm` bundle (`FWM4`, no static `payload.enc` in public webroot) and `firl-web-serve` `POST /lease` returns a fresh random one-time `session_key` + re-encrypted payload per request (`Cache-Control: no-store`, static `K_bin` never transmitted). *Honest caveat:* any code executed locally in user/browser RAM (even ephemerally streamed) can still be captured by an authorized user hooking `mmap`/`WebAssembly.instantiate`; use `--fir-enclave` when secret logic must never enter client RAM. |
| **WASM Tier 3 Enclave (`--target wasm32 --fir-enclave`)** | Ships a decoy `app.wasm` + RPC `loader.js` executing pure secret functions on `firl-web-serve` `POST /rpc` (**0 bytes of secret logic in browser**). |
| **`--key-out <path>` (`0600`)** | Writes `FIR_EXEC_KEY` / `FIRL_ENCLAVE_KEY_HEX` to a `0600` file instead of logging secrets to `stderr` or CI logs. |
| **`lease_proxy_example.py` Deadlines & Scopes** | Enforces a strict `3.0 s` total-request wall-clock deadline (defeating distributed slow-drip exhaustion), `MAX_PER_IP = 4`, and per-token `:lease` / `:rpc` scope separation. |
| **2FA PIN Hardening & Full Unlock Policy** | Rejects invisible Unicode `Cf` format characters, strips internal spaces/emojis/separators to detect obfuscated weak patterns, detects calendar dates, Dvorak / alternating-row walks, brand/device stems, and sequential Hangul syllables (while accepting genuine non-sequential Korean passphrases), and enforces the full strength policy on OTP key file unlock (`JUDECCA_2FA_ALLOW_LEGACY_PIN=1` to bypass). |

## `v1.4.9` Security Hardening & Compiler Fixes

| Area | `v1.4.9` Hardening / Fix |
|---|---|
| **Derived Per-Binary `FIR_EXEC_KEY`** | `--fir --external-key` prints and expects the derived per-binary `K_ext = HMAC-SHA256(key, "JUDECCA-EXT-KEY-V3\0" || bin_id)` (never the master key itself), preventing cross-mode key derivation even if an operator reuses a master key. |
| **Signed `.firsrv` v3 & Legacy v1 Removal** | Legacy `.firsrv` v1 bundles are unconditionally rejected; `.firsrv` v3 bundles are authenticated with `HMAC-SHA256` (`--enclave-sign-key-hex` / `FIRL_ENCLAVE_KEY_HEX`, auto-generated or derived from `--fir-key-hex`), and unsigned v2 is rejected by default unless `--allow-unsigned-enclave` is passed. |
| **Accurate `--allow-fn` Semantics** | Accurately documented `--allow-fn <id>` as a narrowing server-side allowlist (intersection with `FIR_ENCLAVE_FLAG_PUBLIC` public exports — never widens private functions). |
| **Fixed `word u8` `while` 255-Iteration Cap** | All `.jds` `while` loops without `max <N>` (both `word u8` and `word u64`) now lower with a `1,000,000,000` bound + early `:break;`. |
| **Separate `/lease` vs `/rpc` Domains & Threaded Proxy** | `firl-web-serve` `POST /rpc` uses `"JUDECCA-WEB-RPC-V3\0"` (distinct from `/lease`'s `"JUDECCA-WEB-LEASE-V3\0"`), and `lease_proxy_example.py` uses `ThreadingHTTPServer` with per-IP concurrency caps. |
| **Strength-Based 2FA PIN Check & Default-Strict Unlock** | `forge-2fa-init` rejects leading/trailing whitespace padding (` `, `\t`, `\r`, `\n`, `\v`, `\f`, `U+00A0`, `U+3000`) and control characters, normalizes fullwidth ASCII / Latin-1 accents / combining diacritics (`U+0300..U+036F`), detects keyboard walks and `Word+Year`/`Word+digits` patterns, and checks effective entropy (`≥ 40` bits); unlocking legacy `<8`-char OTP key files is rejected **by default** unless `JUDECCA_2FA_ALLOW_LEGACY_PIN=1` is set. |

## `v1.4.8` Security Hardening & Compiler Fixes

| Area | `v1.4.8` Hardening / Fix |
|---|---|
| **Per-`bin_id` Token ACL Binding** | `firl-serve` requires tokens bound to specific `bin_id`(s) (`<user>:<token>@<bin_id>`, explicit `@*` wildcard, or `--allow-unbound-tokens`), preventing a token for app A from leasing or invoking app B. |
| **External-Key Domain Separation** | `--fir --external-key` derives `K_bin` with `"JUDECCA-EXT-KEY-V3\0"`, cryptographically distinct from `--fir-lease`'s `"JUDECCA-BIN-KEY-V3\0"`. |
| **Enclave Function Export Allowlist** | `.firsrv` v2 records `FIR_ENCLAVE_FLAG_PUBLIC`; only top-level entrypoints (`main` or client-called boundaries) are externally callable by default (`--enclave-export <fn1,fn2>`, optionally narrowed on the server by `--allow-fn <id>`). Note: tiny input domains (e.g., a single `u8` argument) can still be enumerated by an authorized caller via black-box queries — design enclave interfaces around wide inputs/context and rate limits. |
| **Fixed `.jds` `while` 255-Iteration Cap** | `word u64` `.jds` `while` loops without `max <N>` lower with a `1,000,000,000` bound + early `:break;`, so enclave/VM/native loops run accurately past 255 iterations and cleanly hit the 1M-step fuel limit on runaway loops instead of silently returning iteration 255. |
| **`lease_proxy_example.py` Hardening** | `Origin` header is mandatory (`403` when missing or mismatched) and sessions require explicit per-user `bin_id` binding (`SESSION_TOKENS` or `SESSION_TOKEN` + `ALLOWED_BIN_IDS`). |
| **2FA PIN Leetspeak Denylist & Strict Unlock** | `forge-2fa-init` normalizes leetspeak (`@`/`4`→`a`, `3`→`e`, `1`/`!`→`i`/`l`, `0`→`o`, `$`/`5`→`s`, `7`→`t`) against an expanded keyboard/common password denylist; `JUDECCA_2FA_STRICT_PIN=1` fails closed when unlocking legacy `<8`-char OTP key files (default remains a non-blocking `stderr` warning). |

## `v1.4.7` Security Architecture Redesign (K1, K2, K4)

| Tier / Area | `v1.4.7` Architecture Upgrade |
|---|---|
| **Tier 1 — Hardened Poly-VM + MBA v2** | Replaces legacy self-keyed `FIR2` plain-x86 wrapper for offline Linux `--fir` / `--shield=max` / `--with-stdlib --fir` builds: per-function `HMAC-SHA256(seed, src_hash || fn_id)` independent keys (no global `_fv_m`/`vm_seed`), 64-slot computed-goto runners (`~4.2×` faster than `v1.4.3`, `5.7×` vs `24×` on 20M mod-LCG), dual MBA aliases, affine stack encoding, `FPVM_STR` & `FPVM_HOSTCALL` (`galaga.jds` 7/7 functions), silent anti-debug taint corruption. |
| **Tier 2 — Native `--external-key` (`FIR3` AEAD)** | Zero decryption key bytes inside the binary; encrypts payload with SHA-256 CTR + Encrypt-then-MAC `HMAC-SHA256` (`FIR3`), requiring `FIR_EXEC_KEY` at runtime. |
| **Tier 2 — Native Lease V3 (`firl-serve` + `firl-keygen`)** | Pure-C11 ephemeral **X25519 (RFC 7748) + HKDF-SHA256 (RFC 5869) + AEAD** over TCP (no static `AK`/`MK`, no plaintext `CHALLENGE`/`LEASE`, no `FIR_LEASE` replay), revocable per-user `FIR_USER_TOKEN` (`--user-tokens-file`), per-binary key isolation `K_bin = HMAC-SHA256(master_key, "JUDECCA-BIN-KEY-V3\0" || bin_id)`, and new `firl-keygen` subcommand for X25519 server keypairs. |
| **Tier 2 — WASM `--fir-shield` V3 (`JWE3` AEAD)** | Ships a **233 B decoy-only `app.wasm`** (0 user functions/code — re-exporting `main` or patching `global 0` is impossible) and encrypts the real WASM into `payload.enc` (`JWE3` AEAD) using per-`bin_id` keys served by `firl-web-serve` V3 behind `/api/lease-proof` (random `/dev/urandom` `forge_id` when `--seed` is omitted). |
| **Tier 3 — Remote Enclave (`--fir-enclave` & `POST /rpc`)** | Compiles pure secret functions into a `0600` `.firsrv` bundle executed in a zero-syscall, 1M-instruction fuel-limited sandbox on `firl-serve` / `firl-web-serve`. Client contains **0 bytes of secret logic** (only X25519 or session-HMAC RPC stubs); revoking `FIR_USER_TOKEN` stops execution immediately. |

## `v1.4.6` Security Hardening

| Area | Hardening Measure |
|---|---|
| **`styx` `.versions` Streaming** | `pkg_versions_contains` streams `.versions` line-by-line with no 4 MiB cap and fails closed (`HTTP 500`) on read errors, preventing large-history overwrite bypasses. |
| **`lease_proxy_example.py` Auth & Placement** | Emitted whenever `--fir-lease` is configured (including `--fir-shield` builds), defaults to `127.0.0.1:19460`, refuses to start without both `FIRL_PROOF_SECRET` and `SESSION_TOKEN`, and verifies Bearer/cookie auth in constant time (`401` otherwise). Do not serve it from a public webroot. |
| **2FA PIN Denylist** | `forge-2fa-init` additionally rejects common predictable patterns (`password*`, `qwerty*`, `abcd1234`, `123456*`, etc.). |

## `v1.4.5` Security Hardening

| Area | Hardening Measure |
|---|---|
| **`--web-out` `loader.js` & HMAC-SHA256** | Removed legacy `proofMix`; `loader.js` fetches signed proofs (or proxied leases) from `/api/lease-proof` (override via `window.__JUDECCA_LEASE_PROOF_URL__`, `credentials: 'include'`). Keep `FIRL_PROOF_SECRET` strictly on the authenticated backend, never embedded in browser JS. |
| **`firl-serve` Legacy Lease Removal** | Removed `--allow-legacy-lease`; unauthenticated legacy leases are disallowed and passing the flag returns exit code `2`. |
| **`styx` Registry Hardening** | Added append-only `<name>.versions` tracking to prevent version ping-pong overwrites (`0.1.0 → 0.1.1 → 0.1.0` returns `HTTP 409 Conflict`), and raised max concurrent workers to 64 with a per-IP cap of 4 (`HTTP 429`). |
| **2FA PIN Complexity** | `forge-2fa-init` rejects repeated/sequential PINs and requires either ≥12 characters or ≥2 character classes (min 8). Unlocking legacy `<8`-char OTP key files logs a warning. |
| **Default-Closed 2FA Approval Bridges** | Both native `judeccaFIR gui` and `fir_gui_server` require `X-Request-Token` (from `JUDECCA_2FA_REQ_TOKEN` or a startup-generated 32-hex random token) on `POST /request` and a per-request 128-bit `poll_secret` on `GET /poll` by default (opt-out via `--allow-open-requests`). |

## `v1.4.4` Security Hardening

| Area | Hardening Measure |
|---|---|
| **`firl-web-serve` `/lease` Proof** | Requires keyed **HMAC-SHA256** with a server secret (`FIRL_PROOF_SECRET` / `--proof-secret` / ephemeral CSPRNG), rejecting unauthenticated proofs. |
| **`firl-serve` Concurrency** | Uses a non-blocking concurrent `poll()` loop with idle timeouts to mitigate idle-connection DoS. |
| **Experimental Cross-Targets** | Non-Linux native `--fir` cross-targets (`windows-x86_64`, `aarch64-linux`, `aarch64-macos`) are rejected by default unless `--allow-experimental-stub` is explicitly passed. |
| **2FA PIN Length** | 2FA OTP key file initialization (`forge-2fa-init`) enforces a minimum PIN length of **8 characters**. |
| **`styx` Registry Hardening** | Blocks same-version package overwrites (`HTTP 409 Conflict`) and hardens against slowloris idle stalls. |
| **Rate-Limit Header Trust** | Ignores spoofed `X-Forwarded-For` / `CF-Connecting-IP` headers unless proxy trust is explicitly enabled on loopback. |

## `v1.4.3` Security Hardening

| Area | Hardening Measure |
|---|---|
| **`forge-seal` Nonce** | Replaced FNV-1a with keyed **HMAC-SHA256** nonces when sealing `.j9` files. |
| **Automatic `.j9` Unsealing** | `build` and `run` automatically unseal `.j9` inputs, silently compiling the decoy when the seed is missing or wrong. |
| **`--fir` Metadata Hygiene** | Native `--fir` `cc` invocations emit `-fno-ident -Wl,--build-id=none` and use `0600` temporary C files. |
| **Release Checksums** | `SHA256SUMS.txt` uses relative filenames so `sha256sum -c` works directly. |

## `v1.4.0` Security Hardening

| Area | Hardening Measure |
|---|---|
| **Local GUI-Only 2FA Approvals** | Native Studio (`judeccaFIR gui`) 2FA approvals are strictly local GUI button actions; HTTP `/approve` and `/deny` endpoints are disabled and return **`403`**. |
| **Studio HTTP Guards** | Enforces a `Host` allowlist, blocks cross-origin `Origin` / `Sec-Fetch-Site` headers (**`403`**), and requires `Content-Type: application/json` (**`415`**). |
| **PIN Masking & Env-Only Secrets** | Masks PIN input in the UI and passes `JUDECCA_2FA_PIN` and `JUDECCA_FORGE_SEED` strictly via environment variables (never child `argv`). |
| **`O_NOFOLLOW` + Private `0700` `mkdtemp`** | Opens sensitive and temporary paths with `O_NOFOLLOW` inside `0700` private `mkdtemp` directories. |
| **`SOCK_CLOEXEC` / `FD_CLOEXEC` & Process-Group Timeouts** | Prevents descriptor inheritance across child builds and enforces process-group timeouts for clean child termination. |

## `v1.3.1` Security Hardening

| Area | Hardening Measure |
|---|---|
| **Local 2FA PIN (`JUDECCA_2FA_PIN`)** | Reads the local 2FA PIN from the `JUDECCA_2FA_PIN` environment variable instead of CLI arguments, preventing accidental exposure in process lists (`ps`) and shell history. |
| **Atomic `--enc-strings`** | Uses thread-safe atomic synchronization for `--enc-strings` runtime string decryption, eliminating data races in multithreaded binaries. |
| **Entry-Point `0xCC` Check** | Extends `--shield=max` / `--shield=stealth` software breakpoint (`0xCC` / INT3) inspection to the program entry point. |
| **`O_NOFOLLOW` & `/tmp` Cleanup** | Opens temporary and sensitive paths with `O_NOFOLLOW` to block symlink attacks and ensures deterministic cleanup of `/tmp` artifacts. |

## `v1.2.7–v1.2.8` Security Hardening

| Area | Hardening Measure |
|---|---|
| **HTTPS / TLS Client** | Enforces strict certificate and hostname verification via `SSL_VERIFY_PEER` and `SSL_set1_host` when loading `libssl` dynamically. |
| **`styx` Package Manager** | Adds Zip Slip protection (`E5001` via `tar -tvzf` archive entry pre-validation before extraction), lockfile digest verification (`E5002`), and safe argument termination (`git clone --`) to prevent option injection. |
| **WASM `--fir-shield` & `--web-out`** | Uses a non-exported Private Global 0, omits `main` and `fir_entry` exports, emits a brand-neutral `<title>Service</title>` and silent fail-closed `loader.js` under `--web-out --fir-shield`, applies responsive canvas defaults, and supports the encrypted `ui.enc` (AES-256-GCM) + user-configurable clipboard permission pattern. |
| **Dynamic FFI (`ffi_*`)** | Uses opaque 1-based handle tables for dynamically loaded libraries, preventing use-after-free, double-`dlclose`, and unintended `RTLD_DEFAULT` lookups. |
| **Built-in LSP 3.17 (`judeccaFIR lsp`)** | Enforces a JSON recursion depth cap (`64`) and a `32 MiB` maximum message size limit on incoming JSON-RPC frames. |
| **HTTP / `FIRL:` Lease Servers** | Rejects request smuggling (`Transfer-Encoding` and duplicate `Content-Length` headers), enforces a 5-second Slowloris deadline, binds OS CSPRNG nonces to client IP addresses, compares secrets in constant time (`fir_ct_eq`), and enforces per-IP rate limiting (HTTP `429`). |
| **Native Runtime & Temp Hygiene** | Uses volatile zero-wipe (`fir_secure_zero`) for `--fir-on-the-fly` buffers, C11 `_Atomic` synchronization for `pthread` shared state, and private `/tmp` directories created with `mkdtemp` (`0700`). |
