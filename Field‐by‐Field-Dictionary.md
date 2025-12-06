<html>
<body>
<!--StartFragment--><h1 data-start="160" data-end="191"><strong data-start="162" data-end="191">Field-by-Field Dictionary</strong></h1>
<p data-start="193" data-end="356">This page provides a <strong data-start="214" data-end="263">detailed glossary of every standardized field</strong> in the TTA-Universal-Data dataset.<br data-start="298" data-end="301">
It expands on the Data Model Specification by offering:</p>
<ul data-start="358" data-end="508">
<li data-start="358" data-end="382">
<p data-start="360" data-end="382">precise definitions,</p>
</li>
<li data-start="383" data-end="404">
<p data-start="385" data-end="404">physical meaning,</p>
</li>
<li data-start="405" data-end="426">
<p data-start="407" data-end="426">unit conventions,</p>
</li>
<li data-start="427" data-end="443">
<p data-start="429" data-end="443">usage notes,</p>
</li>
<li data-start="444" data-end="481">
<p data-start="446" data-end="481">constraints and validation rules,</p>
</li>
<li data-start="482" data-end="508">
<p data-start="484" data-end="508">examples for each field.</p>
</li>
</ul>
<p data-start="510" data-end="661">This dictionary is essential for researchers, ML practitioners, and developers who need full transparency and consistent interpretation of the dataset.</p>
<hr data-start="663" data-end="666">
<h1 data-start="668" data-end="688"><strong data-start="670" data-end="688">1. Core Fields</strong></h1>
<hr data-start="690" data-end="693">
<h2 data-start="695" data-end="704"><strong data-start="698" data-end="704">id</strong></h2>
<p data-start="705" data-end="843"><strong data-start="705" data-end="714">Type:</strong> <code data-start="715" data-end="723">string</code><br data-start="723" data-end="726">
<strong data-start="726" data-end="742">Description:</strong><br data-start="742" data-end="745">
A unique identifier for each dataset entry. It ensures cross-dataset consistency and traceability.</p>
<p data-start="845" data-end="861"><strong data-start="845" data-end="861">Usage notes:</strong></p>
<ul data-start="862" data-end="954">
<li data-start="862" data-end="888">
<p data-start="864" data-end="888">Must be globally unique.</p>
</li>
<li data-start="889" data-end="954">
<p data-start="891" data-end="954">Often prefixed by the dataset source (<code data-start="929" data-end="937">SPARC_</code>, <code data-start="939" data-end="946">SDSS_</code>, etc.).</p>
</li>
</ul>
<p data-start="956" data-end="968"><strong data-start="956" data-end="968">Example:</strong></p>
<pre class="overflow-visible!" data-start="969" data-end="988"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-string">"SPARC_014"</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="990" data-end="993">
<h2 data-start="995" data-end="1008"><strong data-start="998" data-end="1008">source</strong></h2>
<p data-start="1009" data-end="1103"><strong data-start="1009" data-end="1018">Type:</strong> <code data-start="1019" data-end="1027">string</code><br data-start="1027" data-end="1030">
<strong data-start="1030" data-end="1046">Description:</strong><br data-start="1046" data-end="1049">
Indicates the dataset from which the entry originates.</p>
<p data-start="1105" data-end="1140"><strong data-start="1105" data-end="1140">Valid values (current version):</strong></p>
<ul data-start="1141" data-end="1215">
<li data-start="1141" data-end="1152">
<p data-start="1143" data-end="1152"><code data-start="1143" data-end="1152">"SPARC"</code></p>
</li>
<li data-start="1153" data-end="1163">
<p data-start="1155" data-end="1163"><code data-start="1155" data-end="1163">"SDSS"</code></p>
</li>
<li data-start="1164" data-end="1181">
<p data-start="1166" data-end="1181"><code data-start="1166" data-end="1181">"Cosmicflows"</code></p>
</li>
<li data-start="1182" data-end="1199">
<p data-start="1184" data-end="1199"><code data-start="1184" data-end="1199">"CrossDomain"</code></p>
</li>
<li data-start="1200" data-end="1215">
<p data-start="1202" data-end="1215"><code data-start="1202" data-end="1215">"Simulated"</code></p>
</li>
</ul>
<p data-start="1217" data-end="1229"><strong data-start="1217" data-end="1229">Purpose:</strong></p>
<ul data-start="1230" data-end="1318">
<li data-start="1230" data-end="1270">
<p data-start="1232" data-end="1270">Enables source-specific preprocessing.</p>
</li>
<li data-start="1271" data-end="1318">
<p data-start="1273" data-end="1318">Ensures schema adaptability between datasets.</p>
</li>
</ul>
<hr data-start="1320" data-end="1323">
<h2 data-start="1325" data-end="1342"><strong data-start="1328" data-end="1342">radius_kpc</strong></h2>
<p data-start="1343" data-end="1494"><strong data-start="1343" data-end="1352">Type:</strong> <code data-start="1353" data-end="1367">array&lt;float&gt;</code><br data-start="1367" data-end="1370">
<strong data-start="1370" data-end="1380">Units:</strong> kiloparsecs (kpc)<br data-start="1398" data-end="1401">
<strong data-start="1401" data-end="1417">Description:</strong><br data-start="1417" data-end="1420">
Radial sampling positions used in rotation curves or spatial measurements.</p>
<p data-start="1496" data-end="1517"><strong data-start="1496" data-end="1517">Validation rules:</strong></p>
<ul data-start="1518" data-end="1614">
<li data-start="1518" data-end="1532">
<p data-start="1520" data-end="1532">Length ≥ 1</p>
</li>
<li data-start="1533" data-end="1564">
<p data-start="1535" data-end="1564">Must be strictly increasing</p>
</li>
<li data-start="1565" data-end="1614">
<p data-start="1567" data-end="1614">Must contain physically meaningful values (&gt; 0)</p>
</li>
</ul>
<p data-start="1616" data-end="1628"><strong data-start="1616" data-end="1628">Example:</strong></p>
<pre class="overflow-visible!" data-start="1629" data-end="1657"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>[</span><span><span class="hljs-meta">0.1, 0.5, 1.0, 2.0</span></span><span>]
</span></span></code></div></div></pre>
<hr data-start="1659" data-end="1662">
<h2 data-start="1664" data-end="1683"><strong data-start="1667" data-end="1683">velocity_kms</strong></h2>
<p data-start="1684" data-end="1820"><strong data-start="1684" data-end="1693">Type:</strong> <code data-start="1694" data-end="1708">array&lt;float&gt;</code><br data-start="1708" data-end="1711">
<strong data-start="1711" data-end="1721">Units:</strong> km/s<br data-start="1726" data-end="1729">
<strong data-start="1729" data-end="1745">Description:</strong><br data-start="1745" data-end="1748">
Rotation curve velocities corresponding to each element in <code data-start="1807" data-end="1819">radius_kpc</code>.</p>
<p data-start="1822" data-end="1843"><strong data-start="1822" data-end="1843">Validation rules:</strong></p>
<ul data-start="1844" data-end="1931">
<li data-start="1844" data-end="1875">
<p data-start="1846" data-end="1875">Same length as <code data-start="1861" data-end="1873">radius_kpc</code></p>
</li>
<li data-start="1876" data-end="1898">
<p data-start="1878" data-end="1898">Values must be ≥ 0</p>
</li>
<li data-start="1899" data-end="1931">
<p data-start="1901" data-end="1931">Arrays must not contain NaNs</p>
</li>
</ul>
<p data-start="1933" data-end="1945"><strong data-start="1933" data-end="1945">Example:</strong></p>
<pre class="overflow-visible!" data-start="1946" data-end="1979"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>[</span><span><span class="hljs-meta">20.1, 47.5, 80.2, 110.5</span></span><span>]
</span></span></code></div></div></pre>
<hr data-start="1981" data-end="1984">
<h2 data-start="1986" data-end="2003"><strong data-start="1989" data-end="2003">luminosity</strong></h2>
<p data-start="2004" data-end="2163"><strong data-start="2004" data-end="2013">Type:</strong> <code data-start="2014" data-end="2021">float</code><br data-start="2021" data-end="2024">
<strong data-start="2024" data-end="2034">Units:</strong> solar luminosities (L⊙) or standardized unit<br data-start="2079" data-end="2082">
<strong data-start="2082" data-end="2098">Description:</strong><br data-start="2098" data-end="2101">
Total integrated luminosity or a derived luminosity parameter.</p>
<p data-start="2165" data-end="2181"><strong data-start="2165" data-end="2181">Constraints:</strong></p>
<ul data-start="2182" data-end="2270">
<li data-start="2182" data-end="2202">
<p data-start="2184" data-end="2202">Must be positive</p>
</li>
<li data-start="2203" data-end="2270">
<p data-start="2205" data-end="2270">Should match the photometric calibration for the source dataset</p>
</li>
</ul>
<p data-start="2272" data-end="2284"><strong data-start="2272" data-end="2284">Example:</strong></p>
<pre class="overflow-visible!" data-start="2285" data-end="2299"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>2.34e9
</span></span></code></div></div></pre>
<hr data-start="2301" data-end="2304">
<h2 data-start="2306" data-end="2328"><strong data-start="2309" data-end="2328">inclination_deg</strong></h2>
<p data-start="2329" data-end="2475"><strong data-start="2329" data-end="2338">Type:</strong> <code data-start="2339" data-end="2346">float</code><br data-start="2346" data-end="2349">
<strong data-start="2349" data-end="2359">Units:</strong> degrees (°)<br data-start="2371" data-end="2374">
<strong data-start="2374" data-end="2384">Range:</strong> 0° to 90°<br data-start="2394" data-end="2397">
<strong data-start="2397" data-end="2413">Description:</strong><br data-start="2413" data-end="2416">
Galaxy inclination angle used for deprojection corrections.</p>
<p data-start="2477" data-end="2487"><strong data-start="2477" data-end="2487">Usage:</strong></p>
<ul data-start="2488" data-end="2598">
<li data-start="2488" data-end="2530">
<p data-start="2490" data-end="2530">Directly affects velocity corrections.</p>
</li>
<li data-start="2531" data-end="2598">
<p data-start="2533" data-end="2598">Incorrect inclination can heavily skew physical interpretation.</p>
</li>
</ul>
<p data-start="2600" data-end="2612"><strong data-start="2600" data-end="2612">Example:</strong></p>
<pre class="overflow-visible!" data-start="2613" data-end="2625"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>56.0
</span></span></code></div></div></pre>
<hr data-start="2627" data-end="2630">
<h2 data-start="2632" data-end="2651"><strong data-start="2635" data-end="2651">distance_mpc</strong></h2>
<p data-start="2652" data-end="2754"><strong data-start="2652" data-end="2661">Type:</strong> <code data-start="2662" data-end="2669">float</code><br data-start="2669" data-end="2672">
<strong data-start="2672" data-end="2682">Units:</strong> megaparsecs (Mpc)<br data-start="2700" data-end="2703">
<strong data-start="2703" data-end="2719">Description:</strong><br data-start="2719" data-end="2722">
Distance estimate to the object.</p>
<p data-start="2756" data-end="2766"><strong data-start="2756" data-end="2766">Notes:</strong></p>
<ul data-start="2767" data-end="2890">
<li data-start="2767" data-end="2833">
<p data-start="2769" data-end="2833">Origin varies by dataset (Tully–Fisher, redshift-based, etc.).</p>
</li>
<li data-start="2834" data-end="2890">
<p data-start="2836" data-end="2890">Required for absolute magnitude or size conversions.</p>
</li>
</ul>
<hr data-start="2892" data-end="2895">
<h2 data-start="2897" data-end="2912"><strong data-start="2900" data-end="2912">redshift</strong></h2>
<p data-start="2913" data-end="3001"><strong data-start="2913" data-end="2922">Type:</strong> <code data-start="2923" data-end="2930">float</code><br data-start="2930" data-end="2933">
<strong data-start="2933" data-end="2949">Description:</strong><br data-start="2949" data-end="2952">
Cosmological redshift associated with the object.</p>
<p data-start="3003" data-end="3013"><strong data-start="3003" data-end="3013">Usage:</strong></p>
<ul data-start="3014" data-end="3109">
<li data-start="3014" data-end="3068">
<p data-start="3016" data-end="3068">Combined with <code data-start="3030" data-end="3044">distance_mpc</code> for consistency checks.</p>
</li>
<li data-start="3069" data-end="3109">
<p data-start="3071" data-end="3109">Optional for SPARC; standard for SDSS.</p>
</li>
</ul>
<hr data-start="3111" data-end="3114">
<h2 data-start="3116" data-end="3127"><strong data-start="3119" data-end="3127">meta</strong></h2>
<p data-start="3128" data-end="3215"><strong data-start="3128" data-end="3137">Type:</strong> <code data-start="3138" data-end="3146">object</code><br data-start="3146" data-end="3149">
<strong data-start="3149" data-end="3165">Description:</strong><br data-start="3165" data-end="3168">
A structured metadata dictionary that contains:</p>
<ul data-start="3217" data-end="3332">
<li data-start="3217" data-end="3231">
<p data-start="3219" data-end="3231">provenance</p>
</li>
<li data-start="3232" data-end="3257">
<p data-start="3234" data-end="3257">preprocessing history</p>
</li>
<li data-start="3258" data-end="3285">
<p data-start="3260" data-end="3285">units and normalization</p>
</li>
<li data-start="3286" data-end="3305">
<p data-start="3288" data-end="3305">dataset version</p>
</li>
<li data-start="3306" data-end="3332">
<p data-start="3308" data-end="3332">notes, warnings, flags</p>
</li>
</ul>
<p data-start="3334" data-end="3346"><strong data-start="3334" data-end="3346">Example:</strong></p>
<pre class="overflow-visible!" data-start="3347" data-end="3562"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-attr">"meta"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"dataset_version"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"V01"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"source_reference"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"SPARC Database (2016)"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"preprocessing"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-string">"unit_normalization"</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-string">"inclination_correction"</span></span><span><span class="hljs-punctuation">]</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"notes"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Data cleaned; one outlier removed."</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="3564" data-end="3567">
<h1 data-start="3569" data-end="3604"><strong data-start="3571" data-end="3604">2. Optional / Extended Fields</strong></h1>
<p data-start="3606" data-end="3688">These fields appear in specialized versions or advanced cross-domain integrations.</p>
<hr data-start="3690" data-end="3693">
<h2 data-start="3695" data-end="3716"><strong data-start="3698" data-end="3716">velocity_error</strong></h2>
<p data-start="3717" data-end="3812"><strong data-start="3717" data-end="3726">Type:</strong> <code data-start="3727" data-end="3741">array&lt;float&gt;</code><br data-start="3741" data-end="3744">
<strong data-start="3744" data-end="3760">Description:</strong><br data-start="3760" data-end="3763">
Uncertainty values for each velocity measurement.</p>
<hr data-start="3814" data-end="3817">
<h2 data-start="3819" data-end="3838"><strong data-start="3822" data-end="3838">mass_profile</strong></h2>
<p data-start="3839" data-end="3939"><strong data-start="3839" data-end="3848">Type:</strong> <code data-start="3849" data-end="3863">array&lt;float&gt;</code><br data-start="3863" data-end="3866">
<strong data-start="3866" data-end="3882">Description:</strong><br data-start="3882" data-end="3885">
Mass distribution inferred or measured for the object.</p>
<hr data-start="3941" data-end="3944">
<h2 data-start="3946" data-end="3969"><strong data-start="3949" data-end="3969">sigma_luminosity</strong></h2>
<p data-start="3970" data-end="4035"><strong data-start="3970" data-end="3979">Type:</strong> <code data-start="3980" data-end="3987">float</code><br data-start="3987" data-end="3990">
<strong data-start="3990" data-end="4006">Description:</strong><br data-start="4006" data-end="4009">
Uncertainty of luminosity.</p>
<hr data-start="4037" data-end="4040">
<h2 data-start="4042" data-end="4058"><strong data-start="4045" data-end="4058">phi_field</strong></h2>
<p data-start="4059" data-end="4183"><strong data-start="4059" data-end="4068">Type:</strong> <code data-start="4069" data-end="4083">array&lt;float&gt;</code><br data-start="4083" data-end="4086">
<strong data-start="4086" data-end="4102">Description:</strong><br data-start="4102" data-end="4105">
Sampled points of the Φ informational or energetic field used in TTA modeling.</p>
<hr data-start="4185" data-end="4188">
<h2 data-start="4190" data-end="4209"><strong data-start="4193" data-end="4209">energy_nodes</strong></h2>
<p data-start="4210" data-end="4311"><strong data-start="4210" data-end="4219">Type:</strong> <code data-start="4220" data-end="4234">array&lt;float&gt;</code><br data-start="4234" data-end="4237">
<strong data-start="4237" data-end="4253">Description:</strong><br data-start="4253" data-end="4256">
Discrete energy nodes in the D10Z nodal interpretation.</p>
<hr data-start="4313" data-end="4316">
<h2 data-start="4318" data-end="4342"><strong data-start="4321" data-end="4342">environment_label</strong></h2>
<p data-start="4343" data-end="4426"><strong data-start="4343" data-end="4352">Type:</strong> <code data-start="4353" data-end="4361">string</code><br data-start="4361" data-end="4364">
<strong data-start="4364" data-end="4380">Description:</strong><br data-start="4380" data-end="4383">
Classification of the object’s environment:</p>
<ul data-start="4428" data-end="4468">
<li data-start="4428" data-end="4439">
<p data-start="4430" data-end="4439">cluster</p>
</li>
<li data-start="4440" data-end="4449">
<p data-start="4442" data-end="4449">group</p>
</li>
<li data-start="4450" data-end="4459">
<p data-start="4452" data-end="4459">field</p>
</li>
<li data-start="4460" data-end="4468">
<p data-start="4462" data-end="4468">void</p>
</li>
</ul>
<hr data-start="4470" data-end="4473">
<h1 data-start="4475" data-end="4517"><strong data-start="4477" data-end="4517">3. Reserved Fields (Future Versions)</strong></h1>
<p data-start="4519" data-end="4577">These are reserved for future extensions of the framework:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Field | Description
-- | --
fractal_index | Fractal dimension of spatial or informational patterns
nodal_density | Density of informational nodes
metric_distortion | Local perturbation to emergent metric fields

</div></div>
<hr data-start="4829" data-end="4832">
<h1 data-start="4834" data-end="4879"><strong data-start="4836" data-end="4879">4. Consistency Rules Across the Dataset</strong></h1>
<p data-start="4881" data-end="4906">All records must satisfy:</p>
<ul data-start="4908" data-end="5263">
<li data-start="4908" data-end="4966">
<p data-start="4910" data-end="4966"><strong data-start="4910" data-end="4934">Unit standardization</strong> (kpc, km/s, Mpc, degrees, L⊙)</p>
</li>
<li data-start="4967" data-end="5034">
<p data-start="4969" data-end="5034"><strong data-start="4969" data-end="5000">Arrays must match in length</strong> (<code data-start="5002" data-end="5014">radius_kpc</code> ↔ <code data-start="5017" data-end="5031">velocity_kms</code>)</p>
</li>
<li data-start="5035" data-end="5136">
<p data-start="5037" data-end="5091"><strong data-start="5037" data-end="5062">Metadata is mandatory</strong> and must include at least:</p>
<ul data-start="5094" data-end="5136">
<li data-start="5094" data-end="5113">
<p data-start="5096" data-end="5113">dataset_version</p>
</li>
<li data-start="5116" data-end="5136">
<p data-start="5118" data-end="5136">source_reference</p>
</li>
</ul>
</li>
<li data-start="5137" data-end="5263">
<p data-start="5139" data-end="5163"><strong data-start="5139" data-end="5161">Fields must avoid:</strong></p>
<ul data-start="5166" data-end="5263">
<li data-start="5166" data-end="5174">
<p data-start="5168" data-end="5174">NaNs</p>
</li>
<li data-start="5177" data-end="5240">
<p data-start="5179" data-end="5240">negative values (except redshift for local peculiar motion)</p>
</li>
<li data-start="5243" data-end="5263">
<p data-start="5245" data-end="5263">mismatched units</p></li></ul></li></ul><!--EndFragment-->
</body>
</html>