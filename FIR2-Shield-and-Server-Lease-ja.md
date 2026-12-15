**日本語** · [English](FIR2-Shield-and-Server-Lease) · [한국어](FIR2-Shield-and-Server-Lease-ko)

# FIR2 Shield & サーバーリース (`FIRL:`)

`--fir` は JUDECCA プログラムを **Linux x86-64（ELF64）**、**Windows x86-64（PE32+ `.exe`）**、**AArch64 Linux（ELF64）**、および **Apple Silicon macOS（ARM64 Mach-O 64-bit）** 向けの保護されたスタンドアロンネイティブ実行ファイルへとコンパイルします。これらは純粋な `.jud` モジュールから直接出力され、**Rust 0%、LLVM・MinGW・Xcode 一切不要**です。

## FIR2 保護アーキテクチャ

1. **関数単位の暗号化とスタック消去**: 各関数ペイロードは **Speck128/128-CTR** で暗号化され、**64 ビット Speck128 ARX MAC** で認証されます。関数は呼び出し時にオンデマンドでスタックメモリへ復号・実行され、リターン時に即座に消去されます。
2. **4 シェア代数的鍵分割**: 復号鍵は連続したリテラルとして保存されず、実行時に 4 つの代数的シェアから再構築されます。
3. **46 ハンドラ状態付き MBA VM**: 23 種類の VM 命令 × 2 種類の多態ホモフォン = 46 個のシャッフルされたハンドラと、`xorshift64*` ローリング鍵ストリーム状態および混合ブール算術（MBA）式を備えます。
4. **デコイボルト**: 引数依存のデコイ関数が本物のコードと織り交ぜて配置されます。

## クロスプラットフォーム実行ファイルのビルド（`judecca-selfhost 1.1.0`）

| ターゲット | エイリアス | 出力形式 |
|---|---|---|
| `linux-x86_64`（既定） | — | Linux x86-64 ELF64 |
| `windows-x86_64` | — | Windows x86-64 PE32+ (`.exe`) |
| `aarch64-linux` | `linux-arm64` | AArch64 静的 Linux ELF64（純粋 JUDECCA ARM64 バックエンド） |
| `aarch64-macos` | `macos-arm64` | Apple Silicon ARM64 Mach-O 64-bit（純粋 JUDECCA ARM64 バックエンド） |

### Linux x86-64 ELF64
```bash
./judecca-selfhost build app.jds --fir -o app_linux
./app_linux
```

### Windows PE32+ `.exe`（Linux 上で直接クロスコンパイル — MinGW 不要）
```bash
./judecca-selfhost build app.jds --fir --target windows-x86_64 -o app.exe
file app.exe
# app.exe: PE32+ executable for MS Windows 6.00 (console), x86-64, 2 sections
```

### AArch64 Linux 静的 ELF64（`--target aarch64-linux` / `linux-arm64`）
```bash
./judecca-selfhost build app.jds --fir --target aarch64-linux -o app_arm64_linux
# エイリアス: --target linux-arm64
file app_arm64_linux
# app_arm64_linux: ELF 64-bit LSB executable, ARM aarch64, version 1 (SYSV), statically linked
```

### Apple Silicon macOS ARM64 Mach-O 64-bit（`--target aarch64-macos` / `macos-arm64`）
```bash
./judecca-selfhost build app.jds --fir --target aarch64-macos -o app_arm64_macos
# エイリアス: --target macos-arm64
file app_arm64_macos
# app_arm64_macos: Mach-O 64-bit arm64 executable
```

## 2-of-2 ライブサーバーリース結合（`firl-serve` + `--fir-lease`）

オフライン実行を暗号学的に不可能にしたいオンライン専用ソフトやライセンス管理対象ソフトでは、ビルドをライブの `FIRL:` TCP リースサーバーにバインドできます。

### ステップ 1：`FIRL:` リースサーバーを起動する
```bash
KEY="$(printf '%02x' $(seq 1 32))"
./judecca-selfhost firl-serve --bind 127.0.0.1:9443 --key-hex "$KEY" &
```

### ステップ 2：リース結合された実行ファイルをビルドする
```bash
./judecca-selfhost build app.jds --fir \
  --fir-lease 127.0.0.1:9443 \
  --fir-key-hex "$KEY" \
  -o app_leased
```

### ステップ 3：オンライン許可とオフライン遮断を検証する
```bash
./app_leased; echo "server ON exit=$?"    # -> runs normally (e.g. exit=42)
# Stop firl-serve, then run again:
./app_leased; echo "server OFF exit=$?"   # -> exit=5 (denied; missing second key share)
```

- **プロトコル形式**: `FIRL:` + 44 バイトのバイナリペイロード（`version`, `expires_at_unix`, `session_nonce`, `key_share`, `Speck128-MAC64`）の 16 進エンコード。
- **セキュリティ特性**: マスター鍵を保持するサーバーからの有効なライブ `FIRL:` 応答がなければ、第 2 鍵シェアはバイナリ内のどこにも存在しません。
