# Images

| File | Purpose |
| --- | --- |
| `screenshot.png` | **512x288.** The community directory listing image. Regenerate it with `scripts/screenshot.ps1`. |
| `gallery-reading.png` | Dark: title, title block, prose, a section heading, schedule table. Source of `screenshot.png` (cropped to the note column). |
| `gallery-lists.png` | Dark: lists, checklist, minor headings, dimension rule, drafting callouts. |
| `gallery-graph.png` | Dark: graph view on the drawing sheet, with border and title block. |
| `gallery-light-reading.png` | Light (whiteprint): title, title block, prose, a section heading, schedule table. |

Raw captures (`Screenshot *.png`) are git-ignored; only renamed copies are
committed.

## Taking them

1. Copy `docs/showcase.md` into a vault and open it in Obsidian with this theme.
2. Switch to Reading view with `Ctrl+E`; the section numbers show there.
3. Capture the window with `Win+Shift+S` and save the capture in this folder.
4. Rebuild the listing image:

   ```powershell
   .\scripts\screenshot.ps1 -Source images/gallery-reading.png -Top 50
   ```

   The committed `screenshot.png` was instead cropped by hand to the note
   column, so the text stays legible at 512x288.
