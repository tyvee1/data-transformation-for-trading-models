# Data Transformation for Trading Models

Course 3 project of Udacity's AI Trading Strategies Nanodegree, "Preparing for Data Analysis". By Ty.

The notebook `Preparing-for-data-analysis-project-student.ipynb` loads ten years of Apple and Microsoft daily prices, US GDP and a monthly inflation series from the course's GitHub repository. It then cleans, aligns, resamples and standardises the data, explores it with charts, and exports every transformed dataset to `output/`.

## Where each rubric item is

| Rubric item | Notebook section | Output |
|---|---|---|
| Load data from GitHub | Load data | the four `read_csv` calls read from `raw.githubusercontent.com/udacity/CD13649-Project`, pinned to one commit |
| Check for missing data | Check for missing data and forward fill | a table of missing values per column |
| Forward fill | same section | a table showing each filled day under the day its value came from |
| Remove `$` and convert types | Remove special characters and convert to numeric/datetime | `convert_dollar_columns_to_numeric` replaces `$` with `''` and casts to numbers, in place |
| Align dates | Align datetime data | inflation dates on month ends, with `pd.offsets.MonthEnd(0)` |
| Upsample, downsample, interpolate | Upsample, downsample and interpolate data | weekly (interpolated) and quarterly (averaged) inflation |
| Standardise a feature | Normalize/standardize a feature | `GDP_standardized` (mean 0, standard deviation 1), plus `GDP_normalized` (min-max) for comparison |
| Open vs close, last three months | EDA: Plotting a time series | line chart with a legend |
| Histogram, last three months | EDA: Plotting a histogram | histogram with mean and median marked |
| Correlation heatmap | Calculating correlation | 3 x 3 heatmap: Apple returns, Microsoft returns, change in inflation |
| Rolling volatility on two y-axes | Calculating rolling volatility | closing price (left axis) and 1-week rolling standard deviation (right axis) |
| Export to CSV | Export data | nine files in `output/` |

Two further charts at the end of the notebook use transformed data: growth of one dollar with the rolling correlation of the two stocks, and price volatility against return volatility.

## Decisions worth knowing

- **Rows are sorted oldest first as they are loaded.** Both price files list the newest day first. Forward fill, returns and rolling windows all work down the rows, so on the raw order a "forward" fill would copy each gap from the following day. The fill table in the notebook shows each filled close next to the previous trading day's close.
- **Standardise or normalise.** The notebook asks for standardisation (mean and standard deviation); the rubric's note describes min-max scaling. The notebook builds both columns and says which is which.
- **Monthly returns are compounded.** For the correlation, daily returns are combined into calendar-month returns, (1 + r1)(1 + r2)... - 1, rather than interpolated. The first, partial month is dropped.
- **Rolling volatility uses only the last three months**, as the notebook's hint asks, so its line starts on the fifth trading day of that window.
- **"Adjusted" prices.** The files hold the open and the closing price as published; there are no separate adjusted columns, so those two are plotted.

## Running it

Python 3.12 or newer (the pinned versions of pandas and numpy need it). From this folder:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook Preparing-for-data-analysis-project-student.ipynb
```

Then choose Run All. The notebook needs internet access to read the data from GitHub. It writes its CSV files to `output/`, replacing the ones already there with identical values.

The course's original data files are kept in this folder unchanged, as they came with the project; the notebook reads the same files from GitHub instead.
