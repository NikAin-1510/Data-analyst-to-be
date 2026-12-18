# 🩺 Diabetes Risk Prediction with Machine Learning

Predicting whether a patient has diabetes, and estimating her glucose level, from routine health check-up measurements, using **Logistic Regression, Decision Tree and K-Nearest Neighbours**.

> Group project for the Artificial Intelligence course at **Telkom University, Bandung** (exchange programme, Sept 2024 – Jan 2025), later **revisited and corrected** to fix data leakage and other issues in the original submission.

![Python](https://img.shields.io/badge/Python-3-blue) ![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange) ![pandas](https://img.shields.io/badge/pandas-data-150458)

---

## 📌 Overview

| Question | Type | Models | Result |
|---|---|---|---|
| Does this patient have diabetes? | Classification | Logistic Regression, Decision Tree, KNN | **79% accuracy, 69% recall** (Decision Tree) |
| What is her glucose level? | Regression | KNN Regressor, Decision Tree Regressor | **R² ≈ 0.20**: glucose is hard to predict from the other measurements |

**In simple terms:** the model looks at a woman's check-up results and estimates how likely she is to have diabetes. **High blood sugar and high BMI** are the strongest warning signs.

---

## 📊 Dataset

[Pima Indians Diabetes Dataset](https://www.kaggle.com/datasets/shantanudhakadd/diabetes-dataset-for-beginners/data) from the National Institute of Diabetes and Digestive and Kidney Diseases: **768 female patients** of Pima Indian heritage, aged 21 and over.

| Feature | Meaning |
|---|---|
| Pregnancies | Number of times pregnant |
| Glucose | Plasma glucose 2 hours after an oral glucose test (mg/dL) |
| BloodPressure | Diastolic blood pressure (mm Hg) |
| SkinThickness | Triceps skin-fold thickness (mm) |
| Insulin | 2-hour serum insulin (µU/mL) |
| BMI | Body mass index (kg/m²) |
| DiabetesPedigreeFunction | Family-history score for diabetes |
| Age | Age (years) |
| **Outcome** | **Target:** 1 = diabetes, 0 = no diabetes (65% / 35% split) |

---

## ⚙️ Method

1. **Data cleaning:** zeros in Glucose, BloodPressure, SkinThickness, Insulin and BMI are impossible values, so they are treated as missing and filled with the training-set median.
2. **Pre-processing:** median imputation and `StandardScaler` inside a scikit-learn `Pipeline`, so no information leaks from the test set.
3. **Split:** 80% training and 20% testing (stratified for classification).
4. **Tuning:** 3–7 parameter settings per model, compared with **5-fold cross-validation**.
5. **Evaluation:**
   - Classification: Accuracy, Precision, **Recall**, F1 and ROC-AUC.
   - Regression: MAE, RMSE and R².

---

## 📈 Results

### Classification (test set, 154 patients)
| Model | Best setting | Accuracy | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | C = 10 | 0.708 | 0.500 | 0.545 | **0.813** |
| **Decision Tree** | max_depth = 4 | **0.786** | **0.685** | **0.692** | 0.789 |
| KNN | k = 15 | 0.740 | 0.556 | 0.600 | 0.807 |

- **Decision Tree** performed best on the test set and caught about **7 in 10 diabetic patients**.
- **Logistic Regression** was the most stable in cross-validation and showed no overfitting.
- **Recall** is prioritised because missing a diabetic patient is worse than a false alarm.

### What a typical patient looks like (median)
| | No diabetes | Diabetes |
|---|---|---|
| Glucose | 107 | **140** |
| BMI | 30.1 | **34.3** |
| Age | 27 | **36** |
| Pregnancies | 2 | **4** |

### Regression (predicting glucose)
| Model | MAE (mg/dL) | R² |
|---|---|---|
| KNN Regressor (k = 31) | 21.0 | 0.199 |
| Decision Tree Regressor (depth 2) | 20.4 | 0.237 |
| Baseline (always predict the mean) | 24.4 | 0.000 |

---

## 🔧 What was corrected from the original version

| Issue in the original | Fix |
|---|---|
| **Data leakage:** Glucose was used as an input to predict Glucose, giving a misleading R² of 0.96 | Removed Glucose and Outcome from the regression inputs. The honest R² is about 0.20 |
| Impossible zero values treated as real measurements | Treated as missing and filled with the median |
| Feature scaling described but never applied | Added `StandardScaler` in a pipeline |
| Only one parameter setting per model | Multiple settings, tuned with 5-fold cross-validation |
| Conclusion did not match the results | Rewritten from the actual numbers |

---

## 📁 Files

| File | Description |
|---|---|
| `Diabetes_Risk_Prediction.ipynb` | ✅ **Final corrected version** (start here) |
| `Assessment_CLO_3_Diabetes.ipynb` | Original group submission, kept for comparison |
| `diabetes.csv` | Dataset |

---

## ▶️ How to run

1. Open `Diabetes_Risk_Prediction.ipynb` in **Google Colab** or Jupyter.
2. Upload or keep `diabetes.csv` in the same folder.
3. Run all cells. If you need to install the libraries first:

   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn
   ```

---

## 💡 Key lessons

- Results that look too good usually are, so **check for data leakage**.
- A zero in medical data can mean "not measured", so **check for hidden missing values**.
- **Tune with cross-validation** and use the test set only once.
- **Pick the metric that fits the problem:** in medical screening, recall matters more than accuracy.

---

## 👥 Team

Group 5, IF-46-INT, Telkom University:
- Nik Ain Adawiyah Alwai
- Ameera Alesha Saidatulnissa Ali Shukor
- Rabab Fawaz Saleh Al Ali

