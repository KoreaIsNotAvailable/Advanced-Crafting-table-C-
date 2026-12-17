# Microcontroller C++ reference

Everything the **microcontroller** chip understands, taken from the mod's own compiler, so this list is complete:
every type, keyword, operator, built-in function and constant, the limits, and 20 ready-made example programs.
Every example was compile-checked and run with the mod's chip compiler.

The language is the same in every version of the mod (Minecraft 1.20.1, 1.21.1, 1.21.11, 26.3 and 26.4).

**Contents**

1. [How a program runs](#1-how-a-program-runs)
2. [Language](#2-language)
3. [Built-in functions](#3-built-in-functions)
4. [Constants](#4-constants)
5. [Sensors: what `sensorRead` gives](#5-sensors-what-sensorread-gives)
6. [Driving devices from pins](#6-driving-devices-from-pins)
7. [Limits](#7-limits)
8. [Errors](#8-errors)
9. [Example programs](#9-example-programs)

---

## 1. How a program runs

A chip program is written like an Arduino sketch.

```cpp
void setup() {   // optional: runs once, when the chip starts
}

void loop() {    // required: runs once every game tick (20 times a second)
}
```

- Global variables are set up first, then `setup()` runs (that tick runs nothing else), then `loop()` runs once per
  game tick.
- A chip may run **20,000 instructions per tick**. A `loop()` that needs more simply carries on in the next tick.
- `delay(ms)` really pauses the chip: 50 ms = 1 tick, rounded up. If one run of `loop()` was spread over several ticks
  (because of a `delay` or a long calculation), the next run starts straight away in the same tick, as on a real
  board.
- Pins are the legs along the chip's sides (2 per 2 px of chip length; an 8 px chip has 8 pins, numbered 0-7). Solder
  a wire from a leg to a part to use it. Pins start as inputs: call `pinMode(pin, OUTPUT)` before driving one.
- To write code, select a microcontroller in the Engineering Table and press **Edit code** in its panel. Or write it
  on a **USB Drive** and upload it through a machine's USB port.

## 2. Language

### Types

| Write | Is | Notes |
|---|---|---|
| `int`, `long`, `short`, `byte`, `char`, `word`, `size_t`, `int8_t` ... `int64_t`, `uint8_t` ... `uint64_t`, `signed`, `unsigned` (and combinations like `unsigned long`, `long long`) | whole number | All of them are **64-bit signed**. They don't wrap at 8, 16 or 32 bits (`byte b = 255; b++;` gives 256). |
| `float`, `double`, `long double` | decimal number | All are 64-bit (double precision). |
| `bool`, `boolean` | true / false | `true` is 1, `false` is 0. |
| `void` | nothing | For functions that return no value. |

Qualifiers: `const` and `constexpr` make a variable read-only. `static` keeps a local variable's value between calls.
`volatile`, `inline`, `register` and `auto` are accepted and ignored.

### Values you can write

| Kind | Examples |
|---|---|
| Whole numbers | `42`, `-7`, `0xFF` (hex), `0b1010` (binary). Suffixes `u`, `U`, `l`, `L`, `UL` are allowed and ignored. A leading `0` is **not** octal: `010` is 10. |
| Decimals | `3.14`, `.5`, `2e3`, `1.5e-2`, `2.0f` |
| Characters | `'A'`, `'7'`, `'\n'` are whole numbers (their character codes). |
| Text | `"Hello"` (only inside `Serial.print` / `Serial.println` and `drawText`). `"ab" "cd"` are joined. |
| Escapes | `\n` `\t` `\r` `\0` `\\` `\"` `\'` |
| Booleans | `true`, `false` |

### Variables and arrays

```cpp
int count = 0;              // global
const int LED = 3;          // read-only
float speed = 1.5, angle;   // several at once

int notes[8];               // array: 8 values, all 0
int levels[] = {1, 5, 9};   // size from the list
void loop() {
  static int ticks = 0;     // keeps its value between loop() runs
  static int history[16];   // arrays inside functions must be static
  int local = ticks * 2;    // ordinary local variable
  ticks++;
}
```

- Arrays are one-dimensional, hold up to 1,024 values each and 8,192 in total, and must be global or `static`.
- Index with `a[i]`. An index outside the array stops the chip with an error.
- A whole array can't be assigned or passed to a function. Use a global array instead.

### Functions

```cpp
int twice(int x);              // a prototype (optional)

int twice(int x) {
  return x * 2;
}

float average(float a, float b) { return (a + b) / 2; }

void blinkTimes(int pin, int n) {
  for (int i = 0; i < n; i++) {
    digitalWrite(pin, HIGH); delay(100);
    digitalWrite(pin, LOW);  delay(100);
  }
}
```

- Any number of functions; recursion works (up to 200 calls deep).
- Parameters are passed by value. No overloading (two functions can't share a name), no default parameter values.
- A function can't be named like a built-in one (e.g. `delay`, `map`).
- `setup()` and `loop()` take no parameters.

### Statements

| Statement | Example |
|---|---|
| `if` / `else` | `if (x > 5) { ... } else if (x > 2) { ... } else { ... }` |
| `while` | `while (keyAvailable()) { ... }` |
| `do` ... `while` | `do { ... } while (n > 0);` |
| `for` | `for (int i = 0; i < 10; i++) { ... }` |
| `switch` / `case` / `default` | `switch (mode) { case 0: ...; break; case 1: case 2: ...; break; default: ...; }` (whole numbers only) |
| `break` | Leaves a loop or a switch. |
| `continue` | Goes to the next round of a loop. |
| `return` | `return;` or `return value;` |
| Blocks | `{ ... }` with their own local variables |

### Operators

| Group | Operators |
|---|---|
| Arithmetic | `+` `-` `*` `/` `%` (whole-number `/` drops the remainder; `%` works on decimals too) |
| Comparison | `==` `!=` `<` `>` `<=` `>=` |
| Logic | `&&` `\|\|` `!` (with short-circuit) |
| Bits (whole numbers) | `&` `\|` `^` `~` `<<` `>>` |
| Assignment | `=` `+=` `-=` `*=` `/=` `%=` `&=` `\|=` `^=` `<<=` `>>=` |
| Increment / decrement | `x++` `++x` `x--` `--x` (also on array items: `a[i]++`) |
| Conditional | `cond ? a : b` |
| Comma | `a, b` |
| Casts | `(int) x`, `int(x)`, `(float) n`, `float(n)` |

Mixing a whole number and a decimal gives a decimal.

### Preprocessor and other lines

| Line | Effect |
|---|---|
| `#include <objectDisplay.h>` | Turns on the shape and text functions for screens (see 3.9). |
| `#include <...>` (anything else) | Accepted and ignored (`#include <Arduino.h>` is fine). |
| `#define NAME value` | Replaces `NAME` everywhere with `value` (constants only; `#define F(x) ...` with arguments is not supported). |
| Other `#` lines (`#ifdef`, `#pragma`...) | Ignored. |
| `using namespace std;` | Ignored. `std::` before a name is dropped (`std::abs(x)` works). |
| `// comment`, `/* comment */` | Comments. |

### Not supported

Pointers and references (`*`, `&x` as a type, `->`), `String` objects and `char` text arrays, `struct`, `class`,
`enum`, `typedef`, `template`, `namespace`, `goto`, arrays of arrays, arrays as parameters, function overloading,
default parameter values, `#define` with arguments.

## 3. Built-in functions

"int" below means a whole number, "float" a decimal number.

### 3.1 Pins

| Function | Returns | What it does |
|---|---|---|
| `pinMode(pin, mode)` | - | `OUTPUT` lets the chip drive the pin; `INPUT` (or `INPUT_PULLUP`) makes it an input and turns its output off. |
| `digitalRead(pin)` | int | `HIGH` (1) if the pin has any power, else `LOW` (0). |
| `digitalWrite(pin, value)` | - | `HIGH` (anything but 0) gives power 15, `LOW` gives 0. |
| `analogRead(pin)` | int | The pin's power as 0-1023 (power 0-15 scaled up). |
| `analogWrite(pin, value)` | - | 0-255, turned into power 0-15. |
| `redstoneRead(pin)` | int | The pin's power in Minecraft's 0-15. |
| `redstoneWrite(pin, value)` | - | Power 0-15 (values outside are clamped). |
| `pinCount()` | int | How many pins this chip has. |

Only pins set to `OUTPUT` send power out. Using a pin number the chip doesn't have stops the chip with an error.

### 3.2 Time

| Function | Returns | What it does |
|---|---|---|
| `millis()` | int | Milliseconds since the chip started (goes up 50 per tick). |
| `micros()` | int | Microseconds since the chip started (goes up 50,000 per tick). |
| `delay(ms)` | - | Pauses the chip for `ms` milliseconds (rounded up to whole ticks of 50 ms; at most 1 hour). |
| `delayMicroseconds(us)` | - | Does nothing (shorter than a tick). |

### 3.3 Math

| Function | Returns | What it does |
|---|---|---|
| `random(max)` | int | 0 to `max - 1` (0 if `max` <= 0). |
| `random(min, max)` | int | `min` to `max - 1`. |
| `randomSeed(seed)` | - | Restarts the random numbers from `seed`. |
| `abs(x)` | same as x | Absolute value (int or float). |
| `fabs(x)` | float | Absolute value of a decimal. |
| `min(a, b)`, `max(a, b)` | int or float | The smaller / larger (float if either is a float). |
| `constrain(x, lo, hi)` | int or float | `x` kept between `lo` and `hi`. |
| `map(x, inLo, inHi, outLo, outHi)` | int | Re-scales `x` from one range to another (whole numbers, like Arduino). |
| `sq(x)` | same as x | `x * x`. |
| `sqrt(x)` | float | Square root. |
| `pow(base, exp)` | float | `base` to the power `exp`. |
| `exp(x)`, `log(x)`, `log10(x)` | float | e^x, natural log, base-10 log. |
| `sin(x)`, `cos(x)`, `tan(x)` | float | Trigonometry, angles in radians. |
| `asin(x)`, `acos(x)`, `atan(x)` | float | Inverse trigonometry, radians. |
| `atan2(y, x)` | float | The angle of the point (x, y), radians. |
| `floor(x)`, `ceil(x)` | float | Round down / up. |
| `round(x)` | int | Round to the nearest whole number. |
| `bit(n)` | int | `1 << n`. |
| `bitRead(value, n)` | int | Bit `n` of `value` (0 or 1). |

### 3.4 Sound

| Function | Returns | What it does |
|---|---|---|
| `tone(pin, frequency)` | - | Plays a short note (note-block "bit" sound) at that frequency in Hz, moved by octaves into the note-block range. Up to 8 notes per tick. `pin` must exist but needs no speaker. |
| `tone(pin, frequency, duration)` | - | The same; `duration` is ignored (notes are short). |
| `noTone(pin)` | - | Does nothing (notes stop by themselves). |

For a **Speaker** device, use `redstoneWrite` instead (see section 6).

### 3.5 Serial (the chip console)

| Function | Returns | What it does |
|---|---|---|
| `Serial.print(value)` | - | Prints text in quotes, a whole number, a decimal (2 digits after the point) or a bool (1 / 0). |
| `Serial.print(number, DEC / HEX / BIN / OCT)` | - | A whole number in base 10, 16 (capital letters), 2 or 8. |
| `Serial.print(decimal, digits)` | - | A decimal with 0-10 digits after the point. |
| `Serial.println(...)` | - | The same, then a new line. `Serial.println()` alone just ends the line. |
| `Serial.begin(speed)`, `Serial.end()`, `Serial.flush()` | - | Accepted and do nothing. |
| `Serial.available()` | int | Always 0 (nothing types into the console). |
| `Serial.read()` | int | Always -1. |

The newest printed line shows in a placed machine's control panel (sneak + right-click it), in the Test mode of the
Engineering Table and the Advanced Crafting Table, and above the hotbar for a held machine.

### 3.6 Sensors

| Function | Returns | What it does |
|---|---|---|
| `sensorRead(pin)` | float | The reading of the sensor whose OUT leg is wired to `pin` (channel 0). 0 if no sensor is wired there. |
| `sensorRead(pin, channel)` | float | Another channel of the reading (0-7), for sensors that give more than one value. |

What each sensor gives is in section 5. `redstoneRead(pin)` on the same pin gives the sensor's 0-15 level instead.

### 3.7 Screen

A Screen device wired to one of the chip's pins (by its DATA leg), or the machine's only screen. Without a screen
these functions do nothing and `screenWidth()` / `screenHeight()` give 0.

| Function | Returns | What it does |
|---|---|---|
| `screenWidth()`, `screenHeight()` | int | The screen's size in pixels (4 pixels per px of the screen part, at most 128 x 128; the default screen is 64 x 48). |
| `setPixel(x, y, color)` | - | Colours one pixel (off-screen pixels are ignored). |
| `getPixel(x, y)` | int | A pixel's colour (0 off the screen). |
| `clearScreen(color)` | - | Fills the whole screen. |
| `rgb(r, g, b)` | int | A colour from red, green, blue (0-255 each), as `0xRRGGBB`. You can also write colours directly: `0xFF8800`. |

(0, 0) is the top-left corner; x goes right, y goes down.

### 3.8 Keyboard and touch

Right-click a machine with a screen to look at it. Everything you type and click goes to the chips as raw input.

| Function | Returns | What it does |
|---|---|---|
| `keyAvailable()` | int | 1 if a typed key is waiting, else 0. |
| `keyRead()` | int | The next typed key (-1 if none): characters as their codes (`'a'`, `'A'`, `'1'`, `' '`...) and the `KEY_` codes in section 4. |
| `keyDown(code)` | int | 1 while that key is held. Letters as capitals: `keyDown('W')`; special keys: `keyDown(KEY_SHIFT)`. |
| `touched()` | int | 1 while the mouse button is down on the screen. |
| `touchX()`, `touchY()` | int | Where the mouse is on the screen, in screen pixels. |

### 3.9 Shapes and text: `#include <objectDisplay.h>`

These need `#include <objectDisplay.h>` at the top. There are no built-in pictures: draw your own.

| Function | What it draws |
|---|---|
| `drawLine(x0, y0, x1, y1, color)` | A line. |
| `drawRect(x, y, w, h, color)` | A rectangle outline. |
| `fillRect(x, y, w, h, color)` | A filled rectangle. |
| `drawCircle(x, y, r, color)` | A circle outline (radius up to 512). |
| `fillCircle(x, y, r, color)` | A filled circle. |
| `drawTriangle(x0, y0, x1, y1, x2, y2, color)` | A triangle outline. |
| `fillTriangle(x0, y0, x1, y1, x2, y2, color)` | A filled triangle. |
| `drawText(x, y, "text", color)` / `drawText(x, y, "text", color, size)` | Text (must be in quotes). |
| `drawNumber(x, y, number, color)` / `(..., color, size)` | A whole number. |
| `drawChar(x, y, character, color)` / `(..., color, size)` | One character, e.g. `'A'` or a key from `keyRead()`. |

Text details: the font is 3 x 5 pixels, capitals only (small letters are drawn as capitals), each character takes 4
pixels across. `size` (1-8, default 1) scales everything. `\n` in text starts a new line 6 pixels lower. It has
`0-9`, `A-Z`, space and ``! " # $ % & ' ( ) * + , - . / : ; < = > ? @ [ \ ] ^ _ ` { | } ~``. Any other character is a
solid block.

### 3.10 Network (machines linked with a Network Cable)

Wire a pin to a **Connector** device. Two placed machines linked by a Network Cable talk through connectors on the
same channel.

| Function | Returns | What it does |
|---|---|---|
| `netSend(pin, number)` | - | Sends a whole number to the other machine (up to 256 waiting numbers per channel). |
| `netAvailable(pin)` | int | 1 if a number has arrived. |
| `netRead(pin)` | int | The next number that arrived (0 if none). |

## 4. Constants

| Name | Value |
|---|---|
| `HIGH`, `LOW` | 1, 0 |
| `INPUT`, `OUTPUT`, `INPUT_PULLUP` | 0, 1, 2 |
| `true`, `false` | 1, 0 |
| `DEC`, `HEX`, `BIN`, `OCT` | 10, 16, 2, 8 |
| `NULL` | 0 |
| `LSBFIRST`, `MSBFIRST` | 0, 1 |
| `A0` ... `A15`, `D0` ... `D15` | 0 ... 15 (pin numbers, so Arduino code like `analogRead(A0)` works) |
| `PI` | 3.14159... |
| `HALF_PI`, `TWO_PI` | PI / 2, PI x 2 |
| `DEG_TO_RAD`, `RAD_TO_DEG` | PI / 180, 180 / PI |
| `EULER` | 2.71828... |

**Key codes** (for `keyRead()` and `keyDown()`):

| Name | Code | Name | Code |
|---|---|---|---|
| `KEY_BACKSPACE` | 8 | `KEY_HOME` | 132 |
| `KEY_TAB` | 9 | `KEY_END` | 133 |
| `KEY_ENTER` | 10 | `KEY_PAGE_UP` | 134 |
| `KEY_ESCAPE` | 27 | `KEY_PAGE_DOWN` | 135 |
| `KEY_SPACE` | 32 | `KEY_SHIFT` | 136 |
| `KEY_DELETE` | 127 | `KEY_CTRL` | 137 |
| `KEY_UP` | 128 | `KEY_ALT` | 138 |
| `KEY_DOWN` | 129 | `KEY_F1` ... `KEY_F12` | 140 ... 151 |
| `KEY_LEFT` | 130 | | |
| `KEY_RIGHT` | 131 | | |

Printable keys come as their characters (`'a'` is 97, `'A'` is 65, `'0'` is 48).

## 5. Sensors: what `sensorRead` gives

Wire the sensor's OUT leg to a chip pin. `redstoneRead(pin)` gives its 0-15 level; `sensorRead` gives the real value.

| Sensor | `sensorRead(pin)` (channel 0) | Other channels | 0-15 level |
|---|---|---|---|
| Heat sensor | Degrees C (biome, plus lava, fire, magma nearby) | | Higher when hotter |
| Weather sensor | 0 clear, 1 rain, 2 thunder, 3 snow | | 0 clear, 4 snow, 8 rain, 15 thunder |
| Light sensor | Brightness 0-15 | | Same |
| Motion sensor | How many creatures move within 8 blocks | | 15 while something moves |
| Distance sensor | Blocks to the block in front (-1 = none within 16) | | 15 right in front, less further away |
| Humidity sensor | Percent | | Percent scaled to 0-15 |
| Altimeter | Height (y) | | 0 at the world's bottom, 15 at the top |
| Tilt sensor | Pitch (where you look up/down, degrees) | `sensorRead(pin, 1)`: yaw (0-359) | 0 straight down, 15 straight up |
| Speedometer | Blocks per second (held or worn) | | 15 = sprint-jumping |
| Metal detector | Blocks to the nearest ore within 7 (-1 = none) | | 15 right next to one |
| Player detector | How many other players are within 6 blocks | | 15 when one is near |
| Heart monitor | Your health (held or worn) | `sensorRead(pin, 1)`: max health | 15 = full health |
| GPS | x (needs a view of the sky) | `sensorRead(pin, 1)`: y, `sensorRead(pin, 2)`: z | 15 with a view of the sky |

## 6. Driving devices from pins

| Device | How to drive it from a chip |
|---|---|
| Lamp, piston, any redstone part | `digitalWrite(pin, HIGH / LOW)` or `redstoneWrite(pin, 0-15)` |
| RGB LED | Its R, G and B legs on three pins: `analogWrite(pin, 0-255)` (or `redstoneWrite` 0-15) on each. |
| 7-segment display | `redstoneWrite(pin, 0-15)`: shows 0-9, then A-F. |
| Motor | `redstoneWrite(pin, 0-15)`: the speed. |
| Speaker | `redstoneWrite(pin, 1-15)`: plays a note when the level changes; the level is the pitch. |
| Screen | Wire DATA to a pin, then use the screen functions (3.7-3.9). |
| Connector | Wire to a pin, then `netSend` / `netRead` (3.10). |

## 7. Limits

| Limit | Value |
|---|---|
| Program text | 20,000 characters |
| Instructions per tick | 20,000 (then the run carries on next tick) |
| Function calls deep (recursion) | 200 |
| One array | 1,024 values |
| All arrays together | 8,192 values |
| Global variables | 1,024 |
| Compiled code | 65,536 instructions |
| `delay` | At most 1 hour |
| Notes per tick (`tone`) | 8 |
| Screen size | Up to 128 x 128 pixels |
| Waiting network numbers | 256 per channel |

## 8. Errors

**Compile errors.** The code editor checks the code as you type and shows the line and what is wrong, e.g.
*"Line 4: x isn't declared"* or *"Chip code needs a void loop() function"*. Code with errors can still be saved, but
that chip doesn't run; its console says *"Chip N doesn't compile: ..."*.

**Run-time errors** stop the chip:
- a pin number the chip doesn't have
- a whole number divided by zero (`/ 0` or `% 0`)
- an array index out of range
- calls nested too deep (endless recursion)
- an expression too deep to work out

The console then shows *"[chip stopped] Line N: ..."* and all the chip's pins turn off. Changing and saving the code
restarts it.

Warning (not an error): a program without `setup()` gets a reminder that all pins start as inputs.

## 9. Example programs

All of these compile and run as they are. The same files are in the `examples/` folder.

| # | Program | Shows |
|---|---|---|
| 1 | [Starter code](#1-starter-code-01_startercpp) | What a new microcontroller starts with (the editor's *Starter code* button). A button on pin 0 blinks a lamp on pin 1. |
| 2 | [Blink](#2-blink-02_blinkcpp) | The smallest useful program. |
| 3 | [Night light](#3-night-light-03_night_lightcpp) | Light sensor + lamp. |
| 4 | [Parking meter](#4-parking-meter-04_distance_displaycpp) | Distance sensor + 7-segment display. |
| 5 | [Rainbow LED](#5-rainbow-led-05_rgb_cyclecpp) | RGB LED colour cycle with `sin()` and `analogWrite()`. |
| 6 | [Fan speed knob](#6-fan-speed-knob-06_motor_knobcpp) | Potentiometer + motor. |
| 7 | [Melody](#7-melody-07_melodycpp) | `tone()` with an array of frequencies. |
| 8 | [Motion siren](#8-motion-siren-08_speaker_alarmcpp) | Motion sensor + speaker. |
| 9 | [Serial printing](#9-serial-printing-09_serialcpp) | Every `Serial.print` format. |
| 10 | [Pocket GPS](#10-pocket-gps-10_gps_screencpp) | GPS + screen, with `drawText` / `drawNumber`. |
| 11 | [Typing screen](#11-typing-screen-11_typing_screencpp) | Keyboard and touch input (from the README). |
| 12 | [Paint](#12-paint-12_paintcpp) | A drawing app: touch to paint, keys to pick colours. |
| 13 | [Bouncing ball](#13-bouncing-ball-13_bouncing_ballcpp) | Animation with float positions. |
| 14 | [Arrow-key movement](#14-arrow-key-movement-14_arrow_keyscpp) | Held keys with `keyDown()`. |
| 15 | [Network sender](#15-network-sender-15_net_sendercpp) | Sends a lever's state through a Network Cable. |
| 16 | [Network receiver](#16-network-receiver-16_net_receivercpp) | The other end: drives a lamp. |
| 17 | [Dice](#17-dice-17_dicecpp) | `random()` + 7-segment display. |
| 18 | [Thermostat](#18-thermostat-18_thermostatcpp) | Heat sensor, fan motor and warning lamp, with `#define`, `map()` and `constrain()`. |
| 19 | [Health bar](#19-health-bar-19_health_barcpp) | Heart monitor (two channels) + screen. |
| 20 | [Fibonacci](#20-fibonacci-20_recursioncpp) | Functions and recursion. |

### 1. Starter code (`01_starter.cpp`)

What a new microcontroller starts with (the editor's *Starter code* button). A button on pin 0 blinks a lamp on pin 1.

```cpp
// Microcontroller code (C++, like an Arduino sketch).
// setup() runs once, loop() runs every game tick (20 times a second).
// Pins are the legs along the chip's sides: solder a wire to a leg to use it.

const int BUTTON = 0;   // a lever or button soldered to pin 0
const int LAMP = 1;     // a lamp soldered to pin 1

void setup() {
  pinMode(BUTTON, INPUT);
  pinMode(LAMP, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  if (digitalRead(BUTTON) == HIGH) {
    // Blink while the button is on.
    digitalWrite(LAMP, HIGH);
    delay(250);
    digitalWrite(LAMP, LOW);
    delay(250);
    Serial.println("blink");
  }
}
```

### 2. Blink (`02_blink.cpp`)

The smallest useful program.

```cpp
// Blink a lamp on pin 0 once a second.
void setup() {
  pinMode(0, OUTPUT);
}

void loop() {
  digitalWrite(0, HIGH);
  delay(500);
  digitalWrite(0, LOW);
  delay(500);
}
```

### 3. Night light (`03_night_light.cpp`)

Light sensor + lamp.

```cpp
// Night light: a light sensor's OUT on pin 0, a lamp on pin 1.
// The lamp turns on when it gets dark (brightness below 7).
const int SENSOR = 0;
const int LAMP = 1;

void setup() {
  pinMode(SENSOR, INPUT);
  pinMode(LAMP, OUTPUT);
}

void loop() {
  float light = sensorRead(SENSOR);   // 0-15
  digitalWrite(LAMP, light < 7 ? HIGH : LOW);
}
```

### 4. Parking meter (`04_distance_display.cpp`)

Distance sensor + 7-segment display.

```cpp
// Parking meter: a distance sensor on pin 0, a 7-segment display on pin 1.
// Shows the blocks to the nearest block in front (0-9), F when nothing is in range.
void setup() {
  pinMode(0, INPUT);
  pinMode(1, OUTPUT);
}

void loop() {
  int blocks = (int) sensorRead(0);   // -1 = nothing within 16 blocks
  if (blocks < 0 || blocks > 9) {
    redstoneWrite(1, 15);             // the display shows F
  } else {
    redstoneWrite(1, blocks);
  }
}
```

### 5. Rainbow LED (`05_rgb_cycle.cpp`)

RGB LED colour cycle with `sin()` and `analogWrite()`.

```cpp
// Rainbow: an RGB LED's R, G and B legs on pins 0, 1 and 2.
float hue = 0;

void setup() {
  for (int p = 0; p < 3; p++) {
    pinMode(p, OUTPUT);
  }
}

void loop() {
  hue += 0.05;
  if (hue > TWO_PI) hue -= TWO_PI;
  analogWrite(0, (int) (127 + 127 * sin(hue)));
  analogWrite(1, (int) (127 + 127 * sin(hue + TWO_PI / 3)));
  analogWrite(2, (int) (127 + 127 * sin(hue + 2 * TWO_PI / 3)));
}
```

### 6. Fan speed knob (`06_motor_knob.cpp`)

Potentiometer + motor.

```cpp
// Fan speed: a potentiometer's OUT on pin 0, a motor on pin 1.
// Turning the knob (its value, 0-15) sets the motor's speed.
void setup() {
  pinMode(0, INPUT);
  pinMode(1, OUTPUT);
}

void loop() {
  redstoneWrite(1, redstoneRead(0));
}
```

### 7. Melody (`07_melody.cpp`)

`tone()` with an array of frequencies.

```cpp
// Plays a short tune with tone() when the button on pin 0 is pressed.
int notes[] = {262, 294, 330, 349, 392, 440, 494, 523};
bool wasDown = false;

void setup() {
  pinMode(0, INPUT);
}

void loop() {
  bool down = digitalRead(0) == HIGH;
  if (down && !wasDown) {
    for (int i = 0; i < 8; i++) {
      tone(0, notes[i]);
      delay(150);
    }
  }
  wasDown = down;
}
```

### 8. Motion siren (`08_speaker_alarm.cpp`)

Motion sensor + speaker.

```cpp
// Motion alarm: a motion sensor on pin 0, a speaker on pin 1.
// While something moves nearby, the speaker plays a two-tone siren.
bool high = false;

void setup() {
  pinMode(0, INPUT);
  pinMode(1, OUTPUT);
}

void loop() {
  if (sensorRead(0) > 0) {        // how many creatures are moving
    high = !high;
    redstoneWrite(1, high ? 13 : 6);  // power level = pitch
    delay(200);
  } else {
    redstoneWrite(1, 0);
  }
}
```

### 9. Serial printing (`09_serial.cpp`)

Every `Serial.print` format.

```cpp
// Printing to the chip console with Serial.
void setup() {
  Serial.begin(9600);
  Serial.println("Hello from the chip!");
  Serial.print("255 in hex: ");
  Serial.println(255, HEX);       // FF
  Serial.print("5 in binary: ");
  Serial.println(5, BIN);         // 101
  Serial.print("pi: ");
  Serial.println(PI, 4);          // 3.1416
}

void loop() {
  static int seconds = 0;
  Serial.print("Running for ");
  Serial.print(seconds);
  Serial.println(" s");
  seconds++;
  delay(1000);
}
```

### 10. Pocket GPS (`10_gps_screen.cpp`)

GPS + screen, with `drawText` / `drawNumber`.

```cpp
// Pocket GPS: a GPS on pin 0, a screen wired to pin 1.
#include <objectDisplay.h>

void setup() {
  pinMode(0, INPUT);
}

void loop() {
  int white = rgb(255, 255, 255);
  int green = rgb(80, 220, 120);
  clearScreen(rgb(10, 20, 30));
  drawText(2, 2, "GPS", green, 2);

  if (redstoneRead(0) == 0) {
    drawText(2, 16, "NO SKY", rgb(255, 80, 80), 1);
    return;
  }

  drawText(2, 16, "X", white, 1);
  drawNumber(10, 16, (int) sensorRead(0, 0), white, 1);
  drawText(2, 24, "Y", white, 1);
  drawNumber(10, 24, (int) sensorRead(0, 1), white, 1);
  drawText(2, 32, "Z", white, 1);
  drawNumber(10, 32, (int) sensorRead(0, 2), white, 1);
}
```

### 11. Typing screen (`11_typing_screen.cpp`)

Keyboard and touch input (from the README).

```cpp
#include <objectDisplay.h>
int x = 2;
void setup() { clearScreen(rgb(0, 0, 40)); }
void loop() {
  while (keyAvailable()) {
    int k = keyRead();
    if (k == KEY_ENTER) { clearScreen(rgb(0, 0, 40)); x = 2; }
    else if (k >= 32 && k < 127) { drawChar(x, 2, k, rgb(255, 255, 255), 1); x += 4; }
  }
  if (touched()) fillCircle(touchX(), touchY(), 1, rgb(255, 200, 0));
}
```

### 12. Paint (`12_paint.cpp`)

A drawing app: touch to paint, keys to pick colours.

```cpp
#include <objectDisplay.h>

// Paint: drag to draw, 1-4 picks a color, Enter clears.
int color;
int palette[4];

void setup() {
  palette[0] = rgb(255, 80, 80);
  palette[1] = rgb(255, 210, 60);
  palette[2] = rgb(80, 220, 120);
  palette[3] = rgb(90, 150, 255);
  color = palette[0];
  clearScreen(rgb(16, 18, 40));
  drawText(4, 4, "PAINT", rgb(255, 220, 90), 2);
}

void loop() {
  while (keyAvailable()) {
    int k = keyRead();
    if (k >= '1' && k <= '4') color = palette[k - '1'];
    if (k == KEY_ENTER) clearScreen(rgb(16, 18, 40));
  }

  if (touched()) {
    fillCircle(touchX(), touchY(), 2, color);
  }

  for (int i = 0; i < 4; i++) {
    fillRect(4 + i * 10, screenHeight() - 10, 8, 8, palette[i]);
    if (palette[i] == color) drawRect(3 + i * 10, screenHeight() - 11, 10, 10, rgb(255, 255, 255));
  }
}
```

### 13. Bouncing ball (`13_bouncing_ball.cpp`)

Animation with float positions.

```cpp
// A ball bouncing around the screen (screen wired to any pin).
#include <objectDisplay.h>

float x = 10, y = 10;
float dx = 1.5, dy = 1.0;
const int R = 3;

void setup() {
}

void loop() {
  int w = screenWidth();
  int h = screenHeight();
  x += dx;
  y += dy;
  if (x < R || x > w - R) dx = -dx;
  if (y < R || y > h - R) dy = -dy;
  clearScreen(rgb(0, 0, 0));
  fillCircle((int) x, (int) y, R, rgb(255, 160, 40));
}
```

### 14. Arrow-key movement (`14_arrow_keys.cpp`)

Held keys with `keyDown()`.

```cpp
// Move a square with the arrow keys or WASD (held keys).
#include <objectDisplay.h>

int px = 20, py = 20;

void setup() {
}

void loop() {
  if (keyDown(KEY_LEFT) || keyDown('A')) px--;
  if (keyDown(KEY_RIGHT) || keyDown('D')) px++;
  if (keyDown(KEY_UP) || keyDown('W')) py--;
  if (keyDown(KEY_DOWN) || keyDown('S')) py++;
  px = constrain(px, 0, screenWidth() - 4);
  py = constrain(py, 0, screenHeight() - 4);
  clearScreen(rgb(20, 20, 30));
  fillRect(px, py, 4, 4, rgb(90, 200, 255));
}
```

### 15. Network sender (`15_net_sender.cpp`)

Sends a lever's state through a Network Cable.

```cpp
// Network sender: a lever on pin 0, a Connector (linked with a Network Cable) on pin 1.
// Sends the lever's state to the other machine whenever it changes.
int last = -1;

void setup() {
  pinMode(0, INPUT);
}

void loop() {
  int now = digitalRead(0);
  if (now != last) {
    netSend(1, now);
    last = now;
  }
}
```

### 16. Network receiver (`16_net_receiver.cpp`)

The other end: drives a lamp.

```cpp
// Network receiver: a Connector on pin 0 (same channel as the sender's), a lamp on pin 1.
void setup() {
  pinMode(1, OUTPUT);
}

void loop() {
  while (netAvailable(0)) {
    digitalWrite(1, netRead(0) ? HIGH : LOW);
  }
}
```

### 17. Dice (`17_dice.cpp`)

`random()` + 7-segment display.

```cpp
// Dice: press the button on pin 0 to roll; a 7-segment display on pin 1 shows 1-6.
bool wasDown = false;

void setup() {
  pinMode(0, INPUT);
  pinMode(1, OUTPUT);
  randomSeed(millis());
}

void loop() {
  bool down = digitalRead(0) == HIGH;
  if (down && !wasDown) {
    redstoneWrite(1, random(1, 7));
  }
  wasDown = down;
}
```

### 18. Thermostat (`18_thermostat.cpp`)

Heat sensor, fan motor and warning lamp, with `#define`, `map()` and `constrain()`.

```cpp
// Thermostat: a heat sensor on pin 0, a fan motor on pin 1, a warning lamp on pin 2.
#define TOO_HOT 30
#define DANGER 80

void setup() {
  pinMode(0, INPUT);
  pinMode(1, OUTPUT);
  pinMode(2, OUTPUT);
}

void loop() {
  float celsius = sensorRead(0);
  // Fan speed grows with the heat above TOO_HOT.
  int speed = (int) map((long) celsius, TOO_HOT, DANGER, 0, 15);
  redstoneWrite(1, celsius > TOO_HOT ? constrain(speed, 1, 15) : 0);
  digitalWrite(2, celsius >= DANGER ? HIGH : LOW);
}
```

### 19. Health bar (`19_health_bar.cpp`)

Heart monitor (two channels) + screen.

```cpp
// Health bar for a worn or held machine: a heart monitor on pin 0, a screen on pin 1.
#include <objectDisplay.h>

void setup() {
}

void loop() {
  float health = sensorRead(0);
  float most = sensorRead(0, 1);
  int w = screenWidth() - 4;
  int filled = most > 0 ? (int) (w * health / most) : 0;
  clearScreen(rgb(0, 0, 0));
  drawRect(1, 1, w + 2, 10, rgb(255, 255, 255));
  fillRect(2, 2, filled, 8, health < most / 3 ? rgb(255, 60, 60) : rgb(60, 220, 90));
  drawNumber(2, 14, (int) health, rgb(255, 255, 255), 2);
}
```

### 20. Fibonacci (`20_recursion.cpp`)

Functions and recursion.

```cpp
// Functions and recursion: prints the first Fibonacci numbers once.
int fib(int n) {
  if (n < 2) return n;
  return fib(n - 1) + fib(n - 2);
}

void setup() {
  for (int i = 0; i <= 15; i++) {
    Serial.print(fib(i));
    Serial.print(" ");
  }
  Serial.println();
}

void loop() {
}
```

