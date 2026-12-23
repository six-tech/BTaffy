---
title: Testing
description: Complete breakdown of BTaffy's 343 test targets, 7,360 Taffy v0.17.0 XML fixtures, dev and release verification commands, and CI on Linux and macOS.
group: Project
order: 90
---

BTaffy is verified against the full [Taffy v0.17.0](https://github.com/DioxusLabs/taffy/tree/v0.17.0) test suite without skipping fixtures or widening tolerances beyond Taffy's own `0.1` pixel tolerance.

## Suite breakdown (343 test targets)

| Suite | File(s) | Test targets | Coverage |
|---|---|---|---|
| **XML layout suite** | `tests/xml_suite_tests.blood` (`tests/xml_runner.blood`, `tests/xml_parser.blood`, `tests/test_measure.blood`) | 10 | All **7,360** Taffy v0.17.0 XML fixtures across 10 categories. |
| **XML parser unit tests** | `tests/xml_parser_tests.blood` | 11 | Declarations, entities, ZWSP, CRLF normalization, CDATA, BOM, malformed rejection, and parsing all 7,360 fixtures. |
| **Unit tests** | `tests/style_tests.blood` (31), `tests/style_parse_tests.blood` (11), `tests/tree_tests.blood` (29), `tests/grid_unit_tests.blood` (56), `tests/grid_lanes_unit_tests.blood` (8) | 135 | Geometry, compact lengths, CSS parser, `TaffyTree`, cache, rounding, OOF, Grid, and Grid Lanes. |
| **Hand-written: core** | `tests/hw_core_tests.blood` | 48 | 11 upstream suites: `absolute_replaced` (3), `adversarial_styles` (7), `border_and_padding` (4), `compressible_replaced` (6), `initial_containing_block` (5), `min_max_overrides` (3), `negative_available_space` (3), `position` (2), `root_constraints` (4), `rounding` (1), `safe_alignment` (10). |
| **Hand-written: cache, OOF & measure** | `tests/hw_cache_oof_measure_tests.blood` | 86 | 7 upstream suites: `caching` (9), `measure` (19), `oof_hoisting` (13), `relayout` (12), `scrollable_overflow` (17), `scroll_size` (10), `fit_content_calc` (6). |
| **Hand-written: engines** | `tests/hw_engines_tests.blood` | 53 | 8 upstream suites: `baseline` (6), `block_margin` (1), `block_replaced` (9), `detailed_grid_info` (14), `flex_line_count` (5), `floats` (12), `grid_percentage_rerun` (4), `serde` (2). |
| **Total** | **13 `.blood` files** | **343** | **All 7,360 XML fixtures + 26 hand-written suites + 135 unit tests** |

## XML fixture categories (7,360 files)

| Category | Fixtures |
|---|---|
| `flex` | 2,848 |
| `grid` | 2,400 |
| `block` | 1,156 |
| `grid_lanes` | 476 |
| `float` | 236 |
| `leaf` | 60 |
| `blockgrid` | 56 |
| `blockflex` | 52 |
| `gridflex` | 44 |
| `contain` | 32 |
| **Total** | **7,360** |

The XML test runner reads fixtures from disk inside `provide { std.sys.SystemFs, std.sys.SystemStdio }`, keeping filesystem capabilities strictly inside `test_caps: [.Fs, .Env, .Stdio]` in `package.blood`.

## Running tests locally

```sh
# Type-check and lint the library and tests (must report 0 errors / 0 findings)
blood check
blood lint

# Run unit, hand-written, and XML parser suites in dev mode
blood test --all-reaching \
  tests/style_tests.blood \
  tests/style_parse_tests.blood \
  tests/tree_tests.blood \
  tests/grid_unit_tests.blood \
  tests/grid_lanes_unit_tests.blood \
  tests/hw_core_tests.blood \
  tests/hw_cache_oof_measure_tests.blood \
  tests/hw_engines_tests.blood \
  tests/xml_parser_tests.blood

# Run the full suite (all 343 targets / 7,360 XML fixtures) in release mode
blood test --release --all-reaching

# Filter to a single XML category
blood test --release -k "xml: flex" tests/xml_suite_tests.blood
blood test --release -k "xml: grid" tests/xml_suite_tests.blood
blood test --release -k "xml: block" tests/xml_suite_tests.blood
blood test --release -k "xml: grid_lanes" tests/xml_suite_tests.blood
```

:::tip Isolated build stores
When running multiple `blood` invocations in parallel, pass `--db .blood/worker-<name>` so processes never contend on `.blood/store`.
:::

## Continuous integration

`.github/workflows/ci.yml` runs on every push to `master`/`main` and every pull request across both **`ubuntu-24.04`** and **`macos-15`** using Blood `0.0.19`:

1. `blood check` and `blood lint`
2. Dev-mode verification of unit, hand-written, and XML parser suites (`--all-reaching`)
3. Release-mode verification of all **343** targets and **7,360** XML fixtures (`blood test --release --all-reaching`)

## Next

- [Releasing](./releasing.md) explains version tags and GitHub Releases.
