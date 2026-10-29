How this wiki is laid out, so pages stay easy to find and consistent.

The wiki is the source of truth for how FTB works. The
[README](https://github.com/fosterbarnes/FTB#readme) is the short pitch and links here; when a
feature changes, update its page.

## Layout

- `Home.md` is the landing page: what FTB is, a quick start, the main menu, and a "find a topic"
  table.
- `_Sidebar.md` is the navigation on every page. `_Footer.md` is the link bar at the bottom.
- Every other file is one page. The file name is the page title: `Title-Manager.md` shows as
  "Title Manager". Do not repeat the title as a `#` heading.
- User pages describe what you see on the console. Contributor pages (under **Contributing** in the
  sidebar) describe the code and scripts.

## Adding a page

1. Create `Page-Name.md` with a one-line summary as the first line.
2. Add it to `_Sidebar.md` under the right group.
3. If a reader would look for it from the start, add a row to a table in `Home.md`.

## Writing rules

- One topic per page, `##` headings for sections.
- Link to pages with `[text](Page-Name)`, to a section with `[text](Page-Name#section)`, and to repo
  files with full GitHub URLs.
- Describe one setting in one place and link to it from elsewhere.
- Use the exact names FTB shows on screen, in bold for menu items.
- Use `> [!NOTE]`, `> [!WARNING]`, or `> [!CAUTION]` for things the reader must not miss.
- Plain English, short sentences, no em dashes.

## Editing

Clone `https://github.com/fosterbarnes/FTB.wiki.git`, edit, commit, and push. Edits in the browser
work too. Only collaborators can edit.
