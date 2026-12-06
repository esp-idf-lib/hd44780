hd44780: driver for HD44780-compatible character LCDs
======================================================

The driver is one 4-bit write routine plus the text functions on top of it, and
the write routine is separated from the transport by a single callback. That is
what makes it useful:

- one driver for every wiring: tie the LCD to six GPIOs and leave ``write_cb``
  NULL, or hang it on a PCF8574 and pass a callback that writes one byte to the
  expander — the same ``hd44780_puts()`` works in both cases;
- the callback only has to put a byte on the bus, so a PCF8574, a shift
  register, another port expander or a test stub are all equally fine;
- one to four lines, 5×8 and 5×10 fonts, CGRAM characters, scrolling and the
  backlight;
- no busy flag polling: the driver uses the datasheet timings, so it needs only
  the write direction, which is exactly what an I²C expander can give.

Wiring
------

The LCD has to work in 4-bit mode. With a direct connection the fields of
``hd44780_t.pins`` are GPIO numbers and the driver configures them as outputs
itself. With a ``write_cb`` they are bit numbers in the byte that the callback
sends, and the driver never touches a GPIO:

.. list-table::
   :header-rows: 1

   * - Field
     - Direct GPIO
     - Through ``write_cb``
   * - ``pins.rs``, ``pins.e``
     - GPIO number
     - bit number
   * - ``pins.d4``…``pins.d7``
     - GPIO numbers
     - bit numbers
   * - ``pins.bl``
     - GPIO number or ``HD44780_NOT_USED``
     - bit number or ``HD44780_NOT_USED``

The ``i2c`` example uses the usual PCF8574 wiring — ``P0`` = RS, ``P1`` = RW,
``P2`` = E, ``P3`` = backlight, ``P4``…``P7`` = D4…D7 — so the descriptor is
``rs = 0, e = 2, d4 = 4, d5 = 5, d6 = 6, d7 = 7, bl = 3``.

``RW`` is not used. The driver never reads the LCD: it waits for the datasheet
delays instead, 5 ms after power-on, 3 ms for the long commands and 60 µs for
the short ones. That is why it works behind an expander that cannot read at
all.

Usage
-----

.. code-block:: c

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
    ESP_ERROR_CHECK(hd44780_puts(&lcd, "Hello, world!"));
    ESP_ERROR_CHECK(hd44780_gotoxy(&lcd, 0, 1));
    ESP_ERROR_CHECK(hd44780_puts(&lcd, "second line"));

``hd44780_init()`` switches the controller to 4-bit mode, sets the number of
lines and the font, clears the display and leaves it on with the cursor hidden,
so after ``init()`` the display is ready to print at ``(0, 0)``.

The driver does not track the cursor: ``hd44780_gotoxy()`` sets it, using the
four DDRAM line addresses (``0x00``, ``0x40``, ``0x14``, ``0x54`` for a 20×4
module), and the application calls it before writing wherever the text has to
appear. ``hd44780_clear()`` clears the display and
``hd44780_scroll_left()`` / ``hd44780_scroll_right()`` shift the whole visible
window, which is how the ``i2c_scroll`` example walks a long line across a
16-character display.

16×1 modules are usually 8×2 inside
-----------------------------------

A module sold as 16×1 almost always contains the same controller as an 8×2: the
visible line is two halves of eight characters, the first half at DDRAM
``0x00`` and the second at ``0x40``. Column 15 is not reachable as ``col = 15``
on line 0 — the controller stays put or wraps. Print the second half on line 1,
columns 0…7:

.. code-block:: c

    /* characters 0..7 of the visible line */
    ESP_ERROR_CHECK(hd44780_gotoxy(&lcd, 0, 0));
    ESP_ERROR_CHECK(hd44780_puts(&lcd, "01234567"));

    /* characters 8..15 of the visible line */
    ESP_ERROR_CHECK(hd44780_gotoxy(&lcd, 0, 1));
    ESP_ERROR_CHECK(hd44780_puts(&lcd, "89abcdef"));

    /* "g" sits at visible column 15 */
    ESP_ERROR_CHECK(hd44780_gotoxy(&lcd, 7, 1));

That is also why ``lines = 2`` is the right setting for such a module even
though it looks like a single-line display.

Custom characters
-----------------

.. code-block:: c

    static const uint8_t heart[8] = { 0x00, 0x0a, 0x1f, 0x1f, 0x0e, 0x04, 0x00, 0x00 };

    ESP_ERROR_CHECK(hd44780_upload_character(&lcd, 0, heart));
    ESP_ERROR_CHECK(hd44780_putc(&lcd, 0));

The CGRAM holds eight characters, eight rows each for a 5×8 font and ten rows
for a 5×10 one; only the low five bits of every byte are displayed. The upload
leaves the cursor at ``(0, 0)``, so set the position again if the text was
somewhere else.

Backlight
---------

``hd44780_switch_backlight()`` drives the ``bl`` pin, or the ``bl`` bit of the
expander byte when a callback is used, and keeps the state in ``lcd.backlight``.
With ``pins.bl`` set to ``HD44780_NOT_USED`` the function returns
``ESP_ERR_NOT_SUPPORTED`` and touches nothing.

Examples
--------

- ``default`` — a 16×2 LCD on bare GPIOs, showing a clock and two custom
  characters.
- ``i2c`` — the same display on a PCF8574 expander.
- ``i2c_scroll`` — long text scrolled across an I²C LCD.
- ``simplest_barometer`` — HD44780, PCF8574 and BMP280 together: pressure and
  temperature on the display.

 .. doxygenfile:: hd44780.h
