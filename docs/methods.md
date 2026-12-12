# Recorded model evaluation

## Data and split

The project presentation identifies the [MIT-BIH Arrhythmia Database](https://physionet.org/content/mitdb/1.0.0/) from PhysioNet. Its official record describes 48 annotated two-channel excerpts from 47 subjects sampled at 360 Hz. The archived project workflow reports a 33-record training set and a 15-record evaluation set. The archived artifacts establish the record counts and the reported results. Independent subject-level separation, preprocessing parity and end-to-end reproduction depend on the original notebook and split list.

| Evidence | Question it addresses |
| --- | --- |
| [Logistic Regression ROC](figures/logistic-roc.webp) | How did the recorded ranking trade false-positive rate against true-positive rate? |
| [Logistic threshold sweep](figures/logistic-threshold.webp) | How did the reported metrics respond to the decision threshold? |
| [Decision Tree depth](figures/tree-depth.webp) | How did the archival comparison vary by model depth? |
| [Random Forest estimators](figures/forest-estimators.webp) | How did the archival comparison vary by estimator count? |
| [Gaussian Naive Bayes result](figures/naive-bayes.webp) | What did the recorded baseline report? |
| [Four-model comparison](figures/model-comparison.webp) | How were accuracy, precision and recall reported side by side? |

## Evidence and reuse

The six images above are crops from the team’s original A4H presentation, slides 8, 9, 12, 15, 17 and 19 respectively. The archive images retain their original axes and numbers. The recorded AUC describes the archived Logistic Regression evaluation. It is an experiment-specific result.

The public record provides the methods, original evidence figures, dataset citation and recognition timeline. A publicly verified original Colab link and a rerun remain pending. A future reproduction should pin the notebook and dependencies, publish the record list, isolate patient grouping and document any tuning, calibration or uncertainty assessment.

Physical prototypes were developed after the archived classifier experiment. The project evidence does not establish that those prototypes supplied the model’s training or evaluation data. Review [the hardware record](hardware/prototypes.md) for the bench scope.
