**日本語** · [English](Troubleshooting-and-FAQ) · [한국어](Troubleshooting-and-FAQ-ko)

# トラブルシューティング & FAQ

## よくあるコンパイラエラー

### `E1001: 0.1 word literal must be in 0..255`
- **原因:** デフォルトのワード幅は 8 ビット（`%u8;`）のため、`480` や `0xC41A28` のような値が 255 を超えています。
- **解決策:** `.jds` ファイルの 1 行目に **`word u64;`**（`.jud` の場合は `%u64;`）を追加してください。

### `E1001: expected expression (current token: Step / Word / Repeat)`
- **原因:** 予約語（例：`step`）を変数名や引数名として使用しています。
- **解決策:** 変数名を変更してください（例：`step` -> `vel` や `stride`）。予約語の一覧は [JDS 言語リファレンス](JDS-Language-Reference-ja) を参照してください。

### `E2001: branch stack types differ`
- **原因:** `if` ブロックが値を返したりスタックに値を残したりしているにもかかわらず、対応する `else` 節がありません。
- **解決策:** 分岐内で値の変更や return を行う際は、必ず `if { ... } else { ... }` を対で記述してください。

### `--fir --fir-key` でビルドしたバイナリが終了コード `5` で即座に終了する
- **原因:** 実行ファイルが 2-of-2 `FIRL:` サーバーリースにバインドされており、`FIR_LEASE` が未設定・改ざん済み・期限切れのいずれかになっています。
- **解決策:** 対応する `fir.key` から新しいリーストークンを発行してください。
  ```bash
  FIR_LEASE=$(judecca fir-lease --fir-key fir.key --ttl 300) ./your_app
  ```

### Linux で GUI ウィンドウが開かない
- **原因:** `libSDL2-2.0.so.0` がインストールされていません。
- **解決策:** SDL2 をインストールする（Arch なら `sudo pacman -S sdl2`、Debian/Ubuntu なら `sudo apt install libsdl2-2.0-0`）か、`FIR_GUI_HEADLESS_PPM=/tmp/out.ppm ./your_app` でヘッドレステストを実行してください。

### Linux 上での Windows `.exe` クロスコンパイルが失敗する
- **原因:** `x86_64-w64-mingw32-gcc` がインストールされていません。
- **解決策:** MinGW-w64 をインストールしてください（Arch なら `sudo pacman -S mingw-w64-gcc`、Debian/Ubuntu なら `sudo apt install gcc-mingw-w64-x86-64`）。

---

## よくある質問（FAQ）

### コンパイル済みアプリを実行するのに、エンドユーザー側へ Rust をインストールする必要はありますか？
**いいえ。** `judecca build --fir` でビルドされた実行ファイルは、Rust ランタイム依存が一切ないスタンドアロンのネイティブ Linux ELF64 または Windows PE64 `.exe` バイナリ（約 18〜43 KB）です。

### チームメイトが同じ `.j9` ファイルを実行したのに結果が異なるのはなぜですか？
**Personal Forge (`FIRF1`)** が `.j9` ペイロードを固有の 256-bit シードに紐づけるためです。チームや CI で同じ復号・ビルド環境を共有するには、64文字の16進シードを `.fir_forge.key` に保存し、`./judeccaFIR forge-seal` / `forge-unseal`（または `--seed`）へ渡してください。

### Judecca FIR に外部 Rust クレートへの依存はありますか？
**ゼロです。** `v1.2.9.1` の `main` ブランチには **Rust ファイルも外部クレートも 0 個**です。`2.2 MB` の `judeccaFIR` 単体バイナリ（`make download-seed`、`libc.so.6` のみ依存、Rust 文字列 `0`、`B1 == B2` 不動点 `fdc0bb35...`）とシステム `cc` だけで完全にオフライン開発・自己再ビルド（`make selfhost`）できます。

### Judecca FIR は本当に商用利用も含めて無料ですか？
**はい。** Judecca FIR は **MIT ライセンス** の下で公開されています。
