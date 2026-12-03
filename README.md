# House Price Prediction with Linear Regression

This is my second machine learning mini-project in my journey into machine learning. I built a regression model using Linear Regression to predict median house values for California districts based on housing and demographic features.

## Dataset

The dataset contains 20,640 records, eight input features and one target column: `MedianHouseValue`. Each row represents a district, so the model predicts district-level median house values, not the price of an individual home.

## Workflow

- Load the CSV dataset with pandas.
- Separate the input features and target value.
- Split the data into training (80%) and testing (20%) sets.
- Train a Linear Regression model.
- Evaluate predictions using MAE, RMSE and R-squared.

## Results

The model was evaluated on the held-out test set.

| Metric | Result | What it shows |
| --- | ---: | --- |
| MAE | $51,136.72 | Average absolute prediction error |
| RMSE | $70,132.42 | Prediction error, with larger errors weighted more |
| R-squared | 0.6247 | Share of house-value variation explained by the model |

The plot compares actual house values with the model's predictions. Points closer to the dashed red line indicate more accurate predictions.

![Actual vs. predicted house values](images/actual-vs-predicted.png)

## Technologies

- Python
- pandas
- NumPy
- scikit-learn
- Matplotlib
- Jupyter Notebook

## Getting Started

Install the dependencies:

```bash
pip install pandas numpy scikit-learn matplotlib notebook
```

Keep `california_housing.csv` in the same directory as the notebook. Open `house_price_prediction.ipynb` in Jupyter and run the cells from top to bottom.

## Author

Emin Taşdelen
