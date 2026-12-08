# When Will the Apartment Supply Wave Bottom Out?

### Forecasting U.S. multifamily completions by Census region with R and fpp3

![R](https://img.shields.io/badge/R-4.5.1-276DC3?logo=r&logoColor=white)
![fpp3](https://img.shields.io/badge/fpp3-1.0.3-1f6feb)
![Data](https://img.shields.io/badge/data-Census%20%2F%20HUD%20via%20FRED-2e7d32)
![Course](https://img.shields.io/badge/USD-ADS--506%20Applied%20Time%20Series-003b70)

In 2024, the United States finished more new apartments than in any year since 1974. Completions have been falling ever since, but construction starts turned back up in 2025, and today's starts become completions about a year and a half later. Apartment operators face one expensive question: **when does the supply wave bottom out, and how big is the next one?**

This project answers it. We forecast monthly multifamily completions for the nation and all four Census regions from November 2026 through October 2028. The forecasts come with prediction intervals and starts scenarios, and every model was tested on data it had never seen.

---

## The answer

**National completions bottom out around June 2027 at about 403,600 units a year, 34% below 2024.** After that, the 2025 and 2026 starts begin to deliver, and completions recover only modestly, to about 428,100 units over November 2027 through October 2028.

![National multifamily completions forecast](forecast.png)

| Series | 2024 total | Month of low | 12-month total at low | Change from 2024 |
|---|---:|---|---:|---:|
| **United States** | 609.0 | June 2027 | 403.6 | **−33.7%** |
| South | 291.8 | May 2027 | 167.6 | −42.6% |
| West | 162.0 | November 2026 | 98.4 | −39.3% |
| Midwest | 87.4 | November 2026 | 60.6 | −30.6% |
| Northeast | 67.8 | June 2027 | 60.2 | −11.2% |

*Thousands of units. The low is the smallest trailing 12-month total of the final model's point forecasts.*

- **The South** carries nearly half of all multifamily completions. It gets the deepest relief, but its low is still ahead.
- **The West and Midwest** are at their lows right now.
- **The Northeast** is the exception: its wave crested a year later, so its decline is small.
- **The timing is robust.** First-year completions total 422,800 units whether future starts run 20% low, as forecast, or 20% high, because those buildings are already under construction. Only the second year moves, from 397,000 to 459,200 units.

## What we found about forecasting it

| Model | Holdout MASE (U.S.) | Cross-validation MASE (U.S.) |
|---|---:|---:|
| **Dynamic regression on lagged starts, regions added up (final)** | **0.98** | 0.98 |
| Dynamic regression, MinT reconciled | 1.56 | 0.99 |
| Regression on starts with trend and season (TSLM) | 1.90 | **0.77** |
| Dynamic regression, national series only | 2.29 | 1.01 |
| Seasonal naive (repeat last year) | 2.49 | 1.33 |
| ETS | 2.83 | 1.14 |
| Drift | 3.61 | 1.37 |
| ARIMA | 5.12 | 1.22 |

*Holdout: trained through October 2024, forecast November 2024 to October 2026. Cross-validation: mean over 11 rolling origins (October 2012 to October 2022), each forecasting 24 months. Lower is better.*

1. **Watching the pipeline beats looking in the rearview mirror.** The final model had 61% less error than seasonal naive on the holdout. ETS and ARIMA, which see only past completions, extended the 2024 surge straight into the decline.
2. **Forecasting the regions and adding them up beats forecasting the nation directly** (0.98 vs. 2.29 on the holdout). The national series blends a South that is still falling with regions that have already bottomed out.
3. **The final model was the only one in the top two on both tests.** TSLM won cross-validation but fell apart at the turning point.

## How it works

```mermaid
flowchart LR
    A["Census/HUD data via FRED<br/>10 monthly series"] --> B["Regional multifamily<br/>= total minus single-family"]
    B --> C["Hierarchy<br/>4 regions sum to U.S."]
    D["5+ unit starts<br/>12 to 23 months earlier"] --> E
    C --> E["6 models per series<br/>seasonal naive, drift, ETS,<br/>ARIMA, TSLM, dynamic regression"]
    E --> F["Reconciliation<br/>bottom-up and MinT"]
    F --> G["Evaluation<br/>24-month holdout +<br/>11-origin cross-validation"]
    G --> H["Forecast Nov 2026 to Oct 2028<br/>with intervals and scenarios"]
```

- **A coherent regional hierarchy.** Census publishes regional completions only as totals and single-family units, so we defined multifamily as total minus single-family (all buildings with two or more units). That is the only definition that makes the four regions add up exactly to the national total.
- **The starts pipeline as a predictor.** Starts lead completions by roughly 10 to 15 months, so the predictor is the average of 5+ unit starts 12 to 23 months earlier. For forecast months 13 to 24, starts are themselves forecast with ARIMA(log starts), using only information available at each forecast origin.
- **Honest evaluation.** Every model forecast months it had never seen, against a frozen data release. Accuracy is scored with MASE and RMSE, plus a sensitivity check that drops the two preliminary months.
- **Exploratory checks.** These include STL trend and seasonal strength, Guerrero Box-Cox parameters, KPSS and unit-root differencing tests, and a robust-STL outlier screen. The screen flagged 16 of 705 months, all real deliveries during construction booms, and we kept them all.

## Data

| Series | FRED identifiers | Coverage |
|---|---|---|
| Total completions by region | `COMPUNETNSA` `COMPUMWTNSA` `COMPUSTNSA` `COMPUWTNSA` | Jan 1984 to Oct 2026 |
| Single-family completions by region | `COMPUNE1UNSA` `COMPUMW1UNSA` `COMPUS1UNSA` `COMPUW1UNSA` | Jan 1984 to Oct 2026 |
| U.S. completions, 5+ unit buildings | `COMPU5MUNSA` | Jan 1968 to Oct 2026 |
| U.S. starts, 5+ unit buildings | `HOUST5FNSA` | Aug 1963 to Oct 2026 |

All series are monthly, not seasonally adjusted, in thousands of units, from the U.S. Census Bureau and HUD's New Residential Construction program.

- **Frozen vintage.** Census revises each month twice, so the data are frozen at the **November 18, 2026 release** in `team10_data.csv` (one column per series).
- **Patched values.** Five FRED pages lagged that release, so their July to October 2026 values come from Census press release CB26-187, which matches every other month we hold.
- **Validated totals.** Our 2025 national total matches Census's published 483,700 units exactly.

## Repository contents

| File | What it is |
|---|---|
| `Team10_Final_Analysis.qmd` | Complete, reproducible analysis in R/fpp3 (data checks, EDA, models, evaluation, forecast) |
| `Team10_Final_Analysis.pdf` | Rendered output of the analysis |
| `team10_data.csv` | Frozen data, November 18, 2026 release |
| `Team 10 Presentation (Slides).pptx` | Executive data story presentation (Module 6) |
| `Team10_Written_Report.pdf` | Final written report (Module 7) |
| `forecast.png` | Forecast chart used in this README |
| `EDA and Data Quality Assessment Draft.qmd` / `.pdf` | Module 4 EDA draft |
| `Team_10_Module_5_Data_Story_Draft.pdf` | Module 5 data story draft (earlier model; numbers differ from the final) |

## Reproduce the analysis

**Requirements:** R 4.5 or later, with fpp3 (1.0.3), fable (0.5.0), feasts (0.5.0), fabletools (0.8.0), tsibble (1.2.0), tidyverse (2.0.0), and knitr (1.50).

```r
install.packages(c("fpp3", "tidyverse", "knitr"))
```

1. Clone this repository, keeping `Team10_Final_Analysis.qmd` and `team10_data.csv` in the same folder.
2. Open the `.qmd` file in RStudio and click **Render**.

Cross-validation refits every model at 11 origins, so expect about 10 to 20 minutes. The seed is fixed (`set.seed(506)`) and the data are frozen, so your results should match ours. An optional, switched-off chunk re-downloads the latest data from FRED; turning it on will change results as Census revises.

## Limitations and next steps

**Limitations:**
- National starts stand in for every region's pipeline.
- Prediction intervals treat the starts forecast as known.
- The Midwest model leaves some autocorrelation in its residuals.
- Census completes a sample redesign with the January 2027 data, which could shift levels.

**Next steps:**
- Derive regional multifamily starts as predictors.
- Add permits and units under construction, and use metro-level permits for local forecasts.
- Simulate starts paths for fuller intervals.
- Link supply to rents and concessions.
- Automate a monthly refresh after each Census release.

## Project timeline

| Module | Milestone |
|---|---|
| 1 | Individual project proposals |
| 2 | Team start form and dataset selection: multifamily completions |
| 3 | Literature review, introduction, and problem statement |
| 4 | Exploratory data analysis and data quality assessment |
| 5 | Data story draft and first forecasting models |
| 6 | Regional hierarchy, final models, and executive presentation |
| 7 | Written report and final repository |

## Team

| Member | Role |
|---|---|
| **Malik Tisani** | Business framing and multifamily domain expertise |
| **Jameel Saccoh** | Data quality and exploratory analysis |
| **Jacob Moore** | Forecasting and reproducible pipeline |

## Key references

- Hyndman, R. J., & Athanasopoulos, G. (2021). *Forecasting: Principles and practice* (3rd ed.). OTexts. https://otexts.com/fpp3/
- Pankratz, A. (1991). *Forecasting with dynamic regression models*. Wiley.
- Wickramasuriya, S. L., Athanasopoulos, G., & Hyndman, R. J. (2019). Optimal forecast reconciliation for hierarchical and grouped time series through trace minimization. *Journal of the American Statistical Association, 114*(526), 804–819. https://doi.org/10.1080/01621459.2018.1448825
- Asquith, B. J., Mast, E., & Reed, D. (2023). Local effects of large new apartment buildings in low-income areas. *The Review of Economics and Statistics, 105*(2), 359–375. https://doi.org/10.1162/rest_a_01055

The full reference list is in the written report.

---

*Completed for ADS-506 Applied Time Series Analysis, University of San Diego. Census and HUD data are U.S. government works in the public domain.*
