# Programming for Data Science - Final Project

**Chicago Crime Data Analysis & Interactive Dashboard (2023-2026)**

## Team Members
- **Damien Catau** *(Team Leader)*
- **Malo Gervaise**
- **Ilias Hormatallah**

**GitHub Repository:** https://github.com/Damien-Esilv/A4_Project_Programming_in_data

---

## Dataset Overview
- **Source:** [Chicago Data Portal - Crimes 2001 to Present](https://data.cityofchicago.org/Public-Safety/Crimes-2001-to-Present/ijzp-q8t2/about_data)
- **Filtered Query:** [Chicago Data Portal Filtered Export (Nov 2023 - Nov 2026)](https://data.cityofchicago.org/Public-Safety/Crimes-2001-to-Present/ijzp-q8t2/explore/query/SELECT%0A%20%20%60id%60%2C%0A%20%20%60case_number%60%2C%0A%20%20%60date%60%2C%0A%20%20%60block%60%2C%0A%20%20%60iucr%60%2C%0A%20%20%60primary_type%60%2C%0A%20%20%60description%60%2C%0A%20%20%60location_description%60%2C%0A%20%20%60arrest%60%2C%0A%20%20%60domestic%60%2C%0A%20%20%60beat%60%2C%0A%20%20%60district%60%2C%0A%20%20%60ward%60%2C%0A%20%20%60community_area%60%2C%0A%20%20%60fbi_code%60%2C%0A%20%20%60x_coordinate%60%2C%0A%20%20%60y_coordinate%60%2C%0A%20%20%60year%60%2C%0A%20%20%60updated_on%60%2C%0A%20%20%60latitude%60%2C%0A%20%20%60longitude%60%2C%0A%20%20%60location%60%0AWHERE%0A%20%20%60date%60%0A%20%20%20%20BETWEEN%20%222023-11-19T12%3A24%3A56%22%20%3A%3A%20floating_timestamp%0A%20%20%20%20AND%20%222026-11-20T12%3A24%3A56%22%20%3A%3A%20floating_timestamp%0AORDER%20BY%20%60date%60%20DESC%20NULL%20FIRST/page/filter)
- **Dimensions:** `734,683` rows x `22` columns covering a **fixed 3-year window** from **November 19, 2023** (`12:24:56`) to **November 20, 2026** (`12:24:56`).
- **Multidimensional Structure:**
  - **Temporal:** `Date`, `Year`, `Updated On`
  - **Spatial:** `Block`, `Location Description`, `Beat`, `District`, `Ward`, `Community Area`, `Latitude`, `Longitude`, `X Coordinate`, `Y Coordinate`, `Location`
  - **Analytical:** `ID`, `Case Number`, `IUCR`, `Primary Type`, `Description`, `FBI Code`, `Arrest`, `Domestic`

**Note:** The raw CSV file (`Crimes_-_2001_to_Present_20261120.csv`, around 202 MB) is excluded from Git via `.gitignore` (`*.csv`) due to GitHub's 100 MB file size limit. If the file is not present locally, `download_data()` automatically downloads the filtered 2023-2026 dataset from the Chicago Data Portal Socrata API on first run. Because the date filter (`2023-11-19` to `2026-11-20`) is fixed (not a sliding window), any slight row count increase on re-download (`728,823` on Nov 20 -> `734,683` on Dec 2) comes solely from delayed reports and retroactive updates (`Updated On`) published by the Chicago Police Department.

---

## Project Pipeline & Indicators
All processing, analysis, visualization, and dashboard generation steps are implemented as documented functions in `catau_notebook.ipynb` and executed sequentially from the `if __name__ == "__main__":` block:

1. **Data Collection, Exploration & Cleaning (`download_data`, `load_data`, `explore_data`, `clean_data`):**
   - Summarizes shape, dtypes, missing values, and numeric/datetime ranges.
   - Drops redundant spatial columns (`Location`, `X Coordinate`, `Y Coordinate`), preserves multi-victim records, imputes missing `Location Description` as `"UNKNOWN"`, flags valid coordinates (`Has_Coordinates`), and flags complete calendar months (`Is_Complete_Month`).
2. **Indicator 1 - Grouping Query (`query_grouping`, `plot_grouping_results`):**
   - Aggregates incident volume, percentage share, arrest rate, and domestic share by `Primary Type` and `District`.
3. **Indicator 2 - Frequent Pattern Mining (`query_pattern_mining`, `plot_pattern_mining_results`):**
   - Applies **Apriori** (`min_support=0.035`) and **Association Rules** (`lift >= 1.3`, TP9 methodology) across crime type, premise, time of day, weekday/weekend, arrest, and domestic flags.
4. **Indicator 3 - Temporal Analysis & Forecasting (`query_temporal_forecast`, `plot_temporal_results`):**
   - Analyzes 35 complete months using **Prophet** (TP7 methodology, `ds`/`y`, `yearly_seasonality=True`, `interval_width=0.95`) with a 6-month holdout validation (`MAE`, `RMSE`, `MAPE`), 6-month projection with 95% CI, and an hour x weekday heatmap.
5. **Indicator 4 - Spatial Clustering (`query_spatial_clustering`, `plot_spatial_results`):**
   - Selects optimal `k` (`k = 7`) via Silhouette score, profiles city-wide **KMeans** zones, visualizes full-data **hexbin spatial density** to highlight hotspots, and extracts localized **OPTICS** hotspot pockets (TP8 methodology).
6. **Bonus Indicator 5 - External NOAA Weather Enrichment (`download_weather_data`, `query_weather_enrichment`, `plot_weather_results`):**
   - Downloads official daily Chicago O'Hare weather (`USW00094846` via NOAA NCEI: `TMAX`, `TMIN`, `PRCP`, `SNOW`), joins with daily crime counts via `pd.merge()` (TD2), discretizes temperature regimes via `pd.cut()` (TD4), and quantifies temperature/weather correlations (`r = +0.622`).
7. **Interactive Dashboard (`build_dashboard`, `export_dashboard_html`):**
   - Launches a **Python Dash** web application on `http://127.0.0.1:8050` with interactive filters and exports a standalone HTML proof (`catau_dashboard.html`).

---

## Repository Structure
- `catau_notebook.ipynb` - Main KDD notebook
- `catau_dashboard.html` - Standalone interactive HTML dashboard proof
- `requirements.txt` - Python dependencies for the project
- `Final_project.pdf` - Course project guidelines
- `README.md` - Project documentation
- `.gitignore` - Excludes `*.csv` datasets and `.venv/`

---

## How to Run
1. Create and activate the virtual environment, then install dependencies:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```
2. Select the `.venv` Python kernel and run all cells in `catau_notebook.ipynb` (if `Crimes_-_2001_to_Present_20261120.csv` is not in the project root, `download_data()` will download it automatically). The `__main__` block executes the full pipeline, generates `catau_dashboard.html`, and starts the Dash server on port `8050`.

