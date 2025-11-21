Contributing Guidelines

Este documento define las reglas formales para contribuir al proyecto TTA-Universal-Dataset.
El objetivo es mantener coherencia estructural, trazabilidad científica y calidad en cada actualización del dataset.

Las contribuciones están permitidas únicamente si siguen estas normas.

1. Alcance de las contribuciones permitidas

Las contribuciones al repositorio deben estar alineadas con los siguientes tipos de mejora:

Expansión del dataset mediante incorporación de nuevos dominios con datos reales.

Adición de registros reales a dominios existentes (SPARC, SDSS, LHC, CMB, FOREX, etc.).

Corrección de errores en metadatos, URLs o campos descriptivos.

Mejora de documentación técnica (Wiki o README).

Implementación de scripts auxiliares no destructivos (validación, descarga, etc.).

Actualización del CITATION.cff después de un nuevo DOI.

Contribuciones que alteran estructura interna del dataset requieren mayor rigor (ver sección 7).

2. Requisitos previos antes de abrir un Pull Request

Antes de enviar un PR:

Verifique que el archivo JSONL se valide sin errores.

Asegúrese de que no existan duplicados.

Compruebe que todas las URL sean correctas y accesibles.

Siga estrictamente el Data Model Specification.

Compruebe qué tipo de incremento de versión requiere (PATCH, MINOR o MAJOR).

3. Flujo de trabajo estándar (GitHub)

Cree un fork del repositorio.

Cree una nueva rama:

git checkout -b feature/nombre_de_la_funcion


Aplique los cambios.

Ejecute el pipeline de validación local.

Confirme los cambios:

git commit -m "Descripción clara y concisa del cambio"


Envíe la rama al fork:

git push origin feature/nombre_de_la_funcion


Abra un Pull Request hacia main.

4. Reglas para modificaciones del dataset (.jsonl)
4.1 No romper compatibilidad

Está prohibido:

eliminar campos obligatorios,

renombrar campos sin aprobación,

cambiar estructura interna sin justificación científica sólida.

4.2 Datos deben ser reales

No se permiten datos simulados, inventados o sin fuente verificable.

4.3 Obligatorio documentar la fuente

Cada nueva entrada debe incluir:

link oficial,

referencia del dataset,

fecha de acceso.

4.4 Mantener el formato JSONL estrictamente

Cada registro debe ser:

una línea,

un objeto JSON válido,

con claves ordenadas para facilitar diffs.

5. Validación obligatoria antes de PR

Debe ejecutarse el pipeline:

Validación sintáctica

Validación estructural

Validación de dominios

Validación de URLs

Detección de duplicados

Validación contextual (SPARC / SDSS, cuando aplique)

PRs que no pasen validación serán rechazados.

6. Reglas para documentación (Wiki y README)

Contribuciones permitidas:

correcciones ortográficas o de redacción

ampliaciones útiles de documentación

incorporación de nuevas páginas técnicas

No permitido:

modificar información científica sin fuentes

añadir elementos decorativos o no técnicos

incluir contenido especulativo

7. Cambios mayores y gobernanza del proyecto

Los cambios de tipo MAJOR (estructura o modelo de datos) requieren:

Justificación técnica o científica.

Evaluación de impacto en versiones anteriores.

Aprobación explícita antes de abrir el PR.

Ejemplos de cambios MAJOR:

cambios en nombres de campos obligatorios

rediseño del modelo de datos

reestructuración del esquema JSONL

8. Política de releases

Todo cambio aceptado que afecte datos o estructura requiere versión nueva:

PATCH → cambios menores

MINOR → nuevas entradas o dominios

MAJOR → cambios estructurales

Cada PR debe indicar qué tipo de incremento propone.

9. Estándares de calidad mínimos

Toda contribución debe:

Ser comprobable.

Ser reproducible.

Mantener coherencia científica.

Seguir el estilo del repositorio.

Ser limpia (sin archivos temporales ni ruido).

10. Aceptación de contribuciones

Los PR serán aceptados solo si cumplen:

validación completa,

documentación correcta,

coherencia con el proyecto,

valor agregado real.

PRs que no cumplan estos criterios serán cerrados.