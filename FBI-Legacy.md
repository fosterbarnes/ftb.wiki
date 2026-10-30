**Other FBI Legacy** in the main menu holds FBI's original screens, kept as FBI had them. The only change
is that their system actions follow the [System Changes](System-Changes) lock.

| Screen | What it does |
|---|---|
| SD | The SD card browser (same as [SD File Browser](SD-File-Browser)) |
| Titles | FBI's title list. X refreshes; SELECT opens Options: show game card, SD, or NAND titles; sort by ID, name, or size. A opens the same actions as the [Title Manager](Title-Manager#title-actions). |
| CTR NAND | File browser on the 3DS system storage |
| TWL NAND | File browser on the DSi system storage |
| TWL Photo | File browser on the DSi camera photo storage |
| TWL Sound | File browser on the DSi sound recordings storage |
| Dump NAND | Copies a raw NAND image to `sdmc:/ftb/nand/NAND_<date>_<time>.bin` |
| Pending Titles | Installs that never finished. **Delete Pending Title** or **Delete All Pending Titles**. |
| Tickets | Every installed ticket. **Delete Ticket**, or **Delete Unused Tickets** (tickets with no installed title). |
| Ext Save Data | Extra data of installed titles. **Browse User Save Data**, **Browse SpotPass Save Data**, **Delete Save Data**. |
| System Save Data | Save data of system modules. **Browse Save Data**, **Delete Save Data**. |
| Receive URLs over the network | FBI's network install for `servefiles.py`, `sendurls.py`, and Boop |

The NAND browsers ask a warning first when System changes is on, and open read-only when it is
off.

## Dump NAND

Dump NAND checks first that the SD card has room for the whole image (about 1 GB on Old 3DS, about
1.3 GB on New 3DS). B cancels. A cancelled or failed dump is deleted, so no partial image is left
behind.

## Pending Titles

A title stays pending when its install stopped halfway, for example when the console lost power.
Deleting pending titles is safe; reinstall the title afterwards.

## Receive URLs over the network

Waits on port 5000 for FBI's PC tools and shows the 3DS IP to give them. `FTB.zip` includes
`servefiles` (needs [Python](https://www.python.org/downloads/)):

- `python servefiles.py <3DS IP> <file or folder>`: serves CIA, ticket, and 3DSX files from the PC.
- `python sendurls.py <3DS IP> <url> ...`: sends links.
- On Windows, drag CIAs or a folder onto `drop cias or folder here.bat`.

Each batch asks before it installs, then installs like [Remote Install](Remote-Install#what-it-installs).
B leaves. The [FTP Server](FTP-Server) also uses port 5000; they are separate screens, so only one
runs at a time. To send any file from a browser, use [3DS Web Server](3DS-Web-Server).
