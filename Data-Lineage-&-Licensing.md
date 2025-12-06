Data Lineage & Licensing

This page documents the full lineage, provenance, transformation history, and licensing considerations for all data included in the TTA-Universal-Data ecosystem.

Scientific reproducibility requires not only transparent models, but also transparent data origins and transformations.
This page ensures that every user can trace:

where the data came from,

how it was transformed,

under what license it may be used,

which assumptions or filters were applied,

and what version of the dataset each record corresponds to.

1. Lineage Overview

The dataset integrates several astronomical and cross-domain sources.
Each record contains this metadata field:

"meta": {
  "dataset_version": "V01",
  "source_reference": "SPARC (2016)",
  "preprocessing": ["unit_normalization"],
  "notes": "Rotation curve cleaned"
}


This standard ensures that every record is internally self-documented.

2. Source-Level Lineage

Below is the lineage description for each integrated dataset.

2.1 SPARC — Lineage
Raw Data

Downloaded from the SPARC public archive.
Fields included: radius, velocity, luminosity, inclination, error bars.

Transformations Applied

Converted radii to kpc

Ensured strictly increasing radius_kpc

Converted velocities to km/s

Standardized field names

Cleaned missing values or impossible values (documented in metadata)

Normalized luminosity when necessary

Metadata Added

source_reference: "SPARC Database (2016)"

dataset_version: "V01"

2.2 SDSS — Lineage
Raw Data

Extracted from SDSS photometric/spectroscopic catalogs.

Transformations Applied

Redshift validation

Optional redshift-to-distance conversion

Mapping SDSS naming to TTA fields

Removal of incomplete records

Ensuring unit compliance with TTA schema

Metadata Added

source_reference: "SDSS DRxx"

dataset_version: "V01"

2.3 Cosmicflows — Lineage
Raw Data

Retrieved from the Cosmicflows (I, II, III) catalogs.

Transformations Applied

Standardized distances to Mpc

Derivation of peculiar velocities (if applicable)

Harmonized field naming

Optional filtering of extreme-redshift anomalies

Metadata Added

source_reference: "Cosmicflows III"

dataset_version: "V01"

3. Cross-Domain Expansion Lineage

For datasets outside astronomy (optional future modules):

Requirements:

Explicit license compatibility

Unit normalization

Schema alignment to TTA model

Clear documentation of assumptions

Examples include:

fractal/nodal structures

complexity metrics

systemic/economic indicators

simulation outputs

Each of these must include a source_reference and a preprocessing list.

4. Licensing Overview

TTA-Universal-Data is distributed under the:

CHLL-D10Z License (Cosmic Humanitarian Liberation License)

This license manages:

permitted scientific use

derivative works

attribution requirements

redistribution restrictions

Key principles:

The dataset is free for research, education, and scientific development.

Redistribution must preserve dataset integrity and attribution.

Commercial usage may require explicit permission depending on jurisdiction.

For complete legal details, see the dedicated page:
→ Licensing & Attribution

5. Compliance with External Dataset Licenses

TTA-Universal-Data follows these rules:

1. No alteration of scientific content

Only format, unit normalization, and cleaning steps are allowed.

2. Preservation of attribution

All source datasets retain explicit references.

3. Respect for redistribution permissions

Any data with restrictive licensing will be:

excluded from redistribution, OR

replaced with a reference link, OR

included only as derived/processed datasets allowed by the license.

4. Transparent transformation logs

Every preprocessing step must be present in the meta.preprocessing list.

6. Versioning Lineage

Dataset versions follow:

V01 → V02 → V03 ...


Version increases occur when:

schema changes

new fields are added

preprocessing logic changes

new datasets are integrated

Each record includes:

"dataset_version": "V01"


This enables reproducibility across research publications.

7. Reproducibility Assets

The repository includes automated lineage tools:

scripts/generate_lineage.py
scripts/generate_data_card.py
scripts/dimensional_consistency.py


These tools allow users to:

regenerate lineage summaries

inspect dataset schema

validate scientific consistency

8. Declaring Your Use of TTA-Universal-Data

If you use the dataset in your research:

cite the original dataset sources (SPARC, SDSS, Cosmicflows)

cite TTA-Universal-Data as the unified dataset

cite the CHLL-D10Z license