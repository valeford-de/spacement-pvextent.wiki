# Spacement PVExtent

Photovoltaic array segmentation from orthophotos. Developed and maintained by **Valeford** under the **Spacement** brand.

## Current status

Dataset import, validation, buffered geographic split snapshots, local label-review galleries, and a bounded official NRW candidate fetcher are implemented. The complete PV4GER source has 3,282 training, 278 validation and 421 test samples, with 46 exclusions. This is an internal source holdout. Label review, verified hard negatives and an independent benchmark remain outstanding. Training and inference are not implemented; no trained model or performance result has been released.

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
- [Research roadmap](Research-roadmap)
- [Source repository](https://github.com/valeford-de/spacement-pvextent)
- [Private vulnerability reporting](https://github.com/valeford-de/spacement-pvextent/blob/main/.github/SECURITY.md)

The repository README and versioned files in `docs/` are the canonical documentation. This wiki provides an introduction and navigation; it is currently maintained manually.

Original project code is licensed under Apache-2.0. Dataset and model artifact licenses are documented separately when those artifacts are introduced.
