**日本語** · [English](Tutorials-Zero-to-Game) · [한국어](Tutorials-Zero-to-Game-ko)

# チュートリアル：ゼロからゲーム開発まで

以下の 4 つの短いチュートリアルを順番に進めてみてください。各ステップは 1〜5 分で完了し、`judecca` ですぐに動作します。

---

## チュートリアル 1：最初の `.jds` プログラム（1 分）

`calc.jds` を作成します。

```rust
word u64;

fn double_plus(x: word, bias: word) -> word {
    return x * 2 + bias;
}

print(double_plus(21, 7));
```

実行します。

```bash
./judeccaFIR run calc.jds
# Output: 49
```

---

## チュートリアル 2：保護された約 18 KB のネイティブ実行ファイルをコンパイルする（2 分）

`--fir` を使って、`calc.jds` を Speck128 で保護されたスタンドアロンバイナリにコンパイルします。

```bash
# Linux x86-64 executable
./judeccaFIR build calc.jds --fir --function double_plus --args 21,7 -o calc_fir
./calc_fir
# Output: 49

# Windows x86-64 .exe (v1.6.0: x86_64-w64-mingw32-gcc / FIR_CC_WINDOWS で実動作 PE32+ を生成; スタブのみ必要な場合は --allow-experimental-stub を追加)
./judeccaFIR build calc.jds --fir --target windows-x86_64 --function double_plus --args 21,7 -o calc_fir.exe
```

バイナリサイズはわずか **約 18 KB**、実行時間は **1 ms 未満** で、内部に平文のバイトコードは一切含まれていません。

---

## チュートリアル 3：実行可能なデコイの中に本物のロジックを隠す（`forge-seal`）（3 分）

2 つのファイルを作成します。

```bash
cat > real.jds <<'JDS'
word u64;
fn secret() -> word { return 777; }
print(secret());
JDS

cat > decoy.jds <<'JDS'
word u64;
fn secret() -> word { return 100; }
print(secret());
JDS
```

`real.jds` を `decoy.jds` の内部へ不可視封印します。

```bash
./judeccaFIR forge-seal real.jds decoy.jds $(openssl rand -hex 32) dual.j9
```

挙動を確認してみましょう。
```bash
# 1. Your own builder unlocks the real hidden layer:
./judeccaFIR run dual.j9
# Output: 777

# 2. Portable mode (or any other user's builder!) silently runs the decoy:
JUDECCA_PORTABLE=1 ./judeccaFIR run dual.j9
# Output: 100
```

誰かが `dual.j9` をエディタで開いても、見えるのは `decoy.jds`（`return 100;`）だけです。

---

## チュートリアル 4：純粋 `.jds` 25 行で 60 FPS インタラクティブ GUI アプリを書く（5 分）

C コードは一切不要です。`box.jds` を作成します。

```rust
word u64;

fn main() -> word {
    gui_open(480, 320);
    let mut x: word = 220;
    let mut y: word = 140;
    let mut running: word = 1;

    while running == 1 {
        // Quit on ESC (41), Q (20), or Window Close (255)
        if gui_key(41) == 1 || gui_key(20) == 1 || gui_key(255) == 1 {
            running = 0;
        } else {
            if gui_key(80) == 1 && x > 8 { x -= 5; } else { x = x; }   // Left
            if gui_key(79) == 1 && x < 432 { x += 5; } else { x = x; } // Right
        }

        gui_clear(0x0F1115);            // Deep obsidian background
        gui_rect(x, y, 40, 40, 0xC41A28); // Crimson player box
        gui_num(16, 16, x, 0xF5F6F8);     // Live X coordinate HUD
        gui_present();
        gui_sleep(16);                    // ~60 FPS
    }

    gui_close();
    return 0;
}
```

コンパイルして実行します。

```bash
./judeccaFIR build box.jds --fir --with-stdlib --function main -o box
./box
```

**左右矢印キー** で深紅の四角形を動かし、**ESC / Q** で終了できます！  
動作を確認できたら、426 行の完全なアーケードゲーム実装である `examples/galaga.jds` もぜひご覧ください。
