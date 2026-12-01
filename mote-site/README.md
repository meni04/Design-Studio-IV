# Mote's Warehouse — combined site (intro film → campus → archive)

Snapshot of the Claude artifact **Mote's Warehouse** (https://claude.ai/artifact/G3zhCdD6HvgxFGDGrJgxjw), saved 2026-12-01.

- `index.html` — start screen → intro film (`intro.mp4`) → campus → archive. The film's last seconds bleach into paper grain while the campus flies in.
- `campus.html` — OSM campus line map; **enter the warehouse →** leads on.
- `archive.html` — the warehouse walk-through; **← campus map** goes back, **+ add a lost object** opens `upload.html`.
- `upload.html` — Mote's corner from the Conveyor page: give Mote a photo, it is shelved in the archive (same browser storage).
- `합친거.html` — everything above packed into one file (19 MB). Open it directly; only three.js loads from the internet.

The multi-file version must be served (e.g. `python3 -m http.server`), since its pages load each other by relative path.

Map data © OpenStreetMap contributors (ODbL).
