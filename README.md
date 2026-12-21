# Nearshore sea ice and commercial shipping at global seaports

This repository accompanies *Nearshore sea-ice retreat and commercial shipping responses across global seaports*. It contains the Python analysis modules, plotting scripts and derived data for the four main figures and five supplementary figures.

**[Download the complete replication package](./Sea_Ice_Shipping_GitHub_Candidate.zip?raw=true)** (1,125,228 bytes)

The ZIP preserves the original snapshot of 21 December 2026. The word “Candidate” in its filename and the private status in its internal README describe the packaging stage. This repository makes that snapshot public without changing its contents.

Archive SHA-256

```text
700dfe6e51d042bb5c1f1a974c759c633c08a3c9541a9f7ec8930bce834952dd
```

## Check the data

Extract the ZIP, keep its directory structure and run the following commands from the extracted directory in a fresh Python 3.12 environment.

```sh
python -m pip install -r figures/requirements.txt openpyxl==3.1.5
python verify_release.py
```

The verifier checks 55 files against the manifest and compares 3,262 numerical values with `source_data/Source_Data.xlsx`. The field dictionary is in the same directory.

## Reproduce the figures

Both languages use the same 22 derived tables and Natural Earth land polygons. These commands use the default Windows fonts. On other systems, pass `--regular` and `--bold` to each drawing script with paths to suitable TrueType fonts.

```sh
python figures/draw_all_en.py --out build/en
python figures/verify_figures.py build/en
python verify_release.py --redrawn build/en/series.json
python figures/draw_all.py --out build/zh
python figures/verify_figures.py build/zh
python figures/verify_series.py build/zh/series.json
```

## Reproduce the statistical results

The plotting data are included. Full statistical replication also requires the frozen R41 archive and six historical input archives. Obtain authorized copies separately and place them, still compressed, in `inputs/` under the extracted directory.

- `R41_研究复核与离线复算包.zip`
- `R37.zip`, `history.zip`, `era.zip`, `ice23.zip`, `event24.zip` and `wave25.zip`

Use a separate Python 3.12 environment and a new output directory.

```sh
python -m pip install -r statistics/requirements.txt
python statistics/run_all.py --bundle inputs/R41_研究复核与离线复算包.zip --inputs inputs --no-figures --out build/tables
```

The runner checks the inputs and executes the frozen analysis in R41. The selected source modules under `statistics/modules/` are also included for inspection.

## Data sources

The study uses IMF PortWatch, Copernicus Marine, ERA5, CMIP6 and other products documented in the manuscript and supplementary information. The map layer comes from [Natural Earth](https://www.naturalearthdata.com/downloads/50m-physical-vectors/50m-land/). Original data remain subject to the providers’ terms. The archive excludes manuscripts, private correspondence and raw vessel-level AIS messages.
