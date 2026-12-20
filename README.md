# Fire Alarm Smoke Detection from IoT Sensor Data

Final project for **ITGN 430 Artificial Intelligence** (University of Dubai, Spring 2025–2026). The notebook trains and compares three classifiers that decide, from IoT environmental sensor readings, whether a fire alarm should trigger. Because a missed fire is the costliest error, **recall** on the fire class is treated as the priority metric.

## Data

`smoke_detection_iot.csv` (included): 62,630 sensor readings, 15 columns, no missing values. 71.5% of readings are labelled *Fire Alarm*, 28.5% *No Alarm*.

Features used (5): **Temperature, Humidity, TVOC, eCO2, Raw H2**.

## Method

- 70/30 stratified train/test split (`random_state=42`)
- `StandardScaler` fitted on the training set only, to avoid data leakage
- Models: K-Nearest Neighbors (k=5), Gaussian Naïve Bayes, Decision Tree
- 5-fold cross-validation and learning curves on the training set
- Best model saved with its scaler (`joblib`) and reloaded to predict a new reading

## Results (test set, 18,789 readings)

| Model | Test accuracy | 5-fold CV mean |
|---|---|---|
| **Decision Tree** | **99.89%** | **99.88% ± 0.04%** |
| KNN (k=5) | 99.57% | 99.56% ± 0.04% |
| Naïve Bayes | 75.95% | 75.50% ± 0.29% |

Decision Tree on the fire class: recall 99.96%, precision 99.89%, F1 99.92% (6 missed fires out of 13,427; 15 false alarms).

**Caveat:** readings are about one second apart and the split is random, so near-identical neighbouring readings can appear in both training and test sets. A time-based split would give a more conservative estimate.

## How to run

```bash
git clone https://github.com/Worku-Chemeda/smoke-detection.git
cd smoke-detection
pip install pandas numpy scikit-learn matplotlib seaborn joblib
jupyter notebook smoke_detection.ipynb
```
