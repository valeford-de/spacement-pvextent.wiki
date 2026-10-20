# Spacement PVExtent

Photovoltaic array segmentation from orthophotos. Developed and maintained by **Valeford** under the **Spacement** brand.

## Current status

Dataset preparation, geographic split snapshots, label-review galleries, a bounded training smoke workflow and the pretrained U-Net/ResNet18 baseline are implemented. The baseline fine-tunes on training pixels, selects checkpoints using globally aggregated validation pixel metrics, and leaves test pixels unopened. Its configured three-epoch full-split run completed successfully; the [baseline audit](Baseline-audit) records the internal validation results and artifact fingerprints. General inference, completed label review and an independent benchmark remain outstanding. No trained model has been released.

Frozen error analysis has inspected all 278 validation crops and exported a gallery of 30 difficult examples. Candidate prediction export has run on seven unannotated NRW crops for visual inspection. These candidates retain all-ignore masks and pending review decisions; none are confirmed negatives. All 421 test examples remain unopened. See the [validation error audit](Validation-error-audit) for the executed validation analysis.

## Documentation

- [Getting started](Getting-started)
- [Dataset format](Data-format)
- [Annotation guide](Annotation-guide)
- [PV4GER-SEG import](PV4GER-import)
- [Verified import audit](PV4GER-import-audit)
- [Geographic split policy](Geographic-splits)
- [Measured split audit](Geographic-split-audit)
- [Local label review](Label-review)
- [NRW roof candidates](NRW-candidates)
- [Training smoke test](Training-smoke)
- [Measured smoke audit](Training-smoke-audit)
- [Pretrained baseline training](Baseline-training)
- [Encoder weights and licenses](Pretrained-weights)
- [Baseline audit](Baseline-audit)
- [Frozen validation errors](Validation-errors)
- [Validation error audit](Validation-error-audit)
- [Unannotated candidate predictions](Candidate-predictions)
- [Research roadmap](Research-roadmap)
- [Source repository](https://github.com/valeford-de/spacement-pvextent)
- [Private vulnerability reporting](https://github.com/valeford-de/spacement-pvextent/blob/main/.github/SECURITY.md)

The repository README and versioned files in `docs/` are the canonical documentation. This wiki provides an introduction and navigation; it is currently maintained manually.

Original project code is licensed under Apache-2.0. Dataset and encoder-weight licenses are documented separately, with pinned source notices and hashes.
