# What is in this folder

A reproducible R pipeline that builds two location variables for the German
optician panel. Start by reading `README.md`, then run `run.R`.

**Code only.** The transaction panel is private. Neither the raw data nor any
output derived from it is included; `run.R` writes all outputs locally to
`output/`, which is `.gitignore`d.

## Files in this repository

| file | what it is |
|---|---|
| `README.md` | how to run it, what the outputs mean, how to scale to a full run, data sources, caveats |
| `run.R` | the pipeline, the only file you run. The SETUP block and `PARAMS` hold every path and setting |
| `codebook.md` | precise definition of every output column: units, algorithm, source, limitations |
| `R/routing_ors.R` | helper: driving time from openrouteservice (used by run.R) |
| `R/competition_t2.R` | helper: 20-min isochrones + ohsome optician counts (used by run.R) |
| `renv.lock` | exact package versions (R 4.4.1; jsonlite, data.table, sf, curl + deps) |
| `data/reference/SOURCE.md` | where the postcode file came from, its licence, and the download date |
| `output/.gitkeep` | keeps the empty output folder, which run.R needs |

## Not included

- **The raw data** (`OpticianDataSample.rda`): set `DATA_FILE` in `run.R`.
- **The outputs** (`t1_distance`, `competition_matrix`, `diagnostics.md`, caches): produced by `run.R`.
- **The postcode polygons** (`data/reference/plz-5stellig.geojson`): download from the mirror in `SOURCE.md`.
- **The API key**: put your own key in `ors_key.txt`; see `README.md`.
