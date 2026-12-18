[日本語](FIR2-Shield-and-Server-Lease-ja) · **English** · [한국어](FIR2-Shield-and-Server-Lease-ko)

# FIR2 Shield & Server Lease (`FIRL:` — `v1.4.6`)

`--fir` compiles JUDECCA programs into standalone, protected native executables for **Linux x86-64 (ELF64)** (plus `--target wasm32 --fir-shield` for WebAssembly). For non-Linux native targets — **Windows x86-64 (PE32+ `.exe`)**, **AArch64 Linux (static ELF64)**, and **Apple Silicon macOS (ARM64 Mach-O 64-bit)** — the compiler currently emits valid container/file-format outputs at an **experimental/stub** level and **rejects them by default unless `--allow-experimental-stub` is explicitly passed** (as of `v1.4.4`); full runtime verification is focused on Linux x86-64 and WASM32. The compiler core uses **0% Rust and 0 LLVM**; native Linux `--fir` builds lower code to temporary C (`0600`) and compile it using the system `cc` (e.g., GCC/Clang) with `-fno-ident -Wl,--build-id=none` (as of `v1.4.3`).

## FIR2 Protection Architecture

```mermaid
flowchart TD
    SRC["Source (.jds / .j9) + forge-bind"] --> GATE["2FA Gate (--2fa-local TOTP+PIN / --2fa-discord / Studio 03 2FA)"]
    GATE --> BUILD["FIR2 Container + --shield=max (46-Handler Poly-VM + MBA)"]
    BUILD --> BIN["Protected Binary (--shield=max|stealth + --enc-strings)"]
    BIN --> RUN{"Runtime Verification"}
    RUN -- "Online Lease OK (--fir-lease)" --> EXEC["Decode Whole-Blob -> Execute -> Wipe"]
    RUN -- "Tamper / Debugger (0xCC / TracerPid)" --> DECOY["Silent Decoy Path"]
    RUN -- "Lease Missing / Expired" --> FAIL["Fail-Closed (exit 5)"]
```

1. **Encrypted Whole-Blob `FIR2` Container & Wipe**: `--fir` wraps the payload in an encrypted **whole-blob `FIR2` container** (decoded and wiped after execution; **not** yet per-function decryption).
2. **4-Share Key Splitting**: The container key is split into 4 algebraic shares and reconstructed at runtime rather than stored as one contiguous literal.
3. **46-Handler Polymorphic Stack-VM (`--with-stdlib --shield=max`)**: Runs **only** on the `--with-stdlib --shield=max` C path (**not** standalone `--fir`). Eligible functions are lowered into a per-build randomized **46-handler polymorphic stack-VM** (permuted opcodes + XOR-stream-masked bytecode via `fir_poly_vm_build_map`) with **MBA (Mixed Boolean-Arithmetic)** and `volatile` split-constant encoding so raw constants do not appear as plain immediates in `.text`/`.rodata`. Expect roughly **~21× runtime overhead** on tight arithmetic loops (measured in independent `v1.4.3` testing).
4. **Decoy Paths**: Argument- and check-dependent decoy functions are interwoven with real code.

## Building Cross-Platform Executables (`judeccaFIR 1.4.6`)

| Target | Alias | Output Format | Status |
|---|---|---|---|
| `linux-x86_64` (default) | — | Linux x86-64 ELF64 | Runtime-verified |
| `windows-x86_64` | — | Windows x86-64 PE32+ (`.exe`) | Experimental / stub (requires `--allow-experimental-stub`) |
| `aarch64-linux` | `linux-arm64` | AArch64 static Linux ELF64 | Experimental / stub (requires `--allow-experimental-stub`) |
| `aarch64-macos` | `macos-arm64` | Apple Silicon ARM64 Mach-O 64-bit | Experimental / stub (requires `--allow-experimental-stub`) |

### Linux x86-64 ELF64
```bash
./judeccaFIR build app.jds --fir -o app_linux
./app_linux
```

### Windows PE32+ `.exe` (Experimental / Stub Container Output)
```bash
./judeccaFIR build app.jds --fir --target windows-x86_64 --allow-experimental-stub -o app.exe
file app.exe
# app.exe: PE32+ executable for MS Windows 6.00 (console), x86-64, 2 sections
```

### AArch64 Static Linux ELF64 (`--target aarch64-linux` / `linux-arm64`)
```bash
./judeccaFIR build app.jds --fir --target aarch64-linux --allow-experimental-stub -o app_arm64_linux
# Alias: --target linux-arm64
file app_arm64_linux
# app_arm64_linux: ELF 64-bit LSB executable, ARM aarch64, version 1 (SYSV), statically linked
```

### Apple Silicon ARM64 Mach-O 64-bit (`--target aarch64-macos` / `macos-arm64`)
```bash
./judeccaFIR build app.jds --fir --target aarch64-macos --allow-experimental-stub -o app_arm64_macos
# Alias: --target macos-arm64
file app_arm64_macos
# app_arm64_macos: Mach-O 64-bit arm64 executable
```

## Live Server Lease Binding (`firl-serve` + `--fir-lease`)

To gate execution on a live `FIRL:` TCP lease server (protecting against casual offline reuse), bind the build to `firl-serve` (which runs a non-blocking concurrent `poll()` loop with idle timeouts as of `v1.4.4` to mitigate idle-connection DoS; as of `v1.4.5`, `--allow-legacy-lease` is removed so unauthenticated legacy leases are disallowed and passing the flag returns exit code `2`):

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
- **Deployment & Scope Note**: The current protocol targets **loopback / TLS-proxy deployment** and protects against casual offline reuse (offline or expired runs fail closed with exit code `5`). It does **not** by itself prevent an attacker who captures a valid lease or dumps memory during an authorized run; a future redesign (user-bound authentication + non-static key shares) is planned for stronger online-only guarantees.

## On-the-Fly Wipe & Hardened Lease Options

### Native Volatile Wipe (`--fir-on-the-fly`) & WASM Shield (`--fir-shield`)
- **`--fir-on-the-fly`** (native `FIR2`): Wipes the decoded whole-blob buffer with volatile zero-wipe (`fir_secure_zero`) immediately after execution (note: `FIR2` is currently a whole-blob container, not yet per-function decryption).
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
Serve origin-pinned `FIRL:` leases to `--fir-shield` WebAssembly apps with keyed **HMAC-SHA256** `/lease` proof verification (using `FIRL_PROOF_SECRET` / `--proof-secret` / ephemeral CSPRNG; unauthenticated proofs are rejected as of `v1.4.4`), OS CSPRNG IP-bound nonces, HTTP/FIRL smuggling rejection, constant-time `fir_ct_eq`, per-IP rate limiting (HTTP `429`; ignores spoofed `X-Forwarded-For` / `CF-Connecting-IP` unless proxy trust is explicitly enabled on loopback), and a 5-second Slowloris deadline:
```bash
./judeccaFIR firl-web-serve \
  --bind 127.0.0.1:9444 \
  --key-hex "$KEY" \
  --origin https://app.example.com \
  --ttl 60 \
  --rate-limit 30
```

> **`v1.4.5` `--web-out` `loader.js` note**: Legacy `proofMix` has been removed. `loader.js` now fetches signed proofs (or proxied leases) from `/api/lease-proof` (override via `window.__JUDECCA_LEASE_PROOF_URL__`, using `credentials: 'include'`). Keep `FIRL_PROOF_SECRET` strictly on the authenticated backend and **never** embed it in browser JS.
>
> **`v1.4.6` `lease_proxy_example.py` note**: Emitted whenever `--fir-lease` is configured (including `--fir-shield` builds). It defaults to `127.0.0.1:19460`, refuses to start without both `FIRL_PROOF_SECRET` and `SESSION_TOKEN`, and verifies Bearer/cookie auth in constant time (`401` otherwise). Do **not** serve it from a public webroot.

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
- **Local Offline 2FA (`forge-2fa-init` + `--2fa-local`)**: Initializes an offline OTP key file combining **RFC 6238 TOTP** with a **10,000-round PIN HMAC-SHA256** key derivation (enforcing a minimum PIN length of **8 characters** as of `v1.4.4`; in `v1.4.5`, also rejects repeated/sequential PINs and requires either ≥12 characters or ≥2 character classes, logging a warning when unlocking legacy `<8`-char OTP key files; as of `v1.4.6`, also rejects common predictable patterns such as `password*`, `qwerty*`, `abcd1234`, and `123456*`).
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
Opt-in compile-time and runtime hardening profiles for native protected binaries:
- **`--enc-strings`**: Encrypts string literals at compile time with XOR masking so plaintext strings are not exposed statically in the output binary.
- **`--shield=max` / `--shield=stealth`**: On the `--with-stdlib` C path (**not** standalone `--fir`), lowers eligible functions into the per-build randomized **46-handler polymorphic stack-VM** (permuted opcodes + XOR-stream-masked bytecode via `fir_poly_vm_build_map`) with **MBA (Mixed Boolean-Arithmetic)** and `volatile` split-constant encoding, combined with `--enc-strings` and runtime **`0xCC` (INT3) breakpoint** / Linux **`TracerPid`** checks. When active inspection or patching is detected, execution silently diverts into a decoy path. Adds roughly **~21× runtime overhead** on tight arithmetic loops (measured in independent `v1.4.3` testing).
```bash
./judeccaFIR build app.jds --with-stdlib --shield=max -o app_max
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
| **Offline static analysis** (IDA, Ghidra, `strings`, automated scanners) | **Cost-raised (static) / Gated with lease** | `--fir` / `--with-stdlib --shield=max` + `FIRL:` lease | Encrypted whole-blob `FIR2` container, 4-share key splitting, 46-handler polymorphic stack-VM (`fir_poly_vm_build_map`, on `--with-stdlib --shield=max` only), MBA + `volatile` split constants, and XOR-encrypted strings (`--enc-strings`) raise casual static/automated reversing cost so raw constants do not appear as plain immediates in `.text`/`.rodata`. Note: **offline `--fir` and `--shield=max` binaries can still be statically unpacked/devirtualized without execution**, because decryption keys/masks reside inside the binary and the compiler's permutation algorithm is open-source. |
| **Source code theft without 256-bit `--seed`** | **Silent decoy** | `forge-bind` + Personal Forge `.j9` | The published release binary is identical for all users; uniqueness comes from the 256-bit `--seed` (or a local rebuild). Without the matching seed, sealed `.j9` files (using HMAC-SHA256 nonces in `v1.4.3`) silently compile/unseal into the decoy logic during `build`/`run`. |
| **Source + compiler binary theft** | **Blocked without 2FA** | `--2fa-local` (TOTP + PIN) / `--2fa-discord` (1-time approval + alert) | Protected builds fail closed unless verified via offline RFC 6238 TOTP + 10,000-round PIN HMAC-SHA256 (`--2fa-local`) or interactive out-of-band Discord approval (`--2fa-discord`, which alerts the owner). |
| **Unauthorized web cloning** (`wget`, mirror, cross-origin embed) | **Silent decoy (`4040`)** | `--fir-shield` + `firl-web-serve` + `ui.enc` + strict CSP | Origin-pinned `firl-web-serve` rejects foreign `Origin` headers; `--fir-shield` / `fir_decoy_guard` silently diverts clones to decoy code `4040` without decrypting `ui.enc` (AES-256-GCM); strict CSP blocks script injection. |
| **Determined attacker with dynamic analysis / memory dumping / debugger** | **Cost-amplified only** | `--fir-on-the-fly` + `--with-stdlib --shield=max` (`0xCC`/`TracerPid`) + `poly-vm` | **Any self-contained offline binary executes in user space.** Determined attackers with dynamic analysis or memory dumping can still inspect runtime behavior, and **offline `--fir` and `--shield=max` binaries can also be statically unpacked/devirtualized without execution** (keys/masks reside inside the binary and the permutation algorithm is open-source). `--shield=max` raises casual static/automated reversing cost (at roughly **~21× runtime overhead** on tight arithmetic loops, measured in independent `v1.4.3` testing) rather than providing mathematically unbreakable DRM; keep irreplaceable secrets, billing logic, and authoritative state on a server-side API. |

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
