# 🍴 Tasty Bytes – Recipe Popularity Prediction

## Project Overview
**Tasty Bytes** is a predictive analytics project aimed at identifying recipes that are likely to generate high website traffic when featured on the homepage. By leveraging nutritional information, recipe category, serving sizes, and historical traffic data, this project helps content managers prioritize high-performing recipes, optimize user engagement, and improve platform visibility.

- **Goal:** Predict high-traffic recipes while minimizing exposure of unpopular content.  
- **Dataset:** Recipe dataset with nutritional information, categories, servings, and historical traffic.  
- **Target Variable:** `high_traffic` (Boolean – True if recipe attracts high traffic, False otherwise).

---

## Files in Repository
- `recipe_site_traffic.csv` – Dataset containing recipe attributes and historical traffic.  
- `recipe_site_traffic.ipynb` – Jupyter Notebook with complete data cleaning, analysis, modeling, and evaluation workflow.  
- `recipe_site_traffic.pdf` – PDF version of the notebook for documentation.  
- `Problem_Statement.pdf` – Detailed project problem statement with objectives and goals.  
- `README.md` – Project overview, methodology, and results (this file).  

---

## Methodology

### 1. Data Cleaning & Preprocessing
- Removed duplicates and rows with missing target values.  
- Cleaned the `servings` column to retain numeric values.  
- Standardized inconsistent category labels.  
- Applied **Yeo-Johnson transformations** to normalize numerical features.  
- One-hot encoded categorical variables to enable machine learning models.  

### 2. Exploratory Data Analysis (EDA)
- Visualized distributions of calories, carbohydrate, sugar, and protein.  
- Analyzed relationships between recipe categories, servings, and traffic.  
- Identified high-traffic recipe categories: **Vegetable, Potato, Pork**.  
- Recognized low-traffic categories: **Beverages**.  
- Detected outliers and applied suitable transformations to reduce skewness.  

### 3. Model Development
Four machine learning models were developed and evaluated:

| Model                  | Key Observations                                                                 |
|------------------------|---------------------------------------------------------------------------------|
| Logistic Regression    | Achieved ~76% accuracy and 80% precision; best balance of performance and reliability. |
| Decision Tree          | High training accuracy but significant overfitting; unsuitable for deployment. |
| Random Forest          | Slightly better training accuracy than Decision Tree but also overfit; not ideal. |
| Support Vector Machine | Underfitting observed; poor accuracy and KPI performance.                       |

---

## Key Insights
- Recipes with higher servings tend to attract more traffic.  
- Nutritional content impacts popularity (e.g., meat-heavy categories → high protein; desserts → high sugar).  
- **High-Traffic Categories:** Vegetable, Potato, Pork – recommended for promotion.  
- **Low-Traffic Categories:** Beverages – deprioritized to optimize platform engagement.  

---

## Custom KPI – High Traffic Conversion Rate
- Defined as **True Positives ÷ False Positives**.  
- Measures how effectively a model identifies recipes that generate high traffic while minimizing misclassification of low-traffic recipes.  
- Logistic Regression consistently met the KPI on both train and test data, making it the most reliable model.

---

## Conclusion
- Logistic Regression is the optimal model for predicting high-traffic recipes.  
- The project demonstrates a full workflow:  
  `data cleaning → exploratory analysis → feature engineering → model evaluation → KPI assessment → actionable business insights`.  
- Insights guide content strategy and help improve website user engagement by prioritizing high-traffic recipes.

---

## Technologies & Libraries Used
- **Python 3.x**  
- **Data Manipulation & Analysis:** pandas, numpy  
- **Visualization:** matplotlib, seaborn  
- **Machine Learning:** scikit-learn (Logistic Regression, Decision Tree, Random Forest, SVM)  
- **Statistical Transformations:** scipy (Yeo-Johnson)

---

## How to Use
1. Clone this repository.  
2. Open `recipe_site_traffic.ipynb` in Jupyter Notebook or VS Code.  
3. Install required dependencies:  
```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy
