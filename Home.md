**日本語** · [English](Home-en) · [한국어](Home-ko)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-light.svg" />
    <img alt="Judecca FIR" src="https://raw.githubusercontent.com/A2SIDE-LLC/Judecca-FIR/main/assets/judecca-logo-dark.svg" width="320" />
  </picture>
</p>

# Judecca FIR Wiki へようこそ (`v1.0.0`)

**Judecca FIR** は MIT ライセンスの **Rust 0% セルフホスティング・システムプログラミング言語**（`1.9 MB` スタンドアロンバイナリ、`libc.so.6` のみ依存、**LLVM 不使用**）です。相互変換可能な 5 種類の表層構文、ビルダーごとの暗号学的パーソナライズ（**Personal Forge**）、軽量な実行ファイル保護（**FIR2 Shield + `FIRL:` 2-of-2 サーバーリース**）、さらに **IEEE-754 `f64`**・**ファイルシステム I/O**・**TCP ソケット**・**60 FPS GUI 描画**を備えたネイティブ標準ライブラリを中心に設計されています。

> **名前の由来**
> - **JUDECCA（`IX`, `.j9`）**: ダンテ『神曲』地獄篇の第 9 圏（最深部）に由来します。*Malbolge* の着想元である *Malebolge* の直下に位置します。
> - **FIR**: 正式には **Forge-Isolated Release**。非公式には **F\*ck Illegal Reversers**。

## はじめに（初心者向けパス — Rust 不要）

1. **[はじめに (Getting Started)](Getting-Started-ja)** — `v1.0.0` の `judecca-selfhost` バイナリ（`1.9 MB`）をダウンロードし、30 秒で最初のプログラムを実行します。
2. **[チュートリアル：ゼロからゲーム開発まで](Tutorials-Zero-to-Game-ja)** — 5 行の計算機から 25 行の動く GUI アプリまで、コピペで試せる 4 つのチュートリアル。
3. **[JDS 言語リファレンス](JDS-Language-Reference-ja)** — `.jds` の構文、型、ループ、構造体、予約語の完全チートシート。
4. **[トラブルシューティング & FAQ](Troubleshooting-and-FAQ-ja)** — よくあるコンパイラエラー（`E1001`、`E2001`、`exit 5`）の即座の解決法。

## 詳細ガイド

5. **[5 層構文ガイド](5-Tier-Syntax-ja)** — `.jds`・`.jai`・`.jud`・`.j9`・Ghost ステルス構文と可逆トランスパイル。
6. **[Personal Forge (FIRF1)](Personal-Forge-ja)** — ユーザー固有の 256 ビットコンパイラ識別子、サイレントなデコイフォールバック付き二重層 `.j9` 封印、および `--forge-state`。
7. **[FIR2 Shield & サーバーリース](FIR2-Shield-and-Server-Lease-ja)** — Speck128 で保護された約 15〜18 KB の Linux ELF64 / Windows PE32+ `.exe` バイナリのビルドと、`firl-serve` によるライブ 2-of-2 リース。
8. **[標準ライブラリ：f64・FS・ソケット・GUI](Stdlib-f64-and-GUI-ja)** — 純粋な `.jds` による 60 FPS GUI（`examples/galaga.jds`、C コード 0 行）、`f64` 数値計算、ファイル操作、TCP ネットワーク。
9. **[ツール・IDE・セルフホスティング](Tools-and-IDE-ja)** — VS Code 拡張機能、`check --json`、`fmt`、`init`、および Rust 0% の `v1.0.0` セルフ再ビルド（`sha256(a) == sha256(b)`）。
