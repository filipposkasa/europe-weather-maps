# Parameters

Reference for all 92 map slugs produced across the NOAA, ECMWF, UKMO and DWD scripts.

Model shorthand used in the tables below:
- `aigfs`: NOAA AIGFS 0.25° AI deterministic (0-384 h, 6 h step)
- `hgefs`: NOAA HGEFS 0.25° 62-member hybrid ensemble (0-240 h, 6 h step)
- `aifs`: ECMWF AIFS Single v2 0.25° AI deterministic (0-360 h, 6 h step)
- `aifs-ens`: ECMWF AIFS-ENS v2 0.25° 51-member AI ensemble (0-360 h; 6 h step, 12 h for exceedance probabilities)
- `ifs-hd`: ECMWF IFS HRES 0.1° NWP deterministic across 00/06/12/18Z (0-360 h on 00/12Z, 0-144 h on 06/18Z; 3 h to 120 h, 6 h beyond)
- `ifs-ens`: ECMWF IFS-ENS 0.25° 51-member NWP ensemble across 00/06/12/18Z (0-360 h on 00/12Z, 0-144 h on 06/18Z; 6 h step, 12 h for exceedance probabilities)
- `ukmo`: UK Met Office Global ~10 km NWP deterministic, 00Z/12Z only (0-144 h for `europe_zoom` / `euro_atlantic`; 0-120 h for `greece_zoom` / `north_greece_zoom`)
- `icon-eu`: DWD ICON-EU ~6.5 km NWP deterministic across 00/06/12/18Z (0-120 h: 1 h to 48 h, 3 h to 120 h)

Notes:
- Screen-level fields (`t2m`, `tw2m`, `td2m`, `rh2m`) sit at **2 m AGL** in NOAA, ECMWF (`aifs`, `aifs-ens`, `ifs-hd`, `ifs-ens`) and DWD (`icon-eu`), and at **1.5 m AGL** in `ukmo` (along with native `fog` and `visibility`; in `icon-eu`, `fog` uses model level 74 ~10 m `CLC` + `WW` and `visibility` is derived from level-74 `QC`/`QI`/`CLC`, 2 m RH and precipitation rate).
- In `ukmo`, `ifs-hd` and `icon-eu`, pressure-level maps mask areas where the model orography lies above the pressure surface in grey.

## Synoptic geopotential, pressure and thickness

| Slug | Models | Units | Description |
| :--- | :--- | :--- | :--- |
| `z500_mslp` | `aigfs`, `aifs`, `ifs-hd`, `ukmo`, `icon-eu` | `dam`, `hPa` | 500 hPa geopotential height (shaded) with mean sea level pressure isobars and H/L centers. |
| `z850_mslp` | `ifs-hd`, `ukmo`, `icon-eu` | `dam`, `hPa` | 850 hPa geopotential height with MSLP isobars. |
| `z925` | `ifs-hd`, `ukmo`, `icon-eu` | `dam` | 925 hPa geopotential height (~750 m ASL) for low-level synoptic pressure patterns. |
| `thick_850_1000` | `ifs-hd`, `ukmo`, `icon-eu` | `m` (gpm) | 850-1000 hPa geopotential thickness (`Z850 - Z1000`), proportional to layer-mean virtual temperature (1300 m is a common sea-level rain/snow reference). |
| `thick_925_1000` | `ifs-hd`, `ukmo`, `icon-eu` | `m` (gpm) | 925-1000 hPa geopotential thickness (`Z925 - Z1000`), sensitive to shallow boundary-layer cold air. |
| `mslp_tend3h` | `ifs-hd`, `ukmo`, `icon-eu` | `hPa/3h` | 3-hour MSLP change (isallobars); negative indicates deepening / pressure falls, positive indicates rises / ridging. |

## Temperature, moisture and freezing altitudes

| Slug | Models | Units | Description |
| :--- | :--- | :--- | :--- |
| `t500` | `aigfs`, `aifs` | `°C` | 500 hPa air temperature with Z500 contours and a dashed `-30 °C` upper cold-pool isotherm. |
| `t850` | `aigfs`, `aifs`, `ifs-hd`, `ukmo`, `icon-eu` | `°C` | 850 hPa air temperature (~1.5 km ASL) with bold `0 °C` isotherm. |
| `t925` | `ifs-hd`, `ukmo`, `icon-eu` | `°C` | 925 hPa air temperature (~750 m ASL). |
| `t2m` | `aigfs`, `aifs`, `ifs-hd`, `ukmo`, `icon-eu` | `°C` | Screen-level air temperature (`2 m` NOAA/ECMWF/ICON-EU, `1.5 m` UKMO) with `0 °C` frost contour. |
| `tw2m` | `ifs-hd`, `ukmo`, `icon-eu` | `°C` | Screen-level isobaric wet-bulb temperature, solved from `Lv(Tw)*(ws(Tw) - w) = (cpd + cpv*w)*(T - Tw)`; accounts for evaporative cooling in precipitation. |
| `td2m` | `ifs-hd`, `ukmo`, `icon-eu` | `°C` | Screen-level dewpoint temperature (Magnus formula, Alduchov & Eskridge 1996 coefficients). |
| `rh2m` | `ifs-hd`, `ukmo`, `icon-eu` | `%` | Screen-level relative humidity with `70%` and `90%` contours. |
| `theta_e850` | `ifs-hd`, `ukmo`, `icon-eu` | `°C` | 850 hPa equivalent potential temperature (Bolton 1980, Eqs. 24 and 39), combining sensible and latent heat to trace air masses and fronts. |
| `freezing_level` | `ifs-hd`, `ukmo`, `icon-eu` | `m ASL` | Top-down `0 °C` isotherm height across 400-1000 hPa (anchored at screen level where 1000 hPa sits above ground, and extrapolated to sea level where it lies below terrain). |
| `wet_bulb_zero` | `ifs-hd`, `ukmo`, `icon-eu` | `m ASL` | Height where wet-bulb temperature reaches `0 °C` (assuming constant mixing ratio below terrain, bounded by `0 <= WBZ <= freezing_level`); tracks the snow level better than freezing level in dry air. |

## Stratosphere

| Slug | Models | Units | Description |
| :--- | :--- | :--- | :--- |
| `polar_vortex_10hpa` | `aifs` | `°C`, `dam`, `km/h` | Northern Hemisphere (`20°N-90°N`, `arctic_polar` view) 10 hPa temperature, Z10 contours (32 dam), wind vectors (`>= 30 / 90 / 160 km/h`), plus WMO SSW diagnostics: zonal-mean zonal wind at `60°N` (`ū(60°N)` in m/s) and polar-cap (`60-90°N`) mean temperature. |

## Climate anomalies (vs. ERA5 1990-2019)

Computed against the 6-hourly ERA5 1990-2019 climatology built by `build_era5_1990_2019_clim.py` (`K = 5` annual harmonics from WeatherBench2).

| Slug | Models | Units | Description |
| :--- | :--- | :--- | :--- |
| `z500_anom` | `aifs` | `dam` | 500 hPa geopotential height anomaly with total Z500 contours. |
| `t850_anom` | `aifs` | `°C` | 850 hPa temperature anomaly with T850 contours. |
| `t2m_anom` | `aifs` | `°C` | 2 m air temperature anomaly with T2m contours. |

## Precipitation and snow

Snowfall fields are reported as Snowfall Water Equivalent (`SWE`), where `1 mm SWE = 1 kg/m²` of liquid water (roughly 1 cm of snow at a 10:1 density ratio, though actual depth varies with temperature).

| Slug | Models | Units | Description |
| :--- | :--- | :--- | :--- |
| `precip6h_mslp` | `aigfs`, `aifs` | `mm/6h` | 6-hour accumulated total precipitation with MSLP isobars. |
| `precip_mslp` | `ifs-hd`, `ukmo`, `icon-eu` | `mm` | Short-period precipitation matching model/view cadence with MSLP isobars: `ukmo` (`1 h` 1-48 h, `3 h` 51-96 h, `6 h` 102-120 h on Greece views; `3 h` 3-72 h, `6 h` 78-144 h on Europe/EA), `ifs-hd` (`3 h` 3-120 h, `6 h` 126-360 h), `icon-eu` (`1 h` 1-48 h, `3 h` 51-120 h). |
| `precip_6h_mslp` | `ifs-hd`, `ukmo`, `icon-eu` | `mm/6h` | Fixed 6-hour accumulated precipitation with MSLP isobars on 6-hourly steps (`+6 h, +12 h, +18 h, ...`; valid at `00/06/12/18Z`, no `1 h`/`3 h` intermediate steps). |
| `precip24h` | `aigfs`, `aifs` | `mm/24h` | Rolling 24-hour accumulated precipitation. |
| `precip_24h` | `ifs-hd`, `ukmo`, `icon-eu` | `mm/24h` | Rolling 24-hour accumulated precipitation. |
| `accum_precip` | `aigfs`, `aifs`, `ifs-hd`, `ukmo`, `icon-eu` | `mm` | Cumulative precipitation from `0 h` to the forecast step. |
| `snow6h` | `aifs` | `mm/6h` SWE | 6-hour snowfall water equivalent. |
| `snow24h` | `aifs` | `mm/24h` SWE | Rolling 24-hour snowfall water equivalent. |
| `accum_snow` | `aifs` | `mm` SWE | Cumulative snowfall water equivalent from `0 h` to the forecast step. |
| `snow_depth` | `ifs-hd`, `ukmo`, `icon-eu` | `mm` SWE | Ground snowpack water equivalent (masked `< 0.5 mm`). |
| `dswe_24h` | `ifs-hd`, `ukmo`, `icon-eu` | `mm/24h` SWE | 24-hour change in ground snowpack (`+` new accumulation, `-` melt/compaction; `|ΔSWE| < 0.5 mm` masked). |

## Wind, gusts and upper-air flow

| Slug | Models | Units | Description |
| :--- | :--- | :--- | :--- |
| `wind10m` | `aigfs`, `aifs`, `ifs-hd`, `ukmo`, `icon-eu` | `km/h` | 10 m wind speed (with Beaufort scale markers on the colorbar) and direction arrows for winds `>= 1 km/h`. |
| `gust10m` | `ifs-hd` | `km/h` | Maximum 10 m wind gust over the preceding interval (`1 h` for 3-90 h, `3 h` for 93-120 h, `6 h` for 126-360 h; Beaufort scale markers, 62/89 km/h contours). |
| `gust6h_max` | `ukmo`, `icon-eu` | `km/h` | Maximum 10 m wind gust over the preceding 6 hours (native 6 h field in `ukmo`; rolling 6 h max from hourly `VMAX_10M` in `icon-eu`). |
| `wind850` | `ifs-hd`, `ukmo`, `icon-eu` | `km/h` | 850 hPa wind speed and streamlines. |
| `wind700` | `ifs-hd`, `ukmo`, `icon-eu` | `km/h` | 700 hPa wind speed and streamlines. |
| `wind500` | `ifs-hd`, `ukmo`, `icon-eu` | `km/h` | 500 hPa wind speed, streamlines, and Z500 contours. |
| `wind_850_500` | `ifs-hd`, `ukmo`, `icon-eu` | `km/h` | Hydrostatic mass-weighted mean wind across 850-500 hPa (50 hPa trapezoidal integration); approximates convective cell steering flow. |
| `jet300` | `aigfs`, `aifs`, `ifs-hd`, `ukmo`, `icon-eu` | `km/h` | 300 hPa jet stream speed (shaded `>= 90 km/h`) with Z500 contours and jet-core arrows (`>= 110 km/h`). |

## Upper-air humidity and column moisture

| Slug | Models | Units | Description |
| :--- | :--- | :--- | :--- |
| `rh850` | `ifs-hd`, `ukmo`, `icon-eu` | `%` | 850 hPa relative humidity and streamlines. |
| `rh700` | `ifs-hd`, `ukmo`, `icon-eu` | `%` | 700 hPa relative humidity and streamlines. |
| `rh500` | `ifs-hd`, `ukmo`, `icon-eu` | `%` | 500 hPa relative humidity and streamlines. |
| `rh_850_500` | `ifs-hd`, `ukmo`, `icon-eu` | `%` | Hydrostatic mass-weighted mean relative humidity across 850-500 hPa with mean streamlines. |
| `tcwv` | `ifs-hd` | `mm` | Total column water vapour (precipitable water, PWAT; `1 kg/m² = 1 mm`) with 10 mm contours and dashed `35 mm` moisture-plume contour. |

## Convection, instability and wind shear

| Slug | Models | Units | Description |
| :--- | :--- | :--- | :--- |
| `mlcape` | `ukmo`, `icon-eu` | `J/kg` | Mixed-layer CAPE (lowest 500 m in `ukmo`, lowest 50 hPa in `icon-eu`; masked `< 25 J/kg`). |
| `mucape` | `ifs-hd` | `J/kg` | Most-unstable parcel CAPE from the lowest 350 hPa (masked `< 25 J/kg`). |
| `mlcin` | `ukmo`, `icon-eu` | `J/kg` | Mixed-layer CIN (lowest 500 m in `ukmo`, lowest 50 hPa in `icon-eu`; negative values, grey where no LFC exists). |
| `htop_con` | `icon-eu` | `km MSL` | Convective cloud top height from the ICON-EU convection scheme (unshaded where no convective cloud or `< 1 km`). |
| `lpi_con_max` | `icon-eu` | `J/kg` | Lightning Potential Index inside the `0 °C` to `-20 °C` charging zone (analysis at `0 h`, `1 h` max `1-48 h`, `3 h` max `51-120 h`; masked `< 0.5 J/kg`). |
| `lapse_700_500` | `ifs-hd`, `ukmo`, `icon-eu` | `°C/km` | 700-500 hPa mid-level temperature lapse rate (`-dT/dz`). |
| `lapse_850_500` | `ifs-hd`, `ukmo`, `icon-eu` | `°C/km` | 850-500 hPa temperature lapse rate (`-dT/dz`). |
| `shear_0_1km` | `ifs-hd`, `ukmo`, `icon-eu` | `m/s` | Low-level bulk wind shear `|V(1 km AGL) - V(10 m)|`, with dashed contour at `10 m/s` (~19 kt). |
| `shear_0_3km` | `ifs-hd`, `ukmo`, `icon-eu` | `m/s` | Lower-mid bulk wind shear `|V(3 km AGL) - V(10 m)|`, with dashed contour at `15 m/s` (~29 kt). |
| `shear_0_6km` | `ifs-hd`, `ukmo`, `icon-eu` | `m/s` | Deep-layer bulk wind shear `|V(6 km AGL) - V(10 m)|`, with dashed contour at `20 m/s` (~39 kt). |

## Dynamics (vorticity, advection and vertical motion)

| Slug | Models | Units | Description |
| :--- | :--- | :--- | :--- |
| `vort850` | `ifs-hd`, `ukmo`, `icon-eu` | `10⁻⁵ s⁻¹` | 850 hPa spherical relative vorticity `ζ` with streamlines (positive is cyclonic in the Northern Hemisphere). |
| `vort700` | `ifs-hd`, `ukmo`, `icon-eu` | `10⁻⁵ s⁻¹` | 700 hPa spherical relative vorticity `ζ` with streamlines. |
| `vort500` | `ifs-hd`, `ukmo`, `icon-eu` | `10⁻⁵ s⁻¹` | 500 hPa spherical relative vorticity `ζ` with streamlines. |
| `tadv_850` | `ifs-hd`, `ukmo`, `icon-eu` | `K/h` | Horizontal 850 hPa temperature advection `-V · ∇T` (positive = warm advection, negative = cold advection). |
| `pva_500` | `ifs-hd`, `ukmo`, `icon-eu` | `10⁻⁹ s⁻²` | Smoothed 500 hPa absolute vorticity advection `-V · ∇(ζ + f)` (positive = PVA / synoptic ascent forcing, negative = NVA / subsidence forcing). |
| `vv850` | `ifs-hd`, `ukmo`, `icon-eu` | `cm/s` | 850 hPa geometric vertical velocity `w` (`+` upward motion, `-` subsidence; native in `ukmo`, derived hydrostatically from `ω` as `-ω*Rd*Tv/(p*g)` in `ifs-hd` and `icon-eu`). |
| `vv700` | `ifs-hd`, `ukmo`, `icon-eu` | `cm/s` | 700 hPa geometric vertical velocity `w` (`+` upward motion, `-` subsidence). |
| `vv500` | `ifs-hd`, `ukmo`, `icon-eu` | `cm/s` | 500 hPa geometric vertical velocity `w` (`+` upward motion, `-` subsidence). |

## Clouds, fog, visibility, radiation and terrain

| Slug | Models | Units | Description |
| :--- | :--- | :--- | :--- |
| `total_cloud` | `ifs-hd`, `ukmo`, `icon-eu` | `%` | Total cloud cover fraction. |
| `low_cloud` | `ifs-hd`, `ukmo`, `icon-eu` | `%` | Low-level cloud fraction. |
| `medium_cloud` | `ifs-hd`, `ukmo`, `icon-eu` | `%` | Mid-level cloud fraction. |
| `high_cloud` | `ifs-hd`, `ukmo`, `icon-eu` | `%` | High-level cloud fraction. |
| `convective_cloud` | `ukmo` | `%` | Convective cloud cover fraction. |
| `cloud_below_1000ft` | `ukmo` | `%` | Cloud fraction with base below 1000 ft AGL. |
| `fog` | `ukmo`, `icon-eu` | `%` | Surface fog fraction (native `1.5 m` in `ukmo`; model level 74 ~10 m `CLC` with DWD `WW` fog `45` and freezing-fog `48` contours in `icon-eu`). |
| `visibility` | `ukmo`, `icon-eu` | `km` | Surface horizontal visibility with dashed `1.0 km` WMO fog contour (native `1.5 m` in `ukmo`; derived from level-74 `QC`/`QI`/`CLC`, 2 m RH and precip rate via Stoelinga-Warner / Kasten-Hanel in `icon-eu`). |
| `solar` | `ifs-hd`, `ukmo`, `icon-eu` | `W/m²` | Surface downwelling shortwave irradiance (instantaneous in `ukmo`, interval mean in `ifs-hd` and `icon-eu`; `< 5 W/m²` unshaded). |
| `topography` | `ifs-hd`, `ukmo`, `icon-eu` | `m ASL` | Static model orography (rendered once per run at step 0). |

## Ensemble products (`hgefs`, `aifs-ens` and `ifs-ens`)

Ensemble probabilities are masked below `5%`.

| Slug | Models | Units | Description |
| :--- | :--- | :--- | :--- |
| `z500_mslp_mean` | `hgefs`, `aifs-ens`, `ifs-ens` | `dam`, `hPa` | Ensemble mean Z500 and MSLP. |
| `t500_mean` | `hgefs`, `aifs-ens`, `ifs-ens` | `°C` | Ensemble mean 500 hPa temperature and Z500 contours. |
| `t850_mean` | `hgefs`, `aifs-ens`, `ifs-ens` | `°C` | Ensemble mean 850 hPa temperature. |
| `t2m_mean` | `hgefs`, `aifs-ens`, `ifs-ens` | `°C` | Ensemble mean 2 m air temperature. |
| `precip6h_mean` | `hgefs`, `aifs-ens`, `ifs-ens` | `mm/6h` | Ensemble mean 6-hour precipitation with mean MSLP isobars. |
| `precip24h_mean` | `hgefs`, `aifs-ens`, `ifs-ens` | `mm/24h` | Ensemble mean rolling 24-hour precipitation. |
| `accum_precip_mean` | `hgefs`, `aifs-ens`, `ifs-ens` | `mm` | Ensemble mean cumulative precipitation from `0 h`. |
| `snow6h_mean` | `aifs-ens`, `ifs-ens` | `mm/6h` SWE | Ensemble mean 6-hour snowfall water equivalent. |
| `snow24h_mean` | `aifs-ens`, `ifs-ens` | `mm/24h` SWE | Ensemble mean rolling 24-hour snowfall water equivalent. |
| `accum_snow_mean` | `aifs-ens`, `ifs-ens` | `mm` SWE | Ensemble mean cumulative snowfall water equivalent from `0 h`. |
| `z500_anom_mean` | `aifs-ens`, `ifs-ens` | `dam` | Ensemble mean Z500 anomaly vs. ERA5 1990-2019. |
| `t850_anom_mean` | `aifs-ens`, `ifs-ens` | `°C` | Ensemble mean T850 anomaly vs. ERA5 1990-2019. |
| `t2m_anom_mean` | `aifs-ens`, `ifs-ens` | `°C` | Ensemble mean T2m anomaly vs. ERA5 1990-2019. |
| `z500_spread` | `hgefs`, `aifs-ens`, `ifs-ens` | `dam` | Ensemble standard deviation of Z500 over mean Z500 contours. |
| `t850_spread` | `hgefs`, `aifs-ens`, `ifs-ens` | `°C` | Ensemble standard deviation of 850 hPa temperature over mean T850 contours. |
| `mslp_spread` | `hgefs`, `aifs-ens`, `ifs-ens` | `hPa` | Ensemble standard deviation of MSLP over mean MSLP isobars. |
| `precip24h_prob` | `aifs-ens`, `ifs-ens` | `%` | Probability of 24 h precipitation `>= 1, 10, 25, 50 mm` (`ge1mm`, `ge10mm`, `ge25mm`, `ge50mm`) with mean MSLP contours. |
| `frost_prob` | `aifs-ens`, `ifs-ens` | `%` | Probability of `T2m < 0 °C` with dashed mean `0 °C` contour. |
| `wind10m_prob` | `aifs-ens`, `ifs-ens` | `%` | Probability of 10 m wind `>= 10 m/s` (`36 km/h`, `ge10ms`) and `>= 15 m/s` (`54 km/h`, `ge15ms`) with mean MSLP contours. |
| `t850_anom_prob` | `ifs-ens` | `%` | Probability of 850 hPa temperature standardized anomaly against ECMWF IFS M-climate (`00Z`/`12Z` only, 12-hourly `+12 h` to `+360 h`): `< -1σ` (`lt_1s`), `< -1.5σ` (`lt_1p5s`), `> +1σ` (`gt_1s`), and `> +1.5σ` (`gt_1p5s`), with ensemble mean T850 contours. |
