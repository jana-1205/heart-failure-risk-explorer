# Heart Failure Risk Explorer

**How much can you trust a risk prediction for one patient?**

An interactive survival model for heart failure, built for students learning how clinical risk models work. Enter a
patient's routine measurements and it shows their predicted 6-month risk of death, how uncertain that number is, what
happened to similar real patients, and a tested verdict on whether the prediction deserves trust.

**[Open the live app](https://jana-1205.github.io/heart-failure-risk-explorer/)** · [Research notebook](notebooks/Heart_Failure_Risk_Explorer.ipynb)

![Heart Failure Risk Explorer app](images/app.png)

> For learning only. This is not a medical device; never use it for decisions about real patients.

## Why

About 64 million people live with heart failure worldwide, and roughly half die within five years of diagnosis.
Risk models can help doctors decide who needs closer care, but a single number like "27%" hides how unsure the model
is. This project makes that uncertainty visible, and tests whether the warnings about it actually work.

## What the app does

- **Predicts** the 6-month risk of death from 11 routine measurements (age, ejection fraction, serum creatinine,
  sodium and more), with the full predicted survival curve.
- **Shows a likely range** for every prediction, from 200 bootstrap refits of the model.
- **Gives a trust verdict**: *Fairly reliable*, *Use with caution* or *Don't rely on this*, with the reasons.
- **Shows similar patients**: what happened to the 20 most similar patients in the data, with censoring handled by Kaplan–Meier.
- **What-if mode**: change a value and compare the new survival curve with the original.
- **Explains** each prediction: how much every measurement multiplies the risk, plus a plain-language summary.
- **Checks input**: blocks impossible values and warns when a patient is outside the training data.
- **Guided exercises** ("Try this") for students.

## Key findings

| Finding | Result |
|---|---|
| **Follow-up leakage** | Classifiers given follow-up time score an impossible AUC of 0.99–1.00, because they read the answer from it. Without it: 0.70–0.75. |
| **Survival model** | Cox proportional hazards model, cross-validated C-index **0.71**. Two values alone (ejection fraction + creatinine) reach 0.69, confirming [Chicco & Jurman (2020)](https://doi.org/10.1186/s12911-020-1023-5). |
| **Strongest risk factors** | Serum creatinine ×1.92 per doubling, high blood pressure ×1.64, anaemia ×1.57, age ×1.51 per 10 years; higher ejection fraction is protective (×0.82 per +5 points). |
| **Uncertainty** | A typical 95% likely range is about 30 percentage points wide. |
| **Trust verdict** | The first version **failed** its test on unseen patients. Wide ranges and unusual patients do signal worse predictions; disagreement with similar patients does not. The revised verdict uses only the two signs that work, and is provisional until tested on new data. |

![Hazard ratios](images/hazard_ratios.png)

![Survival by early-warning tier](images/risk_tiers.png)

![Testing the first trust verdict](images/trust_test.png)

*The first trust verdict on unseen patients: predictions it called "fairly reliable" were not more accurate than the
rest, which led to the revised two-sign verdict.*

## How the trust verdict was tested

Every patient got a prediction and a verdict from models that never saw them (5-fold cross-validation, with the model,
bootstrap refits, similar-patient pool and all thresholds rebuilt inside each training fold). On the 193 patients whose
6-month outcome is known, prediction error was measured with the Brier score. The result was reported whether or not
it supported the idea, and the revised rule is labelled as chosen after the test.

## Project structure

```
docs/index.html                         the app (single file, also served by GitHub Pages)
notebooks/Heart_Failure_Risk_Explorer.ipynb   the full analysis, with all outputs and charts
model/ews_model.json                    exported model the app uses
data/heart_failure_clinical_records_dataset.csv   the dataset
images/                                 screenshots and charts for this README
```

## Run it yourself

- **App:** open `docs/index.html` in any browser. No install needed.
- **Notebook:** open it in [Google Colab](https://colab.research.google.com/) or Jupyter and run all cells.
  It needs `pandas`, `scikit-learn`, `matplotlib`, `seaborn` and `lifelines` (installed automatically if missing).

## Data

[Heart failure clinical records](https://archive.ics.uci.edu/dataset/519/heart+failure+clinical+records), UCI Machine
Learning Repository (CC BY 4.0): 299 patients with heart failure, collected in 2015, follow-up 4–285 days, 96 deaths.
Originally published by Ahmad et al. (2017) and re-analysed by Chicco & Jurman (2020).

## Limitations

- Only 299 patients from a single study. The model has not been validated on patients from other hospitals.
- The revised trust verdict was chosen after seeing its test results, so it needs confirming on new data.
- The ejection-fraction effect is probably not constant over follow-up (mild proportional-hazards violation).

## Built with

Python, pandas, scikit-learn, lifelines, matplotlib, and plain HTML/JavaScript for the app.

## Licence

Code and notebook: [MIT](LICENSE). The dataset in `data/` keeps its own licence (CC BY 4.0, UCI Machine Learning Repository).
