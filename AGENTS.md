# BTaffy — Agent Rules & Architecture

BTaffy is a full port of [Taffy v0.17.0](https://github.com/DioxusLabs/taffy/tree/v0.17.0) (CSS Flexbox, Grid, Grid Lanes, Block, Float, Out-of-Flow, Calc, Caching, Rounding, Detailed Layout Info) to Blood.

## Mandatory Blood Skill Rule

**ALWAYS load and follow the Blood skill before writing, editing, or debugging ANY `.blood` or `package.blood` file:**
- Read `C:\Users\dinko\.gemini\config\skills\blood\SKILL.md` (or `C:\Users\dinko\.agents\skills\blood\SKILL.md`)
- Consult `references\language.md`, `errors.md`, and `traps.md` when hitting syntax, ownership, or diagnostic questions.
- Use the native Windows `blood` CLI (`$env:PATH = "$env:LOCALAPPDATA\Programs\Blood\bin;$env:PATH"`):
  - `blood guide <topic>` (`std`, `language`, `ownership`, `effects`, `packages`, `traps`)
  - `blood map --sig src/` / `blood show --docs <sym>`
  - Inner loop: `blood --db .blood/worker-<name> test -k '<pat>' <file>` (use isolated `--db` per parallel worker; default `.blood/store` for final verification)
  - Finish gate: `blood check` and `blood lint` must pass with **0 errors** and **0 failing tests**.

## Blood Language Rules (Never Violate)

- **Visibility:** Always write explicit `pub` on exported items/fields and `priv` on internal items/fields. Never leave new definitions bare.
- **Idiomatic Blood (from `SKILL.md`):**
  - `let i: u64 = 0; i += 1` (never `let mut`).
  - `@derive(Copy, Eq)` on plain value structs/enums (never `copy struct`).
  - `f(mut x)` / `f(move x)` explicit at call sites (dot-call `mut` is automatic).
  - Trailing `needs { ... } fails { ... }` AFTER `-> ReturnType`.
  - `.Some(x)`, `.None`, `.Ok(x)`, `.Err(e)` (never `Option.Some { value: x }`).
  - `//` and `///` comments ONLY (`/* */` is a syntax error).
  - No `as` casts — use `.to_f32()`, `.to_u64()`, `.to_i64()`, `.to_usize()` / `.to_u32()`, etc.
  - No `unsafe` anywhere in `.blood`.
  - No operator overloading on structs — use `.add()`, `.sub()`, `.mul()`, etc. on `Size`/`Point`/`Rect`/`Line`.
  - No associated types on traits — use concrete `TaffyTree` / slab types or `service` seams.
  - Second-class closures only (pass inline as call args, never store in locals/fields).
  - Omit trailing `;` unless separating two statements on one line.
  - In `tests/`, use `provide { std.sys.Host }` (or narrow `std.sys.Fs`) when reading XML fixtures from disk.
  - Use `std.mem.take` / `std.mem.replace` / `Vec.replace` / `Vec.take` instead of moving out of index places.
  - Keep pure layout code `caps: []` (zero host effects in `src/`); keep `std.sys.Fs` / `Stdio` confined to `tests/`.

## Architecture & Module Map (`namespace btaffy`)

All library modules live in `src/` under `namespace btaffy` (or sub-namespaces where appropriate; prefer `namespace btaffy` so sibling files share types cleanly without excessive path prefixes):

- `src/geometry.blood` — `Point<T>`, `Size<T>`, `Rect<T>`, `Line<T>`, `AbsoluteAxis`, `AbstractAxis`, `InBothAbsAxis`, `FloatInsets`, `MinMax<Min, Max>`
- `src/util.blood` — float helpers (`f32_min`, `f32_max`, `f32_abs`, `f32_round`, `f32_floor`, `f32_ceil`, `maybe_min/max/add/sub/clamp`), `resolve` helpers (`MaybeResolve`, `ResolveOrZero`), `FrontBackVecBuilder<T>`
- `src/style_compact.blood` — `CalcHandle`, `CalcOp`, `CalcPool` (full `calc()` support), `CompactLength`, `Dimension`, `LengthPercentage`, `LengthPercentageAuto`, `AvailableSpace`
- `src/style_types.blood` — `Display`, `BoxGenerationMode`, `Direction`, `WritingMode`, `BoxSizing`, `Overflow`, `Position`, `ContainingBlockClaims`, `Float`, `FloatDirection`, `Clear`, `Contain`, `AlignItems`/`AlignContent` (with `AlignItemsKeyword`, `AlignContentKeyword`, `AlignmentSafety`; also used for `align_self`/`justify_items`/`justify_self`/`justify_content`), `TextAlign`, `FlexDirection`, `FlexWrap` (incl. `Balance`/`BalanceReverse`)
- `src/style_grid.blood` — `GridLine`, `GridAutoFlow`, `GridLanesDirection`, `FitTolerance`, `NonNamedGridPlacement`, `GridPlacement`, `MinTrackSizingFunction`, `MaxTrackSizingFunction`, `TrackSizingFunction`, `RepetitionCount`, `GridTemplateRepetition`, `GridTemplateComponent`, `GridTemplateArea`, `GridTemplateAreas`, `NamedGridLine`, `GridTemplateTracks`, `GridAutoTracks`
- `src/style.blood` — `Style`, `Style.default()`, core/grid/OOF helper predicates & `style_helpers` constructors
- `src/style_parse.blood` — CSS value parsers (`CssParseError`, lengths, `%`, `calc()`, `fit-content()`, `repeat()`, `minmax()`, line names, grid areas, flex/align/overflow/contain/float/clear/direction/writing-mode)
- `src/tree_types.blood` — `NodeId`, `TaffyError`, `Layout`, `ScrollableOverflow`, `RunMode`, `SizingMode`, `RequestedAxis`, `CollapsibleMarginSet`, `LayoutInput`, `LayoutOutput`, `Baselines`, `OofCandidate(s)`, `OriginZeroLine`, `TrackCounts`, `OriginZeroGridPlacement`, `AreaLines`, `GridLineNames`, `DetailedLayoutInfo`, `DetailedGridInfo`, `DetailedGridLanesInfo`, `BlockContext`
- `src/cache.blood` — `LayoutCache` (9-entry clock Taffy cache + cache-mode-eviction tracking)
- `src/tree.blood` — generic `TaffyTree<Ctx: std.Storable>` (`calc_pool`, `use_rounding`, `cache_mode_change_evictions`), `compute_layout`, `compute_layout_with_measure`, `print_tree_to_str`, dirty marking
- `src/round.blood` — `round_layout` (cumulative viewport rounding + hoisted OOF children + scrollable overflow rounding)
- `src/compute_common.blood` — `compute_leaf_layout`, `compute_root_layout`, `compute_cached_layout`, `compute_hidden_layout`, alignment, scrollable overflow, sizing keywords
- `src/compute_oof.blood` — out-of-flow (`position: absolute | fixed`) layout & containing-block hoisting
- `src/compute_flexbox.blood` — full CSS Flexbox + `flexbox_balance`
- `src/compute_block.blood` — full CSS Block layout + margin collapsing
- `src/compute_float.blood` — full CSS Float & Clear layout (`FloatContext`)
- `src/grid_types.blood` — Grid internal types (`GridTrack`, `TrackSizeEstimateMode`, `CellOccupancyMatrix`, `NamedLineResolver`, `GridItem`; reuses `OriginZeroLine`/`TrackCounts`/`OriginZeroGridPlacement` from `src/tree_types.blood`)
- `src/grid_explicit.blood`, `src/grid_implicit.blood`, `src/grid_placement.blood`, `src/grid_track_sizing.blood`, `src/grid_alignment.blood`, `src/compute_grid.blood` — full CSS Grid layout + `DetailedGridInfo`
- `src/compute_grid_lanes.blood` — full CSS Grid Lanes (Masonry) layout + `DetailedGridLanesInfo`

## Verification Standard

- Upstream reference: [Taffy v0.17.0](https://github.com/DioxusLabs/taffy/tree/v0.17.0)
- Every single one of the **7,360 XML fixtures** (`tests/xml/`), all **26 hand-written test suites**, and all **144 unit tests** must be ported and pass 100% under `blood test`.
- Never weaken assertions, widen tolerances beyond Taffy's own `0.1` tolerance, or skip failing fixtures to fake green.

## Releases (BloodyRelease)

`BloodyRelease` is in effect for releases, configured by `bloody-release.toml` (single package `btaffy` with `vX.Y.Z` tags; existing `.github/workflows/release.yml` publishes GitHub Releases, so `git_release_enable = false`).

- **Use Conventional Commits** (`feat:`, `fix:`, `perf:`, `feat!:`). **Do not manually bump `package.blood` versions, edit `CHANGELOG.md` release headers, or push `v*.*.*` tags by hand** — let `bloody-release` drive them.
- **Install CLI:** download `bloody-release-{linux-x86_64,macos-arm64,windows-x86_64.exe}` from https://github.com/six-tech/BloodyRelease/releases/latest (or build from `../BloodyRelease` via `blood build --opt 3 pkg/bloody_cli -o target/bloody-release`).
- **Standard commands (run from repo root):**
  - Preview next bump & tags: `bloody-release update --manifest-path package.blood --dry-run -o json`
  - Apply version bump & `CHANGELOG.md`: `bloody-release update --manifest-path package.blood`
  - Open/update Release PR: `bloody-release release-pr --manifest-path package.blood --git-token "$GIT_TOKEN"`
  - Preview/create release tag (`verify_check`, `verify_lint`, `verify_test` enabled): `bloody-release release --manifest-path package.blood --dry-run` (drop `--dry-run` and pass `--git-token "$GIT_TOKEN"` to tag & push)
  - Explicit version override: `bloody-release set-version <version> --manifest-path package.blood`
  - Note: a tag pushed with default `GITHUB_TOKEN` will not trigger downstream `.github/workflows/release.yml`; use a PAT or GitHub App token when automating CI tag pushes.
