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

### ヘッドレスサーバーや Wayland / タイリング WM で `judeccaFIR gui` を使う場合
- **ヘッドレスサーバー（`$DISPLAY` がない環境）:** X11 ウィンドウの代わりに `./judeccaFIR gui --web --port 19455` でローカルホスト専用のコントロールセンターを起動してください。
- **Wayland / タイリング WM（Hyprland / Sway / i3）:** `judeccaFIR gui` は XWayland 上で動作し、`ConfigureNotify` のリサイズに追従して 4 分割のコンパクト表示（`900x520`、`800x480`）でも重なりなく描画されます。初期サイズを指定したい場合は `./judeccaFIR gui --size 1200x760` を使います。
- **Cairo / PangoCairo 未導入の最小 Linux:** 内蔵の 8×8 ビットマップレンダラーへ自動的にフォールバックします。

### Linux 上での Windows `.exe` クロスコンパイル
- **`--fir --target windows-x86_64` の直接ビルド:** MinGW 不要で Linux から直接 Windows PE32+ `.exe` を生成できます（`./judeccaFIR build app.jds --fir --target windows-x86_64 --allow-experimental-stub -o app.exe`）。
- **`--fir` なしの C ランタイム手動クロスリンク時のみ**、`x86_64-w64-mingw32-gcc` が必要です。

---

## よくある質問（FAQ）

### ターミナルで `./judeccaFIR` を実行するとウィザードが開きますが、CI スクリプトでは開きませんか？
仕様どおりの動作です（`v1.3.4` 以降）。引数なしで実行された際に TTY かどうかを自動判定し、対話型ターミナルでは番号選択ウィザード（KO/EN/JA 自動判定、`L` で切替）を起動し、CI やパイプなどの非 TTY 環境では通常の `Usage:` のみを出力して終了します。CLI ヘルプ全体は `./judeccaFIR --help` でいつでも確認できます。

### コンパイル済みアプリを実行するのに、エンドユーザー側へ Rust をインストールする必要はありますか？
**いいえ。** `judeccaFIR build --fir` でビルドされた実行ファイルは、Rust ランタイム依存が一切ないスタンドアロンのネイティブ Linux ELF64・Windows PE32+ `.exe`・ARM64 Linux・Apple Silicon ARM64 Mach-O バイナリです。

### チームメイトが同じ `.j9` ファイルを実行したのに結果が異なるのはなぜですか？
**Personal Forge (`FIRF1`)** が `.j9` ペイロードを固有の 256-bit シードに紐づけるためです。チームや CI で同じ復号・ビルド環境を共有するには、64文字の16進シードを `.fir_forge.key` に保存し、`./judeccaFIR forge-seal` / `forge-unseal`（または `--seed`）へ渡してください。

### Judecca FIR に外部 Rust クレートへの依存はありますか？
**ゼロです。** `v1.4.4` の `main` ブランチには **Rust ファイルも外部クレートも 0 個**です。単体の `judeccaFIR` バイナリ（`make download-seed`、`libc.so.6` のみ依存、Rust 文字列 `0`、`B1 == B2` 不動点検証済み）とシステム `cc` だけで完全にオフライン開発・自己再ビルド（`make selfhost`）できます。

### Judecca FIR は本当に商用利用も含めて無料ですか？
**はい。** Judecca FIR は **MIT ライセンス** の下で公開されています。
