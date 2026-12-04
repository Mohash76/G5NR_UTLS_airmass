# G5NR UTLS air mass budget

Estimates how much of the air entering the tropical UTLS (30S-30N, 100-50 hPa) comes from deep convective updrafts, using the GEOS-5 Nature Run (G5NR, 7 km) over OpenDAP:
https://opendap.nccs.nasa.gov/dods/OSSE/G5NR/Ganymed/7km

## Notebooks
1. `01_data_inventory.ipynb`: lists G5NR collections and variables, checks levels, times a download.
2. `02_convective_mask.ipynb`: deep convection mask (upper-level updraft `w`, cloud ice, nearby precipitation) and mass fluxes (rho w) at 150/100/70/50 hPa for a few snapshots. Parallel downloads with `concurrent.futures`.
3. `03_monthly_budget.ipynb`: one-month budget of the 100-50 hPa layer (vertical fluxes, lateral inflow at ±30°, convective share), restartable.

Planned step 4: full period by season, sensitivity to thresholds and to the lower boundary (150 vs 100 hPa).

Notebooks read data with raw OpenDAP (`.dods`/`.ascii`) requests instead of opening datasets with netCDF/xarray, which crashed on these very large remote datasets. Results are written to `outputs/` (not tracked).
