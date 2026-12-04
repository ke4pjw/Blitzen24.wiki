Blitzen 24 Edge is an Ethernet pixel controller for holiday and show lighting. It takes E1.31 (sACN) or DDP from a sequencer such as xLights or FPP, and drives 24 WS2811/WS2812 pixel outputs plus 4 more outputs for pixels or DMX. It runs on a Parallax Propeller 2 (P2), with a WIZnet W6100 Ethernet chip, a microSD card, a small colour OLED and a rotary encoder.

The current release is **2.6.9 (Rocklin)**, released 2026-12-04.

**Contents**

- [What it does](#what-it-does)
- [How it fits together](#how-it-fits-together)
- [Wiki contents](#wiki-contents)
- [Source code and downloads](#source-code-and-downloads)
  - [Repository layout](#repository-layout)
- [Building the firmware](#building-the-firmware)
  - [Tools](#tools)

## What it does

- **24 pixel outputs** (WS2811/WS2812), each with its own colour order and brightness.
- **4 extra outputs (25–28)** for either quad DMX or a long-range pixel board.
- **E1.31 (sACN) or DDP input**, chosen per controller. Each protocol keeps its own saved layout, so you can switch back and forth without losing either one.
- **Ethernet** with DHCP or a static address, DNS, and mDNS, so the controller answers at `<hostname>.local`.
- **Web configuration** for network, outputs, inputs, DMX and saved configs, with live input stats.
- **Online upgrades** from the controller's Configs page, from the release or the development channel. Each file is checked against its MD5.
- **OLED and rotary encoder** screens: Stats, a QR code for the web page, Network, Version and Pixel Test.
- **Pixel tests** (Red, Green, Blue, White and Rainbow) on any output, from the OLED or the web Outputs page.

## How it fits together

The P2 has 8 cogs (cores). Blitzen 24 uses them like this:

- **Cog 0** runs the web server, DHCP, DNS, mDNS, configuration and upgrades. It runs four web connections at once as cooperative Spin2 tasks.
- **The fast-RX cog** receives E1.31 or DDP from the W6100 and writes pixel data into a shared buffer in hub RAM.
- **Four output cogs** read that buffer and drive the pixel or DMX outputs.
- **The SD worker cog** runs the FAT32 file system on the microSD card, which holds the web pages, the config and the firmware.
- **The watchdog cog** runs the OLED menus, the encoder and the packet stats.

The pages below go into each part in detail.

## Wiki contents

| Page | What it covers |
|---|---|
| [Blitzen 24 User Manual](Blitzen-24-User-Manual) | How to set up and use the controller: SD card, network and static IP, E1.31 and DDP mapping, color order and pixel tests, DMX, upgrades, the OLED screens and troubleshooting. Includes screenshots. |
| [Cog and memory map](Cog-and-memory-map) | Every cog the firmware starts, and how each one uses hub RAM and its LUT. Includes a diagram. |
| [W6100 sockets and cog 0 networking](W6100-sockets-and-cog-0-networking) | What each of the W6100's 8 sockets is used for, and how cog 0 switches between its web tasks. Includes two diagrams. |
| [P2 pin map](P2-pin-map) | What each of the 64 P2 I/O pins connects to, grouped by device. Includes a diagram. |
| [Blitzen Bootmaker](Blitzen-Bootmaker) | The Windows tool that downloads firmware and makes bootable SD cards: what the P2 needs from a card, how Bootmaker lays it out, checks and fixes it, and how it's built and released. |

## Source code and downloads

| What | Where |
|---|---|
| Source, hardware and work items | [Blitzen 24 repository](https://griswoldfx.visualstudio.com/_git/Blitzen%2024) in this project. Each release has a branch named `Blitzen_24_Edge_<version>_<name>`. |
| Source mirror | [github.com/ke4pjw/Blitzen24](https://github.com/ke4pjw/Blitzen24) |
| Release history | [CHANGELOG.md](https://griswoldfx.visualstudio.com/_git/Blitzen%2024?path=/CHANGELOG.md) |
| Firmware download | [Blitzen 24 Edge 2.6.9 (Rocklin).zip](https://filesgriswoldfxcom.blob.core.windows.net/firmware/Blitzen24/Blitzen%2024%20Edge%202.6.9%20(Rocklin).zip): everything that goes on the SD card |
| SD card tool | [Blitzen Bootmaker 1.2.0 installer](https://filesgriswoldfxcom.blob.core.windows.net/tools/BlitzenBootmaker/BlitzenBootmakerSetup-1.2.0.exe), for Windows. It downloads the firmware and makes bootable cards. |
| Updates and discussion | [Parallax Forums updates thread](https://forums.parallax.com/discussion/174560/blitzen-24-e1-31-pixel-light-controller-updates-thread/) |
| Bugs and features | [Boards](https://griswoldfx.visualstudio.com/Blitzen%2024/_boards) in this project |

### Repository layout

| Path | Contents |
|---|---|
| `Blitzen24.spin2` | Top-level firmware: web server, configuration, OLED menus |
| `W6100drv.spin2` | W6100 Ethernet driver and the fast E1.31/DDP receive cog |
| `tt_rgbx_pixel.spin2`, `tt_rgbx_NIBpixel.spin2`, `tt_dmx_tx.spin2` | Pixel and DMX output drivers |
| `pixeltest.spin2` | Pixel test patterns, which run in their own cog |
| `micro_sd_fat32_fs_v180.spin2` | SD card and FAT32 file system driver |
| `sdrelease.spin2` | Resets and releases the SD card before a reboot |
| `oled_AsmDrv.spin2` | SSD1331 OLED driver |
| `SDCARD/` | Web pages and other files that go on the SD card |
| `Hardware/` | KiCad schematics and board layout |
| `Publish-OtaRelease.ps1` | Builds and publishes an online-upgrade release |

## Building the firmware

### Tools

| Tool | Used for |
|---|---|
| [Spin Tools](https://github.com/maccasoft/spin-tools) 0.57.3, by Marco Maccaferri | The Spin2/PASM2 compiler (`spinc.exe`) and IDE. Releases are built with `spinc`. |
| Parallax Spin2 language reference (v52) | Spin2 language and instruction reference |
| Git Bash or another bash shell | Runs `detect_p2.sh`, which finds the P2's COM port |
| PowerShell and the Azure CLI | Run `Publish-OtaRelease.ps1` to publish upgrade releases |
| KiCad | Opens the board files in `Hardware/` |

The firmware runs the P2 at 270 MHz from a 20 MHz crystal.
