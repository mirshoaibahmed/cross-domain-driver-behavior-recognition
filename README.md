# Cross-Domain Driver Behavior Recognition

Research code accompanying *Cross-Domain Driver Behavior Recognition: Evaluating Attention-Enhanced CNNs in Real-World Driving Environments* (ICCA 2026, paper 689).

**Status: private review snapshot. Not a validated reproduction release.** Dataset permissions, figure provenance, and manuscript/code discrepancies are under review. Do not publish this repository until resolved and approved by the authors.

## Overview

The study evaluates EfficientNetB0, MobileNetV3Large and EfficientNetB0 + CBAM across State Farm (source) and MCDBID (target), with five common behavior classes, two-stage transfer learning, three seeds, secondary supervised adaptation and classification-network latency.

## Layout

- `notebooks/`: eight notebooks corresponding to the reported quantitative workflow.
- `archive/`: three earlier or exploratory notebooks, including both Grad-CAM workflows.
- `results/`: numerical values transcribed from existing saved outputs; no new experiments run.
- `docs/`: notebook manifest and audit findings.
- `DATASETS.md`: access requirements and unresolved permissions.
- `REPRODUCIBILITY.md`: Kaggle workflow and known prerequisites.

All 11 original notebook cell sources are preserved exactly, in their original order. Saved outputs, execution counts and metadata were removed from the repository copies, including embedded images. Keep the original ZIP locally as research evidence. No dataset files, weights, figures or paper PDF are included. No license is assigned pending co-author and third-party rights review.

## Primary saved results (Seed 42)

| Model | State Farm accuracy | MCDBID accuracy |
|---|---:|---:|
| EfficientNetB0 | 97.18% | 91.84% |
| MobileNetV3 | 97.38% | 91.47% |
| EfficientNetB0 + CBAM | 98.25% | 92.18% |

See `docs/AUDIT.md` for important unresolved issues. These are saved-output comparisons, not independently reproduced results.
