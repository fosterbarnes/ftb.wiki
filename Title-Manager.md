Every installed title (game card, SD, and NAND) in a grid, a list, or an icon list, with sorting,
section jumps, and a cache that makes it open fast.

## Layouts

| Layout | Rows show | Zoom levels |
|---|---|---|
| Grid | Icons | 2: small (32 px icons) and normal (48 px) |
| List | Names, like FBI | none |
| Icon list | Icon, name, and up to two detail lines (publisher; media, size, version) | 3: 8, 5, or 4 rows per screen |

Each layout can sit on either screen (**Options** > **Screen**):

- **Top:** titles on the top screen, the selected title's details on the bottom screen. Touch on the
  bottom screen scrolls.
- **Bottom:** titles on the bottom screen, details on the top screen. Tap a title to select it, tap
  it again to open it.

Grid and Icon list each remember their own zoom.

## Keys and buttons

| Key | Action |
|---|---|
| A | Actions for the selected title (once the list has loaded) |
| D-Pad | Move; in List and Icon list, Left/Right move a page |
| L / R | Jump to the previous / next section (see [Sort and sections](#sort-and-sections)) |
| SELECT | Options |
| B | Back to the main menu |

Touch buttons sit in the bottom-left corner of the bottom screen:

- **Layout:** Grid, then List, then Icon list.
- **Sort:** A-Z, then Title ID.
- **Zoom:** the next zoom level, then back to the smallest (Grid and Icon list only).

## Sort and sections

| Sort | Sections |
|---|---|
| A-Z | `#` (names starting with a digit or most symbols), `A` to `Z`, `Other` (names starting with a non-Latin letter, such as Japanese), `Unnamed` (no icon data) |
| Title ID | Title type, shown as the title ID's first 8 digits and a name, for example `00040000 Applications`, `0004000E Updates`, `0004008C DLC`, `00048004 DSiWare` |

**Options** > **Order** flips ascending and descending. **Headers** draws a header over each
section; L and R jump between sections with headers on or off. The top bar shows the current sort
(for example `A-Z, Asc`).

## Options

SELECT opens Options:

| Option | What it does |
|---|---|
| Layout | Grid, List, or Icon list |
| Screen | Top or Bottom |
| Sort | A-Z or Title ID |
| Order | Ascending or Descending |
| Headers | Section headers on or off |
| System titles | Shown or Hidden. Hidden leaves out system applets, modules, firmware, and other system titles. |
| Rebuild list | Reloads every title from the system and rewrites the cache |

Your choices are saved in `sdmc:/ftb/settings.cfg` and kept between launches.

## Title actions

A on a title opens the same actions as FBI's Titles screen:

| Action | Available for |
|---|---|
| Launch Title | All titles |
| Delete Title, Delete Title And Ticket | SD and NAND titles |
| Extract SMDH | 3DS titles: saves the icon data to `sdmc:/fbi/smdh/` |
| Import Seed | 3DS titles on SD or NAND |
| Browse Save Data | 3DS titles |
| Import, Export, Delete Secure Value | 3DS titles on SD or NAND |
| Import, Export, Erase Save Data | DS game cards (files in `sdmc:/fbi/save/`) |

Deleting system titles is blocked while [System Changes](System-Changes) is off.

**Import Save Data** refuses a `.sav` larger than the cart's save chip, and asks first when it is
smaller (only the start of the cart save would be replaced). **Export Save Data** keeps the previous
export until the new one is complete.

## Title cache

With **Settings** > **Title cache** on (the default), FTB saves the list to `sdmc:/ftb/cache/`. The
next time it opens, cached titles appear at once and only new or changed titles load from the
system. A title is reloaded whenever its version or size changes, so installs, updates, and
deletes always show correctly. The cache also follows the console's language.

- **Rebuild list** in Options reloads everything once.
- **Settings** > **Clear title cache** deletes the cache files.
- With the cache off, every title loads from the system each time, like FBI.

Game card titles are never cached.
