# Education and Mental Health in NHANES

## Overview
This project examines the relationship between educational attainment and selected mental-health indicators using a cleaned NHANES dataset. The analysis compares respondents with and without a college degree and evaluates whether college-degree status is associated with depression, sleep difficulty, suicidal thoughts, lack of interest, and difficulty completing daily tasks.

Because the available dataset does not include NHANES survey design variables such as `SDMVPSU`, `SDMVSTRA`, or `WTMEC2YR`, this project is framed as a reproducible exploratory analysis rather than a nationally representative survey-weighted analysis.

## Research Questions
1. Do mental-health indicators differ between respondents with and without a college degree?
2. Which mental-health outcomes show the largest differences by education group?
3. Are education level and family income associated with mental-health indicators in exploratory regression models?

## Tools Used
- R
- R Markdown
- tidyverse
- ggplot2
- dplyr
- Welch t-tests
- Linear regression
- Data visualization

## Methods
- Loaded and cleaned selected NHANES education, income, and Depression Screener variables
- Recoded missing-style responses such as refused or unknown answers
- Created a binary college-degree grouping
- Compared mental-health outcomes using summary statistics and Welch t-tests
- Built exploratory regression models with and without family income
- Visualized mean symptom scores by education group

## Key Findings
- Respondents with a college degree generally reported lower average symptom scores across several mental-health indicators.
- Negative mean differences and regression coefficients suggest lower reported symptom scores among college-degree respondents in this dataset.
- Adding family income helps evaluate whether income may account for part of the education–mental health association.
- Results are exploratory and associational, not causal or nationally representative.

## Files
- `analysis/education-mental-health-analysis.Rmd`: full R Markdown analysis and code
- `report/education-mental-health-analysis.html`: rendered HTML report
- `report/education-mental-health-analysis.pdf`: rendered PDF report
- `data/README.md`: data notes and variable descriptions

## Limitations
The available dataset does not include NHANES survey design variables, so this analysis is not survey-weighted. The analysis is observational, mental-health measures are self-reported, and the binary education grouping simplifies a more complex education variable.

## How to View
Open the rendered HTML report:

`report/education-mental-health-analysis.html`

Or open the PDF:

`report/education-mental-health-analysis.pdf`