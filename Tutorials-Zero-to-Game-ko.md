[日本語](Tutorials-Zero-to-Game-ja) · [English](Tutorials-Zero-to-Game) · **한국어**

# 튜토리얼: 기초부터 게임 개발까지

아래 4개의 짧은 튜토리얼을 순서대로 따라 해 보세요. 각 단계는 1~5분이면 충분하며 `judecca`로 바로 실행할 수 있습니다.

---

## 튜토리얼 1: 첫 번째 `.jds` 프로그램 (1분)

`calc.jds` 파일을 만듭니다.

```rust
word u64;

fn double_plus(x: word, bias: word) -> word {
    return x * 2 + bias;
}

print(double_plus(21, 7));
```

실행합니다.

```bash
./judeccaFIR run calc.jds
# Output: 49
```

---

## 튜토리얼 2: 보호된 약 18 KB 네이티브 실행 파일 컴파일하기 (2분)

`--fir` 옵션을 사용해 `calc.jds`를 Speck128으로 보호된 단독 바이너리로 컴파일합니다.

```bash
# Linux x86-64 executable
./judeccaFIR build calc.jds --fir --function double_plus --args 21,7 -o calc_fir
./calc_fir
# Output: 49

# Windows x86-64 .exe (v1.6.0: x86_64-w64-mingw32-gcc / FIR_CC_WINDOWS로 실제 실행 가능 PE32+ 생성; 스텁만 필요할 때 --allow-experimental-stub 추가)
./judeccaFIR build calc.jds --fir --target windows-x86_64 --function double_plus --args 21,7 -o calc_fir.exe
```

바이너리 크기는 **약 18 KB**에 불과하고 실행 시간은 **1 ms 미만**이며, 내부에 평문 바이트코드가 전혀 남지 않습니다.

---

## 튜토리얼 3: 실행 가능한 디코이 속에 실제 로직 숨기기 (`forge-seal`) (3분)

두 파일을 만듭니다.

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

`real.jds`를 `decoy.jds` 내부에 보이지 않게 봉인합니다.

```bash
./judeccaFIR forge-seal real.jds decoy.jds $(openssl rand -hex 32) dual.j9
```

이제 실행 결과를 비교해 봅니다.
```bash
# 1. Your own builder unlocks the real hidden layer:
./judeccaFIR run dual.j9
# Output: 777

# 2. Portable mode (or any other user's builder!) silently runs the decoy:
JUDECCA_PORTABLE=1 ./judeccaFIR run dual.j9
# Output: 100
```

누군가 에디터로 `dual.j9`를 열어 보더라도 `decoy.jds`(`return 100;`)만 보입니다.

---

## 튜토리얼 4: 순수 `.jds` 25줄로 60 FPS 인터랙티브 GUI 앱 만들기 (5분)

C 코드는 한 줄도 필요 없습니다. `box.jds`를 만듭니다.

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

컴파일하고 실행합니다.

```bash
./judeccaFIR build box.jds --fir --with-stdlib --function main -o box
./box
```

**좌/우 방향키**로 진홍색 사각형을 움직이고 **ESC / Q**로 종료할 수 있습니다!  
동작을 확인했다면 426줄짜리 완전한 아케이드 게임 예제인 `examples/galaga.jds`에서 전체 구조를 살펴보세요.
