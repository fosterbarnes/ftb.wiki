Send links and files to the 3DS from a phone or PC on the same Wi-Fi: from a browser, a script, or
FBI's tools.

## Opening Receive

Open **Receive** in the main menu. While it is open, the top screen shows:

- **Browser:** the address of the Receive page, for example `http://192.168.1.20/`, and a QR code of
  it. Scan the code with a phone camera, or type the address into any browser on the same network.
  The page uses port 80, or 8080 when 80 is taken.
- **PC:** run `ftbsend.py` with files or folders (see [From a PC](#from-a-pc)).
- **FBI tools:** the address and port 5000 for `servefiles.py`, `sendurls.py`, Boop, and other
  senders made for FBI's **Receive URLs over the network**.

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
| Any other file | Saved to the SD folder chosen on the page or with `--to` |
| Link (URL) | Downloaded and installed like [Remote Install](Remote-Install#what-it-installs) |

The page and `ftbsend.py` can also save CIA, ticket, and 3DSX files to the SD card instead of
installing them. A saved file is written as `<name>.part` and gets its real name only when every
byte has arrived, so a cut transfer never leaves a short file behind. A file that already exists is
skipped unless **Replace existing files** (or `--replace`) is on. Each file must be under 4 GiB, the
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

## From a PC

`FTB.zip` includes `servefiles`. You need [Python](https://www.python.org/downloads/) 3.8 or newer.

- `python ftbsend.py <files or folders>`: finds the 3DS on the network by itself, then sends. It
  needs no web server on the PC, so the firewall does not ask. Options: `--ip <address>` when it
  cannot find the 3DS (several network adapters), `--to /folder/` for saved files, `--save` to
  save CIA, ticket, and 3DSX files instead of installing them, `--replace` to overwrite.
- On Windows, drag files or folders onto `drop cias or folder here.bat`.
- `python servefiles.py <3DS IP> <file or folder>` and `python sendurls.py <3DS IP> <url> ...`
  still work as they did with FBI: they send links to port 5000.
- `curl` works too: `curl -H "X-FTB: 1" -H "Content-Type: application/json" -d '{"links":["https://example.com/a.cia"]}' http://<3DS IP>/offer`.

## Limits

- One sender at a time. A second sender gets "Busy" until the first batch is done.
- After a batch is accepted, the sender has 30 seconds to start sending; a sender that stops for 10
  seconds is dropped.
- Receive and the [FTP Server](FTP-Server) both use port 5000; they are separate screens, so only one
  runs at a time.
