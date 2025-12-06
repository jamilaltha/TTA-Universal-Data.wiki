How to Use the Dataset (Python & CLI)

The TTA-Universal-Data dataset is designed to be easy to load, inspect, and process across scientific workflows, machine learning pipelines, and physical model validation routines.
This guide provides:

Python usage examples

CLI usage

ML integration patterns

Recommended best practices

Validation utilities

1. Loading the Dataset in Python

The dataset is stored in JSONL format:

data/TTA_UNIVERSAL_V01.jsonl

Basic loading (Pandas)
import pandas as pd

df = pd.read_json("data/TTA_UNIVERSAL_V01.jsonl", lines=True)
df.head()

Using the official d10z package
from d10z.data import load_dataset

dataset = load_dataset("data/TTA_UNIVERSAL_V01.jsonl")

print(len(dataset))
print(dataset[0])


Where dataset behaves like a list of Python dictionaries.

Streaming large datasets

If the dataset grows in future versions:

def stream_dataset(path):
    import json
    with open(path, "r") as f:
        for line in f:
            yield json.loads(line)

for record in stream_dataset("data/TTA_UNIVERSAL_V01.jsonl"):
    process(record)


JSONL enables line-by-line streaming, ideal for:

distributed ML training

HPC computation

memory-efficient workflows

2. Using the Dataset with Machine Learning Frameworks
PyTorch DataLoader
from torch.utils.data import Dataset, DataLoader
import json

class TTAJSONLDataset(Dataset):
    def __init__(self, path):
        self.lines = open(path, "r").read().splitlines()

    def __len__(self):
        return len(self.lines)

    def __getitem__(self, idx):
        return json.loads(self.lines[idx])

ds = TTAJSONLDataset("data/TTA_UNIVERSAL_V01.jsonl")
loader = DataLoader(ds, batch_size=32, shuffle=True)

TensorFlow (tf.data)
import tensorflow as tf

dataset = tf.data.TextLineDataset("data/TTA_UNIVERSAL_V01.jsonl")
dataset = dataset.map(lambda x: tf.io.parse_json_example(x))

3. Using the CLI

The framework includes a command-line interface:

d10z dataset info
d10z dataset sample --n 10

Examples
Show dataset summary
d10z dataset info


Output (example):

Dataset version: V01
Records: 175
Sources: SPARC, SDSS, Cosmicflows
Fields detected: 22

Extract a sample
d10z dataset sample --n 3


Example output:

{
  "id": "SPARC_001",
  "source": "SPARC",
  "radius_kpc": [...],
  "velocity_kms": [...],
  "luminosity": 2.3e9
}

4. Recommended Best Practices
1. Always check units

TTA-Universal-Data uses:

kpc for radius

km/s for velocity

Mpc for distance

degrees for inclination

2. Validate records before ML training

Use provided tests:

pytest tests/test_dataset_schema.py

3. Normalize values if required by your ML model

Example:

df["velocity_norm"] = df["velocity_kms"].apply(lambda x: [v/300 for v in x])

4. Use metadata for filtering

Example:

clean = df[df["meta"].apply(lambda m: "outlier" not in m.get("notes",""))]

5. Data Integrity Checks

The repository includes automatic validation scripts:

scripts/
  ├── generate_data_card.py
  ├── generate_lineage.py
  ├── dimensional_consistency.py


These ensure:

schema correctness

unit consistency

transformation traceability

6. Quick Integration Examples
Using the dataset with the D10Z–TTA model
from d10z.models.tta_model import TTAModel
from d10z.data import load_dataset

data = load_dataset()
model = TTAModel()

for galaxy in data[:5]:
    prediction = model.predict_rotation_curve(galaxy)
    print(prediction)

Using the dataset for plotting
import matplotlib.pyplot as plt

entry = df.iloc[0]
plt.plot(entry.radius_kpc, entry.velocity_kms)
plt.xlabel("Radius (kpc)")
plt.ylabel("Velocity (km/s)")
plt.show()