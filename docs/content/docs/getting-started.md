---
title: Get started
description: Install BTaffy in Blood, create a TaffyTree, add nodes, compute layout, handle TaffyError, and inspect computed Layout results.
group: Start
order: 10
---

BTaffy is a pure-Blood (`caps: []`, zero `unsafe`) port of Taffy v0.17.0. Everything in the library lives under `namespace btaffy`, so you reference types as `btaffy.TaffyTree`, `btaffy.Style`, `btaffy.Layout`, and so on.

## Install

Add `btaffy` using the Blood CLI:

```sh
blood pkg add github:six-tech/BTaffy@v0.17.0
```

Or declare it in your `package.blood`:

```blood
Dep {
    name: "btaffy"
    source: .Git { url: "https://github.com/six-tech/BTaffy", tag: "v0.17.0" }
}
```

For local multi-repo development, point at a sibling checkout:

```blood
Dep {
    name: "btaffy"
    source: .Path { path: "../BTaffy" }
}
```

BTaffy declares `caps: []` in `package.blood`. It performs no filesystem, environment, clock, or I/O calls anywhere in `src/`.

## Create a tree and compute layout

`TaffyTree<Ctx: std.Storable>` owns every node, style, child list, layout cache, `CalcPool`, and optional per-node context. When you do not need custom leaf context, parameterize it with `()`.

```blood
namespace demo

pub fn two_column() -> (btaffy.Layout, btaffy.Layout) fails { btaffy.TaffyError } {
    let tree: btaffy.TaffyTree<()> = btaffy.TaffyTree.new()

    let nav = tree.new_leaf(btaffy.Style {
        size: btaffy.Size.from_lengths(180.0, 400.0)
    })

    let body = tree.new_leaf(btaffy.Style {
        flex_grow: 1.0
        size: btaffy.Size {
            width: btaffy.DIM_AUTO
            height: btaffy.Dimension.length(400.0)
        }
    })

    let root = tree.new_with_children(
        btaffy.Style {
            display: .Flex
            size: btaffy.Size.from_lengths(800.0, 400.0)
            gap: btaffy.Size {
                width: btaffy.LengthPercentage.length(16.0)
                height: btaffy.LP_ZERO
            }
        },
        [nav, body],
    )?

    tree.compute_layout(root, btaffy.Size.max_content_avail())?

    (tree.layout(nav)?, tree.layout(body)?)
}
```

`btaffy.Style` defines default values for every field, so struct literals only need the properties you override. The defaults match Taffy v0.17.0:

- `display`: `Display.Flex`
- `box_sizing`: `BoxSizing.BorderBox`
- `direction`: `Direction.Ltr`
- `position`: `Position.Static`
- `flex_direction`: `FlexDirection.Row`, `flex_wrap`: `FlexWrap.NoWrap`, `flex_grow`: `0.0`, `flex_shrink`: `1.0`, `flex_line_count`: `1`
- `size`: `auto` on both axes; `min_size` / `max_size`: `auto`; `margin`: `0`; `padding` / `border` / `gap`: `0`

## Managing nodes and children

All mutating tree operations validate generational `NodeId` handles and mark modified nodes (and their ancestors) dirty automatically:

| Method | Purpose |
|---|---|
| `TaffyTree.new()` / `with_capacity(n)` | Create an empty tree (default capacity `16`). |
| `new_leaf(move style)` | Add an unattached leaf node. |
| `new_leaf_with_context(move style, move ctx)` | Add a leaf node with per-node context `Ctx`. |
| `new_with_children(move style, children)` | Create a parent node and reparent `[NodeId]` under it. |
| `add_child(parent, child)` | Append `child` to `parent`. |
| `insert_child_at_index(parent, idx, child)` | Insert `child` at `idx`. |
| `set_children(parent, children)` | Replace `parent`'s child list, detaching previous children. |
| `replace_child_at_index(parent, idx, new_child)` | Swap a single child and return the removed `NodeId`. |
| `remove_child(parent, child)` / `remove_child_at_index` | Detach a child without removing it from the tree. |
| `remove_children_range(parent, start, end)` | Detach a half-open range `[start, end)`. |
| `remove(node)` | Free a node slot, bump its generation, and detach parent/children. |
| `set_style(node, move style)` | Replace `node`'s style and invalidate its cache path. |
| `set_node_context(node, move ctx)` | Replace or clear a node's context and mark it dirty. |
| `clear()` | Drop all nodes, free-list entries, and contexts. |

:::tip Generational safety
`NodeId` packs a 32-bit generation counter in its upper bits and a 32-bit slot index in its lower bits. Calling `tree.layout(stale)` or `tree.set_style(stale, ...)` after `tree.remove(stale)` fails cleanly with `TaffyError.InvalidInputNode(stale)` even if the slot has already been reused.
:::

## Reading computed layouts

After `tree.compute_layout(root, available_space)?` succeeds:

- `tree.layout(node)?` returns `Layout` — rounded when `tree.use_rounding` is `true` (default), or unrounded if you called `tree.disable_rounding()`.
- `tree.unrounded_layout(node)` returns the exact floating-point result before pixel rounding.
- `tree.detailed_layout_info(node)` returns a `view DetailedLayoutInfo` (`.Grid`, `.GridLanes`, or `.None`).
- `tree.print_tree_to_str(root)` formats an ASCII debug tree showing display labels, positions, sizes, overflow, borders, padding, and `NodeId` values.

A `Layout` holds:

| Field / Helper | Meaning |
|---|---|
| `order: u32` | Painting order assigned by the layout engine. |
| `location: Point<f32>` | Offset relative to parent's border box. |
| `size: Size<f32>` | Outer border-box size (`width`, `height`). |
| `border`, `padding`, `margin: Rect<f32>` | Resolved side widths. |
| `scrollbar_size: Size<f32>` | Space reserved for `Overflow.Scroll` scrollbars. |
| `scrollable_overflow_rect: ScrollableOverflow` | Packed overflow rect and scroll-origin reversal sign bits. |
| `content_box_width()` / `content_box_height()` / `content_box_size()` | Inner content-box dimensions. |
| `content_box_x()` / `content_box_y()` | Content-box origin relative to parent's border box. |
| `scroll_width()` / `scroll_height()` | Reachable horizontal and vertical scroll range magnitudes. |

## Errors (`TaffyError`)

Checked tree methods declare `fails { TaffyError }`. `TaffyError` is a `@derive(Copy, Eq)` enum with four variants:

- `ChildIndexOutOfBounds { parent, child_index, child_count }`
- `InvalidParentNode(NodeId)`
- `InvalidChildNode(NodeId)`
- `InvalidInputNode(NodeId)`

Call `err.to_str()` for a human-readable diagnostic message.

## Data flow

```mermaid
flowchart TB
    style["Style + CalcPool"] --> tree["TaffyTree&lt;Ctx&gt;"]
    avail["Size&lt;AvailableSpace&gt;"] --> compute["compute_layout / compute_layout_with_measure"]
    tree --> compute
    compute --> cache["LayoutCache (9-entry clock)"]
    compute --> engines["Flexbox / Grid / Grid Lanes / Block / Float / OOF"]
    engines --> round["round_layout (when use_rounding is true)"]
    round --> out["Layout + DetailedLayoutInfo"]
```

## Next

- [Styles and sizing](./styles-and-sizing.md) covers `Dimension`, `CompactLength`, `CalcPool`, `AvailableSpace`, and CSS parsing.
- [Flexbox](./flexbox.md), [Grid](./grid.md), [Grid Lanes](./grid-lanes.md), and [Block, Float & OOF](./block-float-and-oof.md) describe each layout engine.
