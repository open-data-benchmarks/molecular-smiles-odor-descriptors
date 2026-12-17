# Multi-Label Molecular SMILES & Olfactory Odor Descriptors Dataset

> Chemical SMILES strings mapped to multi-label olfactory scent descriptors for cheminformatics ML — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-4,983-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-17-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`4,983` total rows, `0.1 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/molecular-smiles-odor-descriptors/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `Multi-Labelled_Smiles_Odors_dataset.parquet` | 4,983 | 0.13 MB | [Download Parquet](https://github.com/open-data-benchmarks/molecular-smiles-odor-descripto |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `Multi-Labelled_Smiles_Odors_dataset.parquet` | 4,983 | 0.13 MB | nonStereoSMILES, descriptors, alcoholic, aldehydic, alliaceous |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/molecular-smiles-odor-descriptors/releases/download/v2026.12/Multi-Labelled_Smiles_Odors_dataset.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("Multi-Labelled_Smiles_Odors_dataset.parquet")
```

## Schema Preview (`Multi-Labelled_Smiles_Odors_dataset.parquet`)

| Column | Parquet Type |
| --- | --- |
| `nonStereoSMILES` | `VARCHAR` |
| `descriptors` | `VARCHAR` |
| `alcoholic` | `VARCHAR` |
| `aldehydic` | `VARCHAR` |
| `alliaceous` | `VARCHAR` |
| `almond` | `VARCHAR` |
| `amber` | `VARCHAR` |
| `animal` | `VARCHAR` |
| `anisic` | `VARCHAR` |
| `apple` | `VARCHAR` |
| `apricot` | `VARCHAR` |
| `aromatic` | `VARCHAR` |
| `balsamic` | `VARCHAR` |
| `banana` | `VARCHAR` |
| `beefy` | `VARCHAR` |
| `bergamot` | `VARCHAR` |
| `berry` | `VARCHAR` |
| `bitter` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-smiles-d&utm_source=github&utm_medium=dataset&utm_campaign=molecular-smiles-odor-descriptors) for structured `google_scholar` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset aryanamitbarsainyan/multi-labelled-smiles-odors-dataset and original public platform records) and enriched with reproducible refresh tooling._
