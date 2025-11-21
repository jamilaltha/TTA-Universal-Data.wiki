<html>
<body>
<!--StartFragment--><h1 data-start="174" data-end="204"><strong data-start="176" data-end="204">Data Model Specification</strong></h1>
<p data-start="206" data-end="440">Esta página define el modelo de datos oficial utilizado en <code data-start="265" data-end="290">TTA_UNIVERSAL_V01.jsonl</code>.<br data-start="291" data-end="294">
El objetivo es establecer un estándar único, verificable y reproducible para todos los registros del dataset, independiente del dominio de origen.</p>
<p data-start="442" data-end="511">El modelo es obligatorio para cualquier futura expansión del dataset.</p>
<hr data-start="513" data-end="516">
<h2 data-start="518" data-end="539">1. Formato general</h2>
<p data-start="541" data-end="670">El dataset completa se distribuye en <strong data-start="578" data-end="600">JSON Lines (JSONL)</strong>.<br data-start="601" data-end="604">
Cada línea del archivo corresponde a un objeto JSON independiente.</p>
<p data-start="672" data-end="683">Requisitos:</p>
<ul data-start="685" data-end="858">
<li data-start="685" data-end="724">
<p data-start="687" data-end="724">cada línea debe ser un JSON válido;</p>
</li>
<li data-start="725" data-end="782">
<p data-start="727" data-end="782">no se permite una estructura con arrays a nivel raíz;</p>
</li>
<li data-start="783" data-end="813">
<p data-start="785" data-end="813">no se permite indentación;</p>
</li>
<li data-start="814" data-end="858">
<p data-start="816" data-end="858">cada objeto debe cumplir con este esquema.</p>
</li>
</ul>
<hr data-start="860" data-end="863">
<h2 data-start="865" data-end="901">2. Campos obligatorios del modelo</h2>
<p data-start="903" data-end="962">Cada registro debe contener al menos los siguientes campos:</p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Campo | Tipo | Descripción
-- | -- | --
domain | string | Dominio científico al que pertenece el registro.
source_type | string | Tipo de origen (local_raw, external_link).
external_links | array[string] | Lista de URLs oficiales asociadas.

</div></div>
<hr data-start="1767" data-end="1770">
<h2 data-start="1772" data-end="1797">4. Esquema JSON formal</h2>
<p data-start="1799" data-end="1872">A continuación se presenta el esquema formal recomendado para validación:</p>
<pre class="overflow-visible!" data-start="1874" data-end="2785"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"type"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"object"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"required"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-string">"domain"</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-string">"source_type"</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-string">"external_links"</span></span><span><span class="hljs-punctuation">]</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"properties"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
    </span><span><span class="hljs-attr">"domain"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
      </span><span><span class="hljs-attr">"type"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"string"</span></span><span>
    </span><span><span class="hljs-punctuation">}</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"source_type"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
      </span><span><span class="hljs-attr">"type"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"string"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"enum"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-string">"local_raw"</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-string">"external_link"</span></span><span><span class="hljs-punctuation">]</span></span><span>
    </span><span><span class="hljs-punctuation">}</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"source_path"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
      </span><span><span class="hljs-attr">"type"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-string">"string"</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-string">"null"</span></span><span><span class="hljs-punctuation">]</span></span><span>
    </span><span><span class="hljs-punctuation">}</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"external_links"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
      </span><span><span class="hljs-attr">"type"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"array"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"items"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
        </span><span><span class="hljs-attr">"type"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"string"</span></span><span><span class="hljs-punctuation">,</span></span><span>
        </span><span><span class="hljs-attr">"pattern"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"^https?://"</span></span><span>
      </span><span><span class="hljs-punctuation">}</span></span><span>
    </span><span><span class="hljs-punctuation">}</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"data"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
      </span><span><span class="hljs-attr">"type"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-string">"object"</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-string">"null"</span></span><span><span class="hljs-punctuation">]</span></span><span>
    </span><span><span class="hljs-punctuation">}</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"notes"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
      </span><span><span class="hljs-attr">"type"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-string">"string"</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-string">"null"</span></span><span><span class="hljs-punctuation">]</span></span><span>
    </span><span><span class="hljs-punctuation">}</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"tta_model"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
      </span><span><span class="hljs-attr">"type"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-string">"object"</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-string">"null"</span></span><span><span class="hljs-punctuation">]</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"properties"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
        </span><span><span class="hljs-attr">"independent_variable"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span> </span><span><span class="hljs-attr">"type"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"string"</span></span><span> </span><span><span class="hljs-punctuation">}</span></span><span><span class="hljs-punctuation">,</span></span><span>
        </span><span><span class="hljs-attr">"parameters"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
          </span><span><span class="hljs-attr">"type"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"object"</span></span><span><span class="hljs-punctuation">,</span></span><span>
          </span><span><span class="hljs-attr">"properties"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
            </span><span><span class="hljs-attr">"f"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span> </span><span><span class="hljs-attr">"type"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-string">"number"</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-string">"string"</span></span><span><span class="hljs-punctuation">]</span></span><span> </span><span><span class="hljs-punctuation">}</span></span><span><span class="hljs-punctuation">,</span></span><span>
            </span><span><span class="hljs-attr">"Zn"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span> </span><span><span class="hljs-attr">"type"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-string">"number"</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-string">"string"</span></span><span><span class="hljs-punctuation">]</span></span><span> </span><span><span class="hljs-punctuation">}</span></span><span>
          </span><span><span class="hljs-punctuation">}</span></span><span>
        </span><span><span class="hljs-punctuation">}</span></span><span>
      </span><span><span class="hljs-punctuation">}</span></span><span>
    </span><span><span class="hljs-punctuation">}</span></span><span>
  </span><span><span class="hljs-punctuation">}</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2787" data-end="2870">Este esquema permite validar el archivo con cualquier librería JSONSchema estándar.</p>
<hr data-start="2872" data-end="2875">
<h2 data-start="2877" data-end="2917">5. Reglas adicionales de consistencia</h2>
<p data-start="2919" data-end="2959">Para mantener la integridad del dataset:</p>
<ol data-start="2961" data-end="3285">
<li data-start="2961" data-end="3036">
<p data-start="2964" data-end="3036"><code data-start="2964" data-end="2972">domain</code> debe referirse a uno de los dominios documentados en el Wiki.</p>
</li>
<li data-start="3037" data-end="3087">
<p data-start="3040" data-end="3087"><code data-start="3040" data-end="3056">external_links</code> deben ser URLs verificables.</p>
</li>
<li data-start="3088" data-end="3155">
<p data-start="3091" data-end="3155"><code data-start="3091" data-end="3097">data</code> no puede contener arrays o objetos vacíos innecesarios.</p>
</li>
<li data-start="3156" data-end="3195">
<p data-start="3159" data-end="3195">Los registros no deben duplicarse.</p>
</li>
<li data-start="3196" data-end="3285">
<p data-start="3199" data-end="3285">No se permite contenido que altere valores originales de datos científicos cargados.</p>
</li>
</ol>
<hr data-start="3287" data-end="3290">
<h2 data-start="3292" data-end="3340">6. Procesamiento de dominios con datos reales</h2>
<p data-start="3342" data-end="3430">Cuando un dominio incluye datos reales (ej. SPARC, SDSS), el campo <code data-start="3409" data-end="3415">data</code> debe reflejar:</p>
<ul data-start="3432" data-end="3584">
<li data-start="3432" data-end="3456">
<p data-start="3434" data-end="3456">claves normalizadas,</p>
</li>
<li data-start="3457" data-end="3492">
<p data-start="3459" data-end="3492">datos numéricos sin alteración,</p>
</li>
<li data-start="3493" data-end="3541">
<p data-start="3495" data-end="3541">conversión segura desde el archivo original,</p>
</li>
<li data-start="3542" data-end="3584">
<p data-start="3544" data-end="3584">preservación de resolución científica.</p>
</li>
</ul>
<p data-start="3586" data-end="3650">No se realiza interpolación, filtrado ni modificación analítica.</p>
<hr data-start="3652" data-end="3655">
<h2 data-start="3657" data-end="3684">7. Compatibilidad futura</h2>
<p data-start="3686" data-end="3715">El modelo está diseñado para:</p>
<ul data-start="3717" data-end="3873">
<li data-start="3717" data-end="3738">
<p data-start="3719" data-end="3738">ingestión por IA,</p>
</li>
<li data-start="3739" data-end="3765">
<p data-start="3741" data-end="3765">publicación en Zenodo,</p>
</li>
<li data-start="3766" data-end="3839">
<p data-start="3768" data-end="3839">compatibilidad con PyArrow/Feather si se genera una versión paralela,</p>
</li>
<li data-start="3840" data-end="3873">
<p data-start="3842" data-end="3873">uso en pipelines reproducibles.</p>
</li>
</ul>
<p data-start="3875" data-end="3932">El JSONL será la versión estándar permanente del dataset.</p>
<hr data-start="3934" data-end="3937">
<h2 data-start="3939" data-end="3969">8. Actualización del modelo</h2>
<p data-start="3971" data-end="4011">Cambios permitidos en futuras versiones:</p>
<ul data-start="4013" data-end="4102">
<li data-start="4013" data-end="4038">
<p data-start="4015" data-end="4038">añadir nuevos campos,</p>
</li>
<li data-start="4039" data-end="4078">
<p data-start="4041" data-end="4078">enriquecer <code data-start="4052" data-end="4058">data</code> según el dominio,</p>
</li>
<li data-start="4079" data-end="4102">
<p data-start="4081" data-end="4102">expandir <code data-start="4090" data-end="4101">tta_model</code>.</p>
</li>
</ul>
<p data-start="4104" data-end="4126">Cambios NO permitidos:</p>
<ul data-start="4128" data-end="4288">
<li data-start="4128" data-end="4161">
<p data-start="4130" data-end="4161">eliminar campos obligatorios,</p>
</li>
<li data-start="4162" data-end="4220">
<p data-start="4164" data-end="4220">cambiar significado semántico de un campo ya definido,</p>
</li>
<li data-start="4221" data-end="4288">
<p data-start="4223" data-end="4288">modificar registros históricos en releases ya publicados con DOI.</p></li></ul><!--EndFragment-->
</body>
</html>