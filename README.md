# 🎓 Student Score Prediction using Random Forest Regressor

This project predicts a student's performance (final score) based on their academic and personal attributes using a **Random Forest Regressor** model.

---

## 🚀 Project Overview
The goal of this project is to build a regression model that can accurately predict a student's overall score using features such as math, reading, writing scores, gender, parental education level, and test preparation course completion.

---

## 🧩 Model Details
- **Algorithm Used:** Random Forest Regressor  
- **Train-Test Split:** 70/30  
- **Hyperparameters:**  
  - `n_estimators = 100`  
  - `max_depth = 8`

---

## 📊 Evaluation Metrics
Two key regression metrics were used to evaluate the model:

- **R² Score**: Measures how well the model explains variance in the target variable.  
- **Mean Squared Error (MSE)**: Measures the average squared difference between predicted and actual values.

---

## 🧪 Model Performance

| Metric | Train Score | Test Score |
|:--------|:-------------:|:------------:|
| **R² Score** | 0.9995 | 0.9235 |
| **MSE** | 0.1085 | 15.54 |

✅ **Conclusion:**  
The model achieved a high R² score of **0.92** on the test set, indicating strong predictive capability without significant overfitting.

---

## 🛠️ Tech Stack
- **Language:** Python  
- **Libraries:** Pandas, Scikit-learn, 

---

## 📚 Future Improvements
- Perform hyperparameter tuning (GridSearchCV / RandomizedSearchCV)
- Experiment with other models such as XGBoost and Gradient Boosting
- Add feature importance visualization

---

## ✨ Author
**Muhammad Rohan Sohail**  
📍 Electrical Engineering Student @ UET Lahore  
📧 Passionate about Machine Learning, Data Science & AI
