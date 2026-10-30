Send files and links to the 3DS, and download files from its SD card, with a browser on a phone or PC
on the same Wi-Fi.

## Opening Web Transfer

Open **Web Transfer** in the main menu. While it is open, the top screen shows the page's address,
for example `URL: http://192.168.1.20/`, and a QR code of it. Scan the code with a phone camera, or
type the address into any browser on the same network. The page uses port 80, or 8080 when 80 is
taken; when both are taken the top screen says so.

FBI's PC tools (`servefiles.py`, `sendurls.py`, Boop) send to
[FBI Legacy > Receive URLs over the network](FBI-Legacy#receive-urls-over-the-network) instead.

Without Wi-Fi the top screen shows **Waiting for WiFi...** and Web Transfer starts listening once
the console connects. The bottom screen lists what happened, newest first: devices allowed or
declined, files installed, saved, sent, skipped, or failed, and batches you declined.

B leaves Web Transfer. During a transfer (upload or download), B cancels it instead.

## Approving devices

With **Web Transfer devices** set to **Approve new** in [Settings](Settings) (the default), the
first time a phone or PC browses, downloads, or sends, the 3DS asks
`Allow 192.168.1.20 to use Web Transfer?`. Yes lets that device in until Web Transfer closes. No
blocks it until Web Transfer closes, so a page that retries cannot keep asking. Opening the page
itself never asks. While the 3DS waits for an answer, the page shows "Waiting for the 3DS: approve
this device there if it asks."

Up to 16 devices can be allowed and 16 declined while the screen is open; after that, close and
reopen Web Transfer. **Allow all** lets every device on the network in without asking.

Approving a device is separate from [confirming uploads](#confirming-uploads).

## Sending to the 3DS

The page has two tabs: **Send to 3DS** and **Download from 3DS**. On the Send to 3DS tab, the
**Save | Install** switch decides what happens to files and links. The page remembers the tab, the
switch, the folder, and the last download folder.

| Sent | Save (default) | Install |
|---|---|---|
| CIA | Saved to the folder | Installed straight from the network, with no copy on the SD card |
| Ticket (`.tik`, `.cetk`) | Saved to the folder | Installed as a ticket |
| 3DSX | Saved to the folder | Saved to `sdmc:/3ds/<name>/<name>.3dsx` |
| Any other file | Saved to the folder | Saved to the folder |
| Link (URL) | Downloaded into the folder | Downloaded and installed like [Remote Install](Remote-Install#what-it-installs) |

**Save to** (in Install mode **Other files save to**) is the SD folder. Type it, or press
**Browse**. The SD browser looks like an FTB list on the 3DS top screen: the path on top, the SD
card's free space at the bottom. Tap a folder to open it, **..** to go back, and
**&lt;use this folder&gt;** to pick it. A typed folder that does not exist yet is made when the first
file is saved.

### Files

1. Press **Choose files** or **Choose folder**, or drop files and folders on the page (on a PC). A
   folder keeps its layout under the chosen SD folder.
2. The list shows each file and its size. In Install mode, files that will install are tagged
   **installs**. **x** removes one file, **Clear** removes all.
3. Press the button, which says what will happen: **Save 3 files to /cia/**, **Install 3 files**,
   or **Install 2, save 1 to /cia/**.

### Links

Paste one or more links and press **Save links to /cia/** or **Install links**. A saved link is
named after the last part of its address: `https://example.com/dl/a%20b.cia?x=1` saves as
`a b.cia`. A link with no file name in its address cannot be saved, and two links that would save
under the same name are refused.

## Already there

Before anything is sent, the page asks the 3DS what already exists and shows what it found:

- **Already on the SD card:** files or saved links whose name is taken in the folder. **Replace**
  overwrites them.
- **Already installed** (Install mode): CIAs whose title is installed, with the installed and the
  sent version, and 3DSX files whose `/3ds/<name>/<name>.3dsx` exists. **Reinstall** sends them
  anyway.

**Skip these** sends the rest, and **Cancel** sends nothing.

> [!WARNING]
> Reinstalling a CIA deletes the installed copy first, as FBI does. Its save data may be deleted
> too: back it up with [Checkpoint](https://github.com/BernardoGiordano/Checkpoint) first.

Install-mode links cannot be checked ahead, so for them the 3DS itself asks, in red, before
reinstalling a title that is already installed. A CIA whose header the page cannot read is not
checked and installs over the old title without asking.

## Confirming uploads

The console asks once per batch, for example `192.168.1.20 sends 6 files (2.1 GiB). Install 2, save
4 to /3ds/.` The top screen lists the first names. Declining sends nothing.

**Accept uploads without asking** in [Settings](Settings) skips this question.

> [!WARNING]
> With **Accept uploads without asking** on, every approved device (every device on the network with
> **Allow all**) can install titles and write files to the SD card while Web Transfer is open. A batch
> that writes `boot.firm` or anything under `luma` or `Nintendo 3DS` always asks, in red.

## Downloading from the 3DS

1. Open the **Download from 3DS** tab. The SD card's folders and files load the
   first time it opens; this is when the 3DS asks to approve the device, if it has not yet.
2. Tap folders to open them and **..** to go back.
3. Tick files, or **Select all files**. The button shows how many and their total size.
4. Press **Download**. Each file is its own browser download, one after another; the 3DS top screen
   shows the progress, and B cancels the current file.

Browsers may ask to allow multiple downloads from the page, and iPhones ask once per file. Folders
cannot be downloaded whole, hidden files and folders are not listed, and a folder with more than
4000 entries cannot be listed (use the [SD File Browser](SD-File-Browser) or the
[FTP Server](FTP-Server)).

## On the SD card

A saved file is written as `<name>.part` and gets its real name only when every byte has arrived, so
a cut transfer never leaves a short file behind. Each file must be under 4 GiB, the largest file the
SD card's FAT32 format holds, and one batch holds up to 1000 files or 128 links.

CIA and ticket installs follow the [System Changes](System-Changes) lock, the same as every other
install.

## Scripts

Links can also come from a script:
`curl -H "X-FTB: 1" -H "Content-Type: application/json" -d '{"links":["https://example.com/a.cia"],"install":true}' http://<3DS IP>/offer`.
Without `"install":true` the links are saved to `"dest"` (default `/`). With **Approve new** on, the
3DS asks to approve the script's computer on its first request.

## Limits

- The 3DS serves one request at a time: during an upload, a download, or a prompt on the 3DS, the
  page waits.
- One sender at a time. A second sender gets "Busy" until the first batch is done.
- After a batch is accepted, the sender has 30 seconds to start sending; a sender that stops for 10
  seconds is dropped.
