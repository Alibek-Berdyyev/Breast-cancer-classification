# Breast-cancer-classification.
1. Logistic regression performed best on the test set: it found 52 of 53 malignant tumors (recall 98.1%) and had 1 false alarm. The random forest found about 49 of 53 (recall 92.5%) and gave about 2 false alarms. With only 53 malignant cases in the test set, a difference of three cases is small, so I cannot say with confidence that one model is better. Cross-validation is the next step.

2. A missed cancer is worse than a false alarm. A false alarm leads to extra tests and stress, while a missed cancer sends the patient home believing they are healthy while the tumor keeps growing. That is why recall for the malignant class is the key metric.

3. Limitations: all samples come from one hospital and one laboratory, so the model may perform worse with other equipment or patient groups. The dataset is small (569 patients, 143 in the test set). The measurements were already taken from biopsy samples, so this is classification of known samples, not early detection. The model has not been clinically validated and is a learning project only.
