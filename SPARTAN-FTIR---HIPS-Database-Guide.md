# SPARTAN FTIR/HIPS Database Documentation

This document describes the structure and typical usage patterns for the **spartan_ftir_hips.db** file produced by the *lite* builder script (`spartan_db_builder.py`). The database is built from two consolidated spreadsheets only:
* `SPARTAN_FTIR_&_HIPS_FTIR_Batches_3_4_5_SAMPLE.csv`
* `SPARTAN_FTIR_&_HIPS_FTIR_Batches_3_4_5_BLANK.csv`

No other batch‑specific or ETAD‑only files are imported, so each filter appears **exactly once** in the sample table and—when applicable—once in the blank table.

## 1. Schema Overview

```
sites ─┬──< filters ─┬──< ftir_sample_measurements
       │             └─── ftir_blank_measurements
```

| Table | Primary Key | Purpose |
|-------|-------------|---------|
| sites | site_code (TEXT) | Geographic metadata (lat, lon). Stub rows inserted for any new code found in the CSVs. |
| filters | filter_id (TEXT) | One row per collected (or blank) filter; links to site and sample date. |
| ftir_sample_measurements | measurement_id (INTEGER autoinc) | FTIR OC/EC + HIPS Fabs for each sample filter. |
| ftir_blank_measurements | filter_id (TEXT, also FK) | OC/EC + τ for blank filters. Exactly one row per blank. |

## 2. Table Details

### 2.1 Sites Table

The `sites` table contains basic geographic information about each sampling location.

```sql
CREATE TABLE sites (
    site_code TEXT PRIMARY KEY,
    latitude  REAL,
    longitude REAL
);
```

### 2.2 Filters Table

The `filters` table tracks information about each filter used, whether for samples or blanks.

```sql
CREATE TABLE filters (
    filter_id   TEXT PRIMARY KEY,
    site_code   TEXT REFERENCES sites(site_code),
    sample_date DATE,
    filter_type TEXT
);
```

### 2.3 FTIR Sample Measurements Table

The `ftir_sample_measurements` table contains analytical data for each sample filter.

```sql
CREATE TABLE ftir_sample_measurements (
    measurement_id INTEGER PRIMARY KEY AUTOINCREMENT,
    filter_id      TEXT REFERENCES filters(filter_id),
    volume_m3      REAL,
    oc_ftir        REAL,
    oc_ftir_mdl    REAL,
    ec_ftir        REAL,
    ec_ftir_mdl    REAL,
    fabs           REAL,
    fabs_mdl       REAL,
    fabs_uncertainty REAL,
    ftir_batch_id  INTEGER
);
```

### 2.4 FTIR Blank Measurements Table

The `ftir_blank_measurements` table contains analytical data for each blank filter.

```sql
CREATE TABLE ftir_blank_measurements (
    filter_id    TEXT PRIMARY KEY REFERENCES filters(filter_id),
    oc_ftir      REAL,
    ec_ftir      REAL,
    tau          REAL,
    ftir_batch_id INTEGER
);
```

## 3. Typical Queries

### 3.1 List All Filters and OC/EC at the ETAD Site

```sql
SELECT f.filter_id,
       f.sample_date,
       m.oc_ftir,
       m.ec_ftir
FROM   filters f
JOIN   ftir_sample_measurements m USING(filter_id)
WHERE  f.site_code = 'ETAD'
ORDER  BY f.sample_date;
```

### 3.2 Compute OC/EC Ratio Statistics by Site

```sql
SELECT s.site_code,
       COUNT(*)                         AS n,
       AVG(m.oc_ftir / m.ec_ftir)       AS mean_ratio,
       MIN(f.sample_date)               AS first_sample,
       MAX(f.sample_date)               AS last_sample
FROM   sites   s
JOIN   filters f USING(site_code)
JOIN   ftir_sample_measurements m USING(filter_id)
WHERE  m.ec_ftir > 0
GROUP  BY s.site_code
ORDER  BY mean_ratio DESC;
```

### 3.3 Join Sample & Blank OC for QC Checks

```sql
SELECT f.site_code,
       b.filter_id AS blank_id,
       b.oc_ftir   AS blank_oc,
       s.filter_id AS sample_id,
       s.oc_ftir   AS sample_oc
FROM   ftir_blank_measurements b
JOIN   filters f  ON f.filter_id = b.filter_id
JOIN   ftir_sample_measurements s
           ON s.site_code = f.site_code
          AND s.sample_date = f.sample_date
LIMIT 25;
```

### 3.4 Find Filters with Abnormal OC/EC Ratios

```sql
SELECT f.filter_id,
       f.site_code,
       f.sample_date,
       m.oc_ftir,
       m.ec_ftir,
       (m.oc_ftir / m.ec_ftir) AS oc_ec_ratio
FROM   filters f
JOIN   ftir_sample_measurements m USING(filter_id)
WHERE  m.ec_ftir > 0
  AND  (m.oc_ftir / m.ec_ftir) > 10  -- Unusually high OC/EC ratio
ORDER  BY oc_ec_ratio DESC;
```

### 3.5 Calculate Average Measurements by Site

```sql
SELECT f.site_code,
       COUNT(*) AS sample_count,
       AVG(m.oc_ftir) AS avg_oc,
       AVG(m.ec_ftir) AS avg_ec,
       AVG(m.fabs) AS avg_fabs
FROM   filters f
JOIN   ftir_sample_measurements m USING(filter_id)
GROUP  BY f.site_code
ORDER  BY sample_count DESC;
```

## 4. Refreshing the Database

```
python spartan_db_builder.py                # rebuilds spartan_ftir_hips.db
python spartan_db_builder.py --db new.db    # output to a different file
```

* The script is **idempotent**: re‑running inserts new rows and ignores duplicates.
* If you move the CSVs, update `FILE_PATHS` or pass `--data-dir /new/path`.

## 5. Extending the Schema Later

* Add columns with `ALTER TABLE … ADD COLUMN` (SQLite allows this pain‑free).
* Create **views** for common joins: e.g.,

```sql
CREATE VIEW v_sample_complete AS
SELECT f.*, m.*
FROM   filters f
JOIN   ftir_sample_measurements m USING(filter_id);
```

* If you decide to import additional batches (1‑2, 6, etc.), append extra columns or tables and keep `measurement_id` for row‑level uniqueness.

## 6. Column Name Mappings

The database builder script maps column names from the CSV files to the database schema. Here's a reference of the mappings:

| CSV Column | Database Column |
|------------|-----------------|
| Site | site_code |
| FilterId | filter_id |
| SampleDate | sample_date |
| FilterType | filter_type |
| Volume_m3 | volume_m3 |
| OC_ftir | oc_ftir |
| OC_ftir_MDL | oc_ftir_mdl |
| EC_ftir | ec_ftir |
| EC_ftir_MDL | ec_ftir_mdl |
| Fabs | fabs |
| Fabs_MDL | fabs_mdl |
| Fabs_Uncertainty | fabs_uncertainty |
| FTIRBatchId | ftir_batch_id |
| tau | tau |

## 7. Known Issues and Troubleshooting

### 7.1 Column Name Issues

If you encounter errors related to missing columns, check that your CSV headers match exactly what the script expects. The most common issues are:

- Different naming conventions between CSV batches
- Whitespace or case differences in column names
- Missing columns in either sample or blank files

To fix these issues, either:
1. Standardize your CSV headers to match the expected format
2. Modify the script's `read_csv()` function to handle your specific CSV format

### 7.2 Data Type Issues

Numeric values that can't be converted properly will be stored as `NULL` in the database. Common causes include:

- Text values in numeric columns (e.g., "<MDL", "N/A")
- Different decimal separators (e.g., commas instead of periods)
- Inconsistent date formats

The script uses `to_float()` with `errors="coerce"` to handle these cases gracefully, converting problematic values to NULL.
