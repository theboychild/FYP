# Local traffic datasets

## METR-LA and PEMS-BAY

These are public research benchmark datasets for traffic forecasting. They cover Los Angeles and the San Francisco Bay Area, respectively; **they are not Kampala traffic data**. Use them to prototype ingestion, preprocessing, and forecasting only, and label their geography in any results.

The files are distributed in HDF5 format by the [DCRNN project](https://github.com/liyaguang/DCRNN#data-preparation), which describes each file as a pandas DataFrame:

- `raw/metr-la.h5` — METR-LA, 57,038,056 bytes.
- `raw/pems-bay.h5` — PEMS-BAY, 135,930,936 bytes.

The DCRNN README links to the [shared Google Drive folder](https://drive.google.com/drive/folders/10FOTa6HXPqX8Pf5WRoRwcFnW9BrNZEIX). Downloaded on 2026-12-23. SHA-256 checksums:

| File | SHA-256 |
|---|---|
| `metr-la.h5` | `64784b76d6fb8ec9bff4b6decaFB354da2bb37840468fdccee5044e511277c05` |
| `pems-bay.h5` | `65d69fb0a2323dba9867179eb7af47c8b814186bc459ff0a4937d21614153c8f` |

The files were not accompanied by a clear redistribution licence in the source checked. Keep originals and generated exports local; do not commit, publish, or redistribute them until the dataset terms are confirmed.

## Local layout

```text
data/
  README.md
  raw/          # downloaded source files; ignored by Git
  processed/    # optional CSVs/derived files; ignored by Git
```

Keep the original HDF5 files unchanged. Any CSV exports belong in `processed/` and should record the source file, export date, columns, and conversion method. CSV exports are derived copies, not the original distribution.

## Provenance checklist

Before using a dataset in a report or sharing outputs, record:

- source and acquisition date;
- licence/permission and redistribution terms;
- geographic and temporal coverage;
- target variable, units, and timestamp interpretation;
- preprocessing and train/validation/test time ranges.

Request local observations from KCCA, UNRA, UBOS, or an approved research partner before claiming Kampala-specific forecasting performance.
