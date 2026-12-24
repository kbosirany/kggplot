# kggplot: project context

## Goal

Draw a complete ggplot2 graphic (reshaping, mappings, geometry, labels,
theme, palette, legend, facets) with one short call, and compose plots with
`+`. Plot types, themes and palettes live in registries that other packages
extend (`kgg_register_type()`, `kgg_register_theme()`,
`kgg_register_palette()`).

Test of an addition: does it shorten the call that draws or composes a
plot? Otherwise, use what ggplot2 already offers. Something that belongs
to one institution or one project registers itself from its own package.

Quality attributes, in order (inferred on 2026-12-16, **to validate**):
ease of use in one call, light maintenance, few dependencies, stability for
the code that calls kggplot.

## Related repositories

- `kbosirany/kpkg.r`: writes the CI (`Dockerfile`, `.github/workflows/`,
  template version in their header). Update it with its templates, not by
  hand.
- `kevin.orlando/kggplot.inrae` (forge INRAE): the INRAE theme and
  palette, registered with `kgg_register_theme()` when it is loaded. It
  depends on kggplot, never the reverse: a change of the registries reaches
  it.
- `kbosirany/kquarto.r`, `kevin.orlando/kquarto.r.inrae`: the same split
  between a neutral core and an INRAE layer, for reports.

## Decisions in force

- 2026-12-24 (#51): `y2` draws a secondary axis, because ggplot2 needs
  `sec_axis()` and a transform written by hand. Two scales are easy to
  misread, so the right axis takes the colour of its series when one colour
  identifies it, and the documentation warns the reader. Rejected: `y2`
  without safeguard; no `y2` (two plots in `kgg_grid()` stay the advice to
  compare variables).
- 2026-12-24 (#53): in `kgg_grid()`, plots share a colour or fill scale and
  one legend when their legend title is the same, because the title is what
  the reader sees. Lines and points of one variable keep separate legends:
  their symbols differ.
- 2026-12-16 (#28, replaces the built-in `"inrae"` theme of 2026-10-03):
  kggplot refers to no institution, like kquarto.r. The INRAE theme and
  palette are in `kggplot.inrae`, so the charter can grow (fonts, logo)
  with its own dependencies. Done while kggplot is young: removing
  `theme = "inrae"` breaks the code that calls it. Rejected: keeping it
  until a dependency is needed (the break would cost more later).

## Check a change

```bash
Rscript -e 'devtools::document(); devtools::test()'
Rscript -e 'devtools::check()'
```
