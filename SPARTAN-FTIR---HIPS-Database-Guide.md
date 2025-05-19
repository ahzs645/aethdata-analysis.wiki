## 1. Conceptual Model

sites ─┬─< filters ─┬─< ftir_sample_measurements
│ ├─< ftir_blank_measurements (1-to-1 if present)
│ ├─< hips_measurements (1-to-1 or repeats)
│ └─< functional_groups (1-to-1)

markdown
Copy
Edit

### Surrogate Keys
- `measurement_id` (FTIR samples and HIPS): Auto-incremented integers.
- Guarantee uniqueness across duplicates, re-analyses, or QC reruns.

### Natural Keys
- `filter_id` (e.g., `ETAD-0042-2`) is enforced as `UNIQUE` in `filters`, but **not** used as the primary key in child tables.

---

## 2. Table Reference

| Table                     | Primary Key             | Important Columns                              | Notes                                                       |
|--------------------------|-------------------------|------------------------------------------------|-------------------------------------------------------------|
| `sites`                  | `site_code` (TEXT)      | `latitude`, `longitude`, `site_name`           | Stub rows inserted automatically if missing.               |
| `filters`                | `filter_id` (TEXT)      | `site_code → sites`, `sample_date`, `metadata` | One row per field/lab filter.                              |
| `ftir_sample_measurements` | `measurement_id` (INT) | `filter_id (FK)`, `ftir_batch_id`, `sample_id`, OC/EC results | Multiple rows per filter allowed.             |
| `ftir_blank_measurements` | `filter_id` (PK + FK)   | `blank OC/EC`, `tau`                           | At most one blank record per filter.                        |
| `hips_measurements`      | `measurement_id` (INT)  | `filter_id (FK)`, optical metrics              | Multiple rows allowed if HIPS is re-run.                   |
| `functional_groups`      | `measurement_id` (INT)  | `filter_id (FK)`, `sample_id`, aCOH…OM         | Spectral functional-group loadings.                        |

---

## Indexes

- `filters.site_code`
- `ftir_sample_measurements.filter_id`
- `hips_measurements.filter_id`
- `ftir_sample_measurements.sample_id` — speeds linking from sample strings

---

## 3. Typical Query Patterns

### 3.1 Join Everything for a Single Filter

```sql
SELECT f.*, ft.*, hp.*, fg.*
FROM   filters f
LEFT   JOIN ftir_sample_measurements ft USING(filter_id)
LEFT   JOIN hips_measurements        hp USING(filter_id)
LEFT   JOIN functional_groups        fg USING(filter_id)
WHERE  f.filter_id = 'ETAD-0042-2';
3.2 Site-Level OC/EC Statistics
sql
Copy
Edit
SELECT s.site_code,
       COUNT(DISTINCT f.filter_id)          AS n_filters,
       AVG(ft.oc_ftir)                      AS mean_oc,
       AVG(ft.ec_ftir)                      AS mean_ec,
       AVG(ft.oc_ftir/ft.ec_ftir)           AS mean_oc_ec_ratio
FROM   sites s
JOIN   filters f   ON f.site_code = s.site_code
JOIN   ftir_sample_measurements ft USING(filter_id)
WHERE  ft.oc_ftir IS NOT NULL AND ft.ec_ftir IS NOT NULL
GROUP  BY s.site_code;
3.3 Link New Batch Rows to Filters by Sample ID
sql
Copy
Edit
UPDATE ftir_sample_measurements
SET    filter_id = (SELECT filter_id
                    FROM   filters
                    WHERE  filter_id = 'ETAD-' || substr(sample_id, instr(sample_id,'_ETAD_')+6, 5))
WHERE  filter_id IS NULL;
⚠️ Usually handled by script, but helpful when patching data manually.

3.4 Flag a Bad Replicate Without Deleting Data
sql
Copy
Edit
ALTER TABLE ftir_sample_measurements ADD COLUMN qc_flag TEXT;  -- Run once

UPDATE ftir_sample_measurements
SET    qc_flag = 'FAILED: contamination'
WHERE  measurement_id = 987;
4. Loading Additional Data
Drop new CSVs into the data directory.

Update FILE_PATTERNS or call builder with --data-dir /new/path.

Re-run spartan_db_builder.py.

Existing rows are preserved (INSERT OR IGNORE), new rows get fresh measurement_ids.

5. Best Practices
✔︎ Do	✖︎ Don’t
Keep a copy of every original CSV alongside the DB file.	Overwrite or edit CSVs after import — re-run the builder.
Use measurement_id to reference specific runs.	Assume filter_id is unique in child tables.
Run PRAGMA foreign_keys = ON; in interactive sessions.	Disable FKs except for controlled migrations.
Back up the .db before large updates.	Drop surrogate keys without safeguards.

6. Python Quick-Start
python
Copy
Edit
import sqlite3, pandas as pd

db = sqlite3.connect("spartan_ftir_hips.db")

df = pd.read_sql_query("""
    SELECT sample_date, oc_ftir, ec_ftir
    FROM   filters
    JOIN   ftir_sample_measurements USING(filter_id)
    WHERE  site_code = 'ETAD'
    ORDER  BY sample_date
""", db, parse_dates=["sample_date"])

df["oc_ec"] = df.oc_ftir / df.ec_ftir
print(df.head())