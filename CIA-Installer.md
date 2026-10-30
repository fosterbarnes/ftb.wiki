Lists every CIA in your CIA folders, subfolders included, so you install without browsing the SD card.

## First use

With no CIA folders set, FTB looks for a `cia`, `.cia`, or `cias` folder at the root of the SD card
(any letter case):

- **One found:** FTB asks to use it. **No** opens the folder picker instead.
- **Several found:** pick one, **Use all**, or **Choose another folder**.
- **None found:** FTB offers the folder picker.

You can add more folders later (see [CIA folders](#cia-folders)).

## The list

The first row is **\<all CIAs\>**; the top screen shows how many CIAs the list has and their total
size. Every other row is one CIA, sorted by name, with its icon, title, and size on the top screen.
Hidden files and folders are skipped. While the list loads, the top screen shows
"Scanning CIA folders", then "Reading CIAs N / M"; actions open once loading is done.
An unreadable folder or subfolder is skipped so the other folders can still be scanned; an error
reading a configured folder itself is shown after the scan. Running out of memory still stops the
scan.

| Key | Action |
|---|---|
| A | Actions for the selected row |
| Y | Actions for all CIAs |
| X | Rescan the folders |
| SELECT | Edit the CIA folders |
| B | Back to the main menu |

## Actions

| On | Actions |
|---|---|
| A CIA | **Install CIA**, **Install and delete CIA**, **Delete** |
| \<all CIAs\> | **Install all CIAs**, **Install and delete all CIAs** |

"Install and delete" removes each CIA file from the SD card after it installs. The progress screen
shows the current file, the whole batch, speed, and time left; B cancels.

Installs of system titles are blocked while [System Changes](System-Changes) is off; with it on,
each system title asks a red confirmation first.

## CIA folders

**Settings** > **CIA folders**, or SELECT in the installer. Up to 8 folders; each is scanned with
its subfolders. A folder nested inside another configured folder is scanned once.

- **Add folder** opens the folder picker.
- Selecting a folder asks to remove it from the list (the folder itself is not deleted).
- A folder that is no longer on the SD card shows as "(missing)" and is skipped.

The list is stored in `sdmc:/ftb/ciaFolders.cfg` (see [Data Files](Data-Files)).
