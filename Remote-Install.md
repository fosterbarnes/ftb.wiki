Install from the internet or from a PC without copying files to the SD card first.

## What it installs

FTB downloads each URL and looks at the file itself, not its name:

| File | Result |
|---|---|
| CIA | Installed as a title |
| Ticket | Installed as a ticket |
| 3DSX or SMDH | Saved to `sdmc:/3ds/<name>/<name>.3dsx` (or `.smdh`), named after the URL's file name |

CIA and ticket installs of system titles follow the [System Changes](System-Changes) lock. A
ticket that fails to install puts the title's old tickets back, as in the
[SD File Browser](SD-File-Browser).

## Ways to send URLs

**Remote Install** in the main menu:

| Item | What it does |
|---|---|
| Receive URLs over the network | Waits for a PC to send URLs (see [From a PC](#from-a-pc)). The screen shows the 3DS's IP address and port 5000. |
| Scan QR Code | Scans a QR code that holds one or more URLs. X switches between the outer and inner cameras. |
| Manually enter URLs | Type URLs, one per line |
| Repeat last request | Installs the last set of URLs again |
| Forget last request | Deletes the saved last request |

Every way asks before it installs. The last request is saved in `sdmc:/ftb/lasturls`.
A single request can hold up to 128 URLs.

## From a PC

`FTB.zip` includes `servefiles`, Python scripts that serve files from your PC to the 3DS. You need
[Python](https://www.python.org/downloads/).

1. On the 3DS, open **Remote Install** > **Receive URLs over the network** and note the IP address.
2. On the PC, run one of:
   - `python servefiles.py <3DS IP> <file or folder>`: serves the `.cia`, `.tik`, `.cetk`, and
     `.3dsx` files (a folder: the files directly inside it) from a small web server on port 8080
     and sends their URLs to the 3DS. Optional extra arguments: `[host IP] [host port]`.
   - `python sendurls.py <3DS IP> <url> ...`: sends URLs that are already online.
   - On Windows, drag CIAs or a folder onto `drop cias or folder here.bat`; it asks for the 3DS's
     IP address.
3. Confirm the install on the 3DS. Keep the script running until the install finishes.

The 3DS drops a sender that stops sending for 10 seconds. B on the 3DS stops waiting.
