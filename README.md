# ZAK181 computer

ZAK181 is a DIY single-board computer built around the Zilog Z180, an extended
version of the Z80 with an MMU, DMA, timers and two UARTs on the chip. It is a
sibling of the [ZAK180](https://github.com/agkaminski/ZAK180): a complete machine
with its own VGA text output, keyboard, storage and sound, so it can be used
without any other computer. What sets it apart is storage on a Compact Flash card
and color in the text mode.

It is designed in the spirit of the 8-bit home computers of the 1980s and uses
parts from that era where possible: DIP and PLCC chips, 74HC logic and an
AY-3-8912 sound generator. Almost everything is through-hole and there is no
microcontroller or FPGA on the board. The only programmable logic is an XC95108
CPLD that generates the VGA timing and two GAL16V8 chips that decode the bus.

The computer is designed to run [ZAKOS](https://github.com/agkaminski/ZAKOS), a
custom multitasking, UN\*X-like operating system.

| Top | Bottom |
|-----|--------|
| <img src="img/top.png" alt="PCB, top side"> | <img src="img/bottom.png" alt="PCB, bottom side"> |

*The images are renders of the current revision, E.*

## Hardware features

- Z180 CPU at 6.144 MHz (12.288 MHz crystal),
- 1 MB of static RAM,
- 16 KB bootloader EPROM that can be switched off after boot,
- 80x60 text mode on VGA (640x480 at 60 Hz) with 8 colors in 2 brightness
  levels, hardware vertical scroll and up to 4 fonts,
- Compact Flash slot (True IDE mode, 8-bit transfers),
- AY-3-8912 sound with an LM386 speaker amplifier,
- 16-bit user port (Z80 PIO),
- 2 UARTs: USB-C (CH340N) and RS-232,
- custom Cherry MX [mechanical keyboard](https://github.com/agkaminski/keyboard2),
- connector for a back panel with status LEDs and a reset button,
- powered from USB-C.

## Memory map

| Start   | End     | Description                              |
|---------|---------|------------------------------------------|
| 0x00000 | 0x03FFF | ROM, disabled after boot, after that RAM |
| 0x04000 | 0xFBFFF | RAM                                      |
| 0xFC000 | 0xFFFFF | Memory mapped I/O, VGA VRAM              |

### VGA VRAM

| Start   | End     | Description          |
|---------|---------|----------------------|
| 0xFC000 | 0xFDFFF | Characters           |
| 0xFE000 | 0xFFFFF | Character attributes |

Both areas have the same layout: 64 rows of 128 bytes, of which 60 rows and the
first 80 bytes of each row are visible. Vertical scroll selects the first visible
row.

The attribute byte holds two colors, one in bits 0-3 and one in bits 4-7. In each
half the bits are, starting from the lowest: red, green, blue and intensity. Which
one is the text color depends on the selected font:

| Font | Text color | Background color |
|------|------------|------------------|
| 0, 2 | bits 0-3   | bits 4-7         |
| 1, 3 | bits 4-7   | bits 0-3         |

## I/O map

8-bit I/O is used.

| Start | End  | Description                                            |
|-------|------|--------------------------------------------------------|
| 0x00  | 0x3F | Z180 internal I/O                                      |
| 0x40  | 0x5F | VBLANK IRQ acknowledge (write any value)               |
| 0x60  | 0x7F | ROM disable control (write, bit 0: 1 - ROM disabled)   |
| 0x80  | 0x9F | Keyboard (read only)                                   |
| 0xA0  | 0xBF | Z80 PIO (user port)                                    |
| 0xC0  | 0xDF | AY-3-8912 (sound, VGA scroll and font selection)       |
| 0xE0  | 0xFF | Compact Flash                                          |

VGA scroll (bits 0-5) and font selection (bits 6-7) are connected to the I/O
port A of the AY-3-8912.

## Interrupts

| Line   | Source                         |
|--------|--------------------------------|
| /INT0  | Z80 PIO                        |
| /INT1  | Compact Flash                  |
| /INT2  | VBLANK, has to be acknowledged |

## Connectors

| Connector | Description                          |
|-----------|--------------------------------------|
| J1        | CPLD programming (JTAG)              |
| J2        | User port, DB25 female               |
| J3        | Compact Flash card                   |
| J4        | Speaker                              |
| J5        | Keyboard                             |
| J6        | Back panel: status LEDs and reset    |
| J7        | RS-232 (ASCI0), DE9 male             |
| J8        | USB-C: power and UART (ASCI1)        |
| J10       | VGA                                  |

> **Warning:** by default RS-232 pin 4 (DTR) carries +5 V straight from the
> power supply, without a fuse. It is meant to power add-ons. Cut the JP1 solder
> jumper to disconnect it.

### User port

| Pin       | Signal      | Pin    | Signal  |
|-----------|-------------|--------|---------|
| 1, 13, 14 | +5 V, fused | 12, 25 | GND     |
| 2-9       | PB0-PB7     | 15-22  | PA0-PA7 |
| 10        | BRDY        | 23     | ARDY    |
| 11        | /BSTB       | 24     | /ASTB   |

### Back panel

| Pin | Signal | Pin | Signal |
|-----|--------|-----|--------|
| 1   | +5 V   | 2   | /ACT   |
| 3   | /HALT  | 4   | /RESET |
| 5   | /POWER | 6   | GND    |

LEDs are connected between +5 V and /ACT, /HALT or /POWER. Their resistors are on
the main board. The reset button shorts /RESET to GND. A matching board is in
`extras/ioboard`.

## Building one

The PCB has 4 layers and measures 215 x 97 mm. Gerbers, BOM and component
positions of the current revision are in `kicad/production`, the schematic is in
`schematic.pdf`.

Clone the repository with the keyboard project included:

```
git clone --recurse-submodules https://github.com/agkaminski/ZAK181.git
```

Five chips have to be programmed:

| Chip | Type                          | Content                                                                      |
|------|-------------------------------|------------------------------------------------------------------------------|
| U29  | 27C128 EPROM                  | Bootloader, from the [ZAKOS](https://github.com/agkaminski/ZAKOS) repository |
| U23  | 27C64 EPROM                   | VGA font, `pld/vga/font/rom.bin`                                             |
| U20  | XC95108, PLCC-84, **not** XL  | VGA timing generator, `pld/vga/vga.jed`                                      |
| U31  | GAL16V8                       | Memory decoder, `pld/ZAK181MD/zak181md.jed`                                  |
| U33  | GAL16V8                       | Sound and Compact Flash decoder, `pld/ZAK181AY/zak181ay.jed`                 |

Things to watch out for:

- the VGA circuit needs fast enough memories: VRAM (U27) 70 ns or faster, font
  ROM (U23) 120 ns or faster,
- the Z80 PIO should be at least the 6 MHz version (Z80B PIO), the CPU clock is
  too fast for the 4 MHz one,
- the Compact Flash card is inserted with the label up.

## Firmware

The bootloader, drivers, kernel and user programs are in the
[ZAKOS](https://github.com/agkaminski/ZAKOS) repository. On the ZAK181 the system
will boot from a Compact Flash card.

## Simulator

The computer can be simulated on a PC with
[ZAKSIM](https://github.com/agkaminski/ZAKSIM), which also has a built-in
debugger. Use the `--machine zak181` option to select the ZAK181:

```
zaksim --machine zak181 --cf card.img eprom.bin
```

## Repository structure

### 3dprint

3D models designed for FDM printing, including the case.

### datasheet

Collection of useful datasheets, might be removed in the future.

### extras/ioboard

Back panel board with the status LEDs and the reset button.

### img

Images used in this document.

### keyboard2

Submodule with the hardware project of the mechanical keyboard for the computer.

### kicad

KiCad 10 project of the computer's PCB, including production files.

### pld

Gateware of the programmable logic:

- [vga](pld/vga/README.md) - VGA timing generator (XC95108) and font ROM,
- [ZAK181MD](pld/ZAK181MD/README.md) - memory decoder (GAL16V8),
- [ZAK181AY](pld/ZAK181AY/README.md) - sound and Compact Flash decoder (GAL16V8).

### schematic.pdf

[Schematic](schematic.pdf) of the computer in a friendly .pdf form.

## License

[Attribution-NonCommercial 4.0](LICENSE)
