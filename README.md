# YuvaIntern Machine Learning Internship

**Author:** Anuj R Tiwari  
**GitHub Profile:** [@anujtiwari1427](https://github.com/anujtiwari1427)  
**Domain:** Machine Learning & Data Science  

---

## Project Overview
This repository contains the complete 4-week end-to-end Machine Learning internship project built on the **Titanic Passenger Dataset** using **Python, Pandas, Matplotlib, Seaborn, and Scikit-Learn** in Google Colab.

---

## Repository Structure

| Week | Module | Notebook File | Summary |
| :--- | :--- | :--- | :--- |
| **Week 1** | Explore a Dataset | [`Week1_Explore_a_Dataset_Anuj_Tiwari.ipynb`](./Week1_Explore_a_Dataset_Anuj_Tiwari.ipynb) | Supervised vs. Unsupervised ML overview, Pandas dataset inspection (`shape`, `dtypes`, missing values, `describe()`), and 4 EDA charts. |
| **Week 2** | Prepare the Data | [`Week2_Prepare_the_Data_Anuj_Tiwari.ipynb`](./Week2_Prepare_the_Data_Anuj_Tiwari.ipynb) | Missing value imputation, one-hot encoding, `StandardScaler` feature scaling, 80/20 train-test split, and top 5 feature selection. |
| **Week 3** | Train Two Models | [`Week3_Train_Two_Models_Anuj_Tiwari.ipynb`](./Week3_Train_Two_Models_Anuj_Tiwari.ipynb) | Trained and compared **Logistic Regression** vs. **Random Forest Classifier** using Accuracy, Precision, Recall, F1-Score, and Confusion Matrices. |
| **Week 4** | Improve and Present | [`Week4_Improve_and_Present_Anuj_Tiwari.ipynb`](./Week4_Improve_and_Present_Anuj_Tiwari.ipynb) | Feature engineering (`FamilySize`, `IsAlone`), `GridSearchCV` hyperparameter tuning, Feature Importance plot, and non-technical executive summary. |

---

## Key Results Summary
* **Dataset:** 891 passenger records; missing values handled in `Age` (median), `Embarked` (mode), and `Cabin` (dropped due to 77.1% missingness).
* **Baseline Comparison (Week 3):** Random Forest Classifier outperformed Logistic Regression on unseen test data (81.56% vs. 80.45% test accuracy).
* **Final Optimization (Week 4):** Adding engineered family features and tuning tree depth/splits via `GridSearchCV` reduced overfitting and boosted unseen test accuracy to **~83.8%**.
* **Top Predictive Features:** `Sex`, `Pclass`, `Fare`, `Age`, and `FamilySize`.

---

## Run in Google Colab
Click any notebook file above in GitHub or open directly via Google Colab:
* [Open Week 1 in Colab](https://colab.research.google.com/github/anujtiwari1427/YuvaIntern-ML/blob/main/Week1_Explore_a_Dataset_Anuj_Tiwari.ipynb)
* [Open Week 2 in Colab](https://colab.research.google.com/github/anujtiwari1427/YuvaIntern-ML/blob/main/Week2_Prepare_the_Data_Anuj_Tiwari.ipynb)
* [Open Week 3 in Colab](https://colab.research.google.com/github/anujtiwari1427/YuvaIntern-ML/blob/main/Week3_Train_Two_Models_Anuj_Tiwari.ipynb)
* [Open Week 4 in Colab](https://colab.research.google.com/github/anujtiwari1427/YuvaIntern-ML/blob/main/Week4_Improve_and_Present_Anuj_Tiwari.ipynb)
