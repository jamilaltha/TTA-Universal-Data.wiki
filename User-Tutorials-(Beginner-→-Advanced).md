User Tutorials (Beginner → Advanced)

This page provides a collection of progressively structured tutorials designed to help users work with the TTA-Universal-Data framework—from basic dataset exploration to full scientific validation and cosmological modeling.

Each tutorial is self-contained, reproducible, and compatible with:

Python

Jupyter notebooks

the d10z CLI

the TTA SDK modules

This guide is divided into 4 levels:

Beginner Tutorials

Intermediate Tutorials

Advanced Tutorials

Research-Level Tutorials

1. Beginner Tutorials

These tutorials assume no prior experience with the framework.

Tutorial 1: Loading the Dataset

Goal: Learn how to load and inspect the TTA dataset.

from d10z.data import load_dataset

data = load_dataset()
print(len(data))
print(data[0])


You will learn:

how JSONL datasets work

how fields are structured

how metadata is stored

Tutorial 2: Exploring Rotation Curves
import matplotlib.pyplot as plt
record = data[0]

plt.plot(record["radius_kpc"], record["velocity_kms"])
plt.xlabel("Radius (kpc)")
plt.ylabel("Velocity (km/s)")


You will learn:

how rotation curves are represented

basic plotting techniques

Tutorial 3: Using the CLI
d10z dataset info
d10z dataset sample --n 5


You will learn:

how to navigate the CLI

how to inspect data without writing Python code

2. Intermediate Tutorials

These tutorials introduce model predictions and reconciliation.

Tutorial 4: Predicting a Rotation Curve
from d10z.models import TTAModel
model = TTAModel()

record = data[0]
prediction = model.predict_rotation_curve(record)


You will learn:

how TTA generates Φ-field predictions

how Sahana and Isis laws influence curves

Tutorial 5: Running Reconciliation for One Galaxy
from d10z.reconciliation import reconcile_rotation_curve
result = reconcile_rotation_curve(record)

result.plot()


You will learn:

how predictions are evaluated

how residuals and metrics are computed

how to interpret diagnostic plots

Tutorial 6: Filtering Data by Source
sparc = [g for g in data if g["source"] == "SPARC"]


You will learn:

grouping data by origin

using metadata for scientific filtering

3. Advanced Tutorials

These tutorials are designed for users performing scientific analysis.

Tutorial 7: Batch Validation of SPARC
from d10z.validation import validate_sparc
report = validate_sparc()


Outputs include:

per-galaxy performance

aggregated statistics

PDFs/HTML reports

Tutorial 8: Hubble Flow Reconstruction
from d10z.validation import validate_hubble_flow
report = validate_hubble_flow()


You will learn:

how the TTA expansion model is evaluated

how to interpret H(z) residuals

Tutorial 9: Filament Prediction & Rendering
from d10z.models import TTAModel
model = TTAModel()

filaments = model.predict_filaments(data)


Then:

filaments.plot_3d()


You will learn:

how the TTA model predicts 3D structures

how to interpret filament topology

4. Research-Level Tutorials

These tutorials are intended for researchers developing new models or extensions.

Tutorial 10: Creating a Custom Φ-Field Operator
from d10z.laws.phi_field import PhiField

class CustomPhi(PhiField):
    def compute(self, record):
        # custom informational potential logic
        return super().compute(record)


You will learn:

extending the physics engine

modifying TTA laws for experimentation

Tutorial 11: Implementing a New Validation Metric
from d10z.reconciliation.metrics import BaseMetric

class MyMetric(BaseMetric):
    def compute(self, observed, predicted):
        return abs(observed - predicted).mean()


You will learn:

adding new scientific diagnostics

integrating them into validation workflows

Tutorial 12: Building a New Dataset Version

Includes steps for:

schema evolution

lineage generation scripts

metadata consistency checks

validation requirements

You will learn:

how to publish V02, V03, etc. with proper governance

5. Notebooks Included

The repository includes reproducible tutorial notebooks:

notebooks/
 ├── 00_intro.ipynb
 ├── 01_reproduce_sparc.ipynb
 ├── 02_reproduce_hubble.ipynb
 ├── 03_reproduce_filaments.ipynb
 ├── 04_custom_models.ipynb
 └── 05_full_pipeline.ipynb


These notebooks allow users to:

visualize each step

experiment interactively

export results

6. Next Tutorials (Roadmap)

Upcoming additions:

GPU acceleration tutorials

Bayesian parameter inference

High-resolution Φ-field solvers

Cross-domain integration

Pipeline automation for research groups