# Do Heart Disease Models Transfer to a New Hospital?

Most projects on the UCI Heart Disease data mix all patients together, split them at random and report one accuracy. A real model would face a hospital it has never seen. This project tests whether the random split makes models look better than they would be there.

**Result:** not measurably, on this data. Holding out a whole hospital lowered average balanced accuracy by 0.005 to 0.032, which is within the variation between random splits (0.039 to 0.060). The bigger issue is that hospitals differ: every model does much better at Cleveland and Hungary than at VA Long Beach.

![Performance by hospital](figs/fig2_gap.png)

## Method

- **Data:** 920 patients from Cleveland, Hungary, Switzerland and VA Long Beach. Disease rates run from 36% (Hungary) to 94% (Switzerland).
- **Models:** logistic regression, RBF SVM, random forest and gradient boosting, on 10 features. `ca`, `thal` and `slope` were dropped because they are mostly missing outside Cleveland.
- **Random split:** 70/10/20, repeated over 20 seeds.
- **Leave one hospital out (LOHO):** train on three hospitals, test on the fourth.
- **Attempted fix:** standardize numeric features within each hospital, to remove differences in scale between sites.
- **Metric:** balanced accuracy averaged over hospitals, where 0.5 is chance. Always predicting "disease" would score an F1 of 0.97 at Switzerland, so F1 is misleading here.

Imputation, scaling and encoding are fitted on training data only.

## Results

| Model | Accuracy, random split | Balanced acc., random split | Balanced acc., LOHO | LOHO + site standardization |
|---|---|---|---|---|
| Logistic regression | 0.788 ± 0.025 | 0.735 ± 0.041 | 0.729 | 0.731 |
| SVM (RBF) | 0.768 ± 0.022 | 0.723 ± 0.039 | 0.691 | 0.708 |
| Random forest | 0.795 ± 0.023 | 0.731 ± 0.039 | 0.714 | 0.710 |
| Gradient boosting | 0.788 ± 0.027 | 0.709 ± 0.060 | 0.704 | 0.661 |

± is the standard deviation over 20 random splits. Balanced accuracy is averaged over the four hospitals.

- **The hospital matters more than the split.** Under LOHO, models score 0.70 to 0.81 at Cleveland and Hungary, but 0.62 to 0.67 at VA.
- **Site standardization did not help.** It changed the average by -0.043 to +0.017 depending on the model, less than the variation between splits.
- **No model clearly wins.** The differences in accuracy are about one standard deviation.

![Disease rate and missing values by hospital](figs/fig1_data.png)

## Limits

- Four hospitals is a small sample, so a real gap could go undetected.
- The Switzerland scores are unreliable. Only 8 of its 123 patients have no disease.
- Model settings were chosen once, on a split containing patients from all four hospitals. The held-out hospital therefore had a small influence on the settings, which may make the LOHO scores slightly optimistic. Some test patients in the 20 random splits also overlap that validation set.
- Site standardization uses the held-out hospital's own averages (never its labels), so it assumes a batch of patients from the new hospital is available.
- This is a study of evaluation methods, not a diagnostic tool.

## Run it

Needs Python 3.12. Takes about a minute and downloads the data from UCI on the first run.

```
pip install -r requirements.txt
jupyter notebook heart_disease.ipynb
```

Tables are written to `results/` and figures to `figs/`.

## Data

Janosi, Steinbrunn, Pfisterer and Detrano (1989), [Heart Disease](https://doi.org/10.24432/C52P4X), UCI Machine Learning Repository. The four-hospital comparison follows Detrano et al. (1989), *American Journal of Cardiology* 64:304-310.

Originally a term project for CSC 5825 at Wayne State University.
