Citing the Dataset

Esta página establece la forma oficial de citar el proyecto TTA-Universal-Dataset en publicaciones científicas, artículos, tesis, reportes técnicos o software.
La citación correcta garantiza trazabilidad académica y adecuada atribución del trabajo.

1. Forma general de citación

Una vez generado el DOI de Zenodo, la citación debe seguir el formato estándar:

Apellido, Nombre. (Año). TTA-Universal-Dataset (Versión X.Y.Z). Zenodo. DOI: https://doi.org/xxxxxxx

Hasta que el DOI esté disponible, esta plantilla servirá como guía.

Ejemplo genérico:

quantumd10z-ctrl (2025). TTA-Universal-Dataset (Version 0.1.0). Zenodo. https://doi.org/XXXX/zenodo.XXXXXXX


Una vez generado el DOI real, se sustituye la URL.

2. Forma recomendada (APA 7ª edición)
quantumd10z-ctrl. (2025). TTA-Universal-Dataset (Version 0.1.0) [Data set]. Zenodo. https://doi.org/XXXX/zenodo.XXXXXXX

3. Forma recomendada (Chicago)
quantumd10z-ctrl. "TTA-Universal-Dataset." Version 0.1.0. 2025. Zenodo. https://doi.org/XXXX/zenodo.XXXXXXX

4. Forma recomendada (BibTeX)

Ejemplo:

@dataset{tta_universal_dataset_2025,
  author       = {quantumd10z-ctrl},
  title        = {TTA-Universal-Dataset},
  year         = {2025},
  version      = {0.1.0},
  publisher    = {Zenodo},
  doi          = {10.XXXX/zenodo.XXXXXXX},
  url          = {https://doi.org/10.XXXX/zenodo.XXXXXXX}
}


Se actualizará con el DOI real después del primer release.

5. Concept DOI vs Version DOI

Zenodo genera dos tipos de DOI:

5.1 Concept DOI

Representa todo el proyecto, independiente de la versión.
Se usa para citaciones generales.

Ejemplo:

10.5281/zenodo.123456

5.2 Version DOI

Representa una versión específica del dataset.
Se usa para citaciones precisas y reproducibles.

Ejemplo:

10.5281/zenodo.1234567


Ambos deben aparecer en el README una vez generados.

6. Ubicación del DOI en el repositorio

Una vez creado el primer release, se añadirá en:

Parte superior del README.md (badge automático)

Sección de documentación (esta página)

CITATION.cff

Página inicial del Wiki (referencia cruzada)

7. CITATION.cff (requerido por GitHub/Zenodo)

La siguiente plantilla es la sugerida para incluir en la raíz del repositorio:

cff-version: 1.2.0
title: "TTA-Universal-Dataset"
message: "If you use this dataset, please cite it using the metadata below."
authors:
  - family-names: "quantumd10z-ctrl"
    given-names: ""
license: "MIT"
version: "0.1.0"
doi: "10.XXXX/zenodo.XXXXXXX"
url: "https://github.com/quantumd10z-ctrl/TTA-Universal-Dataset"


Debe actualizarse cuando el DOI esté disponible.

8. Recomendación académica

Siempre que sea posible:

citar el Version DOI para reproducibilidad exacta,

citar el Concept DOI cuando el proyecto completo sea relevante.

9. Estado actual

Release inicial creado: sí

DOI Zenodo generado: pendiente

CITATION.cff: pendiente de actualización automática

Una vez publicado el DOI, esta página se actualizará.