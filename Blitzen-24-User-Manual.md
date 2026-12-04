This manual covers setting up and running a Blitzen 24 Edge: making a bootable SD card, getting it on the network, mapping E1.31 and DDP, color order and pixel tests, DMX, upgrades, the OLED screens and troubleshooting. It was written for firmware 2.6.9 (Rocklin) and updated December 4, 2026.

**Contents**

- [Introduction](#introduction)
- [Making a bootable SD card](#making-a-bootable-sd-card)
- [Home](#home)
  - [Getting it on the network](#getting-it-on-the-network)
- [Networking](#networking)
  - [Setting a static IP address](#setting-a-static-ip-address)
    - [Router documentation](#router-documentation)
    - [Setting a static address on the controller](#setting-a-static-address-on-the-controller)
- [Input Settings](#input-settings)
  - [E1.31 (sACN) and DDP](#e131-sacn-and-ddp)
  - [Mapping E1.31 universes to pixel outputs](#mapping-e131-universes-to-pixel-outputs)
  - [How DDP start channels work](#how-ddp-start-channels-work)
- [Outputs](#outputs)
  - [Master Brightness](#master-brightness)
  - [Setting the pixel color order](#setting-the-pixel-color-order)
  - [Pixel tests](#pixel-tests)
    - [When a test lights nothing](#when-a-test-lights-nothing)
- [DMX](#dmx)
  - [Using DMX](#using-dmx)
  - [Using a long-range pixel board](#using-a-long-range-pixel-board)
- [Configs](#configs)
  - [Saving, backups and rebooting](#saving-backups-and-rebooting)
  - [Upgrading to a new version](#upgrading-to-a-new-version)
  - [Testing development versions](#testing-development-versions)
- [OLED screens](#oled-screens)
  - [Stats](#stats)
  - [QR code](#qr-code)
  - [Version](#version)
  - [Network](#network)
  - [Pixel Test](#pixel-test)
  - [SD card error](#sd-card-error)
- [Troubleshooting quick reference](#troubleshooting-quick-reference)

## Introduction

The Blitzen 24 Edge is an Ethernet pixel controller: it takes E1.31 (sACN) or DDP from a sequencer such as xLights or FPP and drives 24 WS2811/WS2812 pixel outputs, plus 4 more outputs (25–28) for either DMX or a long-range pixel board. This manual covers release **2.6.9 (Rocklin)**.

| Part | What it does |
| --- | --- |
| Outputs 1–24 | WS2811/WS2812 pixels, each with its own color order |
| Outputs 25–28 | Four differential lines: quad DMX-512, or pixels to a long-range board |
| Ethernet (W6100) | DHCP or static address, DNS, and mDNS (`<hostname>.local`) |
| microSD card | Holds the firmware, the web pages and the saved configuration |
| OLED + rotary encoder | Screens for Stats, a QR code for the web page, Network, Version and Pixel Test |

The web pages are reached from the menu bar on every page: **Home**, **Networking**, **Input Settings**, **Outputs**, **DMX** and **Configs**. After the SD card chapter, this manual has one chapter for each, in the same order, then a chapter on the OLED screens and a troubleshooting table.

**Saving.** Most pages change the *running* configuration only. While it differs from the saved one, every page shows an **Unsaved changes. Save** banner. Click **Save**, or use **Configs > Save Running Configuration to Boot Config**, to keep the change after a reboot. The Networking page is the exception: its **Save** writes straight to the card.

## Making a bootable SD card

Use **Blitzen Bootmaker** on a Windows PC: it downloads the current firmware, formats the card the way the P2 boot ROM needs, and checks the result. Download [BlitzenBootmakerSetup-1.2.0.exe](https://filesgriswoldfxcom.blob.core.windows.net/tools/BlitzenBootmaker/BlitzenBootmakerSetup-1.2.0.exe) (37.7 MB, Windows 10 1809 or later, 64-bit). It updates itself after that.

1. Install and start Bootmaker. It runs as administrator, because it writes the card below the file system. Windows shows "Unknown publisher" because the installer isn't code-signed yet.
2. Put the microSD card in an SD slot or a USB card reader. Bootmaker lists only those drives, never the disk Windows runs from.
3. Pick the channel: **Production (Main)** for the current release, or **Development (Dev)** to try a test build.
4. Write the card. An existing FAT32 card is updated in place, and only files that differ are written. A new card, or one that is exFAT or over 32 GB, is formatted as FAT32 first. Tick **Keep the controller's settings** to save and restore its `*.cfg` files.
5. Click **Check card**. It should report no errors and show the firmware version on the card.
6. Eject the card in Windows, put it in the controller and power it on.

**What the P2 needs.** The boot ROM is fussier than Windows. The card needs an MBR partition table (not GPT), a FAT32 file system (not exFAT or FAT16), and `_BOOT_P2.BIX` in the root directory in one contiguous piece. A card can look fine in Explorer and still leave the controller dark. If Check card says the boot file is fragmented, click **Fix boot file**.

**Without Bootmaker.** Download the release zip, for example [Blitzen 24 Edge 2.6.9 (Rocklin).zip](<https://filesgriswoldfxcom.blob.core.windows.net/firmware/Blitzen24/Blitzen%2024%20Edge%202.6.9%20(Rocklin).zip>), and copy everything in it to the root of a freshly formatted FAT32 card. Copy `_BOOT_P2.BIX` first, so it lands in one piece.

**First boot.** With no `blitzen.cfg` on the card, the controller makes a new one: DHCP on, a random MAC address, brightness 100%, and the hostname `blitzen-` plus the last four hex digits of the MAC. The OLED shows **New config saved.** If it shows **Missing SD Card?** with a mount error, the card isn't readable: run Check card on it.

## Home

The Home page is the first page you see when you browse to the controller. It has a short card for each page in the menu, saying what that page is for. Its Input Stats box shows **Decodes** (packets per second) and **Drops** (drops per second), so you can tell at a glance whether the sequencer's data is arriving. Drops are packets that no output uses: a universe that isn't mapped, or DDP data outside every output's channels. A steady drop count means the sequencer is sending something this controller isn't set up for.

### Getting it on the network

Plug the controller into a switch on a network with a DHCP server (most home routers), power it on, and open `http://<hostname>.local/` in a browser. A new controller gets its address from DHCP, so there is nothing to set first.

1. Connect the Ethernet port to your switch or router and power the controller.
2. Turn the encoder to the **Network** screen. It shows the hostname (without ".local"), the IP address, the MAC address and the link speed/duplex.
3. In a browser on the same network, open `http://<hostname>.local/`, for example `http://blitzen-a1b2.local/`. Or type the IP address from the Network screen, or scan the **QR code** screen with a phone.
4. The Home page opens. Its **Input Stats** box shows **Decodes** (packets per second) and **Drops** (drops per second), refreshed about once a second.

![Home page of a controller named house: a card for each page including DMX, and Input Stats showing Decodes 240 pkt/sec and Drops 0 drops/sec](images/user-manual-home-2.png)

*Home page. Input Stats on the right show Decodes and Drops per second.*

If `.local` names don't resolve on your PC, use the IP address. mDNS works on Windows 10/11, macOS, iOS and most Linux systems, but some VLANs and Wi-Fi guest networks block it.

## Networking

Networking sets the hostname, the IP address, Speed/Duplex and the OLED display timeout. Unlike the other pages, its Save writes straight to the SD card.

**Changing the hostname.** On **Networking**, type a new name in **Hostname** and click **Save**. Name it for what the controller runs, so you can tell controllers apart: house for the props on the house (reached at house.local), or megatree for the megatree (megatree.local). Use letters, digits and hyphens only, up to 31 characters, not starting or ending with a hyphen. The name is stored in lower case. Tick **Reboot after saving** to restart straight away; the browser follows the controller to its new name.

### Setting a static IP address

A fixed address lets the sequencer always find the controller. Your router decides which addresses are safe to use, so check your router's documentation (links below) before you pick one.

**Choose an address.** Routers handle fixed addresses in one of two ways, and the router's documentation says which one yours uses:

- **Static address outside the DHCP pool.** Find the range of addresses the router hands out by DHCP, and pick an unused address on the same network but outside that range. Then set it on the controller as described below.
- **DHCP reservation (address reservation).** Some routers, such as ASUS and Linksys, want reserved addresses *inside* the DHCP pool and tie each one to a device's MAC address. Leave **DHCP ENABLED** ticked on the controller, and add a reservation in the router using the MAC address from the controller's OLED **Network** screen. Reboot the controller to pick up the address.

#### Router documentation

| Router | Help page |
| --- | --- |
| TP-Link Wi-Fi routers | [How to Configure Address Reservation on TP-Link Wireless Router](https://www.tp-link.com/us/support/faq/1554/) |
| TP-Link Deco mesh | [How to Set Up DHCP Reservation on Your Deco](https://www.tp-link.com/us/support/faq/1795/) |
| NETGEAR | [How do I reserve an IP address on my NETGEAR router?](https://kb.netgear.com/25722/How-do-I-reserve-an-IP-address-on-my-NETGEAR-router) |
| ASUS | [How to manually assign LAN IP around the DHCP list?](https://www.asus.com/support/faq/1000906/) |
| Linksys | [How to configure DHCP Reservation using your router's web interface](https://support.linksys.com/kb/article/119-en/) |
| Google Nest Wifi / Google Wifi | [Set DHCP IP reservation or a Static IP address for a device](https://support.google.com/googlenest/answer/6274660?hl=en) |
| eero | [How do I set up port forwarding?](https://eero.com/support/articles/how-do-i-set-up-port-forwarding) (includes IP reservations) |

For a gateway from your internet provider (Xfinity, AT&T, Verizon, Spectrum and others), search the provider's support site for your gateway model and "reserved IP" or "DHCP".

#### Setting a static address on the controller

1. Open **Networking**.
2. Untick **DHCP ENABLED**.
3. Fill in **IP Address**, **Subnet**, **Gateway** and **DNS**, one number (0–255) per box. IP, subnet and gateway are required once DHCP is off.
4. Tick **Reboot after saving** and click **Save**. The settings are written to the card at once.
5. The controller restarts (pixels go dark for about 15 seconds) and the browser goes to the new address.

![Networking page with hostname house, DHCP off and static address 192.168.1.50](images/user-manual-networking.png)

*Networking page set for a static address: DHCP ENABLED unticked, 192.168.1.50 / 255.255.255.0, gateway and DNS 192.168.1.1.*

| Field | Example | Notes |
| --- | --- | --- |
| IP Address | 192.168.1.50 | An unused address outside your router's DHCP pool (see your router's documentation) |
| Subnet | 255.255.255.0 | Must match the rest of the network |
| Gateway | 192.168.1.1 | Your router; needed for online upgrades |
| DNS | 192.168.1.1 or 8.8.8.8 | Needed to look up the upgrade server |

The same page sets **Speed/Duplex** (leave it on Auto Negotiate unless a switch needs a fixed rate) and **Display Timeout Seconds** for the OLED (0 keeps it on).

If you mistype the address and lose the controller, read the address it actually has on the OLED **Network** screen. As a last resort, remove `blitzen.cfg` from the card: the controller starts over with DHCP and a new random MAC address (so a DHCP reservation won't match), and all other settings are lost too, so download a copy from **Configs** first when you can.

## Input Settings

Input Settings picks the input protocol, E1.31 (sACN) or DDP, and maps the incoming data to the pixel outputs.

### E1.31 (sACN) and DDP

Both are ways for a sequencer to send pixel colors over Ethernet; the Blitzen 24 listens for one of them at a time. Choose **DDP** for a simple, contiguous channel layout, or **E1.31** when your show is already laid out in universes or other gear on the network needs it.

**E1.31 (Streaming ACN, sACN)** is the lighting industry's standard for carrying DMX-512 over a network. Data is split into *universes* of up to 512 channels. An RGB pixel uses 3 channels, so a universe holds at most 170 pixels (510 channels). Each output is mapped to one or more universe numbers.

**DDP (Distributed Display Protocol)** was made for pixels. It has no universes: the sequencer sends one long run of channels, and each output takes its pixels from a *start channel*. Packets carry more data, so there is less to configure and less network overhead.

|  | E1.31 (sACN) | DDP |
| --- | --- | --- |
| UDP port | 5568 | 4048 |
| How data is addressed | Universe number + channel 1–512 | One channel range, 1-based |
| Set up on the Blitzen | Universe and pixel count per output | Start channel and pixel count per output |
| Pixels per output | Up to 6 universes × 170 = 1,020 | Any count, up to the controller total |
| Sending to the Blitzen | **Unicast** to the controller's IP address | Unicast to the controller's IP address |
| Good for | Mixed shows with DMX gear, existing universe layouts | xLights and FPP pixel shows |

**Switching protocol.** At the top of **Input Settings**, pick **E1.31 (sACN)** or **DDP** and click **Switch**. Each protocol keeps its own layout, so switching back restores the other one. The first switch to DDP fills its channel map from your E1.31 pixel counts. Save the change on **Configs**, or it is lost at the next reboot.

In xLights, set the controller's protocol to match and point it at the controller's IP address. The Blitzen 24 does not join E1.31 multicast groups, so choose unicast.

**When the data stops.** The controller has no data timeout. When the sequencer stops sending, every pixel keeps showing the last frame it received, until new data arrives, a pixel test runs, or the controller reboots. End each sequence or playlist on a blackout (all channels at 0) so the props go dark when the show ends.

**One sender at a time.** The controller doesn't use E1.31 priority or synchronization, and it doesn't merge sources. If two sequencers or players send to the same controller, it shows packets from both as they arrive and the lights flicker between the two. Make sure only one sender is pointed at each controller.

### Mapping E1.31 universes to pixel outputs

Each output gets a list of up to 6 universes, each with a pixel count of 1–170; the output's pixels are those universes' pixels in order. A 300-pixel string on output 1 is universe 1 with 170 pixels, then universe 2 with 130.

1. Open **Input Settings**. The protocol box at the top must say **E1.31 (sACN)**.
2. Click the output number (1–24, and 25–28 when DMX is off).
3. Optionally give the output a **Name**, such as "Garage roofline". It also shows on the Outputs page.
4. In the first row, type the **E1.31 Universe** and its **Pixel Count**.
5. Click **+** to add another universe row, or **−** to remove the last one.
6. Click **Save**, then go to the next output.
7. When every output is done, save on **Configs**.

Example for three strings sent from xLights, one universe after another:

| Output | Name | Universe | Pixels | Channels |
| --- | --- | --- | --- | --- |
| 1 | Roofline | 1 | 170 | 510 |
| 1 |  | 2 | 130 | 390 |
| 2 | Tree | 3 | 170 | 510 |
| 2 |  | 4 | 170 | 510 |
| 2 |  | 5 | 60 | 180 |
| 3 | Arch | 6 | 50 | 150 |

![Input Settings in E1.31 mode: output 1 Roofline with universes 1 and 2, and the universe map](images/user-manual-e131.png)

*Output 1 (Roofline) is universe 1 with 170 pixels and universe 2 with 130. The universe map below lists every output, with DMX 1 and 2 on universes 7 and 8.*

**The universe map.** Below the form, the page lists every configured output with its universes, a total per output, and the pixels and universes in use against the controller's limit. The output you are editing is in bold. A row highlighted yellow is a *short universe in the middle of an output*: fewer than 170 pixels, followed by another universe. That is allowed, but it usually means a typo, because sequencers fill each universe before starting the next.

**Rules the page enforces.** A universe number can be used only once on the whole controller; the page refuses a duplicate and names the output that already has it. Universe numbers run 0–65535; use 1 and up to match xLights.

**Match the sequencer.** In xLights, the controller's universes and channels per universe (510) must match what you enter here. Where xLights shows a model's start as `#universe:channel`, the universe is the one you type on this page.

### How DDP start channels work

In DDP mode each output has a **Start Channel** and a **Pixel Count**; it shows channels Start through Start + 3 × Pixels − 1. Start channels are 1-based, the same as xLights and FPP.

The next output's start channel is usually the previous one's last channel + 1, which is previous start + 3 × previous pixels:

| Output | Name | Start Channel | Pixels | Channels |
| --- | --- | --- | --- | --- |
| 1 | Roofline | 1 | 300 | 1 – 900 |
| 2 | Tree | 901 | 400 | 901 – 2100 |
| 3 | Arch | 2101 | 50 | 2101 – 2250 |
| 4 | (off) | empty |  | off |

1. Open **Input Settings** and make sure the protocol box says **DDP**. If not, pick DDP and click **Switch**.
2. Click an output number. Optionally give it a Name, such as "Garage roofline". The name is shared with E1.31 mode and shows on the Outputs page.
3. Type the **Start Channel** and **Pixel Count**. The **Channels** line shows the range as you type.
4. Click **Save**. To turn an output off, clear its Start Channel and save.
5. Save on **Configs** when you are done.

![Input Settings in DDP mode: output 1 Roofline at start channel 1 with 300 pixels, and the channel map](images/user-manual-ddp.png)

*DDP mode: Roofline takes channels 1–900, Tree starts at 901, Arch at 2101, and the two DMX outputs follow at 2251 and 2761.*

**Gaps and overlaps are allowed.** Outputs don't have to be contiguous or in order. Two outputs whose ranges overlap show the same data, which is handy for mirroring a prop; the **Channel map** below the form highlights those rows in yellow. The page refuses a pixel count that would take the controller over its total and tells you how many pixels are left.

**Matching xLights.** In xLights, the start channel to type here is the model's start channel minus the controller's own start channel, plus 1. If the controller starts at channel 1 in xLights, the numbers are the same.

**DMX outputs in DDP mode** each take 510 channels from their own start channel, set on the **DMX** page.

## Outputs

Outputs sets the master brightness and each output's pixel color order, and runs the pixel tests.

### Master Brightness

The **Master Brightness** slider at the top of Outputs dims every pixel output on the controller by the same amount, from 0 to 100%. The controller scales each red, green and blue value the sequencer sends, so colors and fades keep their proportions and only the overall level drops. At 50%, full white goes out at half level on every output.

Use it when:

- **The display is too bright.** Pixels at full level can be glaring up close or overpower the rest of the yard. Turning the whole controller down is quicker than editing every effect in the sequence, and it keeps the props on this controller in balance with each other.
- **The power is oversubscribed.** If a port, fuse or power supply feeds more pixels than it can carry at full white, dimming caps how much current they can draw, so a full-white effect doesn't blow a fuse or overload the supply. Pixel current rises roughly in step with brightness, so 50% roughly halves the worst-case draw. Work out fuses and supplies for the brightness you actually run, and keep some margin.

**To set it:** drag the slider; the percentage shows under it. Click **Save** on Outputs to apply it (the pixel outputs restart at the new level), then use **Configs > Save Running Configuration to Boot Config** to keep it after a reboot.

It applies to outputs 1–24, and to 25–28 when they drive a long-range pixel board. DMX channels on 25–28 are not dimmed. Pixel tests are dimmed too, so a test at a low setting looks faint. A new configuration starts at 100%; 0% turns every pixel off.

### Setting the pixel color order

Pixel makers wire the red, green and blue channels in different orders, so each output has its own **Pixel Order**: RGB, BRG, GRB, RBG, GBR or BGR. Set it on the **Outputs** page, and confirm it with the Red, Green and Blue pixel tests. WS2812/WS2812B pixels are usually GRB; WS2811 strings vary.

**Find the order with the tests.**

1. Make sure the output has a pixel count (see the next section), and that its strings are connected.
2. On **Outputs**, set the output's **Pixel Order** to **RGB** and its **Pixel Test** to **Red**. Click **Save**. The string blinks, 1 second on and 1 second off.
3. Write down the color the string actually shows. Do the same with **Green**, then **Blue**.
4. The three colors you wrote down, in that order, are the pixel's order. Set **Pixel Order** to it and click **Save**.
5. Run Red, Green and Blue once more. Each should now match its name. Run **White** to check all three channels together.
6. Set Pixel Test back to **Disabled** (or click **Disable All Tests**), click **Save**, and save on **Configs**.

| With Pixel Order on RGB, the tests show | Set Pixel Order to |
| --- | --- |
| Red → red, Green → green, Blue → blue | RGB |
| Red → green, Green → red, Blue → blue | GRB |
| Red → blue, Green → red, Blue → green | BRG |
| Red → red, Green → blue, Blue → green | RBG |
| Red → green, Green → blue, Blue → red | GBR |
| Red → blue, Green → green, Blue → red | BGR |

![Outputs page: outputs 1 and 2 on GRB, output 3 on RGB, a Red test on output 1, outputs 4 to 24 greyed out](images/user-manual-outputs.png)

*Outputs page: Roofline and Tree on GRB, Arch on RGB, and a Red test running on output 1. Outputs 4–24 have no pixels mapped, so they are greyed out.*

A string that shows white or pastel colors on a single-color test usually has a wrong pixel type or a bad data connection, not a wrong order.

### Pixel tests

A pixel test lights an output's configured pixels without a sequencer, so you can check wiring and color order. While any test runs, the controller **stops listening to E1.31/DDP**, and every untested output goes dark. Turning off the last test resumes normal input.

| Test | What the string does |
| --- | --- |
| Red, Green, Blue | Every pixel in that color, blinking 1 s on, 1 s off |
| White | All three channels on, blinking 1 s on, 1 s off |
| Rainbow | A color wheel that starts at pixel 1 and moves along the string; a full rainbow every 64 pixels |

**From the web page.** On **Outputs**, pick a test in an output's **Pixel Test** box and click **Save**. Tests on different outputs can run at once, and Rainbow can run beside blinking outputs. **Disable All Tests** sets every box back to Disabled; click **Save** to apply it.

**From the OLED.** You can also start and stop tests with the knob on the controller. See *Pixel Test* in the OLED screens chapter.

#### When a test lights nothing

A test draws only the pixels the active input protocol says the output has. An output with **no pixel count is skipped silently**, so the test seems to do nothing. On the Outputs page such an output is greyed out, and its Pixel Test can't be chosen.

1. Check the input protocol on **Input Settings**. The pixel counts come from the protocol now in use; DDP counts don't apply in E1.31 mode, and the other way round.
2. Open that output on Input Settings. In E1.31 mode it needs at least one universe with a pixel count. In DDP mode it needs a start channel and a pixel count.
3. If you just switched protocol, the other protocol's layout may be empty. Fill it in, or switch back.
4. For outputs 25–28: they appear only when **DMX Enabled** is off on the DMX page, because with DMX on they carry DMX instead of pixels.
5. Too few pixels light? The pixel count is shorter than the string. Raise it on Input Settings.
6. Still dark with a pixel count set: check power to the string, the data line and ground, and that the first pixel isn't dead.

## DMX

The four differential lines on the DMX port (outputs 25–28) carry either four DMX-512 universes or pixel data for a long-range pixel board; the **DMX Enabled** box on the **DMX** page picks which. Differential signalling carries data much farther than the 5 V pixel outputs, which is why both uses share these lines.

| DMX Enabled | Outputs 25–28 carry | Configure them on |
| --- | --- | --- |
| On | DMX Output 1–4, one DMX-512 universe each | **DMX** page |
| Off | Pixel data for a long-range pixel board, as pixel outputs 25–28 | **Input Settings** and **Outputs**, like outputs 1–24 |

### Using DMX

1. Open **DMX** and tick **DMX Enabled**.
2. **E1.31 mode:** type an **E1.31 Universe** for each DMX output you use. A universe can't also be used by a pixel output.
3. **DDP mode:** type a **DDP Start Channel** for each DMX output. Each takes 510 channels from there; the page shows the range. Leave it empty to turn that DMX output off.
4. Click **Save**, then save on **Configs**.

![DMX page in E1.31 mode with DMX Enabled ticked, DMX Output 1 on universe 7 and DMX Output 2 on universe 8](images/user-manual-dmx.png)

*DMX page in E1.31 mode: DMX Enabled ticked, DMX Output 1 on universe 7 and DMX Output 2 on universe 8.*

With DMX on, pixel outputs 25–28 disappear from Input Settings and Outputs, and the Pixel Test menu offers only ports 1–24. On the E1.31 universe map, the DMX universes are listed under output 25 as DMX 1–4.

**Known limit:** E1.31 DMX universes currently pass only 510 of their 512 channels (work item #76), so keep DMX fixtures within channels 1–510.

### Using a long-range pixel board

1. Open **DMX**, untick **DMX Enabled** and click **Save**.
2. Outputs 25–28 now appear on **Input Settings** and **Outputs**. Map them like any other pixel output: universes in E1.31 mode, start channel and pixel count in DDP mode.
3. Set their color order on Outputs and check them with the pixel tests, as for outputs 1–24.
4. Save on **Configs**.

Run the differential cable to the long-range board, and connect the pixel strings at that board.

## Configs

Configs saves the running configuration, backs it up, shows the firmware version and installs upgrades, from either the release or the development channel.

### Saving, backups and rebooting

| Item | What it does |
| --- | --- |
| **Save Running Configuration to Boot Config** | Writes the settings in use now to `blitzen.cfg` on the card, so they survive a reboot. The **Save** link in the Unsaved changes banner does the same. |
| **Download Running Configuration** | Downloads the settings in use right now, including changes not yet saved, as `runningconfig.cfg`. |
| **Download Boot Configuration** | Downloads the saved `blitzen.cfg`: what the controller loads at power-on. |
| **Upload Configuration File** | Loads a `.cfg` file you choose into the running configuration. It keeps this controller's network settings unless **Overwrite Network Config** is ticked. |
| **Reboot Controller** | Restarts the controller after you confirm. Pixels go dark for about 15 seconds. |

**Uploading a configuration.** Choose the `.cfg` file, click **Upload**, then click **Save Running Configuration to Boot Config** and reboot so every setting takes effect. The file carries everything: outputs, universes and start channels, names, color orders, brightness, DMX and the network settings. By default the upload keeps this controller's own network settings (MAC Address, IP Address, Subnet Mask, Gateway, DHCP, DNS Server, Speed/Duplex and Hostname) and loads the rest from the file, so you can copy one controller's setup to another. To load the file's network settings too, tick **Overwrite Network Config** under the Upload button first; a warning lists the settings it will replace. Tick it only to restore a controller from its own backup, or to set up a replacement for a failed controller: with another controller's file, the two would share a MAC address and fight over the network. For the same reason, don't copy `blitzen.cfg` onto another controller's SD card by hand; that always copies the network settings.

**Rebooting with unsaved changes.** If anything is unsaved, Reboot Controller doesn't restart straight away. It shows **Unsaved changes** with two links: **Save first** saves and then lets you reboot, and **Reboot anyway** restarts and loses the unsaved changes.

### Upgrading to a new version

Upgrade from the controller itself: **Configs** shows **Upgrade Available** when a newer release is on the server, and one click downloads, checks and installs it. The controller needs internet access, so it needs a working gateway and DNS.

![Configs page showing Save, Upload with the Overwrite Network Config checkbox, Download, version 2.6.8, Firmware up to date, Reboot Controller and Development Firmware](images/user-manual-configs-2.png)

*Configs page: save and back up the configuration, upload it with or without the network settings, check the version and upgrade status, reboot, and reach Development Firmware.*

1. Save any changes first. Upgrades are blocked while the **Unsaved changes** banner is showing.
2. Open **Configs**. Under the version and uptime it shows **Firmware up to date**, **Upgrade Available** with the new version's name, or an error: "Cant resolve files.griswoldfx.com" (check the gateway and DNS), "Cant connect to files.griswoldfx.com" (check the gateway and that your network lets the controller reach the internet), or "Response Code" with a number (the server answered with an error: try again later).
3. Click **Upgrade Available**. The page shows the release's file list.
4. Click **Upgrade My Controller**. The upgrade log shows each file with a progress bar and its MD5 check. A file that fails is deleted and downloaded again, a few times if needed.
5. When all files are in, the controller moves the old files to `/Backup`, puts the new ones in place, restores your `BLITZEN.CFG`, and checks that the boot file is in one piece.
6. When the log says **Done**, click **Click here to reboot**. Pixels go dark for about 15 seconds.
7. Open **Configs** again and check the **Version** line.

**If something goes wrong.** If a file keeps failing, the log says "Errors detected. Aborting" and nothing is installed: the old firmware stays. If it says the boot file was **NOT compacted successfully**, don't reboot yet: take the card out and run Bootmaker's **Check card** and **Fix boot file**. Some SD cards don't restart after the first upgrade to 2.6.7 until the controller is power-cycled once.

**Upgrading with the card in a PC.** Run Bootmaker on the **Production (Main)** channel with the card in the PC. It writes only the files that changed and never touches `BLITZEN.CFG`.

**Keep a copy of your settings.** Before any upgrade, use **Download Boot Configuration** on Configs. To restore it later, use **Upload Configuration File** on the same page; tick **Overwrite Network Config** if you also want its network settings back.

### Testing development versions

Development (Dev) builds carry new features before they are released; their version ends in **Dev**, such as 2.6.9 (Rocklin) Dev. They are tested on real hardware but may still have bugs, so try them on a controller you can afford to have dark.

**Install a Dev build from the controller.**

1. Save any changes, and download your **Boot Configuration** from Configs as a backup.
2. On **Configs**, click **Development Firmware (Use at your own risk!)** at the bottom.
3. The page shows the Dev release's file list. Click **Upgrade My Controller**.
4. When the log says **Done**, reboot, and check that the **Version** line on Configs ends in Dev.

**Or write it with Bootmaker.** Pick the **Development (Dev)** channel and write the card as in *Making a bootable SD card*.

**Going back to the release.** While a Dev build is installed, Configs always shows **Upgrade Available** with the current release's name, because the versions differ. Click it and upgrade as usual to return to the release. Your settings carry over both ways. Older releases ignore settings added by newer builds, and the newer settings return when you upgrade again.

**Reporting problems.** Post what you saw, the exact version from Configs, and your input protocol on the [Parallax Forums updates thread](https://forums.parallax.com/discussion/174560/blitzen-24-e1-31-pixel-light-controller-updates-thread/).

## OLED screens

The controller's small color display (96 × 64 pixels) shows five screens. Turn the encoder knob to step through them in this order: **Stats**, **QR code**, **Version**, **Network** and **Pixel Test**. The list doesn't wrap around: turning past Pixel Test, or back past Stats, does nothing. The screens refresh about once a second.

**Display timeout.** The display turns off after the number of seconds in **Display Timeout Seconds** on Networking: 60 by default (on early boards the default is 0, which keeps it on). Turn the knob or press it to wake the display. A press that wakes the display does nothing else.

### Stats

The Stats screen is the one shown at power-on.

![OLED Stats screen: Blitzen 24 with green data and network icons, 0 drops/sec, 240 decodes/sec, IP 192.168.1.50, MAC 0008DCA1B2C3](images/user-manual-oled-stats.png)

*Stats: link up, data arriving at 240 packets a second, no drops.*

| Line | What it shows |
| --- | --- |
| Blitzen 24 | Two icons at the top right: data (an antenna) and network (an Ethernet jack) |
| drops/sec | Packets per second that no output uses, as on the Home page |
| decodes/sec | E1.31 or DDP packets per second the controller is using |
| IP Address | The controller's current address |
| MAC Address | Its hardware address, for a DHCP reservation |

| Icon | Green | Yellow | Red |
| --- | --- | --- | --- |
| Data (antenna) | Data is arriving | Some packets are unused (drops), or a pixel test is running (the icon blinks) | No data in the last second |
| Network (jack) | Link up | Cable in, but no link | Cable unplugged |

### QR code

Scan it with a phone camera to open the controller's web page. It holds `http://` and the IP address, not the hostname, so it works even where `.local` names don't.

![OLED QR code screen with a QR code for http://192.168.1.50 at the top left](images/user-manual-oled-qr.png)

*QR code: opens http://192.168.1.50 on a phone.*

### Version

Shows the firmware version and the uptime as days:hours:minutes:seconds. `3:04:12:09` means 3 days, 4 hours, 12 minutes and 9 seconds since the last restart.

![OLED Version screen: Blitzen 24 Edge 2.6.7 (Rocklin), Uptime 3:04:12:09](images/user-manual-oled-version.png)

*Version: 2.6.9 (Rocklin), up for 3 days, 4 hours.*

### Network

Shows the hostname (without `.local`), the IP address, the MAC address and the link speed. **Speed/Dpx** reads `Auto`, or the fixed setting chosen on Networking: `100F`, `100H`, `10F` or `10H` (100 or 10 Mbit/s, full or half duplex). A hostname over 16 characters takes two lines. Read this screen when you've lost track of the controller's address.

![OLED Network screen: house, IP Address 192.168.1.50, MAC Address 0008DCA1B2C3, Speed/Dpx Auto](images/user-manual-oled-network.png)

*Network: hostname house, its address, MAC and Auto speed.*

### Pixel Test

The Pixel Test screen lists the ports with a test running, each number shown in its test color (Rainbow shows in magenta), or **No tests running**. Ports 25–28 are offered only when DMX is off. While you choose a port or a color, the knob moves the selection instead of changing screens; after 10 seconds without input the screen goes back to the list.

![OLED Pixel Test list: ports 1 in red, 2 in green and 3 in magenta, Press to edit](images/user-manual-oled-pixeltest-list.png)

*Pixel Test list: Red on port 1, Green on port 2, Rainbow on port 3.*

1. Press to edit, turn to a port, press.
2. Turn to a color (Red, Green, Blue, White, Rainbow or Off) and press. The test starts.
3. To stop everything, choose **All off**, or hold the button for 1.5 seconds.

![OLED Pixel Test choosing a port: Choose port, > Port 1 Red, Turn & press](images/user-manual-oled-pixeltest-port.png)

*Choosing a port: port 1 is running Red.*

![OLED Pixel Test choosing a color: Port 1 color, > Green, Turn & press](images/user-manual-oled-pixeltest-color.png)

*Choosing a color for port 1: press to start Green.*

Leaving the Pixel Test screen stops all tests; the display going to sleep does not. The web page and the OLED share the same tests, so a test started on one shows on the other.

### SD card error

If the controller can't read its SD card, the display turns on by itself, even if it had gone to sleep, and shows a gray SD card with a red X and **SD ERROR**. While it's showing:

- The knob and button don't change screens, and any pixel test stops.
- Web pages stored on the card don't load. Your browser shows **SD card error** with the page it couldn't read and an error code, such as `Error -20: E_NOT_MOUNTED`. Note the code if you report the problem.
- The controller tries to restart the card every few seconds on its own.

![OLED SD card error screen: a gray SD card with orange contacts and a red X on the left, a large red SD and a white ERROR on the right](images/user-manual-oled-sd-error.png)

*SD card error: shown until the controller can read the card again.*

When the card answers again, the error screen clears, the normal screen comes back and the web pages load again. You don't need to reboot.

**If it doesn't clear.** Take the card out and push it back in firmly. The controller finds it again within about 10 seconds. If the error keeps coming back, the card is failing: make a new card with Bootmaker (see *Making a bootable SD card*) and restore your settings from the copy you downloaded on Configs.

## Troubleshooting quick reference

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| Controller stays dark at power-on | Card not bootable: exFAT, GPT, or a fragmented `_BOOT_P2.BIX` | Bootmaker **Check card**, then **Fix boot file** or rewrite the card |
| OLED shows **Missing SD Card?** | Card missing or unreadable | Reseat the card; run Check card |
| OLED shows **SD ERROR** | The controller can't read the SD card | Wait a few seconds for it to clear; if it doesn't, reseat the card. Replace a card that keeps failing |
| Browser shows **SD card error** | The controller can't read the SD card | See *SD card error* under OLED screens |
| `<hostname>.local` doesn't open | mDNS blocked or not supported on that network | Use the IP from the OLED **Network** screen |
| Settings gone after a reboot | Changes were not saved | Click **Save** in the Unsaved changes banner, or Configs > Save Running Configuration |
| Home page Input Stats show 0 pkt/sec | Sequencer sending to the wrong IP, wrong protocol, or multicast | Check the IP, match E1.31/DDP, use unicast |
| Packets arrive but pixels stay dark | Output not mapped, or a pixel test is running | Check Input Settings; Disable All Tests on Outputs |
| Colors swapped | Wrong pixel order | Run the Red/Green/Blue tests and set Pixel Order |
| Pixel test lights nothing | Output has no pixel count for the active protocol | See *When a test lights nothing* |
| Outputs 25–28 missing | DMX Enabled is on | Untick it on the DMX page for pixels |
| No **Upgrade Available** link | Unsaved changes, or no route to the internet | Save first; check gateway and DNS |
| Pixels stay dark after Reboot | Some SD cards need a power cycle the first time | Power the controller off and on |
| Pixels stay lit after the show stops | The controller holds the last frame it received | End each sequence or playlist on a blackout |
| Lights flicker between two looks | Two senders are sending to the same controller | Stop one of them |
| Steady drops/sec on Home or the OLED | The sequencer sends universes or channels no output uses | Match the universes or start channels in the sequencer to Input Settings |
| OLED is blank | Display timeout turned it off | Turn or press the knob |
