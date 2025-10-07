# Supervised Learning: Linear & Logistic Regression

This project demonstrates two fundamental supervised learning techniques using Python and scikit-learn:

1. **Linear Regression** for predicting house prices based on features.
2. **Logistic Regression** for predicting student pass/fail outcomes based on study hours.

---

## Project Structure

- `house_prices_prediction_using_linear_regression.ipynb`  
  Predicts house prices using linear regression.
- `student_learning_based_result_using_logistic_regression.ipynb`  
  Predicts student results (pass/fail) using logistic regression.
- `dataset/house_data.csv`  
  Sample dataset for house price prediction.

---

## Requirements

- Python 3.x
- pandas
- numpy
- scikit-learn

Install dependencies (if needed):

```bash
pip install pandas numpy scikit-learn
```

---

## How to Run

1. **Open the Jupyter Notebooks**

   - Use Jupyter Notebook, JupyterLab, or VS Code with the Jupyter extension.

2. **Run Each Cell Sequentially**
   - For each notebook, run the cells from top to bottom.

### For House Price Prediction

- Open `house_prices_prediction_using_linear_regression.ipynb`.
- The notebook will:
  - Load and preprocess the house data.
  - Train a linear regression model.
  - Predict house prices and evaluate model performance (Mean Squared Error, R² Score).
  - Predict price for a custom house input.

### For Student Result Prediction

- Open `student_learning_based_result_using_logistic_regression.ipynb`.
- The notebook will:
  - Set up a simple dataset (hours studied vs. pass/fail).
  - Train a logistic regression model.
  - Predict and evaluate results (Accuracy, Confusion Matrix).
  - Predict pass/fail for a custom input of study hours.

---

## Outcomes

### House Price Prediction

- **Model**: Linear Regression
- **Input Features**: Size, Bedrooms, Age, Neighborhood
- **Output**: Predicted house price
- **Evaluation**: Mean Squared Error (MSE), R² Score
- **Custom Prediction**: Enter your own house features to get a price estimate.

### Student Result Prediction

- **Model**: Logistic Regression
- **Input Feature**: Hours Studied
- **Output**: Pass (1) or Fail (0)
- **Evaluation**: Accuracy, Confusion Matrix
- **Custom Prediction**: Enter hours studied to predict pass/fail.

---

## Notes

- The datasets are small and for demonstration purposes only.
- You can modify the data or code to experiment with different scenarios.

---

**Author:** learnwithkrysha
