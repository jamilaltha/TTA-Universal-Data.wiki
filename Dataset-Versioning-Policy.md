Dataset Versioning Policy

Este documento establece la política oficial de versionado del proyecto TTA-Universal-Dataset.
Su propósito es garantizar una gestión coherente de versiones, trazabilidad total del dataset y compatibilidad con Zenodo para la generación automática de DOI.

La política se aplica a todas las versiones actuales y futuras del dataset.

1. Principios generales de versionado

El proyecto utiliza versionado semántico, adaptado para datasets científicos:

MAJOR.MINOR.PATCH


Interpretación:

MAJOR — Cambios incompatibles o estructurales.

MINOR — Nuevas funciones o dominios sin romper compatibilidad.

PATCH — Correcciones pequeñas, sin cambios en estructura.

Ejemplo:

v0.1.0

v0.2.0

v1.0.0

v1.0.1

Cada versión publicada debe tener un release GitHub y un DOI Zenodo asociado.

2. Reglas para incrementos de versión
2.1 Incremento PATCH (x.y.Z)

Se usa cuando:

se corrige un error menor,

se arregla una URL,

se actualiza documentación interna,

se corrigen inconsistencias sin modificar datos.

No altera el dataset científico.

Ejemplo válido:
v0.1.0 → v0.1.1

2.2 Incremento MINOR (x.Y.z)

Se usa cuando:

se añaden nuevos dominios,

se integran nuevos registros,

se incrementan datos reales dentro del JSONL,

se actualiza la estructura pero de forma compatible,

se añaden campos opcionales.

Mantiene compatibilidad hacia atrás.

Ejemplo válido:
v0.1.0 → v0.2.0

2.3 Incremento MAJOR (X.y.z)

Se usa solo cuando:

cambia la estructura del JSONL de forma incompatible,

se renombra un campo obligatorio,

se rompe compatibilidad con pipelines anteriores,

se realiza un rediseño completo del dataset.

Ejemplo válido:
v0.9.0 → v1.0.0

3. Reglas obligatorias de publicación

Para cada versión publicada:

Debe existir un release en GitHub.

El release debe contener:

el archivo JSONL final,

LICENSE,

README actualizado,

CITATION.cff.

El release debe activarse con Zenodo para generar DOI.

El tag debe corresponder exactamente a la versión.

El contenido del release no debe modificarse posteriormente.

4. Relación con Zenodo: DOIs y versionado

Cuando se crea un release:

Zenodo genera un DOI de versión (único para esa versión).

Zenodo actualiza un Concept DOI (DOI madre que representa todo el proyecto).

Ejemplo:

DOI específico: 10.5281/zenodo.1234567

Concept DOI: 10.5281/zenodo.123456

El Concept DOI no cambia.
El DOI de versión sí.

5. Reglas de compatibilidad científica

Las siguientes acciones NO pueden realizarse dentro de la misma versión:

modificar valores numéricos del dataset,

añadir o eliminar registros,

cambiar la estructura interna de datos,

alterar URLs externas críticas,

modificar campos existentes en data.

Cualquier cambio de este tipo requiere incremento MINOR o MAJOR.

6. Versionado para múltiples dominios

Cada dominio mantiene registros independientes dentro del mismo JSONL.
Las reglas aplican de la siguiente manera:

Añadir un nuevo dominio → incremento MINOR.

Añadir datos reales significativos a un dominio → incremento MINOR.

Cambiar estructura de un dominio → puede requerir MAJOR.

Ajustes menores dentro de notes → PATCH.

7. Estabilidad de releases

Una vez publicado un release:

no se modifica,

no se reescribe,

no se vuelve a subir,

no se manipula el JSONL incluido.

Para cualquier modificación se publica un release nuevo.

8. Estado actual de versionado

Versión actual: v0.1.0

Tipo: versión inicial pública

Estado: estable

Compatibilidad: base

9. Proyección de versiones futuras

v0.2.0 → normalización ampliada

v0.3.0 → expansión multi-dominio

v1.0.0 → versión científica consolidada

v2.0.0 → pipeline automatizado