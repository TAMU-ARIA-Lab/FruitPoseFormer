<div align="center">

<img src="assets/banner.svg" alt="FruitPoseFormer — multi-instance fruit pose estimation" width="100%">

# FruitPoseFormer

### Multi-Instance Fruit Pose Estimation with Support-Conditioned Spatial Readout

Al Bashir · Razia Sultana Rimi · Partho Ghose · Robert G. Hardin · Joshua Peeples · Azlan Zahid

**[Manuscript](paper/README.md) · [Architecture](docs/architecture.md) · [Models](docs/models.md) · [Data](docs/datasets.md) · [Reproduction](docs/reproduction.md) · [Citation](#citation)**

</div>

FruitPoseFormer estimates a set of fruit instances and their ordered 2D semantic landmarks directly from full RGB images. Geometry-aware instance queries predict fruit supports. A support-conditioned spatial landmark readout (**SLR1**) decodes continuous coordinates from spatial distributions. A fitted pose-quality readout (**PQR1**) selects among surviving poses using objectness and distribution statistics.

> **Release preparation.** This repository layout documents the supplied manuscript. Final implementation files, checkpoint/readout identities, downloadable artifacts, and licenses are being assembled. The numbers below are manuscript-reported; this staging package does not contain trained weights or a runnable model implementation.

## Overview

<img src="assets/FruitPoseFormer.drawio.png" alt="FruitPoseFormer architecture from the supplied manuscript: geometry-aware instances, spatial landmark readout, and quality selection" width="100%">

- **Full-image prediction.** Instance discovery and landmark estimation share a neural estimator; no external detector supplies RGB crops.
- **Spatial landmark readout.** Semantic landmark states read a shared 25 × 25 lattice within each predicted support and decode coordinates by expectation.
- **Quality-aware selection.** PQR1 combines native objectness with distribution concentration, boundary mass, and peak–expectation agreement. It changes selection scores while retaining predicted coordinates and native suppression order.
- **Three fruit-specific models.** Strawberry, Apple, and Tomato share the method, with fruit-specific schemas, query capacities, weights, and fitted readouts.

## Qualitative examples

<img src="assets/qualitative.png" alt="Strawberry, Apple and Tomato pose examples reproduced from the manuscript" width="100%">

These are paper figures. See [asset provenance](assets/ASSET_SOURCES.md) and the [evaluation contract](docs/evaluation.md) for interpretation.

## Reported benchmark

The supplied manuscript's primary result table reports the following frozen-test results at a pose-matching gate of 0.10. F1 is pooled complete-pose recovery; mNME is conditional on matched poses. Higher F1 and lower mNME/C-MAE are better.

| Dataset | Test images / GT | Precision (%) | Recall (%) | F1 (%) | mNME | C-MAE |
| :-- | --: | --: | --: | --: | --: | --: |
| Strawberry | 245 / 668 | 93.80 | 95.06 | **94.42** | 0.0370 | 0.130 |
| Apple | 201 / 450 | 87.50 | 77.78 | **82.35** | 0.0500 | 0.279 |
| Tomato | 160 / 1,945 | 91.59 | 85.09 | **88.22** | 0.0461 | 1.125 |

**Provenance:** transcribed from the current manuscript, Table 2; not independently reproduced by this repository preparation. Artifact hashes and original machine-readable reports must be associated with these rows before marking a release verified. [CSV and conventions](results/README.md).

## Getting started

1. Read the [installation status](docs/installation.md) and [data preparation specification](docs/datasets.md).
2. Obtain the **complete fruit bundle** described in [Models](docs/models.md): neural weights, PQR1 parameters, frozen cutoff, model configuration, semantic schema, and preprocessing/evaluation definitions.
3. Use the final inference and evaluation entrypoints once their implementation has been imported and verified. This staging repository deliberately does not advertise unimplemented commands.

The current method uses **576 × 960** accuracy inputs, Swin-T, a 256-dimensional instance representation, and four spatial landmark stages. Strawberry/Apple use 30 queries; Tomato uses 50. Exact framework versions will come from the environment that produced the final artifacts.

## Repository map

| Location | Contents |
| :-- | :-- |
| [fruitposeformer_slr1/](fruitposeformer_slr1/README.md) | Final spatial readout implementation to import from the experiment source |
| [alfposeformer/](alfposeformer/README.md) | Required inherited backbone, instance, data, and loss dependencies |
| [configs/](configs/README.md) | Fruit schemas and frozen model/data/train/evaluation configurations |
| [scripts/](scripts/README.md) | Public training, selection, readout-fitting, inference and evaluation entrypoints |
| [models/](models/README.md) | Checkpoint/readout manifest and model-card requirements |
| [data/](data/README.md) | Dataset sources, annotations, split manifests and schema documentation |
| [results/](results/README.md) | Small result tables and provenance; large caches are separate artifacts |
| [docs/](docs/architecture.md) | Method, evaluation, reproduction, and ablation documentation |
| [paper/](paper/README.md) | Publication links and source-package requirements |

## Reproducing the paper

The release will support: **train neural estimator → select on validation → fit PQR1 on training predictions → select quality cutoff on validation → evaluate the frozen bundle on test**. The [reproduction guide](docs/reproduction.md) specifies artifacts at every stage. Re-evaluation of a released bundle uses its fixed checkpoint, readout and cutoff.

Published controls cover the input recipe, a preceding sparse readout, spatial-distribution supervision, and same-prediction scoring. [Ablation guide](docs/ablations.md). Earlier A0–A5 experiments are development history; they are not additional final model scales.

## Scope and limitations

The models estimate 2D semantic landmarks and are trained separately per fruit. The manuscript does not establish metric 3D pose, cross-fruit transfer, or robotic harvesting success. Quality scoring cannot recover a pose absent from the candidate set. Small-instance recovery remains a limitation.

## License and data attribution

Code, new annotations, trained weights, and manuscript licensing are **not yet assigned**. See [license status](LICENSE_STATUS.md) and [third-party materials](THIRD_PARTY.md). Original image sources retain their own terms; a code license does not license those images.

## Citation

Publication metadata is pending. The citation below identifies the supplied manuscript without inventing an accepted venue or DOI.

~~~bibtex
@unpublished{bashir2026fruitposeformer,
  title = {FruitPoseFormer: Multi-Instance Fruit Pose Estimation with Support-Conditioned Spatial Readout},
  author = {Bashir, Al and Rimi, Razia Sultana and Ghose, Partho and Hardin, Robert G. and Peeples, Joshua and Zahid, Azlan},
  year = {2026},
  note = {Manuscript},
  url = {https://github.com/TAMU-ARIA-Lab/FruitPoseFormer}
}
~~~

GitHub citation metadata is in [CITATION.cff](CITATION.cff). Contact: Al Bashir, albashir@tamu.edu; corresponding author: Azlan Zahid, azlan.zahid@tamu.edu.
