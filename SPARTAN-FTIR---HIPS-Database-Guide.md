<p data-pm-slice="1 3 []"><span>This document describes the structure and typical usage patterns for the </span><span><strong>spartan_ftir_hips.db</strong></span><span> file produced by the </span><span><em>lite</em></span><span> builder script (</span><code><span>spartan_db_builder.py</span></code><span>).  The database is built from two consolidated spreadsheets only:</span></p><ul data-spread="false"><li><p><code><span>SPARTAN_FTIR_&amp;_HIPS_FTIR_Batches_3_4_5_SAMPLE.csv</span></code></p></li><li><p><code><span>SPARTAN_FTIR_&amp;_HIPS_FTIR_Batches_3_4_5_BLANK.csv</span></code></p></li></ul><p><span>No other batch‑specific or ETAD‑only files are imported, so each filter appears </span><span><strong>exactly once</strong></span><span> in the sample table and—when applicable—once in the blank table.</span></p><div><hr></div><h2><span>1&nbsp;&nbsp;Schema overview</span></h2><pre><code><span>sites ─┬──&lt; filters ─┬──&lt; ftir_sample_measurements
       │             └─── ftir_blank_measurements</span></code></pre>
Table | Primary key | Purpose
-- | -- | --
sites | site_code (TEXT) | Geographic metadata (lat, lon). Stub rows inserted for any new code found in the CSVs.
filters | filter_id (TEXT) | One row per collected (or blank) filter; links to site and sample date.
ftir_sample_measurements | measurement_id (INTEGER autoinc) | FTIR OC/EC + HIPS Fabs for each sample filter.
ftir_blank_measurements | filter_id (TEXT, also FK) | OC/EC + τ for blank filters. Exactly one row per blank.

<div><hr></div><h2><span>3&nbsp;&nbsp;Typical queries</span></h2><h3><span>3.1&nbsp;&nbsp;List all filters and OC/EC at the ETAD site</span></h3><pre><code><span>SELECT f.filter_id,
       f.sample_date,
       m.oc_ftir,
       m.ec_ftir
FROM   filters f
JOIN   ftir_sample_measurements m USING(filter_id)
WHERE  f.site_code = 'ETAD'
ORDER  BY f.sample_date;</span></code></pre><h3><span>3.2&nbsp;&nbsp;Compute OC/EC ratio statistics by site</span></h3><pre><code><span>SELECT s.site_code,
       COUNT(*)                         AS n,
       AVG(m.oc_ftir / m.ec_ftir)       AS mean_ratio,
       MIN(f.sample_date)               AS first_sample,
       MAX(f.sample_date)               AS last_sample
FROM   sites   s
JOIN   filters f USING(site_code)
JOIN   ftir_sample_measurements m USING(filter_id)
WHERE  m.ec_ftir &gt; 0
GROUP  BY s.site_code
ORDER  BY mean_ratio DESC;</span></code></pre><h3><span>3.3&nbsp;&nbsp;Join sample &amp; blank OC for QC checks</span></h3><pre><code><span>SELECT f.site_code,
       b.filter_id AS blank_id,
       b.oc_ftir   AS blank_oc,
       s.filter_id AS sample_id,
       s.oc_ftir   AS sample_oc
FROM   ftir_blank_measurements b
JOIN   filters f  ON f.filter_id = b.filter_id
JOIN   ftir_sample_measurements s
           ON s.site_code = f.site_code
          AND s.sample_date = f.sample_date
LIMIT 25;</span></code></pre><div><hr></div><h2><span>4&nbsp;&nbsp;Refreshing the database</span></h2><pre><code><span>python spartan_db_builder.py                # rebuilds spartan_ftir_hips.db
python spartan_db_builder.py --db new.db    # output to a different file</span></code></pre><ul data-spread="false"><li><p><span>The script is </span><span><strong>idempotent</strong></span><span>: re‑running inserts new rows and ignores duplicates.</span></p></li><li><p><span>If you move the CSVs, update </span><code><span>FILE_PATHS</span></code><span> or pass </span><code><span>--data-dir /new/path</span></code><span>.</span></p></li></ul><div><hr></div><h2><span>5&nbsp;&nbsp;Extending the schema later</span></h2><ul data-spread="false"><li><p><span>Add columns with </span><code><span>ALTER TABLE … ADD COLUMN</span></code><span> (SQLite allows this pain‑free).</span></p></li><li><p><span>Create </span><span><strong>views</strong></span><span> for common joins: e.g.,</span></p><pre><code><span>CREATE VIEW v_sample_complete AS
SELECT f.*, m.*
FROM   filters f
JOIN   ftir_sample_measurements m USING(filter_id);</span></code></pre></li><li><p><span>If you decide to import additional batches (1‑2, 6, etc.), append extra columns or tables and keep </span><code><span>measurement_id</span></code><span> for row‑level uniqueness.</span></p></li></ul>