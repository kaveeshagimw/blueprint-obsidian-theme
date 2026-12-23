# Changelog

All notable changes to Blueprint are recorded here. Versions follow
[semantic versioning](https://semver.org); each version is a git tag and a
GitHub release.

## 1.0.1

### Changed

- Table cells are always set in the monospace face. Cells holding a link or
  emphasis used to switch to the text face through `:has()`, which the
  community directory's linter flags as a performance risk.

## 1.0.0

First version.

- Dark scheme (blueprint) and light scheme (whiteprint), both derived from
  one palette; cyanotype and CAD sheets as dark variants.
- Section numbering drawn by CSS counters: `01 / SYSTEM ARCHITECTURE`,
  `01.1 / INTERFACES`. From H2 or H1, or off; optionally while editing.
- Drafting grid behind notes and the graph view.
- Title-block properties, outlined callouts, schedule-style tables,
  dimension-line rules, outlined bullets, dashed selection outlines.
- Drafting callouts: `spec`, `dimension`, `revision`, `redline`, `approved`,
  `component`, `flow`.
- Style Settings: sheet, grid, numbering, monospace everything, title block,
  fonts.
- The graph view as a drawing sheet: pencil-weight links, amber mark-up on
  hover, a sheet border and a title block. Style Settings: link weight,
  drawing title, and no border.
- Styling for Dataview, Tasks, Kanban and Calendar; mobile and print passes.
