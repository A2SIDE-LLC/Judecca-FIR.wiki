[日本語](WebAssembly-and-JJS-ja) · **English** · [한국어](WebAssembly-and-JJS-ko)

# WebAssembly 1.0 (`--target wasm32`) & `.jjs` Web Frontend (`v1.6.0`)

`judeccaFIR 1.6.0` provides **WebAssembly 1.0 (`.wasm`)** as the **5th native compilation target** alongside Linux x86-64 ELF64, Windows PE32+ `.exe`, ARM64 Linux ELF64, and Apple Silicon ARM64 Mach-O — plus a JavaScript-friendly **`.jjs`** web frontend (and full Mode B spawned derivative language support via [Variant Forge](Variant-Forge)), one-command **`--web-out <dir>`** browser bundler, `--forge-seed` **3 WASM constant-splitting families** (`F0` XOR, `F1` ADD/SUB, `F2` mixed XOR+ADD) & **`v1.6.0` Variant Forge custom wire/container magics**, Tier 2 **`--fir-shield` Streaming V5 (`FWM5` X25519 `.firwasm` + 233 B decoy-only `app.wasm` + 128-bit Tardos collusion-resistant watermarking, `session_key` never sent in JSON) + `firl-web-serve` V5**, and Tier 3 **`--target wasm32 --fir-enclave` (`POST /rpc` with `v1.6.0` adaptive probe lockout `--enclave-probe-limit`, 0 secret bytes in browser)**.

---

## 1. Zero-Rust / Zero-LLVM / Zero-Emscripten WASM 1.0 Emitter

Judecca FIR emits standard **WebAssembly 1.0** binary modules directly from its pure `.jud` compiler backend:

- **Zero external toolchains**: No Rust (`wasm32-unknown-unknown` / `wasm-pack`), no LLVM, no Emscripten, no `wasm-ld`, and no Node/npm bundler required.
- **Tiny binaries**: Typical modules compile directly to **~455 B – 955 B** `.wasm` binaries.
- **Target aliases**: Pass `--target wasm32`, `--target wasm`, or `--target wasm32-unknown-unknown`.
- **Dual syntax support**: Compile either standard Rust-style **`.jds`** or JS-friendly **`.jjs`** source files to `.wasm`.

```bash
# Emit a standalone ~455 B–955 B WebAssembly 1.0 binary from .jds
./judeccaFIR build examples/wasm_math.jds --target wasm32 -o wasm_math.wasm

# Accepted target aliases:
#   --target wasm32
#   --target wasm
#   --target wasm32-unknown-unknown
```

---

## 2. `.jjs` JS-Friendly Web Syntax

Alongside `.jds`, `judeccaFIR 1.6.0` accepts **`.jjs`** files written in clean, JavaScript-familiar syntax that compiles straight into WebAssembly 1.0:

- **Declarations & Functions**: `function name(a, b) { ... }`, `let x = ...;`, `const C = ...;`
- **Control Flow**: `if (...) { ... } else { ... }`, `while (...) { ... }`, `for (let i = 0; i < n; i = i + 1) { ... }`

### Built-in Web, Canvas 2D & Security Intrinsics

| Built-in | Signature | Description |
|---|---|---|
| `web_clear` | `web_clear(rgb)` | Clears the `<canvas>` with a 24-bit RGB hex color (e.g. `0x0b1020`) |
| `web_rect` | `web_rect(x, y, w, h, rgb)` | Draws a filled rectangle at `(x, y)` with size `(w, h)` and 24-bit RGB color |
| `web_circle` | `web_circle(x, y, r, rgb)` | (`v1.4.0`) Draws a filled circle centered at `(x, y)` with radius `r` and 24-bit RGB color |
| `web_line` | `web_line(x1, y1, x2, y2, w, rgb)` | (`v1.4.0`) Strokes a line segment from `(x1, y1)` to `(x2, y2)` with stroke width `w` and 24-bit RGB color |
| `web_tri` | `web_tri(x1, y1, x2, y2, x3, y3, rgb)` | (`v1.4.0`) Draws a filled triangle across three vertices with 24-bit RGB color |
| `web_alpha` | `web_alpha(a_255)` | (`v1.4.0`) Sets global Canvas 2D opacity (`0` = fully transparent, `255` = fully opaque) for subsequent draw calls |
| `web_log` | `web_log(value)` | Logs a 64-bit integer value to the browser / host console |
| `web_domain_hash` | `web_domain_hash() -> u64` | Returns the 64-bit FNV-1a hash of the active browser hostname |
| `web_arr_set` | `web_arr_set(idx, val)` | (`v1.2.9`) Writes a 64-bit value into the 4096-slot bounds-checked array in WASM linear memory (`4096..36856`) |
| `web_arr_get` | `web_arr_get(idx) -> u64` | (`v1.2.9`) Reads a 64-bit value from the 4096-slot bounds-checked array in WASM linear memory (`4096..36856`) |
| `web_slot_add` | `web_slot_add(slot, delta) -> u64` | (`v1.2.9`) Performs read-modify-write addition (`slot += delta`) on a state slot |
| `fir_decoy_guard` | `fir_decoy_guard(expected_hash) -> u64` | Returns `1` if the active domain hash matches `expected_hash`, or `0` silently otherwise |
| `fir_forge_id` | `fir_forge_id() -> u64` | Returns the 64-bit Personal Forge (`FIRF1`) identifier baked into this `.wasm` build |

### `v1.4.0` 2D Canvas Primitives Example (`web_circle`, `web_line`, `web_tri`, `web_alpha`)

```js
function draw_badge() {
    web_clear(0x0b1020);
    web_alpha(255);
    web_tri(160, 40, 260, 200, 60, 200, 0x38bdf8);   // solid cyan triangle
    web_line(60, 220, 260, 220, 4, 0xf59e0b);        // 4px gold underline
    web_alpha(140);                                  // ~55% translucency
    web_circle(160, 145, 52, 0xe2e8f0);              // translucent halo circle
    web_alpha(255);
}
```

### Automatic Host Input Slots, WebGL2 & Custom Section (`v1.2.9`)

- **Automatic mouse & keyboard host input bindings**: `loader.js` automatically mirrors browser pointer and keyboard state into fixed state slots readable from `.jjs`/WASM:
  - `slot 2` = `mouse_x`
  - `slot 3` = `mouse_y`
  - `slot 12` = `last_key_code`
  - `slot 13` = `mouse_down`
- **Opt-in WebGL2 rendering**: Set `window.FIR_WEBGL2 = true` before loading `loader.js` to use the WebGL2 rendering path instead of the default Canvas 2D context.
- **W3C WASM Custom Section (`"judecca.note"`)**: Pass `--embed-note <text>` or `--embed-note-file <path>` when building `--target wasm32` to attach a standard W3C WebAssembly custom section named `"judecca.note"` for neutral build metadata or license text without affecting execution.

---

## 3. `--web-out <dir>` Browser Bundle Generator

Use `--web-out <dir>` with `--target wasm32` to emit a complete, ready-to-serve browser bundle in a single command:

```bash
./judeccaFIR build examples/web_demo.jjs --target wasm32 --web-out dist_web
```

This generates three minimal, zero-dependency files inside `dist_web/`:

| File | Purpose |
|---|---|
| `app.wasm` | The compiled WebAssembly 1.0 binary (~455 B – 955 B) |
| `loader.js` | Minimal browser loader wiring Canvas 2D (`web_clear`, `web_rect`), `web_log`, and `web_domain_hash` host imports to `fir_entry(domain_hash)` |
| `index.html` | Minimal `<canvas>`-only host page that boots `loader.js` |

Serve locally with any static HTTP server:

```bash
python3 -m http.server -d dist_web 8080
# Open http://localhost:8080 in your browser
```

---

## 4. Personal Forge (`FIRF1`) & Silent Domain-Bound Decoy Gate

### Per-Build Unique `.wasm` (`JUDECCA_FIR_FORGE_KEY` & `fir_forge_id()`)

Every WebAssembly build integrates with **Personal Forge (`FIRF1`)**:

- Set `--seed` / `JUDECCA_FIR_FORGE_KEY` (64 hex characters / 256-bit key) at build time to apply per-build constant obfuscation and embed a builder-specific identity. Under `--fir-shield` in `v1.4.7`, omitting `--seed` automatically generates a random `/dev/urandom` `forge_id`.
- As of **`v1.4.12`**, compiling with a **`--forge-seed`** forged private compiler (`./my_judeccaFIR`) additionally bakes one of **3 WASM constant-splitting families** (`F0` XOR, `F1` ADD/SUB, `F2` mixed XOR+ADD) directly into the compiler's WASM emitter (see [Personal Forge (FIRF1)](Personal-Forge)).
- Two builds of the exact same `.jds` / `.jjs` source with different `JUDECCA_FIR_FORGE_KEY` values produce **cryptographically distinct `.wasm` binaries** with identical runtime behavior.
- Call `fir_forge_id()` inside your WebAssembly module to read the active build's forge fingerprint.

```bash
JUDECCA_FIR_FORGE_KEY="0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef" \
  ./judeccaFIR build examples/web_demo.jjs --target wasm32 --web-out dist_web
```

### Silent Domain-Bound Decoy Gate (`fir_entry` & `fir_decoy_guard`)

`loader.js` hashes `window.location.hostname` (FNV-1a 64-bit) and passes it into the exported `fir_entry(domain_hash)` entry point. Inside your code, `fir_decoy_guard(expected_hash)` checks the bound domain without throwing errors, printing warnings, or alerting reverse engineers:

- **Authorized domain** (e.g. `"localhost"` = `0xdb3f053403ad937a`): `fir_decoy_guard` returns `1` and renders the real application.
- **Unauthorized / cloned domain**: `fir_decoy_guard` silently returns `0`, letting your code render a plausible decoy pattern and return a decoy status code with zero exceptions.

---

## 5. Tier 2 WASM Shield V5 (`--fir-shield`), `firl-web-serve` V5 & Tier 3 `--fir-enclave` (`v1.6.0`)

### Tier 2 — `--fir-shield` Streaming V5 (233 B Decoy-Only `app.wasm` + `FWM5` X25519 `.firwasm` + 128-Bit Tardos Watermark)

In **`v1.4.7`–`v1.6.0`**, `--target wasm32 --fir-shield` eliminates client-side decryption keys completely (**zero decryption key bytes in browser files**; when built with a `.jvar` Variant Forge compiler, the `FWM5` magic & header layout are replaced with private `.jvar`-derived wire/container magics and `hdr_perm` `0..5`):

- **233 B Decoy-Only `app.wasm`**: `app.wasm` shipped to unauthenticated browsers contains **zero user functions and zero user code** — re-exporting `main` or patching 1 byte of `global 0` is impossible because the real module does not exist inside `app.wasm`.
- **Server-Hosted `.firwasm` (`FWM5`, `v1.4.11`+)**: Emits a signed `.firwasm` bundle hosted on `firl-web-serve` (no static `payload.enc` in public webroot) with **split/obfuscated WASM constants** (using one of **3 baked constant-splitting families** `F0` XOR / `F1` ADD/SUB / `F2` mixed XOR+ADD when compiled with a `v1.4.12` `--forge-seed` compiler). `loader.js` and `firl-web-serve` perform **ephemeral X25519 key exchange** (`session_key` is NEVER sent in the HTTP `/lease` JSON response — saved HAR/proxy logs cannot decrypt offline; `Cache-Control: no-store`; static `K_bin` is never transmitted).
- **128-Bit Tardos Collusion-Resistant Watermark (`firl-trace-watermark`, `v1.4.16`)**: `firl-web-serve` embeds **128 live Tardos secret-pair fingerprint sites** into the `.wasm` in server RAM (upgrading `v1.4.11`'s per-user live 10-byte SLEB128 split-constant watermark). Even when two colluding customers (Alice + Bob) diff their copies and wipe/scramble every differing byte while preserving execution, the ~64 identical positions survive intact and `judeccaFIR firl-trace-watermark` attributes both single leakers and 2-user colluders via integer Z-score (`Z >= +3.80σ`, zero `libm`, zero false accusations across innocent users).
- **Random `forge_id`**: When `--seed` is omitted, `v1.4.7` generates a fresh random `/dev/urandom` `forge_id` per build.
- **Brand-neutral & silent fail-closed bundle**: `--web-out --fir-shield` emits a brand-neutral `<title>Service</title>`, responsive `<canvas>` defaults, and a silent fail-closed `loader.js` with no diagnostic leaks on rejection, plus optional encrypted `ui.enc` (AES-256-GCM).

```bash
./judeccaFIR build examples/web_demo.jjs --target wasm32 --fir-shield --web-out dist_web
./judeccaFIR firl-trace-watermark --dump leaked.wasm --key-hex "$KEY" --user-tokens-file users.txt
```

> **Honest caveat (Tier 2):** Local RAM execution can still be dumped by a determined *authorized* user with custom browser/DevTools tooling. 128-bit Tardos watermarking provides collusion-resistant leak attribution (`firl-trace-watermark` attributes single leakers and 2-user colluders via `Z >= +3.80σ`) to revoke the leaking `user_id`(s); when secret logic must never enter browser RAM at all, use **Tier 3 (`--target wasm32 --fir-enclave` / `POST /rpc`)** below.

### `firl-web-serve` V5 (Browser-Facing Streaming V5 & Tier 3 `POST /rpc` Enclave)

Pair `--fir-shield` with `firl-web-serve` V5 to stream X25519-encrypted, per-user watermarked `FWM5` `.firwasm` modules behind authenticated `/api/lease-proof`, and optionally host Tier 3 `.firsrv` v3 bundles over `POST /rpc`:

```bash
KEY="$(printf '%02x' $(seq 1 32))"
./judeccaFIR firl-web-serve \
  --bind 127.0.0.1:9444 \
  --key-hex "$KEY" \
  --origin https://app.example.com \
  --ttl 60 \
  --rate-limit 30
```

- **`--origin <origin>`**: Strict CORS / `Origin` header enforcement so unauthorized origins cannot obtain leases.
- **`--ttl <seconds>`**: Short lease expiration window.
- **`--rate-limit <req/min>`**: Per-IP rate limiting (returns HTTP `429`) to throttle automated scraping.
- **Hardening (`v1.2.7–v1.6.0`)**: Rejects HTTP/FIRL request smuggling (`Transfer-Encoding` and duplicate `Content-Length`), enforces a **5-second Slowloris deadline**, requires a keyed **HMAC-SHA256** `/lease` proof (`FIRL_PROOF_SECRET` / `--proof-secret` / ephemeral CSPRNG; unauthenticated proofs rejected as of `v1.4.4`) with separate domain strings for `/lease` (`"JUDECCA-WEB-LEASE-V3\0"`) vs `POST /rpc` (`"JUDECCA-WEB-RPC-V3\0"`) as of `v1.4.9`, issues **OS CSPRNG IP-bound nonces**, ignores spoofed `X-Forwarded-For` / `CF-Connecting-IP` unless loopback proxy trust is explicitly enabled, enforces **per-`user_id` RPC rate limits + rapid enumeration anomaly alerts** (`v1.4.11`) plus **`v1.6.0` adaptive probe lockout (`--enclave-probe-limit N`, default `32`/60s, returning HTTP `429` on unique-argument sweeps without penalizing normal repeated calls)**, and compares secrets using constant-time **`fir_ct_eq`**.
- **Backend proof endpoint (`v1.4.5` `--web-out` `loader.js`)**: Legacy `proofMix` is removed. `loader.js` fetches signed proofs (or proxied leases) from `/api/lease-proof` (override via `window.__JUDECCA_LEASE_PROOF_URL__`, `credentials: 'include'`). `FIRL_PROOF_SECRET` must stay strictly on your authenticated backend and must **never** be embedded in browser JS.
- **Lease proxy example (`v1.4.6`–`v1.6.0` `lease_proxy_example.py`)**: Emitted whenever `--fir-lease` is configured (including `--fir-shield` builds). Defaults to `127.0.0.1:19460`, verifies Bearer/cookie auth in constant time (`401` otherwise), requires a mandatory matching `Origin` header (`403` when missing or mismatched) plus explicit per-user `bin_id` binding (`SESSION_TOKENS` or `SESSION_TOKEN` + `ALLOWED_BIN_IDS`) as of `v1.4.8`, runs on `ThreadingHTTPServer` (`v1.4.9`), and enforces a strict `3.0 s` total-request wall-clock deadline (defeating distributed slow-drip exhaustion), `MAX_PER_IP = 4`, and per-token `:lease` / `:rpc` scope separation. Do **not** serve it from a public webroot.
- **Tier 3 — Server-Side Web Remote Enclave (`--target wasm32 --fir-enclave` + `firl-web-serve` `POST /rpc`, `v1.4.10`–`v1.6.0`)**: Ships a decoy `app.wasm` + RPC `loader.js`. Compiles pure secret functions into a `0600` `HMAC-SHA256`-signed `.firsrv` v3 bytecode bundle (`--enclave-sign-key-hex` / `FIRL_ENCLAVE_KEY_HEX`; auto-generated keys require `--key-out <path>` (`0600`) by default unless `--print-key-unsafe` is passed; legacy v1 removed and unsigned v2 rejected unless `--allow-unsigned-enclave`; `FIR_ENCLAVE_FLAG_PUBLIC` export allowlist customized at build time via `--enclave-export <fn1,fn2>` and optionally narrowed further on the server via `--allow-fn <id>`, which intersects with public exports and never widens private functions) executed on `firl-web-serve` inside a **zero-syscall, 1M-instruction fuel-limited sandbox** behind `"JUDECCA-WEB-RPC-V3\0"` session-HMAC-authenticated `POST /rpc` stubs with **per-`user_id` RPC rate limits, rapid enumeration anomaly alerts & `v1.6.0` adaptive probe lockout (`--enclave-probe-limit N`, default `32`/60s, HTTP `429`)**. **0 bytes of the secret functions** ever reach the browser, preventing extraction even by an authorized user inspecting browser RAM or DevTools. *(Honest caveat: `--enclave-probe-limit` hardens against unique-argument oracle scraping, but functions with a tiny input domain such as a single `u8` argument remain mathematically small — design enclave interfaces around wide inputs/context and rate limits.)*
- For native Tier 2 Watermarked Streaming V5 (`firl-serve` + `firl-keygen` + `firl-trace-watermark`) and Tier 3 `--fir-enclave`, see [3-Tier Security, Streaming V5 & Enclave](FIR2-Shield-and-Server-Lease).

---

## 6. Pure Examples

### Example A: Pure `.jds` Math Module (`examples/wasm_math.jds`)

Computes `fib(20)` and a deterministic bitwise checksum in pure `.jds`, emitting a compact `.wasm` binary with zero Rust and zero LLVM:

```jds
// JUDECCA FIR - Pure .jds WebAssembly 1.0 Math Demo
// Computes Fibonacci(20) + deterministic bitwise checksum with zero Rust / zero LLVM.

fn fib(n: u64) -> u64 {
    if n <= 1 {
        return n;
    }
    let mut a: u64 = 0;
    let mut b: u64 = 1;
    let mut i: u64 = 2;
    while i <= n {
        let next: u64 = a + b;
        a = b;
        b = next;
        i = i + 1;
    }
    return b;
}

fn checksum(limit: u64) -> u64 {
    let mut acc: u64 = 0;
    let mut i: u64 = 1;
    while i <= limit {
        let term: u64 = (i * i) ^ (i << 3);
        acc = (acc + term) & 0xffff;
        i = i + 1;
    }
    return acc;
}

fn main() -> u64 {
    let f20: u64 = fib(20);
    let chk: u64 = checksum(16);
    let result: u64 = f20 * 1000 + chk;
    web_log(result);
    return result;
}
```

Build:

```bash
./judeccaFIR build examples/wasm_math.jds --target wasm32 -o wasm_math.wasm
```

### Example B: Pure `.jjs` Canvas 2D Demo with Silent Decoy Gate (`examples/web_demo.jjs`)

Draws the JUDECCA emblem on `localhost`, and silently falls back to a muted decoy pattern on any unauthorized domain:

```js
// JUDECCA FIR - Pure .jjs WebAssembly 1.0 Canvas 2D Demo with Silent Decoy Gate
// Authorized domain: "localhost" (FNV-1a 64-bit = 0xdb3f053403ad937a)
// On an unauthorized domain, silently renders a decoy pattern and returns a decoy code.

const AUTH_DOMAIN_HASH = 0xdb3f053403ad937a;

function draw_judecca_emblem(ox, oy) {
    // Crisp dark slate backdrop + geometric JUDECCA emblem bars
    web_clear(0x0b1020);

    // Outer frame
    web_rect(ox - 20, oy - 20, 440, 260, 0x131c31);
    web_rect(ox - 16, oy - 16, 432, 252, 0x0f172a);

    // Ascending cyan/gold accent blocks
    for (let i = 0; i < 8; i = i + 1) {
        let bx = ox + i * 50;
        let bh = 36 + i * 20;
        let by = oy + 200 - bh;
        let color = 0x38bdf8;
        if ((i & 1) == 1) {
            color = 0xf59e0b;
        }
        web_rect(bx, by, 34, bh, color);
    }

    // Center emblem crest ("J" + FIR seal bar)
    web_rect(ox + 150, oy + 24, 100, 14, 0xe2e8f0);
    web_rect(ox + 193, oy + 38, 14, 72, 0xe2e8f0);
    web_rect(ox + 158, oy + 96, 49, 14, 0xe2e8f0);
    web_rect(ox + 158, oy + 76, 14, 20, 0x22d3ee);
    return 1001;
}

function draw_decoy_pattern(ox, oy) {
    // Silent decoy: muted broken blocks, zero errors thrown
    web_clear(0x141414);
    for (let i = 0; i < 4; i = i + 1) {
        let bx = ox + i * 95;
        let by = oy + 60 + (i * 19);
        web_rect(bx, by, 48, 22, 0x3f3f46);
    }
    return 4040;
}

function main() {
    let ok = fir_decoy_guard(AUTH_DOMAIN_HASH);
    if (ok == 1) {
        let code = draw_judecca_emblem(200, 140);
        web_log(code);
        return code;
    } else {
        let decoy = draw_decoy_pattern(180, 160);
        web_log(decoy);
        return decoy;
    }
}
```

Build and preview:

```bash
./judeccaFIR build examples/web_demo.jjs --target wasm32 --web-out dist_web
python3 -m http.server -d dist_web 8080
```

---

## Related Pages

- [Getting Started](Getting-Started) — Download `judeccaFIR 1.6.0` and run your first program
- [Judecca Variant Forge (`.jvar`)](Variant-Forge) — Custom wire/container magics, private VM topologies & Mode B WASM derivative languages
- [Personal Forge (FIRF1)](Personal-Forge) — Per-builder 256-bit identity and silent decoy protection
- [3-Tier Security, Streaming V5 & Enclave](FIR2-Shield-and-Server-Lease) — Tier 1 Poly-VM v4 + MBA v2, Tier 2 `FIR3` / Watermarked Streaming V5 (`FBN5`/`FWM5`, `firl-trace-watermark`), and Tier 3 `--fir-enclave`
- [Tools, IDE & Self-Hosting](Tools-and-IDE) — VS Code extension, `check --json`, `fmt`, and 0%-Rust self-rebuild
