Contributing Guide

This page outlines the official contribution process for the TTA-Universal-Data ecosystem.
It applies to contributions involving:

dataset expansion

model development

TTA theoretical extensions

validation suite improvements

documentation updates

tooling and performance enhancements

The goal is to maintain scientific rigor, technical consistency, and long-term stability while enabling the community to participate.

1. Ways You Can Contribute

There are multiple pathways for contributing:

1. Code Contributions

improve the TTA model

extend laws (Sahana, Isis, Φ-field)

optimize solvers

enhance CLI or SDK

fix bugs

2. Dataset Contributions

add new observational datasets

improve preprocessing

refine schemas

fix metadata issues

3. Scientific Contributions

propose new laws or formulations

test predictions against new datasets

design new validation metrics

provide theoretical papers or notes

4. Documentation

improve tutorials

write examples

fix typos or inconsistencies

5. Community Participation

help review PRs

join discussions

share research findings

2. Contribution Requirements

To maintain project quality, all contributions must follow these standards:

2.1 Scientific Traceability

Explain:

why the change is needed

what scientific value it adds

how it aligns with TTA principles

2.2 Reproducibility

Provide:

scripts

notebook examples

validation outputs

Changes must not break reproducibility.

2.3 Validation Compliance

Any modification affecting:

the model

dataset

laws

inference logic

must pass the Full Validation Suite.

If it fails, the PR cannot be merged.

2.4 Documentation Update

PRs must include updates to:

API docs

tutorials

theory pages (if applicable)

changelogs

3. Contribution Workflow

All contributions follow this process:

Step 1 — Fork the Repository

Create your own fork on GitHub:

https://github.com/jamilaltha/TTA-Universal-Data


Clone your fork:

git clone https://github.com/<your_username>/TTA-Universal-Data

Step 2 — Create a Feature Branch
git checkout -b feature/my-improvement

Step 3 — Implement Your Changes

Follow project coding practices:

clean structure

explicit function names

docstrings

unit tests

Step 4 — Run Tests & Validation

Before submitting a PR:

pytest
d10z validate all


If validation does not pass, modifications must be refined.

Step 5 — Submit a Pull Request

Provide:

detailed description

motivation

benchmark results (if applicable)

validation results

updated documentation

PRs missing validation cannot be accepted.

Step 6 — Review Process

Your PR will undergo:

technical review

scientific review

governance compliance check

Reviewers may request:

additional tests

clearer explanations

reformatted code

Only after approval is the PR merged.

4. Coding Standards

All contributions must follow:

4.1 Python Standards

PEP 8 formatting

type hints

docstrings

4.2 Modular Design

Avoid monolithic functions.
Use reusable components.

4.3 Deterministic Behavior

No hidden randomness unless explicitly controlled.

4.4 Logging

Use the project’s logging utilities:

import d10z
d10z.logger.info("message")

5. Dataset Contribution Guidelines
5.1 Licensing

You must verify the dataset allows:

redistribution

transformation

scientific reuse

5.2 Schema Compatibility

New fields must be:

documented

added to Field Dictionary

included in validators

5.3 Preprocessing Documentation

Every transformation must be listed in meta["preprocessing"].

5.4 Validation Requirement

All dataset contributions require:

schema tests

scientific validation

checks against existing model predictions

6. Proposing New Laws or Theoretical Extensions

For new:

Φ-field operators

smoothing kernels

dynamic laws

metrics

You must include:

a mathematical explanation

expected physical interpretation

why existing laws are insufficient

implementation draft

validation results

Theoretical proposals undergo strict scientific review.

7. Issue Reporting Guidelines

When reporting an issue, include:

dataset version

model version

error messages

steps to reproduce

environment details

Types of issues:

bug reports

scientific inconsistencies

performance regressions

misleading documentation

8. Discussions & Research Contributions

You may contribute via:

discussion boards

research notes

comparison studies

experimental results

All scientific contributions should follow academic standards.

9. Contributor Recognition

Contributors are acknowledged in:

release notes

the CONTRIBUTORS file

citation suggestions

Major contributors may be invited to governance discussions.

10. Code of Conduct

Contributors must:

act respectfully

collaborate openly

avoid harassment

maintain scientific integrity

Violations result in removal from the project.

11. Getting Help

For questions:

open an Issue on GitHub

ask in Discussions

reference documentation

email maintainers (if provided)