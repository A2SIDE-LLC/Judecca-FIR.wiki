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

### Tier 2（`--external-key` / `--fir-lease`）または Tier 3（`--fir-enclave`）バイナリが終了コード `5` で即座に終了する
- **原因:**
  - Tier 2 `--external-key`（`FIR3` AEAD）の場合、`FIR_EXEC_KEY` が未設定または不一致です（`v1.4.11` 以降は `--key-out <path>`（`0600`）が既定で必須であり、`--print-key-unsafe` 未指定時は秘密鍵を `stderr` に出力しません。マスター鍵ではなくバイナリ別導出鍵 `K_ext = HMAC-SHA256(key, "JUDECCA-EXT-KEY-V3\0" || bin_id)` を渡してください）。
  - Tier 2 `--fir-lease`（`firl-serve` V5 エフェメラル X25519 + HKDF-SHA256 + AEAD による透かし入り Poly-VM v4 PIC `FBN5` ストリーミング）または Tier 3 `--fir-enclave` の場合、サーバーへ接続できないか、`FIR_USER_TOKEN` が未設定・失効されているか、アカウント別 RPC レート制限に到達したか、対象の `bin_id` に紐づいていません（`v1.4.8` より `<user>:<token>@<bin_id>` または `@*` が必須、未拘束を許す場合は `--allow-unbound-tokens`）。Tier 3 `.firsrv` v3 ではサーバーに一致する `HMAC-SHA256` 署名鍵（`--enclave-sign-key-hex` / `FIRL_ENCLAVE_KEY_HEX`；旧 v1 は拒否、未署名 v2 は `--allow-unsigned-enclave` が必要）が設定され、対象関数が公開許可リスト（`FIR_ENCLAVE_FLAG_PUBLIC` / `--enclave-export`、必要に応じて `--allow-fn` で絞り込み）に含まれることも確認してください。
- **解決策:** `--external-key` では一致する `FIR_EXEC_KEY` を、`--fir-lease` / `--fir-enclave` では稼働中の `firl-serve` V5 と `--user-tokens-file` に登録された有効な `FIR_USER_TOKEN` を指定してください。
  ```bash
  FIR_EXEC_KEY="<64-hex-key>" ./your_ext_app
  FIR_USER_TOKEN="<active-user-token>" ./your_leased_app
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
**Personal Forge (`FIRF1`)** が `.j9` ペイロードを固有の 256-bit シードに紐づけるためです。さらに `v1.4.12` 以降、`--forge-seed` で鍛造したプライベートコンパイラ（`my_judeccaFIR`）で封印した `.j9` はそのコンパイラのドメインにも結合されるため、正しい `--seed` を渡しても公式 `judeccaFIR` や別の鍛造コンパイラでは静かにデコイが実行されます。チームや CI で同じ復号・ビルド環境を共有するには、64 文字の 16 進シードを `.fir_forge.key` に保存し（必要に応じて共有 `--forge-seed` から同一コンパイラを再鍛造する）、または公式 `judeccaFIR` でも開封可能にしたい場合は封印時に `--standard-domain` を指定してください。

### `--forge-seed` で鍛造したコンパイラ（`my_judeccaFIR`）を公開してもよいですか？
**いいえ。** `--forge-seed` なしでビルドされた公式リリースバイナリは公開検証のため 100% ビット同一（`B1 == B2`）ですが、`judeccaFIR selfc build-standalone ./my_judeccaFIR --forge-seed <64-hex|auto> [--key-out <path>]` で鍛造したバイナリにはご自身のコンパイル時手続き的合成プロファイル（`v1.4.15`–`v1.4.16` の 6 種全単射プリミティブによる 4 段可逆 `WRAP`/`UNWRAP` スタックラッパー、`_fv_owh128` 128-bit カスタム IV SHA-256 用の独自 IV ＆マスク済みラウンド定数 — `--version` タグ `synth=W4H128` — シード別スーパーオペコードマスク＆オペランド配置、ストリーム／MBA／シール `F0`–`F3`、アンチデバッグ `P0`–`P5`、WASM `F0`–`F2` 定数分割、`.j9` ドメイン結合）が埋め込まれます。`my_judeccaFIR` は **非公開のビルドツール** として扱い公開しないでください。なお、`_fv_owh128` は逆コンパイル済み C からでも高エントロピー 64-bit 定数の代数・SMT 逆算を遮断します（`2^64` 総当たりが必要；`u8 == 173` のような極小 8-bit 入力は情報理論上 256 通りで総当たり可能）が、オフラインバイナリは十分な時間と計算資源があれば原理的に解析可能です — 機密ロジックをクライアント RAM に一切載せてはならない場合は Tier 2 V5 または Tier 3（`--fir-enclave`）を選択してください。

### `v1.4.16` の 3 つのセキュリティ層はどれを選ぶべきですか？
- **Tier 1（`--fir` / `--fir --shield=max` / `--with-stdlib --fir` ＋任意の `--forge-seed` プライベートコンパイラ）**: オフライン強化 Poly-VM v4 + MBA v2（`LD_PRELOAD` フック耐性を持つ直接インライン x86-64 システムコール、準同型アフィン・スタック `E(v) = (v * A + B) mod 2^64`、`v1.4.16` の真の一方向 128-bit カスタム IV SHA-256 定数比較 `_fv_owh128` — `v1.4.15` の可逆 6 ラウンド全単射を 64 ラウンド Davies-Meyer カスタム IV SHA-256 一方向ハッシュへ置換し 128-bit ダイジェスト・サイト固有ソルト・マスク済みラウンド定数・`--forge-seed` 合成カスタム IV を適用して標準 SHA-256 シグネチャゼロかつループ／再帰速度低下 `0%`、`v1.4.15` のスーパーオペコード融合（`loc = loc + 1`・`loc +/- CONST`・`if loc <= CONST`・`while loc_a < loc_b`）、ループ認識型の暗号化 `.rodata` ストリーム復号 — ループ関数では `~4–6×` の高速キャッシュ復号、`!has_loop` の直線・再帰関数ではオンザフライ復号、VM 内部の符号化済み自己再帰 — 準同型符号化済み内部フレーム `_fr_pc`/`_fr_loc`/`_fr_lp` で深さ `64` まで再帰引数・中間戻り値を `E(v)` 形式のまま VM 内直接実行・`16,384` 回ごとの VM 内 `_fv_guard_*` で `g_fir_ok_seal` と稼働中 `_A`/`_B` の双方を汚染・終了時フレーム消去・深さ `>= 64` で C コールスタックへフォールバック、オフセット結合即値＋`_ret_ok`、`g_fir_ok_seal`＋呼び出し `#0` および `4,096` 回ごとに `TracerPid`＋`FNV-1a-64` 整合性検証を行うアウトオブラインのコールドガード `_fv_guard_*`、`galaga.jds` 全 7/7 関数対応；`--forge-seed` と組み合わせて 4 段可逆スタックラッパー・`_fv_owh128` 独自 IV／マスク済みラウンド定数・シード別スーパーオペコード配置を手続き的合成）。高エントロピー 64-bit 定数比較は逆コンパイル済み C からでも代数・SMT 逆算を遮断します（`2^64` 総当たりが必要、衝突確率 `2^-128`；`u8 == 173` のような極小 8-bit 入力は情報理論上 256 通りで総当たり可能）が、オフラインバイナリは十分な時間と計算資源があれば原理的に解析可能です。
- **Tier 2（`--external-key`、`--fir-lease`、WASM `--fir-shield`）**: クライアントバイナリ・ブラウザファイル内の復号鍵 0 バイト（透かし入りストリーミング V5：`FBN5` Poly-VM v4 PIC `.firbin`＋直接インライン syscall ランナー＋`v1.4.16` の 128-bit Tardos 二重オペコード結託耐性フィンガープリント、`FWM5` `.firwasm` エフェメラル X25519（`/lease` JSON に `session_key` 非送信）＋`v1.4.16` の 128 か所ライブ Tardos 秘密ペア透かし、`firl-trace-watermark` による単独漏洩・2 人結託漏洩の整数 Z スコア `Z >= +3.80σ`・`libm` 不使用・無実ユーザー誤告発ゼロのフォレンジック帰属特定）、既定必須の `--key-out <path>`（`0600`、`--print-key-unsafe` で明示オプトイン）、ドメイン分離された `--external-key`（`"JUDECCA-EXT-KEY-V3\0"`）、`--user-tokens-file` による `bin_id` 拘束トークン ACL と即時失効。ローカル RAM 実行コードはカスタムカーネル／`ptrace`／ブラウザ解析ツールを用いる正規ユーザーに依然ダンプされ得ますが、128-bit Tardos 透かしが単独・結託の双方に対する帰属追跡を、Poly-VM v4 がダンプ後の解析コスト上昇を提供します。
- **Tier 3（ネイティブ `--fir-enclave` & WASM `--target wasm32 --fir-enclave` / `firl-web-serve` `POST /rpc`）**: クライアント内の機密関数 **0 バイト**。純粋な機密関数はサーバー上の `0600` `HMAC-SHA256` 署名付き `.firsrv` v3（`FIR_ENCLAVE_FLAG_PUBLIC` 公開許可リスト付き・`--allow-fn` でさらに絞り込み可・ゼロシステムコール・100 万命令フューエル制限サンドボックス・**トークン／`user_id` 単位 RPC レート制限＋高速列挙異常アラート**）で実行され、正規ユーザーがクライアント上で `gdb` を使っても機密ロジックをダンプできません。*（正直な注意点：単一の `u8` 引数のように入力空間が極端に狭い関数は正規呼び出し元でもブラックボックス総当たりで列挙され得るため、広い入力・コンテキストとレート制限を前提に設計してください。）*

### Judecca FIR に外部 Rust クレートへの依存はありますか？
**ゼロです。** `v1.4.16` の `main` ブランチには **Rust ファイルも外部クレートも 0 個**です。単体の `judeccaFIR` バイナリ（`make download-seed`、`libc.so.6` のみ依存、Rust 文字列 `0`、`B1 == B2` 不動点検証済み）とシステム `cc` だけで完全にオフライン開発・自己再ビルド（`make selfhost`）できます。

### Judecca FIR は本当に商用利用も含めて無料ですか？
**はい。** Judecca FIR は **MIT ライセンス** の下で公開されています。
