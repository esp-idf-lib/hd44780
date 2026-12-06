# esp-idf-lib/hd44780

[![Build examples](https://github.com/esp-idf-lib/hd44780/actions/workflows/build.yml/badge.svg)](https://github.com/esp-idf-lib/hd44780/actions/workflows/build.yml)
[![Build docs](https://github.com/esp-idf-lib/hd44780/actions/workflows/build-docs.yml/badge.svg)](https://github.com/esp-idf-lib/hd44780/actions/workflows/build-docs.yml)
[![Validation](https://github.com/esp-idf-lib/hd44780/actions/workflows/validate-component.yml/badge.svg)](https://github.com/esp-idf-lib/hd44780/actions/workflows/validate-component.yml)

Driver for HD44780-compatible character LCDs, both on bare GPIOs and behind an
I²C expander.

* [Documentation](https://esp-idf-lib.github.io/hd44780/)
* [Repository](https://github.com/esp-idf-lib/hd44780)
* [Issues](https://github.com/esp-idf-lib/hd44780/issues)
* [Discussions and questions](https://github.com/esp-idf-lib/core/discussions)
* [Component page at the ESP Component Registry](https://components.espressif.com/components/esp-idf-lib/hd44780)

The whole driver is one 4-bit write routine plus the text functions on top of
it, and the write routine is split from the transport by a single callback.
That is what makes it useful:

- **One driver for every wiring.** Tie the LCD to six GPIOs and leave
  `write_cb` NULL, or hang it on a PCF8574 and pass a callback that writes one
  byte to the expander. The same `hd44780_puts()` works in both cases.
- **Any expander will do.** The callback only has to put a byte on the bus, so
  a PCF8574, a shift register, another port expander or a test stub are all
  equally fine.
- **Works with the 16×2 modules everyone has.** One to four lines, 5×8 and
  5×10 fonts, CGRAM characters, scrolling and the backlight.
- **No busy flag polling.** The driver uses the datasheet timings, so it needs
  only the write direction, which is exactly what an I²C expander can give.
- **Custom characters are first class.** `hd44780_upload_character()` writes
  one of the eight CGRAM slots and returns the cursor to the origin.

## Installation

```sh
idf.py add-dependency esp-idf-lib/hd44780
```

## Wiring

The LCD has to be in 4-bit mode, and the descriptor says how the six control
and data lines are reached:

| Field | Direct GPIO | Through `write_cb` |
|-------|-------------|--------------------|
| `pins.rs` | GPIO number | bit number in the byte |
| `pins.e` | GPIO number | bit number |
| `pins.d4`…`pins.d7` | GPIO numbers | bit numbers |
| `pins.bl` | GPIO number or `HD44780_NOT_USED` | bit number or `HD44780_NOT_USED` |

With a direct connection the driver configures the pins as outputs itself. With
a callback it never touches any GPIO, and the callback receives the whole byte
with the data, RS, E and backlight bits already in place. The `i2c` example uses
a PCF8574 that is wired the usual way — `P0` = RS, `P1` = RW, `P2` = E, `P3` =
backlight, `P4`…`P7` = D4…D7 — and the descriptor is then
`rs = 0, e = 2, d4 = 4, d5 = 5, d6 = 6, d7 = 7, bl = 3`.

`RW` is not used: the driver never reads the LCD, it waits for the datasheet
delays instead (5 ms after power-on, 3 ms for the long commands, 60 µs for the
short ones). This is why it works behind an expander that cannot read at all.

## Usage

```c
#include <hd44780.h>

static hd44780_t lcd = {
    .write_cb = NULL,
    .font = HD44780_FONT_5X8,
    .lines = 2,
    .pins = {
        .rs = GPIO_NUM_19, .e = GPIO_NUM_18,
        .d4 = GPIO_NUM_5,  .d5 = GPIO_NUM_17,
        .d6 = GPIO_NUM_16, .d7 = GPIO_NUM_4,
        .bl = HD44780_NOT_USED
    }
};

ESP_ERROR_CHECK(hd44780_init(&lcd));
ESP_ERROR_CHECK(hd44780_control(&lcd, true, false, false));
ESP_ERROR_CHECK(hd44780_puts(&lcd, "Hello, world!"));

ESP_ERROR_CHECK(hd44780_gotoxy(&lcd, 0, 1));
ESP_ERROR_CHECK(hd44780_puts(&lcd, "second line"));
```

`hd44780_init()` switches the controller to 4-bit mode, sets the number of
lines and the font, clears the display and leaves it on with the cursor hidden —
so after `init()` the display is ready to print at `(0, 0)`.

`hd44780_gotoxy()` addresses one of the four DDRAM lines (`0x00`, `0x40`,
`0x14`, `0x54` for a 20×4 module); the driver does not track the cursor, so the
application sets it before writing wherever it wants text to appear.
`hd44780_clear()` and `hd44780_scroll_left()` / `hd44780_scroll_right()`
displace the whole visible window, which is how the `i2c_scroll` example walks
a long line across a 16-character display.

### 16×1 modules are usually 8×2 inside

A module sold as 16×1 almost always contains the same controller as an 8×2: the
visible line is two halves of eight characters, the first half at DDRAM `0x00`
and the second at `0x40`. Column 15 is not reachable as `col = 15` on line 0 —
the controller stays put or wraps. Print the second half on line 1, columns
0…7:

```c
/* characters 0..7 of the visible line */
ESP_ERROR_CHECK(hd44780_gotoxy(&lcd, 0, 0));
ESP_ERROR_CHECK(hd44780_puts(&lcd, "01234567"));

/* characters 8..15 of the visible line */
ESP_ERROR_CHECK(hd44780_gotoxy(&lcd, 0, 1));
ESP_ERROR_CHECK(hd44780_puts(&lcd, "89abcdef"));

/* "g" sits at visible column 15 */
ESP_ERROR_CHECK(hd44780_gotoxy(&lcd, 7, 1));
```

That is also why `lines = 2` is the right setting for such a module even though
it looks like a single-line display.

### Custom characters

```c
static const uint8_t heart[8] = { 0x00, 0x0a, 0x1f, 0x1f, 0x0e, 0x04, 0x00, 0x00 };

ESP_ERROR_CHECK(hd44780_upload_character(&lcd, 0, heart));
ESP_ERROR_CHECK(hd44780_putc(&lcd, 0));  // character code 0..7
```

The CGRAM holds eight characters of eight rows for a 5×8 font and ten rows for
a 5×10 one; only the low five bits of each byte are displayed. After the upload
the cursor jumps back to `(0, 0)`, so print the position again if the text was
somewhere else.

### Backlight

`hd44780_switch_backlight(&lcd, on)` drives the `bl` pin, or the `bl` bit of
the expander byte when a callback is used, and remembers the state in
`lcd.backlight`. If `pins.bl` is `HD44780_NOT_USED` the function returns
`ESP_ERR_NOT_SUPPORTED` instead of touching anything.

## Examples

- `default` — a 16×2 LCD on bare GPIOs, showing a clock and two custom
  characters.
- `i2c` — the same display on a PCF8574 expander.
- `i2c_scroll` — long text scrolled across an I²C LCD.
- `simplest_barometer` — HD44780, PCF8574 and BMP280 together: pressure and
  temperature on the display.

## Support

For questions and discussions about the component, please use
[Discussions](https://github.com/esp-idf-lib/core/discussions)
at [esp-idf-lib/core](https://github.com/esp-idf-lib/core).

## Contributing

Please read [CONTRIBUTING.md](https://github.com/esp-idf-lib/core/blob/main/CONTRIBUTING.md)
at [esp-idf-lib/core](https://github.com/esp-idf-lib/core).
