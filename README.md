# Graduate Admission Prediction

Estimates the chance of admission to graduate study from test scores, ratings and grades.

## How it works

- Data: `Data/Admission_Predict.csv` (400 applicants)
- Inputs: GRE, TOEFL, university rating, SOP, LOR, CGPA, research
- Model: linear regression, saved as `linear_regression_model.pkl`

## Result

Mean absolute error of about 0.05 (on a 0 to 1 scale) on a held-out 20% split.

## Run it

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook "Graduate Admission.ipynb"
```
