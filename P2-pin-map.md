This page lists what each of the Propeller 2's 64 I/O pins (P0–P63) connects to on Blitzen 24 Edge, grouped by hardware device. It describes release 2.6.7 (Rocklin). The pin numbers come from the `CON` blocks in `Blitzen24.spin2` and `W6100drv.spin2`, and from `startpixels()`. For the cogs that drive these pins, see [Cog and memory map](Cog-and-memory-map).

## Pin map

![P2 pin map: all 64 pins in four rows of 16, colored and labeled by the hardware device they connect to](images/p2_pin_map.svg)

## Pins by device

### Pixel outputs

Each pixel cog drives 8 pins in a row, starting from a base pin that `startpixels()` passes to the driver. Outputs 25–28 are driven either by the NIB pixel cog or by the DMX cog, depending on the `DMXENABLED` setting.

| Pins | Outputs | Driven by |
|---|---|---|
| P0–P7 | Pixel outputs 1–8 | Pixel cog 1 (`tt_rgbx_pixel`) |
| P8–P15 | Pixel outputs 9–16 | Pixel cog 2 (`tt_rgbx_pixel`) |
| P32–P39 | Pixel outputs 17–24 | Pixel cog 3 (`tt_rgbx_pixel`) |
| P44–P47 | Outputs 25–28: pixels, or DMX universes 1–4 | NIB pixel cog (`tt_rgbx_NIBpixel`), or DMX cog (`tt_dmx_tx`). DMX uses no transmit-enable pin. |

### W6100 Ethernet controller

The W6100 is on an 8-bit parallel bus. Cog 0 and the fast-RX cog share the bus, guarded by `EthernetLock`.

| Pin | Signal | Purpose |
|---|---|---|
| P16 | `MOD` | Host interface mode select. The driver holds it high. |
| P17 | `CSn` | Chip select (active low) |
| P18 | `A0` | Address bit 0 |
| P19 | `A1` | Address bit 1 |
| P20 | `INTn` | Interrupt output. Not used: the line is commented out in `W6100drv.spin2`, and the firmware reads the `SIR` register instead. |
| P21 | `RDn` | Read strobe (active low) |
| P22 | `WRn` | Write strobe (active low) |
| P23 | `RSET` | Reset |
| P24–P31 | `D0`–`D7` | 8-bit data bus |

### SSD1331 OLED display

A 96 × 64 colour OLED on an SPI-style bus, driven by `oled_AsmDrv` from cog 0 and the watchdog cog.

| Pin | Signal | Constant | Purpose |
|---|---|---|---|
| P48 | `DIN` | `DATA` | Serial data to the display |
| P49 | `CLK` | `CLK` | Serial clock |
| P50 | `CS` | `CS` | Chip select |
| P51 | `DC` | `DC` | Data or command select |
| P52 | `RST` | `RST` | Display reset |

### Rotary encoder and push button

Read by the watchdog cog through `jm_quadraturesmartpin` (smart pins, no cog of its own).

| Pin | Signal | Constant | Purpose |
|---|---|---|---|
| P53 | `B` | `ENC_B` | Encoder data |
| P54 | `A` | `ENC_A` | Encoder clock |
| P55 | `SW` | `ENC_P` | Push button. At boot, `HardwareVer()` also uses this pin to tell the board version: version 2 hardware has a pull-up on it, version 1 does not. |

### microSD card

Used by the SD worker cog (`micro_sd_fat32_fs_v180`), in SPI mode.

| Pin | Signal | Constant | Purpose |
|---|---|---|---|
| P58 | `MISO` | `SD_MISO` | Data from the card |
| P59 | `MOSI` | `SD_MOSI` | Data to the card |
| P60 | `CS` | `SD_CS` | Chip select |
| P61 | `SCK` | `SD_SCK` | Serial clock |

### Programming and debug serial

| Pin | Signal | Constant | Purpose |
|---|---|---|---|
| P62 | `TX` | `PGM_TX` | Serial out to the PC: debug output |
| P63 | `RX` | `PGM_RX` | Serial in from the PC: program loading |

### Pins the firmware does not use

| Pins | Notes |
|---|---|
| P20 | W6100 `INTn` (see above) |
| P40–P43 | Not referenced anywhere in the firmware |
| P56–P57 | Defined as `LED1` and `LED2` in `W6100drv.spin2`, but the firmware never drives them |
