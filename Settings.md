**Settings** in the main menu. The top screen explains the selected item. Settings are saved to
`sdmc:/ftb/settings.cfg` as soon as you change them.

| Setting | Default | What it does |
|---|---|---|
| Title cache | On | Keeps the Title Manager list in `sdmc:/ftb/cache/` so it opens faster. Off: every title loads from the system each time, like FBI. See [Title cache](Title-Manager#title-cache). |
| Clear title cache | | Deletes the cache files; the Title Manager reloads everything next time |
| Time format | 12-hour | Clock in the top bar: 12-hour (11:16 PM) or 24-hour (23:16) |
| Date format | MM/DD/YY | Date in the top bar: month first or day first (DD/MM/YY) |
| CIA folders | | Folders the [CIA Installer](CIA-Installer#cia-folders) scans |
| 3DS Web Server devices | Ask once | Who can browse, download, and send while [3DS Web Server](3DS-Web-Server#approving-devices) is open. Ask once: the 3DS asks once for each phone or PC browser and remembers it. Ask each session: approvals last until the screen closes. Allow all: anyone on your network, without asking. With Allow all, and for remembered browsers, uploads and installs also skip the 3DS prompts except the red warnings ([trusted devices](3DS-Web-Server#trusted-devices)). |
| Forget 3DS Web Server devices | | Deletes the browsers **Ask once** remembers (`sdmc:/ftb/webDevices.cfg`); each asks again on its next visit. |
| Accept uploads without asking | Off | [3DS Web Server](3DS-Web-Server#confirming-uploads) starts each upload without a prompt for every approved device (trusted devices never get it). Writes to `boot.firm`, `luma`, and `Nintendo 3DS` still ask. |
| System changes | Off | The safety lock on system titles, tickets, saves, and NAND. See [System Changes](System-Changes). |
| About | | Version, build type (CIA or 3DSX), install location, data folder, credits, and licenses |

The Title Manager's own choices (layout, screen, zoom, sort, order, headers, system titles) are
changed in its Options and saved in the same file. The FTP server keeps its settings in
`sdmc:/ftb/ftpd.cfg` (see [FTP Server](FTP-Server#settings)).

## Editing settings.cfg

The file is plain text, one `key=value` per line, and safe to edit on a PC. Values are single
digits: `0` or `1` for on/off settings. A line FTB does not understand keeps that setting's default,
and unknown keys are dropped the next time FTB saves. Deleting the file resets every setting.
