# US labor market slack after COVID-19

An empirical measure of changes in US labor-market slack during the post-pandemic recovery.

![Labor-market slack](figures/labor_market_slack.png)

## Research question

How did labor-market slack evolve after the pandemic, and what does the change imply for the interpretation of inflationary pressure in the United States?

## Method

The analysis combines labor-market indicators into a measure of tightness/slack and visualizes its evolution over the sample. The workflow includes seasonal-adjustment and time-series packages used to prepare and assess the inputs.

## Interpretation

The results are intended to complement the inflation analysis: a persistent decline in measured slack is consistent with a tighter labor market, while the measure itself does not identify a causal effect on inflation.

## Reproduce

From `src`, install the R packages listed in `analysis.Rmd` and render with `rmarkdown::render("analysis.Rmd")`. The input workbook is `data/raw/labor_market_tightness.xlsx`.

## Data and attribution

The workbook compiles US labor-market series from official statistical sources. Check current revisions and cite the original providers when reusing the data.

## Author

María Harfush. Derived from the empirical evidence in *Efectos de la política económica sobre la dinámica inflacionaria* (undergraduate thesis, UNAM).
