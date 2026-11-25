# Reproducibility Guide

This document describes the experimental environment, dataset preparation, notebook execution workflow, and evaluation procedures associated with the Cross-Domain Driver Behavior Recognition research project.

## 1. Experimental Environment

The original experiments were conducted using Kaggle Notebooks with GPU acceleration.

| Configuration | Specification |
|---|---|
| Programming Language | Python |
| Deep Learning Framework | TensorFlow 2.20.0 |
| High-Level API | Keras |
| GPU | NVIDIA Tesla T4 |
| Input Image Size | 224 × 224 pixels |
| Training Batch Size | 32 |
| Random Seeds | 42, 123, 293 |
| Execution Platform | Kaggle Notebooks |

The required Python libraries are listed in `requirements.txt`. Exact dependency versions, apart from the reported TensorFlow version, have not been fully verified.

## 2. Dataset Preparation

The experimental framework uses two driver behavior recognition datasets:

- **State Farm Distracted Driver Detection:** Source-domain model development and in-domain evaluation.
- **Multi-Class Driver Behavior Image Dataset (MCDBID):** Cross-domain evaluation and supervised target-domain adaptation.

Before executing the notebooks:

1. Obtain authorized access to both datasets.
2. Prepare the five common driver behavior classes.
3. Verify class mappings, directory structures and image counts.
4. Configure dataset paths according to the notebook requirements.
5. Review the dataset partitioning procedures and random seed configurations.

The original datasets are not included in this repository. Dataset access information and applicable usage requirements are documented in `DATASETS.md`.

A complete standalone preprocessing pipeline has not been verified in the available notebooks.

## 3. Experimental Execution Workflow

### 3.1 Source-Domain Training and Cross-Domain Evaluation

Execute the training and evaluation notebooks in corresponding pairs.

| Random Seed | Training Notebook | Evaluation Notebook |
|---|---|---|
| 42 | `01_statefarm_train_seed42.ipynb` | `02_mcdbid_evaluate_seed42.ipynb` |
| 123 | `03_statefarm_train_seed123.ipynb` | `04_mcdbid_evaluate_seed123.ipynb` |
| 293 | `05_statefarm_train_seed293.ipynb` | `06_mcdbid_evaluate_seed293.ipynb` |

Each evaluation notebook requires the corresponding trained model checkpoints generated during source-domain training.

The evaluated architectures are:

- EfficientNetB0
- MobileNetV3Large
- EfficientNetB0 + CBAM

Review the differences in dataset partitioning between experimental seeds before reproducing the multi-seed results.

### 3.2 Error Analysis and Target-Domain Adaptation

Notebook:

`07_mcdbid_error_analysis_and_adaptation.ipynb`

This notebook performs:

- Cross-domain error analysis.
- False Positive Rate (FPR) evaluation.
- False Negative Rate (FNR) evaluation.
- Supervised target-domain adaptation.
- Performance comparison before and after adaptation.

The adaptation experiment uses the source-domain models trained with seed 123 and a fixed MCDBID partition of 20% training, 10% validation and 70% testing.

All three architectures are evaluated using the same held-out subset for the adaptation comparison.

### 3.3 Inference Latency Benchmarking

Notebook:

`08_inference_latency.ipynb`

The inference benchmarking procedure evaluates the computational performance of the three model architectures.

| Parameter | Configuration |
|---|---|
| Model Checkpoints | Seed 123 |
| Inference Batch Size | 1 |
| Warm-up Iterations | 50 |
| Measurement Iterations | 300 |
| Execution | Compiled inference |
| GPU Synchronization | Enabled |

The reported inference measurements are based on the compiled benchmarking procedure and represent classification-network performance rather than complete end-to-end system latency.

### 3.4 Grad-CAM Explainability

The Grad-CAM implementations are preserved in the following archived notebooks:

- `archive/01_earlier_statefarm_training_and_gradcam.ipynb`
- `archive/02_earlier_mcdbid_evaluation_and_gradcam.ipynb`

These notebooks contain experimental implementations for generating class activation maps and analyzing spatial model attention.

The precise source of the manuscript's Figure 6 and the incomplete MCDBID CBAM visualization require further verification.

Generated visualizations containing original dataset images must comply with the applicable dataset permissions and privacy requirements.

## 4. Model Checkpoints

Trained model checkpoints are generated during the training experiments and are required for subsequent evaluation, adaptation and benchmarking.

Model checkpoints are not distributed through this repository.

Certain notebooks include compatibility procedures for loading models containing custom Lambda layers. These procedures should be reviewed before execution. Only load trusted model artifacts generated through the research workflow.

## 5. Execution on Kaggle

The notebooks retain their original Kaggle-specific environment configurations.

To execute the experiments:

1. Import the required notebooks into Kaggle.
2. Enable GPU acceleration.
3. Attach the authorized datasets.
4. Verify dataset paths and dependency requirements.
5. Execute the source-domain training notebooks.
6. Save the generated model checkpoints.
7. Attach the corresponding checkpoints to the evaluation notebooks.
8. Execute the remaining evaluation, adaptation and benchmarking experiments.

Execution outside Kaggle may require modifications to file paths and environment configurations.

## 6. Experimental Result Verification

Recorded experimental results are available in the `results/` directory.

These results were extracted from existing experimental outputs. Independent reproduction through fresh notebook execution has not yet been completed.

For reliable experimental verification, researchers should record:

- Random seed configurations.
- Dataset versions and image counts.
- Training, validation and testing partitions.
- Python and library versions.
- Hardware configurations.
- Model checkpoints.
- Evaluation metrics.
- Inference benchmarking conditions.

## 7. Research Limitations and Reproducibility Considerations

Experimental results may vary depending on hardware, software dependencies, dataset preparation, model initialization and partitioning procedures.

The repository preserves the original experimental code and notebook cell order. Saved outputs have been removed to avoid distributing dataset images and unnecessary generated content.

Known differences between the manuscript and experimental implementations, including dataset counts, partitioning procedures, checkpoint results and figure provenance, are documented in `docs/AUDIT.md`.

The available notebooks represent the original research implementation rather than a fully automated reproduction pipeline. Any modifications or deviations from the original experimental configuration should be documented when reporting reproduced results.

## 8. Supporting Documentation

- `README.md` — Research overview and experimental results.
- `DATASETS.md` — Dataset information and usage requirements.
- `requirements.txt` — Python dependencies.
- `results/` — Recorded quantitative results.
- `docs/AUDIT.md` — Experimental verification and outstanding considerations.
- `CITATION.cff` — Citation metadata.

Researchers are encouraged to preserve experimental transparency and document all relevant configurations when reproducing or extending this work.
