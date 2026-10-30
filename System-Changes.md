**Settings** > **System changes** is a safety lock, off by default. While it is off, FTB cannot
delete or replace system titles, tickets, or saves, and opens system storage read-only. Turned on,
FTB works like FBI.

## Why

FBI lets you delete system titles, system saves, and shared data, install system CIAs, and write
anywhere in NAND, each behind a single yes/no. A wrong choice there can stop the console from
booting. Most people never need any of it, so FTB locks it unless you ask.

## What the lock blocks

| Action | While locked |
|---|---|
| Delete a system title, or a system title and its ticket | Blocked ("... is locked") |
| Delete a system title's ticket | Blocked. **Delete Unused Tickets** keeps system tickets and says how many it kept. |
| Delete system save data | Blocked |
| Delete shared extra data, or the HOME Menu's own extra data | Blocked |
| Delete a pending system title | Blocked. **Delete all pending titles** keeps system ones and says how many it kept. |
| Import or delete a system title's secure value | Blocked |
| Install a ticket for a system title | Blocked |
| Install a system title's CIA (installer, file browser, URL) | Blocked; **Install all** skips them and counts them |
| CTR NAND, TWL NAND, system saves, a system title's save data, shared extra data, and the HOME Menu's extra data in the file browser | Read-only: only Copy, Copy all contents, and installs |

Your own games, saves, extra data, and tickets are never locked.

A system title is one whose title ID marks it as system, per the
[3dbrew title list](https://www.3dbrew.org/wiki/Title_list). This covers system applications,
applets, modules, firmware, system data, and DSi system titles.

## Turning it on

Select **System changes**. FTB shows a red warning and asks once; turning it off needs no
confirmation. With it on:

- Installing a system CIA asks a red confirmation for each title. FTB removes the installed version
  before it installs the new one, like FBI, so a failed install can leave that title missing.
- Installing NATIVE_FIRM also writes the console's firmware, and its confirmation says so.

> [!CAUTION]
> Back up your NAND with [GodMode9](https://github.com/d0k3/GodMode9) before turning System changes
> on. If you set up your console with the [3DS Hacks Guide](https://3ds.hacks.guide/), its
> [Finalizing Setup](https://3ds.hacks.guide/finalizing-setup.html) page already made one in
> `sdmc:/gm9/backups/`. Copy that folder off the SD card and keep it somewhere safe. FBI Legacy's
> **Dump NAND** also makes a raw NAND image, but a GodMode9 backup is what recovery guides expect.
