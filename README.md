# QDot_RobustML

## Evaluating the Effect of Training-Noise Diversity on Quantum-Dot Charge-State Classification Robustness Using QFlow 2.0

**Project type:** Machine-learning research  
**Domain:** Quantum-dot charge-state classification, robustness, and noisy measurements  
**Framework/data source:** QFlow 2.0  
**Primary models:** Random Forest, XGBoost, and multilayer perceptron (MLP)

---

## Overview

This project investigates how the composition of training noise affects the robustness of machine-learning classifiers used to recognise charge states in semiconductor quantum-dot measurements.

Using simulated measurements from QFlow 2.0, the study compares three training strategies:

1. **Clean-only:** models trained using clean measurements.
2. **Normal-only:** models trained using measurements with normal-distributed noise.
3. **Mixed-noise:** models trained using a combination of normal- and uniform-noise measurements.

The trained classifiers are evaluated under clean, normal-noise, and uniform-noise conditions. The study considers both aggregate predictive performance and class-specific behaviour, alongside computational trade-offs across model architectures.

> **Research scope:** The experiments use simulated QFlow 2.0 measurements. The results should not be interpreted as validation on experimental quantum-dot devices.

## Research questions

The project is organised around the following questions:

- How does training-noise composition affect charge-state classification under different evaluation conditions?
- Does mixed normal–uniform noise training improve performance compared with normal-only training?
- Do Random Forest, XGBoost, and MLP classifiers respond differently to the same training and evaluation conditions?
- Can aggregate metrics conceal class-specific recognition failures?
- What trade-offs arise between predictive performance, training cost, inference throughput, and serialized model size?

## Dataset

The study uses selected simulated measurement files from **QFlow 2.0**.

The dataset contains sensor measurements and corresponding charge-state annotations over gate-voltage positions. The experimental pipeline uses the sensor signal as the principal measurement input and associates samples with charge-state labels.

Relevant source:
- QFlow 2.0 dataset, NIST: [https://doi.org/10.18434/T4/1423788](https://doi.org/10.18434/T4/1423788)
- Related publication: Ziegler et al., *Physical Review Applied* (2022), [https://doi.org/10.1103/PhysRevApplied.17.024069](https://doi.org/10.1103/PhysRevApplied.17.024069)

The raw dataset is not included in this repository scaffold. Refer to the dataset provider's terms and the project documentation before obtaining or redistributing source data.

## Experimental design

The project uses source-separated training, validation, and test partitions. Physically corresponding gate-voltage positions are aligned across measurement conditions, and common noiseless annotations are used as the simulated reference labels for paired comparisons.

The original source split contains:

| Partition | Number of source diagrams |
|---|---:|
| Training | 1,119 |
| Validation | 240 |
| Test | 240 |
| **Total** | **1,599** |

The five charge-state classes are:

- ND
- SD-L
- SD-C
- SD-R
- DD

The three model families are evaluated under the three training strategies and across clean, normal-noise, and uniform-noise test conditions. The final multi-architecture experiment uses three random seeds: `42`, `123`, and `2026`.

## Models

| Model | Description |
|---|---|
| Random Forest (RF) | Tree-ensemble classifier |
| XGBoost | Gradient-boosted tree classifier |
| MLP | Feed-forward multilayer perceptron |

The model configurations, preprocessing details, training settings, and evaluation procedures should be documented alongside the corresponding implementation files as they are added.

## Main findings

The reported results show that:

- Models trained only on clean measurements perform strongly under clean evaluation but experience substantial degradation under noisy evaluation.
- Noise-trained models perform better under noisy evaluation than the clean-only models.
- The additional benefit of mixed-noise training over normal-only training is comparatively small and depends on the evaluation condition and architecture.
- Class-wise analysis reveals important recognition failures that are not fully represented by aggregate metrics.
- Architecture choice involves trade-offs between predictive performance and computational measurements.

For the primary uniform-condition test comparison, mixed-noise training improved macro-F1 over normal-only training by:

| Architecture | Mixed − normal macro-F1 improvement |
|---|---:|
| Random Forest | +0.4930 percentage points |
| XGBoost | +0.3173 percentage points |
| MLP | +0.5260 percentage points |

These are percentage-point differences, not relative percentage improvements. The study reports paired source-bootstrap confidence intervals for these comparisons in the manuscript.

## Repository status

This repository is being organised for research communication and reproducibility. The initial scaffold does not yet contain the complete experimental implementation or all evidence files.

As verified project artifacts are added, this repository will contain:

- The approved research manuscript.
- Dataset and preprocessing documentation.
- Experiment configuration and implementation files.
- Evaluation and statistical-analysis scripts.
- Figures and tables supporting the reported results.
- Environment and execution instructions.

Only files that correspond to the actual research workflow will be presented as experimental code or evidence.

## Planned repository structure

```text
QDot_RobustML/
├── README.md
├── .gitignore
├── paper/
├── notebooks/
├── src/
│   ├── preprocessing/
│   ├── models/
│   ├── evaluation/
│   └── visualization/
├── configs/
├── results/
│   ├── figures/
│   ├── tables/
│   └── statistical_analysis/
└── docs/
```

## Limitations

The findings should be interpreted within the scope of the experimental design:

- The study uses selected simulated QFlow 2.0 measurements; experimental-device generalisation has not been established.
- Mixed-noise training combines greater configuration variety with direct exposure to uniform-noise measurements. These effects cannot be independently isolated in the present design.
- Common noiseless annotations are used as simulated reference labels and should not be described as experimental ground truth.
- The study evaluates selected noise configurations and model architectures; conclusions should not be generalised to every possible noise process or classifier.

Further methodological details, quantitative results, and qualifications are provided in the research manuscript.

## Citation

Please cite the research manuscript once its publication or approved citation details are finalised. A complete `CITATION.cff` file will be added after the author list, publication status, and any DOI or venue details have been confirmed.

## Acknowledgements

The project uses the QFlow 2.0 dataset and builds on prior research in quantum-dot charge-state recognition and machine-learning-based measurement analysis. Supervisor, institutional, and contributor acknowledgements will be added in the final repository metadata in accordance with the approved manuscript and contributor preferences.
