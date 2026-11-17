Blitzen 24 Edge runs on a Parallax Propeller 2. This page lists the cogs the firmware starts, and how each one uses shared hub RAM and its own LUT RAM. It describes release 2.6.7 (Rocklin), with source file `Blitzen24.spin2` and the driver objects it loads.

Up to 8 cogs run at once: 4 control cogs and 4 output cogs.

## Diagram

![Blitzen24 cogs and memory: control cogs, hub RAM, output cogs, and the fast-RX cog LUT](images/cog_memory_map.svg)

The dashed arrow is a one-time copy. Only the fast-RX cog uses its LUT. The other cogs work from hub RAM and their own cog registers.

## The cogs

| Cog | Started by | What it does with memory |
|---|---|---|
| Main cog 0 | Boot | Runs the web server, DHCP, DNS, mDNS, config and OTA. Its inline PASM drives the W6100 bus and moves data to and from hub with the `WRFAST`/`RDFAST` FIFO. It writes `PIXELCONFIG`, `E131CONFIG` and `DDPLUT`. |
| Watchdog cog | `COGSPIN(NEWCOG, watchdogcog(), ...)` in `Blitzen24.spin2` | Runs the OLED menu and the knob. The quadrature knob uses smart pins and needs no cog of its own. Reads the packet counters that the fast-RX cog writes to hub. |
| SD worker cog | `sd.mount()`, which starts `fs_worker()` in `micro_sd_fat32_fs_v180.spin2` | Runs the FAT32 file system. Moves sectors between the SD card and hub buffers with the streamer. A caller takes `api_lock`; the worker signals when it is done with `COGATN`. |
| Fast-RX cog | `W6100.startfastrx()` in `W6100drv.spin2` | Receives E1.31 or DDP on Socket 3. **It is the only cog that uses its LUT.** At start, `setq2 #432-1` / `rdlong` copies 432 longs from `E131CONFIG` (E1.31 mode) or `DDPLUT` (DDP mode) into the LUT. For each packet it looks up the universe or DDP offset with `RDLUT`, writes the pixel data into `PIXELBUFFER` with `WRFAST`, and writes the packet and discard counters back to hub. |
| Pixel cogs 1-3 | `startpixels()` | Each is a `tt_rgbx_pixel` cog that drives 8 outputs. At start it reads 26 parameter longs from hub. It then reads pixels straight from `PIXELBUFFER` with `rdlong` and drives the pins. |
| NIB pixel or DMX cog | `startpixels()` | Outputs 25-28 run either the `tt_rgbx_NIBpixel` cog or the `tt_dmx_tx` cog, depending on `DMXENABLED`. Both read from `PIXELBUFFER`. |
| Pixel test cog *(only during a test)* | `ptc.start()` in `pixeltest.spin2` | Runs only while the Blink or Rainbow pixel test is on. The fast-RX cog is stopped during a test, so this cog takes its place and is the only cog that writes `PIXELBUFFER`. |

## How the cogs coordinate

- **`PIXELBUFFER` is the main handoff.** One cog writes it (the fast-RX cog, or the pixel test cog during a test), and the output cogs read it. It has no lock: each side keeps reading or writing its own part.
- **Three hub locks are in use:**
  - `EthernetLock`: the main cog and the fast-RX cog share the W6100 parallel bus.
  - `api_lock`: one caller at a time uses the SD worker cog.
  - `testlock`: the web Outputs page (cog 0) and the OLED Pixel Test menu (watchdog cog) both apply `testpixel[]`.
- **The OLED driver has no cog of its own.** `oled_AsmDrv` runs in whichever cog calls it: the main cog or the watchdog cog.
