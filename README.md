# Titanic Survival Prediction

Titanic yo'lovchilarining ma'lumotlari asosida, qaysi yo'lovchi omon qolish yoki qolmasligini bashorat qiluvchi machine learning loyihasi.

## Muammo bayoni

Titanic dataset asosida binary classification masalasi yechiladi: yo'lovchining yoshi, jinsi, bilet klassi va boshqa xususiyatlariga qarab, u omon qolganmi yoki yo'qmi bashorat qilinadi.

## Dataset

- **Manba:** [Kaggle — Titanic: Machine Learning from Disaster](https://www.kaggle.com/c/titanic/data)
- **Hajmi:** 891 qator, 12 ustun
- **Maqsad ustun (target):** `Survived` (0 = omon qolmagan, 1 = omon qolgan)
- **Asosiy xususiyatlar:** `Pclass`, `Sex`, `Age`, `SibSp`, `Parch`, `Fare`, `Embarked`

## Yondashuv

1. **Data Cleaning** — `PassengerId`, `Name`, `Ticket`, `Cabin` ustunlari tashlandi; `Age` va `Embarked` dagi bo'sh qiymatlar to'ldirildi.
2. **Encoding** — kategorik ustunlar (`Sex`, `Embarked`) `LabelEncoder` orqali songa aylantirildi.
3. **Train/Test Split** — 80/20 nisbatda, `stratify=y` bilan (class balansini saqlash uchun).
4. **Scaling** — `StandardScaler` orqali xususiyatlar standartlashtirildi.
5. **Model tanlash** — 5 ta model 5-fold cross-validation orqali solishtirildi (accuracy va F1 metrikalari bilan): Logistic Regression, Random Forest, Gradient Boosting, SVM, KNN.
6. **Hyperparameter Tuning** — eng yaxshi 2 model (SVM, Gradient Boosting) `GridSearchCV` orqali optimallashtirildi.
7. **Baholash** — yakuniy model test setda Accuracy, Confusion Matrix, Classification Report, ROC-AUC va Feature Importance orqali baholandi.

## Natijalar

| Model | CV Accuracy (tuned) |
|---|---|
| **Gradient Boosting** | **0.8287** |
| SVM | 0.8202 |

Yakuniy model sifatida **Gradient Boosting (tuned)** tanlandi.

## Qanday ishga tushirish

```bash
git clone https://github.com/YShohzamon/TitanicSurvivalPrediction.git
cd titanic-survival-prediction
pip install -r requirements.txt
jupyter notebook notebooks/titanic.ipynb
```

## Texnologiyalar

Python, pandas, numpy, matplotlib, scikit-learn

## Muallif

Yaqubov Shohzamon — [GitHub](https://github.com/YShohzamon/)