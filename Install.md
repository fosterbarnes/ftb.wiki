What FTB needs, how to install it, how it updates, and how to remove it.

## Requirements

- A 3DS, 2DS, New 3DS, or New 2DS with [Luma3DS](https://github.com/LumaTeam/Luma3DS). FTB uses
  system services that only Luma3DS opens up. Without it, FTB stops at launch with
  "FTB needs Luma3DS. Failed to start system services".
- An SD card. FTB keeps its settings and cache in `sdmc:/ftb/` (see [Data Files](Data-Files)).
- Wi-Fi for the FTP server, Remote Install, seed downloads, and updates.

## Downloads

Every [release](https://github.com/fosterbarnes/ftb/releases) has the same four files:

| File | What it is |
|---|---|
| `FTB.cia` | Installs FTB to the HOME Menu. Use this one unless you have a reason not to. |
| `FTB.3dsx` | Homebrew Launcher version. Nothing is installed. |
| `FTB.3ds` | Cart image, for loaders that take a `.3ds` file. |
| `FTB.zip` | All of the above plus `servefiles` (see [FBI Legacy](FBI-Legacy#receive-urls-over-the-network)). |

## Install the CIA

Pick one:

- **QR code:** in FBI (or another FTB), open **Remote Install** > **Scan QR Code** and scan the code
  in the [README](https://github.com/fosterbarnes/ftb#download).
- **URL:** in FBI or FTB, **Remote Install** > **Manually enter URLs** and type the `FTB.cia` link
  from the release page.
- **SD card:** copy `FTB.cia` to the SD card, then install it with FBI or another CIA installer.

FTB has its own title ID and product code (`CTR-P-CFTB`), so it never replaces FBI.

## Run the 3DSX

Copy `FTB.3dsx` to `sdmc:/3ds/` and start it from the Homebrew Launcher.

## Updating

**Update** in the main menu checks the latest GitHub release and offers it only when it is newer
than the version you are running. B cancels the check. The CIA build installs the new `FTB.cia`;
the 3DSX build replaces its own `.3dsx` file with the new `FTB.3dsx`. FTB then restarts itself. If it
cannot (for example a 3DSX started without Luma3DS's Homebrew Launcher loader), it says "Restart FTB
to finish".

Two builds only report the new version instead of installing it:

- Running from a game card: install `FTB.cia` or update the card yourself.
- A 3DSX that was not started from the SD card (for example sent with 3dslink): launch `FTB.3dsx`
  from the SD card to update it.

Settings, CIA folders, and the title cache stay as they are across updates.

The 3DSX download finishes in a `.part` file before it is copied over the running file, so an
interrupted download leaves the old version intact. An SD error during the final copy can still
damage the destination; if that copy fails, the complete `.part` file is kept for recovery.

> [!WARNING]
> Like FBI, FTB does not check HTTPS certificates or verify downloaded files. Update and install
> from URLs only on a network you trust.

## Uninstall

Delete **FTB** in System Settings > Data Management, or in FBI's Titles screen. To also remove FTB's
data, delete `sdmc:/ftb/`. The shared `sdmc:/fbi/` folders belong to FBI too; see
[Data Files](Data-Files) before deleting them.
