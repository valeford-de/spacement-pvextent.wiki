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
uv sync --locked --extra import --extra geo --extra train --extra baseline
uv run --locked --extra import --extra geo --extra train --extra baseline pvextent --help
uv run --locked --extra import --extra geo --extra train --extra baseline python -m unittest discover -s tests -v
```

`uv` manages the local environment; no separate activation command is needed.
The [lockfile](https://github.com/valeford-de/spacement-pvextent/blob/main/uv.lock)
records the project's dependency versions. These four extras enable import,
geographic preparation, smoke training and pretrained baseline training. Encoder
weights are prepared separately with an explicit download flag.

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

## Import the first public segmentation dataset

```sh
uv sync --locked --extra import
uv run --locked --extra import pvextent data import-pv4ger-seg \
  data/raw/pv4ger-seg-v0.9.1 data/pv4ger-seg-v0.9.1 --download
uv run --locked --extra import python -m unittest discover -s tests -v
```

See [PV4GER-SEG import](PV4GER-import) for pinned source files, offline use,
licenses, and unassigned geographic groups. The [import audit](PV4GER-import-audit)
records 4,027 valid image/mask pairs. Their labels have not been locally reviewed.

## Geographic splits and label review

```sh
uv sync --locked --extra import --extra geo
uv run --locked --extra geo pvextent data split \
  data/pv4ger-seg-v0.9.1 data/pv4ger-seg-geographic-v1 --json
uv run --locked pvextent data review \
  data/pv4ger-seg-v0.9.1 data/review-pv4ger-seg-v0.9.1 --json
```

Open the review directory's `index.html` in a browser. Review evidence downloads
as JSON; source labels and status are not automatically changed. See
[geographic splits](Geographic-splits), [label review](Label-review), and
[unreviewed NRW candidates](NRW-candidates). All outputs require a new path;
open existing review bundles directly instead of re-exporting over them.

Run the full test suite with
`uv run --locked --extra import --extra geo --extra train --extra baseline python -m unittest discover -s tests -v`.

## Training smoke test

```sh
uv sync --locked --extra train
uv run --locked --extra train pvextent train smoke \
  data/pv4ger-seg-geographic-v1 runs/smoke-001 \
  --device auto --steps 8 --samples 8 --batch-size 2 --json
```

This uses a tiny randomly initialized U-Net and selected training pixels.
See [training smoke](Training-smoke) for checkpoint continuation and
[the measured audit](Training-smoke-audit) for the executed CPU/MPS checks.
Losses are training diagnostics, not accuracy results.

## Pretrained U-Net/ResNet18 baseline

```sh
uv run --locked --extra baseline pvextent train baseline \
  data/pv4ger-seg-geographic-v1 runs/baseline-001 \
  --config configs/baseline-resnet18.toml \
  --weights-dir artifacts/weights/resnet18-a1-in1k \
  --download-weights --device auto --json
```

The [configuration](https://github.com/valeford-de/spacement-pvextent/blob/main/configs/baseline-resnet18.toml)
fixes three epochs and uses the complete declared training and validation
partitions. The workflow normalizes native RGB crops, fine-tunes the complete
model, accumulates global validation pixel IoU, Dice, precision and recall, and
selects the best completed epoch by validation IoU. Test imagery is not opened.

See [baseline training](Baseline-training) for configuration, continuation,
failure recovery and a validation preview command; [pretrained weights](Pretrained-weights)
documents the pinned encoder and its separate license. The first configured
three-epoch full run completed successfully with 3,282 training and 278
validation examples. Its best checkpoint was selected at epoch 3. The
[baseline audit](Baseline-audit) records the internal validation results and
artifact fingerprints; these are not an independent test result.

## Package boundaries

| Module | Responsibility |
| --- | --- |
| `pvextent.data` | Dataset loading, labels, provenance, and preprocessing |
| `pvextent.models` | Model construction and architecture adapters |
| `pvextent.training` | Training and checkpoint creation |
| `pvextent.evaluation` | Segmentation and array detection evaluation |
| `pvextent.inference` | Predictions from images and trained checkpoints |

The data module provides preparation and lazy train/validation tensor views.
Model and training modules provide both the tiny smoke U-Net and the pretrained
U-Net/ResNet18 baseline. Pixel evaluation and checkpoint selection are
implemented for validation; general inference and independent test evaluation
remain outstanding. No trained model has been released.

Continue with the [research roadmap](Research-roadmap).
