# Menu Mixer

A restaurant menu calendar in a single HTML file. Build a dish library, generate a
balanced random menu for any day, fine-tune it with drag and drop, and export it as a
PNG or PDF.

## Features

- Day, week and month calendar views
- Random menu generation with required dishes (Her heri, Soep, Moksi alesi, Curry, Nasi/Bami, Groenten)
- Drag and drop dishes from the bottom drawer, edit or remove dishes per day
- Dishes grouped and colour-coded by category
- Export a day or a week as PNG or PDF, with copy to clipboard (PNG)
- Activity log of saved menus and dish changes, exportable as CSV
- Local backup: download everything as one JSON file and restore it later (with undo)
- Optional online copy through a private GitHub Gist (data JSON plus a readable CSV log)
- Liquid glass design, customisable accent and menu background colours

## Run it

No build step and no dependencies. Open `index.html` in a browser.

## Your data: backup, log and online copy

All data (dishes, settings, saved menus, activity log) lives in your browser's localStorage.
Treat that as a cache, not a vault: clearing browser data erases it.

- **Local backup:** menu drawer → *Backup & history* → *Download backup* saves
  `menu-mixer-backup-YYYY-MM-DD.json`. *Restore from file* loads it again; the app keeps a
  copy of your previous data so *Undo last restore* works.
- **Activity log:** every saved/removed menu and every added, renamed or removed dish is
  recorded with a timestamp. Open *Activity log* to browse it or download it as CSV.
- **Online copy (GitHub Gist):** under *Cloud sync*, paste a GitHub token with the `gist`
  scope and press *Create gist*. With auto-sync on, every change is pushed to a private gist
  containing `menu-mixer.json` (the database) and `menu-mixer-log.csv` (the log). Gists keep
  a revision history, so older versions can be recovered from the gist's *Revisions* tab.
  On another device, enter the token and gist ID and press *Pull*.

Keep personal data out of this public repository: only the app itself belongs here.
`menu-mixer-backup-*.json` is in `.gitignore` so a backup is never committed by accident.
Note that "secret" gists are unlisted, not access-controlled: anyone who has the gist URL can
read them. That is fine for a menu list; do not store anything sensitive in it.


The GitHub token you enter for cloud sync is kept in that browser only. Never commit a token to this repository.

## Live version (GitHub Pages)

Repository **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)`**.
The site appears at `https://<your-username>.github.io/<repo-name>/`.

## Credits

Created by **Jeremia Sastrokromo (JERRY)** · sastrokromo.jeremia@gmail.com · December 15, 2026

Fonts: [Manrope](https://fonts.google.com/specimen/Manrope) and
[Instrument Serif](https://fonts.google.com/specimen/Instrument+Serif) via Google Fonts.

## License

MIT, see [LICENSE](LICENSE).
