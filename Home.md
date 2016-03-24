# What is Pitachi
Pitachi is easy to use python module, which allows you to use Hitachi HD44780 controller.
# Getting started
To use Pitachi you have to install [raspberry-gpio-python module](https://sourceforge.net/p/raspberry-gpio-python/) and import Pitachi in to your python script.
## LCD class
Pitachi provides LCD class, which allows you to use LCD with your Raspberry Pi.
List of methods in LCD class (except initialization methods):
* write
* center
* go_to_second_line
* clear
* cursor_home
* cursor_move_direction
* enable_display_cursor
* move_cursor_shift_display
* set_interface_length
* set_CGRAM_address
* add_custom_character
* print_custom_character
* set_DDRAM_address
* cmd