# Closet Inventory

A one-file web app for tracking supplies in a hotel's housekeeping closets and electrical rooms, floor by floor.

**Live demo:** https://kikitori1.github.io/closet-inventory/ (saves in your browser)

## Features

- **Floor map**: every floor with its electrical room and three housekeeping closets (by default HK High, HK Low and HK Back), each showing how many supplies it holds and how many are below par. Tap a closet to filter.
- **Search** supplies by name, by closet, or both; filter by closet type or "below par only".
- **Sort** by name (A–Z / Z–A), closet, most needed, lowest quantity, or your own order (↑ / ↓).
- **Spreadsheet import** (.xlsx, .xls, .ods, .csv): columns are detected from their headings (Item, Closet, Floor, Quantity, Par, Unit, Category, Notes) and can be corrected before importing. Closet names like `HK High 3`, `3 Back`, `HK 3-2`, `Elec 4` or `E4` are matched to floors; unknown closet names become new closets. Add/update or replace everything.
- **Any number of floors and closets** (guest floors 3–18, no 13th floor, to start): generate a range of floors, rename, remove or add closets.
- **Edit** (top right): rename the page title, headings, labels, floors and closets in place.
- Par levels with a **Low** tag, quick + / − counts, a **restock list** grouped by closet (copy or CSV), **CSV export**, undo on delete.

## Running it

Open `index.html` in a browser, or serve the folder with any static host (GitHub Pages works). No build step. The only outside resources are the Schibsted Grotesk font from Google Fonts and, when you import a spreadsheet, [SheetJS](https://sheetjs.com/) 0.18.5 from cdnjs.

On its own the inventory is stored in the browser's `localStorage`, so it belongs to that one browser: use **Export CSV** to back it up or move it, and **Import spreadsheet** to load it elsewhere.

When published as a [claude.ai](https://claude.ai) artifact, it uses the artifact's shared database instead (so a whole team sees the same counts live), and adds document uploads (manuals, panel schedules, SDS sheets, photos).

## License

MIT
