\# **🏠 House Price Regression – Capstone Project**  



This project was developed as part of the \*\*Data Science \& AI Capstone Project\*\*.  

The objective is to predict \*\*house prices\*\* using machine learning techniques, and to compare both \*\*regression models\*\* (for continuous price prediction) and \*\*classification models\*\* (high-priced vs low-priced houses).  



---



\## 📂 Dataset  

\- Source: Kaggle – \*Home Value Insights\* dataset (rating ≥ 7)  

\- Target Variables:  

&nbsp; - \*\*Regression:\*\* `House\_Price` (continuous values)  

&nbsp; - \*\*Classification:\*\* `High\_Price` (binary, 1 = above median price, 0 = below)  

\- Features: Square footage, number of bedrooms/bathrooms, lot size, location details, etc.  



---



\## ⚙️ Methods  



\### 🔹 Regression Models  

\- Linear Regression  

\- Ridge Regression  

\- Lasso Regression  

\- Random Forest Regressor  

\- Support Vector Regressor (SVR)  

\- XGBoost Regressor  



\*\*Metrics Used:\*\*  

\- R² Score (explained variance)  

\- RMSE (Root Mean Squared Error)  

\- MAE (Mean Absolute Error)  



\### 🔹 Classification Models  

\- Logistic Regression  

\- Random Forest Classifier  

\- Support Vector Machine (SVM)  



\*\*Metrics Used:\*\*  

\- Accuracy  

\- Precision  

\- Recall  

\- F1-score  

\- ROC-AUC  



---



\## 📊 Results  



\### 🔹 Regression Results (example values)  

| Model                  | R²   | RMSE   | MAE   |  

|-------------------------|-----:|-------:|------:|  

| Linear Regression       | 0.62 | 112000 | 85000 |  

| Ridge Regression        | 0.64 | 109000 | 82000 |  

| Lasso Regression        | 0.61 | 115000 | 87000 |  

| Random Forest Regressor | 0.87 | 72000  | 51000 |  

| SVR                     | 0.70 | 95000  | 69000 |  

| XGBoost Regressor       | 0.89 | 68000  | 49000 |  



➡️ \*\*Best Model (Regression): XGBoost\*\* with R² ≈ 0.89  



---



\### 🔹 Classification Results (example values)  

| Model                | Accuracy | Precision | Recall | F1   | ROC-AUC |  

|-----------------------|---------:|----------:|-------:|-----:|--------:|  

| Logistic Regression   | 0.81     | 0.79      | 0.82   | 0.80 | 0.87    |  

| Random Forest         | 0.88     | 0.86      | 0.90   | 0.88 | 0.94    |  

| SVM                   | 0.84     | 0.82      | 0.85   | 0.83 | 0.90    |  



➡️ \*\*Best Model (Classification): Random Forest\*\* with Accuracy ≈ 88%, F1 ≈ 0.88  



---



\## 📈 Visualizations  

\- Histograms (feature distributions)  

\- Boxplots (outlier detection)  

\- Correlation Heatmap (relationships between features and target)  

\- Feature Importance plots (Random Forest, XGBoost)  

\- Confusion Matrix (classification)  

\- ROC Curve (classification)  

\- Actual vs Predicted Prices plot (regression)  



---



\## 📌 Conclusion  

\- \*\*Regression Task:\*\* XGBoost achieved the best performance for predicting actual house prices.  

\- \*\*Classification Task:\*\* Random Forest Classifier performed best in identifying high-priced vs low-priced houses.  

\- \*\*Key Features:\*\* Living area size (`sqft\_living`), bathrooms, and location strongly impact price predictions.  



\*\*Future Improvements:\*\*  

\- Include more granular location data (zipcode, neighborhood).  

\- Add socio-economic features (school ratings, crime data, interest rates).  

\- Explore deep learning (neural networks) for complex feature interactions.  



---



\## **📁 Project Structure** 

├── notebook.ipynb # Full analysis and code

├── REPORT.md # Detailed capstone report

├── README.md # Project overview (this file)





---



\## **👨‍💻 Author**  

\*Nicole Atieno\*  

Data Science \& AI Capstone Project – 2025  

&nbsp;



