# BTaffy by Six

[![CI](https://github.com/six-tech/Six.BTaffy/actions/workflows/ci.yml/badge.svg)](https://github.com/six-tech/Six.BTaffy/actions/workflows/ci.yml)
[![Docs](https://img.shields.io/badge/docs-six--tech.github.io%2FBTaffy-141414)](https://six-tech.github.io/BTaffy/)

A complete, 100% pure-Blood port of [Taffy v0.17.0](https://github.com/DioxusLabs/taffy/tree/v0.17.0) — CSS layout algorithms implemented with zero `unsafe`, zero host capabilities (`caps: []`), and full parity across Taffy's entire test suite. Read the [documentation](https://six-tech.github.io/BTaffy/) for guides, layout engine notes, and architecture details.

## Supported CSS Layout Engines & Features

| Engine / Feature | Module(s) | Capabilities |
|---|---|---|
| **CSS Flexbox** | `src/compute_flexbox.blood` | Full Flexbox Level 1 + Level 2 `flex-wrap: balance` / `balance-reverse` (divide-and-conquer DP), `flex-line-count`, RTL, baselines, safe/unsafe alignment, and scrollable overflow. |
| **CSS Grid** | `src/compute_grid.blood`, `src/grid_*.blood` | Explicit/implicit tracks, `repeat(N \| auto-fill \| auto-fit, ...)`, named lines & `grid-template-areas`, dense/sparse auto-placement, intrinsic & flexible track sizing, baseline alignment, RTL, and `DetailedGridInfo` resolved track lists. |
| **CSS Grid Lanes / Masonry** | `src/compute_grid_lanes.blood` | Shortest-track placement, `fit-tolerance` tie-breaking, dense packing, virtual span-group track sizing, intrinsic auto-repeat, RTL, and `DetailedGridLanesInfo`. |
| **CSS Block & Float** | `src/compute_block.blood`, `src/compute_float.blood` | Block formatting contexts, vertical margin collapsing, `display: flow-root`, `float: left \| right`, `clear: left \| right \| both`, and CSS `contain` (`size`, `inline-size`, `layout`, `style`, `paint`, `content`). |
| **Out-of-Flow Positioning** | `src/compute_oof.blood` | `position: absolute \| fixed \| relative \| static \| sticky`, containing-block hoisting across ancestors, static-position alignment, and grid/grid-lanes absolute area resolution. |
| **Sizing, `calc()`, Caching & Rounding** | `src/style_compact.blood`, `src/cache.blood`, `src/round.blood`, `src/style_parse.blood` | `CompactLength` with `CalcPool` (`calc()`, `min()`, `max()`, `clamp()`, `fit-content()`), 9-entry clock `LayoutCache` with cache-mode eviction tracking, cumulative viewport `round_layout`, scrollable overflow calculation, and CSS attribute parsing. |

## Quickstart (`namespace btaffy`)

Add `btaffy` via the Blood CLI (once tagged) or directly in your `package.blood`:

```sh
blood pkg add github:six-tech/Six.BTaffy@v0.17.0
```

Or in `package.blood` (`Dep { name: "btaffy", source: .Path { path: "../BTaffy" } }` or `.Git { url: "https://github.com/six-tech/Six.BTaffy", tag: "v0.17.0" }`):

```blood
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
            size: btaffy.Size {
                width: btaffy.Dimension.length(200.0)
                height: btaffy.Dimension.length(100.0)
            }
            justify_content: btaffy.ALIGN_CONTENT_CENTER
        },
        [child],
    )?

    tree.compute_layout(root, btaffy.Size.max_content_avail())?
    tree.layout(child)?
}
```

### Custom Leaf Measurement & `calc()`

Use `TaffyTree<MyCtx>` with `compute_layout_with_measure` for text or custom leaf sizing, and `tree.calc_pool` (via `parse_dimension` / `CalcPool.push*`) for `calc()` expressions:

```blood
tree.compute_layout_with_measure(root, btaffy.Size.max_content_avail()) {
    inputs, node_id, mut ctx, style, calc_pool =>
        btaffy.compute_leaf_layout(
            inputs,
            style,
            { h, basis => calc_pool.eval(h, basis) },
            { known, avail => my_measure(node_id, mut ctx, known, avail) },
        )
}?
```

## Module Layout

### Library (`src/`, 24 files, `caps: []`)

| File | Responsibility |
|---|---|
| `src/geometry.blood` | `Point<T>`, `Size<T>`, `Rect<T>`, `Line<T>`, `AbsoluteAxis`, `AbstractAxis`, `InBothAbsAxis`, `FloatInsets`, `MinMax` |
| `src/util.blood` | IEEE/CSS float helpers (`f32_min/max/round/...`), `MaybeMath`, `MaybeResolve`, `ResolveOrZero`, `FrontBackVecBuilder` |
| `src/style_compact.blood` | `CompactLength`, `Dimension`, `LengthPercentage`, `LengthPercentageAuto`, `AvailableSpace`, `CalcHandle`, `CalcOp`, `CalcPool` |
| `src/style_types.blood` | `Display`, `Direction`, `WritingMode`, `BoxSizing`, `Overflow`, `Position`, `Float`, `Clear`, `Contain`, `AlignItems`, `AlignContent`, `TextAlign`, `FlexDirection`, `FlexWrap` |
| `src/style_grid.blood` | `GridLine`, `GridAutoFlow`, `GridLanesDirection`, `FitTolerance`, `GridPlacement`, track sizing functions, `RepetitionCount`, `GridTemplateComponent`, `GridTemplateArea(s)`, `GridTemplateTracks`, `GridAutoTracks` |
| `src/style.blood` | `Style` struct, defaults, layout/grid/OOF helper predicates, and `style_helpers` constructors |
| `src/style_parse.blood` | CSS value parsers for all style properties, `calc()`, `fit-content()`, `repeat()`, line names, and grid template areas |
| `src/tree_types.blood` | `NodeId`, `TaffyError`, `Layout`, `ScrollableOverflow`, `LayoutInput`, `LayoutOutput`, `Baselines`, `OofCandidate(s)`, `DetailedLayoutInfo`, `DetailedGridInfo`, `DetailedGridLanesInfo`, `BlockContext` |
| `src/cache.blood` | 9-entry clock `LayoutCache` + cache-mode-eviction tracking |
| `src/tree.blood` | Generational `TaffyTree<Ctx: std.Storable>`, CRUD, dirty marking, `compute_layout(_with_measure)`, `print_tree_to_str` |
| `src/round.blood` | Cumulative viewport `round_layout` (with hoisted OOF children & scrollable overflow rounding) |
| `src/compute_common.blood` | `compute_leaf_layout`, `compute_root_layout`, `compute_cached_layout`, `compute_hidden_layout`, alignment, scrollable overflow, sizing keywords |
| `src/compute_oof.blood` | Out-of-flow (`position: absolute | fixed`) layout and containing-block hoisting |
| `src/compute_flexbox.blood` | CSS Flexbox + `flexbox_balance` |
| `src/compute_block.blood` | CSS Block layout + margin collapsing |
| `src/compute_float.blood` | CSS Float & Clear placement (`FloatContext`) |
| `src/grid_types.blood` | `GridTrack`, `TrackSizeEstimateMode`, `CellOccupancyMatrix`, `NamedLineResolver`, `GridItem` |
| `src/grid_explicit.blood` | Explicit grid track sizing & `auto-fill`/`auto-fit` repeat computation |
| `src/grid_implicit.blood` | Implicit grid size estimation |
| `src/grid_placement.blood` | Grid item auto-placement & indefinite span resolution |
| `src/grid_track_sizing.blood` | CSS Grid intrinsic & flexible track sizing algorithm |
| `src/grid_alignment.blood` | Grid track alignment & item alignment/positioning |
| `src/compute_grid.blood` | CSS Grid entry point (`compute_grid_layout`) & `DetailedGridInfo` population |
| `src/compute_grid_lanes.blood` | CSS Grid Lanes (Masonry) engine (`compute_grid_lanes_layout`) & `DetailedGridLanesInfo` population |

### Tests (`tests/`, 13 files + 7,360 XML fixtures)

| Suite | Files | Coverage |
|---|---|---|
| **XML Fixture Runner & Suite** | `tests/xml_parser.blood`, `tests/test_measure.blood`, `tests/xml_runner.blood`, `tests/xml_parser_tests.blood`, `tests/xml_suite_tests.blood` | All **7,360** Taffy v0.17.0 XML fixtures across `leaf`, `contain`, `flex`, `block`, `float`, `blockflex`, `grid`, `blockgrid`, `gridflex`, and `grid_lanes`. |
| **Hand-Written Test Suites** | `tests/hw_core_tests.blood`, `tests/hw_cache_oof_measure_tests.blood`, `tests/hw_engines_tests.blood` | All **26** upstream hand-written test files (`187` tests). |
| **Unit Test Suites** | `tests/style_tests.blood`, `tests/style_parse_tests.blood`, `tests/tree_tests.blood`, `tests/grid_unit_tests.blood`, `tests/grid_lanes_unit_tests.blood` | Geometry, styles, CSS parser, `TaffyTree`, cache, rounding, OOF, Grid, and Grid Lanes unit tests (`135` tests). |

## Verification Commands

```powershell
# Type-check & lint the entire package (library + tests)
blood check
blood lint

# Run all unit tests, hand-written suites, and all 7,360 XML fixtures (release mode recommended for XML suites)
blood test --release

# Run a specific XML fixture category
blood test --release -k "xml: flex" tests/xml_suite_tests.blood
blood test --release -k "xml: grid" tests/xml_suite_tests.blood
blood test --release -k "xml: block" tests/xml_suite_tests.blood
blood test --release -k "xml: grid_lanes" tests/xml_suite_tests.blood

# Run unit & hand-written suites in dev mode
blood test tests/style_tests.blood tests/style_parse_tests.blood tests/tree_tests.blood tests/grid_unit_tests.blood tests/grid_lanes_unit_tests.blood tests/hw_core_tests.blood tests/hw_cache_oof_measure_tests.blood tests/hw_engines_tests.blood tests/xml_parser_tests.blood
```
