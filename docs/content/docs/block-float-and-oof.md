---
title: Block, Float and out-of-flow
description: Block formatting contexts, vertical margin collapsing, display flow-root, float and clear, CSS contain, position modes, and out-of-flow containing-block hoisting.
group: Layout engines
order: 60
---

Block, float, containment, and out-of-flow positioning live in `src/compute_block.blood`, `src/compute_float.blood`, and `src/compute_oof.blood`.

## Block formatting contexts and margin collapsing

`Display.Block` lays out children vertically and collapses adjacent vertical margins using `CollapsibleMarginSet` (`positive` and `negative` components resolved as `positive + negative`).

`Display.FlowRoot` (`display: flow-root`) uses the same block algorithm but passes a fresh `BlockContext` (`.None` from the parent) so it establishes an independent block formatting context (BFC): margins do not collapse across its boundary, and floats stay contained inside it.

### `BlockContext` frame stack

Because Blood passes ownership explicitly without borrow lifetimes across recursion, `BlockContext` owns the shared `BlockFormattingContext` directly and uses O(1) frame snapshots (`save_frame()`, `enter_sub_context(y_offset, insets)`, `restore_frame(frame)`) when descending into child blocks.

## Float and clear (`src/compute_float.blood`)

Children of a block container support `float: left | right | none` (`Float`) and `clear: left | right | both | none` (`Clear`).

| Type / Function | Purpose |
|---|---|
| `FloatContext` | Tracks left and right `PlacedFloatedBox` lists and band `FloatSegment`s across the BFC. |
| `place_floated_box` | Finds the highest valid slot satisfying `FLOAT_FIT_TOLERANCE` (`0.001`) without overlapping opposing floats. |
| `find_content_slot` / `find_bfc_slot` | Places normal-flow line/content boxes and BFC roots beside active floats. |
| `cleared_threshold(clear)` | Returns the Y coordinate below preceding left, right, or both floats. |
| `FloatIntrinsicWidthCalculator` | Computes min/max intrinsic widths of floated siblings for shrink-wrapping containers. |

## CSS `contain`

`Contain` is a bitflag struct covering layout-affecting containment values:

| Constant | Effect |
|---|---|
| `CONTAIN_NONE` | No containment (default). |
| `CONTAIN_LAYOUT` | Independent formatting context, suppresses baseline, contains scrollable overflow. |
| `CONTAIN_PAINT` | Independent formatting context, contains scrollable overflow. |
| `CONTAIN_CONTENT` | Union of `CONTAIN_LAYOUT` and `CONTAIN_PAINT`. |
| `CONTAIN_SIZE` / `CONTAIN_INLINE_SIZE` | Sizes container independently of its descendants (both axes or inline axis only). |
| `CONTAIN_STYLE` | Parsed and preserved in `Contain` bitflags. |

Use `Contain.contains`, `Contain.intersects`, `Contain.union`, `establishes_independent_formatting_context()`, `suppresses_baseline()`, and `contains_scrollable_overflow()`.

## Positioning and out-of-flow hoisting (`src/compute_oof.blood`)

`Position` supports all five CSS positioning modes:

| Mode | In flow? | `inset` applied? | Establishes containing block for `absolute`? |
|---|---|---|---|
| `Position.Static` (default) | Yes | No | No |
| `Position.Relative` | Yes | Yes (offset after flow) | Yes |
| `Position.Sticky` | Yes | No (normal flow position) | Yes |
| `Position.Absolute` | No | Yes (vs. containing block) | Yes |
| `Position.Fixed` | No | Yes (vs. root / fixed CB) | Yes |

### Containing-block hoisting

When a child has `position: absolute` or `position: fixed` (and `display != .None`), it is **not** laid out as part of its parent's normal flow. Instead:

1. Its parent records an `OofCandidate` containing its `NodeId`, paint `order`, `Position`, and `Point<AxisStaticPosition>` (alignment edge, safety flag, and static-position area).
2. As `LayoutOutput` bubbles up the tree, `oof_candidates` are translated by each ancestor's offset until reaching an ancestor whose `ContainingBlockClaims` matches (`Style.is_containing_block()` claims `absolute` when `position.is_positioned()`; root claims `fixed`).
3. That containing block calls `compute_oof_layout` (or `compute_oof_layout_for_area` / `perform_oof_layout`) during `RunMode.PerformLayout`, resolves the inset-modified containing block (IMCB) via `OofAxis`, sizes and positions the box, and records it in `node`'s `hoisted_children` list.
4. `round_layout` skips out-of-flow nodes under their DOM parent and rounds them under their containing block's `hoisted_children` list so their cumulative viewport offset matches the coordinate frame they were positioned in.

In CSS Grid and Grid Lanes containers, `DetailedGridInfo.resolve_absolute_grid_area` and `DetailedGridLanesInfo.resolve_absolute_grid_area` resolve the item's `grid_row` / `grid_column` against the explicit/implicit tracks before applying `inset`.

## Verification

Block, float, containment, and OOF are verified by **1,156** `block`, **236** `float`, **32** `contain`, **52** `blockflex`, and **56** `blockgrid` XML fixtures, plus hand-written suites covering `oof_hoisting` (13 tests), `floats` (12), `block_replaced` (9), `absolute_replaced` (3), `block_margin` (1), `position` (2), and `initial_containing_block` (5).

## Next

- [Measure, cache and rounding](./measure-cache-and-rounding.md) explains how `hoisted_children` and `ScrollableOverflow` are rounded.
- [Architecture](./architecture.md) covers why `TaffyTree` stores `hoisted_children` per slot with zero `Rc`.
