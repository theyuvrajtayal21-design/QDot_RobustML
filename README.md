# QDot_RobustML

## Training-noise composition and cross-condition robustness in quantum-dot charge-state classification

**Research area:** Machine learning for semiconductor quantum-dot measurements  
**Dataset:** QFlow 2.0 simulated charge-stability diagrams  
**Task:** Five-class charge-state classification  
**Model families:** Random Forest (RF), XGBoost (XGB), and multilayer perceptron (MLP)

---

## Abstract

Machine-learning classifiers for quantum-dot charge-state recognition may encounter changes in sensor measurements between training and evaluation. This project studies how selected training-noise compositions affect five-class classification performance across clean, normal-noise, and uniform-noise simulated measurements from QFlow 2.0.

Three training strategies are compared: clean-only, normal-noise-only, and mixed normal-plus-uniform-noise training. The extended multi-architecture evaluation considers Random Forest, XGBoost, and MLP classifiers. Source diagrams are partitioned into training, validation, and held-out test sets, and evaluation uses class-balanced samples at physically aligned gate-voltage positions.

The results show a substantial difference between clean-trained and noise-trained classifiers when evaluated on noisy measurements. The additional mixed-training advantage over normal-only training is much smaller. On the held-out uniform-noise test condition, mixed training improves macro-F1 by **0.493 percentage points for RF, 0.317 percentage points for XGBoost, and 0.526 percentage points for MLP**. These results are condition-specific and do not isolate the effect of noise diversity from direct exposure to the uniform-noise condition.

> **Scope:** The experiments use simulated QFlow 2.0 data. They do not establish generalisation to experimental quantum-dot devices or real-world measurement systems.

---

## 1. Research motivation

Charge-stability diagrams encode information about quantum-dot charge configurations through sensor responses measured over gate-voltage coordinates. Automated interpretation can support device characterisation and tuning, but a classifier trained under one measurement distribution may perform poorly when the sensor distribution changes.

The study focuses on a controlled empirical question: how do selected training-noise compositions affect classification across different measurement conditions, and do the observed effects depend on the classifier architecture?

The work is deliberately narrower than a claim that noise augmentation is universally beneficial. It compares specific simulated conditions and model configurations within the QFlow 2.0 dataset.

## 2. Research questions

1. How does training on clean, normal-noise, or mixed normal/uniform-noise measurements affect five-class classification?
2. How do the three training strategies perform when evaluated under clean, normal-noise, and uniform-noise conditions?
3. Does mixed-noise training improve uniform-condition performance over normal-only training across RF, XGBoost, and MLP?
4. How do class-wise errors reveal failures that may be obscured by aggregate accuracy or macro-F1?
5. What predictive and computational trade-offs are observed across the evaluated model families?

## 3. Dataset and task

The study uses selected simulated measurements from **QFlow 2.0**. The source collection used in the project contains 1,599 matched source diagrams.

### Source-level partition

| Partition | Source diagrams |
|---|---:|
| Training | 1,119 |
| Validation | 240 |
| Held-out test | 240 |
| **Total** | **1,599** |

All measurement-condition versions associated with a source are kept within the same partition to avoid source-level leakage between training, validation, and test data.

### Classification labels

The five project classes are:

| Project label | State description |
|---|---|
| ND | No dot |
| SD-L | Single dot, left |
| SD-C | Single dot, centre |
| SD-R | Single dot, right |
| DD | Double dot |

The project records map the underlying annotation values 0.0, 0.5, 1.0, 1.5, and 2.0 to these five classes respectively. This mapping should be interpreted as the project's label convention.

### Input features

The pixel-level feature representation uses:

- Sensor intensity.
- Normalised column coordinate.
- Normalised row coordinate.

Physical gate-voltage coordinates are used to align corresponding positions across measurement conditions. Evaluation does not rely on naïve pixel-index matching when grids differ.

### Dataset provenance

- QFlow 2.0 dataset, NIST: [https://doi.org/10.18434/T4/1423788](https://doi.org/10.18434/T4/1423788)
- Related publication: Ziegler et al., *Physical Review Applied* (2022): [https://doi.org/10.1103/PhysRevApplied.17.024069](https://doi.org/10.1103/PhysRevApplied.17.024069)

The raw dataset is not included in this repository. Obtain it from its authoritative source and follow the provider's access and redistribution terms.

## 4. Experimental design

### Training strategies

| Strategy | Training measurements |
|---|---|
| Clean-only | Clean measurements only |
| Normal-only | Normal-noise measurements only |
| Mixed-noise | A combination of normal-noise and uniform-noise measurements |

The three strategies are evaluated under three conditions:

- Clean
- Normal noise
- Uniform noise

This creates a 3 × 3 training-strategy-by-evaluation-condition comparison for each model family.

### Source sampling and evaluation

The source-level split is 1,119 training, 240 validation, and 240 held-out test diagrams. The multi-architecture protocol samples up to 200 matched pixels per class per source for evaluation, yielding 240,000 balanced observations per condition and split (48,000 per class).

The same selected physical positions are used across compared conditions. This paired design helps make condition comparisons more directly comparable.

### Model selection and final fits

The extended experiment evaluates three model families with three training strategies and three algorithmic seeds (42, 123, and 2026), giving 27 final fits. Candidate configurations were selected using an internal source-grouped tuning procedure. The selected settings reported in the manuscript are:

| Model | Selected configuration |
|---|---|
| RF | 100 trees; maximum depth 20; minimum leaf size 5 |
| XGBoost | 100 boosting rounds; depth 4; learning rate 0.1; subsample 0.8 |
| MLP | Hidden layers 64 and 32; ReLU; 20 epochs; learning rate 0.001; batch size 2048 |

The RF, XGBoost, and MLP pipelines do not use identical internal learning choices: the reported RF configuration uses balanced class weighting, while XGBoost and MLP use uniform weighting. Comparisons across architectures should therefore be understood as comparisons of the selected pipelines, not as a perfectly controlled isolation of architecture alone.

## 5. Results

### 5.1 Held-out test macro-F1

The following values are mean macro-F1 percentages across the three seeds, as reported in the final multi-architecture manuscript.

| Model | Training strategy | Clean test | Normal-noise test | Uniform-noise test |
|---|---|---:|---:|---:|
| RF | Clean-only | 95.436 | 40.624 | 41.110 |
| RF | Normal-only | 67.485 | 90.665 | 89.314 |
| RF | Mixed-noise | 67.010 | 90.685 | 89.807 |
| XGBoost | Clean-only | 94.805 | 40.633 | 41.184 |
| XGBoost | Normal-only | 76.641 | 88.736 | 87.653 |
| XGBoost | Mixed-noise | 81.468 | 88.711 | 87.970 |
| MLP | Clean-only | 94.599 | 39.359 | 38.791 |
| MLP | Normal-only | 66.084 | 89.197 | 87.903 |
| MLP | Mixed-noise | 65.564 | 89.171 | 88.429 |

**Interpretation:** Clean-only models achieve high macro-F1 on clean measurements but substantially lower scores on noisy measurements. Noise-trained models perform much better under the two noisy evaluation conditions, with a corresponding clean-condition trade-off. Mixed training does not improve every model/condition combination.

### 5.2 Mixed-noise minus normal-only macro-F1 under uniform evaluation

| Model | Validation difference (pp) | Test difference (pp) | Test 95% paired CI (pp) |
|---|---:|---:|---:|
| RF | +0.566 | +0.493 | [0.358, 0.627] |
| XGBoost | +0.377 | +0.317 | [0.244, 0.390] |
| MLP | +0.574 | +0.526 | [0.404, 0.649] |

Here, **pp means percentage points**, not relative percent. The reported pointwise paired intervals are positive for all three architectures. The differences are modest; statistical separation from zero does not by itself establish practical significance.

### 5.3 Computational measurements

The manuscript reports the following mean measurements across nine fits per architecture:

| Model | Mean fit time (s) | Mean inference time (s) | Throughput (positions/s) | Mean artifact size (MiB) |
|---|---:|---:|---:|---:|
| RF | 595.59 | 3.610 | 74,293 | 342.45076 |
| XGBoost | 55.37 | 2.055 | 119,463 | 0.74899 |
| MLP | 60.41 | 0.122 | 2,809,631 | 0.01349 |

These are recorded CPU-session measurements, not hardware-independent benchmark results. The manuscript reports an equally weighted mixed-strategy test macro-F1 average across the three conditions of 82.50% for RF, 86.05% for XGBoost, and 81.05% for MLP. This average is descriptive and does not represent the prevalence of conditions in a real device deployment.

## 6. Statistical analysis and interpretation

The primary mixed-versus-normal comparison uses paired source-level bootstrap intervals. The source diagram is the resampling unit, and the same source weights are applied to both training strategies in each bootstrap replicate. The manuscript reports 10,000 bootstrap resamples and pointwise 95% percentile intervals.

The intervals are conditional on the fitted models and sampled evaluation pixels. They should not be interpreted as uncertainty across new training runs, independent devices, or experimental populations. The three training seeds provide a separate view of algorithmic variation in the extended multi-architecture experiment.

Class-wise precision, recall, F1, and confusion-matrix analyses are used to identify errors that aggregate metrics may conceal. In particular, the manuscript reports substantial clean-condition SD-C recognition failures for some noise-trained models.

## 7. Limitations

The conclusions must be read within the scope of the available experiments:

- **Simulated data:** The experiments use selected QFlow 2.0 simulated measurements. Experimental-device generalisation has not been demonstrated.
- **Noise-composition confounding:** Mixed training changes both the variety of training measurements and direct exposure to uniform-noise measurements. The design cannot isolate a causal effect of diversity alone.
- **Selected noise settings:** “Normal” and “uniform” refer to the selected simulated configurations used in this project; they should not be treated as universal physical noise mechanisms.
- **Label convention:** Clean annotations are used as a common simulated reference in the primary paired evaluation. They are not experimental ground truth.
- **Architecture comparison:** The selected model pipelines differ in their optimisation and class-weighting details. Results compare the selected pipelines rather than architecture in isolation.
- **Computational measurements:** Timing and throughput values depend on the recorded computing environment and should not be treated as universal hardware comparisons.
- **Bootstrap scope:** Source-level bootstrap intervals condition on fitted models and sampled pixels; they do not quantify all sources of training or deployment uncertainty.

## 8. Repository organisation

```text
QDot_RobustML/
├── README.md
├── .gitignore
├── paper/                    # Approved manuscript and publication material
├── notebooks/                # Reproducible analysis notebooks
├── src/
│   ├── preprocessing/        # Data preparation and alignment
│   ├── models/               # Model implementations
│   ├── evaluation/           # Metrics and statistical evaluation
│   └── visualization/        # Figure-generation scripts
├── configs/                  # Experiment configurations
├── results/
│   ├── figures/              # Verified figures
│   ├── tables/               # Verified result tables
│   └── statistical_analysis/ # Bootstrap and statistical outputs
└── docs/                     # Dataset, protocol, and reproduction notes
```

The folders currently contain documentation guides. The full implementation, notebooks, manuscript, and supporting evidence should be added only after the corresponding files have been checked and approved for public release. A directory scaffold is not itself a runnable reproduction package.

## 9. Reproducibility status

The repository is being prepared as a research communication and reproducibility archive. Before claiming that the study can be reproduced from this repository, the following should be made available and verified:

- Data-access instructions and exact source-file identifiers or hashes, subject to dataset terms.
- Environment specification and dependency versions.
- Data preprocessing and physical-coordinate alignment code.
- Source-level split definitions and sampling seeds.
- Model training and selected hyperparameter configurations.
- Evaluation scripts and metric definitions.
- Statistical analysis code, including bootstrap resampling details.
- Verified result tables, figures, and provenance linking each output to its generating run.

Until these materials are present, the repository should be described as a documented research project rather than a fully executable reproduction package.

## 10. References

1. QFlow 2.0 dataset, National Institute of Standards and Technology (NIST). [https://doi.org/10.18434/T4/1423788](https://doi.org/10.18434/T4/1423788)
2. Ziegler et al., *Physical Review Applied* (2022). [https://doi.org/10.1103/PhysRevApplied.17.024069](https://doi.org/10.1103/PhysRevApplied.17.024069)

Additional references should be copied from the final approved manuscript bibliography so that author names, titles, venues, and identifiers remain exact.

## 11. Citation and authorship

Please cite the final approved manuscript once its publication status and bibliographic details are confirmed. Author names, affiliations, corresponding-author details, acknowledgements, and publication status should match the approved manuscript. This repository does not imply journal or conference acceptance.

---

*Research repository for QDot_RobustML. Results and methodological descriptions are subject to the scope and qualifications stated in the approved research manuscript.*
