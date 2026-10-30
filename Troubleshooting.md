Find your error below. If it is not listed,
[open an issue](https://github.com/fosterbarnes/ftb/issues/new) with the full error text (the code,
level, summary, module, and description lines) and your FTB version (**Settings** > **About**).

## Reading an error

FTB's error screens show a result code and what it means, for example:

```
Failed to install CIA file.
Result code: 0xD8E08027
Level: Permanent (27)
Summary: Invalid argument (7)
Module: AM (32)
Desc: Invalid or outdated title version (39)
```

**Module** says which part of the system failed (AM = title installs, FS = files) and **Desc** says
why.

## Error messages

**"FTB needs Luma3DS. Failed to start system services"** at launch. FTB runs only on consoles with
[Luma3DS](https://github.com/LumaTeam/Luma3DS). Update Luma3DS if you already have it.

**"... is locked. Turn on Settings > System changes to allow it."** or
**"Locked by Settings > System changes"** The action touches a system title, ticket, save, or system
storage. See [System Changes](System-Changes) before you turn the lock off.

**0xD8E08027** (AM, "Invalid or outdated title version") The console already has the same or a
newer version of this title. Installing an older version needs the installed one deleted first.

> [!WARNING]
> Deleting a title from SD also deletes its save data. Back up the save first (for example with
> [Checkpoint](https://github.com/BernardoGiordano/Checkpoint)).

**0xC86044D2** (FS, "Partition full") Not enough free space where the title goes: the SD card for
most titles, NAND for system titles and DSiWare.

**0xC8A08035** (AM, description 53) Not enough free space in the DSi system storage (TWL NAND), so a
DSiWare title does not fit. Free space in System Settings > Data Management > DSiWare: copy titles
you want to keep to the SD card, then delete them from the system storage.

**0xC960454B** (FS, "Bus error / TWL partition invalid") The system refused to write, usually because
the storage is write-protected. Check that the SD card's lock switch is not on, then check the card
for errors on a PC.

**"Not enough free space"** (Dump NAND) The SD card cannot hold the NAND image. Free about 1.3 GB.

**"Timed out"** A DS game card stopped answering, usually because it was pulled out. Reinsert it and
try again.

**"Failed to verify TLS certificate"** or other HTTP errors during Remote Install or Update: check
Wi-Fi and the URL, and that the console's date is right.

## Title Manager

**A title is missing, shows the wrong name, or shows old info.** Open Options > **Rebuild list**. If
that does not help, **Settings** > **Clear title cache**.

**The list opens slowly every time.** Check that **Settings** > **Title cache** is on. The first
open after an install, update, or language change loads the changed titles again.

**System titles are missing.** Options > **System titles** may be set to Hidden.

## Installs

**An install stopped halfway (power loss, crash).** The title may be left in **Other FBI Legacy** >
**Pending Titles**. Delete it there, then install again.

**CIA Installer shows "No CIAs found."** Check **Settings** > **CIA folders**: a folder marked
"(missing)" is not on the SD card. Press X in the installer to rescan.

## FTP

**The client cannot connect.** The 3DS and PC must be on the same network. Use the exact address and
port the bottom screen shows. Some clients default to port 21; FTB uses 5000.

**Transfers stop when I leave the screen.** The server runs only while the FTP Server screen is
open.

**The client asks for a login.** With no user set, any user name works. If you set a user or
password, **Y** > **Settings** on the 3DS shows them.
