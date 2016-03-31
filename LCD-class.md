# LCD class
Pitachi provides LCD class, which allows you to use LCD with your Raspberry Pi. All methods use predefined arguments. All arguments you can find in `setttings[]` python dictionary. Here you can find a list of methods and their arguments:
* [write](https://github.com/rubikshift/Pitachi/wiki/LCD-class#write)
* [center](https://github.com/rubikshift/Pitachi/wiki/LCD-class#center)
* [go_to_second_line](https://github.com/rubikshift/Pitachi/wiki/LCD-class#go_to_second_line)
* [clear](https://github.com/rubikshift/Pitachi/wiki/LCD-class#clear)
* [cursor_home](https://github.com/rubikshift/Pitachi/wiki/LCD-class#cursor_home)
* [cursor_move_direction](https://github.com/rubikshift/Pitachi/wiki/LCD-class#cursor_move_direction)
* [enable_display_cursor](https://github.com/rubikshift/Pitachi/wiki/LCD-class#enable_display_cursor)
* [move_cursor_shift_display](https://github.com/rubikshift/Pitachi/wiki/LCD-class#move_cursor_shift_display)
* [set_interface_length](https://github.com/rubikshift/Pitachi/wiki/LCD-class#set_interface_length)
* [set_CGRAM_address](https://github.com/rubikshift/Pitachi/wiki/LCD-class#set_CGRAM_address)
* [add_custom_character](https://github.com/rubikshift/Pitachi/wiki/LCD-class#add_custom_character)
* [print_custom_character](https://github.com/rubikshift/Pitachi/wiki/LCD-class#print_custom_character)
* [set_DDRAM_address](https://github.com/rubikshift/Pitachi/wiki/LCD-class#set_DDRAM_address)
* [cmd](https://github.com/rubikshift/Pitachi/wiki/LCD-class#cmd)

Dictionaries inside LCD class:
* [init](https://github.com/rubikshift/Pitachi/wiki/LCD-class#init)
* [pins](https://github.com/rubikshift/Pitachi/wiki/LCD-class#pins)

## write
`def write(self, text, center = False)`

This method allows you to print text on your LCD. As default text is not centered, to center text use:
`write(text, True)`

## center
`def center(self, text)`

Use this method to center text in a line of your display.

## go_to_second_line
`def go_to_second_line(self)`

Use this method to simply go to second line of your display.

## clear
`def clear(self)`

It clears the display.

## cursor_home
`def cursor_home(self)`

This method moves cursor to home position.

## cursor_move_direction
`def cursor_move_direction(self, increment_decrement, cursor_shift_on_off)`

This method sets up cursor move direction. You can also turn on or off cursor shift.
Arguments:
* `settings['increment']`
* `settings['decrement']`
* `settings['cursor_shift_on']`
* `settings['cursor_shift_off']`

## enable_display_cursor
`def enable_display_cursor(self, display_on_off, cursor_on_off, cursor_blink_on_off)`

This method turns on or off the display. You can also turn on or off cursor and cursor blinking.
Arguments:
* `settings['display_on']`
* `settings['display_off']`
* `settings['cursor_on']`
* `settings['cursor_off']`
* `settings['cursor_blink_on']`
* `settings['cursor_blink_off']`

## move_cursor_shift_display
`def move_cursor_shift_display(self, display_shift_on_off, cursor_left_right)`

Sets cursor-move or display-shift, shift direction (left or right).
Arguments:
* `settings['display_shift_on']`
* `settings['display_shift_off']`
* `settings['cursor_right']`
* `settings['cursor_left']`

##  set_interface_length
`def set_interface_length(self, data_interface_8bit_4bit, one_two_line_display, character_font)`

Method used only in initialization. It sets interface length, display lines and font.
Arguments:
* `settings['8bit']`
* `settings['4bit']`
* `settings['two_lines']`
* `settings['one_line']`
* `settings['font_5x10']`
* `settings['font_5x7']`

## set_CGRAM_address
`def set_CGRAM_address(self, address)`

Sets CGRAM address (a destination to write custom character). Arguments allowed: 
* `settings['custom_character0']`
* `settings['custom_character1']`
* `settings['custom_character2']`
* `settings['custom_character3']`
* `settings['custom_character4']`
* `settings['custom_character5']`
* `settings['custom_character6']`
* `settings['custom_character7']`

## add_custom_character
`def add_custom_character(self, character, address)`

It sets CGRAM address and write a custom character in memory. Arguments allowed:
* `settings['custom_character0']`
* `settings['custom_character1']`
* `settings['custom_character2']`
* `settings['custom_character3']`
* `settings['custom_character4']`
* `settings['custom_character5']`
* `settings['custom_character6']`
* `settings['custom_character7']`

## print_custom_character
`def print_custom_character(self, address)`

It prints custom character saved in given address in CGRAM. Arguments allowed:
* `settings['custom_character0']`
* `settings['custom_character1']`
* `settings['custom_character2']`
* `settings['custom_character3']`
* `settings['custom_character4']`
* `settings['custom_character5']`
* `settings['custom_character6']`
* `settings['custom_character7']`

## set_DDRAM_address
`def set_DDRAM_address(self, address)`

Sets DDRAM address (a place where the character will be printed). Address should be in range: 0x00 - 0x0F of 0x40 - 0x4F

## cmd
`def cmd(self, bits, state)`

Sends bits to LCD. There are two states:
* `settings['command']`
* `settings['data']`

## init
This is python dictionary inside LCD class. It contains:
* module - 4bit or 8bit
* lines - one line or two lines 
* font - 5x10 font or 5x7 font
* display width

## pins
This is python dictionary inside LCD class. It contains information about GPIO pins:
* RS -  State pin
* E - Enable pin
* D - data pins array. `D = [D0, D1, D2, D3, D4, D5, D6, D7]` in 8bit mode or `D = [D4, D5, D6, D7]` for 4bit mode.

Pitachi doesn't support RW pin, so you should connect RW pin to GND.