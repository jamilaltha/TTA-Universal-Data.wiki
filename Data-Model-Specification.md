<html>
<body>
<!--StartFragment--><h1 data-start="177" data-end="207"><strong data-start="179" data-end="207">Data Model Specification</strong></h1>
<p data-start="209" data-end="431">This page defines the <strong data-start="231" data-end="252">formal data model</strong> used in the TTA-Universal-Data ecosystem.<br data-start="294" data-end="297">
It specifies the <strong data-start="314" data-end="329">core schema</strong>, <strong data-start="331" data-end="352">field definitions</strong>, <strong data-start="354" data-end="363">units</strong>, <strong data-start="365" data-end="380">constraints</strong>, and <strong data-start="386" data-end="406">versioning rules</strong> for all dataset entries.</p>
<p data-start="433" data-end="466">The data model is designed to be:</p>
<ul data-start="468" data-end="749">
<li data-start="468" data-end="527">
<p data-start="470" data-end="527"><strong data-start="470" data-end="483">universal</strong> — consistent across heterogeneous sources</p>
</li>
<li data-start="528" data-end="608">
<p data-start="530" data-end="608"><strong data-start="530" data-end="544">extensible</strong> — new fields can be added without breaking existing workflows</p>
</li>
<li data-start="609" data-end="671">
<p data-start="611" data-end="671"><strong data-start="611" data-end="637">machine-learning-ready</strong> — uniform formatting and typing</p>
</li>
<li data-start="672" data-end="749">
<p data-start="674" data-end="749"><strong data-start="674" data-end="702">scientifically auditable</strong> — all units and transformations are explicit</p>
</li>
</ul>
<hr data-start="751" data-end="754">
<h1 data-start="756" data-end="786"><strong data-start="758" data-end="786">1. Core Record Structure</strong></h1>
<p data-start="788" data-end="905">Each JSONL record represents a single <strong data-start="826" data-end="836">entity</strong> (e.g., galaxy, dataset sample, measurement set, or nodal structure).</p>
<h3 data-start="907" data-end="941"><strong data-start="911" data-end="941">Formal schema (conceptual)</strong></h3>
<pre class="overflow-visible!" data-start="943" data-end="1188"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"id"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"string"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"source"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"string"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"radius_kpc"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"array&lt;float&gt;"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"velocity_kms"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"array&lt;float&gt;"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"luminosity"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"float"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"inclination_deg"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"float"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"distance_mpc"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"float"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"redshift"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"float"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"meta"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"object"</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<p data-start="1190" data-end="1322">Not all fields are mandatory for every record.<br data-start="1236" data-end="1239">
Fields depend on the data source but follow a <strong data-start="1285" data-end="1321">unified naming and typing system</strong>.</p>
<hr data-start="1324" data-end="1327">
<h1 data-start="1329" data-end="1358"><strong data-start="1331" data-end="1358">2. Field Specifications</strong></h1>
<p data-start="1360" data-end="1414">Below is a full definition of each standardized field.</p>
<hr data-start="1416" data-end="1419">
<h2 data-start="1421" data-end="1430"><strong data-start="1424" data-end="1430">id</strong></h2>
<p data-start="1431" data-end="1548"><strong data-start="1431" data-end="1440">Type:</strong> <code data-start="1441" data-end="1449">string</code><br data-start="1449" data-end="1452">
<strong data-start="1452" data-end="1468">Description:</strong><br data-start="1468" data-end="1471">
Unique identifier for the record. Must be globally unique across the dataset.</p>
<p data-start="1550" data-end="1565"><strong data-start="1550" data-end="1563">Examples:</strong></p>
<ul data-start="1566" data-end="1622">
<li data-start="1566" data-end="1583">
<p data-start="1568" data-end="1583"><code data-start="1568" data-end="1581">"SPARC_001"</code></p>
</li>
<li data-start="1584" data-end="1605">
<p data-start="1586" data-end="1605"><code data-start="1586" data-end="1603">"SDSS_J1342_L2"</code></p>
</li>
<li data-start="1606" data-end="1622">
<p data-start="1608" data-end="1622"><code data-start="1608" data-end="1620">"CF_10475"</code></p>
</li>
</ul>
<hr data-start="1624" data-end="1627">
<h2 data-start="1629" data-end="1642"><strong data-start="1632" data-end="1642">source</strong></h2>
<p data-start="1643" data-end="1718"><strong data-start="1643" data-end="1652">Type:</strong> <code data-start="1653" data-end="1661">string</code><br data-start="1661" data-end="1664">
<strong data-start="1664" data-end="1680">Description:</strong><br data-start="1680" data-end="1683">
Indicates the origin of the record.</p>
<p data-start="1720" data-end="1755"><strong data-start="1720" data-end="1755">Valid values (current version):</strong></p>
<ul data-start="1756" data-end="1840">
<li data-start="1756" data-end="1769">
<p data-start="1758" data-end="1769"><code data-start="1758" data-end="1767">"SPARC"</code></p>
</li>
<li data-start="1770" data-end="1782">
<p data-start="1772" data-end="1782"><code data-start="1772" data-end="1780">"SDSS"</code></p>
</li>
<li data-start="1783" data-end="1802">
<p data-start="1785" data-end="1802"><code data-start="1785" data-end="1800">"Cosmicflows"</code></p>
</li>
<li data-start="1803" data-end="1822">
<p data-start="1805" data-end="1822"><code data-start="1805" data-end="1820">"CrossDomain"</code></p>
</li>
<li data-start="1823" data-end="1840">
<p data-start="1825" data-end="1840"><code data-start="1825" data-end="1838">"Simulated"</code></p>
</li>
</ul>
<hr data-start="1842" data-end="1845">
<h2 data-start="1847" data-end="1864"><strong data-start="1850" data-end="1864">radius_kpc</strong></h2>
<p data-start="1865" data-end="2003"><strong data-start="1865" data-end="1874">Type:</strong> <code data-start="1875" data-end="1889">array&lt;float&gt;</code><br data-start="1889" data-end="1892">
<strong data-start="1892" data-end="1902">Units:</strong> kiloparsecs (kpc)<br data-start="1920" data-end="1923">
<strong data-start="1923" data-end="1939">Description:</strong><br data-start="1939" data-end="1942">
Radial positions for rotation curves or spatial measurements.</p>
<p data-start="2005" data-end="2023"><strong data-start="2005" data-end="2021">Constraints:</strong></p>
<ul data-start="2024" data-end="2084">
<li data-start="2024" data-end="2055">
<p data-start="2026" data-end="2055">Must be strictly increasing</p>
</li>
<li data-start="2056" data-end="2084">
<p data-start="2058" data-end="2084">Must contain ≥ 1 element</p>
</li>
</ul>
<hr data-start="2086" data-end="2089">
<h2 data-start="2091" data-end="2110"><strong data-start="2094" data-end="2110">velocity_kms</strong></h2>
<p data-start="2111" data-end="2230"><strong data-start="2111" data-end="2120">Type:</strong> <code data-start="2121" data-end="2135">array&lt;float&gt;</code><br data-start="2135" data-end="2138">
<strong data-start="2138" data-end="2148">Units:</strong> km/s<br data-start="2153" data-end="2156">
<strong data-start="2156" data-end="2172">Description:</strong><br data-start="2172" data-end="2175">
Rotation velocities or equivalent kinematic quantities.</p>
<p data-start="2232" data-end="2250"><strong data-start="2232" data-end="2248">Constraints:</strong></p>
<ul data-start="2251" data-end="2342">
<li data-start="2251" data-end="2288">
<p data-start="2253" data-end="2288">Must match length of <code data-start="2274" data-end="2286">radius_kpc</code></p>
</li>
<li data-start="2289" data-end="2342">
<p data-start="2291" data-end="2342">Must contain physically meaningful values (≥0 km/s)</p>
</li>
</ul>
<hr data-start="2344" data-end="2347">
<h2 data-start="2349" data-end="2366"><strong data-start="2352" data-end="2366">luminosity</strong></h2>
<p data-start="2367" data-end="2503"><strong data-start="2367" data-end="2376">Type:</strong> <code data-start="2377" data-end="2384">float</code><br data-start="2384" data-end="2387">
<strong data-start="2387" data-end="2397">Units:</strong> L⊙ or converted standard unit<br data-start="2427" data-end="2430">
<strong data-start="2430" data-end="2446">Description:</strong><br data-start="2446" data-end="2449">
Integrated luminosity or derived brightness parameter.</p>
<hr data-start="2505" data-end="2508">
<h2 data-start="2510" data-end="2532"><strong data-start="2513" data-end="2532">inclination_deg</strong></h2>
<p data-start="2533" data-end="2663"><strong data-start="2533" data-end="2542">Type:</strong> <code data-start="2543" data-end="2550">float</code><br data-start="2550" data-end="2553">
<strong data-start="2553" data-end="2563">Units:</strong> degrees<br data-start="2571" data-end="2574">
<strong data-start="2574" data-end="2584">Range:</strong> <code data-start="2585" data-end="2592">0–90°</code><br data-start="2592" data-end="2595">
<strong data-start="2595" data-end="2611">Description:</strong><br data-start="2611" data-end="2614">
Galaxy inclination angle or equivalent parameter.</p>
<hr data-start="2665" data-end="2668">
<h2 data-start="2670" data-end="2689"><strong data-start="2673" data-end="2689">distance_mpc</strong></h2>
<p data-start="2690" data-end="2793"><strong data-start="2690" data-end="2699">Type:</strong> <code data-start="2700" data-end="2707">float</code><br data-start="2707" data-end="2710">
<strong data-start="2710" data-end="2720">Units:</strong> megaparsecs (Mpc)<br data-start="2738" data-end="2741">
<strong data-start="2741" data-end="2757">Description:</strong><br data-start="2757" data-end="2760">
Distance estimate for the object.</p>
<hr data-start="2795" data-end="2798">
<h2 data-start="2800" data-end="2815"><strong data-start="2803" data-end="2815">redshift</strong></h2>
<p data-start="2816" data-end="2893"><strong data-start="2816" data-end="2825">Type:</strong> <code data-start="2826" data-end="2833">float</code><br data-start="2833" data-end="2836">
<strong data-start="2836" data-end="2852">Description:</strong><br data-start="2852" data-end="2855">
Cosmological redshift (if applicable).</p>
<hr data-start="2895" data-end="2898">
<h2 data-start="2900" data-end="2911"><strong data-start="2903" data-end="2911">meta</strong></h2>
<p data-start="2912" data-end="3036"><strong data-start="2912" data-end="2921">Type:</strong> <code data-start="2922" data-end="2930">object</code><br data-start="2930" data-end="2933">
<strong data-start="2933" data-end="2949">Description:</strong><br data-start="2949" data-end="2952">
Metadata container with <strong data-start="2976" data-end="3035">traceability, preprocessing information, and provenance</strong>.</p>
<h3 data-start="3038" data-end="3050">Example:</h3>
<pre class="overflow-visible!" data-start="3052" data-end="3260"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-attr">"meta"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"dataset_version"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"V01"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"source_reference"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"SPARC Database (2016)"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"preprocessing"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-string">"unit_normalization"</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-string">"outlier_filter"</span></span><span><span class="hljs-punctuation">]</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"notes"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Velocity corrected for inclination."</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="3262" data-end="3265">
<h1 data-start="3267" data-end="3310"><strong data-start="3269" data-end="3310">3. Optional Fields (Extension Schema)</strong></h1>
<p data-start="3312" data-end="3374">The dataset supports extended fields for specialized modeling.</p>
<h3 data-start="3376" data-end="3389">Examples:</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Field | Type | Description
-- | -- | --
phi_field | array<float> | Informational/energetic field samples
energy_nodes | array<float> | Nodal model discretization
sigma_luminosity | float | Luminosity uncertainty
velocity_error | array<float> | Error bars for rotation curves
mass_profile | array<float> | Derived or supplied mass profile
environment_label | string | Cluster / void / field classification

</div></div>
<p data-start="3855" data-end="3925">These fields are optional but standardized across compatible datasets.</p>
<hr data-start="3927" data-end="3930">
<h1 data-start="3932" data-end="3967"><strong data-start="3934" data-end="3967">4. Data Integrity Constraints</strong></h1>
<p data-start="3969" data-end="4001">To maintain scientific validity:</p>
<ul data-start="4003" data-end="4179">
<li data-start="4003" data-end="4045">
<p data-start="4005" data-end="4045"><code data-start="4005" data-end="4043">len(radius_kpc) == len(velocity_kms)</code></p>
</li>
<li data-start="4046" data-end="4067">
<p data-start="4048" data-end="4067">No negative radii</p>
</li>
<li data-start="4068" data-end="4094">
<p data-start="4070" data-end="4094">No negative velocities</p>
</li>
<li data-start="4095" data-end="4138">
<p data-start="4097" data-end="4138">Metadata must contain <code data-start="4119" data-end="4136">dataset_version</code></p>
</li>
<li data-start="4139" data-end="4179">
<p data-start="4141" data-end="4179">Fields must adhere to unit standards</p>
</li>
</ul>
<p data-start="4181" data-end="4244">Scripts inside <code data-start="4196" data-end="4204">/tests</code> automatically verify these constraints.</p>
<hr data-start="4246" data-end="4249">
<h1 data-start="4251" data-end="4276"><strong data-start="4253" data-end="4276">5. Versioning Rules</strong></h1>
<p data-start="4278" data-end="4314">Dataset versions follow the pattern:</p>
<pre class="overflow-visible!" data-start="4316" data-end="4342"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>V01, V02, V03, ...
</span></span></code></div></div></pre>
<p data-start="4344" data-end="4374">A version is incremented when:</p>
<ul data-start="4376" data-end="4476">
<li data-start="4376" data-end="4406">
<p data-start="4378" data-end="4406">new fields are introduced,</p>
</li>
<li data-start="4407" data-end="4439">
<p data-start="4409" data-end="4439">data transformations change,</p>
</li>
<li data-start="4440" data-end="4476">
<p data-start="4442" data-end="4476">API-breaking schema updates occur.</p>
</li>
</ul>
<p data-start="4478" data-end="4499">Each record includes:</p>
<pre class="overflow-visible!" data-start="4501" data-end="4549"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-attr">"meta"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span> </span><span><span class="hljs-attr">"dataset_version"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"V01"</span></span><span> </span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="4551" data-end="4554">
<h1 data-start="4556" data-end="4596"><strong data-start="4558" data-end="4596">6. Cross-Domain Data Specification</strong></h1>
<p data-start="4598" data-end="4624">For multidomain expansion:</p>
<ul data-start="4626" data-end="4770">
<li data-start="4626" data-end="4664">
<p data-start="4628" data-end="4664">fields must include explicit units</p>
</li>
<li data-start="4665" data-end="4707">
<p data-start="4667" data-end="4707">data must be normalized before merging</p>
</li>
<li data-start="4708" data-end="4770">
<p data-start="4710" data-end="4770">transformations must be documented in <code data-start="4748" data-end="4768">meta.preprocessing</code></p>
</li>
</ul>
<p data-start="4772" data-end="4800">Cross-domain inputs include:</p>
<ul data-start="4802" data-end="4898">
<li data-start="4802" data-end="4821">
<p data-start="4804" data-end="4821">systemic models</p>
</li>
<li data-start="4822" data-end="4850">
<p data-start="4824" data-end="4850">fractal/nodal structures</p>
</li>
<li data-start="4851" data-end="4875">
<p data-start="4853" data-end="4875">informational fields</p>
</li>
<li data-start="4876" data-end="4898">
<p data-start="4878" data-end="4898">symbolic encodings</p>
</li>
</ul>
<p data-start="4900" data-end="4967">These follow the same schema philosophy to ensure interoperability.</p>
<hr data-start="4969" data-end="4972">
<h1 data-start="4974" data-end="5013"><strong data-start="4976" data-end="5013">7. Machine Learning Compatibility</strong></h1>
<p data-start="5015" data-end="5042">The dataset is designed to:</p>
<ul data-start="5044" data-end="5232">
<li data-start="5044" data-end="5102">
<p data-start="5046" data-end="5102">load directly with <code data-start="5065" data-end="5100">pandas.read_json(..., lines=True)</code></p>
</li>
<li data-start="5103" data-end="5141">
<p data-start="5105" data-end="5141">integrate with PyTorch DataLoaders</p>
</li>
<li data-start="5142" data-end="5169">
<p data-start="5144" data-end="5169">support batch streaming</p>
</li>
<li data-start="5170" data-end="5232">
<p data-start="5172" data-end="5232">avoid nested non-uniform structures (flat or semi-flat JSON)</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>
Estructura del conjunto de datos

Esta página describe la estructura interna del archivo TTA_UNIVERSAL_V01.jsonl, el modelo de datos aplicado y las convenciones adoptadas para garantizar la reproducibilidad científica, la trazabilidad y la compatibilidad con herramientas de análisis.

Formato del archivo
El conjunto de datos está construido en Líneas JSON (JSONL). Cada línea del archivo representa un registro autocontenido en formato JSON.

Características principales:

No existe un objeto raíz.

No hay matrices globales.

Cada línea puede procesarse de manera independiente.

Es compatible con ductos masivos, ingestión LLM, RAG y sistemas distribuidos.

Estructura general de un registro
Cada entrada debe seguir esta estructura mínima:

{ "domain": "STRING", "source_type": "STRING", "source_path": "STRING o null", "external_links": ["LISTA de URL"], "data": { "CONTENT si corresponde" }, "notes": "STRING si corresponde" }

Definición de campos de dominio
Categoría científica del registro. Ejemplos:

SPARC

SDSS

LHC

CMB

FOREX

COSMOLOGÍA

CUÁNTICO

QKD

tipo_de_fuente

Indica el origen del dato:

local_raw — datos reales incluidos en el repositorio

external_link — referencias a conjuntos de datos oficiales alojados externamente

ruta_de_origen

Ruta interna del archivo local utilizado. Se aplica únicamente para dominios con datos reales incluidos en el repositorio.

enlaces externos

Lista de URL oficiales verificadas que corresponden al dataset base.

datos

Contenido específico del registro. Este campo solo existe en dominios con datos reales (por ejemplo, SPARC y SDSS).

notas

Campo opcional para información adicional, contexto o instrucciones.

Dominios incluidos en la versión actual Dominios con datos reales integrados
SPARC

SDSS

Dominios referenciados mediante fuentes externas

FOREX

FINANZAS

CMB

LHC

CUÁNTICO

QKD

COSMOLOGÍA

Control de calidad aplicado
Verificación de que todos los registros contienen el campo obligatorio dominio.

Confirmación de que no existen líneas duplicadas.

Validación de JSON correcto en cada línea.

Homogeneización de URL externas y estructura interna.

Auditoría del archivo final sin inconsistencias.

Alcances del conjunto de datos
Congestión compatible en LLM.

Base para análisis multidominio.

Diseñado para integración con Zenodo (DOI).

Orientado a reproducibilidad científica y trazabilidad interdominio.

Versionado
Versión actual: v0.1.0

Estructura estable para futuras extensiones (v0.2, v1.0).