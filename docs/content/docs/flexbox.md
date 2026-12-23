---
title: Flexbox
description: CSS Flexbox Level 1 and Level 2 line balancing (flex-wrap balance and balance-reverse, flex-line-count), RTL, baselines, safe/unsafe alignment, and scrollable overflow.
group: Layout engines
order: 30
---

`src/compute_flexbox.blood` implements the complete CSS Flexible Box Layout Level 1 specification along with CSS Flexbox Level 2 line balancing (`balance` and `balance-reverse`), `flex-line-count`, RTL handling, baseline alignment, safe/unsafe alignment overflow modifiers, and scrollable overflow tracking.

`Display.Flex` is the default display mode on `Style`.

## Supported properties

| Property | Type | Behavior |
|---|---|---|
| `flex_direction` | `FlexDirection` | `Row`, `Column`, `RowReverse`, `ColumnReverse`. |
| `flex_wrap` | `FlexWrap` | `NoWrap`, `Wrap`, `WrapReverse`, `Balance`, `BalanceReverse`. |
| `flex_line_count` | `u16` | Minimum line count for multi-line / balanced containers (default `1`). |
| `flex_basis` | `Dimension` | Initial main-axis size before growing or shrinking (supports `content` and `calc()`). |
| `flex_grow` / `flex_shrink` | `f32` | Free-space distribution factors (defaults: `0.0` / `1.0`). |
| `justify_content` | `AlignContent` | Main-axis distribution including `space-*` and `safe`/`unsafe` modifiers. |
| `align_items` / `align_self` | `AlignItems` | Cross-axis item alignment including `baseline`, `stretch`, and `safe`/`unsafe`. |
| `align_content` | `AlignContent` | Cross-axis multi-line distribution. |
| `gap` | `Size<LengthPercentage>` | `width` = column gap, `height` = row gap. |
| `direction` | `Direction` | `Ltr` or `Rtl` main-axis reversal for row containers and cross-axis reversal for column containers. |

## Line balancing (Flexbox Level 2)

Setting `flex_wrap` to `.Balance` or `.BalanceReverse` balances item widths (or heights for columns) across flex lines instead of greedily packing earlier lines full.

BTaffy also exports the balancing algorithm directly:

```blood
pub fn flex_balanced_line_item_counts(
    item_sizes: [f32],
    line_limit: f32,
    gap_between_items: f32,
    min_line_count: u64,
) -> Vec<u64>
```

The solver uses divide-and-conquer dynamic programming with a suffix greedy bound (`balance_suffix_greedy_line_counts` and `balance_fill_row`), keeping balancing fast even for long item lists while respecting `flex_line_count` as the lower bound on line count.

```blood
let tags = tree.new_with_children(
    btaffy.Style {
        display: .Flex
        flex_wrap: .Balance
        flex_line_count: 2
        gap: btaffy.Size {
            width: btaffy.LengthPercentage.length(8.0)
            height: btaffy.LengthPercentage.length(8.0)
        }
        size: btaffy.Size {
            width: btaffy.Dimension.length(320.0)
            height: btaffy.DIM_AUTO
        }
    },
    tag_ids,
)?
```

## Safe and unsafe alignment

When a flex item or set of flex lines overflows the container:

- **Default / `unsafe`** alignment preserves the geometric keyword (`center` overflows symmetrically on both sides; `end` overflows past the start edge).
- **`safe`** alignment falls back to `start` whenever free space is negative so leading content remains reachable by scrolling.

Use constants such as `btaffy.ALIGN_ITEMS_SAFE_CENTER`, `btaffy.ALIGN_CONTENT_SAFE_CENTER`, or `.with_safety(.Safe)` / `.with_safety(.Unsafe)`.

## Baselines, RTL, and scrollable overflow

- **Baselines**: `child_first_baseline` clamps scroll containers' baselines to `[0, height]` and synthesizes `height` when no intrinsic baseline exists. CSS `contain: layout` suppresses the baseline via `Contain.suppresses_baseline()`.
- **RTL**: `Direction.Rtl` reverses row flex item ordering and adjusts scroll-origin reversal sign bits stored in `ScrollableOverflow`.
- **Scrollable overflow**: `compute_scrollable_overflow_contribution` and `finalize_scrollable_overflow` in `src/compute_common.blood` aggregate overflow rects across flex items (and hoisted out-of-flow boxes). Use `layout.scroll_width()` / `layout.scroll_height()` to read reachable scroll extents.

## Verification

Flexbox is verified by **2,848** XML fixtures in `tests/xml/flex/`, **52** `blockflex` fixtures, **44** `gridflex` fixtures, plus hand-written suites covering `flex_line_count`, `baseline`, `safe_alignment`, `measure`, `scrollable_overflow`, and `scroll_size`.

## Next

- [Grid](./grid.md) covers CSS Grid track sizing and `DetailedGridInfo`.
- [Measure, cache and rounding](./measure-cache-and-rounding.md) explains how flex measurement interacts with `LayoutCache`.
