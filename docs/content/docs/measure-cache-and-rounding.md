---
title: Measure, cache and rounding
description: Custom leaf measurement with compute_layout_with_measure, the 9-entry clock LayoutCache and mode-eviction tracking, cumulative viewport round_layout, and scrollable overflow.
group: Runtime
order: 70
---

Three runtime mechanisms keep BTaffy fast, accurate, and seamless across arbitrary UI hierarchies: custom leaf measurement, per-node caching, and cumulative pixel rounding.

## Custom leaf measurement

Use `TaffyTree<Ctx>` to attach arbitrary `std.Storable` state (such as shaped text runs or image aspect ratios) to leaf nodes via `new_leaf_with_context` or `set_node_context`.

Call `compute_layout_with_measure` with an inline second-class closure (Blood closures are passed inline rather than stored in structs):

```blood
tree.compute_layout_with_measure(root, btaffy.Size.max_content_avail()) {
    inputs, node_id, mut ctx, style, calc_pool =>
        btaffy.compute_leaf_layout(
            inputs,
            style,
            { h, basis => calc_pool.eval(h, basis) },
            { known, avail => measure_my_leaf(node_id, mut ctx, known, avail) },
        )
}?
```

`compute_leaf_layout` in `src/compute_common.blood` handles:

- Resolving padding, border, `box_sizing`, `min_size`, `max_size`, preferred `size`, and `aspect_ratio`
- Respecting `SizingMode.InherentSize` vs. `SizingMode.ContentSize`
- Reserving scrollbar gutters on `Overflow.Scroll` nodes
- Skipping the `measure_function` callback during `RunMode.ComputeSize` when both axes are already known

Inside the closure, `ctx` is temporarily taken from the node's slab slot (`std.mem.take`) and moved right back after the closure returns, so you can mutate per-node measurement counters or caches in place with zero `RefCell` and zero runtime borrow panics.

## `LayoutCache` (`src/cache.blood`)

Each node slot owns a `LayoutCache` containing:

- **1** `final_layout_entry: Option<FinalCacheEntry>` for `RunMode.PerformLayout`
- **9** `measure_entries: [Option<MeasureCacheEntry>; 9]` (`LAYOUT_CACHE_SIZE = 9`) for `RunMode.ComputeSize`
- A **clock (second-chance) eviction ring** tracked with `recently_used_entries: u16` and `next_measure_entry: u8`

### Compact `CacheKey`

`CacheKey.from_input(input)` packs:

- `kd_available_space: u64` — `known_dimensions` mixed with `available_space` (`-v` bits for definite `AvailableSpace`, `±INF` for `MinContent`/`MaxContent`)
- `parent_size: u64` — parent width/height bits, with the two sign bits encoding `RequestedAxis` (`Horizontal`, `Vertical`, `Both`)
- `known_dimensions_are_definite: Size<bool>`

When `RunMode.ComputeSize` hits a cached entry whose `RequestedAxis` covers the new request (`Both` or identical axis) and whose `x_axis_parent_size` matches, BTaffy returns the cached size immediately and sets the clock bit without re-entering the layout engine.

### `CacheMode` eviction tracking

`CacheMode` packs `SizingMode.InherentSize` and `vertical_margins_are_collapsible` (`start` / `end`) into 3 bits. When `LayoutCache.store` receives a result under a different `CacheMode`, it clears the old mode's entries and returns `true` if the cache was previously non-empty. `TaffyTree` sums these events in `tree.cache_mode_change_evictions` (readable via `tree.get_cache_mode_change_evictions()`), ensuring single-pass eviction invariants stay purely per-tree with zero global counters.

### Dirty propagation

Mutating a node's style, children, or context calls `tree.mark_dirty(node)`. It clears caches upward along `parent` links and stops as soon as it reaches an ancestor whose cache is already `.AlreadyEmpty`, keeping incremental edits proportional to the dirty path.

## Pixel rounding (`src/round.blood`)

By default `tree.use_rounding` is `true`, so `compute_layout` runs `round_layout(mut tree, root)` after `compute_root_layout`. Call `tree.disable_rounding()` (or `enable_rounding()`) to toggle it.

Rather than rounding each box's `location` and `size` independently (which creates 1px gaps or overlaps between adjacent boxes), `round_layout_inner` tracks cumulative `(cumulative_x, cumulative_y)` from the viewport origin:

- `location.x = f32_round(cum_x) - f32_round(parent_x)`
- `size.width = f32_round(cum_x + unrounded.size.width) - f32_round(cum_x)`
- Borders and padding are rounded relative to their cumulative outer edges
- `scrollable_overflow_rect` edges are rounded via `round_overflow_edge`, preserving `-0.0` sign bits for reversed scroll origins
- Out-of-flow nodes are skipped under their DOM parent and rounded under their containing block's `hoisted_children` list

## Scrollable overflow

`ScrollableOverflow` stores a `Rect<f32>` where the IEEE 754 sign bits of `raw.right` and `raw.bottom` encode whether the horizontal/vertical scroll origin is reversed (e.g., in RTL or `flex-wrap: wrap-reverse`), even when the overflow extent is `0.0`.

Always read edges through `.rect()`, `.left()`, `.right()`, `.top()`, `.bottom()`, or `.is_reversed()` rather than accessing `.raw` directly. On a `Layout`, call `layout.scroll_width()` and `layout.scroll_height()` to get the reachable scroll range magnitudes.

## Next

- [Architecture](./architecture.md) shows how `TaffyTree`, `CalcPool`, and `caps: []` fit together.
- [Testing](./testing.md) explains the caching, relayout, rounding, and overflow test suites.
