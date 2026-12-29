# europe-weather-maps

Scripts that pull open forecast fields from numerical (NWP), AI and ensemble weather models over HTTP byte-range requests and direct downloads, then render synoptic and regional maps for Europe, the Euro-Atlantic sector, Greece and the northern hemisphere polar cap.

<table>
  <tr>
    <td width="50%"><img src="docs/samples/polar_vortex_10hpa.png" alt="10 hPa polar vortex"></td>
    <td width="50%"><img src="docs/samples/ifs_hd_z500_mslp_euro_atlantic.png" alt="Euro-Atlantic 500 hPa geopotential and MSLP"></td>
  </tr>
  <tr>
    <td><sub><b>10 hPa polar vortex</b> (<code>polar_vortex_10hpa</code>): temperature, geopotential and wind. ECMWF AIFS Single, run 2026-12-09 18Z, +24 h.</sub></td>
    <td><sub><b>500 hPa geopotential &amp; MSLP</b> (<code>z500_mslp</code>), Euro-Atlantic. ECMWF IFS 0.1 deg, run 2026-12-12 00Z, +24 h.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/samples/rh850_europe.png" alt="850 hPa relative humidity and streamlines"></td>
    <td width="50%"><img src="docs/samples/aifs_ens_precip24h_prob.png" alt="24 h precipitation probability from AIFS-ENS"></td>
  </tr>
  <tr>
    <td><sub><b>850 hPa relative humidity</b> (<code>rh850</code>) with streamlines; grey is below model terrain. UKMO Global 10 km, run 2026-12-02 00Z, +24 h.</sub></td>
    <td><sub><b>Probability of 24 h precipitation &ge; 10 mm</b> (<code>precip24h_prob</code>), 51 members. ECMWF AIFS-ENS, run 2026-12-09 18Z, +24-48 h.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/samples/wet_bulb_zero_greece.png" alt="Wet-bulb zero level over Greece"></td>
    <td width="50%"><img src="docs/samples/icon_eu_t2m_north_greece.png" alt="2 m temperature over Northern Greece"></td>
  </tr>
  <tr>
    <td><sub><b>Wet-bulb zero level</b> (<code>wet_bulb_zero</code>) over Greece. UKMO Global 10 km, run 2026-12-02 00Z, +24 h.</sub></td>
    <td><sub><b>2 m air temperature</b> (<code>t2m</code>) over Northern Greece. DWD ICON-EU ~6.5 km, run 2026-12-13 12Z, +24 h.</sub></td>
  </tr>
</table>

## About

Developed for the model-maps section of [Meteokav.gr](https://meteokav.gr), a weather website for Kavala and Northern Greece.

## Models

- **NOAA AIGFS & HGEFS** (`generate_noaa_europe_gallery.py`): 0.25 deg GRIB2 fields from NOAA NOMADS. AIGFS AI deterministic (0-384 h) and HGEFS 62-member hybrid ensemble mean/spread (0-240 h) over `europe_zoom`, `euro_atlantic` and `greece_zoom`.
- **ECMWF AIFS Single v2 & AIFS-ENS v2** (`generate_ecmwf_europe_gallery.py`): 0.25 deg GRIB2 fields from ECMWF Open Data. AI deterministic (0-360 h) and 51-member AI ensemble probabilities, mean, spread and anomalies (0-360 h), plus the northern hemisphere 10 hPa polar vortex (`arctic_polar`).
- **ECMWF IFS HRES 0.1 deg** (`generate_ecmwf_hd_gallery.py`): deterministic NWP (0.1 deg GRIB2) across 00/06/12/18Z (0-360 h on 00/12Z; 0-144 h on 06/18Z). 53 parameters over `europe_zoom`, `euro_atlantic`, `greece_zoom` and `north_greece_zoom`.
- **ECMWF IFS-ENS 0.25 deg** (`generate_ecmwf_ens_gallery.py`): 51-member NWP ensemble across all 4 cycles (0-360 h on 00/12Z; 0-144 h on 06/18Z), 20 ensemble products over `europe_zoom`, `euro_atlantic` and `greece_zoom`.
- **UKMO Global 10 km** (`generate_ukmo_hd_gallery.py`): deterministic NWP (00Z/12Z HDF5/NetCDF4, `0.09375 x 0.140625` deg) from the Met Office AWS S3 bucket. 57 parameters over `europe_zoom`, `euro_atlantic` (0-144 h), `greece_zoom` and `north_greece_zoom` (0-120 h).
- **DWD ICON-EU ~6.5 km** (`generate_icon_eu_gallery.py`): regional NWP across 00/06/12/18Z from DWD Open Data (0-120 h: 1 h to 48 h, 3 h to 120 h). 57 parameters over `europe_zoom`, `greece_zoom` and `north_greece_zoom`.

All 92 map slugs, units and definitions are listed in [PARAMETERS.md](PARAMETERS.md).

## Implementation notes

- To avoid pulling full global runs, the UKMO script reads only the `128 x 128` HDF5 chunks covering Europe and Greece over HTTP byte ranges. The ECMWF pipelines parse `.index` files across GCS, `data.ecmwf.int` and AWS S3 mirrors to fetch coalesced GRIB2 byte ranges (and stream `tp`/`sf` member by member for the 51-member ensembles).
- DWD ICON-EU is distributed on a 768,608-cell unstructured icosahedral mesh; fields are remapped to a regular 0.0625 deg grid using precomputed Delaunay barycentric weights cached on disk.
- On pressure-level maps (`ukmo`, `ifs-hd`, `icon-eu`), grid points below the model terrain are masked in grey. Before reprojecting, those cells are filled from the nearest valid native-grid cell so interpolation and streamlines stay free of underground artifacts.
- Wet-bulb temperature is solved with damped Newton-Raphson from the isobaric psychrometric balance, and freezing-level / wet-bulb-zero heights are searched top-down (assuming constant mixing ratio below terrain). Equivalent potential temperature uses Bolton (1980).
- Anomaly maps (`z500_anom`, `t850_anom`, `t2m_anom`) use a 1990-2019 6-hourly ERA5 climatology compressed into 5 annual harmonics per synoptic hour (`build_era5_1990_2019_clim.py`). `t850_anom_prob` in `ifs-ens` uses ECMWF's own M-climate standardized anomaly probabilities from the `enfo-ep` stream (00Z/12Z only).
- Maps default to palette-quantised PNG-8 and are written via temp file + `os.replace`, with file-locked JSON manifests that keep `latest` from rolling back to an older cycle.

## Setup

Requires Python 3.10 or newer.

NOAA, ECMWF (AIFS, IFS 0.1 deg, IFS-ENS) and DWD ICON-EU pipelines (needs `pygrib` / ecCodes):

```bash
pip install -r requirements.txt
```

UKMO pipeline (needs `h5py`):

```bash
pip install -r requirements_ukmo.txt
```

For ECMWF AIFS and IFS-ENS anomaly maps (`Z500`, `T850`, `T2m`), build the local ERA5 1990-2019 climatology once:

```bash
python3 build_era5_1990_2019_clim.py
```

This writes `assets/era5_clim_1990_2019_nh.npz`. Optional header logos (`assets/logo.png`, `assets/sqlogo.png`) and Greek prefecture boundaries (`assets/greece_prefectures.geojson`, toggle off with `--no-prefectures`) are loaded when present; without them the scripts adjust and run normally.

## Usage

```bash
python3 generate_noaa_europe_gallery.py --auto-latest --model both --view all
python3 generate_ecmwf_europe_gallery.py --auto-latest --model both --view all
python3 generate_ecmwf_hd_gallery.py --auto-latest --view all
python3 generate_ecmwf_ens_gallery.py --auto-latest --view all
python3 generate_ukmo_hd_gallery.py --auto-latest --view all
python3 generate_icon_eu_gallery.py --auto-latest --view all
```

Use `--only-fhrs`, `--only-slugs`, `--view` or `--format` (`png8`, `png`, `webp`, `webp_lossless`) for smaller test runs.

## License

Copyright (C) 2026 filipposkasa. The code is released under the [GNU Affero General Public License v3.0](LICENSE).

The license covers the code only. Data and the sample maps keep the terms of their providers:

- **NOAA/NCEP AIGFS and HGEFS:** U.S. Public Domain.
- **ECMWF Open Data (AIFS Single v2, AIFS-ENS v2, IFS HRES 0.1 deg, IFS-ENS):** CC BY 4.0, &copy; ECMWF.
- **UK Met Office Global 10 km:** British Crown copyright, CC BY-SA 4.0. The UKMO sample maps are derived from this data and carry the same license.
- **DWD ICON-EU Open Data:** CC BY 4.0, Deutscher Wetterdienst (DWD). The ICON-EU sample map is derived from this data and carries the same license.
- **ERA5 climatology:** ERA5 reanalysis (Hersbach et al., 2020), Copernicus Climate Change Service (C3S), accessed through WeatherBench2. Free to use with attribution under the Copernicus license. The repository only contains the script that builds the climatology, not the data.
- **Vector layers (`assets/*.geojson`):** derived from Natural Earth (public domain).
