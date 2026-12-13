# Results: Predicting Wine Quality and Price with Linear Regression
   
---
 
## 1. Summary of Results
 
| Model | Test MSE | Test RMSE | Test R² | Mean CV R² (5-fold) | Scaled RMSE |
| --- | --- | --- | --- | --- | --- |
| Novice blind rating → true quality | 13.98 | 3.74 pts | 0.423 | 0.424 | 0.756 |
| Expert blind rating → true quality | 4.72 | 2.17 pts | 0.805 | 0.806 | 0.439 |
| Market features → price | 677.63 | $26.03 | 0.285 | 0.291 | 0.850 |

According to the results above, we can deduct some conclusions.

- For linear regression models, blind expert ratings predicts a wine's true quality most accurately. This makes sense due to expert sommelier's having
  significantly more experience than novice wine testers.
- The **price model is the weakest**, with the highest scaled error. This could be due to the fact that our dataset is missing some parameters that more accurately determine a wine's market value. 
- Test R² and cross-validated R² are almost identical for every model. This suggests the results are stable and are not caused by a lucky train/test split. I.E. our linear regression models are performing as best as thru can.
 
---
 
## 2. Correlation Analysis
 
### 2.1 Price vs. ratings
 
| | price | blind_rating | sighted_rating |
| --- | --- | --- | --- |
| **price** | 1.000 | 0.035 | 0.432 |
| **blind_rating** | 0.035 | 1.000 | 0.842 |
| **sighted_rating** | 0.432 | 0.842 | 1.000 |
 
Blind ratings are pretty much uncorrelated with price, but sighted ratings correlate with price at 0.432. Knowing the wine appears to change the rating, which is the main reason blind ratings were used for true quality of prediction of our models.
 
### 2.2 Full heatmap

<img width="1289" height="990" alt="image" src="https://github.com/user-attachments/assets/cbc9a31c-9b86-45b5-9425-1f8d6aabccac" />

 
Some notes:

- Our best correlations are all closely related to different forms of wine tastings. More specifically, our strongest correlation come from predicting a wine's true quality with the experienced wine tasting. Because a rating is a person's opinion of the wine's quality, this relationship is expected.
  
- price correlates about 0.44, 0.42, and 0.42 with `region_prestige`, `region_terroir`, and scarcity. This is why we chose these features as the inputs for our price prediction model.
   
---
 
## 3. Quality Models
 
### 3.1 Novice blind rating vs. true quality
 
<img width="789" height="490" alt="image" src="https://github.com/user-attachments/assets/effad4f3-a68d-4e51-a76b-ddd68be8d762" />

- Test MSE: **13.98**
- Test R²: **0.423**
- Test RMSE: **3.74 quality points**
 
As seen above, the scatter (1- R^2) Value of this prediction is quite large. This makes sense due to the fact that beginner sommelier's are less experienced at knowing a wine's true quality. 

### 3.2 Expert blind rating vs. true quality
 
<img width="790" height="490" alt="image" src="https://github.com/user-attachments/assets/a0d67132-dfc3-48f6-b407-fefae453685a" />
 
- Test MSE: **4.72**
- Test R²: **0.805**
- Test RMSE: **2.17 quality points**

Expert ratings are significantly more closely aligned with our prediction. Similar to our previous model, this makes complete sense due to the fact that expert sommelier's have more experience in determining a wine's true quality. 

---
 
## 4. Price Model
 
### 4.1 Market features vs. price
 
<img width="1790" height="515" alt="image" src="https://github.com/user-attachments/assets/85e48c1b-5947-4b00-b75a-f90db6987fbd" />

- Test MSE: **677.63**
- Test R²: **0.285**
- Test RMSE: **$26.03**
 
Region prestige, region terroir, and scarcity together explain only about 29% of the variation in price. In our opinion, any sort of price predictor needs significantly more features to have a high accuracy. Due to macroeconomics being such a hard to predict field, other features such as a wine's brand, ageing years, tax, bottle, profile, and so so many other features would be needed to make this a more accurate prediction. 
 

---
 
## 5. Model Comparison

### 5.1 R²
 
<img width="989" height="490" alt="image" src="https://github.com/user-attachments/assets/98440b6c-8cb2-45e7-91f5-9e3e1e864609" />
 
Expert (0.805) is far ahead of novice (0.423), and the price model (0.285) is the weakest. 
 
### 5.2 Test MSE
 
<img width="992" height="490" alt="image" src="https://github.com/user-attachments/assets/e46df0fb-d1eb-4fd4-833a-3071f2399b25" />
 
The price model has a much larger MSE (677.63) than either quality model, but this is because it is measured in dollars squared while the quality models are in points squared. We resolve this issue down below by creating a Scaled RMSE to accurately show the difference in our inaccuracies for our three models. 
 
### 5.3 RMSE and scaled RMSE
 
<img width="1790" height="590" alt="image" src="https://github.com/user-attachments/assets/0e341d46-8ff4-4276-a599-f497e2f3a011" />
 
| Model | Test RMSE | Scaled RMSE (RMSE ÷ target SD) |
| --- | --- | --- |
| Novice blind rating → true quality | 3.74 pts | 0.756 |
| Expert blind rating → true quality | 2.17 pts | 0.439 |
| Market features → price | $26.03 | 0.850 |

Scaled RMSE lets us analyze a model's error as a fraction of the natural spread of its target. Similar to standard Deviation in probability. now with our scaled RMSE Values, we are able to construct a much more precise estimation of our mode's errors in comparison to each other. 
 
---
 
## 6. Binary Evaluation of the Expert Model

Additionally, our team wanted to test out our second model as a means to classify high quality and low quality wines. Our team did this by setting categorizing wines that have a true quality of 80 or above as high quality. The rest are defined as standard quality. We then used a confusino matrix to evaluate our model's performance. 
 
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

- We see here that our model is better at identifying high quality wines when compared to standard quality wines. That being said, our model's errors are fairly evenly balanced with f1 of 0.9 for high quality wines and f1 of 0.8 for standard quality wines. 
 
