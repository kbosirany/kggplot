# Changelog

## kggplot (development version)

## kggplot 0.5.0

This version adds a secondary y axis and fixes the shared legends of
[`kgg_grid()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_grid.md).

### New features

- Secondary y axis: `y2 = "column"` draws columns on a second axis on
  the right (title with `ylab2`, or `kgg_labs(y2 = )`)
  ([\#51](https://github.com/kbosirany/kggplot/issues/51)). The series
  of `y2` are mapped linearly onto the range of the primary series, and
  the axis on the right is the exact inverse of the map, the same in
  every layer and every panel. Lines on the right axis are dashed, and
  the axis takes the colour of its series when one colour identifies it.
  Works with the types `point`, `jitter`, `line`, `path`, `step` and
  `smooth`; bars and areas, `ymin`/`ymax` and a missing primary series
  are refused with a clear message.

### Changes in the grids

- [`kgg_grid()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_grid.md)
  draws one legend per legend title
  ([\#53](https://github.com/kbosirany/kggplot/issues/53)). Plots with
  the same title and only some levels in common now share one legend
  showing every level, instead of one legend each. Plots with different
  titles no longer mix their levels, colours or limits: to share a scale
  between columns with different names, give them the same legend title.

## kggplot 0.4.1

No change for users: maintenance of the continuous integration, which
now follows the minor and patch releases of kpkg.r
([\#41](https://github.com/kbosirany/kggplot/issues/41)), and of the
site configuration
([\#39](https://github.com/kbosirany/kggplot/issues/39)).

## kggplot 0.4.0

### Breaking changes

- The `"inrae"` theme and palette moved to the package kggplot.inrae
  (<https://forge.inrae.fr/kevin.orlando/kggplot.inrae>), which
  registers them when it is loaded: add
  [`library(kggplot.inrae)`](https://rdrr.io/r/base/library.html) to
  keep `theme = "inrae"`
  ([\#28](https://github.com/kbosirany/kggplot/issues/28)). kggplot no
  longer refers to any institution. The font options are renamed
  `kggplot.inrae.base_family` and `kggplot.inrae.title_family`.

### New features

- New plot type `tile` (`geom_tile()`): heatmaps, from a `fill` column
  and two numeric or categorical axes (use `type = "text"` with `label`
  to write the values on the tiles).

## kggplot 0.3.1

This version improves
[`kgg_grid()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_grid.md):
scales are now shared across the plots.

- [`kgg_grid()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_grid.md)
  gains `scales = "shared"` (default): a level has the same colour in
  every plot of the grid and continuous colour/fill scales share their
  limits, so the merged legend is accurate, as in a facet. Use
  `scales = "free"` for the previous behaviour.

## kggplot 0.3.0

This version adds grids: several plots composed in one figure.

- New
  [`kgg_grid()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_grid.md)
  composes kggplot, ggplot and nested lists of plots into a grid (via
  ‘patchwork’). The layout is as square as possible by default
  ([`kgg_grid_dims()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_grid_dims.md)),
  can be forced with `nrow`/`ncol` (checked: too-small grids are an
  error, empty rows or columns a warning), identical legends are merged
  into one (`legend = "collect"`), and titles, tags, widths and heights
  are supported.

## kggplot 0.2.0

This version draws maps (`sf` objects) and adds plot types and helpers
for bands, reference lines and forced axis limits.

- `sf` objects are supported: the geometry is kept
  ([`as_kdata.sf()`](https://kbosirany.github.io/kggplot/dev/reference/as_kdata.md))
  and the new plot type `sf` draws a map
  (`kggplot(sf, fill = "column")`), also with facets and discrete fills.

- New plot types: `ribbon` (band between `ymin` and `ymax`),
  `pointrange` and `errorbar` (black, not coloured by series), `hline`
  and `vline` (reference lines) and `blank` (trains the scales). `ymin`,
  `ymax`, `xintercept` and `yintercept` are new aesthetics; with several
  `y` columns, `ymin` and `ymax` are stacked with them (one column per
  `y`, or one shared column).

- New helpers
  [`kgg_hline()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_reference.md),
  [`kgg_vline()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_reference.md)
  and
  [`kgg_limits()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_reference.md):
  reference lines in every panel or in the panels of a data frame only,
  and forced axis limits for some panels with free scales
  ([\#7](https://github.com/kbosirany/kggplot/issues/7)).

- Layers with their own data now share the panels of a facet variable,
  in the same order, whatever the type (factor or character) of the
  column.

- `switch` in `facet_args` places the strips outside the axes.

- [`kgg_register_type()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_register_type.md)
  gains `series = "none"`, `free` and `intercept`; the defaults of a
  type (e.g. the black colour of `pointrange`) give way to an aesthetic
  the user maps.

- Fix: positional aesthetics are matched exactly (`x` no longer matches
  `xintercept`).

## kggplot 0.1.0

- First version, extracted from kplot (its ggplot2 part) and refactored.
- [`kggplot()`](https://kbosirany.github.io/kggplot/dev/reference/kggplot.md)
  draws a complete plot in one call: data reshaping (several `y` columns
  are stacked in long format), variables, plot type (guessed when
  omitted), titles, theme, palette, legend and facets. The result is a
  `kggplot` S3 object, turned into a `ggplot` when printed
  ([`as_ggplot()`](https://kbosirany.github.io/kggplot/dev/reference/as_ggplot.md)).
- Composition: `+` between two `kggplot` objects (shared colours and
  legend), `kggplot(p, data)`,
  [`kgg_add()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_modify.md),
  and ggplot2 components added with `+`. Modifiers:
  [`kgg_labs()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_modify.md),
  [`kgg_theme()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_modify.md),
  [`kgg_palette()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_modify.md),
  [`kgg_legend()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_modify.md),
  [`kgg_facet()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_modify.md),
  [`kgg_save()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_save.md).
- [`as_kdata()`](https://kbosirany.github.io/kggplot/dev/reference/as_kdata.md)
  (S3) converts the input: `data.frame`, `ts`, matrix, vector, named
  list.
- Extensible registries:
  [`kgg_register_type()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_register_type.md),
  [`kgg_register_theme()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_register_theme.md),
  [`kgg_register_palette()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_register_theme.md).
- Built-in `"inrae"` theme and palette following the INRAE graphic
  charter v4.2, with no dependency on InraeThemes; fonts can be set with
  `options(kggplot.base_family = )` and
  `options(kggplot.title_family = )`.
- [`get_color_palette()`](https://kbosirany.github.io/kggplot/dev/reference/get_color_palette.md)
  no longer has a `cfg` argument: palettes live in the kggplot registry.
- “Get started” vignette.
