## Does FTB replace FBI?

No. FTB has its own title ID and product code, so it installs next to FBI and both keep working.
They share the `sdmc:/fbi/` folders for seeds, exported saves, secure values, and SMDH files (see
[Data Files](Data-Files)).

## What does FTB add over FBI?

A [CIA Installer](CIA-Installer) that lists every CIA in your folders, a cached
[Title Manager](Title-Manager) with grid and icon layouts, a built-in [FTP Server](FTP-Server), a
[System Changes](System-Changes) lock, in-app [updates](Install#updating), and a dark theme. Every
FBI screen is still there under [FBI Legacy](FBI-Legacy).

## Why can't I delete a system title or edit NAND?

The [System Changes](System-Changes) lock is off by default. Turn it on in Settings if you really
need FBI's full access, after backing up your NAND.

## Does FTB need Luma3DS?

Yes. FTB uses system services that only Luma3DS opens up. FBI's old workaround for other exploits
was removed.

## Can I use FBI themes?

Yes. Copy the theme files into `sdmc:/ftb/theme/`. See [Theming](Theming).

## Is the FTP server safe?

It only reaches the SD card, and only while its screen is open. By default it has no login, so on a
network you do not trust, set a user and password first. See
[FTP Server](FTP-Server#security).

## Why is FTB GPL v3 when FBI is MIT?

The built-in FTP server, ftpd, is GPL v3, so FTB's binaries are too. FBI's own code keeps its MIT
license; see
[LICENSE.txt](https://github.com/fosterbarnes/FTB/blob/main/LICENSE.txt).

## How do I report a bug?

[Open an issue](https://github.com/fosterbarnes/FTB/issues/new) with your FTB version
(**Settings** > **About**), what you did, and the full error text. For FTP problems, **Y** >
**Upload Log** on the FTP screen makes a shareable link to the log.
