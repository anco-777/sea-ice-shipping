# Nearshore sea ice and commercial shipping at global seaports

This repository accompanies *Nearshore sea-ice retreat and commercial shipping responses across global seaports*.

**[Download the offline replication package v1.0.0](https://github.com/anco-777/sea-ice-shipping/releases/download/v1.0.0/Sea_Ice_Shipping_Replication_v1.0.0.zip)** (146,238,594 bytes) · [Release notes and assets](https://github.com/anco-777/sea-ice-shipping/releases/tag/v1.0.0)

Choose the named ZIP under **Assets** for the complete statistical workflow. The green **Code** button and GitHub’s automatic source archives contain the repository snapshot only.

## Reproduce the statistical results

Extract the outer ZIP into a writable folder. Leave the seven archives in `inputs/` compressed. Use a fresh 64-bit Python 3.12 environment and run the following commands from the folder containing `reproduce.py`.

```sh
python -m pip install -r requirements.txt
python reproduce.py --out build
```

Use a new output folder for each run. The analysis works offline after dependency installation. Check `build/summary.json` for `"status": "PASS"`.

| Output | What to check |
| --- | --- |
| `build/tables/regenerated/` | 65 newly calculated tables across the R39, R40 and R41 analyses |
| `build/regenerated_checks.csv` | Comparisons of the recalculated tables with the frozen results |
| `build/independent/` | Independent estimates of sea-ice trends, monthly regressions, paired contrasts and rolling forecasts |
| `build/extensions/` | Event selection, cargo windows, fleet effects, forecast scores and conditional scenarios |

The release bundles the R41 programs and curated inputs from R37, history, era, ice23, event24 and wave25. Replication starts with archived port-level observations, extracted grids and the study registry. The package README explains the analysis. See `CHECKS.md` for the scope of the independent calculations and `DATA_SOURCES.md` for attribution and reuse terms.

### Release ZIP SHA-256

```text
0795dfbfd77dd9387cee72994e3312081143eb228e05eec0c47227563e08afbf
```

## Reproduce the figures

For the statistical workflow plus all four main and five supplementary figures in English and Chinese, run `python reproduce.py --out complete --figures`. The default Windows fonts are Arial and Microsoft YaHei. On other systems, specify regular and bold TrueType fonts for both languages as described in the package README.

Both languages use the same 22 plotting tables. The Source Data check covers 3,262 numerical cells in `source_data/Source_Data.xlsx`. The field dictionary is in the same directory.

To redraw the figures alone after installing the release dependencies, run the following commands. Add `--regular` and `--bold` font paths to each drawing command as needed.

```sh
python figures/draw_all_en.py --out build/en
python figures/verify_figures.py build/en
python verify_release.py --redrawn build/en/series.json
python figures/draw_all.py --out build/zh
python figures/verify_figures.py build/zh
python figures/verify_series.py build/zh/series.json
```

## Original figure package

The [original candidate ZIP](./Sea_Ice_Shipping_GitHub_Candidate.zip?raw=true) (1,125,228 bytes) remains available for provenance and figure-only use. Its statistical runner expects the earlier archive hashes. For statistical replication, use the matching code and inputs bundled in v1.0.0.

Original ZIP SHA-256

```text
700dfe6e51d042bb5c1f1a974c759c633c08a3c9541a9f7ec8930bce834952dd
```

## Data sources

The study uses IMF PortWatch, Copernicus Marine, ERA5, CMIP6 and other products documented in the manuscript and supplementary information. The map layer comes from [Natural Earth](https://www.naturalearthdata.com/downloads/50m-physical-vectors/50m-land/). Original data remain subject to the providers’ terms. The archive excludes manuscripts, private correspondence and raw vessel-level AIS messages.
