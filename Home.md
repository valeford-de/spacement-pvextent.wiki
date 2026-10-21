# Spacement PVExtent

Photovoltaic array segmentation from orthophotos. Developed and maintained by **Valeford** under the **Spacement** brand.

## Current status

Dataset preparation, geographic split snapshots, label-review galleries, a bounded training smoke workflow and the pretrained U-Net/ResNet18 baseline are implemented. The baseline fine-tunes on training pixels, selects checkpoints using globally aggregated validation pixel metrics, and leaves test pixels unopened. Its configured three-epoch full-split run completed successfully; the [baseline audit](Baseline-audit) records the internal validation results and artifact fingerprints. General inference, human label adjudication and an independent benchmark remain outstanding. No trained model has been released.

Frozen error analysis has inspected all 278 validation crops and exported a gallery of 30 difficult examples. Candidate prediction export has run on an earlier pool of seven unannotated NRW crops for visual inspection. Their source snapshot retains all-ignore masks and pending gallery decisions. All original 421 PV4GER test examples remain unopened. See the [validation error audit](Validation-error-audit) for the executed validation analysis.

Explicitly authorized [two-pass AI curation](Negative-curation) has created a separate collection with **11 partial negative masks containing 217,276 background pixels**; four unresolved crops remain entirely ignored. No model predictions were used to draw these masks, and the labels do not claim human review or benchmark truth. The new training snapshot contains **3,293 training, 278 validation, 421 test and 42 unassigned records**, preserving the original holdout. See the [curation audit](Negative-curation-audit) for provenance, immutable storage and the separate negative-only smoke check.

A fresh three-epoch candidate run on the augmented snapshot is complete under the same protocol. Internal validation pixel IoU rose from **0.91572 to 0.91903**, with higher precision and lower recall: 39,287 fewer false-positive pixels and 14,951 more false-negative pixels. Paired crop IoU improved on 139 images and worsened on 138, with one tie. The candidate remains experimental; the original reference is preserved. This mixed development result does not isolate a causal effect of the eleven masks or measure roof-level false-positive rates. See the [comparison guide](Baseline-comparison) and [comparison audit](Baseline-negative-comparison-audit).

A [spatially separate negative pilot](Negative-holdout) has now evaluated both fixed models on seven new test crops: **31 reference versus zero candidate FP pixels within 150,374 approved background pixels**. Predictions on ignored pixels remain unscored. The original V1 50% coverage gate admitted none; a registered V2 lowered it to 5% before any model predictions, retaining the same images, reviews and models. This small AI-reviewed partial-label pilot supplies neither recall nor roof-level false-positive rates or a general improvement claim. The original 421 test images stay closed. See the [pilot audit](Negative-holdout-audit).

A subsequent [positive pilot](Positive-holdout) exposes poor transfer. Two new blind AI reviews of the thirteen previously unevaluated cases from the same acquisition cohort admit three crops, containing **3,577 confirmed PV pixels** and no confirmed background. The reference misses all 3,577 pixels (**0% recall**); the candidate detects 145 and misses 3,432 (**4.053676% recall**). Background false-positive rates are undefined, and 457 candidate predictions on ignored areas remain unscored. A technical control on the first two sorted, previously evaluated validation crops exactly reproduced both models' input tensors, saved predictions and confusion counts across four model/crop pairs. No pilot reinference or threshold/model changes occurred. The source of the poor transfer remains unresolved. These partial AI labels do not estimate complete-array or roof recall, and neither model is ready for an operational detection claim. The positive and negative subsets are kept separate rather than combined into a representative confusion matrix. See the [positive audit](Positive-holdout-audit).

A registered duration control has continued the unchanged augmented training snapshot from three to **six total epochs**, with 3,293 training and 278 validation images and 9,882 total optimizer updates. The best checkpoint is epoch five, with internal validation IoU **0.92183825** and Dice **0.95932969**, an IoU gain of **0.280326 percentage points** over its parent. The fixed final epoch has lower IoU **0.91783037**. The original test and external pilot rasters were not opened, and the pilot was not rerun; the internal gain does not establish improved external transfer. Separately, 22 new native NRW training-review crops were acquired. Two blind AI passes proposed partial labels for seven cases, with 8,938 consensus PV and 20,899 background pixels. All 22 canonical masks remain entirely ignored, unreviewed and unassigned; none was included in this continuation. See the [continuation audit](Training-extension-audit).

The [bulk training collection](Bulk-training-data) contains **1,000 additional native NRW photos**: 600 current-source crops at known TRAIN locations and 400 distinct ALKIS roof crops. Capture dates span 2022–2026. [Two independent checks](Bulk-mask-curation) of common frozen visual proposals are complete. After [additional quality exclusions](Training-quality-quarantine), **482 partial masks qualify: 246 positive and 236 background-only**; 518 new cases remain entirely ignored. The final V4 snapshot has **3,775 training, 278 validation, 421 test and 560 unassigned records**. An independent audit reproduced every new mask and the three all-ignore vetoes, and confirmed unchanged base records, coordinates and protected storage. Labels cover less than 1% of the new photos and are experimental AI supervision, not full array masks or human benchmark ground truth. See the [final mask audit](Bulk-mask-curation-audit).

The **V4 bulk training experiment** is now complete on Apple Silicon MPS using the enriched 3,775-image split. Across three epochs and 5,664 updates, the model reached **98.07% pixel accuracy, 91.40% IoU and 95.51% Dice** on the unchanged 278-crop validation partition (28.47M valid pixels). Training directly on native orthophoto partial labels incorporates the target distribution to bridge the domain shift observed on modern German aerial imagery. See the [V4 training audit](NRW-bulk-training-audit).

The [local live monitor](Live-training) refreshes every two seconds and shows actual baseline batch losses and epoch validation when training is active. Completed runs are labelled separately. Opening the monitor does not start training.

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
- [Bulk NRW training imagery](Bulk-training-data)
- [Bulk mask curation](Bulk-mask-curation)
- [Live training monitor](Live-training)
- [Training quality exclusions](Training-quality-quarantine)
- [Final bulk mask audit](Bulk-mask-curation-audit)
- [V4 bulk training audit](NRW-bulk-training-audit)
- [Experimental negative curation](Negative-curation)
- [Negative curation audit](Negative-curation-audit)
- [Exploratory negative holdout](Negative-holdout)
- [Negative holdout audit](Negative-holdout-audit)
- [Exploratory positive holdout](Positive-holdout)
- [Positive holdout audit](Positive-holdout-audit)
- [Training smoke test](Training-smoke)
- [Measured smoke audit](Training-smoke-audit)
- [Pretrained baseline training](Baseline-training)
- [Baseline comparison](Baseline-comparison)
- [Baseline comparison audit](Baseline-negative-comparison-audit)
- [Six-epoch continuation audit](Training-extension-audit)
- [Encoder weights and licenses](Pretrained-weights)
- [Baseline audit](Baseline-audit)
- [Frozen validation errors](Validation-errors)
- [Validation error audit](Validation-error-audit)
- [Unannotated candidate predictions](Candidate-predictions)
- [Research roadmap](Research-roadmap)
- [Source repository](https://github.com/valeford-de/spacement-pvextent)
- [Private vulnerability reporting](https://github.com/valeford-de/spacement-pvextent/blob/main/.github/SECURITY.md)

The repository README and versioned files in `docs/` are the canonical documentation. This wiki provides an introduction and navigation; it is currently maintained manually.

Original project code and new Valeford partial annotations are licensed under Apache-2.0. Original imagery, upstream annotations and encoder-weight licenses are documented separately, with source notices and hashes.
