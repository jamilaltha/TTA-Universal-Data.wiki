<html>
<body>
<!--StartFragment--><h1 data-start="184" data-end="221"><strong data-start="186" data-end="221">SPARC Rotation Curve Validation</strong></h1>
<p data-start="223" data-end="499">The <strong data-start="227" data-end="262">SPARC Rotation Curve Validation</strong> module evaluates how well the <strong data-start="293" data-end="311">D10Z–TTA model</strong> reproduces the observed rotation curves of disk galaxies using one of the most precise and widely used datasets in astrophysics: <strong data-start="441" data-end="450">SPARC</strong> (Spitzer Photometry &amp; Accurate Rotation Curves).</p>
<p data-start="501" data-end="615">This validation is the <strong data-start="524" data-end="544">cornerstone test</strong> for any alternative gravitational or emergent-dynamics theory because:</p>
<ul data-start="617" data-end="880">
<li data-start="617" data-end="665">
<p data-start="619" data-end="665">rotation curves are extremely well measured,</p>
</li>
<li data-start="666" data-end="722">
<p data-start="668" data-end="722">discrepancies with Newtonian predictions are strong,</p>
</li>
<li data-start="723" data-end="788">
<p data-start="725" data-end="788">dark matter is traditionally invoked to explain observations,</p>
</li>
<li data-start="789" data-end="880">
<p data-start="791" data-end="880">a successful alternative model must match SPARC without free parameters or ad-hoc tuning.</p>
</li>
</ul>
<hr data-start="882" data-end="885">
<h1 data-start="887" data-end="910"><strong data-start="889" data-end="910">1. What is SPARC?</strong></h1>
<p data-start="912" data-end="927">SPARC contains:</p>
<ul data-start="929" data-end="1174">
<li data-start="929" data-end="975">
<p data-start="931" data-end="975">rotation curves for <strong data-start="951" data-end="972">175 disk galaxies</strong>,</p>
</li>
<li data-start="976" data-end="1026">
<p data-start="978" data-end="1026">high-resolution photometry from Spitzer 3.6μm,</p>
</li>
<li data-start="1027" data-end="1083">
<p data-start="1029" data-end="1083">accurate measurements of baryonic mass distribution,</p>
</li>
<li data-start="1084" data-end="1128">
<p data-start="1086" data-end="1128">inclination-corrected velocity profiles,</p>
</li>
<li data-start="1129" data-end="1174">
<p data-start="1131" data-end="1174">error bars and observational uncertainties.</p>
</li>
</ul>
<p data-start="1176" data-end="1232">It is the <strong data-start="1186" data-end="1203">gold standard</strong> for galaxy dynamics testing.</p>
<hr data-start="1234" data-end="1237">
<h1 data-start="1239" data-end="1289"><strong data-start="1241" data-end="1289">2. Why SPARC is essential for TTA validation</strong></h1>
<p data-start="1291" data-end="1325">A successful model must reproduce:</p>
<ul data-start="1327" data-end="1572">
<li data-start="1327" data-end="1367">
<p data-start="1329" data-end="1367">flat rotation curves at large radii,</p>
</li>
<li data-start="1368" data-end="1402">
<p data-start="1370" data-end="1402">rising/declining inner curves,</p>
</li>
<li data-start="1403" data-end="1438">
<p data-start="1405" data-end="1438">baryonic Tully–Fisher relation,</p>
</li>
<li data-start="1439" data-end="1476">
<p data-start="1441" data-end="1476">low-acceleration regime behavior,</p>
</li>
<li data-start="1477" data-end="1530">
<p data-start="1479" data-end="1530">correlation between baryons and velocity profile,</p>
</li>
<li data-start="1531" data-end="1572">
<p data-start="1533" data-end="1572">morphology-dependent rotation patterns.</p>
</li>
</ul>
<p data-start="1574" data-end="1684">If TTA can match SPARC without invoking dark matter halos, it passes one of the hardest tests in astrophysics.</p>
<hr data-start="1686" data-end="1689">
<h1 data-start="1691" data-end="1726"><strong data-start="1693" data-end="1726">3. Workflow of the Validation</strong></h1>
<p data-start="1728" data-end="1753">The pipeline consists of:</p>
<hr data-start="1755" data-end="1758">
<h2 data-start="1760" data-end="1786"><strong data-start="1763" data-end="1786">3.1 Load SPARC data</strong></h2>
<p data-start="1788" data-end="1849">SPARC entries appear in the dataset with <code data-start="1829" data-end="1848">"source": "SPARC"</code>.</p>
<pre class="overflow-visible!" data-start="1851" data-end="1961"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">from</span></span><span> d10z.data </span><span><span class="hljs-keyword">import</span></span><span> load_dataset
sparc = [g </span><span><span class="hljs-keyword">for</span></span><span> g </span><span><span class="hljs-keyword">in</span></span><span> load_dataset() </span><span><span class="hljs-keyword">if</span></span><span> g[</span><span><span class="hljs-string">"source"</span></span><span>] == </span><span><span class="hljs-string">"SPARC"</span></span><span>]
</span></span></code></div></div></pre>
<hr data-start="1963" data-end="1966">
<h2 data-start="1968" data-end="2013"><strong data-start="1971" data-end="2013">3.2 Run TTA rotation curve predictions</strong></h2>
<pre class="overflow-visible!" data-start="2015" data-end="2133"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">from</span></span><span> d10z.models </span><span><span class="hljs-keyword">import</span></span><span> TTAModel
model = TTAModel()

pred_curve = model.predict_rotation_curve(sparc[</span><span><span class="hljs-number">0</span></span><span>])
</span></span></code></div></div></pre>
<p data-start="2135" data-end="2150">The model uses:</p>
<ul data-start="2152" data-end="2261">
<li data-start="2152" data-end="2174">
<p data-start="2154" data-end="2174">Φ-field generation</p>
</li>
<li data-start="2175" data-end="2209">
<p data-start="2177" data-end="2209">Sahana Law (gradient dynamics)</p>
</li>
<li data-start="2210" data-end="2228">
<p data-start="2212" data-end="2228">Isis smoothing</p>
</li>
<li data-start="2229" data-end="2261">
<p data-start="2231" data-end="2261">nodal density interpretation</p>
</li>
</ul>
<hr data-start="2263" data-end="2266">
<h2 data-start="2268" data-end="2314"><strong data-start="2271" data-end="2314">3.3 Compare prediction with observation</strong></h2>
<p data-start="2316" data-end="2348">Using the Reconciliation Engine:</p>
<pre class="overflow-visible!" data-start="2350" data-end="2464"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">from</span></span><span> d10z.reconciliation </span><span><span class="hljs-keyword">import</span></span><span> reconcile_rotation_curve
result = reconcile_rotation_curve(sparc[</span><span><span class="hljs-number">0</span></span><span>])
</span></span></code></div></div></pre>
<p data-start="2466" data-end="2486">The output includes:</p>
<ul data-start="2488" data-end="2566">
<li data-start="2488" data-end="2512">
<p data-start="2490" data-end="2512">predicted velocities</p>
</li>
<li data-start="2513" data-end="2536">
<p data-start="2515" data-end="2536">observed velocities</p>
</li>
<li data-start="2537" data-end="2550">
<p data-start="2539" data-end="2550">residuals</p>
</li>
<li data-start="2551" data-end="2557">
<p data-start="2553" data-end="2557">χ²</p>
</li>
<li data-start="2558" data-end="2566">
<p data-start="2560" data-end="2566">RMSE</p>
</li>
</ul>
<hr data-start="2568" data-end="2571">
<h1 data-start="2573" data-end="2594"><strong data-start="2575" data-end="2594">4. Metrics Used</strong></h1>
<h3 data-start="2596" data-end="2639"><strong data-start="2600" data-end="2637">1. RMSE (Root Mean Squared Error)</strong></h3>
<p data-start="2640" data-end="2677">Measures deviation across all points.</p>
<h3 data-start="2679" data-end="2708"><strong data-start="2683" data-end="2708">2. χ² Goodness-of-Fit</strong></h3>
<p data-start="2709" data-end="2770">Tests statistical agreement with observational uncertainties.</p>
<h3 data-start="2772" data-end="2810"><strong data-start="2776" data-end="2810">3. Velocity-Gradient Agreement</strong></h3>
<p data-start="2811" data-end="2840">Compares slope and curvature.</p>
<h3 data-start="2842" data-end="2870"><strong data-start="2846" data-end="2870">4. Residual Envelope</strong></h3>
<p data-start="2871" data-end="2912">Checks systematic deviation across radii.</p>
<h3 data-start="2914" data-end="2954"><strong data-start="2918" data-end="2954">5. Inner vs Outer Region Metrics</strong></h3>
<p data-start="2955" data-end="2975">Separately measures:</p>
<ul data-start="2977" data-end="3071">
<li data-start="2977" data-end="3014">
<p data-start="2979" data-end="3014">inner rotation (baryon dominated)</p>
</li>
<li data-start="3015" data-end="3071">
<p data-start="3017" data-end="3071">outer rotation (where TTA must match the flat curve)</p>
</li>
</ul>
<hr data-start="3073" data-end="3076">
<h1 data-start="3078" data-end="3106"><strong data-start="3080" data-end="3106">5. Example Output Plot</strong></h1>
<p data-start="3108" data-end="3146">The framework generates plots such as:</p>
<ul data-start="3148" data-end="3265">
<li data-start="3148" data-end="3185">
<p data-start="3150" data-end="3185">predicted curve vs observed curve</p>
</li>
<li data-start="3186" data-end="3205">
<p data-start="3188" data-end="3205">error residuals</p>
</li>
<li data-start="3206" data-end="3232">
<p data-start="3208" data-end="3232">Φ-field radial profile</p>
</li>
<li data-start="3233" data-end="3265">
<p data-start="3235" data-end="3265">smoothing effects (Isis Law)</p>
</li>
</ul>
<p data-start="3267" data-end="3281">Example usage:</p>
<pre class="overflow-visible!" data-start="3283" data-end="3310"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>result.plot()
</span></span></code></div></div></pre>
<p data-start="3312" data-end="3353">This produces publication-ready graphics.</p>
<hr data-start="3355" data-end="3358">
<h1 data-start="3360" data-end="3394"><strong data-start="3362" data-end="3394">6. Scientific Interpretation</strong></h1>
<p data-start="3396" data-end="3424">If TTA matches SPARC curves:</p>
<ul data-start="3426" data-end="3628">
<li data-start="3426" data-end="3461">
<p data-start="3428" data-end="3461">no dark matter halo is required</p>
</li>
<li data-start="3462" data-end="3500">
<p data-start="3464" data-end="3500">baryonic scaling emerges naturally</p>
</li>
<li data-start="3501" data-end="3564">
<p data-start="3503" data-end="3564">informational gradient dynamics may explain galaxy rotation</p>
</li>
<li data-start="3565" data-end="3628">
<p data-start="3567" data-end="3628">Φ-field behavior provides effective gravitational potential</p>
</li>
</ul>
<p data-start="3630" data-end="3643">If TTA fails:</p>
<ul data-start="3645" data-end="3764">
<li data-start="3645" data-end="3680">
<p data-start="3647" data-end="3680">parameters must be recalibrated</p>
</li>
<li data-start="3681" data-end="3722">
<p data-start="3683" data-end="3722">Φ-field structure may need refinement</p>
</li>
<li data-start="3723" data-end="3764">
<p data-start="3725" data-end="3764">Sahana or Isis laws may need revision</p>
</li>
</ul>
<p data-start="3766" data-end="3820">The goal is <strong data-start="3778" data-end="3800">scientific honesty</strong>, not curve-fitting.</p>
<hr data-start="3822" data-end="3825">
<h1 data-start="3827" data-end="3857"><strong data-start="3829" data-end="3857">7. Full Batch Validation</strong></h1>
<p data-start="3859" data-end="3895">You can validate all SPARC galaxies:</p>
<pre class="overflow-visible!" data-start="3897" data-end="3979"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">from</span></span><span> d10z.validation </span><span><span class="hljs-keyword">import</span></span><span> validate_sparc
report = validate_sparc()
</span></span></code></div></div></pre>
<p data-start="3981" data-end="3997">Outputs include:</p>
<ul data-start="3999" data-end="4111">
<li data-start="3999" data-end="4021">
<p data-start="4001" data-end="4021">per-galaxy metrics</p>
</li>
<li data-start="4022" data-end="4048">
<p data-start="4024" data-end="4048">aggregated performance</p>
</li>
<li data-start="4049" data-end="4076">
<p data-start="4051" data-end="4076">distribution histograms</p>
</li>
<li data-start="4077" data-end="4111">
<p data-start="4079" data-end="4111">best-fit parameter suggestions</p>
</li>
</ul>
<p data-start="4113" data-end="4137">Reports are saved under:</p>
<pre class="overflow-visible!" data-start="4139" data-end="4194"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>docs/validation/sparc/
output/validation/sparc/
</span></span></code></div></div></pre>
<hr data-start="4196" data-end="4199">
<h1 data-start="4201" data-end="4251"><strong data-start="4203" data-end="4251">8. SPARC-TTA Comparison with Standard Models</strong></h1>
<p data-start="4253" data-end="4277">The validator also runs:</p>
<ul data-start="4279" data-end="4366">
<li data-start="4279" data-end="4303">
<p data-start="4281" data-end="4303"><strong data-start="4281" data-end="4301">ΛCDM (NFW halos)</strong></p>
</li>
<li data-start="4304" data-end="4336">
<p data-start="4306" data-end="4336"><strong data-start="4306" data-end="4334">MOND (a₀-based dynamics)</strong></p>
</li>
<li data-start="4337" data-end="4366">
<p data-start="4339" data-end="4366"><strong data-start="4339" data-end="4364">Newtonian predictions</strong></p>
</li>
</ul>
<p data-start="4368" data-end="4422">This enables qualitative and quantitative comparisons:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Model | Strengths | Weaknesses
-- | -- | --
ΛCDM | works at large scales | requires invisible halos
MOND | fits rotation curves well | limited cosmological reach
TTA | geometric–informational basis | requires empirical testing
Newtonian | simple | fails for galaxies

</div></div>
<hr data-start="4739" data-end="4742">
<h1 data-start="4744" data-end="4774"><strong data-start="4746" data-end="4774">9. Reproducible Notebook</strong></h1>
<p data-start="4776" data-end="4823">A full reproducible validation notebook exists:</p>
<pre class="overflow-visible!" data-start="4825" data-end="4867"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>notebooks/01_reproduce_sparc.ipynb
</span></span></code></div></div></pre>
<p data-start="4869" data-end="4881">It includes:</p>
<ul data-start="4883" data-end="4976">
<li data-start="4883" data-end="4899">
<p data-start="4885" data-end="4899">data loading</p>
</li>
<li data-start="4900" data-end="4921">
<p data-start="4902" data-end="4921">model predictions</p>
</li>
<li data-start="4922" data-end="4940">
<p data-start="4924" data-end="4940">reconciliation</p>
</li>
<li data-start="4941" data-end="4966">
<p data-start="4943" data-end="4966">statistical summaries</p>
</li>
<li data-start="4967" data-end="4976">
<p data-start="4969" data-end="4976">plots</p>
</li>
</ul>
<p data-start="4978" data-end="5044">This notebook is designed for publication-quality reproducibility.</p>
<hr data-start="5046" data-end="5049">
<h1 data-start="5051" data-end="5078"><strong data-start="5053" data-end="5078">10. Future Extensions</strong></h1>
<p data-start="5080" data-end="5115">Upcoming SPARC validation upgrades:</p>
<ul data-start="5117" data-end="5320">
<li data-start="5117" data-end="5158">
<p data-start="5119" data-end="5158">Bayesian best-fit parameter inference</p>
</li>
<li data-start="5159" data-end="5203">
<p data-start="5161" data-end="5203">error propagation through Φ-field solver</p>
</li>
<li data-start="5204" data-end="5250">
<p data-start="5206" data-end="5250">deeper analysis of low-acceleration regime</p>
</li>
<li data-start="5251" data-end="5288">
<p data-start="5253" data-end="5288">baryonic scaling relation testing</p>
</li>
<li data-start="5289" data-end="5320">
<p data-start="5291" data-end="5320">automatic anomaly detection</p></li></ul><!--EndFragment-->
</body>
</html>