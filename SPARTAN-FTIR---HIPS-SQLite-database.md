<h2 data-start="215" data-end="236" class="">1 Conceptual model</h2>
<pre class="overflow-visible!" data-start="238" data-end="502"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">css</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>sites ─┬─&lt; filters ─┬─&lt; ftir_sample_measurements
       │            ├─&lt; ftir_blank_measurements      (</span><span><span class="hljs-number">1</span></span><span>-</span><span><span class="hljs-selector-tag">to</span></span><span>-</span><span><span class="hljs-number">1</span></span><span> if present)
       │            ├─&lt; hips_measurements            (</span><span><span class="hljs-number">1</span></span><span>-</span><span><span class="hljs-selector-tag">to</span></span><span>-</span><span><span class="hljs-number">1</span></span><span> or repeats)
       │            └─&lt; functional_groups            (</span><span><span class="hljs-number">1</span></span><span>-</span><span><span class="hljs-selector-tag">to</span></span><span>-</span><span><span class="hljs-number">1</span></span><span>)
</span></span></code></div></div></pre>
<ul data-start="504" data-end="890">
<li data-start="504" data-end="735" class="">
<p data-start="506" data-end="526" class=""><strong data-start="506" data-end="524">Surrogate keys</strong></p>
<ul data-start="529" data-end="735">
<li data-start="529" data-end="627" class="">
<p data-start="531" data-end="627" class=""><code data-start="531" data-end="547">measurement_id</code> (FTIR samples) and <code data-start="567" data-end="583">measurement_id</code> (HIPS) are <strong data-start="595" data-end="624">auto-incremented integers</strong>.</p>
</li>
<li data-start="630" data-end="735" class="">
<p data-start="632" data-end="735" class="">They guarantee uniqueness even if you later load duplicate runs or QC re-analyses of the <em data-start="721" data-end="727">same</em> filter.</p>
</li>
</ul>
</li>
<li data-start="736" data-end="890" class="">
<p data-start="738" data-end="756" class=""><strong data-start="738" data-end="754">Natural keys</strong></p>
<ul data-start="759" data-end="890">
<li data-start="759" data-end="890" class="">
<p data-start="761" data-end="890" class=""><code data-start="761" data-end="772">filter_id</code> (e.g. <code data-start="779" data-end="792">ETAD-0042-2</code>) is still enforced as <strong data-start="815" data-end="825">UNIQUE</strong> in <strong data-start="829" data-end="840">filters</strong>, but it is <em data-start="852" data-end="857">not</em> the primary key in child tables.</p>
</li>
</ul>
</li>
</ul>
<hr data-start="892" data-end="895" class="">
<h2 data-start="897" data-end="917" class="">2 Table reference</h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Table | Primary key | Important columns | Notes
-- | -- | -- | --
sites | site_code (TEXT) | latitude, longitude, site_name | Stub rows are inserted automatically if missing.
filters | filter_id (TEXT) | site_code → sites, sample_date, filter_type, metadata | One row per field or lab filter.
ftir_sample_measurements | measurement_id (INTEGER) | filter_id (FK), ftir_batch_id, sample_id, OC/EC results | Multiple rows allowed per filter.
ftir_blank_measurements | filter_id (PK + FK) | blank OC/EC + tau | At most one blank record per filter.
hips_measurements | measurement_id (INTEGER) | filter_id (FK), optical metrics (fabs, t1/r1, …) | Multiple rows allowed per filter if you ever re-run HIPS.
functional_groups | measurement_id (INTEGER) | filter_id (FK), sample_id, aCOH…OM | Spectral functional-group loadings.

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<hr data-start="4475" data-end="4478" class="">
<h2 data-start="4480" data-end="4503" class="">6 Python quick-start</h2>
<pre class="overflow-visible!" data-start="4505" data-end="4884"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">python</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">import</span></span><span> sqlite3, pandas </span><span><span class="hljs-keyword">as</span></span><span> pd

db = sqlite3.connect(</span><span><span class="hljs-string">"spartan_ftir_hips.db"</span></span><span>)

df = pd.read_sql_query(<span class="hljs-string">"""
    SELECT sample_date, oc_ftir, ec_ftir
    FROM   filters
    JOIN   ftir_sample_measurements USING(filter_id)
    WHERE  site_code = 'ETAD'
    ORDER  BY sample_date
"""</span>, db, parse_dates=[</span><span><span class="hljs-string">"sample_date"</span></span><span>])

df[</span><span><span class="hljs-string">"oc_ec"</span></span><span>] = df.oc_ftir / df.ec_ftir
</span><span><span class="hljs-built_in">print</span></span><span>(df.head())
</span></span></code></div></div></pre>
