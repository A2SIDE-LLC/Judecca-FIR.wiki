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

### `E3001` — 関数呼び出しの引数個数（arity）不一致（`v1.5.2`）
- **原因:** 宣言された仮引数の個数と異なる数の実引数を渡しています（例：`fn add(a: word, b: word)` に対する `add(1)`）。`check` と `build` の双方で厳密に検出されます。
- **解決策:** 表示された `file:line:col` の呼び出し箇所で、宣言済みの引数個数に合わせてください。

### `E3002` — 静的スコープ内に存在しない未定義変数（`v1.5.2`）
- **原因:** 静的スコープで未宣言の識別子（例：`nope`）を参照しています。C コード生成前の `check` 段階で即座に検出されます。
- **解決策:** 表示された `file:line:col` で変数を宣言するか、綴りミスを修正してください。

### 正確な `file:line:col` 構文エラーと `assert(cond)` 失敗（`v1.5.2`）
- **構文エラー:** `v1.5.2` では従来の汎用 `1:1: surface normalization failed` に代わり、`check`・`build`・`run` すべてで正確な `file:line:col` 位置が表示されます。
- **実行時 `assert(cond)`:** `cond` が `0`（偽）のとき、ネイティブおよび `--fir` の双方で失敗行を `stderr` へ出力し非ゼロの終了コードで終了します。

### `W4001` / `E4001` — Tier 1 オフラインビルドの低エントロピー機密比較（`v1.6.0`）
- **原因:** `judeccaFIR security-audit` または `--strict-secret-entropy` 付きビルドで、`<= 16-bit` の機密等値比較（例：`u8 == 173`）が検出されました。極小ドメインのオフライン総当たり計算そのものは、どのオフライン難読化でも覆せません。
- **解決策:** `>= 64-bit` 以上の高エントロピー機密へ引き上げるか、該当チェックをサーバー側 Tier 3 `--fir-enclave` へ移してください。

### `E5032` — `styx` の Ed25519 公開鍵／TOFU ピン不一致（`v1.6.0`）
- **原因:** リモート `styx` レジストリが提示した Ed25519 公開鍵が、`--pin-pubkey` / `--pin-sha256` または `~/.styx/trusted_keys` に保存された信頼鍵と一致しません。`styx` は改ざんや MITM を防ぐためフェイルクローズで停止します。
- **解決策:** レジストリ管理者に帯域外で鍵ローテーションの有無を確認し、正規の鍵更新であれば `--pin-pubkey` や `~/.styx/trusted_keys` を新しい公開鍵へ更新してください。

### 固定長配列が `N > 64` または動的サイズが必要な場合（`v1.6.0`）
- **仕様（`v1.6.0`）:** `N <= 64` の固定長配列（`[v; N]` / `[e0, ...]`）はゼロヒープのスタックスカラー SROA を維持し、**`65 <= N <= 65,536`** の大型固定長配列（例：`[0; 1024]`、`[0.0; 4096]`）は `--with-stdlib` なしで境界チェック付きスタンドアロンバッファへ自動ローワリングされます。
- **動的サイズまたは `65,536` 超:** 実行時にサイズが決まるバッファには組み込みの **`bytes_new_u16` / `bytes_get_u16` / `bytes_set_u16` / `bytes_len_u16`**（`--with-stdlib` 不要）を使用してください。

### なぜ `7 / 0` が `0` を返すのですか？ 符号付き整数（`i64`）や浮動小数点（`f64`）は使えますか？（`v1.6.0`）
- **符号なし `word u64;` / `word u8;`:** 従来どおり **符号なしラップアラウンド演算** と安全な 0 除算（`7 / 0 == 0`）を 100% 後方互換で維持します。
- **ファーストクラス符号付き `i64`（`v1.6.0`）:** 負数や符号付き `< <= > >= / % >>` が必要な場合は `let x: i64 = -42;` のように宣言できます。`print(x)` は `-42` を出力し、安全な 0 除算／剰余（`0` 返却）と UB のない `INT64_MIN` 処理を備えます。
- **ファーストクラス IEEE-754 `f64`（`v1.6.0`）:** `let pi: f64 = 3.14;` と記述して `+ - * / == != < <= > >=`、単項 `-`、`f64()`/`i64()`/`u64()` キャスト、`print(pi)` -> `3.14` を **`libm` 依存ゼロ** で利用できます。

### Tier 2（`--external-key` / `--fir-lease`）または Tier 3（`--fir-enclave`）バイナリが終了コード `5` または `ERR_PROBE_LOCKOUT` / HTTP `429` で失敗する
- **原因:**
  - Tier 2 `--external-key`（`FIR3` AEAD）の場合、`FIR_EXEC_KEY` が未設定または不一致です（`v1.4.11` 以降は `--key-out <path>`（`0600`）が既定で必須であり、`--print-key-unsafe` 未指定時は秘密鍵を `stderr` に出力しません。マスター鍵ではなくバイナリ別導出鍵 `K_ext = HMAC-SHA256(key, "JUDECCA-EXT-KEY-V3\0" || bin_id)` を渡してください）。
  - Tier 2 `--fir-lease`（`firl-serve` V5 エフェメラル X25519 + HKDF-SHA256 + AEAD による透かし入り Poly-VM v4 PIC `FBN5` ストリーミング）または Tier 3 `--fir-enclave` の場合、サーバーへ接続できないか、`FIR_USER_TOKEN` が未設定・失効されているか、アカウント別 RPC レート制限に到達したか、対象の `bin_id` に紐づいていません（`v1.4.8` より `<user>:<token>@<bin_id>` または `@*` が必須、未拘束を許す場合は `--allow-unbound-tokens`）。
  - **Tier 3 適応型プローブロックアウト（`v1.6.0`、`ERR_PROBE_LOCKOUT` / HTTP `429`）:** `firl-serve` / `firl-web-serve` が 60 秒ウィンドウ内で固有引数の列挙スイープ（既定 `--enclave-probe-limit 32`）を検知すると段階的な一時ロックアウトを発動します（同一引数の通常反復呼び出しには影響しません）。正規ワークロードでより広い固有引数が必要な場合はサーバー側の `--enclave-probe-limit N` を調整してください。
  - Tier 3 `.firsrv` v3 ではサーバーに一致する `HMAC-SHA256` 署名鍵（`--enclave-sign-key-hex` / `FIRL_ENCLAVE_KEY_HEX`；旧 v1 は拒否、未署名 v2 は `--allow-unsigned-enclave` が必要）が設定され、対象関数が公開許可リスト（`FIR_ENCLAVE_FLAG_PUBLIC` / `--enclave-export`、必要に応じて `--allow-fn` で絞り込み）に含まれることも確認してください。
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

### Linux 上での Windows `.exe` および AArch64 Linux クロスコンパイル（`v1.6.0`）
- **実動作する Windows `.exe`（`--target windows-x86_64`）:** `x86_64-w64-mingw32-gcc`（または `FIR_CC_WINDOWS`）が入っていれば、`./judeccaFIR build app.jds --fir --shield=max --target windows-x86_64 -o app.exe` で実際に実行可能な PE32+ `.exe`（Win32 `IsDebuggerPresent` / `CheckRemoteDebuggerPresent`＋`FNV-1a` 整合性検証付き）を自動ビルドできます。
- **実動作する AArch64 Linux（`--target aarch64-linux`）:** `aarch64-linux-gnu-gcc`（または `FIR_CC_AARCH64`）があれば実際に実行可能な ELF64 aarch64 バイナリを自動ビルドします。
- **クロスコンパイラ未導入時:** `v1.6.0` では導入案内を表示してフェイルクローズします。スタブコンテナのみ生成したい場合は `--allow-experimental-stub` を明示してください。

---

## よくある質問（FAQ）

### ターミナルで `./judeccaFIR` を実行するとウィザードが開きますが、CI スクリプトでは開きませんか？
仕様どおりの動作です（`v1.3.4` 以降）。引数なしで実行された際に TTY かどうかを自動判定し、対話型ターミナルでは番号選択ウィザード（KO/EN/JA 自動判定、`L` で切替）を起動し、CI やパイプなどの非 TTY 環境では通常の `Usage:` のみを出力して終了します。CLI ヘルプ全体は `./judeccaFIR --help` でいつでも確認できます。

### コンパイル済みアプリを実行するのに、エンドユーザー側へ Rust をインストールする必要はありますか？
**いいえ。** `judeccaFIR build --fir` でビルドされた実行ファイルは、Rust ランタイム依存が一切ないスタンドアロンのネイティブ Linux ELF64・Windows PE32+ `.exe`・ARM64 Linux・Apple Silicon ARM64 Mach-O バイナリです。

### チームメイトが同じ `.j9` ファイルを実行したのに結果が異なるのはなぜですか？
**Personal Forge (`FIRF1`)** が `.j9` ペイロードを固有の 256-bit シードに紐づけるためです。さらに `v1.4.12` 以降、`--forge-seed` で鍛造したプライベートコンパイラ（`my_judeccaFIR`）で封印した `.j9` はそのコンパイラのドメインにも結合されるため、正しい `--seed` を渡しても公式 `judeccaFIR` や別の鍛造コンパイラでは静かにデコイが実行されます。チームや CI で同じ復号・ビルド環境を共有するには、64 文字の 16 進シードを `.fir_forge.key` に保存し（必要に応じて共有 `--forge-seed` から同一コンパイラを再鍛造する）、または公式 `judeccaFIR` でも開封可能にしたい場合は封印時に `--standard-domain` を指定してください。

### `--forge-seed` や `--variant`（`.jvar`）のコンパイラを公開してもよいですか？
**いいえ。** `--forge-seed`・`--variant` なしでビルドされた公式リリースバイナリは公開検証のため 100% ビット同一（`B1 == B2`、SHA-256 `308d6a18b7670c611a2732c0656a053ea65937593064537902556356441874a7`、公式 `.sig` Ed25519 署名検証対応）ですが、`--variant my_secret.jvar`（Mode A）・`spawn-variant`（Mode B）・`--forge-seed` で生成したプライベートコンパイラにはご自身の構造プロファイル（VM ディスパッチ・トポロジ `T0`–`T3`、4..8 段 `wrap_chain`、ハッシュファミリ `H0`–`H2`＋2..8 回 `mix_chain`、バイトコード・フレーミング、カスタムワイヤ／コンテナ・マジック＆`hdr_perm` `0..5`、`.j9` ドメイン結合）が埋め込まれます。`.jvar` ブループリント（`0600`）と生成済みコンパイラは **非公開のビルドツール** として扱い公開しないでください。正直なセキュリティ境界も同様に重要です：Variant Forge はオープンソースの「無料設計図」弱点を解消して **クローズドソースのブラインド解析水準** まで引き上げますが、攻撃者 CPU 上でのローカル RAM 動的解析や `u8 == 173` のような極小 8-bit 入力は物理的・暗号学的限界として残ります（`v1.6.0` の `security-audit` / `--strict-secret-entropy` と `--anti-step` がミスやステップ解析への防御を強化します） — 漏洩帰属やクライアント RAM への機密コード非配置が要件なら Tier 2 V5（128-bit Tardos 透かし）または Tier 3（`--fir-enclave`）を選択してください。詳細は [Judecca Variant Forge](Variant-Forge-ja) をご覧ください。

### `--fir-only` や `--fir-exclude` を指定するとビルドがエラーになるのはなぜですか？
`v1.5.1` の**選択的関数仮想化**では、2 つの厳格な安全ガードを適用しています。
1. **厳格なタイポ拒否**: `--fir-only <fn1,fn2,...>` や `--fir-exclude <fn1,fn2,...>` に列挙した関数名はすべてコンパイル対象に実在している必要があり、綴りミスがあると誤った範囲を黙って保護する代わりに即座にエラー終了します。
2. **空シールド防止**: `--fir` 指定時に保護対象となる関数が 0 個になること（例：`--fir-exclude` の設定ミスで無保護ネイティブバイナリが黙って生成されること）を防ぎます。

### `--vm-fast`・`--wrap-every-op`・`--anti-step`・`--fir-only`/`--fir-exclude` はいつ使うべきですか？
- **既定（`v1.5.1`+）**: 境界ラップ準同型ホット ALU（定数・ABI・比較・呼び出し境界に `wrap_chain` を保ち `_st[]`/`_loc[]` 平文ゼロを維持しつつ約 2.5× の変種ループ負荷を解消）＋常時 ON の算術スーパーオペコード融合（`MUL_IMM`・`ADD_IMM_S`・`MOD_IMM`）＆検証済み分岐レス二項高速パス（セキュリティ低下ゼロ）。
- **`--wrap-every-op`**: ループ速度よりもホット ALU 演算ごとの 4..8 段 `wrap_chain` ラップを優先したい場合のオプトイン厳格モードです。
- **`--anti-step` / `FIR_ANTI_STEP=1`（`v1.6.0`）**: コールド `_fv_guard_*` 内で単調クロック（Linux 直接 syscall `228` / Win32 `QPC`）を検証し、`> 250 ms` のシングルステップ実行や重量エミュレーション遅延を検知すると `g_fir_ok_seal` を静かに汚染します。動的ステップ解析の難度を上げますが、遅延の大きい仮想環境やデバッグ検証時はオプトインで制御してください。
- **`--vm-fast` / `FIR_VM_FAST=1`**: ループ・再帰ディスパッチを高速化するオプトインのエフェメラル事前デコード直接スレッド VM です（暗号化即値 `E(c)`・マスク済みハンドラ・終了時 `memzero` 消去、`_fv_owh128` およびコールド `_fv_guard_*` を維持）。**`v1.5.2`** より保護下リーフヘルパー・インライン展開と呼び出し `#0` 封印鍵スケジュールキャッシュも有効になり、ヘルパー多用ワークロードをフル `--fir --vm-fast` で大幅に高速化します。*正直なトレードオフ：* 関数実行中はスタック上に一時的な事前デコード・フレームが存在します。
- **`--fir-only` / `--fir-exclude`**: ゲーム・グラフィックス・DSP・数値計算などでホットな描画／演算ループには素のネイティブ C 速度を求めつつ、機密・ライセンス・アンチチート関数だけを完全 Poly-VM＋Variant Forge で保護したい場合に最適です。*正直なトレードオフ：* 除外された関数は通常のネイティブ機械語でコンパイルされます。

### Mode B の派生コンパイラが `.jds` ファイルを拒否するのはなぜですか？
Mode B（`spawn-variant --dialect auto`）は方言の混在ミスを防ぐため既定で **`strict_dialect = 1`** を有効にし、標準 `.jds` キーワードを拒否するためです。内蔵のコメント・文字列認識マイグレータ（`./nova-lang/nova migrate app.jds -o app.nv`）で移行するか、標準 `.jds` をそのままコンパイルしたい場合は `--compat-jds` を指定してください。

### `v1.6.0` の 3 つのセキュリティ層はどれを選ぶべきですか？
- **Tier 1（`--fir` / `--fir --shield=max` / `--with-stdlib --fir` ＋ `--fir-only`/`--fir-exclude`・`--vm-fast`・`--wrap-every-op`・`v1.6.0` `--anti-step`・`security-audit` / `--strict-secret-entropy` ＋推奨の Variant Forge `--variant` / Mode B または `--forge-seed` プライベートコンパイラ）**: オフライン強化 Poly-VM v4 + MBA v2（`LD_PRELOAD` フック耐性を持つ直接インライン x86-64 システムコール、準同型アフィン・スタック `E(v) = (v * A + B) mod 2^64`、真の一方向 128-bit 定数比較 `_fv_owh128` — Variant Forge では標準暗号定数ゼロの 3 ファミリ `H0` SHA-256 / `H1` BLAKE2s-256 / `H2` ChaCha/ARX＋2..8 回のカスタム `.jvar` ミックスラウンドへ拡張 — 算術・制御スーパーオペコード融合＋検証済み分岐レス二項高速パス、ループ認識型の暗号化 `.rodata` ストリーム復号、深さ `64` までの VM 内部符号化済み自己再帰、アウトオブラインのコールドガード `_fv_guard_*`、`galaga.jds` 全 7/7 関数対応；`.jvar` Variant Forge との併用で 4 種の VM トポロジ `T0`–`T3`・既定の境界ラップ 4..8 段 `wrap_chain`（`--wrap-every-op` オプトイン）・4 種のバイトコード・フレーミング・独自ワイヤ／コンテナ・マジック＋`hdr_perm` `0..5`・出力バイナリ内 `Judecca`/`FIR` 文字列 `0` 件を適用）。**Variant Forge はオープンソースの「無料設計図」弱点を解消してクローズドソースのブラインド解析水準へ引き上げ、`v1.6.0` の `security-audit` と `--anti-step` が低エントロピー設計ミスと動的ステップ解析への耐性を補強します。** 正直な限界：攻撃者 CPU 上でのローカル RAM 物理法則や極小ドメインのオフライン総当たり計算そのものは覆せません。
- **Tier 2（`--external-key`、`--fir-lease`、WASM `--fir-shield`）**: クライアントバイナリ・ブラウザファイル内の復号鍵 0 バイト（透かし入りストリーミング V5：`FBN5` Poly-VM v4 PIC `.firbin`＋直接インライン syscall ランナー＋128-bit Tardos 二重オペコード結託耐性フィンガープリント、`FWM5` `.firwasm` エフェメラル X25519（`/lease` JSON に `session_key` 非送信）＋128 か所ライブ Tardos 秘密ペア透かし、Variant Forge 使用時は独自 `.jvar` マジックにも対応、`firl-trace-watermark` による単独漏洩・2 人結託漏洩の整数 Z スコア `Z >= +3.80σ`・`libm` 不使用・無実ユーザー誤告発ゼロのフォレンジック帰属特定）、既定必須の `--key-out <path>`（`0600`、`--print-key-unsafe` で明示オプトイン）、ドメイン分離された `--external-key`（`"JUDECCA-EXT-KEY-V3\0"`）、`--user-tokens-file` による `bin_id` 拘束トークン ACL と即時失効。ローカル RAM 実行コードはカスタムカーネル／`ptrace`／ブラウザ解析ツールを用いる正規ユーザーに依然ダンプされ得ますが、128-bit Tardos 透かしが単独・結託の双方に対する帰属追跡を、Poly-VM v4＋Variant Forge がダンプ後の解析コスト上昇を提供します。
- **Tier 3（ネイティブ `--fir-enclave` & WASM `--target wasm32 --fir-enclave` / `firl-web-serve` `POST /rpc`）**: クライアント内の機密関数 **0 バイト**。純粋な機密関数はサーバー上の `0600` `HMAC-SHA256` 署名付き `.firsrv` v3（`FIR_ENCLAVE_FLAG_PUBLIC` 公開許可リスト付き・`--allow-fn` でさらに絞り込み可・ゼロシステムコール・100 万命令フューエル制限サンドボックス・トークン／`user_id` 単位 RPC レート制限＋**`v1.6.0` 適応型プローブロックアウト `--enclave-probe-limit N`**、既定 `32`/60 秒、固有引数スイープ時に `ERR_PROBE_LOCKOUT` / HTTP `429`）で実行され、正規ユーザーがクライアント上で `gdb` を使っても機密ロジックをダンプできません。*（正直な注意点：適応型プローブロックアウトは短時間のオラクル収集を阻止しますが、単一の `u8` 引数のように極端に狭いドメインへの低速・分散ブラックボックス照会による露出そのものは数学的に消せないため、広い入力・コンテキストとレート制限を併用して設計してください。）*

### Judecca FIR に外部 Rust クレートへの依存はありますか？
**ゼロです。** `v1.6.0` の `main` ブランチには **Rust ファイルも外部クレートも 0 個**です。単体の `judeccaFIR` バイナリ（`make download-seed`、`libc.so.6` のみ依存、Rust 文字列 `0`、`B1 == B2` 不動点検証＋Ed25519 `.sig` 署名検証済み）とシステム `cc` だけで完全にオフライン開発・自己再ビルド（`make selfhost`）できます。

### Judecca FIR は本当に商用利用も含めて無料ですか？
**はい。** Judecca FIR は **MIT ライセンス** の下で公開されています。
