**Multidomain Data Standards

(JSONL, Graph Format, Metadata, Normalization)**

The D10Z ecosystem operates across diverse domains—cosmology, crypto networks, genomics, neuroscience, and machine learning.
To unify these systems under the Unified Informational Framework (UIF), all data must adhere to a common, domain-agnostic, future-proof data standard.

This page defines:

file formats

JSONL schemas

graph protocols

metadata requirements

normalization rules

cross-domain invariants

These standards ensure that all domains can plug directly into UIF tools, pipelines, and models.

1. Supported File Formats

UIF supports three canonical formats:

1.1 JSONL (Canonical UIDF Format)

The Universal Informational Data Format (UIDF) is encoded in JSONL:

one record per line

schema-flexible

domain-neutral

suited for big data and streaming

compatible with all Python/CLI tools

JSONL is used for:

galactic datasets (SPARC, SDSS, Cosmicflows)

wallet/transaction datasets (CRYPTO)

gene/regulatory datasets (ADN)

connectome/neuronal datasets (NEURO)

latent vector datasets (ML)

1.2 Graph Format (.graph.json / edge list)

UIF requires graph representations for:

cosmic networks

liquidity networks

regulatory networks

neural connectivity maps

ML attention graphs

Supported graph encodings:

graph.json (UIF native)

edge list (src dst weight)

adjacency matrix (optional)

1.3 Numpy/Arrow for High-Performance Workflows

Used for:

tensors

embeddings

Φ-field maps

intermediate states

This is optional but recommended for large pipelines.

2. UIDF JSONL Record Structure

Every line in a D10Z JSONL dataset must include:

{
  "id": "unique_identifier",
  "coords": [x, y, z], 
  "weight": w,
  "attributes": { ... },
  "domain": "cosmo | crypto | adn | neuro | ml",
  "meta": {
      "source": "...",
      "timestamp": "...",
      "version": "...",
      "units": "...",
      "notes": "..."
  }
}

3. Field Definitions
3.1 id (string)

Unique identifier within the dataset.
Supports hierarchical identifiers (e.g., GAL_001, NEURON_54, GENE_TP53).

3.2 coords (array of floats)

Represents the node in informational space.

Interpretation:

COSMO → physical 3D coordinates

CRYPTO → embedding coordinates from network analysis

ADN → feature space coordinates of genes/sequences

NEURO → MNI or connectome coordinates

ML → latent vector projections or model embeddings

This is the key field that enables cross-domain geometric unification.

3.3 weight (float)

Represents informational mass or influence.

Interpretation:

COSMO → baryonic mass

CRYPTO → wallet liquidity / transaction volume

ADN → regulatory strength

NEURO → neuron firing capacity / synaptic density

ML → token or embedding weight

3.4 attributes (object)

Domain-specific fields:

Examples:

COSMO

"attributes": {
  "luminosity": 1.23e10,
  "velocity": 89.3,
  "gas_mass": 4.3e9
}


CRYPTO

"attributes": {
  "balance": 3.2,
  "degree": 12,
  "tx_count": 233
}


ADN

"attributes": {
  "gene": "TP53",
  "expression": 2.45,
  "mutation_rate": 0.0012
}


NEURO

"attributes": {
  "region": "PFC",
  "spike_rate": 14.8
}


ML

"attributes": {
  "token": "gravity",
  "layer_norm": 0.87
}

4. Metadata Requirements

Each JSONL record must contain:

"meta": {
  "source": "origin of data",
  "timestamp": "ISO-8601",
  "version": "semantic version",
  "units": "SI or domain-standard",
  "notes": "optional comments"
}


This ensures full reproducibility.

5. Graph Standard (UIF Graph Format)

A UIF graph is defined as:

{
  "nodes": [
    {"id": "...", "coords": [...], "weight": w}
  ],
  "edges": [
    {"src": "...", "dst": "...", "weight": w}
  ],
  "meta": {
    "domain": "cosmo|crypto|adn|neuro|ml",
    "version": "...",
    "notes": "..."
  }
}

6. Normalization Rules

Normalization ensures consistent behavior across domains.

6.1 Coordinate Normalization

Coordinates must be:

centered around 0

scaled to unit variance

optionally PCA-reduced

This allows Φ-field kernels to behave consistently.

6.2 Weight Normalization

All weights must be scaled to:

𝑤
′
=
𝑤
max
⁡
(
∣
𝑤
∣
)
w
′
=
max(∣w∣)
w
	​


This ensures consistency for:

Φ aggregation

Sahana flows

Isis smoothing

6.3 Attribute Normalization

Rules:

Convert units to standard domain units

Rescale continuous variables

Encode categorical fields as embeddings

7. Cross-Domain Invariants

UIF requires the following invariants:

Invariant 1: Node = Informational Unit

Regardless of domain, a node:

has coordinates

has a weight

participates in a graph

contributes to Φ-field

participates in dynamic flows

Invariant 2: All datasets must be graph-compatible

Every dataset must allow graph construction via:

explicit edges

inferred proximity

statistical similarity

Invariant 3: All variables must be convertible to geometry

Everything becomes:

coordinates

weights

attributes

This ensures cosine similarity between:

galaxies

tokens

neurons

wallets

genes

8. Domain-Specific Extensions

Each domain can extend the standard with its own schema:

COSMO Extensions

gas distribution maps

velocity profiles

rotation curves

CRYPTO Extensions

on-chain analytics

liquidity heatmaps

consensus health metrics

ADN Extensions

sequence-level features

epigenetic layers

motif embeddings

NEURO Extensions

connectivity matrices

brain-region index

spike-timing sequences

ML Extensions

layer activations

attention weights

positional encodings

All extensions must preserve UIDF invariants.

9. Example: Unified Dataset Pipeline
from d10z.data import load_dataset, normalize_dataset, build_graph

data = load_dataset("dataset.jsonl")
normalized = normalize_dataset(data)
graph = build_graph(normalized)

10. Why This Standard Matters

The multidomain UIDF standard enables:

interoperability

scalability

model-agnostic design

phase-space alignment across domains

universal benchmarking

data fusion

reproducibility

It is the data backbone of the D10Z ecosystem.