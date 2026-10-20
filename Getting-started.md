# Getting started

The [repository README](https://github.com/valeford-de/spacement-pvextent/blob/main/README.md)
is the canonical setup reference. This wiki page is maintained manually.

## Requirements

- Python 3.11 or newer
- Git

## Install the research scaffold

```sh
git clone https://github.com/valeford-de/spacement-pvextent.git
cd spacement-pvextent
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
python -c "import pvextent; print(pvextent.__version__)"
```

The activation command above is for macOS and Linux shells. On Windows
PowerShell, use `.venv\Scripts\Activate.ps1` instead.

## Package boundaries

| Module | Responsibility |
| --- | --- |
| `pvextent.data` | Dataset loading, labels, provenance, and preprocessing |
| `pvextent.models` | Model construction and architecture adapters |
| `pvextent.training` | Training and checkpoint creation |
| `pvextent.evaluation` | Segmentation and array detection evaluation |
| `pvextent.inference` | Predictions from images and trained checkpoints |

These are module boundaries, not implemented training or inference commands.
The current repository has no released model or measured performance result.

Continue with the [research roadmap](Research-roadmap).
