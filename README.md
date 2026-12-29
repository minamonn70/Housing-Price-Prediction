# Housing Price Prediction

This project explores a housing dataset and compares regression models for predicting house prices. The analysis is contained in `house_price_prediction.ipynb`.

## Dataset

The notebook uses `housing_price_dataset.csv`, a 50,000-row dataset with the following columns:

| Column | Description |
|---|---|
| `SquareFeet` | House size in square feet |
| `Bedrooms` | Number of bedrooms |
| `Bathrooms` | Number of bathrooms |
| `Neighborhood` | Neighborhood category: Rural, Suburb, or Urban |
| `YearBuilt` | Year the house was built |
| `Price` | House price, the prediction target |

## Workflow

The notebook performs the following steps:

1. Loads and inspects the dataset.
2. Runs exploratory data analysis and visualizes relationships in the data.
3. Splits the data into training and test sets.
4. Prepares features and standardizes numeric inputs.
5. Trains and compares XGBoost, LightGBM, and CatBoost regression models.
6. Evaluates models with cross-validation and metrics including R-squared and median absolute error.
7. Generates predictions for the test data.

## Requirements

- Anaconda or Miniconda
- Windows, since `environment.yml` contains the exported Windows Conda environment
- Jupyter Notebook or JupyterLab

The environment file includes Python 3.11 and packages used by the notebook, including pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Plotly, XGBoost, LightGBM, CatBoost, Optuna, Jupyter, and missingno.

## Setup and Run

From a terminal in the project directory:

```powershell
conda env create -f environment.yml
conda activate housing_price_prediction
```

Start JupyterLab:

```powershell
jupyter lab
```

Open `house_price_prediction.ipynb`, keep the repository directory as the working directory, and use **Run All** to execute the notebook. The notebook reads `housing_price_dataset.csv` by relative path.

Alternative setup with Jupyter:

```powershell
conda env create -f environment.yml
conda activate housing_price_prediction
jupyter notebook
```

## Project Files

- `house_price_prediction.ipynb` - main analysis and model training notebook
- `housing_price_dataset.csv` - housing data used for training and evaluation
- `environment.yml` - exported Conda environment
- `catboost_info/` - generated CatBoost training logs

Do not commit Jupyter checkpoint directories. They are excluded in `.gitignore`.
