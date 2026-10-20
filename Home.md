# Spacement PVExtent

Photovoltaic array segmentation from orthophotos. Developed and maintained by **Valeford** under the **Spacement** brand.

## Current status

Dataset preparation, geographic split snapshots, label-review galleries and a bounded training smoke workflow are implemented. The smoke check performs real optimizer updates with a tiny randomly initialized U-Net, verifies checkpoint reload and exact local CPU/MPS continuation, and reads only selected training pixels. Full pretrained baseline training, inference, completed label review and an independent benchmark remain outstanding. No model or segmentation-quality result has been released.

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
- [Research roadmap](Research-roadmap)
- [Source repository](https://github.com/valeford-de/spacement-pvextent)
- [Private vulnerability reporting](https://github.com/valeford-de/spacement-pvextent/blob/main/.github/SECURITY.md)

The repository README and versioned files in `docs/` are the canonical documentation. This wiki provides an introduction and navigation; it is currently maintained manually.

Original project code is licensed under Apache-2.0. Dataset and model artifact licenses are documented separately when those artifacts are introduced.
