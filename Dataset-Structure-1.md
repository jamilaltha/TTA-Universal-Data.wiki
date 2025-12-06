<html>
<body>
<!--StartFragment--><h1 data-start="170" data-end="193"><strong data-start="172" data-end="193">Dataset Structure</strong></h1>
<p data-start="195" data-end="507">The <strong data-start="199" data-end="229">TTA-Universal-Data dataset</strong> is designed as a unified, machine-learning-ready, and scientifically auditable data container. All records are stored in <strong data-start="351" data-end="374">JSON Lines (.jsonl)</strong> format to ensure scalability, streaming compatibility, and high-performance ingestion in both scientific workflows and AI pipelines.</p>
<p data-start="509" data-end="630">This page describes the <strong data-start="533" data-end="554">overall structure</strong>, the <strong data-start="560" data-end="577">record format</strong>, and the <strong data-start="587" data-end="614">organization principles</strong> of the dataset.</p>
<hr data-start="632" data-end="635">
<h2 data-start="637" data-end="658"><strong data-start="640" data-end="658">1. File Format</strong></h2>
<p data-start="660" data-end="687">The dataset is provided as:</p>
<pre class="overflow-visible!" data-start="689" data-end="720"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>TTA_UNIVERSAL_V01.jsonl
</span></span></code></div></div></pre>
<p data-start="722" data-end="911">Each line in the file is an independent JSON object representing a single <strong data-start="796" data-end="834">astronomical or multidomain entity</strong>, such as a galaxy, observation set, data series, or informational structure.</p>
<h3 data-start="913" data-end="938">Example (simplified):</h3>
<pre class="overflow-visible!" data-start="940" data-end="1228"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"id"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"SPARC_001"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"source"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"SPARC"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"radius_kpc"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-number">0.1</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-number">0.5</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-number">1.0</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-number">2.0</span></span><span><span class="hljs-punctuation">]</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"velocity_kms"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-number">20.1</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-number">45.3</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-number">80.2</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-number">110.5</span></span><span><span class="hljs-punctuation">]</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"luminosity"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">2.3e9</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"inclination_deg"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">56.0</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"meta"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
    </span><span><span class="hljs-attr">"dataset_version"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"V01"</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"notes"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Extracted from SPARC reference table"</span></span><span>
  </span><span><span class="hljs-punctuation">}</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<p data-start="1230" data-end="1265">This line-by-line approach enables:</p>
<ul data-start="1267" data-end="1454">
<li data-start="1267" data-end="1297">
<p data-start="1269" data-end="1297">efficient batch-processing</p>
</li>
<li data-start="1298" data-end="1345">
<p data-start="1300" data-end="1345">compatibility with PyTorch, TensorFlow, JAX</p>
</li>
<li data-start="1346" data-end="1388">
<p data-start="1348" data-end="1388">easy distributed training and analysis</p>
</li>
<li data-start="1389" data-end="1454">
<p data-start="1391" data-end="1454">parallel streaming without requiring full-file memory loading</p>
</li>
</ul>
<hr data-start="1456" data-end="1459">
<h2 data-start="1461" data-end="1490"><strong data-start="1464" data-end="1490">2. Dataset Composition</strong></h2>
<p data-start="1492" data-end="1568">The dataset integrates multiple scientific sources into a harmonized schema:</p>
<h3 data-start="1570" data-end="1608"><strong data-start="1574" data-end="1608">Astronomical datasets included</strong></h3>
<ul data-start="1609" data-end="1787">
<li data-start="1609" data-end="1668">
<p data-start="1611" data-end="1668"><strong data-start="1611" data-end="1620">SPARC</strong> (galaxy rotation curves, luminosity profiles)</p>
</li>
<li data-start="1669" data-end="1724">
<p data-start="1671" data-end="1724"><strong data-start="1671" data-end="1679">SDSS</strong> (photometry, spectra, redshift parameters)</p>
</li>
<li data-start="1725" data-end="1787">
<p data-start="1727" data-end="1787"><strong data-start="1727" data-end="1742">Cosmicflows</strong> (distance indicators, peculiar velocities)</p>
</li>
</ul>
<h3 data-start="1789" data-end="1828"><strong data-start="1793" data-end="1828">Optional multidomain expansions</strong></h3>
<p data-start="1829" data-end="1895">The dataset is future-proof and allows additional domains such as:</p>
<ul data-start="1897" data-end="2033">
<li data-start="1897" data-end="1922">
<p data-start="1899" data-end="1922">informational systems</p>
</li>
<li data-start="1923" data-end="1951">
<p data-start="1925" data-end="1951">nodal/fractal structures</p>
</li>
<li data-start="1952" data-end="1976">
<p data-start="1954" data-end="1976">physical simulations</p>
</li>
<li data-start="1977" data-end="2005">
<p data-start="1979" data-end="2005">systemic/economic models</p>
</li>
<li data-start="2006" data-end="2033">
<p data-start="2008" data-end="2033">multi-scale time-series</p>
</li>
</ul>
<hr data-start="2035" data-end="2038">
<h2 data-start="2040" data-end="2067"><strong data-start="2043" data-end="2067">3. Schema Philosophy</strong></h2>
<p data-start="2069" data-end="2118">The dataset follows three core design principles:</p>
<h3 data-start="2120" data-end="2143"><strong data-start="2124" data-end="2143">1. Universality</strong></h3>
<p data-start="2144" data-end="2229">All entries must conform to a <strong data-start="2174" data-end="2206">standardized field structure</strong>, regardless of origin.</p>
<h3 data-start="2231" data-end="2254"><strong data-start="2235" data-end="2254">2. Transparency</strong></h3>
<p data-start="2255" data-end="2306">Every transformation is traceable through metadata:</p>
<ul data-start="2308" data-end="2401">
<li data-start="2308" data-end="2327">
<p data-start="2310" data-end="2327">original source</p>
</li>
<li data-start="2328" data-end="2353">
<p data-start="2330" data-end="2353">preprocessing applied</p>
</li>
<li data-start="2354" data-end="2373">
<p data-start="2356" data-end="2373">version numbers</p>
</li>
<li data-start="2374" data-end="2401">
<p data-start="2376" data-end="2401">units and normalization</p>
</li>
</ul>
<h3 data-start="2403" data-end="2427"><strong data-start="2407" data-end="2427">3. Extensibility</strong></h3>
<p data-start="2428" data-end="2523">Fields may evolve across versions. New fields can be added without breaking existing pipelines.</p>
<hr data-start="2525" data-end="2528">
<h2 data-start="2530" data-end="2569"><strong data-start="2533" data-end="2569">4. Standard Fields (Core Schema)</strong></h2>
<p data-start="2571" data-end="2672">While the dataset includes multiple variations depending on the source, the <strong data-start="2647" data-end="2662">core schema</strong> supports:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Field | Type | Description
-- | -- | --
id | string | Unique identifier for the record
source | string | Source dataset (SPARC, SDSS, CF, etc.)
radius_kpc | array(float) | Radii in kiloparsecs
velocity_kms | array(float) | Rotation curve velocities
luminosity | float | Integrated luminosity
inclination_deg | float | Galaxy inclination
distance_mpc | float | Distance in megaparsecs
redshift | float | Redshift value (if applicable)
meta | object | Transformation metadata

</div></div>
<hr data-start="3224" data-end="3227">
<h2 data-start="3229" data-end="3257"><strong data-start="3232" data-end="3257">5. Metadata Structure</strong></h2>
<p data-start="3259" data-end="3307">Each entry contains an extensible <code data-start="3293" data-end="3299">meta</code> object:</p>
<pre class="overflow-visible!" data-start="3309" data-end="3510"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-attr">"meta"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"dataset_version"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"V01"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"source_reference"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"SPARC dataset (2016)"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"preprocessing"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-string">"unit_normalization"</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-string">"bandpass_filter"</span></span><span><span class="hljs-punctuation">]</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"notes"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Outlier removed at r=0.2 kpc"</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<p data-start="3512" data-end="3529">Metadata ensures:</p>
<ul data-start="3531" data-end="3619">
<li data-start="3531" data-end="3559">
<p data-start="3533" data-end="3559">complete reproducibility</p>
</li>
<li data-start="3560" data-end="3587">
<p data-start="3562" data-end="3587">auditable preprocessing</p>
</li>
<li data-start="3588" data-end="3619">
<p data-start="3590" data-end="3619">transparent data provenance</p>
</li>
</ul>
<hr data-start="3621" data-end="3624">
<h2 data-start="3626" data-end="3646"><strong data-start="3629" data-end="3646">6. Why JSONL?</strong></h2>
<p data-start="3648" data-end="3703">The <code data-start="3652" data-end="3660">.jsonl</code> format is intentionally chosen because it:</p>
<ul data-start="3705" data-end="3941">
<li data-start="3705" data-end="3738">
<p data-start="3707" data-end="3738">scales to millions of entries</p>
</li>
<li data-start="3739" data-end="3774">
<p data-start="3741" data-end="3774">works with distributed training</p>
</li>
<li data-start="3775" data-end="3817">
<p data-start="3777" data-end="3817">supports partial and incremental reads</p>
</li>
<li data-start="3818" data-end="3855">
<p data-start="3820" data-end="3855">avoids expensive parsing overhead</p>
</li>
<li data-start="3856" data-end="3941">
<p data-start="3858" data-end="3941">is the preferred format for datasets used in <strong data-start="3903" data-end="3939">LLMs and scientific ML pipelines</strong></p>
</li>
</ul>
<hr data-start="3943" data-end="3946">
<h2 data-start="3948" data-end="3985"><strong data-start="3951" data-end="3985">7. File Integrity &amp; Validation</strong></h2>
<p data-start="3987" data-end="4028">We provide automated scripts to validate:</p>
<ul data-start="4030" data-end="4128">
<li data-start="4030" data-end="4052">
<p data-start="4032" data-end="4052">schema correctness</p>
</li>
<li data-start="4053" data-end="4073">
<p data-start="4055" data-end="4073">type consistency</p>
</li>
<li data-start="4074" data-end="4100">
<p data-start="4076" data-end="4100">missing/invalid fields</p>
</li>
<li data-start="4101" data-end="4128">
<p data-start="4103" data-end="4128">numerical sanity checks</p>
</li>
</ul>
<p data-start="4130" data-end="4178">Validation tools appear in the repository under:</p>
<pre class="overflow-visible!" data-start="4180" data-end="4203"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>tests/
scripts/
</span></span></code></div></div></pre>
<hr data-start="4205" data-end="4208">
<h2 data-start="4210" data-end="4227"><strong data-start="4213" data-end="4227">Next Steps</strong></h2>
<p data-start="4229" data-end="4243">Continue with:</p>
<p data-start="4245" data-end="4342"><strong data-start="4245" data-end="4275">→ Data Model Specification</strong><br data-start="4275" data-end="4278">
<strong data-start="4278" data-end="4309">→ Field-by-Field Dictionary</strong><br data-start="4309" data-end="4312">
<strong data-start="4312" data-end="4340">→ How to Use the Dataset</strong></p>
<!--EndFragment-->
</body>
</html>