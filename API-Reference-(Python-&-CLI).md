API Reference (Python & CLI)

This page provides the official API reference for the TTA-Universal-Data framework.
It covers:

Python API (SDK)

Command-Line Interface (CLI)

Module structure

Function signatures

Typical usage patterns

This reference is designed to be practical and explicit—ideal for developers, researchers, and anyone building tools on top of the TTA framework.

1. Python API Overview

The SDK is structured into the following namespaces:

d10z.data
d10z.core
d10z.laws
d10z.models
d10z.reconciliation
d10z.validation
d10z.utils


Each namespace is documented below.

2. d10z.data
load_dataset(path=None)
dataset = load_dataset("data/TTA_UNIVERSAL_V01.jsonl")


Description:
Loads the unified dataset into memory. If path is omitted, loads the default.

Returns:
A list of Python dictionaries (records).

DatasetReader(path)
reader = DatasetReader(path)
for record in reader:
    ...


Description:
Streaming JSONL reader for large datasets.

3. d10z.core
Node

Represents a node in informational space.

Attributes:

position

density

state

PhiField

Base class for Φ-field computation.

phi = PhiField()
value = phi.compute(record)

Utility Functions

gradient operators

smoothing kernels

interpolation helpers

4. d10z.laws

Contains implementations of the three fundamental TTA laws.

SahanaLaw
from d10z.laws import SahanaLaw
sahana = SahanaLaw()
acc = sahana.compute(record)


Purpose:
Computes acceleration from Φ-field gradients.

IsisLaw
from d10z.laws import IsisLaw
isis = IsisLaw()
phi_smooth = isis.apply(phi_raw)


Purpose:
Applies fractal smoothing to Φ-field structures.

PhiFieldLaw
from d10z.laws import PhiFieldLaw
phi_raw = PhiFieldLaw().compute(record)


Purpose:
Computes raw Φ-field distribution.

5. d10z.models

The heart of the predictive engine.

TTAModel
from d10z.models import TTAModel
model = TTAModel()


Methods:

predict_rotation_curve(record)
curve = model.predict_rotation_curve(record)


Returns predicted velocity values for a galaxy.

predict_hubble_flow(z_values)
H_pred = model.predict_hubble_flow(z)


Returns predicted H(z) values.

predict_filaments(dataset)
fil = model.predict_filaments(dataset)


Generates a predicted filament network.

6. d10z.reconciliation

Compares predictions vs observations.

reconcile_rotation_curve(record)
from d10z.reconciliation import reconcile_rotation_curve
result = reconcile_rotation_curve(record)


Returns:
A ReconciliationResult object with:

predicted values

residuals

metrics

plotting methods

reconcile_hubble_flow(z_obs, H_obs)
result = reconcile_hubble_flow(z_obs, H_obs)

reconcile_filaments(observed, predicted)
result = reconcile_filaments(obs, pred)

ReconciliationResult

Methods:

result.metrics
result.plot()
result.plot_residuals()

7. d10z.validation

Automated validation pipelines.

validate_sparc()
from d10z.validation import validate_sparc
report = validate_sparc()

validate_hubble_flow()
report = validate_hubble_flow()

validate_filaments()
report = validate_filaments()

run_full_validation()
from d10z.validation import run_full_validation
results = run_full_validation()

8. CLI Reference

The CLI provides high-level access to all major features.

dataset commands
d10z dataset info
d10z dataset sample --n 10
d10z dataset export --format csv

model commands
d10z model predict --id SPARC_001

validation commands
d10z validate sparc
d10z validate hubble
d10z validate filaments
d10z validate all

report commands
d10z report generate

9. Error Handling & Logging

All modules return structured errors with:

human-readable messages

exception types

suggested fixes

Logging configuration:

import d10z
d10z.configure_logging(level="INFO")


Logs include:

dataset anomalies

model warnings

validation diagnostics

10. Versioning

To check the installed version:

import d10z
print(d10z.__version__)

11. Roadmap for API Expansion

Future API updates will include:

GPU-accelerated Φ-field solvers

distributed validation jobs

Bayesian inference tools

real-time visualization hooks