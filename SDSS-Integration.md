SDSS Integration

Esta página describe el proceso de integración de datos del Sloan Digital Sky Survey (SDSS) dentro del dataset TTA_UNIVERSAL_V01.jsonl, así como la estructura adoptada para asegurar compatibilidad científica y reproducibilidad.

1. Objetivo de la integración SDSS

Los datos de SDSS proporcionan un conjunto robusto para:

propiedades fotométricas,

espectroscopía,

parámetros físicos derivados,

distribuciones morfológicas,

y validación cruzada con modelos TTA.

El propósito de esta integración es establecer un muestrario verificable y trazable desde la fuente oficial.

2. Fuente de datos SDSS utilizada

Los datos fueron obtenidos desde:

SDSS DR12 Tools (CrossID, spectra, photometry)

SDSS SkyServer SQL

Endpoints explorados:

Nearest Object

Photometric catalogs

Spectroscopic catalogs

Plate/MJD/Fiber retrieval

Los archivos JSON originales subidos por el usuario provienen de consultas válidas vía SkyServer.

Ejemplo de archivo base cargado:

/mnt/data/Skyserver_SQL11_21_2025 11_42_57 AM.json

3. Inclusión de SDSS dentro del JSONL

Los registros SDSS aparecen con el campo:

"domain": "SDSS"


Estructura recomendada:

{
  "domain": "SDSS",
  "source_type": "local_raw",
  "source_path": "SDSS_SAMPLE.jsonl",
  "external_links": [
    "https://skyserver.sdss.org/",
    "https://api.sdss.org/",
    "https://www.sdss.org/dr12/"
  ],
  "data": {
    "ra": ...,
    "dec": ...,
    "objid": ...,
    "specobjid": ...,
    "plate": ...,
    "mjd": ...,
    "fiberid": ...,
    "redshift": ...,
    "magnitudes": { ... }
  }
}

4. Campos integrados desde SDSS

Según la disponibilidad del archivo cargado por el usuario, los registros SDSS pueden contener:

4.1 Identificadores

objID

specObjID

plate

mjd

fiberID

4.2 Posición

ra

dec

4.3 Datos espectrales

z o redshift

z_err

class (STAR, GALAXY, QSO)

4.4 Datos fotométricos

u, g, r, i, z magnitudes

errores fotométricos

extinciones (cuando aplicable)

5. Validación de datos SDSS

Para cada registro SDSS incluido, se verifica:

Consistencia de ra y dec en grados.

Integridad de identificadores (objID, specObjID).

Que la entrada sea legible como JSON sin modificación numérica.

Que los campos provengan directamente del archivo cargado.

6. Uso de SDSS en el marco TTA

Los datos SDSS pueden emplearse para:

correlaciones TTA entre dinámica local y estructura galáctica,

análisis complementarios con SPARC,

estudios nodales de distribución de masa y luminosidad,

validación cruzada con espectros reales,

entrenamiento de modelos IA multi-dominio.

7. Limitaciones actuales

Solo se incluyen muestras cargadas explícitamente por el usuario.

No se realiza aún una extracción masiva automatizada.

En la versión actual, SDSS es un dominio complementario, no el dataset principal.

La expansión completa se planifica para v0.2.