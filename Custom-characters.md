# Custom characters
## Adding custom characters
You can add 8 custom characters. To add custom character you have to create pattern first. You can do it easily on this [page](https://omerk.github.io/lcdchargen/).
Example custom character:

`example_custom_character = [
	0b00000,
	0b01010,
	0b01010,
	0b01010,
	0b00000,
	0b10001,
	0b01110,
	0b00000
]`

When you created custom character you can add it to CGRAM with:
`add_custom_character(example_custom_character, address)`

## Printing custom characters
You can print your character with:
`print_custom_character(address)`