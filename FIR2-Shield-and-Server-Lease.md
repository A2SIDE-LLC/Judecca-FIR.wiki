[日本語](FIR2-Shield-and-Server-Lease-ja) · **English** · [한국어](FIR2-Shield-and-Server-Lease-ko)

# FIR2 Shield & Server Lease (`FIRL:` — `v1.4.2`)

`--fir` compiles JUDECCA programs into standalone, protected native executables for **Linux x86-64 (ELF64)**, **Windows x86-64 (PE32+ `.exe`)**, **AArch64 Linux (static ELF64)**, and **Apple Silicon macOS (ARM64 Mach-O 64-bit)** (plus `--target wasm32 --fir-shield` for WebAssembly) — emitted directly by pure `.jud` modules with **0% Rust and no LLVM, MinGW, or Xcode required**.

## FIR2 Protection Architecture

```mermaid
flowchart TD
    SRC["Source (.jds / .j9) + forge-bind"] --> GATE["2FA Gate (--2fa-local TOTP+PIN / --2fa-discord / Studio 03 2FA)"]
    GATE --> BUILD["FIR2 Compiler (Speck128/128-CTR + 4-Share Key + 46-Handler MBA VM)"]
    BUILD --> BIN["Protected Binary (--shield=max|stealth + --enc-strings)"]
    BIN --> RUN{"Runtime Verification"}
    RUN -- "Online Lease OK (--fir-lease)" --> EXEC["On-Demand Decrypt -> Execute -> Stack Wipe"]
    RUN -- "Tamper / Debugger (0xCC / TracerPid)" --> DECOY["Silent Decoy Path"]
    RUN -- "Lease Missing / Expired" --> FAIL["Fail-Closed (exit 5)"]
```

1. **Per-Function Encryption & Stack Wipe**: Every function payload is encrypted with **Speck128/128-CTR** and authenticated with a **64-bit Speck128 ARX MAC**. Functions are decrypted on demand into stack memory, executed, and wiped on return.
2. **4-Share Algebraic Key Splitting**: The decryption key is never stored as a contiguous literal; it is reconstructed at runtime from 4 algebraic shares.
3. **46-Handler Stateful MBA VM**: 23 VM operations × 2 polymorphic homophones = 46 shuffled handlers with `xorshift64*` rolling keystream state and Mixed Boolean-Arithmetic (MBA) expressions.
4. **Decoy Vaults**: Argument-dependent decoy functions are interwoven with real code.

## Building Cross-Platform Executables (`judeccaFIR 1.4.2`)

| Target | Alias | Output Format |
|---|---|---|
| `linux-x86_64` (default) | — | Linux x86-64 ELF64 |
| `windows-x86_64` | — | Windows x86-64 PE32+ (`.exe`) |
| `aarch64-linux` | `linux-arm64` | AArch64 static Linux ELF64 (pure-JUDECCA ARM64 backend) |
| `aarch64-macos` | `macos-arm64` | Apple Silicon ARM64 Mach-O 64-bit (pure-JUDECCA ARM64 backend) |

### Linux x86-64 ELF64
```bash
./judeccaFIR build app.jds --fir -o app_linux
./app_linux
```

### Windows PE32+ `.exe` (Direct Cross-Compile on Linux — No MinGW Required)
```bash
./judeccaFIR build app.jds --fir --target windows-x86_64 -o app.exe
file app.exe
# app.exe: PE32+ executable for MS Windows 6.00 (console), x86-64, 2 sections
```

### AArch64 Static Linux ELF64 (`--target aarch64-linux` / `linux-arm64`)
```bash
./judeccaFIR build app.jds --fir --target aarch64-linux -o app_arm64_linux
# Alias: --target linux-arm64
file app_arm64_linux
# app_arm64_linux: ELF 64-bit LSB executable, ARM aarch64, version 1 (SYSV), statically linked
```

### Apple Silicon ARM64 Mach-O 64-bit (`--target aarch64-macos` / `macos-arm64`)
```bash
./judeccaFIR build app.jds --fir --target aarch64-macos -o app_arm64_macos
# Alias: --target macos-arm64
file app_arm64_macos
# app_arm64_macos: Mach-O 64-bit arm64 executable
```

## 2-of-2 Live Server Lease Binding (`firl-serve` + `--fir-lease`)

For online or licensed software where offline execution must be cryptographically impossible, bind the build to a live `FIRL:` TCP lease server:

### Step 1: Start the `FIRL:` Lease Server
```bash
KEY="$(printf '%02x' $(seq 1 32))"
./judeccaFIR firl-serve --bind 127.0.0.1:9443 --key-hex "$KEY" &
```

### Step 2: Build a Lease-Bound Executable
```bash
./judeccaFIR build app.jds --fir \
  --fir-lease 127.0.0.1:9443 \
  --fir-key-hex "$KEY" \
  -o app_leased
```

### Step 3: Verify Online Pass vs Offline Blocking
```bash
./app_leased; echo "server ON exit=$?"    # -> runs normally (e.g. exit=42)
# Stop firl-serve, then run again:
./app_leased; echo "server OFF exit=$?"   # -> exit=5 (denied; missing second key share)
```

- **Protocol Format**: `FIRL:` + 44-byte binary payload (`version`, `expires_at_unix`, `session_nonce`, `key_share`, `Speck128-MAC64`) hex-encoded.
- **Security Property**: Without a live, valid `FIRL:` response from the server holding the master key, the second key share does not exist anywhere in the binary.

## On-the-Fly Wipe & Hardened Lease Options

### Native Volatile Wipe (`--fir-on-the-fly`) & WASM Shield (`--fir-shield`)
- **`--fir-on-the-fly`** (native `FIR2`): Enables strict on-the-fly decryption with volatile memory zero-wipe (`fir_secure_zero`) immediately after function execution.
  ```bash
  ./judeccaFIR build app.jds --fir --fir-on-the-fly -o app_otf
  ```
- **`--fir-shield`** (`--target wasm32`): Opt-in WebAssembly Speck128/128 on-the-fly decryption with immediate zero-wipe of both linear memory and key registers (see [WebAssembly 1.0 & `.jjs`](WebAssembly-and-JJS)).
  ```bash
  ./judeccaFIR build examples/web_demo.jjs --target wasm32 --fir-shield --web-out dist_web
  ```

### Nonce-Enforced TCP Leases (`firl-serve --require-nonce`)
Require every TCP lease client to present a fresh session nonce to prevent replay:
```bash
./judeccaFIR firl-serve --bind 127.0.0.1:9443 --key-hex "$KEY" --require-nonce
```

### Browser-Facing Web Lease Server (`firl-web-serve`)
Serve origin-pinned `FIRL:` leases to `--fir-shield` WebAssembly apps with SplitMix64 proof verification, OS CSPRNG IP-bound nonces, HTTP/FIRL smuggling rejection, constant-time `fir_ct_eq`, per-IP rate limiting (HTTP `429`), and a 5-second Slowloris deadline:
```bash
./judeccaFIR firl-web-serve \
  --bind 127.0.0.1:9444 \
  --key-hex "$KEY" \
  --origin https://app.example.com \
  --ttl 60 \
  --rate-limit 30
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
- **Local Offline 2FA (`forge-2fa-init` + `--2fa-local`)**: Initializes an offline OTP key file combining **RFC 6238 TOTP** with a **10,000-round PIN HMAC-SHA256** key derivation.
  ```bash
  # Initialize the offline TOTP + 10,000-round PIN HMAC-SHA256 OTP key file
  ./judeccaFIR forge-2fa-init

  # Require local offline 2FA verification (pass PIN via JUDECCA_2FA_PIN env var)
  ./judeccaFIR build app.jds --fir --2fa-local -o app_2fa
  ```
- **Native Studio Live 2FA & Offline QR (`judeccaFIR gui`, `v1.3.3`–`v1.4.0`)**:
  - **`03 2FA` tab**: Built-in approval listener compatible with `--2fa-discord 127.0.0.1:19455` (1-click **Approve / Deny** + Active Forge Share Seed Rotator).
  - **`04 OTP & QR` tab**: Generates 100% offline **ISO/IEC 18004 QR codes** for Google Authenticator / Authy / 1Password and includes a **live 6-digit TOTP verifier**.
- **Discord Bot 2FA (`--2fa-discord` + `tools/judecca_discord_2fa_bot.py`)**: Pairs the compiler with the bundled Discord 2FA companion bot (`tools/judecca_discord_2fa_bot.py`) for interactive out-of-band approval.
  ```bash
  # Run the companion Discord 2FA bot
  python3 tools/judecca_discord_2fa_bot.py

  # Require Discord 2FA approval during protected builds
  ./judeccaFIR build app.jds --fir --2fa-discord -o app_discord_2fa
  ```

### 3. Shield Profiles (`--shield=max` / `--shield=stealth`) & String Encryption (`--enc-strings`)
Opt-in compile-time and runtime hardening profiles for native protected binaries:
- **`--enc-strings`**: Encrypts string literals at compile time with XOR masking so plaintext strings are not exposed statically in the output binary.
- **`--shield=max` / `--shield=stealth`**: Combines `--enc-strings` with a runtime **`0xCC` (INT3) breakpoint** and Linux **`TracerPid`** debugger guard. When active inspection or patching is detected, execution silently diverts into a **silent decoy** path instead of printing a diagnostic banner.
```bash
./judeccaFIR build app.jds --fir --shield=max -o app_max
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

## Honest Threat Model & Security Boundaries Matrix

Judecca FIR is designed to eliminate low-effort static extraction, unauthorized redistribution, and accidental leaks — not to claim impossible guarantees against an attacker who owns the client hardware and kernel. Use the matrix below to choose the right controls for your deployment:

| Threat Scenario | Outcome | Active Controls | Operational Guidance |
|---|---|---|---|
| **Offline static analysis** (IDA, Ghidra, `strings`, generic unpackers) | **Blocked** | `--fir` + `--shield=max` + `FIRL:` 2-of-2 | Per-function Speck128/128-CTR encryption, 4-share key splitting, 46-handler MBA VM, XOR-encrypted strings (`--enc-strings`), and a server-held second key share prevent offline static recovery. |
| **Source code theft without personal compiler seed** | **Silent decoy** | `forge-bind` + Personal Forge `.j9` | Without the owner's 256-bit forge key/seed, nonlinear `SplitMix64` bindings and sealed `.j9` artifacts execute or unseal into plausible decoy logic with no diagnostic warning. |
| **Source + compiler binary theft** | **Blocked without 2FA** | `--2fa-local` (TOTP + PIN) / `--2fa-discord` (1-time 2-of-2 approval + alert) | Protected builds fail closed unless verified via offline RFC 6238 TOTP + 10,000-round PIN HMAC-SHA256 (`--2fa-local`) or interactive out-of-band Discord approval (`--2fa-discord`, which alerts the owner). |
| **Unauthorized web cloning** (`wget`, mirror, cross-origin embed) | **Silent decoy (`4040`)** | `--fir-shield` + `firl-web-serve` + `ui.enc` + strict CSP | Origin-pinned `firl-web-serve` rejects foreign `Origin` headers; `--fir-shield` / `fir_decoy_guard` silently diverts clones to decoy code `4040` without decrypting `ui.enc` (AES-256-GCM); strict CSP blocks script injection. |
| **Authorized user with kernel / hypervisor / hardware debugger** | **Cost-amplified only** | `--fir-on-the-fly` + `--shield=max` (`0xCC`/`TracerPid`) + `poly-vm` | **Never assume 100% mathematical impossibility on a client CPU.** These layers raise reverse-engineering effort and shorten plaintext residency, but irreplaceable secrets, billing logic, and authoritative state must remain on a server-side API. |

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
