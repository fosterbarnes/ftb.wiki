Everything FTB keeps on the SD card, and what is safe to delete.

## sdmc:/ftb/

FTB's own folder. Deleting all of it resets FTB to a first launch; nothing on the console depends on
it.

| Path | What it is | Safe to delete? |
|---|---|---|
| `settings.cfg` | [Settings](Settings) and Title Manager choices | Yes: settings go back to defaults |
| `ciaFolders.cfg` | [CIA folders](CIA-Installer#cia-folders), one path per line | Yes: the CIA Installer asks again |
| `ftpd.cfg` | [FTP server settings](FTP-Server#settings), including the password in plain text | Yes: FTP settings go back to defaults |
| `cache/sdTitles.bin`, `cache/nandTitles.bin`, `cache/twlTitles.bin` | [Title cache](Title-Manager#title-cache) | Yes: rebuilt the next time the Title Manager opens |
| `theme/` | Your [theme](Theming) files | Yes: FTB's built-in look returns |
| `lasturls` | The last [Remote Install](Remote-Install) request | Yes: same as **Forget last request** |
| `nand/NAND_<date>_<time>.bin` | NAND images from [Dump NAND](FBI-Legacy#dump-nand) | Only if you have another backup |
| `webtransfer.pem` | The key and self-signed certificate [Web Transfer](Web-Transfer) uses to send `https://` visits to its `http://` page | Yes: a new one is made, and browsers warn about it once more |
| `receive.pem` | The same, from versions before Web Transfer was named (v0.0.39 to v0.0.41); no longer used | Yes |

FTB writes `settings.cfg`, `ciaFolders.cfg`, and the cache files through a temporary `<name>.tmp`
file and then replaces the old one, so a power cut while saving keeps the old file. A leftover
`.tmp` file is safe to delete.

## sdmc:/fbi/ (shared with FBI)

FTB uses FBI's folders for these on purpose, so files work in both apps.

| Path | What it is | Safe to delete? |
|---|---|---|
| `fbi/seed/<title ID>.dat` | Seeds you provide. FTB reads one before it downloads a seed from Nintendo. | Yes, if the titles' seeds are installed or downloadable |
| `fbi/save/<name>.sav` | DS game card saves from **Export Save Data** | Only if you do not need the save |
| `fbi/securevalue/<title ID>.dat` | Secure values from **Export Secure Value** | Only if you do not need them |
| `fbi/smdh/<title ID>.smdh` | Icon data from **Extract SMDH** | Yes |

FBI's theme folder, `sdmc:/fbi/theme/`, is not shared: FTB reads its theme from `sdmc:/ftb/theme/`.

## Other

- `sdmc:/3ds/<name>/` holds 3DSX and SMDH files installed through [Remote Install](Remote-Install)
  or [Web Transfer](Web-Transfer).
- `<file>.part` next to a file sent through [Web Transfer](Web-Transfer) is an unfinished transfer.
  Web Transfer removes it when a transfer fails; one left behind (power lost mid-transfer) is safe to
  delete.
- `sdmc:/3ds/FTB.3dsx`, or wherever you put it, is the 3DSX build; **Update** replaces that file.
