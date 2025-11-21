<html>
<body>
<!--StartFragment--><h2 data-start="307" data-end="354">Dataset Structure — TTA-Universal-Dataset</h2>
<p data-start="356" data-end="498">Esta página describe la estructura interna del dataset <strong data-start="411" data-end="438">TTA_UNIVERSAL_V01.jsonl</strong>, su organización, y su propósito dentro del ecosistema TTA.</p>
<hr data-start="500" data-end="503">
<h1 data-start="505" data-end="535"> Formato general del JSONL</h1>
<p data-start="537" data-end="626">Cada línea del archivo es un objeto JSON independiente.<br data-start="592" data-end="595">
Este formato es compatible con:</p>
<ul data-start="628" data-end="764">
<li data-start="628" data-end="647">
<p data-start="630" data-end="647">LLM fine-tuning</p>
</li>
<li data-start="648" data-end="670">
<p data-start="650" data-end="670">RAG / vectorstores</p>
</li>
<li data-start="671" data-end="691">
<p data-start="673" data-end="691">Python ingestion</p>
</li>
<li data-start="692" data-end="717">
<p data-start="694" data-end="717">Notebooks científicos</p>
</li>
<li data-start="718" data-end="737">
<p data-start="720" data-end="737">Pipelines de ML</p>
</li>
<li data-start="738" data-end="764">
<p data-start="740" data-end="764">Zenodo / GitHub archival</p>
</li>
</ul>
<p data-start="766" data-end="796">Ejemplo mínimo de una entrada:</p>
<pre class="overflow-visible!" data-start="798" data-end="1024"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"domain"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"SPARC"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"source_type"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"local_raw"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"source_path"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"SPARC_MASTER_FULL.jsonl"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"external_links"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span>
    </span><span><span class="hljs-string">"http://astroweb.cwru.edu/SPARC/SPARC_Lelli2016c_AllTables.tar.gz"</span></span><span>
  </span><span><span class="hljs-punctuation">]</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"data"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span> ... </span><span><span class="hljs-punctuation">}</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1026" data-end="1029">
<h1 data-start="1031" data-end="1070"> Campos principales de cada entrada</h1>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Campo | Descripción
-- | --
domain | Dominio científico de la entrada (SPARC, SDSS, LHC, CMB, etc.)
source_type | local_raw o external_link
source_path | Archivo local que contiene datos reales (si aplica)
source_links | Lista de URLs oficiales verificadas
data | Contenido del registro (solo en fuentes reales como SPARC/SDSS)
notes | Información adicional, contexto o instrucciones

</div></div>
<!--EndFragment-->
</body>
</html>