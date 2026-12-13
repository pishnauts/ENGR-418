# ENGR 418: Predicting Wine Quality and Price with Linear Regression
 
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pishnauts/ENGR-418/blob/main/418_Project.ipynb)
  
Full numbers, figures, and discussion are in the separate results document: **[LINK]** 😄
 
---
 
## Main Idea

Our team is a huge fan of wine 🍷. That being said, a wine's rating, taste score and its characteristics ( region, terroir etc... ) all have to do on a wine's true quality and price. This led our team to ask the questions:

1. If a person blind-tastes a wine, how well does their rating predict the wine's **true quality**? Does it matter whether the taster is a **novice** or an **expert**?
2. Can a wine's **price** be explained by market features (region prestige, region terroir, scarcity)?
3. How do models predicting different things, quality points versus dollars, compare fairly?
 
To answer these questions, our team built simple linear regression and binary classification models using over 40,000 wine samples. Additionally, this project validates our models through different performance criteria, as well as including an interactive wine predictor at the very end of our code.
 
## Repository Contents
 
| File | Description |
| --- | --- |
| `418_Project.ipynb` | Code behind our project. Also includes interactive wine prediction tool and results |
| `Results.md` | Figures, metrics, and discussion. Link can be found above |
| `wine_price_vs_blind_quality.csv` | Dataset used to train Linear Regression models for Wine Quality & Price Predictions |
 

 
## Dataset Outline
 
40,000 rows and 19 columns. Since our dataset was artificially generated, we do not have any missing values, removing the need for
data preprocessing & filtering. 
 
| Group | Columns |
| --- | --- |
| Identifiers | `wine_id`, `region`, `grape` |
| Market features | `price`, `region_prestige`, `region_terroir`, `scarcity` |
| Production features | `vintage_quality`, `winemaking_score`, `oak_months`, `residual_sugar`, `alcohol` |
| Quality and ratings | `true_quality`, `blind_rating_expert`, `blind_rating_novice`, `blind_rating`, `sighted_rating` |
| Flags | `overpriced`, `value_wine` |
 
## Our Tests:  
 
All models use an **80/20 train/test split** for training and validation. 

| # | Test | Features → Target | Type |
| --- | --- | --- | --- |
| 1 | Novice blind rating vs. true quality | `blind_rating_novice` → `true_quality` | Simple linear regression |
| 2 | Expert blind rating vs. true quality | `blind_rating_expert` → `true_quality` | Simple linear regression |
| 3 | Market features vs. price | `region_prestige`, `region_terroir`, `scarcity` → `price` | Multivariate linear regression |
| 4 | Binary (High vs. Standard quality) evaluation | Expert model's predictions, thresholded at a true quality of 80 | Confusion matrix and classification report |

Keep in mind test #4 is an altered format of test #2 - where we our true wine quality prediction from a blind expert rating was passed through a 
threshold of 80.
 
**Validation.** The three regression models are compared using:
- Test R² and 5-fold cross-validated R²
- Test MSE
- Test RMSE
- **Scaled RMSE** (RMSE ÷ standard deviation of the target), which lets us compare the quality models (points) and the price model (dollars) on one scale. We will explain in our results why we chose to do this. 
 
**Interactive tool.** The last section of the notebook has `ipywidgets` sliders. You pick a taster level and a rating to get a predicted true quality, or set region prestige, terroir, and scarcity to get a predicted price.

---
 
## How to Run
 
### Google Colab
1. Click the **Open in Colab** badge at the top.
2. Upload `wine_price_vs_blind_quality.csv` to the session files.
3. Choose **Runtime → Run all**.
 
### Locally
```bash
git clone https://github.com/pishnauts/ENGR-418.git
cd ENGR-418
 
pip install pandas numpy matplotlib seaborn scikit-learn ipywidgets jupyter
 
# place wine_price_vs_blind_quality.csv in this folder, then:
jupyter notebook 418_Project.ipynb
```
 
Run the cells in order, since later steps reuse the trained models. The interactive tool needs a live Jupyter or Colab session and won't respond in a static GitHub preview.
 
## Requirements
- Python 3
- `pandas`, `numpy`, `matplotlib`, `seaborn`
- `scikit-learn`
- `ipywidgets`
 
## Made By:

Mateo Bravo, 30379671

Lina Naleto, 26359976

Nuri Ertan, 70522016

 
