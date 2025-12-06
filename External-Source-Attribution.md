External Source Attribution

The TTA-Universal-Data dataset integrates several well-established astronomical datasets and may incorporate additional multidomain sources.
To maintain scientific transparency and ensure correct licensing and citation, this page documents the origin, usage rights, reference papers, and integration notes for each external dataset included.

This attribution is essential for:

reproducible research

academic publication

license compliance

ethical and transparent data handling

1. Astronomical Datasets

Below is a detailed list of all external sources currently integrated into the dataset.

1.1 SPARC (Spitzer Photometry & Accurate Rotation Curves)

Description:
A high-quality database of galaxy rotation curves and photometry.

Included fields:

radius_kpc

velocity_kms

luminosity

inclination_deg

additional photometric parameters (dependent on version)

Reference Paper:
Lelli, F., McGaugh, S., & Schombert, J. (2016).
SPARC: Mass Models for 175 Disk Galaxies with Spitzer Photometry.

Official Dataset:
https://astroweb.case.edu/SPARC/

Usage Notes:

Raw rotation curve tables are harmonized into TTA’s unified schema.

Inclination corrections and luminosity normalization may be applied during preprocessing.

1.2 SDSS (Sloan Digital Sky Survey)

Description:
A comprehensive survey of galaxies, stars, quasars, and photometric/spectral data.

Included fields:

redshift

distance_mpc (derived or directly available)

luminosity parameters

spectral indices (optional for future versions)

Reference Paper:
Eisenstein et al., The SDSS Overview Papers.

Official Dataset:
https://www.sdss.org/

Usage Notes:

Photometric values are harmonized to match TTA-Universal-Data units.

Redshift-to-distance conversions depend on preprocessing metadata.

1.3 Cosmicflows (I, II, III)

Description:
A catalog of galaxy distances based on various standard candles and other independent measurement techniques.

Included fields:

distance_mpc

velocity field indicators

local flow parameters

Reference Paper:
Tully et al., Cosmicflows Series.

Official Dataset:
http://edd.ifa.hawaii.edu/

Usage Notes:

Peculiar velocity corrections may be applied.

Uncertainties should be stored in metadata when available.

2. Optional / Cross-Domain Sources

In future versions or extended datasets, additional domains may be included:

Potential categories:

informational / nodal / fractal structures

economic systems (macro signals)

network theory datasets

synthetic simulations

When included, each must follow these rules:

Attribution Requirements

original source must be explicitly listed

license must be compatible with redistribution

transformations must be documented

metadata must contain preprocessing details

3. Licensing Compliance

Every external dataset integrated into TTA-Universal-Data must comply with:

redistribution permissions

usage restrictions

academic citation requirements

All preprocessing pipelines preserve attribution through the field:

"meta": {
  "source_reference": "...",
  "preprocessing": [...],
  "dataset_version": "V01"
}


If any dataset has restrictive licensing, it will be:

included only as metadata

referenced but not redistributed

or provided through a user-import mechanism

4. Scientific Responsibility and Transparency

TTA-Universal-Data adheres to the following principles:

Visible provenance — all sources are publicly documented.

Traceability — every transformation is logged in metadata.

Reproducibility — users can regenerate all results through provided scripts.

Integrity — we never modify scientific intent; only format conversions and normalizations are performed.

5. Updating Attribution

When adding new datasets:

a new entry must be added to this page

citation format must match academic standards

preprocessing notes must be included in the Data Lineage section

the dataset version should increment (V02, V03, etc.)