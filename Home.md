# What is Pitachi
Pitachi is easy to use python module, which allows you to use Hitachi HD44780 controller.

#Overview
* [LCD class](https://github.com/rubikshift/Pitachi/wiki/LCD-class)
* [Custom Characters](https://github.com/rubikshift/Pitachi/wiki/Custom-characters)

# Getting started
To use Pitachi you have to install [raspberry-gpio-python module](https://sourceforge.net/p/raspberry-gpio-python/) and import Pitachi in to your python script. Pitachi repository contains Pitachi_hello.py file, which is an example python script.

## Setting up
You can set up Pitachi, when you create an object of LCD class.

`import Pitachi as lcd`

`display = lcd.LCD(RS_PIN, E_PIN, D_PINS, INTERFACE_LENGTH, NUMBER_OF_LINES, FONT, DISPLAY_WIDTH)`

### Arguments of initialization
1. RS_PIN is GPIO pin connected to RS pin,
2. E_PIN is GPIO pin connected to E pin,
3. D_PINS is a list of GPIO pins connected to D pins. Note that D_PINS should look like this: `D_PINS = [D0, D1, D2, D3, D4, D5, D6, D7]`.  If you use 4bit interface there is no need to connect pins D3, D2, D1, D0,
4. INTERFACE_LENGTH allows only two values:
 * `lcd.settings['8bit']` - 8bit interface,
 * `lcd.settings['4bit']` - 4bit interface (used by default),
5. NUMBER_OF_LINES allows only two values:
 * `lcd.settings['one_line']` - your display has only one line,
 * `lcd.settings['two_lines']` - your display has two lines (used by default),
6. FONT allows only two values:
 * `lcd.settings['font_5x10']` - your display uses 5x10 font,
 * `lcd.settings['font_5x7']` - your display uses 5x7 font (used by default),
7. DISPLAY_WIDTH - just type width of your display. For example: If your display is 40 characters wide, type 40. If your display is 16 character wide, you don't have to type anything, because 16 is default value.
