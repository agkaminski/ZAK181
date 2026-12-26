# Font ROM

Font taken from https://github.com/idispatch/raster-fonts/blob/master/font-8x8.c

VGA test can handle up to 4 fonts, but only 2 are provided:
- white on black,
- black on white.

## gen.c

Generates binary font, ready to be programmed into an EPROM.

## font_rom.bin

Both fonts in a binary form, 4 KB. This is the output of `gen.c`.

## rom.bin

Image ready to be programmed into the 8 KB font EPROM (27C64), contains
`font_rom.bin` repeated twice. The same image is used by the
[ZAK180](https://github.com/agkaminski/ZAK180).
