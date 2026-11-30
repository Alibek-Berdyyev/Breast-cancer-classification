# Breast Tumor Classification with Machine Learning

A learning project on computer-aided diagnosis: classifying breast tumors as **benign** or **malignant** from measurements of cell nuclei.

Author: Alibek Berdyyev

## Goal

To learn the full workflow of a medical machine-learning project (data exploration, training, honest evaluation) and to understand why, in diagnostics, finding every cancer matters more than overall accuracy.

## Data

[Breast Cancer Wisconsin (Diagnostic)](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic) dataset, loaded through scikit-learn.

- 569 patients: 212 malignant, 357 benign
- 30 numeric measurements per patient (size, texture and shape of cell nuclei, taken from digitized biopsy images)
- Original source: Street, Wolberg and Mangasarian (1993)

## Methods

- 75% / 25% train-test split (stratified)
- Logistic regression (with feature scaling)
- Random forest (200 trees)
- Metrics: accuracy, **recall for the malignant class** (how many cancers were found), precision, confusion matrix

## Results (test set: 143 patients, 53 malignant)

| Model | Accuracy | Malignant recall | Malignant cases found |
|---|---|---|---|
| Logistic regression | 98.6% | 98.1% | 52 of 53 (1 missed, 1 false alarm) |
| Random forest | 95.8% | 92.5% | about 49 of 53 (about 4 missed) |

![Mean radius of nuclei](fig1_radius.png)
![Confusion matrix](fig2_confusion.png)
![Feature importance](fig3_importance.png)

The most important features for the random forest describe the size and irregular shape of the nuclei (`worst perimeter`, `worst area`, `worst concave points`), which is consistent with what pathologists look for. Perimeter, area and radius are strongly correlated, so their importance is shared between them.

Cross-validation (5 folds) gave a mean malignant recall of 0.944 for logistic regression and 0.934 for the random forest, with a standard deviation of about 0.05. Both models performed worst on the same fold (recall 0.86), which suggests that difficulty depends on the cases rather than on the model.

Error analysis: logistic regression made two errors on the test set, one false alarm and one missed cancer. Both patients had measurements close to the average of the dataset rather than extreme values, which is the region where benign and malignant nuclei overlap. With only two errors, this is an observation, not a conclusion.

## Why recall matters

A false alarm leads to extra tests and stress, while a missed cancer sends the patient home believing they are healthy while the tumor keeps growing. That is why recall for the malignant class is the key metric here.

## Limitations

- All samples come from one hospital and one laboratory, so the model may perform worse with other equipment or patient groups.
- The dataset is small (569 patients, 143 in the test set). With 53 malignant cases in the test set, a difference of three cases is small, so I cannot say with confidence that one model is better.
- The measurements were already taken from biopsy samples, so this is classification of known samples, not early detection.
- The model has not been clinically validated. It is a learning project only and must not be used for real diagnosis.

## Next steps

- Cross-validation to measure how much results depend on the split
- Analysis of the misclassified cases
- An image-based project with an open breast ultrasound dataset and transfer learning

## How to run

Open `breast_cancer_project.ipynb` in [Google Colab](https://colab.research.google.com) (File → Upload notebook) and run the cells in order. Requires Python with scikit-learn, pandas and matplotlib (all pre-installed in Colab).
