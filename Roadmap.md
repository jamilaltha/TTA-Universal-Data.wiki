Roadmap

Este documento describe la planificación estructural del proyecto TTA-Universal-Dataset, las fases de desarrollo, los objetivos técnicos de cada versión y los hitos necesarios para alcanzar un dataset completo, reproducible y científicamente utilizable en múltiples dominios.

El roadmap está organizado en tres niveles:

Versión 0.x — Desarrollo inicial

Versión 1.x — Consolidación científica

Versión 2.x — Automatización completa y escalamiento

1. Objetivos generales del proyecto

Construir un dataset multi-dominio unificado basado en fuentes científicas verificadas.

Garantizar reproducibilidad, trazabilidad y compatibilidad con Zenodo (DOI).

Establecer un modelo de datos estable para integración con IA.

Normalizar datos provenientes de dominios heterogéneos.

Preparar pipelines completos desde ingestión hasta exportación.

2. Línea de tiempo de lanzamientos
v0.1.0 – Versión inicial (completada)

Estado: Publicada
Contenido:

Estructura JSONL establecida

SPARC integrado (datos reales)

SDSS integrado (muestras iniciales reales)

Dominios externos referenciados

README, Wiki y documentación base creadas

Scripts iniciales de validación

Integración con Zenodo configurada

Objetivo logrado: dataset mínimo funcional, con estructura estable.

v0.2.0 – Normalización ampliada (pendiente)

Objetivos:

Normalizar todos los registros SPARC y SDSS.

Añadir metadatos estándar:

timestamp de ingestión

fuente original

hash de integridad

Añadir esquema JSON validable (JSONSchema).

Añadir notebook demostrativo.

Completar la carpeta external_sources/ con equivalentes verificados.

Resultado esperado: dataset expandido, totalmente coherente.

v0.3.0 – Integración multi-dominio (pendiente)

Objetivos:

Añadir datos reales adicionales de dominios externos cuando sea posible:

muestras ampliadas SDSS

subconjuntos CMB oficiales

perfiles espectrales del LHC (HEPData)

Estandarizar el campo tta_model por dominio.

Incluir herramientas de preprocesamiento por dominio.

Resultado esperado: dataset robusto en múltiples dominios reales.

3. Versión 1.x – Consolidación académica
v1.0.0 – Release de referencia

Objetivos:

Dataset completo, verificado y consistente.

Scripts automáticos para recuperar datos externos.

Validación estadística integrada.

Documentación científica completa para reproducibilidad.

Ampliación de notebooks técnicos.

DOI de versión estable para publicación y citación.

Resultado esperado: primer dataset unificado oficialmente citable.

v1.1.0 – Pipeline científico avanzado

Objetivos:

Incorporar sistemas de validación cruzada por dominio.

Añadir inferencias TTA por dominio (cuando aplicable).

Integración con herramientas de IA para ingestion directa.

Estandarizar conversión a formatos adicionales:

Arrow

Feather

CSV comprimido

Resultado esperado: dataset preparado para investigación avanzada.

4. Versión 2.x – Automatización y escalamiento
v2.0.0 – Ingestión automática

Objetivos:

Pipelines automatizados para descargar datos desde:

SDSS

SPARC

CMB

LHC/HEPData

FRED, CBOE, Macrotrends, etc.

Validación automatizada del JSONL.

Pruebas unitarias completas del pipeline.

Resultado esperado: dataset actualizado automáticamente.

v2.1.0 – Integración con IA a gran escala

Objetivos:

Exportación automática a vectorstores.

Segmentación del JSONL en shards.

Entrenamiento reproducible de embeddings por dominio.

Publicación de modelos auxiliares basados en el dataset.

Resultado esperado: compatibilidad total con ecosistemas IA modernos.

5. Hitos técnicos clave

Estandarización del JSONL (completado)

Integración con Zenodo (completado)

Creación de documentación científica en Wiki (en progreso)

Normalización de SPARC y SDSS (próximo objetivo)

Automatización de descargas externas (objetivo v2.0.0)

Versionado formal con DOI (listo para v1.0.0)

6. Indicadores de calidad (QC)

Validación de estructura JSON

Integridad de campos obligatorios

Revisión de duplicados

Control de fuentes externas

Documentación técnica actualizada

Scripts de ingestión reproducibles

7. Conclusión

El roadmap establece una progresión clara desde un dataset inicial unificado (v0.1.0) hacia un estándar completo apto para investigación científica, difusión académica y consumo por modelos de IA de última generación.

Este roadmap será actualizado conforme el proyecto avance y evolución del repositorio lo requiera