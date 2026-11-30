# Evaluating Sabermetric Predictors of Run Production in MLB

🔗 **[View the Full Interactive Report Here](https://teagancastaneda.github.io/baseball-analytics-woba/)**

## Executive Summary

Traditional baseball statistics like Batting Average (BA) treat all hits equally, while Slugging Percentage (SLG) arbitrarily weights total bases. Using 2023 Major League Baseball data for everyday batters (\>400 ABs), this analysis evaluates whether Weighted On-Base Percentage (wOBA) provides superior predictive power for player run production, and examines the statistical impact of multicollinearity when combining overlapping metrics.

## Key Front-Office Insights

-   **wOBA & SLG Lead Run Correlation:** Weighted On-Base Percentage (wOBA) and Slugging Percentage (SLG) show the strongest linear relationship with individual run production ($R$), outperforming traditional Batting Average.
-   **The Redundancy Trap:** While OBP is vital to scoring, adding it to a linear regression alongside wOBA renders OBP statistically insignificant because wOBA already captures and weights on-base events.
-   **Multicollinearity in Player Evaluation:** Forcing OBP, wOBA, and SLG into the same regression model causes wOBA’s significance to collapse. Because wOBA is a composite metric built from on-base and power events, stacking all three creates severe overlapping variance. Front offices should isolate distinct player skills rather than stacking composite proxies in linear models.

## Methodology & Tools

-   **Data Source:** `Lahman` R package (Filtered to the 2023 MLB season, $AB > 400$).
-   **Weights:** 2023 FanGraphs linear wOBA weights.
-   **Techniques:** Data wrangling (`tidyverse`), Pearson correlation matrices, and Multiple Linear Regression (`lm`).
-   **Reporting:** Built and rendered using Quarto (`baseball_analysis_woba.qmd`).

## Repository Structure

-   `baseball_analysis.qmd`: Raw Quarto document containing all R code, statistical models, and commentary.
-   `*.Rproj`: RStudio project file for reproducible working directories.
