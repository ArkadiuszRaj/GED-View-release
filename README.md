<p align="center">
  <img src="ged-viewer.svg" width="112" alt="GED View">
</p>

<h1 align="center">GED View</h1>

<p align="center">Family trees in catalogs: the chart, the people, their events, photos and sources</p>

Family trees for Linux and Windows, kept in **catalogs** as Lightroom keeps its photos: a
catalog (`.gedcat`) is one SQLite file with a tree and all its photos. GEDCOM files (`.ged`,
e.g. exported from MyHeritage) are imported into a catalog and exported from it. The tree is
shown as a chart of a person's ancestors and descendants (or a radial one), with the people
searched and edited, their events, families, photos, notes and sources, the relationship of
everyone to a home person, the statistics, PDF and print.

## Installing

The packages are on the [latest release](https://github.com/ArkadiuszRaj/GED-View-release/releases/latest); the SHA-256 of every file is in its notes.

| system | file | how |
|--------|------|-----|
| Windows 10/11 | `ged-viewer-<version>-win64-setup.exe` | run it: installed for you, no administrator rights; the Start menu; "Open with" of `.gedcat` and `.ged`. Not signed: SmartScreen asks once, **More info → Run anyway** |
| Windows, portable | `ged-viewer-<version>-win64.zip` | unzip anywhere, run `ged-viewer.exe` |
| Debian, Ubuntu | `ged-viewer_<version>_amd64.deb` | `sudo apt install ./ged-viewer_<version>_amd64.deb`; the menu entry, `ged-viewer` on the command line |
| any Linux | `ged-viewer-<version>-x86_64.AppImage` | `chmod +x` and run it |
| macOS (Apple silicon) | `ged-viewer-<version>-macos-arm64.zip` | GED View.app: drag it into Applications; not signed by Apple, so the first time System Settings › Privacy & Security › Open Anyway. For the Terminal: `…-macos-arm64.tar.gz` with `./install.sh` |

The manual as PDF:
[GED-View-manual.pdf](https://github.com/ArkadiuszRaj/GED-View-release/releases/latest/download/GED-View-manual.pdf),
[GED-View-podrecznik.pdf](https://github.com/ArkadiuszRaj/GED-View-release/releases/latest/download/GED-View-podrecznik.pdf).

## Updates

GED View looks for a newer release by itself and offers it at the bottom right: **Upgrade** fetches it, checks it against the SHA-256 of the release and installs it, **Start the new version** opens the same files in it. **Later** and **Skip this version** keep it as it is. The server fetches it, not the browser (it is not in the browser's downloads). On Windows the installer can replace the files only once the application is closed, so right after the fetch it closes (its other windows too, asked if open), runs `setup.exe /S` and opens the new version; its steps in `%LOCALAPPDATA%\ged-viewer\ged-viewer-upgrade.log`.

## Running it

```sh
ged-viewer                      # the catalog opened last (the first time: a new one, or one opened)
ged-viewer Family.gedcat        # that catalog
ged-viewer tree.ged             # imports it into tree.gedcat next to it (once), opens it
ged-viewer --import tree.ged    # imports it again (the photos stay) and stops
ged-viewer Family.gedcat --export tree.zip   # the tree with all its photos (or tree.ged: the GEDCOM alone)
ged-viewer --app trees/         # a folder: its .gedcat and .ged files, in a window of its own
ged-viewer Family.gedcat --no-open   # only the server: open the printed address yourself
```

## Documentation

In the program (**Help**, F1, in the page's language): docs/manual.md and
docs/podrecznik.md (Polish), the manual (installing and the updates, the first catalog, the chart, the panels, editing, catalogs, import and export, PDF
and print, the photos of MyHeritage, the command line, the keys), and
docs/baza-danych.md (Polish), the database (the tables and their columns, the
view `people`, SQL queries, changes by hand, the import, the HTTP API). For the developers:
[the interface manifest](https://github.com/ArkadiuszRaj/View-Shell/blob/main/docs/manifest-interfejsu.md) in View-Shell, the manifest of the menus, the toolbars and the zones of the window (what
goes where and why, what the other programs of the family take from it and from SEL).

The shared code of the window (`src/view-shell/shell/`) and of the update
(`src/view-shell/upgrade/`) is the git submodule `src/view-shell` (the View-Shell repository)
and is not changed here: fixes and additions go to View-Shell, then the submodule is moved
(`git -C src/view-shell pull && git add src/view-shell`; its `*.test.ts` run with `npm test`);
after a clone `git submodule update --init` (make does it). The interface manifest is there
too, `src/view-shell/docs/manifest-interfejsu.md`.

## Using it

- **The window**: the menu bar (**Catalog**, **Edit**, **View**, **Person**, **Help**: every
  command is there, with its key), the toolbar under it (open, back, forward, home, fit, the
  chart of generations or the radial one, find), the chart, the panels of the **rail** at the
  right edge (Person, People, Info, View, Help: one at a time, the tab of the open one closes
  it, a panel is resized at its edge), the status bar. Works by touch too (a tablet, a touch
  screen): targets of 44 px, the tooltip of a held finger, two fingers zoom the chart; in a
  narrow window the panel lies over the chart and the menus fold into ☰.
- **Catalog**: **New catalog…** (a folder and a name, in a dialog of the disk listed by
  the server), **Open catalog…** (Ctrl+O), the catalogs open and **Recent**, **Import GEDCOM…** (a `.ged`
  or a `.zip`, chosen on the disk, through the browser, or dropped on the page: GEDCOM 5.5 /
  5.5.1 in UTF-8, UTF-16, ANSI), **Export GEDCOM** (`.zip` or `.ged`), **PDF or print**, the
  chart as **SVG** or **PNG**. Into a catalog with people a file is **added** (the ids it has
  already get new numbers) or **replaces** what it had (kept as `<name>.gedcat.bak`); the
  progress is shown, the photos the catalog has are not fetched again.
- **The chart**: the person in the middle, the ancestors above (father left, mother right),
  the descendants below with their spouses (a second spouse on the left, a third on the right
  again). **↑** and **↓** in the **Chart** panel: the generations of each (0 … 15, all). A small
  triangle over or under a box: more ancestors or descendants than drawn. A click on a person:
  that person in the middle (the chart is laid out again around the box clicked). Drag
  slides, the wheel (or two fingers) zooms; **Fit** (F, a double click or a double tap on the background) the
  whole chart, C the person in the middle. Back and forward (Alt+← / Alt+→) go through the
  people shown. Keys: ↑ the father (Shift+↑ the mother), ↓ the first child, ← / → the
  siblings by birth (none: the spouses).
- **Radial** (R): the chart as a circle, the person in the middle, the ancestors in rings in
  the upper half (the father's line left, the mother's right), the descendants in the lower
  half (each with a part as large as their own descendants). **Chart** goes back to the boxes.
- **Branch**: only a part of the tree, from the person in the middle (or **Branch from here**
  in the Person panel): the descendants with their spouses, the ancestors, or both. The chart,
  the People panel, Info, the status line and the print see only the branch; the Person panel
  and the relationship to home the whole tree. "from: …" in the View panel and in the status
  bar goes to the person, ✕ shows the whole tree again.
- **Photos** (P): the faces in the boxes. MyHeritage gives each person a cut-out of the face
  or the position of the face in a photo (`_POSITION`): the small pictures are cut from it.
  A click on the photo of the **Person** panel: the photos large (← / →, Escape).
- **Person**: the person in the middle: the names (a married name with the maiden name), the
  dates and the age, the relationship to the home person (*prababcia*, *stryj*,
  *second cousin once removed*, *szwagier*, …) with the path to them, the parents, each
  family (spouse, marriage, children), the siblings (also half-siblings), the events
  (with the age at each), the photos, the notes, the contact and the sources (MyHeritage's
  citations with their link and text).
- **Home** (H): the person the tree starts with and everyone's relationship is given to;
  **Set as home** in the Person panel. Kept per tree (in the browser and by the server, `prefs.json`), as is the person
  last shown.
- **People**: everyone, by surname; the search finds the words in the names, maiden and
  married names, years and places, without the Polish letters (*lodz* finds *Łódź*). Enter:
  the first one found.
- **Info**: the numbers of the tree (people, families, generations, the years of birth, the
  average life), the surnames and places most often in it (a click: the people of it).
- **PDF** (Ctrl+P): the chart as a PDF or printed: **the view** (what is on the screen), **the
  chart** (all of it, with the generations chosen) or **the whole tree** (all the ancestors
  and descendants of the person in the middle); on A4 or A3, **on one page** (as small as it
  must be) or **readable on several pages** (a box about 3.5 cm wide, the pages numbered by
  row and column, to be put together); with the photos or without. The pages are drawn at
  200 dpi with a header (the person, what, the tree) and a footer (the date, the page); the
  PDF is written in the page, the print goes through the browser's dialog (where "Save as
  PDF" is too).
- **Edit** (E): the person in the middle changed in the Person panel, each change saved into
  the database at once: the names (maiden and married), the sex, the notes, the e-mail
  addresses; the events (a click on one: its kind, date, place, description, notes; a date
  as people write it, *11.03.1999*, *ok. 1900*, *przed 1945*, *1900-1910*, becomes a date of
  GEDCOM); the marriage and the other events of each family; the photos (added from files, one
  made the picture of the person ★, removed); the relatives: **+ Father**, **+ Mother**,
  **+ Spouse**, **+ Child** (with whom), **+ Sibling**, each a new person or someone of the
  tree, and ✕ unlinks one (the person stays in the tree); **Remove the person**. In People:
  a new person without relatives (in an empty catalog: the first one).
- **Export** (Catalog, Info): **GEDCOM with the photos (.zip)**: the `.ged` and every picture
  (`photos/<key>.jpg`), which GED View imports again as it was and other programs read as a
  GEDCOM with its media; **GEDCOM (.ged)**: the file alone, the photos as their links.
- **Help** (F1): the manual in the page's language (with its pictures) and the description of
  the database, drawn from `docs/`; **Help › Keyboard shortcuts**, **About GED View**.
- **View**: the theme (dark or light), the language of the page (the language of the browser
  at first), the panels, full screen. The settings of the chart (generations, branch, photos)
  are in the **View** panel, the frequent ones in the View menu too (✓ Photos, P); **Edit** is
  in the head of the Person panel and in **Person › Edit** (E). Why so: [the interface manifest](https://github.com/ArkadiuszRaj/View-Shell/blob/main/docs/manifest-interfejsu.md).

### The catalog

A catalog is an SQLite file (the SQLite built into Node.js, `node:sqlite`: nothing to
install) with everything of the tree, read by the page from there:

| table | what |
|-------|------|
| `person`, `person_alias`, `person_email` | the people: names (`married`: the name after marriage), sex |
| `family`, `person_family`, `family_child` | the families: husband, wife, children; the families of each person as a child or a spouse |
| `event` | the events of a person or a family (`tag` BIRT, DEAT, MARR, RESI, OCCU, EVEN …), the date as written and `date_sort` (yyyymmdd), the place |
| `note` | the notes of a person, a family or an event (the text, without MyHeritage's HTML) |
| `source`, `citation` | the sources and their citations (page or link, quality, text) |
| `photo`, `image` | the photos of the people and families (the face in it: `face_*`), and the pictures themselves as BLOBs, each once |
| `meta` | where the tree comes from: the .ged, its size and time, the program, the import, the change |
| view `people` | everyone with the date and place of birth and of death |

```sh
sqlite3 Family.gedcat "SELECT given, surname, birth_date, birth_place FROM people WHERE surname = 'Raj'"
```

The catalogs opened are remembered (`~/.local/share/ged-viewer/recent.json`,
`%LOCALAPPDATA%\ged-viewer\recent.json`); the last one opens when GED View starts. The
pictures of an import come from the catalog (known by their link without its signature),
else from the folder `photos` next to the `.ged`, else from the web: so a catalog keeps the
photos of MyHeritage after their links expire.

A `.ged` given on the command line (or opened with it) is imported into `<name>.gedcat` next
to it, again when the `.ged` has changed and the catalog has not been changed in GED View
(`meta.edited`; else a message says so, and `--import` replaces it, keeping the one before as
`<name>.gedcat.bak`). Databases of the earlier versions (`<name>.sqlite`) open as they are.

## Licence

Copyright © 2024–2026 Arkadiusz Raj. Freeware: free to use, also commercially, and to pass on
unmodified; no warranty. The full text: [LICENSE](LICENSE); the components of other authors in
a package and their licences: its THIRD-PARTY-NOTICES.

