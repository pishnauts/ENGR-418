# ENGR 418: Predicting Wine Quality and Price with Linear Regression

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pishnauts/ENGR-418/blob/main/418_Project.ipynb)

Course project for **ENGR 418: Applied Machine Learning for Engineers** (UBC Okanagan). The project uses linear regression to study how well wine ratings and market features predict a wine's *true quality* and its *price*.

## Project Objective

Wine pricing and wine ratings don't always agree. This project uses a dataset of 40,000 wines to answer three questions:

1. **How well can a blind rating predict a wine's true quality?** We compare novice tasters against expert tasters.
2. **Can a wine's price be explained by market features alone?** The features are region prestige, region terroir, and scarcity.
3. **How do these models compare, given that they predict targets on different scales** (quality points vs. dollars)?

The notebook ends with an interactive tool so you can try the trained models yourself.

## Repository Contents

| File | Description |
| --- | --- |
| `418_Project.ipynb` | The full project: data loading, exploration, model training, validation, and the interactive predictor |
| `README.md` | This file |

> **Dataset:** the notebook reads `wine_price_vs_blind_quality.csv`, which is **not stored in this repository**. Put the CSV in the same folder as the notebook (or upload it to your Colab session) before running.

## Dataset

The CSV has 40,000 rows and 19 columns (after dropping empty trailing `Unnamed` columns). It has no missing values.

| Group | Columns |
| --- | --- |
| Identifiers | `wine_id`, `region`, `grape` |
| Market features | `price`, `region_prestige`, `region_terroir`, `scarcity` |
| Production features | `vintage_quality`, `winemaking_score`, `oak_months`, `residual_sugar`, `alcohol` |
| Quality and ratings | `true_quality`, `blind_rating_expert`, `blind_rating_novice`, `blind_rating`, `sighted_rating` |
| Flags | `overpriced`, `value_wine` |

## What the Code Does

The notebook runs top to bottom in seven steps.

### Step 1: Data Loading and Inspection
Loads the CSV with `pandas`, drops the empty `Unnamed` columns, and prints the shape, column types, and first five rows.

### Step 2: Correlation Analysis
Computes a correlation matrix for `price`, `blind_rating`, and `sighted_rating`. It then plots a correlation heatmap of every numeric column. The correlations guide the choice of features and targets:
- `true_quality` is the target for the rating-based models.
- The expert blind rating correlates most strongly with true quality.
- Region prestige, region terroir, and scarcity are the candidate predictors for price.

### Step 3: Novice Blind Rating vs. True Quality
Simple linear regression with `blind_rating_novice` as the single feature and `true_quality` as the target. The data is split 80/20 into train and test sets (`random_state=42`). The model reports test MSE and R², and plots actual vs. predicted values.

### Step 4: Expert Blind Rating vs. True Quality
The same setup as Step 3, using `blind_rating_expert` as the feature and the same train/test split, so the two models compare directly.

### Step 5: Market Features vs. Price
Multivariate linear regression predicting `price` from `region_prestige`, `region_terroir`, and `scarcity`, using the same split. Predictions are plotted against each feature.

### Step 6: Validation and Model Comparison
The three models are validated and compared in several ways:
- **6.0:** 5-fold cross-validated R² for each model, plus a summary table and an R² bar chart.
- **6.1:** Test MSE bar chart.
- **6.2:** Test RMSE and **scaled RMSE** (RMSE divided by the standard deviation of the target). The scaled version puts the quality models (about 70 to 100 points) and the price model (dollars) on one comparable scale.
- **6.5:** Confusion matrix and classification report for the expert model. Wines with true quality of 80 or above are labelled *High Quality*, and the regression outputs are thresholded at the same cut-off.

### Step 7: Interactive Wine Predictor
An `ipywidgets` interface with two tools:
- **Quality Predictor:** choose a taster level (Novice or Expert) and a rating score from 70 to 100. The matching model returns the predicted true quality.
- **Market Price Predictor:** set sliders for Region Prestige (3 to 9), Region Terroir (5 to 8), and Scarcity (0 to 10). The price model returns the predicted price in USD.

## Getting Started

### Option 1: Google Colab
1. Click the **Open in Colab** badge at the top of this README.
2. Upload `wine_price_vs_blind_quality.csv` to the Colab session files.
3. Choose **Runtime → Run all**.

### Option 2: Run Locally
```bash
git clone https://github.com/pishnauts/ENGR-418.git
cd ENGR-418

pip install pandas numpy matplotlib seaborn scikit-learn ipywidgets jupyter

# place wine_price_vs_blind_quality.csv in this folder, then:
jupyter notebook 418_Project.ipynb
```

### Requirements
- Python 3
- `pandas`, `numpy`, `matplotlib`, `seaborn`
- `scikit-learn`
- `ipywidgets` (for the interactive tool in Step 7)

## Usage Notes
- Run the cells in order. Later steps use the models (`model3`, `model4`, `model5`) and variables trained in earlier steps, including the interactive tool in Step 7.
- The interactive tool only works in a live Jupyter or Colab session. It will not respond on a static GitHub preview of the notebook.

## Key Findings

| Model | Test R² | Test RMSE | Scaled RMSE |
| --- | --- | --- | --- |
| Novice blind rating → true quality | 0.42 | 3.74 pts | 0.76 |
| Expert blind rating → true quality | 0.81 | 2.17 pts | 0.44 |
| Market features → price | 0.29 | $26.03 | 0.85 |

- Expert ratings predict true quality much better than novice ratings. The expert model is the strongest of the three.
- Region prestige, region terroir, and scarcity explain only part of price variation, so other factors affect price.
- The expert model classifies High vs. Standard quality (threshold 80) with about 86% accuracy on the test set.

Full results, figures, and discussion are in the separate results document.

## Author

[pishnauts](https://github.com/pishnauts)
