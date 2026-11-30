Blitzen Bootmaker is a Windows tool that puts Blitzen 24 firmware on a microSD card so the P2 Edge can boot from it, and checks and repairs cards that won't boot. The current release is **1.2.0**.

**Contents**

- [What it does](#what-it-does)
- [What the P2 needs from the card](#what-the-p2-needs-from-the-card)
- [How Bootmaker lays out a fresh card](#how-bootmaker-lays-out-a-fresh-card)
- [Check card](#check-card)
- [Fix boot file](#fix-boot-file)
- [Self-update](#self-update)
- [Building and releasing](#building-and-releasing)
- [Download](#download)

## What it does

- **Downloads the firmware for you.** It reads the same `Manifest.txt` the controller uses for online upgrades, on either the Production (Main) or Development (Dev) channel, and checks every file against its Content-MD5. Releases are cached on the PC, so it can still write a card when the server can't be reached.
- **Writes a card the P2 boot ROM can boot.** An existing FAT32 card is updated in place: only files that differ are written, and `BLITZEN.CFG` is never touched.
- **Formats cards as FAT32 itself,** including cards over 32 GB, which Windows won't format as FAT32 and which usually come as exFAT. **Keep the controller's settings** saves the `*.cfg` files first and puts them back afterwards.
- **Check card** reads the raw card the way the boot ROM does and reports anything that would stop it booting. It changes nothing.
- **Fix boot file** makes a fragmented `_BOOT_P2.BIX` contiguous again, without touching anything else.
- **Updates itself.** It checks for a newer Bootmaker every time it starts.

Bootmaker only lists SD card slots and removable USB card readers. The disk Windows runs from is never shown. It runs as administrator because it reads and writes the card below the file system.

## What the P2 needs from the card

The P2 boot ROM is much fussier than Windows:

- an **MBR** partition table (not GPT);
- a **FAT32** file system (not exFAT or FAT16);
- **`_BOOT_P2.BIX`** in the root directory, **in one contiguous run of clusters**. The ROM loads it as a single run of sectors and doesn't follow the FAT chain.

Windows reads a fragmented file without complaint, so a card can look fine in Explorer and still leave the controller dark.

## How Bootmaker lays out a fresh card

| Part | Layout |
|---|---|
| Partition table | MBR with one partition, type `0x0C` (FAT32 LBA) |
| Partition start | Sector 8192 (4 MiB). Cards under 2 GB start at sector 2048 (1 MiB). |
| Cluster size | The largest size up to 32 KB that still gives a valid FAT32 cluster count, as the SD Association formatter does. That's 32 KB on cards of about 2 GB and up. |
| Data area | Aligned to the same boundary as the partition, by padding the reserved sectors |
| FATs | Two copies |
| `_BOOT_P2.BIX` | The first entry in the root directory, starting at cluster 3, in one contiguous run |
| Other files | Written after the boot file. Mixed-case names get long-file-name entries. |
| Last step | The MBR is written last, so a card that's interrupted mid-format never looks valid |

## Check card

Check card opens the card's raw sectors (`\\.\PhysicalDriveN`, read-only) and reads it with Bootmaker's own FAT32 reader, so the result doesn't depend on what Windows has cached. It reports:

| Check | Result if it fails |
|---|---|
| Partition table present and MBR | Error for a blank or GPT card; warning for a "superfloppy" with no partition table |
| File system is FAT32 | Error for exFAT, FAT16 or NTFS |
| FAT dirty flag | Warning: the card wasn't ejected cleanly |
| `_BOOT_P2.BIX` present, not empty, under 512 KB | Error |
| `_BOOT_P2.BIX` FAT chain intact and in one piece | Error, with the number of pieces |
| Files match the selected release | Warning, listing missing and different files |

It also reports which firmware version is on the card, from its `Manifest.txt`.

## Fix boot file

Fix boot file first asks Windows to move the file into one free run with `FSCTL_MOVE_FILE`, the same API the Windows defragmenter uses. If that fails, or leaves the file in pieces, it writes a fresh, pre-sized copy. It then re-reads the raw card to confirm that `_BOOT_P2.BIX` is in one piece.

To test it, `tools\FragmentBootFile` in the Bootmaker repository deliberately splits the boot file on a card into two pieces.

## Self-update

On every start, Bootmaker reads `latest.txt` from `https://filesgriswoldfxcom.blob.core.windows.net/tools/BlitzenBootmaker/`. Line 1 is the version and line 2 is the installer's file name.

- If the version is newer, Bootmaker asks to upgrade and adds an **Upgrade to X** item to the menu bar for the rest of the session.
- **Upgrade** downloads the installer, checks its Content-MD5, runs it silently and closes. The installer starts the new version when it finishes.
- If the server can't be reached, or the version isn't newer, nothing is shown. An upgrade is never offered while a card operation is running.

The files are also at `http://files.griswoldfx.com/tools/BlitzenBootmaker/`, but Bootmaker uses the HTTPS address because files.griswoldfx.com has no TLS certificate and the installer runs as administrator.

## Building and releasing

Bootmaker is a C# WinForms app on .NET 10. The solution is `Blitzen Bootmaker.sln`:

| Project | Contents |
|---|---|
| `bootmaker` | The app (`BlitzenBootmaker.exe`) |
| `Bootmaker.Core` | Disk access, the FAT32 formatter and reader, the card checker and fixer, OTA download and self-update |
| `Bootmaker.Tests` | xUnit tests. `--filter Category=Live` runs the ones that use the real update server. |
| `tools\FragmentBootFile` | Test tool that fragments the boot file on a card |

| Tool | Used for |
|---|---|
| .NET 10 SDK | Building and testing |
| Inno Setup 6 | Building the installer |
| PowerShell and the Azure CLI | Running `Publish-BootmakerRelease.ps1` |

To release:

1. Set `<Version>` in `bootmaker\bootmaker.csproj`. For a development build, set `<InformationalVersion>` to `$(Version) Dev`.
2. Run `.\Build-Installer.ps1`. It publishes a self-contained single-file x64 exe with .NET 10 built in, and builds `installer\Output\BlitzenBootmakerSetup-<version>.exe`.
3. Run `.\Publish-BootmakerRelease.ps1 -DryRun`, then `.\Publish-BootmakerRelease.ps1`. It uploads the installer first and `latest.txt` last, both with Content-MD5. It refuses a version that isn't newer than the live one unless you pass `-Force`, then reads both files back over HTTPS and HTTP.

The installer goes to Program Files and needs Windows 10 version 1809 or later, 64-bit. Uninstalling it leaves downloaded releases and saved settings in `%LOCALAPPDATA%\BlitzenBootmaker`. The installer isn't code-signed yet, so Windows shows "Unknown publisher".

## Download

[BlitzenBootmakerSetup-1.2.0.exe](https://filesgriswoldfxcom.blob.core.windows.net/tools/BlitzenBootmaker/BlitzenBootmakerSetup-1.2.0.exe) (37.7 MB). Once it's installed, Bootmaker keeps itself up to date.
