---
title: Grid Lanes
description: CSS Grid Level 3 Grid Lanes (Masonry) layout in BTaffy — shortest-track placement, fit-tolerance tie breaking, dense backfilling, intrinsic auto-repeat, RTL, and DetailedGridLanesInfo.
group: Layout engines
order: 50
---

`src/compute_grid_lanes.blood` ports Taffy v0.17.0's CSS Grid Level 3 **Grid Lanes** (Masonry) layout algorithm (`Display.GridLanes`). It shares the explicit track, named-line, and item sizing infrastructure from `src/grid_*.blood` and places items along the stacking axis into the lane(s) with the shortest running cursor.

## Axis direction (`GridLanesDirection`)

Control which axis defines the grid tracks via `style.grid_lanes_direction`:

- **`GridLanesDirection.Normal`** (default): column tracks (`.Inline`) unless `grid_template_columns` is empty and `grid_template_rows` is non-empty, in which case row tracks (`.Block`) are used.
- **`GridLanesDirection.Column`**: explicit grid tracks on the inline/column axis; items stack vertically.
- **`GridLanesDirection.Row`**: explicit grid tracks on the block/row axis; items stack horizontally.

## Shortest-track placement & `fit-tolerance`

During auto-placement, BTaffy tracks each lane's running end coordinate and any skipped `Opening` gaps left behind by multi-track spanning items.

`style.fit_tolerance` (`FitTolerance`, corresponding to CSS `item-tolerance`) defines how close a track's running cursor must be to the minimum cursor to count as a tie — preferring the earlier lane in reading order (or the first fitting track) rather than jumping back and forth over sub-pixel differences:

- `FIT_TOLERANCE_ZERO` / `FitTolerance.zero()` (default)
- `FitTolerance.length(px)`
- `FitTolerance.percent(f)`
- `FitTolerance.calc(handle)`
- `FitTolerance.infinite()`
- Or parse CSS strings via `parse_fit_tolerance(s, mut pool)`.

Dense packing (`GridAutoFlow.RowDense` / `ColumnDense`) backfills items into bounded `Opening` gaps created by earlier spanning items when they fit.

## Virtual span-group track sizing & auto-repeat

Before placing items into final lanes, Grid Lanes groups items by span and builds virtual track sizing contributions so intrinsic tracks (`auto`, `min-content`, `max-content`, `fit-content(...)`) and intrinsic `auto-fill` / `auto-fit` repeat counts compute accurately even when items have not yet been assigned to a single lane.

```blood
let cols: Vec<btaffy.GridTemplateComponent> = [
    btaffy.repeat_count(3, [btaffy.TrackSizingFunction.flex(1.0)])
]
let masonry = tree.new_with_children(
    btaffy.Style {
        display: .GridLanes
        grid_lanes_direction: .Column
        grid_template_columns: move cols
        fit_tolerance: btaffy.FitTolerance.length(8.0)
        gap: btaffy.Size {
            width: btaffy.LengthPercentage.length(12.0)
            height: btaffy.LengthPercentage.length(12.0)
        }
        size: btaffy.Size {
            width: btaffy.Dimension.length(624.0)
            height: btaffy.DIM_AUTO
        }
    },
    card_ids,
)?
```

## Inspecting lane geometry (`DetailedGridLanesInfo`)

After layout, `tree.detailed_layout_info(masonry)` contains `DetailedLayoutInfo.GridLanes(Box<DetailedGridLanesInfo>)`:

| Member | Purpose |
|---|---|
| `grid_axis: AbsoluteAxis` | Whether tracks run horizontally (`.Horizontal`) or vertically (`.Vertical`). |
| `tracks: DetailedGridTracksInfo` | Resolved track positions, implicit/explicit counts, collapsed tracks, and line names. |
| `items: Vec<DetailedGridLanesItemInfo>` | 1-indexed `start` and `end` lines per item in the grid axis. |
| `areas: Map<str, AreaLines>` | Named template area lines. |
| `grid_template_columns(zoom)` / `grid_template_rows(zoom)` | Returns the resolved track list string for the grid axis and `"none"` for the stacking axis. |
| `resolve_absolute_grid_area(...)` | Resolves an out-of-flow item's area along the grid axis and spans the padding box in the stacking axis. |

## Verification

Grid Lanes is verified by **476** XML fixtures in `tests/xml/grid_lanes/` and **8** dedicated unit tests in `tests/grid_lanes_unit_tests.blood`.

## Next

- [Block, Float & OOF](./block-float-and-oof.md) covers block formatting contexts, floats, containment, and out-of-flow hoisting.
- [Testing](./testing.md) lists every fixture category and how to filter by `grid_lanes`.
