# Renewable Electricity Generation and Emissions in Europe

**Aditya · DATA 3125 Individual Project · Wentworth Institute of Technology**

This project tracks how 37 European countries and economies changed their electricity mix between 2005 and 2022. Renewables gained share in 33 countries, and electricity-sector emissions intensity fell in 30 of those 33. A separate forecasting experiment tests whether electricity mix and demand can predict a country’s renewable share one year ahead.

## Research questions and findings

| Question | Finding |
| --- | --- |
| How did renewable electricity share change? | Luxembourg had the largest increase, from 6.27% to 86.09% of domestic generation. Norway started at 99.47% and ended at 98.65%. |
| Which sources gained or lost the most share? | Wind had the largest recorded gain in 18 countries. Coal had the largest recorded decline in 15. In Denmark, wind gained 35.78 percentage points while coal lost 30.25. |
| How did renewable share relate to emissions intensity? | Across the 37 countries, the correlation between changes in renewable share and changes in emissions intensity was −0.501. Lithuania illustrates an exception: renewable share rose by 71.56 percentage points, nuclear share fell by 71.71 points, and emissions intensity rose. |
| How accurately could next year’s renewable share be predicted? | Carrying the current share forward gave the lowest average error on the 182 held-out forecasts. |

## Data and scope

The Europe-only CSV contains 27,541 records and 23 columns. Each record describes one area, year, and electricity category. The analysis uses 26,969 country-level records and excludes 572 regional records to avoid counting overlapping areas. [Ember Yearly Electricity Data](https://ember-energy.org/data/yearly-electricity-data/)

The period from 2005 through 2022 provides renewable shares for all 37 countries in every year. Shares refer to electricity generated domestically. Emissions intensity is measured in grams of carbon dioxide equivalent per kilowatt-hour. Source rankings use categories recorded at both endpoints: 27 countries have all nine comparable sources, and ten have partial coverage. Missing records remain missing; recorded zeros are retained.

## Forecast evaluation

Each input row pairs a country’s current renewable, fossil, and nuclear shares and electricity demand with the same country’s renewable share exactly one year later. The time-based split uses 1,061 training examples with forecast years through 2020 and 182 test examples for 2021–2025. The Random Forest uses 300 trees, a minimum of three training observations per leaf, and random seed 42. Installed capacity was unavailable in the project CSV.

| Method | Mean absolute error (percentage points) | Root mean squared error (percentage points) |
| --- | ---: | ---: |
| Previous year’s renewable share | **3.753** | **4.921** |
| Random Forest Regressor | 4.238 | 5.705 |

## Repository guide

| Location | Contents |
| --- | --- |
| `Codes/` | Google Colab notebook in Jupyter format (`.ipynb`) |
| `Data/` | Ember electricity CSV used by the notebook |
| `Graph/` | Exported heatmaps, emissions scatterplots, and forecast comparison |
| Repository root | Project report and this README |

## Run the analysis in Google Colab

1. Download the project CSV from `Data/`. Use the project copy to reproduce the reported results since Ember may revise its data.
2. Open the notebook from `Codes/` in Google Colab. It uses pandas, NumPy, Matplotlib, seaborn, and scikit-learn.
3. Choose **Runtime → Run all** and select the CSV when the upload cell prompts you.
4. Check the coverage output for 37 countries and 666 renewable-share observations in the common period. The final forecasting comparison should reproduce the test errors above.
