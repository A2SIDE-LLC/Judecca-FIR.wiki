[日本語](FIR2-Shield-and-Server-Lease-ja) · **English** · [한국어](FIR2-Shield-and-Server-Lease-ko)

# FIR2 Shield & Server Lease (`FIRL:` — `v1.2.6`)

`--fir` compiles JUDECCA programs into standalone, protected native executables for **Linux x86-64 (ELF64)**, **Windows x86-64 (PE32+ `.exe`)**, **AArch64 Linux (static ELF64)**, and **Apple Silicon macOS (ARM64 Mach-O 64-bit)** — emitted directly by pure `.jud` modules with **0% Rust and no LLVM, MinGW, or Xcode required**.

## FIR2 Protection Architecture

1. **Per-Function Encryption & Stack Wipe**: Every function payload is encrypted with **Speck128/128-CTR** and authenticated with a **64-bit Speck128 ARX MAC**. Functions are decrypted on demand into stack memory, executed, and wiped on return.
2. **4-Share Algebraic Key Splitting**: The decryption key is never stored as a contiguous literal; it is reconstructed at runtime from 4 algebraic shares.
3. **46-Handler Stateful MBA VM**: 23 VM operations × 2 polymorphic homophones = 46 shuffled handlers with `xorshift64*` rolling keystream state and Mixed Boolean-Arithmetic (MBA) expressions.
4. **Decoy Vaults**: Argument-dependent decoy functions are interwoven with real code.

## Building Cross-Platform Executables (`judeccaFIR 1.2.6`)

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

## `v1.2.6` On-the-Fly Wipe & Hardened Lease Options

### Native Volatile Wipe (`--fir-on-the-fly`) & WASM Shield (`--fir-shield`)
- **`--fir-on-the-fly`** (native `FIR2`): Enables strict on-the-fly decryption with volatile memory zero-wipe immediately after function execution.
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
Serve origin-pinned `FIRL:` leases to `--fir-shield` WebAssembly apps with SplitMix64 proof verification, IP-bound CSPRNG nonces, and a 3-second Slowloris timeout:
```bash
./judeccaFIR firl-web-serve \
  --bind 127.0.0.1:9444 \
  --key-hex "$KEY" \
  --origin https://app.example.com \
  --ttl 60 \
  --rate-limit 30
```
