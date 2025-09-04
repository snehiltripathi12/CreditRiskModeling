# Credit Risk Modelling

## 📌 Project Overview
This project develops a **Credit Score model** that supports loan approval decisions and enhances overall **credit risk management** strategies. The focus is on applying statistical techniques and machine learning methods to preprocess financial data, engineer features, and build a predictive model for credit risk classification.

## 📂 Files
- **Credit_Risk_data.csv** → Dataset used for modelling.  
- **CreditRiskModelling.ipynb** → Jupyter Notebook containing the complete workflow (data preprocessing, feature engineering, model training, evaluation).  
- **README.md** → Project documentation.  

## 🛠️ Methodology

### 1. Data Cleaning & Preprocessing
- Handled missing values and inconsistencies in the dataset.  
- Normalized and standardized numeric features.  
- Encoded categorical variables for model readiness.  

### 2. Feature Engineering
- Applied **Principal Component Analysis (PCA)** to reduce dimensionality.  
- Used **correlation analysis** to identify and remove redundant features.  
- Implemented **K-Means clustering** for feature grouping and enhanced interpretability.  

### 3. Data Binning & Transformation
- Performed binning on continuous variables.  
- Used **Weight of Evidence (WOE)** and **Information Value (IV)** techniques to assess feature importance.  

### 4. Model Development
- Built a **Logistic Regression** model as the baseline classifier.  
- Evaluated model performance using **AUCPR (Area Under Precision-Recall Curve)**.  

## 📊 Results
- Achieved an **AUCPR of 0.97**, demonstrating strong predictive power.  
- The model effectively distinguishes between high-risk and low-risk loan applicants.  

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/credit-risk-modelling.git
   ```
2. Navigate to the project folder:
   ```bash
   cd credit-risk-modelling
   ```
3. Install required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Run Jupyter Notebook:
   ```bash
   jupyter notebook CreditRiskModelling.ipynb
   ```

## 📌 Tech Stack
- **Python**  
- Libraries: NumPy, Pandas, Scikit-learn, Matplotlib, Seaborn  
- **Jupyter Notebook**  

## 📈 Future Enhancements
- Experiment with advanced ML models (Random Forest, XGBoost, LightGBM).  
- Apply **SMOTE** or ensemble methods for imbalanced data.  
- Deploy the model via **Flask/Django API** for real-time credit scoring.  
