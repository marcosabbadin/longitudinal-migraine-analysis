# Longitudinal Migraine Data Analysis

This R Markdown project analyzes baseline and follow-up migraine data across treatment cycles. It focuses on how missing-data handling affects summaries of monthly migraine days and headache intensity.

## Analysis workflow

- Clean baseline and longitudinal records, standardize baseline variables, and summarize missingness.
- Apply multiple imputation by chained equations to baseline variables with `mice`.
- Compare last observation carried forward, next observation carried backward, and linear interpolation for longitudinal measurements.
- Plot symptom trajectories across treatment cycles and explore how those trajectories vary by baseline characteristics and treatment response patterns.

## Run the analysis locally

The [R Markdown analysis](prova%20prepro.Rmd) reads two semicolon-delimited files from its directory. Use authorized copies and preserve the filenames expected by the script.

- `MigraineBaselineVars.csv`
- `MigraineLongitudianlVars.csv`

Install the R dependencies.

```r
install.packages(c("rmarkdown", "dplyr", "mice", "zoo", "ggplot2", "scales", "tidyr"))
```

Open the document in RStudio, set the working directory to this folder, load `tidyr` with `library(tidyr)`, and run the chunks in order. To render the document, also add `library(tidyr)` to the setup chunk and close the final code fence in the `.Rmd`.

Keep the source CSVs and any outputs containing patient-level records private unless you have permission to share them.
