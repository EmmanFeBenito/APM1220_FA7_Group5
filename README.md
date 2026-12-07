# APM1220_FA7_<Surname>

**Course:** APM1220 | **Author:** Fe Benito, Emmanuel; Santiago, Owen | **Assessment:** Formative Assessment 7

## Description

This assessment predicts whether a bank client subscribes to a term deposit (`y = yes`) before the marketing call is made. It covers:

- Data exploration and preparation
- Binary logistic regression, with odds ratios, Wald and likelihood-ratio tests
- Model diagnostics (residuals, leverage, Cook's distance)
- Classification performance on a held-out test set
- A CART classification tree, compared with logistic regression
- A short discussion of neural networks

The first 70% of the chronologically ordered observations are used for training and the last 30% for testing. `duration` is excluded because it is only known after the call (information leakage). The predictors are `age`, `job`, `education`, `contact` and `campaign`.

## Dataset

UCI Bank Marketing dataset, file `bank-additional-full.csv` (41,188 contacts, 20 predictors).

- Source: https://archive.ics.uci.edu/dataset/222/bank+marketing
- Moro, S., Rita, P., & Cortez, P. (2014). *Bank Marketing* [Data set]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306

The CSV is included in `data/`. If it is missing, download the dataset from the link above, extract `bank-additional-full.csv` and place it in `data/`.

## How to reproduce

1. Install Python 3.9 or later and the required packages (scikit-learn 1.2 or later is needed):

   ```
   pip install numpy pandas scipy matplotlib seaborn scikit-learn jupyter nbconvert
   ```

2. Make sure `data/bank-additional-full.csv` exists (see Dataset).
3. Open the notebook and choose **Restart and Run All**:

   ```
   jupyter notebook APM1220_FA7_<Surname>.ipynb
   ```

All results are reproducible: the random seed is fixed (`SEED = 42`), and the notebook saves its figures to `figures/` automatically.
