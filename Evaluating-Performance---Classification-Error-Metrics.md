- is the data class balanced?
- should we focus on False Positives vs. False Negatives? precision/recall trade off e.g. in disease diagnosis better go in direction with False Positives to decrease False Negatives so we correctly classify as many cases of disease as possible

- Recall
  - ability of model to find all relevant cases within dataset
  - `= n_true_positives / (n_true_positives + n_false_negatives)`
- Precision
  - ability of classification model to identify only relevant data points
  - `= n_true_positives / (n_true_positives + n_false_positives)`
  - expresses the proportion of data points model says was relevant actually were relevant
- F1-Score
  - often trade-off between Recall and Precision, so this combines them
  - the harmonic mean of precision and recall
  - `= 2 * (precision * recall) / (precision + recall)`
  - better than a simple average because it punishes extreme values
  - a classifier with precision=1.0 and recall=0.0 has simple average=0.5 but F1=0
- Confusion Matrix
![](https://www.unite.ai/wp-content/uploads/2019/12/Preventive_Medicine-e1576294312614.png)