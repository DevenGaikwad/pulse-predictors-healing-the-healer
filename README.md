# Pulse Predictors · Healing the Healer

**Third place · A4H at Resonance 2026**  
An archived comparison of classifiers on ECG-derived inputs, followed by a separate sensor and display proof of concept.

![Overview showing an archived classifier experiment and a later track for ECG, optical sensing and bench prototypes](docs/figures/study-and-prototype.svg)

| Project phase | What the evidence shows |
| --- | --- |
| A4H model study | The presentation compared Logistic Regression, Decision Tree, Random Forest and Gaussian Naive Bayes. The archived Logistic Regression ROC plot reports an AUC of **0.83**. |
| Navonmesh 2026 | The related poster and prototype work reached the final round at DES Pune University. |
| Bench exploration | AD8232 ECG acquisition work, plus an optical sensing and display design referencing MAX30102, STM32F103 and SSD1306. |

## Archived model evaluation

The team identified the public [MIT-BIH Arrhythmia Database](https://physionet.org/content/mitdb/1.0.0/) as the data source. The dataset has 48 annotated recordings from 47 subjects at 360 Hz. The presentation records 33 training records and 15 evaluation records. Those are **record counts**. Subject-level separation and the exact preprocessing remain unverified without the original split list and notebook. [Evaluation methods and source notes](docs/methods.md)

[![Original A4H Logistic Regression ROC chart reporting 0.83 AUC for the archived evaluation](docs/figures/logistic-roc.webp)](docs/figures/logistic-roc.webp)

The ROC chart shows how true- and false-positive rates varied across thresholds for the recorded experiment.

[![Original comparison of the four classifiers by accuracy, precision and recall](docs/figures/model-comparison.webp)](docs/figures/model-comparison.webp)

The comparison summarizes the models evaluated in the A4H presentation. The linked figures retain their original axis labels and values.

[![Original A4H Logistic Regression threshold sweep showing the presentation’s reported metrics](docs/figures/logistic-threshold.webp)](docs/figures/logistic-threshold.webp)

The threshold sweep documents how the archived experiment compared classification cutoffs.

| Supporting figure | What to look for |
| --- | --- |
| [Decision Tree depth](docs/figures/tree-depth.webp) | The recorded effect of varying tree depth. |
| [Random Forest estimator count](docs/figures/forest-estimators.webp) | The presentation’s comparison across estimator counts. |
| [Gaussian Naive Bayes baseline](docs/figures/naive-bayes.webp) | The fourth baseline and its archived figure. |

## Later hardware and poster

[![ECG front-end bench setup for the later AD8232 proof of concept](docs/hardware/a4h-ecg-bench.webp)](docs/hardware/a4h-ecg-bench.webp)

**ECG front end.** The bench record shows the later electrical acquisition work.

<a href="docs/hardware/a4h-display-bench.webp"><img src="docs/hardware/a4h-display-bench.webp" width="300" alt="Later student bench work on the optical sensing and display interface"></a>

**Optical sensing and display.** The bench photo accompanies the documented MAX30102, STM32F103 and SSD1306 design context. [Hardware notes](docs/hardware/prototypes.md)

[![Navonmesh finalist poster presenting the study and related hardware work](docs/figures/navonmesh-poster.webp)](docs/figures/navonmesh-poster.webp)

The hardware work followed the archived study. The bench evidence represents student prototype exploration. Clinical performance remains unevaluated.

## Team and project record

Avanti Sathaye (team lead), Deven Gaikwad, Swara Upasani and Viraj Morukonde. Faculty mentor: Dr. Vaishali Kamble.

Team Pulse Predictors placed third at A4H. The issuer’s certificate records Deven Gaikwad as a finalist. The Navonmesh final-round selection was a separate milestone. [Portfolio case and recognition](https://deven-gaikwad.vercel.app/work/ecg-pulse-predictors)

**Reproduction status.** The repository preserves the team’s public presentation evidence, methods and prototype documentation. A verified original notebook link and a fresh end-to-end rerun remain unresolved. [Source figures and reproduction boundary](docs/methods.md#evidence-and-reuse)
