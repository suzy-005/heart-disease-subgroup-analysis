# Heart disease prediction: who does the model work worse for?

## Question
Can simple models predict heart disease, and does performance differ
between men and women, and between age groups?

## Data
UCI Cleveland Heart Disease dataset: 303 patients, 13 features.
68% men (206), 32% women (97). Only 25 women have heart disease.

## Methods
- Python (pandas, scikit-learn), run in Google Colab
- Missing values (6 in total) filled with the median
- Models: logistic regression and random forest
- Five-fold stratified cross-validation
- Metrics: accuracy, AUC, sensitivity, reported overall and by sex and age

## Results
| Group | n | With disease | Accuracy | Sensitivity | AUC |
|---|---|---|---|---|---|
| Overall | 303 | 139 | 0.832 | 0.799 | 0.908 |
| Men | 206 | 114 | 0.806 | 0.816 | 0.889 |
| Women | 97 | 25 | 0.887 | 0.720 | 0.909 |
| Under 55 | 143 | 44 | 0.846 | 0.773 | 0.927 |
| 55 and over | 160 | 95 | 0.819 | 0.811 | 0.881 |

(Logistic regression shown.)

## Key findings
- Both models performed similarly (AUC about 0.91), so the simpler,
  more explainable model was enough.
- Sensitivity was lower for women (72% vs 82%), but AUC was similar,
  so the model ranked women's risk well and the gap may come from
  the decision threshold.
- With only 25 affected women, this gap is uncertain.
- Accuracy looks better for women only because most are healthy.

## Limitations
- Small, single-hospital, decades-old dataset
- Small subgroups, so wide uncertainty
- No external validation, and the threshold was not tuned
- Sex recorded as binary

## What I learned / next steps
This was my first applied machine learning project. I learned that overall
scores can hide differences between groups: accuracy looked better for women,
but only because most of them were healthy, and sensitivity told a different
story. I also learned how small subgroups (25 affected women) limit what
conclusions I can draw, and that a simple, explainable model can match a more
complex one. Next, I would test a lower decision threshold to see whether
women's sensitivity improves, and repeat this analysis on a child health
dataset, which is closer to the problem that motivated me to study this field.

