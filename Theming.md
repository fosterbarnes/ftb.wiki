Change FTB's colors and art by putting files in `sdmc:/ftb/theme/`. FTB reads FBI themes, so most
FBI themes work as they are.

## How it works

At launch FTB loads each theme file from `sdmc:/ftb/theme/` and falls back to its built-in copy for
any file that is not there. A custom PNG that cannot be decoded also uses the built-in image.
A theme can replace one image or all of them. Restart FTB to see changes.

FTB's built-in files are in [`romfs/`](https://github.com/fosterbarnes/ftb/tree/main/romfs) in the
repo; copy them as a starting point.

## Using an FBI theme

Copy the theme's files (the PNGs and `textcolor.cfg`) into `sdmc:/ftb/theme/`. FTB has a few files
FBI never had (touch buttons, Title Manager icons); an FBI theme leaves those as FTB's defaults.

## Images

PNG only, at most 1024 pixels wide and tall; a larger or unreadable file is ignored and FTB's own
image is used. Keep each file's size the same as FTB's built-in one unless you know the screen
stretches it.

| File | Used for |
|---|---|
| `top_screen_bg.png`, `bottom_screen_bg.png` | Screen backgrounds (400x240, 320x240) |
| `top_screen_top_bar.png`, `top_screen_bottom_bar.png` | Top screen bars |
| `bottom_screen_top_bar.png`, `bottom_screen_bottom_bar.png` | Bottom screen bars |
| `*_bar_shadow.png` (4 files) | Shadows under and over the bars |
| `logo.png` | Logo on the main menu's top screen |
| `selection_overlay.png` | Highlight behind the selected row |
| `scroll_bar.png` | Scroll bar |
| `button.png` | Prompt buttons |
| `progress_bar_bg.png`, `progress_bar_content.png` | Progress bar track and fill; the fill also draws the grid selection ring and FTP speed graph |
| `meta_info_box.png`, `meta_info_box_shadow.png` | Info box behind title and file details |
| `battery0.png` to `battery5.png`, `battery_charging.png` | Battery icon |
| `wifi0.png` to `wifi3.png`, `wifi_disconnected.png` | Wi-Fi icon |
| `touch_button.png`, `touch_button_held.png` | Title Manager touch buttons (26x26), FTB only |
| `icon_sort.png`, `icon_zoom_in.png`, `icon_zoom_out.png` | Touch button icons (16x16), FTB only |
| `icon_layout_grid.png`, `icon_layout_top.png`, `icon_layout_icon_list.png` | Layout button icons, titles on the top screen, FTB only |
| `icon_layout_grid_bottom.png`, `icon_layout_bottom.png`, `icon_layout_icon_list_bottom.png` | Layout button icons, titles on the bottom screen, FTB only |

## Text colors

`textcolor.cfg` holds one `key=AABBGGRR` line per color: hex alpha, blue, green, red (note the
order). For example `FF3643F4` is the red `#F44336`. Keys ignore letter case.

| Key | Used for | If missing |
|---|---|---|
| `text` | Normal text | |
| `nand` | NAND titles and items | |
| `sd` | SD titles and items | |
| `gamecard` | Game card titles | |
| `dstitle` | DS titles | |
| `file` | Files in the browser | |
| `directory` | Folders in the browser | |
| `enabled` | Settings that are on | |
| `disabled` | Settings that are off, missing CIA folders | |
| `ticketinuse` | Tickets whose title is installed | |
| `ticketnotinuse` | Tickets with no installed title | |
| `ftperror` | FTP log errors | `text` |
| `ftpcommand` | FTP log commands from clients | `text` |
| `ftpresponse` | FTP log replies from the server | `text` |
| `textdim` | Title Manager icon list detail lines | `text` |
| `warning` | System changes warnings | `ftperror`, then `text` |

Keys without a fallback keep FTB's built-in color from
[`textcolor.cfg`](https://github.com/fosterbarnes/ftb/blob/main/romfs/textcolor.cfg) when your
theme's file lacks them.
