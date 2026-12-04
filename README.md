# G5NR UTLS air mass budget

Estimates how much of the air entering the tropical UTLS (30S-30N, 100-50 hPa) comes from deep convective updrafts, using the GEOS-5 Nature Run (G5NR, 7 km) over OpenDAP:
https://opendap.nccs.nasa.gov/dods/OSSE/G5NR/Ganymed/7km

## 7 km notebooks (`7 km notebooks/`)
Model-level, 30-minute, 0.0625° data.

1. `01_data_inventory.ipynb`: lists G5NR collections and variables, checks levels, times a download.
2. `02_convective_mask.ipynb`: deep convection mask (upper-level updraft `w`, cloud ice, nearby precipitation) and mass fluxes (rho w) at 150/100/70/50 hPa for a few snapshots. Parallel downloads with `concurrent.futures`.
3. `03_monthly_budget.ipynb`: one-month budget of the 100-50 hPa layer (vertical fluxes, lateral inflow at ±30°, convective share), restartable.

## 0.5° notebook (`0.5 deg notebooks/`)
`utls_budget_0p5deg.ipynb`: the same analysis in one notebook on the coarsened 0.5°, hourly, pressure-level (`_Cp`) data: mask check, one-month budget with lateral flux, convective share, and the parameterized `cmfmc` as a second estimate. Same thread-pool parallelization and restartable per-step output. Fluxes are on exact pressure levels (no vertical interpolation); w thresholds are much lower than at 7 km because coarse-graining averages updrafts with their surroundings.

Planned step 4: full period by season, sensitivity to thresholds and to the lower boundary (150 vs 100 hPa).

Vertical mass flux is `airdens * w` (7 km `inst30mn_3d_AIRDENS_Nv`, `inst30mn_3d_W_Nv`). Lateral flux at ±30° uses 7 km `v` (`inst30mn_3d_V_Nv`) weighted by the part of each model layer's `delp` that lies between 100 and 50 hPa. The 0.5° `cmfmc` (parameterized convective mass flux) is reported for comparison only.

Notebooks read data with raw OpenDAP (`.dods`/`.ascii`) requests instead of opening datasets with netCDF/xarray, which crashed on these very large remote datasets. Results are written to `outputs/` (not tracked).
