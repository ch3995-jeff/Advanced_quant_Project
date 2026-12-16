# Summer Wholesale Electricity Price Risk Under Compound Drought and Heat in California

This project looks at whether a dry winter and hot summer months go along with higher wholesale electricity prices in California. It covers two price hubs, SP15 (Southern California) and NP15 (Northern California), for June to September, 2009–2025.

## Data

The notebook downloads everything it needs:

- **EIA**: wholesale electricity prices and California natural gas prices
- **gridMET**: daily maximum temperature and precipitation
- **US Census**: county boundaries and population

## How to run

```bash
pip install jupyter numpy pandas scipy statsmodels matplotlib xarray netcdf4 geopandas shapely xlrd openpyxl
```

Open `ca_power_bayes.ipynb` and run all cells. You need an internet connection and `curl`.

Prepared data are saved in `data/`, and tables and figures in `output/`.
