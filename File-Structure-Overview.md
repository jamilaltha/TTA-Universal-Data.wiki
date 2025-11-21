File Structure Overview

Esta página documenta la estructura actual del repositorio TTA-Universal-Dataset, organizada para facilitar trazabilidad, mantenimiento y reproducción científica.
El objetivo es establecer una convención clara y estable para releases futuros.

1. Estructura general del repositorio

La estructura básica del repositorio es la siguiente:

TTA-Universal-Dataset/
│
├── TTA_UNIVERSAL_V01.jsonl
├── README.md
├── LICENSE
├── CITATION.cff
│
├── wiki/        (generado automáticamente por GitHub, no se versiona)
│
├── external_sources/
│   └── sources_raw_links.txt
│
├── scripts/
│   ├── validate_jsonl.py
│   └── download_external_data.py
│
└── notebooks/
    └── TTA_exploration.ipynb


Nota:
Algunos archivos aún no existen y se generarán cuando se formalice la estructura completa.
El propósito de esta página es definir la organización estándar que debe mantener el repositorio.

2. Descripción de los componentes principales
2.1 TTA_UNIVERSAL_V01.jsonl

Archivo principal del dataset.
Contiene todos los registros JSONL organizados por dominio.

Es el único archivo obligatorio en cada release.

2.2 README.md

Descripción general del proyecto e instrucciones básicas.
Debe incluir:

Enlace a la Wiki

Enlace al DOI (cuando esté disponible)

Enlace al release actual

2.3 LICENSE

Archivo de licencia.
Recomendación: MIT o equivalente.

2.4 CITATION.cff

Archivo utilizado por GitHub y Zenodo para generar metadatos de citación.
Debe contener:

Nombre del proyecto

Autor

Año

Enlace DOI

3. Directorios
3.1 /external_sources

Contiene:

Enlaces oficiales utilizados en los dominios

Notas de trazabilidad

Documentación mínima asociada a datasets externos

No contiene datasets descargados, solo referencias.

3.2 /scripts

Incluye herramientas internas de utilidad para el proyecto:

validate_jsonl.py: validación de la estructura del dataset

download_external_data.py: plantilla para futuras descargas automatizadas

Los scripts no deben realizar procesamiento destructivo del dataset.

3.3 /notebooks

Carpeta opcional para documentación computacional de apoyo.

Contiene:

notebooks de análisis,

ejemplos de uso del dataset,

visualizaciones exploratorias.

No es obligatorio incluir notebooks en releases de Zenodo.

4. Archivos considerados opcionales

Los siguientes elementos pueden existir pero no son obligatorios:

schema/ — JSON schemas formales

docs/ — documentación complementaria

tests/ — validaciones unitarias

shards/ — divisiones del JSONL para entrenamiento IA

Si se añaden, deben documentarse aquí.

5. Convenciones de nombres
Archivos dataset:

TTA_UNIVERSAL_VXX.jsonl

XX corresponde a la versión.

El archivo nunca debe renombrarse después de publicado en un release.

Scripts internos:

snake_case

Notebooks:

Dominio_Descripcion.ipynb

6. Reglas para releases

Cada release del dataset debe incluir:

el archivo JSONL correspondiente

README actualizado

CITATION.cff

LICENSE

un tag semántico (v0.1.0, v0.2.0, etc.)

7. Relación con Zenodo

Zenodo indexa:

el archivo JSONL

los metadatos

la estructura declarada en releases

CITATION.cff

No indexa la Wiki.

Por ello, la Wiki debe mantenerse alineada con las versiones del dataset.