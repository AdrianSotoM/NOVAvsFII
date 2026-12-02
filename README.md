# NOVAvsFII

Analysis code for the Matters Arising "Are the effects of ultraprocessed foods on insulin response novel?" (Soto-Mota A, Norwitz NG, Brand-Miller JC, Ludwig DS), on Hutelin et al., Nature Metabolism 8, 2152-2164 (2026).

`reanalysis_hutelin2026_reviewers.Rmd` reproduces every number and the figure in the manuscript, in the order in which they appear in the text. It assigns food insulin index (FII) values from Holt et al. 1997 and the Sydney database to the original test meals, predicts the UPF to non-UPF insulin demand ratio with Monte Carlo uncertainty (20,000 draws, seed 2026), compares it with the observed insulin responses in the Source Data, and uses linear programming to build alternative meal pairs that meet the original matching rules.

## How to run

1. Keep the Rmd and the xlsx in the same folder.
2. Install the packages: `install.packages(c("tidyverse", "readxl", "lpSolve", "knitr", "rmarkdown"))`
3. Knit: `rmarkdown::render("reanalysis_hutelin2026_reviewers.Rmd")`

The script writes a self-contained HTML report and an `output/` folder with `Figure1.jpg`, `Figure1.pdf` and `key_numbers.csv`. If the xlsx is missing, the script skips the observed-response section and uses the published insulin ratio (1.59, 95% CI 1.34 to 1.94). The report ends with `sessionInfo()`, which lists the exact R and package versions.

## Source data

42255_2026_1619_MOESM4_ESM.xlsx is Supplementary Data from Hutelin Z, et al. Nat Metab 2026;8:2152–2164, https://doi.org/10.1038/s42255-026-01619-4, redistributed unmodified under CC BY-NC-ND 4.0 (https://creativecommons.org/licenses/by-nc-nd/4.0/).
