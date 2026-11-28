# Change Point Detection in Data Streams: Conformal Testing Martingales vs Classical Tests

Online detection of distribution changes in data streams. This project compares a **Conformal Testing Martingale (CTM)**, built from scratch, against sliding-window **Mann–Whitney–Wilcoxon** and **Kolmogorov–Smirnov** detectors, on synthetic streams with known change points and on real traffic data from the Numenta Anomaly Benchmark.

This project is based on my dissertation. The written report is included as a PDF.

## Methods
- **Conformal Testing Martingale:**
  - online nonconformity scores (absolute deviation from the running median of the current segment)
  - smoothed conformal p-values
  - a mixture of power betting functions
  - a CUSUM-style alarm rule that resets after each detection
- **Mann–Whitney–Wilcoxon:** a sliding-window rank test for a shift in location
- **Kolmogorov–Smirnov:** a sliding-window test for any change in distribution
- **Evaluation:** detection rate, false alarms and detection delay on 20 synthetic streams, each with a mean shift and a variance shift; alarms on the NAB traffic streams compared against NAB's labelled anomaly windows; and a sweep of the CTM alarm threshold

## Results: synthetic benchmark (20 streams, 1,500 points each)

| Detector | Mean shifts detected | Variance shifts detected | Mean delay (mean shift) | Mean delay (variance shift) | False alarms per stream |
|---|---|---|---|---|---|
| **CTM (conformal martingale)** | **100%** | **100%** | **11.0** | **4.2** | **0.4** |
| Kolmogorov–Smirnov | 100% | 30% | 28.6 | 47.8 | 0.4 |
| Mann–Whitney–Wilcoxon | 100% | 5% | 24.0 | 134.0 | 0.7 |

**Key finding:** all three detectors catch a shift in the mean. Only the conformal martingale reliably catches a change in **variance**, and it is also the fastest. Mann–Whitney–Wilcoxon, a test of location, almost never notices a pure change in spread.

## Results: CTM threshold sweep

| Threshold C | Changes detected | Mean delay | False alarms per stream |
|---|---|---|---|
| 10 | 92.5% | 9.4 | 6.1 |
| 30 | 97.5% | 9.0 | 2.0 |
| **100** | **100%** | **7.6** | **0.4** |
| 300 | 100% | 10.7 | 0.2 |
| 1000 | 100% | 13.2 | 0.0 |

## Results: NAB traffic data

| Stream | CTM alarms | Mann–Whitney–Wilcoxon alarms | Kolmogorov–Smirnov alarms |
|---|---|---|---|
| TravelTime_387 (2,500 points) | 19 | 34 | 36 |
| TravelTime_451 (2,162 points) | 5 | 23 | 28 |

CTM was much more conservative, and its alarms clustered in bursty periods of repeated spikes. The window tests fired every few days. Single isolated spikes mostly did not trigger CTM, which is the expected behaviour for a change detector as opposed to a point-anomaly detector. NAB's labelled anomaly windows were not loaded in this run, so precision on the real data is not yet scored.

## Data
[Numenta Anomaly Benchmark](https://github.com/numenta/NAB):
- `data/realTraffic/TravelTime_387.csv`
- `data/realTraffic/TravelTime_451.csv`
- `labels/combined_windows.json`, which holds the labelled anomaly windows (optional, used for scoring)

The data files are not included in this repo.

## How to run
1. Download the three files above from the NAB GitHub repository.
2. Upload them to Kaggle (as a private dataset) or to Google Colab. The notebook finds them automatically.
3. Run all cells. Everything runs on a CPU in under a minute.

```bash
pip install -r requirements.txt
jupyter notebook change_point_detection.ipynb
```

## Tech stack
Python, NumPy, pandas, SciPy, Matplotlib

## References
- Lavin, A. and Ahmad, S. (2015). *Evaluating Real-Time Anomaly Detection Algorithms – the Numenta Anomaly Benchmark.* 14th IEEE International Conference on Machine Learning and Applications (ICMLA), pp. 38–44. Source of the dataset.
- Volkhonskiy, D., Burnaev, E., Nouretdinov, I., Gammerman, A. and Vovk, V. (2017). *Inductive Conformal Martingales for Change-Point Detection.* Proceedings of the Sixth Workshop on Conformal and Probabilistic Prediction and Applications (COPA), PMLR 60:132–153.
- Vovk, V., Petej, I., Nouretdinov, I., Ahlberg, E., Carlsson, L. and Gammerman, A. (2021). *Retrain or not retrain: Conformal test martingales for change-point detection.* arXiv:2102.10439. Source of the CUSUM-style alarm rule used here.
- Wang, Z. and Wang, W. (2020). *Concept drift detection based on Kolmogorov–Smirnov test.* Artificial Intelligence in China, pp. 273–280. Springer.
