# GeoAI Data Pipelines: Open Teaching Notebooks

Hands-on notebooks showing where DuckDB fits in a GeoAI workflow. The repo has three notebooks, so you can start with no accounts at all.

| Option | Notebook | What you need | Run it |
|---|---|---|---|
| **A. Open source only** | `geoai_open_duckdb_pipeline.ipynb` | DuckDB and open data. No accounts, no tokens, no paid services | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bhedquist-geo/geoai-data-pipelines/blob/main/geoai_open_duckdb_pipeline.ipynb) |
| **B. Cloud version** | `geoai_motherduck_pipeline.ipynb` | Free MotherDuck account. Optional: Earth Engine and BigQuery | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bhedquist-geo/geoai-data-pipelines/blob/main/geoai_motherduck_pipeline.ipynb) |
| **C. Real data (Overture buildings)** | `geoai_overture_medallion_pipeline.ipynb` | DuckDB and an internet connection. No accounts, no tokens, no paid services | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bhedquist-geo/geoai-data-pipelines/blob/main/geoai_overture_medallion_pipeline.ipynb) |

**Quick start:** open Option A in Colab and choose *Runtime > Run all*. For Option C, first uncomment the `pip install` line in the setup cell, run it, and restart the session, since it needs DuckDB 2.x.

![Map from Option C: Overture building footprints by county around Kingsville, Texas](docs/overture_map.png)

*Output from Option C: buildings by county in the study area around Kingsville, Texas, with a sample of building locations, from Overture Maps. © OpenStreetMap contributors, Overture Maps Foundation.*

Start with Option A. Move to Option B when you want shared, cloud-hosted databases or a real Earth Engine / BigQuery export. Option C keeps the open-source-only rules of Option A but starts from real data: Overture Maps building footprints read from a public S3 bucket, with explicit quality gates in the silver layer.

**Core idea:** keep large imagery in raster tools (Google Earth Engine, COG, Zarr). Reduce it to vector and tabular results (zonal statistics, point samples, features). Then use SQL for joins, validation, aggregation and sharing.

```
Earth Engine (rasters) → BigQuery / Databricks (optional) → DuckDB / MotherDuck
 reduceRegions            Export.table.toBigQuery            bronze → silver → gold → GeoParquet
```

## What's in this folder

| File | Description |
|---|---|
| `geoai_open_duckdb_pipeline.ipynb` | Option A: open-source-only pipeline (DuckDB, local, no credentials) |
| `geoai_motherduck_pipeline.ipynb` | Option B: the MotherDuck / Earth Engine / BigQuery notebook (26 cells, no saved outputs) |
| `geoai_overture_medallion_pipeline.ipynb` | Option C: Overture buildings from public S3 through bronze, silver (gates that stop the pipeline) and gold (DuckDB, local, no credentials) |
| `.gitignore` | Blocks credentials, keys, tokens and local data files from being committed |
| `.pre-commit-config.yaml` | Automatically clears notebook outputs before each commit (see below) |

## What you need

**Option A (open source only):** Python 3.10+ with `duckdb`, `geopandas`, `matplotlib`, `pyarrow`. Nothing else.

**Option C (Overture buildings):** the same packages as Option A, an internet connection and `duckdb` 2.0.1 (tested; the notebook stops with a clear message on older versions) (DuckDB reads the data directly from a public S3 bucket; no AWS account is needed).

**Option B (cloud):**

- Python 3.10+ with `duckdb` 2.0.1 or newer (MotherDuck requires a matching version), `geopandas`, `matplotlib`, `pyarrow`
- A free [MotherDuck](https://motherduck.com) account and an access token, set as an environment variable (never paste it into the notebook):

  ```bash
  export motherduck_token="YOUR_TOKEN"
  ```

- Optional, for the real-data version: an Earth Engine account and a Google Cloud project with BigQuery enabled

## What the notebooks cover

The list below describes Option B (cloud). Option A covers the same bronze, silver and gold stages in a local, in-memory DuckDB, then adds a "Try your own town" section where you enter a longitude and latitude and follow that county through every stage.

1. Where each tool fits (Earth Engine, BigQuery, Databricks, DuckDB, MotherDuck)
2. Earth Engine: reducing imagery to a county-level table (reference code)
3. Creating an isolated demo database in MotherDuck
4. Bronze layer: Texas county polygons (from a public GeoJSON) and monthly zonal statistics
5. Silver layer: validation checks and quality flags
6. Gold layer: county summary, point-in-polygon queries, and a spatial function argument-order gotcha
7. Exporting to GeoParquet and mapping the result
8. Exercises and cleanup

## What is tested, and what is not

| Part | Status |
|---|---|
| Option C: all cells (Overture notebook) | Run end to end on December 14, 2026, in Google Colab with DuckDB 2.0.1 (release 2026-11-18.0, Kingsville study area, 17,804 buildings, all 8 gates passed, 0 unmatched between silver and gold). Both failure tests run on December 12, 2026: `BREAK = "swap"` stopped silver at `inside_study_area` and `area_rows_reached`, and `BREAK = "nulls"` stopped it at `null_or_empty_geometry`, as designed. Needs DuckDB 2.x; not retested on 1.3.2 |
| Option A: all cells (open DuckDB notebook) | Run end to end on December 10, 2026, in Google Colab, including the "Try your own town" section (Kingsville and Lubbock tested). Rerun December 14, 2026, with DuckDB 1.3.2 |
| Option B: MotherDuck steps (sections 3 to 6) | SQL run successfully on a MotherDuck account, October 2026 |
| Option B: Python cells (connect, GeoParquet export, map) | Run end to end on December 10, 2026, in Google Colab with DuckDB 2.0.1 |
| Option B: Earth Engine export (section 2) | Reference code only. Check against current Earth Engine docs |
| Option B: BigQuery / Databricks attach (section 4c) | Optional and untested. Community extension support may differ between local DuckDB and MotherDuck |

## Important: Options A and B use synthetic data

Option C uses real Overture Maps data (see the notebook for the release and the attribution and licensing link). In Options A and B, the monthly NDVI and precipitation values are a **synthetic stand-in** (tagged `SYNTHETIC_DEMO`) so the notebook runs without Earth Engine access. They follow a simple west-to-east gradient and a seasonal cycle. **They are not real measurements and should not be used for analysis.** Replace section 4b with a real export when you are ready.

County polygons (all three notebooks) come from a public GeoJSON file of US counties, filtered to Texas (254 counties).

## Credentials and privacy

If you adapt these notebooks to your own Earth Engine, BigQuery or MotherDuck accounts, keep your private information out of any public copy:

- **Log in locally, never in the notebook.** Run `earthengine authenticate` and `gcloud auth application-default login` on your own computer, and set `motherduck_token` as an environment variable. These store credentials outside the repository.
- **Never commit secrets.** That includes tokens, `.env` files, service-account JSON keys and database files. The included `.gitignore` blocks the common ones, but it is a safety net, not a guarantee.
- **Use placeholders.** Keep `YOUR_PROJECT` in shared notebooks. A project ID is not a password, but it does identify your account.
- **Clear notebook outputs before committing.** Saved outputs can reveal project IDs, account emails, file paths and data. To do this automatically, run these once in your clone:

  ```bash
  pip install pre-commit nbstripout
  pre-commit install
  ```

  After that, outputs are stripped from notebooks every time you run `git commit`.
- **Know the limits.** The hook only runs when you commit with Git on your computer. Uploading a file through the GitHub website skips it, so clear outputs first (Jupyter: *Edit > Clear Outputs of All Cells*).
- **Keep real research data out.** Use only synthetic or public data in public repositories. Keep unpublished research in a private repository.
- **If a secret is ever committed, revoke it immediately** in Google Cloud, Earth Engine or MotherDuck. Deleting the file is not enough, because it remains in the repository history.

## Notes

- All tables are created in a separate `geoai_pipeline_demo` database. The last notebook cell shows how to drop it.
- Spatial functions generally take `(lon, lat)`, but `ST_Distance_Spheroid` expects `(lat, lon)`. Passing the wrong order returns `NaN` with no error. The notebook demonstrates this.

## License

This repository is released under the MIT License (see LICENSE). You are welcome to clone, fork, and adapt the notebooks for teaching and learning.
