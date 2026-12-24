# Get started with kggplot

ggplot2 is powerful, but even a simple figure quickly costs a dozen
lines: reshape the data to long format, map the aesthetics, pick a
geometry, set the labels, the theme, the palette, the legend…
**kggplot** does all of this in one short call, and the result stays
composable: a `kggplot` object is a *specification* that you can extend,
restyle and combine before it is turned into a regular ggplot.

``` r
library(kggplot)
```

## One call

``` r
kggplot(
  iris, "Sepal.Length", "Sepal.Width", color = "Species",
  title = "Iris", theme = "bw"
)
```

![](kggplot_files/figure-html/point-1.png)

The arguments are column names. Axis and legend titles default to the
variable names, and the plot type is guessed from the data (here a
scatter plot because `x` and `y` are numeric). Everything a single call
handles:

| Concern | Argument | Example |
|----|----|----|
| Input data | `data` (S3 generic [`as_kdata()`](https://kbosirany.github.io/kggplot/dev/reference/as_kdata.md)) | data frame, tibble, `ts`, matrix, vector, named list |
| Reshaping | `y` | `y = c("a", "b")` or `y = "all"`: long format, colour by series |
| Variables | `x y color fill group size shape alpha linetype label` | column names; `I("red")` for a fixed value |
| Plot type | `type` | `"point"`, `"line"`, `"bar"`, `"density"`, `"smooth"`… (guessed if omitted) |
| Titles | `title subtitle caption xlab ylab labels` | `NA` removes a title |
| Theme and palette | `theme base_size palette` | registered names, any `theme_<name>()`, ggplot2 themes |
| Legend | `legend` | `"bottom"`, `"none"`, `c(x, y)` |
| Facets | `facet facet_args` | `"Species"`, `c("row", "col")`, `~ a`, `".series"` |
| Geometry options | `...` | `bins = 10`, `linewidth = 1`, `width = .5` |

## Several variables at once

Give several columns to `y` (or `"all"` for every column but `x`):
kggplot stacks them in long format and colours them by series. The
pseudo-column `".series"` can be mapped to any aesthetic or used as a
facet.

``` r
kggplot(
  iris, "Sepal.Length", c("Sepal.Width", "Petal.Width"),
  type = "point", title = "Two variables, one call"
)
```

![](kggplot_files/figure-html/several-y-1.png)

``` r
kggplot(
  iris, "Sepal.Length", c("Sepal.Width", "Petal.Length", "Petal.Width"),
  type = "smooth", facet = ".series", facet_args = list(scales = "free_y"),
  legend = "none"
)
```

![](kggplot_files/figure-html/series-facet-1.png)

## Other inputs

[`as_kdata()`](https://kbosirany.github.io/kggplot/dev/reference/as_kdata.md)
converts the input to a data frame, so time series, matrices and plain
vectors can be plotted directly:

``` r
kggplot(AirPassengers, title = "Air passengers", theme = "minimal")
```

![](kggplot_files/figure-html/ts-1.png)

``` r
kggplot(rnorm(200), type = "density", fill = I("grey70"))
```

![](kggplot_files/figure-html/vector-1.png)

## Plot types

When `type` is omitted it is guessed: a line for dates and time series,
points for a numeric `x` and `y`, bars for a categorical `x`, a
histogram or counts for a lone `x`.
[`kgg_types()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_register_type.md)
lists the available types.

``` r
kgg_types()
#>  [1] "point"      "jitter"     "line"       "path"       "step"      
#>  [6] "area"       "smooth"     "text"       "tile"       "bar"       
#> [11] "col"        "bar_dodge"  "count"      "histogram"  "density"   
#> [16] "ecdf"       "cumFreq"    "boxplot"    "violin"     "ribbon"    
#> [21] "pointrange" "errorbar"   "hline"      "vline"      "blank"     
#> [26] "sf"         "convexhull"
```

``` r
kggplot(
  mtcars, "cyl", fill = "gear", type = "count", palette = "okabe_ito",
  title = "Cars by cylinders and gears"
)
#> Warning: The following aesthetics were dropped during statistical transformation: fill.
#> ℹ This can happen when ggplot fails to infer the correct grouping structure in
#>   the data.
#> ℹ Did you forget to specify a `group` aesthetic or to convert a numerical
#>   variable into a factor?
```

![](kggplot_files/figure-html/bar-1.png)

## Titles, legend and facets

``` r
kggplot(
  iris, "Sepal.Length", "Sepal.Width", color = "Species",
  title = "Iris", subtitle = "Sepals", caption = "Source: datasets::iris",
  xlab = "Length (cm)", ylab = "Width (cm)", labels = list(color = "Species"),
  legend = "bottom", facet = "Species", theme = "bw", base_size = 11
)
```

![](kggplot_files/figure-html/layout-1.png)

A character value that is not a column, given to `color`, `fill` or
`group`, creates a legend entry (`color = "Observed"`). Use `I("red")`
for a fixed colour.

## Themes and palettes

A theme bundles a ggplot2 theme and a colour palette under one name.
[`kgg_themes()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_register_theme.md)
and
[`kgg_palettes()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_register_theme.md)
list the registered ones; any `theme_<name>()` function on the search
path also works (`theme = "light"`).

``` r
kggplot(
  iris, "Sepal.Length", "Sepal.Width", color = "Species", facet = "Species",
  theme = "minimal", palette = "okabe_ito"
)
```

![](kggplot_files/figure-html/themes-1.png)

Set `options(kggplot.theme = "minimal")` to make a theme the default for
the session. A package can register its own themes with
[`kgg_register_theme()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_register_theme.md)
when it is loaded.

## Composing plots

Because a `kggplot` is a specification, plots can be combined. Layers
share one palette and one legend, so a level keeps its colour whatever
layer it comes from.

``` r
obs <- data.frame(t = 1:10, v = cumsum(rep(1, 10)))
sim <- data.frame(t = 1:10, v = cumsum(rep(1.2, 10)))

kggplot(obs, "t", "v", color = "Observed", type = "point", theme = "minimal") +
  kggplot(sim, "t", "v", color = "Simulated", type = "line")
```

![](kggplot_files/figure-html/compose-1.png)

`kggplot(p, sim, ...)` and `kgg_add(p, sim, ...)` do the same as `+` and
inherit the mappings of the first layer when the columns exist in the
new data. Without new data,
[`kgg_add()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_modify.md)
reuses the first layer’s data, which is handy for adding a smoother:

``` r
kggplot(iris, "Sepal.Length", "Sepal.Width", color = "Species") |>
  kgg_add(type = "smooth")
```

![](kggplot_files/figure-html/add-1.png)

Any ggplot2 component can be added with `+`; it is applied last:

``` r
kggplot(iris, "Sepal.Length", "Sepal.Width", theme = "minimal") +
  ggplot2::geom_hline(yintercept = 3, linetype = "dashed") +
  ggplot2::scale_x_log10()
```

![](kggplot_files/figure-html/components-1.png)

Pipe-friendly modifiers change one thing at a time and leave the
original untouched:

``` r
p <- kggplot(iris, "Sepal.Length", "Sepal.Width", color = "Species")

p |>
  kgg_labs(title = "New title", x = "Sepal length") |>
  kgg_theme("bw", base_size = 14) |>
  kgg_facet("Species", scales = "free") |>
  kgg_legend("bottom")
```

![](kggplot_files/figure-html/modifiers-1.png)

## Bands, error bars, reference lines and panel limits

Four more building blocks make a multi-panel scientific figure possible
with
[`kggplot()`](https://kbosirany.github.io/kggplot/dev/reference/kggplot.md)
and `+` only:

- **`ribbon`** draws a band between the `ymin` and `ymax` columns,
  filled with the series colour (`alpha = 0.2`, no outline). With
  several `y` columns, `ymin` and `ymax` take one column per `y`, in the
  same order (or a single column, shared by every series).
- **`pointrange`** and **`errorbar`** draw a point and its range, in
  black and not coloured by series (map `color` to override).
- **[`kgg_hline()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_reference.md)**
  and
  **[`kgg_vline()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_reference.md)**
  add reference lines. Give the positions as a vector to draw them in
  every panel, or a data frame holding the facet column to draw them in
  the matching panels only. Fixed appearance goes in the arguments:
  `linetype = "dashed"`, `color = I("grey40")`.
- **[`kgg_limits()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_reference.md)**
  forces the range of the axes of some panels, which matters with free
  scales: it draws nothing but trains the scales.

Layers with their own data share the panels of a facet variable, in the
same order, and a series keeps its colour across layers.

``` r
dates <- seq(as.Date("2024-05-01"), by = "day", length.out = 60)
panels <- c("LAI", "Available water ratio", "Irrigation")
simulate <- function(simulation, shift) {
  lai <- pmax(0, 3 * sin(seq(0, pi, length.out = 60)) + shift)
  awr <- pmin(1, pmax(0, 0.8 - seq(0, 0.5, length.out = 60) + shift / 10))
  irr <- ifelse(seq_along(dates) %% 10 == 0, 20 + 5 * shift, 0)
  data.frame(
    date = rep(dates, 3), simulation = simulation,
    panel = factor(rep(panels, each = 60), levels = panels),
    mean = c(lai, awr, irr), sd = c(rep(0.3, 60), rep(0.08, 60), rep(0, 60))
  )
}
sims <- rbind(simulate("Simulation", 0), simulate("Reference", 0.4))
sims$lo <- sims$mean - sims$sd
sims$hi <- sims$mean + sims$sd
curves <- sims[sims$panel != "Irrigation", ]
irrigation <- sims[sims$panel == "Irrigation" & sims$mean > 0, ]

obs <- data.frame(
  date = dates[c(10, 25, 40, 55)], lai = c(0.8, 2.4, 2.6, 1.1),
  panel = factor("LAI", levels = panels)
)
obs$lo <- obs$lai - 0.25
obs$hi <- obs$lai + 0.25
threshold <- data.frame(
  panel = factor("Available water ratio", levels = panels), y = 0.4
)
colors <- c(Simulation = "#00a3a6", Reference = "#e07a5f")

kggplot(
  curves, "date", "mean", ymin = "lo", ymax = "hi", fill = "simulation",
  type = "ribbon", palette = colors, theme = "minimal", legend = "bottom",
  facet = panel ~ ., facet_args = list(scales = "free_y", switch = "y"),
  xlab = NA, ylab = NA, labels = list(color = NA, fill = NA)
) +
  kggplot(curves, "date", "mean", color = "simulation", type = "line",
          linewidth = 0.8) +
  kggplot(irrigation, "date", "mean", fill = "simulation", type = "bar_dodge",
          width = 0.9, position = "dodge") +
  kggplot(obs, "date", "lai", ymin = "lo", ymax = "hi", type = "pointrange") +
  kgg_hline(data = threshold, yintercept = "y", linetype = "dashed",
            color = I("grey40")) +
  kgg_vline(dates[c(15, 30, 45)], linetype = "dotted", color = I("grey60")) +
  kgg_limits(panel = "Available water ratio", y = c(0, 1))
```

![](kggplot_files/figure-html/figure-1.png)

A formula such as `panel ~ .` gives a column of panels; `switch = "y"`
moves the strips to the left and places them outside the axes. `NA`
removes a title: here the axis titles and the legend title.

## A secondary axis

`y2` draws columns on a second y axis, on the right, whose scale is
independent from the left one: here the leaf area index and a cumulated
yield.

``` r
d <- data.frame(day = 1:120)
d$lai <- 5 * sin(d$day / 38)
d$yield <- cumsum(runif(120, 0, 1)) * 3

kggplot(
  d, "day", "lai", y2 = "yield", type = "line",
  ylab = "Leaf area index", ylab2 = "Yield (t/ha)"
)
```

![](kggplot_files/figure-html/y2-1.png)

ggplot2 only draws a secondary axis that is a transformation of the
first one. kggplot therefore maps the series of `y2` linearly onto the
range of the primary series (same minimum and maximum), and draws the
axis on the right as the exact inverse of this map: its labels are the
real values. The map is the same in every layer and every panel. The
series of the secondary axis are dashed, and the right axis takes the
colour of its series when there is only one.

**Read a plot with two axes with care.** The two scales are chosen so
that the series fill the same height: where the curves cross, and how
close they look, says nothing about a relation between the variables. To
compare them, prefer two plots, one above the other:
`kgg_grid(a, b, ncol = 1)`.

A colour can still tell groups apart; the right axis then stays black:

``` r
d2 <- rbind(transform(d, scenario = "rainfed"),
            transform(d, scenario = "irrigated", yield = yield * 1.6))

kggplot(d2, "day", "lai", y2 = "yield", color = "scenario", type = "line")
```

![](kggplot_files/figure-html/y2-groups-1.png)

Other layers can add series to the right axis
(`+ kggplot(other, "day", y2 = "rain", type = "point")`). `y2` works
with the types `point`, `jitter`, `line`, `path`, `step` and `smooth`,
on a linear scale, and needs at least one series on the primary axis.

## Grids of plots

[`kgg_grid()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_grid.md)
puts several plots in a grid. Pass them one by one or in lists. The grid
is as square as possible by default, and the plots whose colour or fill
legend has the same title share a single legend, as in a facet.

``` r
a <- kggplot(iris, "Sepal.Length", "Sepal.Width", color = "Species")
b <- kggplot(iris, "Petal.Length", "Petal.Width", color = "Species")
kgg_grid(Sepal = a, Petal = b, a, b, title = "Iris", tags = "A")
```

![](kggplot_files/figure-html/grid-1.png)

Scales are shared across the plots (`scales = "shared"`): a level keeps
the same colour in every plot even when the plots do not have the same
levels, and the merged legend shows them all. Use `scales = "free"` to
keep each plot’s own scales.

``` r
kgg_grid(
  kggplot(iris[iris$Species != "setosa", ], "Sepal.Length", "Sepal.Width",
          color = "Species"),
  kggplot(iris[iris$Species != "virginica", ], "Petal.Length", "Petal.Width",
          color = "Species")
)
```

![](kggplot_files/figure-html/shared-1.png)

The title of the legend decides: plots with different legend titles keep
separate scales and legends. To share a legend between columns with
different names, give them the same title,
e.g. `labels = list(color = "Site")`. Lines and points draw different
symbols, so they keep separate legends.

[`kgg_grid_dims()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_grid_dims.md)
shows the chosen layout. Force it with `nrow` and `ncol`: the plots must
fit in the grid (error otherwise), and empty rows or columns trigger a
warning.

``` r
kgg_grid_dims(7)
#> $nrow
#> [1] 3
#> 
#> $ncol
#> [1] 3
kgg_grid_dims(5, ncol = 2)
#> $nrow
#> [1] 3
#> 
#> $ncol
#> [1] 2
```

## Going back to ggplot2

[`as_ggplot()`](https://kbosirany.github.io/kggplot/dev/reference/as_ggplot.md)
renders the specification into a regular `ggplot` object, for anything
that is easier in plain ggplot2.
[`kgg_save()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_save.md)
and
[`ggplot2::autoplot()`](https://ggplot2.tidyverse.org/reference/autoplot.html)
also accept a `kggplot`.

``` r
g <- as_ggplot(p)
class(g)
#> [1] "ggplot2::ggplot" "ggplot"          "ggplot2::gg"     "S7_object"      
#> [5] "gg"
```

## Extending kggplot

Everything is S3 or a registry:

- **New input class**: define an
  [`as_kdata()`](https://kbosirany.github.io/kggplot/dev/reference/as_kdata.md)
  method returning a data frame.
- **New plot type**:
  [`kgg_register_type()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_register_type.md)
  maps a name to a geom function.
- **New theme or palette**:
  [`kgg_register_theme()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_register_theme.md)
  and
  [`kgg_register_palette()`](https://kbosirany.github.io/kggplot/dev/reference/kgg_register_theme.md).

``` r
kgg_register_palette("traffic", c("#2ecc71", "#f1c40f", "#e74c3c"))
kgg_register_theme("traffic", ggplot2::theme_bw, palette = "traffic")
kgg_register_type("hollow", ggplot2::geom_point, params = list(shape = 1))

kggplot(
  iris, "Sepal.Length", "Sepal.Width", color = "Species",
  type = "hollow", theme = "traffic"
)
```

![](kggplot_files/figure-html/extend-1.png)
