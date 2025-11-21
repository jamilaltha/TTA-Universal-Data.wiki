Zenodo DOI Integration

Esta página describe el procedimiento técnico para integrar el repositorio TTA-Universal-Dataset con Zenodo, permitiendo la generación automática de DOI (Digital Object Identifier) para cada release del proyecto.
El objetivo es garantizar trazabilidad científica, preservación a largo plazo y citación formal del dataset.

1. Requisitos previos

Para completar la integración se requieren:

Cuenta Zenodo activa
https://zenodo.org/

Cuenta GitHub conectada a Zenodo
Acceso OAuth habilitado.

Repositorio público en GitHub:
https://github.com/quantumd10z-ctrl/TTA-Universal-Dataset

Al menos un Release creado en GitHub
(los DOI se generan únicamente desde Releases, no desde commits normales).

2. Enlace oficial para activar la integración

Zenodo ↔ GitHub:
https://zenodo.org/account/settings/github/

En este enlace se debe:

autorizar Zenodo con GitHub,

seleccionar el repositorio
TTA-Universal-Dataset,

activar el interruptor de sincronización.

Una vez activado, Zenodo registrará todos los futuros Releases.

3. Flujo de trabajo de sincronización
Paso 1 — Activar el repositorio en Zenodo

En el panel de Zenodo:

Account Settings → GitHub → Connected Repositories


Buscar TTA-Universal-Dataset y habilitarlo.

Paso 2 — Crear un Release en GitHub

Página directa:
https://github.com/quantumd10z-ctrl/TTA-Universal-Dataset/releases/new

Asignar:

Tag: v0.1.0

Título: primera versión del dataset

Cargar archivos si es necesario (JSONL)

Publicar el Release.

Paso 3 — Generación automática del DOI

Zenodo detectará el Release y generará:

un DOI específico de la versión,

un DOI madre (“concept DOI”) para todo el proyecto.

Los DOI estarán disponibles en:
https://zenodo.org/account/uploads

y también en la página pública del depósito.

4. Estructura de DOI generados

Zenodo genera dos tipos:

4.1 DOI de versión

Ejemplo (formato):

10.5281/zenodo.xxxxxxx


Cada release obtiene un DOI distinto.

4.2 Concept DOI (persistente)

Ejemplo (formato):

10.5281/zenodo.yyyyyyy


Este no cambia y representa el proyecto completo.

El Concept DOI es el que se recomienda para citación académica.

5. Archivos que deben incluirse en un release

Para cumplir con estándares de preservación y reproducibilidad, cada release debe contener:

TTA_UNIVERSAL_V01.jsonl

README.md

LICENSE

CITATION.cff

Cualquier archivo adicional relevante

El dataset no debe depender de archivos externos no incluidos en el release.

6. CITATION.cff recomendado

Se recomienda incluir un archivo CITATION.cff en la raíz del repositorio.
Ejemplo básico:

cff-version: 1.2.0
title: "TTA-Universal-Dataset"
message: "If you use this dataset, please cite it accordingly."
authors:
  - family-names: "quantumd10z-ctrl"
    given-names: "Author"
license: "MIT"


Este archivo será detectado automáticamente por GitHub y por Zenodo.

7. Actualización de DOI en el README

Una vez generado el DOI, debe añadirse en la parte superior del README:

[![DOI](https://zenodo.org/badge/DOI/10.xxxx/zenodo.xxxxxxx.svg)](https://doi.org/10.xxxx/zenodo.xxxxxxx)


Esto permite:

indexación correcta,

citación académica directa,

integración en metadatos externos.

8. Control de versiones recomendado

El proyecto seguirá un esquema estándar:

v0.1.0 — versión inicial del dataset

v0.2.0 — ampliación con extracción automatizada

v1.0.0 — dataset completo multi-dominio

Cada cambio significativo debe marcarse como release para asegurar la generación de DOI.

9. Verificación post-integración

Una vez creado el primer release, verificar:

DOI generado correctamente,

depósito público visible en Zenodo,

badges disponibles,

metadatos registrados correctamente,

replicabilidad validada.