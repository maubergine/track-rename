# track-rename

Fixes classical music movement naming in Apple Music by prefixing orphaned movement titles with their parent piece name.

**Before:**
```
II Allemande
III Corrente
IV Sarabande
```

**After:**
```
Partita No. 1, in B flat major, BWV 825: II Allemande
Partita No. 1, in B flat major, BWV 825: III Corrente
Partita No. 1, in B flat major, BWV 825: IV Sarabande
```

## Requirements

- macOS with Apple Music
- Python 3.6+

## Usage

1. Export your library from Apple Music: **File › Library › Export Library…**
2. Run the script:

```bash
python3 rename_movements.py                        # looks for Library.xml in cwd
python3 rename_movements.py /path/to/Library.xml
```

3. For each album with proposed renames, review the before/after diff and choose:
   - `y` — apply renames for this album
   - `n` — skip this album
   - `a` — apply this and all remaining albums without further prompting
   - `q` — quit (renames already approved are still applied)
   - `t` — try an alternate naming strategy for this album (see below)

## Alternate strategy: Parts/Sections

Some works (particularly Bach cantatas) are divided into named sections — *Prima Parte*, *Seconda Parte*, *Post Copulationem*, etc. — where the section name appears as a prefix before the movement number. The default strategy misidentifies these as piece names.

Pressing `t` at the album prompt switches to the **Parts/Sections** strategy, which recognises these section dividers and produces names like:

```
Wer Dank opfert, der preiset mich, BWV 17: Seconda Parte: I Recitativo (Tenore)
```

Pressing `t` again cycles back to the default strategy.

## Importing CDs: `import_cd.py`

Tags a CD in Apple Music from a photo of its packaging, then imports it.

```bash
python3 import_cd.py            # --model opus for harder packaging, --web to let Claude search online
```

For each disc:

1. Insert the CD. The script waits until Music sees it.
2. Photograph the packaging: press Enter to capture from the chosen camera (iPhone Continuity Camera works), or paste or drag in image paths. Type `d` when finished.
3. `claude -p` reads the images and the disc's track timings, then proposes album and track metadata. Text is copied exactly as printed, including capitalisation and spelling; only the field layout follows the library's conventions. Corrections are made at review.
4. Review the proposal:
   - `a` edits album fields
   - `N` or `N-M` edits tracks
   - `s` sets the artist or composer for a range of tracks
   - `r` asks Claude again with your corrections
   - `y` applies the tags to the CD
5. Optionally import the CD, appending the tracks to a playlist. The last playlist you chose is remembered.
6. The disc is ejected and the script waits for the next one.

Disc number and count are suggested from discs of the same album already in the library and from recent runs. Settings and history are stored in `~/.config/track-rename/import_cd.json`.

Requirements: the `claude` CLI, signed in, and `ffmpeg` (`brew install ffmpeg`) for camera capture. Your terminal app needs camera permission. Set **Music › Settings › General › When a CD is inserted** to *Show CD* or *Ask to Import*.
