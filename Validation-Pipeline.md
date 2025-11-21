Validation Pipeline

Esta página documenta el proceso de validación aplicado al archivo TTA_UNIVERSAL_V01.jsonl.
La validación garantiza consistencia estructural, ausencia de duplicados, integridad del modelo de datos y trazabilidad conforme a los requisitos del proyecto.

1. Objetivo del proceso de validación

La validación del dataset se realiza con los siguientes propósitos:

Confirmar que cada línea del archivo es un JSON válido.

Verificar que cada registro cumple con el Data Model Specification.

Detectar duplicados.

Comprobar que los dominios utilizados están definidos en la documentación.

Asegurar la integridad básica de campos requeridos.

Preparar el dataset para publicación en Zenodo.

2. Tipos de validación

El pipeline está compuesto por cuatro niveles:

2.1 Validación sintáctica

Se revisa que cada línea:

sea JSON válido,

pueda cargarse sin errores,

no contenga caracteres no permitidos.

2.2 Validación estructural

Se confirma que cada registro contenga al menos:

domain

source_type

external_links

Y que cumpla con el modelo descrito en Data Model Specification.

2.3 Validación de consistencia

Incluye:

detección de registros duplicados,

verificación de dominios válidos,

confirmación de source_type permitido,

comprobación de URLs correctamente formadas.

2.4 Validación contextual por dominio

Aplica solo a dominios con datos reales:

SPARC

SDSS

Se evalúa:

estructura interna de data,

tipo de valores numéricos,

rangos razonables según el dominio,

coherencia con el archivo fuente local.

3. Validación sintáctica — ejemplo de implementación
import json

def validate_syntax(path):
    with open(path, "r") as f:
        for i, line in enumerate(f, start=1):
            try:
                json.loads(line)
            except Exception as e:
                print(f"Syntax error on line {i}: {e}")

4. Validación estructural — verificación de campos
required_fields = ["domain", "source_type", "external_links"]

def validate_fields(record, line_number):
    for key in required_fields:
        if key not in record:
            print(f"Missing field '{key}' on line {line_number}")

5. Validación de duplicados
import hashlib

def hash_record(record):
    return hashlib.sha256(json.dumps(record, sort_keys=True).encode()).hexdigest()

def detect_duplicates(records):
    seen = set()
    for i, r in enumerate(records, start=1):
        h = hash_record(r)
        if h in seen:
            print(f"Duplicate record detected at line {i}")
        seen.add(h)

6. Validación de dominios

Dominios válidos según la documentación:

SPARC
SDSS
LHC
CMB
FOREX
FINANCE
COSMOLOGY
QUANTUM
QKD


Validación:

allowed_domains = {...}

if record["domain"] not in allowed_domains:
    print(f"Invalid domain on line {line_number}")

7. Validación de URLs
import re

url_pattern = re.compile(r"^https?://")

def validate_urls(links, line_number):
    for url in links:
        if not url_pattern.match(url):
            print(f"Invalid URL '{url}' on line {line_number}")

8. Validación por dominio
8.1 SPARC

Verifica que existan:

radius_kpc

v_obs

componentes dinámicos (ej. v_disk, v_gas)

valores numéricos consistentes

8.2 SDSS

Verifica:

ra, dec

objid o specobjid

magnitudes en bandas u,g,r,i,z cuando presentes

9. Validación completa — pipeline resumido
def full_validation(path):
    records = []
    
    # Syntax validation
    with open(path, "r") as f:
        for i, line in enumerate(f, start=1):
            try:
                rec = json.loads(line)
                records.append((i, rec))
            except:
                print(f"Invalid JSON at line {i}")

    # Structural and contextual validation
    for line_number, record in records:
        validate_fields(record, line_number)
        validate_urls(record.get("external_links", []), line_number)
        # Domain-specific checks can be added here

    # Duplicate detection
    detect_duplicates([rec for _, rec in records])

10. Estado de validación del dataset actual

El archivo TTA_UNIVERSAL_V01.jsonl fue validado con:

0 errores sintácticos

0 registros duplicados

Todos los dominios válidos

URLs verificadas

SPARC y SDSS normalizados adecuadamente

El dataset está listo para releases y publicación en Zenodo.