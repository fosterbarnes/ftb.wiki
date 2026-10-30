Send links and files to the 3DS from a browser on a phone or PC on the same Wi-Fi.

## Opening Receive

Open **Receive** in the main menu. While it is open, the top screen shows the address of the Receive
page, for example `http://192.168.1.20/`, and a QR code of it. Scan the code with a phone camera, or
type the address into any browser on the same network. The page uses port 80, or 8080 when 80 is
taken.

FBI's PC tools (`servefiles.py`, `sendurls.py`, Boop) send to
[FBI Legacy > Receive URLs over the network](FBI-Legacy#receive-urls-over-the-network) instead.

Without Wi-Fi the top screen shows **Waiting for WiFi...** and Receive starts listening once the
console connects. The bottom screen lists everything that came in, newest first: what was installed,
saved, skipped, or failed, and batches you declined.

B leaves Receive. During a transfer, B cancels the transfer instead.

## What happens to what you send

| Sent | Result |
|---|---|
| CIA | Installed straight from the network, with no copy on the SD card |
| Ticket (`.tik`, `.cetk`) | Installed as a ticket |
| 3DSX | Saved to `sdmc:/3ds/<name>/<name>.3dsx` |
| Any other file | Saved to the SD folder chosen on the page |
| Link (URL) | Downloaded and installed like [Remote Install](Remote-Install#what-it-installs) |

The page can also save CIA, ticket, and 3DSX files to the SD card instead of installing them. A
saved file is written as `<name>.part` and gets its real name only when every byte has arrived, so a
cut transfer never leaves a short file behind. A file that already exists is skipped unless
**Replace existing files** is on. Each file must be under 4 GiB, the
largest file the SD card's FAT32 format holds, and one batch holds up to 1000 files or 128 links.

CIA and ticket installs follow the [System Changes](System-Changes) lock, the same as every other
install.

## Confirming

The console asks once per batch, for example `192.168.1.20 sends 6 files (2.1 GiB). Install 2, save
4 to /3ds/.` The top screen lists the first names. Declining sends nothing.

**Receive without asking** in [Settings](Settings) skips this question.

> [!WARNING]
> With **Receive without asking** on, anyone on your network can install titles and write files to
> the SD card while Receive is open. A batch that writes `boot.firm` or anything under `luma` or
> `Nintendo 3DS` always asks, in red.

## From a browser

1. Open the address from the top screen, or scan its QR code.
2. **Links:** paste one or more links and press **Install links**.
3. **Files:** press **Choose files** or **Choose folder**, or drop files and folders on the page.
   A dropped folder keeps its layout under **SD folder for saved files**. Press **Send files**.
4. Accept on the 3DS. The page shows the upload's progress, then a line per file.

Links can also come from a script: `curl -H "X-FTB: 1" -H "Content-Type: application/json" -d '{"links":["https://example.com/a.cia"]}' http://<3DS IP>/offer`.

## Limits

- One sender at a time. A second sender gets "Busy" until the first batch is done.
- After a batch is accepted, the sender has 30 seconds to start sending; a sender that stops for 10
  seconds is dropped.
