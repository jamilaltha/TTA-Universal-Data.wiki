SPARC Data Documentation

Esta página documenta la estructura, contenido y uso de los datos SPARC integrados en el dataset TTA_UNIVERSAL_V01.jsonl.
SPARC es una de las bases de datos más precisas disponibles para curvas de rotación galáctica y análisis dinámicos de materia bariónica.

1. Descripción general

SPARC (Spitzer Photometry and Accurate Rotation Curves) incluye:

175 galaxias

Fotometría 3.6 μm

Curvas de rotación de alta resolución

Componentes: disco, gas, bulge

Modelos de masa y perfiles dinámicos

Es una base fundamental para estudios de dinámica galáctica.

2. Archivos SPARC originales utilizados

Los datos proceden de los archivos oficiales:

SPARC_Lelli2016c.mrt.txt

MassModels_Lelli2016c.mrt.txt

Bulges.mrt.txt

wise_ii.table1.txt

Fuente oficial SPARC:
http://astroweb.cwru.edu/SPARC/SPARC_Lelli2016c_AllTables.tar.gz

3. SPARC dentro del dataset TTA

Las entradas SPARC en TTA_UNIVERSAL_V01.jsonl están bajo:

"domain": "SPARC"


Cada registro contiene:

{
  "domain": "SPARC",
  "source_type": "local_raw",
  "source_path": "SPARC_MASTER_FULL.jsonl",
  "external_links": [
    "http://astroweb.cwru.edu/SPARC/SPARC_Lelli2016c_AllTables.tar.gz"
  ],
  "data": { ... }
}

4. Estructura de los datos SPARC

El campo "data" es un diccionario que contiene:

4.1 Información de la galaxia

Nombre

Distancia

Inclinación

Magnitudes

Profundidad fotométrica

4.2 Curva de rotación

Series numéricas de:

Radio (kpc)

Velocidad de rotación

Errores asociados

Componentes dinámicos:

v_disk

v_gas

v_bulge

v_total

4.3 Parámetros de masa

Masa del gas

Masa estelar

Relación masa-luz

5. Ejemplo de registro SPARC
{
  "domain": "SPARC",
  "source_type": "local_raw",
  "source_path": "SPARC_MASTER_FULL.jsonl",
  "external_links": [
    "http://astroweb.cwru.edu/SPARC/SPARC_Lelli2016c_AllTables.tar.gz"
  ],
  "data": {
    "galaxy_name": "NGC XXXX",
    "distance_kpc": 1234.5,
    "inclination_deg": 52.1,
    "radius_kpc": [ ... ],
    "v_obs": [ ... ],
    "v_disk": [ ... ],
    "v_gas": [ ... ],
    "v_bulge": [ ... ]
  }
}

6. Validación

Los datos SPARC integrados:

provienen de los MRT originales,

fueron normalizados a un formato JSON estándar,

mantienen valores numéricos sin alteración,

conservan resolución científica completa.

7. Aplicaciones del dominio SPARC

Los registros SPARC son útiles para:

análisis TTA nodal en dinámica galáctica

comparación entre curvas de rotación y bariones

ajuste de parámetros Zₙ

inferencia dinámica sin halos de materia oscura

pruebas de modelos universales multi-escalas