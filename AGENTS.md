# kggplot: project context

What the code and git do not say: the goal, the decisions in force, the
open questions. Update this file in the same PR as the change: replace the
outdated line, date it, cite the issue. Stay under 100 lines; history goes
to `NEWS.md` and the issues.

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
- `kbosirany/kquarto.r`, `kevin.orlando/kquarto.r.inrae`: the same split
  between a neutral core and an INRAE layer, for reports.

## Decisions in force

- 2026-10-03 (392f739): the `"inrae"` theme and palette (charter v4.2) are
  written in `R/themes.R`, with no dependency on InraeThemes, which broke
  the CI dependency resolution.
- 2026-10-03: no font is forced: the charter's fonts (Raleway, Avenir Next
  Pro Condensed) must be installed, and Avenir is proprietary. Set them
  with `options(kggplot.base_family = , kggplot.title_family = )`.

## Open questions

- 2026-12-16 (#26): move the INRAE layer to a package `kggplot.inrae` on
  the forge, beside `kpkg.r.inrae` and `kquarto.r.inrae`? It would register
  its theme and palette with `kgg_register_theme()` in `.onLoad()`, and
  kggplot would keep no reference to INRAE. Trigger: the charter needs a
  dependency (fonts with `systemfonts` or `showtext`, logo) or more than
  one theme. To decide.

## Conventions

- Everything in English: code, roxygen, README, NEWS, commits (`feat:`,
  `fix:`, `docs:`...). 80 characters per line.
- Issue, branch from `dev`, draft PR to `dev`; `dev` goes to `main` for a
  release. Labels: the GitHub defaults.

## Check a change

```bash
Rscript -e 'devtools::document(); devtools::test()'
Rscript -e 'devtools::check()'
```
