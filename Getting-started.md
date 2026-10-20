# Getting started

The [repository README](https://github.com/valeford-de/spacement-pvextent/blob/main/README.md)
is the canonical setup reference. This wiki page is maintained manually.

## Requirements

- Python 3.11 or newer; development uses Python 3.12
- Git
- [uv](https://docs.astral.sh/uv/getting-started/installation/)

## Install and check the package

```sh
git clone https://github.com/valeford-de/spacement-pvextent.git
cd spacement-pvextent
uv sync --locked
uv run --locked pvextent --help
uv run --locked python -m unittest discover -s tests -v
```

`uv` manages the local environment; no separate activation command is needed.
The lockfile records the project's dependency versions.

## Validate a dataset

Prepare a dataset using the [dataset format](Data-format) and
[annotation guide](Annotation-guide), then run:

```sh
uv run --locked pvextent data validate /path/to/dataset --json
```

The validator checks metadata, file hashes, image/mask alignment, mask classes,
and declared split boundaries. A passing report does not certify annotation
truth, usage rights, or geographic independence.

## Try the synthetic format example

```sh
uv run --locked python examples/create_demo_dataset.py data/demo
uv run --locked pvextent data validate data/demo --json
```

This generates synthetic pixels without downloading imagery. Its labels are
unreviewed, and its capture dates and georeferences are unknown, so a valid
report includes warnings. It is a structural example, not a training dataset.

## Package boundaries

| Module | Responsibility |
| --- | --- |
| `pvextent.data` | Dataset loading, labels, provenance, and preprocessing |
| `pvextent.models` | Model construction and architecture adapters |
| `pvextent.training` | Training and checkpoint creation |
| `pvextent.evaluation` | Segmentation and array detection evaluation |
| `pvextent.inference` | Predictions from images and trained checkpoints |

The data module provides validation; the remaining modules define boundaries
for the planned training pipeline. Training and inference are not implemented,
and the repository has no released model or measured performance result.

Continue with the [research roadmap](Research-roadmap).
