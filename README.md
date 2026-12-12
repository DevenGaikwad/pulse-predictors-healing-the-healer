# Pulse Predictors · Healing the Healer

**Third place · A4H at Resonance 2026**  
A team project comparing models on ECG-derived inputs, followed by a later hardware proof of concept for exploring ECG and optical pulse acquisition.

![Archived ROC curve from the team’s Logistic Regression presentation](docs/figures/logistic-roc.webp)

## Project history

| Evidence | Outcome |
| --- | --- |
| A4H · Resonance 2026 | Team Pulse Predictors placed third. The issuer document records Deven Gaikwad as a finalist. |
| Navonmesh 2026 · DES Pune University | The team’s related poster and prototype work reached the final round. |
| Hardware proof of concept | AD8232 ECG-front-end work and a MAX30102 optical-sensing design. STM32F103 and an SSD1306 display appear in the optical design documentation. |

## Recorded evaluation

The team’s presentation describes an ECG classification experiment using the public MIT-BIH Arrhythmia Database. It compares Logistic Regression, Decision Tree, Random Forest and Gaussian Naive Bayes. The archived Logistic Regression ROC figure labels an AUC of **0.83** for the recorded split and workflow.

![Archived accuracy, precision and recall comparison of the four classifiers](docs/figures/model-comparison.webp)

- [Model evaluation notes](docs/methods.md) explain the recorded split, measures and reproducibility boundary.
- [Hardware development](docs/hardware/prototypes.md) follows the two sensing paths and shows the corresponding bench photos.
- [Navonmesh poster](docs/figures/navonmesh-poster.webp) records the research and hardware goals as presented.
- [Portfolio project and recognition](https://deven-gaikwad.vercel.app/work/ecg-pulse-predictors)

## Team

Avanti Sathaye (team lead), Deven Gaikwad, Swara Upasani and Viraj Morukonde. Faculty mentor: Dr. Vaishali Kamble.

This educational project records an archived experiment and student prototype. Its results establish no diagnostic or clinical performance.
