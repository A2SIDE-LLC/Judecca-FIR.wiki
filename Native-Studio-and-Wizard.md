[日本語](Native-Studio-and-Wizard-ja) · **English** · [한국어](Native-Studio-and-Wizard-ko)

# Native Compiler Studio & Interactive Wizard (`v1.6.0`)

Starting in `v1.3.3`–`v1.4.0`, `judeccaFIR` ships both a **built-in native desktop Compiler Studio (`judeccaFIR gui`)** and a **beginner-friendly interactive terminal wizard (`judeccaFIR`)** inside the single standalone binary — with **zero browser required** and **zero static GUI library linkage** (`ldd judeccaFIR` still depends only on `libc.so.6`).

> [!TIP]
> New to Judecca FIR? Run `./judeccaFIR` in any terminal to launch the interactive wizard, or `./judeccaFIR gui` to open the full native desktop studio with an integrated code editor, 5-target cross-compiler, and offline OTP/QR tools.

---

## Architecture & Workflow

```mermaid
flowchart LR
    A["judeccaFIR binary (libc.so.6 only)"] --> B["judeccaFIR gui (Native OS Window)"]
    A --> C["judeccaFIR gui --web (Headless Localhost)"]
    A --> D["judeccaFIR / wizard (Interactive TTY)"]
    B --> E["dlopen: X11 + Cairo / PangoCairo (Bitmap fallback)"]
    B --> F["01 Workspace · 02 Templates · 03 2FA · 04 OTP & QR"]
    F --> G["5 Targets: Linux x64 · Windows .exe · ARM64 Linux · ARM64 macOS · WASM"]
```

---

## 1. Built-In Native Compiler Studio (`judeccaFIR gui`)

```bash
# Open the native desktop Compiler Studio
./judeccaFIR gui

# Specify an initial window size (great for floating or tiling WMs)
./judeccaFIR gui --size 1200x760

# Headless server fallback (localhost-only web control center, no browser needed for native mode)
./judeccaFIR gui --web --port 19455
```

### Zero Static GUI Linkage
- `judeccaFIR` links **only `libc.so.6`** at build time.
- At runtime, `judeccaFIR gui` dynamically loads `libX11.so.6` alongside Cairo and PangoCairo (`dlopen`) for crisp anti-aliased UI rendering and full **KO / EN / JA** CJK typography (`IBM Plex Sans KR` / `Noto Sans CJK` / `JetBrains Mono`).
- If Cairo/PangoCairo are not installed on a minimal Linux system, the window automatically degrades to the built-in 8×8 bitmap renderer without crashing.
- For headless servers without a display server, pass `--web` to serve the localhost-only Control Center (`127.0.0.1`).

### Responsive Tiling WM Support
The native window handles `ConfigureNotify` resize events dynamically and scales card heights, sidebar spacing, editor/console panes, and QR panels with zero overlapping elements across:
- **Tiling WMs** (Hyprland, Sway, i3): half-screen tiles (`900x1040`) and compact quarter-screen tiles (`900x520`, `800x480`)
- **Floating windows**: default `1120x720` or custom `--size WxH`
- **Live language switcher**: switch between **KO | EN | JA** directly in the sidebar without restarting.

### The 4 Studio Tabs

| Tab | What You Can Do |
|---|---|
| **`01 Workspace`** | Interactive folder browser (`..`, subdirectories, `+ New File`), 64 KiB editable code editor with syntax highlighting, auto-indent, mouse click-to-cursor, and wheel scroll; **5-target cross-compile** (`Linux x64`, `Windows .exe`, `ARM64`, `macOS`, `WASM`); 3 presets + 5 granular security toggles (`--print-result`, `forge-bind`, `--enc-strings`, `--shield=max`, `--fir`); editable output path; 1-click `Check`, `Build`, and `Run`. |
| **`02 Templates`** | Ready-to-run starter templates & Quick Start samples that load straight into the `01 Workspace` editor for immediate editing, building, and testing. |
| **`03 2FA`** | Built-in live 2FA approval listener compatible with `judeccaFIR build --2fa-discord 127.0.0.1:19455` (1-click **Approve** / **Deny** + test request) and an **Active Forge Share Seed Rotator**. Default-closed as of `v1.4.5` (requires `X-Request-Token` and per-request 128-bit `poll_secret`; see note below). |
| **`04 OTP & QR`** | 100% offline **ISO/IEC 18004 QR code** generator for Google Authenticator / Authy / 1Password, editable OTP key path/label/PIN, and a **live 6-digit TOTP verifier**. |

### Editor Keyboard Shortcuts (`01 Workspace`)

| Shortcut | Action |
|---|---|
| `Ctrl+S` | Save the active file to disk |
| `Ctrl+B` | Build the active file with the selected target and security flags |
| `Ctrl+R` | Run the active file and stream output to the console pane |
| `Arrow` / `Home` / `End` / `PgUp` / `PgDn` | Navigate cursor and viewport |
| Mouse click / scroll wheel | Place cursor directly / scroll editor and file list |

<details>
<summary><strong>Shell recipes (bash &amp; fish) for Native Studio &amp; Live 2FA</strong></summary>

**bash**
```bash
# 1) Launch Native Studio with a custom size
./judeccaFIR gui --size 1200x760

# 2) In another terminal, trigger a build gated by the Studio's 03 2FA approval tab
./judeccaFIR build hello.jds --fir --2fa-discord 127.0.0.1:19455 -o hello_approved
```

**fish**
```fish
# 1) Launch Native Studio with a custom size
./judeccaFIR gui --size 1200x760

# 2) Trigger a build gated by the Studio's 03 2FA approval tab
./judeccaFIR build hello.jds --fir --2fa-discord 127.0.0.1:19455 -o hello_approved
```

</details>

> [!NOTE]
> **Default-closed 2FA approval bridges (`v1.4.5`):** Both native `judeccaFIR gui` and `fir_gui_server` (`--web`) require `X-Request-Token` (set via `JUDECCA_2FA_REQ_TOKEN` or a startup-generated 32-hex random token) on `POST /request` and a per-request 128-bit `poll_secret` on `GET /poll` by default. Pass `--allow-open-requests` only if you explicitly want to opt out on a trusted host.

---

## 2. Beginner Interactive Terminal Wizard (`judeccaFIR` / `judeccaFIR wizard`)

Running `./judeccaFIR` with no arguments inside an interactive terminal (TTY) automatically launches the numbered **Interactive Terminal Wizard**.

> [!NOTE]
> Non-TTY invocations (CI pipelines, scripts, pipes) are never blocked: when stdout/stdin is not a TTY, `./judeccaFIR` prints the standard `Usage:` summary and exits cleanly.

```bash
# Auto-opens the wizard when run on a TTY
./judeccaFIR

# Explicitly invoke the wizard
./judeccaFIR wizard

# Print full CLI help and exit 0
./judeccaFIR --help
./judeccaFIR -h
./judeccaFIR help
```

### Wizard Features
- **Automatic KO / EN / JA detection** from system locale — press **`L`** at any prompt to switch languages live.
- **1-Click Quick Start**: scaffolds and runs a working `.jds` example in seconds.
- **Interactive Folder File Picker**: browse directories and select `.jds` / `.jjs` / `.jai` / `.jud` / `.j9` source files without typing paths.
- **Protection Presets**: choose Standard, Tier 1 Offline Hardened (`--fir`, Hardened Poly-VM v4 + MBA v2), or Max Hardened (`--fir --shield=max --enc-strings`) builds.
- **Guided `forge-bind` & 2FA Setup**: step-by-step prompts for binding source literals and initializing offline TOTP + PIN 2FA keys.

---

## 3. Target Output Matrix

Both the Native Studio (`01 Workspace`) and the CLI (`--target <name>`) emit outputs for these targets from the single Linux x86-64 `judeccaFIR` binary (no LLVM in the compiler core; native Linux `--fir` / `--with-stdlib` builds lower to temporary C `0600` compiled by system `cc`):

| Target Flag | Output Format | Status & Notes |
|---|---|---|
| `linux-x86_64` | Linux ELF64 | **Runtime-verified** default native target (Tier 1 Hardened Poly-VM v4 + MBA v2 with `--fir`) |
| `windows-x86_64` | Windows PE32+ `.exe` | **Real runnable binary (`v1.6.0`)** via `x86_64-w64-mingw32-gcc` (`FIR_CC_WINDOWS`, incl. `--fir --shield=max` Win32 `IsDebuggerPresent`/`CheckRemoteDebuggerPresent` + `FNV-1a`; fails closed if absent; `--allow-experimental-stub` preserved for stub containers) |
| `aarch64-linux` | ARM64 Linux ELF64 | **Real runnable binary (`v1.6.0`)** via `aarch64-linux-gnu-gcc` (`FIR_CC_AARCH64`; fails closed if absent; `--allow-experimental-stub` preserved for stub containers) |
| `aarch64-macos` | Apple Silicon ARM64 Mach-O | **Experimental / stub** container output (valid Mach-O format; requires `--allow-experimental-stub`) |
| `wasm32` | WebAssembly 1.0 `.wasm` | **Runtime-verified** (`~455 B–955 B` binary or `--web-out <dir>` browser bundle) |

---

## 4. `v1.4.0` Native Studio Security Hardening

`judeccaFIR 1.4.0` hardens the Native Studio (`judeccaFIR gui`) and its local 2FA / build runner subsystem against browser CSRF, DNS rebinding, symlink races, FD leaks, and secret exposure:

| Control | `v1.4.0` Behavior |
|---|---|
| **Local GUI-Only 2FA Approvals** | Approvals in `03 2FA` are strictly local GUI button clicks; HTTP `/approve` and `/deny` endpoints are disabled and always return **`403 Forbidden`**. |
| **HTTP Request Guards** | Enforces a strict `Host` allowlist (`127.0.0.1` / `localhost`), blocks cross-origin `Origin` and `Sec-Fetch-Site` requests (**`403`**), and requires `Content-Type: application/json` (**`415 Unsupported Media Type`** on mismatch). |
| **PIN Masking & Env-Only Secrets** | Masks PIN input in the UI and passes secrets exclusively via `JUDECCA_2FA_PIN` and `JUDECCA_FORGE_SEED` environment variables — **never** on child process `argv`. |
| **Safe Temp & Symlink Defense** | Opens temporary and sensitive files with **`O_NOFOLLOW`** inside private **`0700`** `mkdtemp` directories. |
| **FD & Process Isolation** | Applies **`SOCK_CLOEXEC` / `FD_CLOEXEC`** to sockets and descriptors so child builds cannot inherit Studio listeners, and enforces **process-group timeouts** to terminate runaway child tasks cleanly. |

---

## Related Guides

- [Getting Started](Getting-Started) — Download `v1.6.0` and run your first program in 60 seconds
- [3-Tier Security, Streaming V5 & Enclave](FIR2-Shield-and-Server-Lease) — Deep dive on Tier 1 Poly-VM v4 + MBA v2 (`--fir`), Tier 2 `--external-key --key-out` / Native Streaming V5 (`FBN5`), and Tier 3 `--fir-enclave`
- [Tools, IDE & Self-Hosting](Tools-and-IDE) — Built-in LSP 3.17 server, `bindgen`, VS Code extension, and 0%-Rust self-rebuild
