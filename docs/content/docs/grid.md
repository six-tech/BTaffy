---
title: Grid
description: CSS Grid layout in BTaffy — explicit and implicit tracks, repeat(N | auto-fill | auto-fit), named lines, grid-template-areas, dense auto-placement, and DetailedGridInfo.
group: Layout engines
order: 40
---

BTaffy's CSS Grid implementation spans seven focused modules:

| Module | Responsibility |
|---|---|
| `src/grid_types.blood` | `GridTrack`, `TrackSizeEstimateMode`, `CellOccupancyMatrix`, `TrackIntervals`, `NamedLineResolver`, `GridItem` |
| `src/grid_explicit.blood` | Explicit grid sizing and `auto-fill` / `auto-fit` repeat computation |
| `src/grid_implicit.blood` | Implicit grid size estimation |
| `src/grid_placement.blood` | Auto-placement (sparse and dense) and indefinite span resolution |
| `src/grid_track_sizing.blood` | Intrinsic, percentage, and `fr` track sizing algorithm |
| `src/grid_alignment.blood` | Track alignment and item alignment/positioning |
| `src/compute_grid.blood` | Entry point `compute_grid_layout` and `DetailedGridInfo` population |

## Track definitions and helpers

Build templates either through `style_parse.blood` (`parse_grid_template_tracks`, `parse_grid_auto_tracks`, `parse_grid_template_areas`) or with typed constructors from `src/style.blood` and `src/style_grid.blood`:

- `GridTemplateComponent`: `.length(px)`, `.percent(f)`, `.fr(n)`, `.flex(n)` (`minmax(0, nfr)`), `.auto()`, `.zero()`, `.min_content()`, `.max_content()`, `.fit_content(lp)`, `.minmax(min, max)`, `.single(tsf)`, `.Repeat(GridTemplateRepetition)`
- Repetition helpers: `repeat_count(n, move tracks)`, `repeat_auto_fit(move tracks)`, `repeat_auto_fill(move tracks)`, `repeat_tracks(count, move tracks)`, `evenly_sized_tracks(n)`
- Track sizing helpers: `minmax(min, max)`, `flex_track(n)`, `TrackSizingFunction.fr(n)`, `TrackSizingFunction.fit_content(lp)`
- Placement helpers: `grid_line(i)`, `grid_span(n)`, `line_grid_placement_from_index(i)`, `line_grid_placement_from_span(n)`, `GridPlacement.named_line(move name, idx)`, `GridPlacement.named_span(move name, count)`

```blood
let cols: Vec<btaffy.GridTemplateComponent> = [
    btaffy.repeat_auto_fill([
        btaffy.minmax(
            btaffy.MinTrackSizingFunction.length(180.0),
            btaffy.MaxTrackSizingFunction.fr(1.0),
        )
    ])
]
let grid = tree.new_with_children(
    btaffy.Style {
        display: .Grid
        grid_template_columns: move cols
        grid_auto_rows: [btaffy.TrackSizingFunction.length(120.0)]
        grid_auto_flow: .RowDense
        gap: btaffy.Size {
            width: btaffy.LengthPercentage.length(12.0)
            height: btaffy.LengthPercentage.length(12.0)
        }
        size: btaffy.Size {
            width: btaffy.Dimension.length(600.0)
            height: btaffy.DIM_AUTO
        }
    },
    card_ids,
)?
```

## Named lines and `grid-template-areas`

`GridTemplateAreas` stores named rectangular areas (`GridTemplateArea { name, row_start, row_end, column_start, column_end }`) alongside explicit `row_count` and `column_count`. `NamedLineResolver` resolves:

- Explicit bracketed line names on `grid_template_column_names` / `grid_template_row_names` and inside `GridTemplateRepetition.line_names`
- Implicit `<area-name>-start` and `<area-name>-end` lines derived from `grid_template_areas`
- Occurrence indexing (`GridPlacement.NamedLine { name, index }`, positive forwards or negative backwards)
- Named spans (`GridPlacement.NamedSpan { name, count }`)

Parse CSS grid template areas directly:

```blood
let areas = btaffy.parse_grid_template_areas("\"header header\" \"nav main\" \"footer footer\"")?
```

## Coordinates and occupancy

All grid placement math normalizes CSS 1-based line numbers into `OriginZeroLine` (where line `1` is `0`, clamped to `[-10_000, 10_000]`). `TrackCounts` stores `negative_implicit`, `explicit`, and `positive_implicit` counts for each axis.

To stay fast on large or sparse grids with huge explicit line indices, `CellOccupancyMatrix` uses interval lists (`TrackIntervals` / `OccupiedInterval`) instead of dense 2D cell arrays, supporting O(log/run) collision jumps (`line_area_collision_jump`, `occupied_track_jump`).

## Inspecting resolved tracks (`DetailedGridInfo`)

When `compute_grid_layout` finishes, it stores `DetailedLayoutInfo.Grid(Box<DetailedGridInfo>)` on the grid node:

| Member | Type / Purpose |
|---|---|
| `rows`, `columns` | `DetailedGridTracksInfo` (implicit/explicit counts, `positions: Vec<Line<f32>>`, `collapsed_tracks`, `line_names`) |
| `items` | `Vec<DetailedGridItemsInfo>` (1-indexed `row_start`, `row_end`, `column_start`, `column_end`) |
| `areas` | `Map<str, AreaLines>` |
| `grid_template_rows(zoom)` / `grid_template_columns(zoom)` | Serialized CSS resolved track list string (e.g. `"[start] 200px 584px [end]"`) |
| `item_grid_area(item_index)` | Returns `Option<(Point<f32>, Size<f32>)>` for item `item_index`'s cell box |
| `resolve_absolute_grid_area(...)` | Physical `Rect<f32>` for an out-of-flow box placed in the grid |

```blood
match tree.detailed_layout_info(grid) {
    .Grid(info) => {
        let cols_css = info.grid_template_columns(1.0)
        let rows_css = info.grid_template_rows(1.0)
        let first_area = info.item_grid_area(0)
    }
    _ => {}
}
```

## Verification

CSS Grid is verified by **2,400** XML fixtures in `tests/xml/grid/`, **56** `blockgrid` fixtures, **44** `gridflex` fixtures, **56** unit tests in `tests/grid_unit_tests.blood`, and hand-written suites for `detailed_grid_info` (14 tests) and `grid_percentage_rerun` (4 tests).

## Next

- [Grid Lanes](./grid-lanes.md) covers CSS Grid Level 3 Masonry layout.
- [Block, Float & OOF](./block-float-and-oof.md) covers positioning absolute items inside grid areas.
