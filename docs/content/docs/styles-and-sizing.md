---
title: Styles and sizing
description: Complete guide to Style, geometry primitives, CompactLength, Dimension, LengthPercentage, CalcPool, AvailableSpace, alignment types, and CSS value parsing.
group: Guides
order: 20
---

BTaffy mirrors Taffy v0.17.0's compact style representation across five modules: `src/geometry.blood`, `src/style_compact.blood`, `src/style_types.blood`, `src/style_grid.blood`, and `src/style.blood`, plus string parsing in `src/style_parse.blood`.

## Geometry primitives

All geometric containers are `@derive(Copy, Eq)` value structs with explicit arithmetic helpers (Blood does not overload operators on structs):

| Type | Fields | Common constructors & helpers |
|---|---|---|
| `Point<T>` | `x`, `y` | `Point.zero()`, `POINT_ZERO`, `POINT_NONE`, `.add()`, `.sub()`, `.mul()`, `.map()`, `.transpose()`, `.get(AbstractAxis)`, `.get_abs(AbsoluteAxis)`, `.main(dir)`, `.cross(dir)` |
| `Size<T>` | `width`, `height` | `Size.zero()`, `Size.from_lengths(w, h)`, `Size.from_percent(w, h)`, `Size.auto_dim()`, `Size.max_content_avail()`, `Size.min_content_avail()`, `.add()`, `.sub()`, `.mul()`, `.transpose()`, `.maybe_apply_aspect_ratio()` |
| `Rect<T>` | `left`, `right`, `top`, `bottom` | `Rect.zero()`, `Rect.new(l, r, t, b)`, `Rect.length_lp(v)`, `Rect.length_lpa(v)`, `Rect.auto_lpa()`, `.add()`, `.sub()`, `.union()`, `.sum_axes()`, `.horizontal_axis_sum()`, `.vertical_axis_sum()` |
| `Line<T>` | `start`, `end` | `LINE_TRUE`, `LINE_FALSE`, `LINE_ZERO_F32`, `.map()`, `.sum()` |
| `AbsoluteAxis` | `Horizontal`, `Vertical` | `.other_axis()`, `.as_abstract_naive()` |
| `AbstractAxis` | `Inline`, `Block` | `.other()`, `.as_abs_naive()` |
| `InBothAbsAxis<T>` | `horizontal`, `vertical` | `.get(axis)`, `.set(axis, move val)`, `.map()` |
| `FloatInsets` | `left`, `right` | `FLOAT_INSETS_ZERO`, `.sum()`, `.max()`, `.add()` |
| `MinMax<Min, Max>` | `min`, `max` | Pairs minimum and maximum values. |

## Compact length types

Just like Taffy v0.17.0, every CSS length value is encoded in a single 64-bit tagged integer (`CompactLength`), with typed wrappers restricting which tags are valid per property:

- **`LengthPercentage`** — length in px, percentage in `[0.0, 1.0]`, or `calc()`. Used for `padding`, `border`, `gap`, and `FitTolerance`. Constant: `LP_ZERO`.
- **`LengthPercentageAuto`** — length, percentage, `auto`, or `calc()`. Used for `margin`, `inset`, `min_size`, and `max_size`. Constants: `LPA_ZERO`, `LPA_AUTO`.
- **`Dimension`** — length, percentage, `auto`, `min-content`, `max-content`, `fit-content`, `fit-content(<px|%|calc>)`, `stretch`, `content`, or `calc()`. Used for `size` and `flex_basis`. Constants: `DIM_ZERO`, `DIM_AUTO`, `DIM_MIN_CONTENT`, `DIM_MAX_CONTENT`, `DIM_FIT_CONTENT`, `DIM_STRETCH`, `DIM_CONTENT`.

Use `.expand()` on any wrapper to pattern-match on `ExpandedLengthPercentage`, `ExpandedLengthPercentageAuto`, or `ExpandedDimension`.

:::note Percentage scale
Numeric constructors take percentages normalized to `[0.0, 1.0]` (`Dimension.percent(0.5)` means `50%`). CSS string parsers convert CSS percentages automatically (`parse_dimension("50%", mut pool)` yields `0.5`).
:::

### Serialized encoding

`CompactLength.serialized()` and `CompactLength.from_serialized(u64)` match Taffy's `rotate_left(32)` / `rotate_right(32)` wire representation, keeping the bit tags identical to upstream Taffy v0.17.0.

## `CalcPool` and `CalcHandle`

Instead of storing raw pointers to heap-allocated `calc()` nodes, BTaffy stores `CalcOp` expressions inside a `CalcPool` owned by `TaffyTree`. A `CalcHandle` encodes `(index + 1) << 3`, guaranteeing it is always non-zero and has its low 3 bits clear for tagging inside `CompactLength`.

Supported `CalcOp` variants:

- `Px(f32)` — absolute pixel length
- `Percent(f32)` — fraction multiplied by percentage basis
- `Linear { px: f32, pct: f32 }` — fast path for `pct * basis + px`
- `Number(f32)` — unitless scalar for `*` and `/`
- `Add { lhs, rhs }`, `Sub { lhs, rhs }`, `Mul { lhs, rhs }`, `Div { lhs, rhs }` (division by zero returns `0.0`)
- `Min { lhs, rhs }`, `Max { lhs, rhs }`
- `Clamp { lo, val, hi }` (`max(lo, min(val, hi))`)
- `Neg(u32)`

```blood
let tree: btaffy.TaffyTree<()> = btaffy.TaffyTree.new()

// Fast path: 50% - 12px
let half_minus_12 = tree.add_calc_linear(-12.0, 0.5)

// General expression: clamp(100px, 40%, 320px)
let lo = tree.calc_pool.push_op(.Px(100.0))
let mid = tree.calc_pool.push_op(.Percent(0.4))
let hi = tree.calc_pool.push_op(.Px(320.0))
let clamped = tree.add_calc_op(.Clamp { lo, val: mid, hi })

let style = btaffy.Style {
    size: btaffy.Size {
        width: btaffy.Dimension.calc(half_minus_12)
        height: btaffy.Dimension.calc(clamped)
    }
}
```

You can also pass `mut tree.calc_pool` directly into `parse_dimension`, `parse_length_percentage`, `parse_length_percentage_auto`, `parse_fit_tolerance`, `parse_calc`, or grid track parsers.

## `AvailableSpace`

`compute_layout` takes `Size<AvailableSpace>`, where each axis is one of:

- `AvailableSpace.Definite(f32)` — exact pixel constraint
- `AvailableSpace.MinContent` — shrink-wrap to minimum intrinsic size
- `AvailableSpace.MaxContent` — expand up to maximum intrinsic size

Helpers include `Size.max_content_avail()`, `Size.min_content_avail()`, `AvailableSpace.from_option(opt)`, `is_definite()`, `into_option()`, `compute_free_space(used)`, and `is_roughly_equal(other)`.

## Display, box sizing, direction, and alignment

`src/style_types.blood` defines all core layout enums and flags:

- `Display`: `Block`, `FlowRoot`, `Flex`, `Grid`, `GridLanes`, `None`
- `Direction`: `Ltr`, `Rtl`
- `WritingMode`: `HorizontalTb`, `VerticalRl`, `VerticalLr`
- `BoxSizing`: `BorderBox` (default), `ContentBox`
- `Overflow`: `Visible`, `Clip`, `Hidden`, `Scroll`
- `Position`: `Static`, `Relative`, `Absolute`, `Fixed`, `Sticky`
- `Float`: `Left`, `Right`, `None`
- `Clear`: `Left`, `Right`, `Both`, `None`
- `Contain`: bitflag struct with `CONTAIN_NONE`, `CONTAIN_LAYOUT`, `CONTAIN_PAINT`, `CONTAIN_CONTENT`, `CONTAIN_SIZE`, `CONTAIN_INLINE_SIZE`, `CONTAIN_STYLE`
- `TextAlign`: `Auto`, `LegacyLeft`, `LegacyRight`, `LegacyCenter`
- `FlexDirection`: `Row`, `Column`, `RowReverse`, `ColumnReverse`
- `FlexWrap`: `NoWrap`, `Wrap`, `WrapReverse`, `Balance`, `BalanceReverse`

### Alignment with `safe` / `unsafe` modifiers

Taffy v0.17.0 splits alignment into a keyword and an `AlignmentSafety` modifier (`Default`, `Unsafe`, `Safe`):

- **`AlignItems`** (used for `align_items`, `align_self`, `justify_items`, `justify_self`): `AlignItemsKeyword` (`Normal`, `Start`, `End`, `FlexStart`, `FlexEnd`, `SelfStart`, `SelfEnd`, `Center`, `Baseline`, `Stretch`) plus `safety`. Constants include `ALIGN_ITEMS_NORMAL`, `ALIGN_ITEMS_CENTER`, `ALIGN_ITEMS_STRETCH`, `ALIGN_ITEMS_BASELINE`, `ALIGN_ITEMS_SAFE_CENTER`, `ALIGN_ITEMS_SAFE_START`, `ALIGN_ITEMS_SAFE_END`, and `.with_safety(.Unsafe)`.
- **`AlignContent`** (used for `align_content`, `justify_content`): `AlignContentKeyword` (`Normal`, `Start`, `End`, `FlexStart`, `FlexEnd`, `Center`, `Stretch`, `SpaceBetween`, `SpaceEvenly`, `SpaceAround`) plus `safety`. Constants include `ALIGN_CONTENT_NORMAL`, `ALIGN_CONTENT_CENTER`, `ALIGN_CONTENT_SPACE_BETWEEN`, `ALIGN_CONTENT_SPACE_AROUND`, `ALIGN_CONTENT_SPACE_EVENLY`, `ALIGN_CONTENT_SAFE_CENTER`, and `.with_safety(.Unsafe)`.

## CSS value parsers (`src/style_parse.blood`)

Every CSS property has a dedicated parser returning its typed value or failing with `CssParseError`:

| Category | Functions |
|---|---|
| Primitives | `parse_f32`, `parse_u16`, `parse_bool`, `parse_aspect_ratio` |
| Layout enums | `parse_display`, `parse_direction`, `parse_writing_mode`, `parse_box_sizing`, `parse_overflow`, `parse_position`, `parse_float`, `parse_clear`, `parse_text_align`, `parse_flex_direction`, `parse_flex_wrap`, `parse_contain` |
| Alignment | `parse_align_items`, `parse_align_self`, `parse_align_content` |
| Sizing & `calc()` | `parse_available_space`, `parse_calc`, `parse_length_percentage`, `parse_length_percentage_no_calc`, `parse_length_percentage_auto`, `parse_dimension` |
| Grid & Grid Lanes | `parse_grid_auto_flow`, `parse_grid_lanes_direction`, `parse_fit_tolerance`, `parse_grid_placement`, `parse_repetition_count`, `parse_min_track_sizing_function`, `parse_max_track_sizing_function`, `parse_track_sizing_function`, `parse_grid_template_component`, `parse_grid_template_tracks`, `parse_grid_auto_tracks`, `parse_grid_template_areas` |

Parsing is case-insensitive for ASCII keywords and supports `safe`/`unsafe` alignment combinations, rejecting invalid pairs such as `safe stretch`, `safe baseline`, `safe space-between`, `safe normal`, and `unsafe auto`.

## Next

- [Flexbox](./flexbox.md) covers Flexbox Level 1 and Level 2 line balancing.
- [Grid](./grid.md) covers track sizing functions, named lines, and areas.
