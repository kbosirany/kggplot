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
- `kevin.orlando/kggplot.inrae` (forge INRAE): the INRAE theme and
  palette, registered with `kgg_register_theme()` when it is loaded. It
  depends on kggplot, never the reverse: a change of the registries reaches
  it.
- `kbosirany/kquarto.r`, `kevin.orlando/kquarto.r.inrae`: the same split
  between a neutral core and an INRAE layer, for reports.

## Decisions in force

- 2026-12-16 (#28, replaces the built-in `"inrae"` theme of 2026-10-03):
  kggplot refers to no institution, like kquarto.r. The INRAE theme and
  palette are in `kggplot.inrae`, so the charter can grow (fonts, logo)
  with its own dependencies. Done while kggplot is young: removing
  `theme = "inrae"` breaks the code that calls it. Rejected: keeping it
  until a dependency is needed (the break would cost more later).

## Conventions

- Everything in English: code, roxygen, README, NEWS, commits (`feat:`,
  `fix:`, `docs:`...). 80 characters per line.
- Issue, branch from `dev`, draft PR to `dev`; `dev` goes to `main` for a
  release.
- 2026-12-17 (#35, #37): `dev` and `main` take no direct push (rulesets
  of the same names). A PR
  merges once the jobs of `CI` and `actionlint` pass; `R-CMD-check-os`
  is not required, it does not run on PRs. The version commits of a
  release go through a PR too.

## Check a change

```bash
Rscript -e 'devtools::document(); devtools::test()'
Rscript -e 'devtools::check()'
```
