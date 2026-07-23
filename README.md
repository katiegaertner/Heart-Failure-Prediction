# Heart Failure Prediction

Predicts the likelihood of death due to heart failure by running logistical regression model on clinical data. Cardiovascular diseases are the leading cause of death globally, claiming an estimated 17.9 million lives each year. Early detection through predictive modeling can support timely medical intervention.

## Dataset

- **Source**: https://raw.githubusercontent.com/tkarim45/Beginner-Data-Science-Projects/refs/heads/main/Heart%20Failure%20Prediction/heart_failure_clinical_records_dataset.csv.xls
- **Features**: `age`, `anaemia`, `creatinine_phosphokinase`, `diabetes`, `ejection_fraction`, `high_blood_pressure`, `platelets`, `serum_creatinine`, `serum_sodium`, `sex`, `smoking`, `time`
- **Label**: `DEATH_EVENT` (binary classification)

## Tech Stack

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- scikit-learn (Logistic Regression)

## Results

The Logistic Regression model achieves 84% accuracy on the test set, evaluated with a confusion matrix and classification report.

## How to Run

1. Clone the repository or download the project folder.
2. Install required libraries:
3. Open `heart_failure_predictor.ipynb` in Google Colab and run all cells.
