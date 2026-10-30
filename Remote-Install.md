Install from links, typed or scanned as a QR code, without copying files to the SD card first. To
send links or files from a phone or PC, use [3DS Web Server](3DS-Web-Server).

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

**Remote Install (FBI Legacy)** in the main menu:

| Item | What it does |
|---|---|
| Scan QR Code | Scans a QR code that holds one or more URLs. X switches between the outer and inner cameras. |
| Manually enter URLs | Type URLs, one per line |
| Repeat last request | Installs the last set of URLs again |
| Forget last request | Deletes the saved last request |

Every way asks before it installs. The last request is saved in `sdmc:/ftb/lasturls`.
A single request can hold up to 128 URLs.

## From a PC

To send links or files from a browser, use [3DS Web Server](3DS-Web-Server). FBI's
**Receive URLs over the network**, for `servefiles.py`, `sendurls.py`, and Boop, is in
[FBI Legacy](FBI-Legacy#receive-urls-over-the-network).
