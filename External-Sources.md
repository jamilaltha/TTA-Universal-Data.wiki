External Sources

Esta página documenta todas las fuentes externas utilizadas en la construcción del dataset TTA_UNIVERSAL_V01.jsonl.
El objetivo es asegurar trazabilidad científica completa y permitir la verificación independiente de cada dominio, manteniendo compatibilidad con políticas de reproducibilidad y con el flujo de integración hacia Zenodo.

1. Propósito

El dataset no almacena directamente todos los datos externos por razones de tamaño, licencias o estructura.
En su lugar:

se incluyen referencias verificadas,

se preservan enlaces oficiales,

y se documentan las rutas originales para reconstrucción precisa.

Las fuentes externas están organizadas por dominio para facilitar su recuperación.

2. SPARC (Curvas de rotación galáctica)

Repositorio oficial:
http://astroweb.cwru.edu/SPARC/SPARC_Lelli2016c_AllTables.tar.gz

Archivos utilizados por el usuario:

/mnt/data/SPARC_Lelli2016c.mrt.txt

/mnt/data/MassModels_Lelli2016c.mrt.txt

/mnt/data/Bulges.mrt.txt

/mnt/data/wise_ii.table1.txt

Todos provienen del enlace oficial y mantienen integridad numérica completa.

3. SDSS (Sloan Digital Sky Survey)

Sitios oficiales:

https://skyserver.sdss.org/

https://www.sdss.org/dr12/

https://data.sdss.org/sas/

Métodos de acceso usados:

SkyServer SQL

SDSS DR12 CrossID

Archivos del usuario:

/mnt/data/Skyserver_SQL11_21_2025 11_42_57 AM.json

Estos datos se integraron directamente sin modificación estructural.

4. Finance & Markets (S&P500, DXY, Bitcoin, etc.)

Todas las fuentes son verificables y públicas:

S&P 500 diario 1950–2025:
https://fred.stlouisfed.org/series/SP500

Dow Jones 1896–2025:
https://www.macrotrends.net/1319/dow-jones-100-year-historical-chart

Bitcoin (Coinbase):
https://www.cryptodatadownload.com/cdd/Coinbase_BTCUSD_d.csv

VIX (CBOE):
https://www.cboe.com/us_indices/dashboard/vix/

NASDAQ-100:
Datos recuperados mediante Yahoo Finance API oficial.

Estas fuentes no se incluyen como archivos locales, sino como enlaces oficiales para uso directo.

5. Forex (Mercado de divisas)

EUR/USD (Tick data):
https://www.dukascopy.com/datafeed/EURUSD/

Majors 1-min bars:
https://www.histdata.com/download-free-forex-historical-data/?/metatrader/1-minute-bar-quotes

DXY histórico:
https://fred.stlouisfed.org/series/DTWEXBGS

6. Cosmología & CMB
Planck 2018 Final Release

https://pla.esac.esa.int/#cosmology

ACT DR6 2024

https://lambda.gsfc.nasa.gov/product/act/actdr6_likelihood_get.cfm

SPT-3G 2025

https://pole.uchicago.edu/spt/public/data/release_2025/

Cosmicflows-4

http://edd.ifa.hawaii.edu/cf4/cf4_table2.csv

7. LHC (CERN)
ATLAS Papers

https://cds.cern.ch/

CMS Results

https://cms-results.web.cern.ch

LHCb (HEPData)

https://hepdata.net/

ALICE Publications

https://alice-publications.web.cern.ch/

Archivos utilizados por el usuario (PDF y TXT):

/mnt/data/sparc.pdf

/mnt/data/Contenido Post_broascast.pdf

Otros documentos subidos en el entorno local

Estos no sustituyen las fuentes oficiales, sino que sirven como soporte de análisis.

8. Quantum Computing

IBM Quantum Open Data:
https://quantum-computing.ibm.com

Google Quantum AI:
https://quantumai.google/

IonQ Public Data:
https://ionq.com/

Rigetti Developer Data:
https://docs.rigetti.com/

El dataset solo referencia estas fuentes y no almacena mediciones completas.

9. Quantum Cryptography (QKD)

Micius Satellite (China Quantum Network):
Publicaciones oficiales vía Nature y arXiv.

Toshiba Cambridge QKD:
https://www.toshiba.eu/

SK Telecom QKD:
https://www.sktelecom.com/

Quantum Internet Alliance (EU):
https://quantum-internet.team

10. Archivo de enlaces externos dentro del repositorio

En el repositorio se recomienda mantener un archivo local:

external_sources/sources_raw_links.txt

Este archivo centraliza todas las URLs verificadas.

11. Filosofía de integración externa

No se duplican datasets masivos dentro de GitHub.

Se mantiene acceso directo a fuentes oficiales.

Cada registro JSONL conserva trazabilidad completa.

Compatible con políticas de reproducibilidad académica.