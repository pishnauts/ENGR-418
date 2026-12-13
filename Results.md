# Results: Predicting Wine Quality and Price with Linear Regression
 
ENGR 418: Applied Machine Learning for Engineers (UBC Okanagan)
 
Dataset: 40,000 wines, 19 columns. All models use an 80/20 train/test split (`random_state=42`), giving 32,000 training wines and 8,000 test wines.
 
---
 
## 1. Summary of Results
 
| Model | Test MSE | Test RMSE | Test R² | Mean CV R² (5-fold) | Scaled RMSE |
| --- | --- | --- | --- | --- | --- |
| Novice blind rating → true quality | 13.98 | 3.74 pts | 0.423 | 0.424 | 0.756 |
| Expert blind rating → true quality | 4.72 | 2.17 pts | 0.805 | 0.806 | 0.439 |
| Market features → price | 677.63 | $26.03 | 0.285 | 0.291 | 0.850 |
 
- The **expert model is the best** of the three on every metric.
- The **price model is the weakest**, with the highest scaled error.
- Test R² and cross-validated R² are almost identical for every model. This suggests the results are stable and are not caused by a lucky train/test split.
 
---
 
## 2. Correlation Analysis
 
### 2.1 Price vs. ratings
 
| | price | blind_rating | sighted_rating |
| --- | --- | --- | --- |
| **price** | 1.000 | 0.035 | 0.432 |
| **blind_rating** | 0.035 | 1.000 | 0.842 |
| **sighted_rating** | 0.432 | 0.842 | 1.000 |
 
Blind ratings are essentially uncorrelated with price (0.035), but sighted ratings, where the taster knows what they are drinking, correlate with price at 0.432. Knowing the wine appears to change the rating, which is the main reason blind ratings were used for the models.
 
### 2.2 Full heatmap

<img width="1289" height="990" alt="image" src="https://github.com/user-attachments/assets/cbc9a31c-9b86-45b5-9425-1f8d6aabccac" />

 
What the heatmap shows:
 
- The strongest correlations are among the rating variables and `true_quality`. For example, `true_quality` correlates 0.90 with the expert blind rating, 0.88 with the overall blind rating, 0.81 with the sighted rating, and 0.65 with the novice blind rating.
- Because a rating is a person's opinion of the wine's quality, this relationship is expected. It limits what these models can tell us.
- `price` correlates about 0.44, 0.42, and 0.42 with `region_prestige`, `region_terroir`, and `scarcity`. These are the strongest correlations with price in the dataset.
- `region_prestige` and `region_terroir` correlate at 0.95 with each other, so they overlap heavily.
- `alcohol`, `residual_sugar`, and `oak_months` show little to no correlation with price.
- `vintage_quality` (0.60) and `winemaking_score` (0.52) correlate moderately with `true_quality`. They were not used as model features.
 
---
 
## 3. Quality Models
 
### 3.1 Novice blind rating vs. true quality
 
<img width="789" height="490" alt="image" src="https://github.com/user-attachments/assets/effad4f3-a68d-4e51-a76b-ddd68be8d762" />

- Test MSE: **13.98**
- Test R²: **0.423**
- Test RMSE: **3.74 quality points**
 
A novice's blind rating explains a bit over 40% of the variation in true quality. The scatter is wide, so a novice rating is an unreliable predictor of how good a wine really is.
 
### 3.2 Expert blind rating vs. true quality
 
<img width="790" height="490" alt="image" src="https://github.com/user-attachments/assets/a0d67132-dfc3-48f6-b407-fefae453685a" />
 
- Test MSE: **4.72**
- Test R²: **0.805**
- Test RMSE: **2.17 quality points**
 
Expert ratings explain about 80% of the variation in true quality, with the error cut by more than a third compared to the novice model (RMSE of 2.17 vs. 3.74). Experts are noticeably better at judging a wine's real quality.
 
---
 
## 4. Price Model
 
### 4.1 Market features vs. price
 
<img width="1790" height="515" alt="image" src="https://github.com/user-attachments/assets/85e48c1b-5947-4b00-b75a-f90db6987fbd" />

- Test MSE: **677.63**
- Test R²: **0.285**
- Test RMSE: **$26.03**
 
Region prestige, region terroir, and scarcity together explain only about 29% of the variation in price.
 
Things visible in the figure:
 
- Actual prices (blue) spread widely at every value of each feature, with a long tail of expensive wines up to about $450. The predictions (red) stay in a much narrower band.
- Region prestige and region terroir take only a few discrete values, while scarcity is continuous, so each panel is a 2D view of a 4-variable relationship (three features plus price).
- At low scarcity the model predicts prices slightly below $0, which can't happen for real wines. This is a limitation of a straight-line fit on right-skewed price data.
- Prestige and terroir overlap heavily (0.95 correlation), so adding both gives the model little extra information over using one.
 
---
 
## 5. Model Comparison
 
### 5.1 R²
 
<img width="989" height="490" alt="image" src="https://github.com/user-attachments/assets/98440b6c-8cb2-45e7-91f5-9e3e1e864609" />
 
Expert (0.805) is far ahead of novice (0.423), and the price model (0.285) is the weakest.
 
### 5.2 Test MSE
 
<img width="992" height="490" alt="image" src="https://github.com/user-attachments/assets/e46df0fb-d1eb-4fd4-833a-3071f2399b25" />
 
The price model has a much larger MSE (677.63) than either quality model, but this is because it is measured in dollars squared while the quality models are in points squared. MSE can't be compared directly across targets with different units, so we compare the models using scaled RMSE.
 
### 5.3 RMSE and scaled RMSE
 
<img width="1790" height="590" alt="image" src="https://github.com/user-attachments/assets/0e341d46-8ff4-4276-a599-f497e2f3a011" />
 
| Model | Test RMSE | Scaled RMSE (RMSE ÷ target SD) |
| --- | --- | --- |
| Novice blind rating → true quality | 3.74 pts | 0.756 |
| Expert blind rating → true quality | 2.17 pts | 0.439 |
| Market features → price | $26.03 | 0.850 |
 
Scaled RMSE expresses each model's error as a fraction of the natural spread of its target, so lower is better and the models can be compared on one scale. The expert model's typical error is about 44% of the spread in true quality. The price model's error is about 85% of the spread in price, the worst relative performance of the three.
 
---
 
## 6. Binary Evaluation of the Expert Model
 
To test the expert model another way, we labeled wines with a true quality of **80 or above** as *High Quality* and the rest as *Standard Quality*. We then applied the same cut-off to the model's predicted values and compared the labels.
 
<img width="576" height="490" alt="image" src="https://github.com/user-attachments/assets/ce8683c4-5918-4347-9a52-a156e132181f" />
 
| | Predicted Standard | Predicted High |
| --- | --- | --- |
| **Actual Standard** | 2,176 | 583 |
| **Actual High** | 508 | 4,733 |
 
| Class | Precision | Recall | F1-score | Support |
| --- | --- | --- | --- | --- |
| Standard Quality | 0.81 | 0.79 | 0.80 | 2,759 |
| High Quality | 0.89 | 0.90 | 0.90 | 5,241 |
| **Accuracy** | | | **0.86** | 8,000 |
 
- The model correctly classifies about **86%** of the 8,000 test wines.
- About 65.5% of the test wines are High Quality (5,241 of 8,000), so always guessing "High" would score about 65.5%. The model clearly does better than that baseline.
- The model is slightly better at identifying High Quality wines (F1 of 0.90) than Standard ones (F1 of 0.80). Errors are fairly balanced: 583 Standard wines were labeled High and 508 High wines were labeled Standard.
 
---
 
## 7. Interactive Predictor
 
<img width="1193" height="207" alt="image" src="https://github.com/user-attachments/assets/f5d7dc4a-f2f9-4ef0-bd8b-cda66a1ecd4a" />

The notebook's interactive tool lets a user:
 
- Select **Novice** or **Expert** and slide a rating from 70 to 100 to get a predicted true quality.
- Set **Region Prestige** (3 to 9), **Region Terroir** (5 to 8), and **Scarcity** (0 to 10) to get a predicted price in USD.
 
---
 
## 8. Discussion
 
**What worked.** The rating models give clear, consistent results: experts predict true quality much better than novices, and this holds both on the held-out test set and across 5-fold cross-validation. The binary evaluation backs it up, with about 86% accuracy.
 
**The main limitation.** Our correlation heatmap showed that the strongest relationships in the data are between the rating variables and true quality. Since a rating is a person's opinion of the wine's quality, this relationship is expected and says little about what actually makes a wine good. The high R² of the expert model should be read as "experts are accurate judges", and not as the discovery of a new predictor.
 
**The price model.** Region prestige, region terroir, and scarcity explain only part of price. The figure shows a wide spread of actual prices at each feature value, a long tail of expensive wines, and predictions below $0 at low scarcity, which suggests a straight line is a poor fit for this target. Prestige and terroir also overlap heavily (0.95 correlation).
 
**Unused features.** `vintage_quality` and `winemaking_score` correlate moderately with true quality (about 0.60 and 0.52) and are not circular like the ratings. They were not used in our models.
 
**Conclusion.** Expert blind ratings are a reliable predictor of a wine's true quality, novice ratings are not, and market features alone only partly explain price.
 
