Browse the SD card: copy, paste, rename, delete, make folders, and install CIAs and tickets. It is the
same screen as FBI's SD browser (also under **Other FBI Legacy** > **SD**).

## Keys

| Key | Action |
|---|---|
| A | Open a folder, or show actions for a file |
| B | Up one folder; at the root, back to the menu |
| X | Refresh |
| SELECT | Options: show hidden files, folders, files, CIAs, tickets |

The first row, **\<current directory\>**, holds the actions for the folder you are in.

## Actions

| On | Actions |
|---|---|
| A file | Delete, Rename, Copy, Paste |
| A CIA | also **Install CIA**, **Install and delete CIA** |
| A ticket (`.tik`, `.cetk`) | also **Install ticket**, **Install and delete ticket** |
| \<current directory\> | Copy all contents, Delete all contents, New folder, Delete (not at the root), Rename, Copy, Paste |
| \<current directory\> with CIAs | also **Install all CIAs**, **Install and delete all CIAs**, **Delete all CIAs** |
| \<current directory\> with tickets | also **Install all tickets**, **Install and delete all tickets**, **Delete all tickets** |

**Copy** puts a file or folder on the clipboard; **Copy all contents** puts the folder's contents on
it. **Paste** copies the clipboard into the selected folder, with a progress bar. A file with the
same name is replaced only once its new copy is complete (each file is written as `<name>.part`
first), so a failed or cancelled paste keeps the old file. Paste refuses a clipboard folder that
holds paths too long to copy, instead of leaving them out.

Paste refuses the source folder and a copied folder's own subfolders, to prevent copying a file
over itself. This check compares paths across storage too: if a valid cross-storage paste is
refused because both paths match, paste into a differently named folder instead.

Ticket installs and CIA installs of system titles are blocked while
[System Changes](System-Changes) is off.

A ticket install replaces the title's current tickets. FTB saves a copy of them first and puts them
back if the new ticket fails or is cancelled; if they cannot be copied, the install fails and
nothing is deleted.

## Other storage

**Other FBI Legacy** opens the same browser on CTR NAND, TWL NAND, TWL Photo, and TWL Sound, and the Title
Manager's **Browse Save Data** opens it on a save. While [System Changes](System-Changes) is off,
CTR NAND, TWL NAND, system save data, a system title's save data, shared extra data, and the HOME
Menu's extra data open as **Files (Read-only)**: only Copy, Copy all contents, and installs are
offered.
