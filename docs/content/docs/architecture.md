---
title: Architecture
description: "How BTaffy replaces Rc, RefCell, SlotMap, and raw pointers with a generational slab TaffyTree and CalcPool arena while staying zero-unsafe and caps: []."
group: Internals
order: 80
---

BTaffy is a direct architectural port of Taffy v0.17.0 designed for Blood's ownership model, explicit capabilities, and zero-`unsafe` discipline.

## Key design choices

| Upstream Taffy concept | BTaffy Blood design | Why |
|---|---|---|
| `SlotMap<DefaultKey, NodeData>` | Generational slab `Vec<NodeSlot<Ctx>>` + `free_list: Vec<u32>` inside `TaffyTree<Ctx>` | O(1) lookup, stale-handle safety via 32-bit generation packed into `NodeId`, zero extra dependencies. |
| Raw pointer `CompactLength` `calc()` payload | `CalcPool` (`Vec<CalcOp>`) + `CalcHandle` (`(index + 1) << 3`) | Zero raw pointers, zero `unsafe`, exact 64-bit `CompactLength` tag layout preserved. |
| `Rc` / `RefCell` interior mutability | Single-owner `TaffyTree<Ctx>` passed as `mut tree` | Deterministic ownership, zero reference-counting overhead, zero runtime borrow panics. |
| Global cache-eviction counter | Per-tree `cache_mode_change_evictions: u64` field | Zero globals, deterministic across parallel tests. |
| Borrowed `BlockContext` lifetimes | Owned `BlockContext` with O(1) `save_frame` / `enter_sub_context` / `restore_frame` | Clean recursion across block children with no lifetime annotations. |
| Trait-generic `LayoutPartialTree` / `TraverseTree` | Concrete `TaffyTree<Ctx: std.Storable>` methods | No associated types on traits, simpler monomorphization, zero indirection. |
| Host I/O / `std` | Library declared `caps: []` in `package.blood` | Pure computation; `std.sys.Fs` / `Stdio` are strictly confined to `test_caps`. |

## Tree memory model

```mermaid
flowchart TB
    nid["NodeId (u64): (generation &lt;&lt; 32) | slot_index"] --> check["check_node validates occupied + generation"]
    check --> slot["NodeSlot&lt;Ctx&gt;"]
    slot --> data["NodeData: style, unrounded_layout, final_layout, cache, hoisted_children, detailed_layout_info"]
    slot --> links["parent: Option&lt;NodeId&gt;, children: Vec&lt;NodeId&gt;"]
    slot --> ctx["context: Option&lt;Ctx&gt; (taken during measure)"]
    tree["TaffyTree&lt;Ctx&gt;"] --> pool["calc_pool: CalcPool (Vec&lt;CalcOp&gt;)"]
    tree --> slots["slots: Vec&lt;NodeSlot&lt;Ctx&gt;&gt;"]
    tree --> evict["cache_mode_change_evictions: u64"]
```

### Generational `NodeId`

Every live slot starts at `generation = 1`. When `tree.remove(node)` frees a slot:

1. It detaches the node from its parent and clears its children's `parent` links.
2. It marks `occupied = false`, increments `generation` (wrapping `0` back to `1`), drops `context`, and clears `children`.
3. It pushes the slot index onto `free_list`.

Any old `NodeId` still held by the caller carries the previous generation and fails `check_node` with `TaffyError.InvalidInputNode`.

## `CompactLength` bit layout

`CompactLength` preserves Taffy v0.17.0's exact 64-bit representation:

- Bit `0` (`COMPACT_NON_POINTER_BIT`): `0` for `calc()` / `fit-content(calc())` handles; `1` for inline values and keywords.
- Bit `1` (`COMPACT_KEYWORD_BIT`): distinguishes keywords and `fit-content(calc())` from plain length/percentage/`calc()`.
- Bit `2` (`COMPACT_PERCENTAGE_BIT`): marks any value that depends on a percentage basis (including `calc()`).
- Bit `3` (`COMPACT_SIZING_KEYWORD_BIT`): marks CSS sizing keywords (`min-content`, `max-content`, `fit-content`, `stretch`).
- Upper 32 bits: `f32` IEEE 754 bits for lengths, percentages, `fr`, and `fit-content(<px|%>)`.
- When bit `0` is `0`: bits `3..64` hold `(pool_index + 1) << 3`, which is guaranteed non-zero and 8-byte aligned without touching memory addresses.

## Pure library module map (24 files in `src/`)

| Layer | Files |
|---|---|
| Core math & utils | `geometry.blood`, `util.blood` |
| Styles & CSS parser | `style_compact.blood`, `style_types.blood`, `style_grid.blood`, `style.blood`, `style_parse.blood` |
| Tree, cache & rounding | `tree_types.blood`, `cache.blood`, `tree.blood`, `round.blood` |
| Shared & positioning | `compute_common.blood`, `compute_oof.blood` |
| Block & Float | `compute_block.blood`, `compute_float.blood` |
| Flexbox | `compute_flexbox.blood` |
| Grid | `grid_types.blood`, `grid_explicit.blood`, `grid_implicit.blood`, `grid_placement.blood`, `grid_track_sizing.blood`, `grid_alignment.blood`, `compute_grid.blood` |
| Grid Lanes | `compute_grid_lanes.blood` |

All 24 files belong to `namespace btaffy` and compile as a single pure batch with `caps: []` and zero `unsafe` blocks.

## Next

- [Testing](./testing.md) covers how all 343 test targets and 7,360 XML fixtures validate the architecture.
- [Releasing](./releasing.md) documents tagging and publishing.
