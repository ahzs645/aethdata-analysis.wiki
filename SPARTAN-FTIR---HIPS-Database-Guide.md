<html><head></head><body><h1>SPARTAN FTIR/HIPS Database Documentation</h1>
<p>This document describes the structure and typical usage patterns for the <strong>spartan_ftir_hips.db</strong> file produced by the <em>lite</em> builder script (<code>spartan_db_builder.py</code>). The database is built from two consolidated spreadsheets only:</p>
<ul>
<li><code>SPARTAN_FTIR_&amp;_HIPS_FTIR_Batches_3_4_5_SAMPLE.csv</code></li>
<li><code>SPARTAN_FTIR_&amp;_HIPS_FTIR_Batches_3_4_5_BLANK.csv</code></li>
</ul>
<p>No other batch‑specific or ETAD‑only files are imported, so each filter appears <strong>exactly once</strong> in the sample table and—when applicable—once in the blank table.</p>
<h2>1. Schema Overview</h2>
<pre><code>sites ─┬──&lt; filters ─┬──&lt; ftir_sample_measurements
       │             └─── ftir_blank_measurements
</code></pre>

Table | Primary Key | Purpose
-- | -- | --
sites | site_code (TEXT) | Geographic metadata (lat, lon). Stub rows inserted for any new code found in the CSVs.
filters | filter_id (TEXT) | One row per collected (or blank) filter; links to site and sample date.
ftir_sample_measurements | measurement_id (INTEGER autoinc) | FTIR OC/EC + HIPS Fabs for each sample filter.
ftir_blank_measurements | filter_id (TEXT, also FK) | OC/EC + τ for blank filters. Exactly one row per blank.


<h2>7. Known Issues and Troubleshooting</h2>
<h3>7.1 Column Name Issues</h3>
<p>If you encounter errors related to missing columns, check that your CSV headers match exactly what the script expects. The most common issues are:</p>
<ul>
<li>Different naming conventions between CSV batches</li>
<li>Whitespace or case differences in column names</li>
<li>Missing columns in either sample or blank files</li>
</ul>
<p>To fix these issues, either:</p>
<ol>
<li>Standardize your CSV headers to match the expected format</li>
<li>Modify the script's <code>read_csv()</code> function to handle your specific CSV format</li>
</ol>
<h3>7.2 Data Type Issues</h3>
<p>Numeric values that can't be converted properly will be stored as <code>NULL</code> in the database. Common causes include:</p>
<ul>
<li>Text values in numeric columns (e.g., "&lt;MDL", "N/A")</li>
<li>Different decimal separators (e.g., commas instead of periods)</li>
<li>Inconsistent date formats</li>
</ul>
<p>The script uses <code>to_float()</code> with <code>errors="coerce"</code> to handle these cases gracefully, converting problematic values to NULL.</p></body></html>