# Blueprint

A theme for [Obsidian](https://obsidian.md) for people who love engineering, architecture and systems thinking. Your notes look like engineering drawings: blueprint navy, a thin cyan grid, technical monospace lettering, outlined callouts, numbered sections and tables drawn like schedules on a sheet.

Blueprint is free and always will be. If it has made your vault a nicer place to think, you can [buy me a coffee](https://buymeacoffee.com/kaveeshaonobsidian). It helps me keep this theme working as Obsidian changes, and make the next one.

<a href="https://www.buymeacoffee.com/kaveeshaonobsidian"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" width="217" height="60"></a>

![Blueprint](./images/gallery-reading.png)

![Blueprint in light mode](./images/gallery-light-reading.png)

<details>
<summary>More screenshots</summary>

**Lists, checklists and drafting callouts**

![Lists, checklists and drafting callouts](./images/gallery-lists.png)

**Graph view: the drawing sheet**

![Graph view: the drawing sheet](./images/gallery-graph.png)

</details>

## What it looks like

- **A drafting sheet.** Pale lines on blueprint navy, with a fine cyan grid and a heavier line every fifth cell.
- **Numbered sections.** Headings are numbered as you write them: `01 / SYSTEM ARCHITECTURE`, then `01.1 / INTERFACES`. See [Section numbering](#section-numbering).
- **Technical lettering.** Headings, labels, table headers and the tab bar use a monospace face in capitals. Body text stays in a readable sans.
- **Outlined callouts.** Callouts are boxes drawn on the sheet rather than filled panels, with a lettered title over a dashed rule.
- **Tables drawn like schedules.** Each table has a full grid of hairlines, a lettered header over a double rule, monospace figures and registration crosses at the corners.
- **A title block.** A note's properties are ruled into cells, like the title block in the corner of a drawing.
- **Drafting details.** Rules are dimension lines with arrows, bullets are outlined squares, and the open file is marked with a dashed selection outline.
- **Drafting callouts:** `[!spec]`, `[!dimension]`, `[!revision]`, `[!redline]`, `[!approved]`, `[!component]`, `[!flow]`.
- **Three dark sheets:** blueprint navy, classic cyanotype blue, and a near-black CAD workstation. Light mode is a whiteprint: blue ink on white stock.
- Styled throughout: file explorer, tabs, command palette, tags, search, graph view on the drafting grid, canvas and the empty tab. Covers Dataview, Tasks, Kanban and Calendar, with passes for mobile and print.

## Section numbering

The theme draws the numbers, so nothing is written into your files. Switch themes and the numbers go away.

By default the note's title is the drawing and its H2 headings are numbered sections:

```
01 / SYSTEM ARCHITECTURE        ## System architecture
01.1 / INTERFACES               ### Interfaces
01.1.1 / POWER BUS              #### Power bus
02 / DATA FLOW                  ## Data flow
```

If your notes use H1 for sections, switch to numbering from H1 in Style Settings. You can also turn numbering off there.

The numbers show in Reading view. They can also show while you edit, but that is off by default. The editor only draws the lines that are on screen, so in a long note the count could restart from the top of the window.

## Installing

**From Obsidian:** Settings → Appearance → Themes → Manage, search for *Blueprint*, then Install and use.

**By hand:** make a folder named `Blueprint` in your vault's `.obsidian/themes/`. Put `theme.css` and `manifest.json` from the [latest release](../../releases/latest) in it, then pick the theme under Settings → Appearance.

## Settings

Install the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin to tune the theme. You can:

- pick the dark sheet (blueprint, cyanotype or CAD)
- hide the grid or change its cell size
- number from H2 or H1, or turn numbering off
- show numbers while editing
- set everything in monospace
- turn off the title-block properties
- change the reading, interface and technical fonts

The theme works without the plugin and uses its defaults.

## Fonts

The theme bundles no fonts and fetches nothing. It uses the first of these that your system has:

- Technical lettering: **JetBrains Mono**, IBM Plex Mono, Cascadia Mono or Consolas
- Reading and interface: **IBM Plex Sans**, Inter, or your system's sans-serif

JetBrains Mono and IBM Plex Sans are free, and the theme looks best with them installed.

## Licence

[MIT](./LICENSE)
