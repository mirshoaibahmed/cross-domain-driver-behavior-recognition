# Cross-Domain Driver Behavior Recognition

### Evaluating Attention-Enhanced CNNs in Real-World Driving Environments

**Deep Learning · Computer Vision · Transfer Learning · Domain Adaptation · Explainable AI**

## Overview

This repository contains the research implementation of *Cross-Domain Driver Behavior Recognition: Evaluating Attention-Enhanced CNNs in Real-World Driving Environments*.

The study investigates the effectiveness and generalization capabilities of lightweight convolutional neural networks (CNNs) and attention-enhanced architectures for distracted driver behavior recognition across different driving environments.

By evaluating models across two distinct datasets, this research examines the challenges of domain shift, model robustness, classification performance, computational efficiency, and visual explainability in driver monitoring systems.

## Research Objectives

- Evaluate lightweight CNN architectures for driver behavior classification.
- Investigate the effectiveness of the Convolutional Block Attention Module (CBAM).
- Assess cross-domain generalization across different driving environments.
- Evaluate model performance across multiple random seeds.
- Investigate the impact of supervised target-domain adaptation.
- Analyze model decision-making through Grad-CAM visualizations.
- Benchmark inference latency and computational efficiency.

## Model Architectures

| Model | Architecture |
|---|---|
| EfficientNetB0 | Efficient and scalable convolutional neural network |
| MobileNetV3Large | Lightweight architecture designed for resource-constrained environments |
| EfficientNetB0 + CBAM | Attention-enhanced CNN incorporating channel and spatial attention |

## Datasets

The experimental framework utilizes two driver behavior recognition datasets representing different driving environments.

| Dataset | Domain | Experimental Purpose |
|---|---|---|
| State Farm Distracted Driver Detection | Source domain | Model development and in-domain evaluation |
| Multi-Class Driver Behavior Image Dataset (MCDBID) | Target domain | Cross-domain evaluation and supervised adaptation |

The study focuses on five common driver behavior classes across both datasets.

### Dataset Sources

- State Farm Distracted Driver Detection: https://www.kaggle.com/competitions/state-farm-distracted-driver-detection
- Multi-Class Driver Behavior Image Dataset: https://doi.org/10.5281/zenodo.14908802
- MCDBID Research Publication: https://doi.org/10.1016/j.dib.2025.111529

The original datasets are not distributed through this repository. Researchers must obtain the datasets from their respective providers and comply with the applicable licensing, privacy, and usage requirements.

Additional information is available in `DATASETS.md`.

## Research Methodology

The experimental workflow consists of the following stages:

1. Dataset preparation and class alignment
2. Image preprocessing and data augmentation
3. Transfer learning and model training
4. Attention-enhanced model development using CBAM
5. In-domain performance evaluation
6. Independent cross-domain evaluation
7. Multi-seed experimental analysis
8. Supervised target-domain adaptation
9. Grad-CAM-based visual interpretation
10. Inference latency benchmarking

## Experimental Results

### In-Domain and Cross-Domain Evaluation

Primary experimental results using random seed 42.

| Model | State Farm Accuracy | MCDBID Accuracy |
|---|---:|---:|
| EfficientNetB0 | 97.18% | 91.84% |
| MobileNetV3Large | 97.38% | 91.47% |
| **EfficientNetB0 + CBAM** | **98.25%** | **92.18%** |

### Multi-Seed Cross-Domain Evaluation

Experiments were conducted using three random seeds to examine model performance across different experimental runs.

| Model | Seed 42 | Seed 123 | Seed 293 | Mean Accuracy |
|---|---:|---:|---:|---:|
| EfficientNetB0 | 91.84% | 92.28% | 92.14% | 92.09% |
| MobileNetV3Large | 91.47% | 91.56% | 90.82% | 91.28% |
| **EfficientNetB0 + CBAM** | **92.18%** | **92.70%** | **92.63%** | **92.50%** |

### Supervised Target-Domain Adaptation

| Model | Before Adaptation | After Adaptation | Difference |
|---|---:|---:|---:|
| EfficientNetB0 | 92.34% | 91.68% | −0.66 pp |
| MobileNetV3Large | 91.54% | 92.78% | +1.24 pp |
| EfficientNetB0 + CBAM | 92.66% | 92.87% | +0.21 pp |

### Inference Performance

| Model | Inference Latency | Frames per Second |
|---|---:|---:|
| EfficientNetB0 | 9.40 ms | 106.36 |
| **MobileNetV3Large** | **7.34 ms** | **136.15** |
| EfficientNetB0 + CBAM | 10.13 ms | 98.71 |

Inference performance represents classification-network benchmarking under the original experimental environment and should not be interpreted as end-to-end deployment performance.

## Explainable AI

Gradient-weighted Class Activation Mapping (Grad-CAM) is used to investigate the spatial regions that influence model predictions.

The explainability experiments support qualitative analysis of model attention, classification behavior, and the visual characteristics associated with distracted driving.

The corresponding experimental implementations are available in the archived notebooks.

## Repository Structure

| Directory / File | Description |
|---|---|
| `notebooks/` | Core training, evaluation, adaptation, and benchmarking notebooks |
| `archive/` | Preliminary experiments and Grad-CAM implementations |
| `results/` | Recorded experimental results |
| `docs/` | Experimental documentation, notebook manifest, and research audit |
| `README.md` | Research overview and repository documentation |
| `requirements.txt` | Python dependencies |
| `DATASETS.md` | Dataset sources and access requirements |
| `REPRODUCIBILITY.md` | Experimental workflow and reproduction instructions |
| `CITATION.cff` | Research citation metadata |
| `.gitignore` | Excluded datasets, model checkpoints, and generated files |

## Experimental Notebooks

| Notebook | Purpose |
|---|---|
| `01_statefarm_train_seed42.ipynb` | Source-domain training — Seed 42 |
| `02_mcdbid_evaluate_seed42.ipynb` | Cross-domain evaluation — Seed 42 |
| `03_statefarm_train_seed123.ipynb` | Source-domain training — Seed 123 |
| `04_mcdbid_evaluate_seed123.ipynb` | Cross-domain evaluation — Seed 123 |
| `05_statefarm_train_seed293.ipynb` | Source-domain training — Seed 293 |
| `06_mcdbid_evaluate_seed293.ipynb` | Cross-domain evaluation — Seed 293 |
| `07_mcdbid_error_analysis_and_adaptation.ipynb` | Error analysis and supervised adaptation |
| `08_inference_latency.ipynb` | Inference latency benchmarking |

Earlier and exploratory implementations are preserved separately in the `archive/` directory.

## Technologies and Frameworks

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook
- Kaggle

## Getting Started

1. Clone or download the repository.
2. Install the required Python dependencies listed in `requirements.txt`.
3. Obtain authorized access to the datasets from their respective providers.
4. Configure the dataset paths and experimental environment.
5. Execute the relevant training and evaluation notebooks.

Refer to `REPRODUCIBILITY.md` for detailed instructions, experimental prerequisites, and notebook execution order.

## Reproducibility and Research Limitations

The notebooks preserve the original experimental code and cell execution order. Saved notebook outputs have been removed to avoid distributing dataset images and unnecessary generated content.

The numerical results presented in this repository are derived from existing experimental outputs and have not been independently reproduced through fresh execution.

Performance may vary depending on hardware, software versions, dataset preparation, random seeds, and experimental configurations.

Known differences between the manuscript and experimental implementations, including dataset preparation, partitioning, and figure provenance, are documented in `docs/AUDIT.md`.

## Research Applications

The research explores techniques relevant to:

- Intelligent driver monitoring systems
- Distracted driving detection
- Advanced driver assistance systems (ADAS)
- Road safety research
- Lightweight deep learning applications
- Cross-domain computer vision
- Explainable artificial intelligence

## Authors

- **Mir Shoaib Ahmed**
- Md. Tahmid Hasan
- Samiul Alam Rafi
- Syeda Asrafa Islam
- Md. Abdullah-Al-Jubair
- M. F. Mridha

**Department of Computer Science**  
American International University-Bangladesh (AIUB)  
Dhaka, Bangladesh

## Citation

If you reference this research, please cite:

Mir Shoaib Ahmed, Md. Tahmid Hasan, Samiul Alam Rafi, Syeda Asrafa Islam, Md. Abdullah-Al-Jubair, and M. F. Mridha. *Cross-Domain Driver Behavior Recognition: Evaluating Attention-Enhanced CNNs in Real-World Driving Environments.* ICCA 2026, Paper 689.

Additional citation metadata is available in `CITATION.cff`.

## Acknowledgements

The authors acknowledge the creators and maintainers of the State Farm Distracted Driver Detection dataset and the Multi-Class Driver Behavior Image Dataset for their contributions to driver behavior recognition research.

## License and Data Usage

Dataset ownership and associated rights remain with their respective providers.

This repository does not grant permission to access, redistribute, or otherwise use third-party datasets beyond their applicable usage terms.

No software license has been assigned to the research implementation.

## Contact

For research inquiries and academic correspondence:

**Mir Shoaib Ahmed**  
Department of Computer Science  
American International University-Bangladesh (AIUB)  
Email: 19-41772-3@student.aiub.edu

GitHub: https://github.com/mirshoaibahmed

---

*Research in cross-domain deep learning, attention mechanisms, explainable artificial intelligence, and intelligent driver monitoring.*
