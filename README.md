# ENGR 418: Predicting Wine Quality and Price with Linear Regression
 
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pishnauts/ENGR-418/blob/main/418_Project.ipynb)
 
Course project for **ENGR 418: Applied Machine Learning for Engineers** (UBC Okanagan).
 
Full numbers, figures, and discussion are in the separate results document: **[RESULTS LINK HERE]**
 
---
 
## The Idea
 
A wine's price, its rating, and its actual quality are three different things. A wine can be expensive without being good, and a rating can change depending on who is tasting and whether they know the label. This project uses a dataset of **40,000 wines** to ask:
 
1. If a person blind-tastes a wine, how well does their rating predict the wine's **true quality**? Does it matter whether the taster is a **novice** or an **expert**?
2. Can a wine's **price** be explained by market features (region prestige, region terroir, scarcity)?
3. How do models predicting different things, quality points versus dollars, compare fairly?
 
To answer these, we built simple linear regression models, validated them several ways, and added an interactive tool to try the models.
 
## Repository Contents
 
| File | Description |
| --- | --- |
| `418_Project.ipynb` | The full project: data loading, correlation analysis, models, validation, and the interactive predictor |
| `README.md` | This file: project idea, tests, and the main problem we ran into |
| Results document | Figures, metrics, and discussion (linked above) |
 
> **Dataset:** the notebook reads `wine_price_vs_blind_quality.csv`, which is **not stored in this repository**. Put it in the same folder as the notebook (or upload it to your Colab session) before running.
 
## Dataset
 
40,000 rows and 19 columns, with no missing values.
 
| Group | Columns |
| --- | --- |
| Identifiers | `wine_id`, `region`, `grape` |
| Market features | `price`, `region_prestige`, `region_terroir`, `scarcity` |
| Production features | `vintage_quality`, `winemaking_score`, `oak_months`, `residual_sugar`, `alcohol` |
| Quality and ratings | `true_quality`, `blind_rating_expert`, `blind_rating_novice`, `blind_rating`, `sighted_rating` |
| Flags | `overpriced`, `value_wine` |
 
## The Tests We Ran
 
All models use an **80/20 train/test split** (`random_state=42`), so every model is tested on the same held-out wines.
 
| # | Test | Features → Target | Type |
| --- | --- | --- | --- |
| 1 | Novice blind rating vs. true quality | `blind_rating_novice` → `true_quality` | Simple linear regression |
| 2 | Expert blind rating vs. true quality | `blind_rating_expert` → `true_quality` | Simple linear regression |
| 3 | Market features vs. price | `region_prestige`, `region_terroir`, `scarcity` → `price` | Multivariate linear regression |
| 4 | Binary (High vs. Standard quality) evaluation | Expert model's predictions, thresholded at a true quality of 80 | Confusion matrix and classification report |
 
**Validation.** The three regression models are compared using:
- Test R² and 5-fold cross-validated R²
- Test MSE
- Test RMSE
- **Scaled RMSE** (RMSE ÷ standard deviation of the target), which lets us compare the quality models (points) and the price model (dollars) on one scale
 
**Interactive tool.** The last section of the notebook has `ipywidgets` sliders. You pick a taster level and a rating to get a predicted true quality, or set region prestige, terroir, and scarcity to get a predicted price.
 
## The Biggest Problem We Found: The Correlation Heatmap
 
Our correlation heatmap turned out to be much less informative than we hoped.
 
**[INSERT IMAGE: `fig1_correlation_heatmap.png`, the full correlation heatmap from Step 2]**
 
The strongest correlations in the dataset are between the **rating variables** (blind, sighted, novice, expert) and **true quality**. This makes sense but isn't very useful: a rating is just a person's opinion of how good the wine is, so of course it tracks true quality. It doesn't tell us anything about *what makes* a wine good.
 
Several other things limited the analysis:
 
- **The ratings are circular.** Predicting true quality from a rating is predicting a quantity from a noisy measurement of itself. A high R² for the expert model is expected and isn't a discovery.
- **Weak links elsewhere.** `price` correlates only moderately (about 0.42 to 0.44) with each market feature, and only about 0.15 with true quality. `alcohol`, `residual_sugar`, and `oak_months` have little to no correlation with price.
- **Overlapping features.** `region_prestige` and `region_terroir` are correlated at about 0.95, so they carry nearly the same information in the price model.
- **Two features we did not use.** `vintage_quality` (about 0.60) and `winemaking_score` (about 0.52) correlate moderately with true quality, and they are not circular like the ratings. We did not include them as features in our models.
 
Because of this, we built the models around the relationships the heatmap did show, which are rating → quality and market features → price. We also kept the interpretation of the results modest.
 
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
 
## Author
[pishnauts](https://github.com/pishnauts)
 
