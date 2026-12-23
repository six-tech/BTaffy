---
title: BTaffy
description: Pure-Blood port of Taffy v0.17.0 implementing CSS Flexbox, Grid, Grid Lanes, Block, Float, out-of-flow positioning, calc(), caching, and pixel rounding with zero unsafe and zero host capabilities.
eyebrow: CSS layout for Blood
headline: Flexbox, Grid, Block and Flow — in pure Blood.
lede: >-
  BTaffy is a complete port of Taffy v0.17.0 in namespace btaffy. It computes CSS Flexbox Level 1
  and Level 2 balancing, Grid, Grid Lanes (Masonry), Block, Float, and out-of-flow positioning with
  zero unsafe code, zero host capabilities, and 100% pass parity across all 7,360 upstream XML
  layout fixtures.
install: |-
  blood pkg add github:six-tech/BTaffy@v0.17.0
facts:
  - { label: Upstream parity, value: "Taffy v0.17.0" }
  - { label: Capabilities, value: "caps: [] (pure)" }
  - { label: Unsafe code, value: "0 unsafe blocks" }
  - { label: Test targets, value: "343 (7,360 XML fixtures)" }
  - { label: Ownership, value: "Generational slab, zero Rc" }
  - { label: Namespace, value: "btaffy" }
heroTitle: main.blood
heroLang: blood
heroCode: |
  namespace demo

  pub fn example() -> btaffy.Layout fails { btaffy.TaffyError } {
      let tree: btaffy.TaffyTree<()> = btaffy.TaffyTree.new()

      let child = tree.new_leaf(btaffy.Style {
          size: btaffy.Size {
              width: btaffy.Dimension.percent(0.5)
              height: btaffy.DIM_AUTO
          }
      })

      let root = tree.new_with_children(
          btaffy.Style {
              display: .Flex
              size: btaffy.Size.from_lengths(200.0, 100.0)
              justify_content: btaffy.ALIGN_CONTENT_CENTER
          },
          [child],
      )?

      tree.compute_layout(root, btaffy.Size.max_content_avail())?
      tree.layout(child)?
  }
features:
  - title: CSS Flexbox + Level 2 balancing
    text: Full Flexbox Level 1 plus flex-wrap balance / balance-reverse, flex-line-count, RTL, baselines, safe/unsafe alignment, and scrollable overflow.
    link: ./docs/flexbox.md
  - title: CSS Grid with DetailedGridInfo
    text: Explicit and implicit tracks, repeat(N | auto-fill | auto-fit), named lines, grid-template-areas, dense auto-placement, and resolved track lists.
    link: ./docs/grid.md
  - title: CSS Grid Lanes (Masonry)
    text: Shortest-track placement, fit-tolerance tie breaking, dense backfilling, virtual span-group track sizing, RTL, and DetailedGridLanesInfo.
    link: ./docs/grid-lanes.md
  - title: Block, Float & out-of-flow
    text: Margin collapsing, display flow-root, float/clear, CSS contain, position absolute/fixed/relative/static/sticky, and containing-block hoisting.
    link: ./docs/block-float-and-oof.md
  - title: Measure, LayoutCache & rounding
    text: Inline leaf measure closures, 9-entry clock cache with mode-eviction tracking, cumulative viewport pixel rounding, and scrollable overflow.
    link: ./docs/measure-cache-and-rounding.md
  - title: Zero Rc, zero unsafe, pure caps
    text: "A generational slab TaffyTree and CalcPool arena replace reference counting and raw pointers, keeping library code strictly caps: []."
    link: ./docs/architecture.md
next:
  - { title: Get started, text: "Install btaffy, build a tree, compute layout, and inspect results.", link: ./docs/getting-started.md }
  - { title: Styles and sizing, text: "Configure Style, CompactLength, CalcPool, and CSS value parsing.", link: ./docs/styles-and-sizing.md }
  - { title: Architecture, text: "How generational slabs and CalcPool eliminate unsafe and Rc.", link: ./docs/architecture.md }
  - { title: Testing, text: "Run all 343 test targets and 7,360 Taffy XML layout fixtures.", link: ./docs/testing.md }
---

## Build a tree and compute layout

Create a `TaffyTree<Ctx>`, attach leaf and container nodes with `Style` structs, run `compute_layout`, and read back rounded or unrounded `Layout` values.

```blood
let tree: btaffy.TaffyTree<()> = btaffy.TaffyTree.new()

let sidebar = tree.new_leaf(btaffy.Style {
    size: btaffy.Size.from_lengths(240.0, 600.0)
})
let main = tree.new_leaf(btaffy.Style {
    flex_grow: 1.0
})
let root = tree.new_with_children(
    btaffy.Style {
        display: .Flex
        size: btaffy.Size.from_lengths(1024.0, 600.0)
    },
    [sidebar, main],
)?

tree.compute_layout(root, btaffy.Size.max_content_avail())?
let main_layout = tree.layout(main)?
```

[Get started](./docs/getting-started.md) walks through installation, error handling with `TaffyError`, and debugging trees with `print_tree_to_str`.

## Custom leaf measurement and `calc()`

Attach per-node context `Ctx` (for text runs, images, or widgets) and pass an inline measure closure to `compute_layout_with_measure`. The tree owns a `CalcPool` that evaluates `calc()`, `min()`, `max()`, `clamp()`, and `fit-content()` with zero raw pointers.

```blood
let calc_w = tree.add_calc_linear(-24.0, 0.5)
let card = tree.new_leaf_with_context(
    btaffy.Style {
        size: btaffy.Size {
            width: btaffy.Dimension.calc(calc_w)
            height: btaffy.DIM_AUTO
        }
    },
    my_text_metrics,
)

tree.compute_layout_with_measure(root, btaffy.Size.max_content_avail()) {
    inputs, node_id, mut ctx, style, calc_pool =>
        btaffy.compute_leaf_layout(
            inputs,
            style,
            { h, basis => calc_pool.eval(h, basis) },
            { known, avail => measure_leaf(node_id, mut ctx, known, avail) },
        )
}?
```

[Measure, cache and rounding](./docs/measure-cache-and-rounding.md) explains how `LayoutCache` avoids redundant measurements and how `round_layout` prevents sub-pixel seams.

## CSS Grid with resolved track inspection

Define tracks using `GridTemplateComponent`, `repeat_auto_fill`, `minmax`, and `GridTemplateAreas`. After `compute_layout`, inspect `tree.detailed_layout_info(grid)` to read exact resolved track positions and serialized CSS track lists.

```blood
let cols: Vec<btaffy.GridTemplateComponent> = [
    btaffy.GridTemplateComponent.length(200.0)
    btaffy.GridTemplateComponent.flex(1.0)
]
let grid = tree.new_with_children(
    btaffy.Style {
        display: .Grid
        grid_template_columns: move cols
        gap: btaffy.Size {
            width: btaffy.LengthPercentage.length(16.0)
            height: btaffy.LP_ZERO
        }
        size: btaffy.Size.from_lengths(800.0, 400.0)
    },
    [nav, content],
)?
tree.compute_layout(grid, btaffy.Size.max_content_avail())?
```

[Grid](./docs/grid.md) covers `OriginZeroLine` coordinates, named lines, `grid-template-areas`, and `DetailedGridInfo`.

## Parse CSS values directly into styles

`src/style_parse.blood` parses CSS strings for every layout property, including `calc()`, `fit-content()`, `repeat()`, bracketed line names, and `grid-template-areas`, failing with `CssParseError` on invalid input.

```blood
let pool = btaffy.CalcPool.new()
let dim = btaffy.parse_dimension("calc(50% - 12px)", mut pool)?
let wrap = btaffy.parse_flex_wrap("balance")?
let align = btaffy.parse_align_items("safe center")?
let tracks = btaffy.parse_grid_template_tracks("200px repeat(2, 1fr)", mut pool)?
```

[Styles and sizing](./docs/styles-and-sizing.md) documents the full type and parser surface.
