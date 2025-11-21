Dataset Structure

Esta página describe la estructura interna del archivo TTA_UNIVERSAL_V01.jsonl, el modelo de datos aplicado y las convenciones adoptadas para garantizar reproducibilidad científica, trazabilidad y compatibilidad con herramientas de análisis.

1. Formato del archivo

El dataset está construido en JSON Lines (JSONL).
Cada línea del archivo representa un registro autocontenido en formato JSON.

Características principales:

No existe un objeto raíz.

No hay arrays globales.

Cada línea puede procesarse de manera independiente.

Es compatible con pipelines masivos, LLM ingestion, RAG y sistemas distribuidos.

2. Estructura general de un registro

Cada entrada debe seguir esta estructura mínima:

{
  "domain": "STRING",
  "source_type": "STRING",
  "source_path": "STRING or null",
  "external_links": ["LIST of URLs"],
  "data": { "CONTENT if applicable" },
  "notes": "STRING if applicable"
}

3. Definición de campos
domain

Categoría científica del registro. Ejemplos:

SPARC

SDSS

LHC

CMB

FOREX

COSMOLOGY

QUANTUM

QKD

source_type

Indica el origen del dato:

local_raw — datos reales incluidos en el repositorio

external_link — referencias a datasets oficiales alojados externamente

source_path

Ruta interna del archivo local utilizado.
Se aplica únicamente para dominios con datos reales incluidos en el repositorio.

external_links

Lista de URLs oficiales verificadas que corresponden al dataset base.

data

Contenido específico del registro.
Este campo solo existe en dominios con datos reales (por ejemplo, SPARC y SDSS).

notes

Campo opcional para información adicional, contexto o instrucciones.

4. Dominios incluidos en la versión actual
Dominios con datos reales integrados

SPARC

SDSS

Dominios referenciados mediante fuentes externas

FOREX

FINANCE

CMB

LHC

QUANTUM

QKD

COSMOLOGY

5. Control de calidad aplicado

Verificación de que todos los registros contienen el campo obligatorio domain.

Confirmación de que no existen líneas duplicadas.

Validación de JSON correcto en cada línea.

Homogeneización de URLs externas y estructura interna.

Auditoría del archivo final sin inconsistencias.

6. Alcances del dataset

Compatible con ingestion en LLMs.

Base para análisis multi-dominio.

Diseñado para integración con Zenodo (DOI).

Orientado a reproducibilidad científica y trazabilidad inter-dominio.

7. Versionado

Versión actual: v0.1.0

Estructura estable para futuras extensiones (v0.2, v1.0).