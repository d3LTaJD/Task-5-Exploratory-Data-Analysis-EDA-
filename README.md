# 🛳 Titanic Dataset - Exploratory Data Analysis (EDA)

## 📊 Project Overview
This project is part of my **Data Analyst Internship (Task 5: Exploratory Data Analysis)**.  
The objective was to analyze the **Titanic dataset** using Python to uncover patterns, trends, and anomalies through **statistical summaries** and **visual exploration**.

Dataset used: `train.csv` (from Kaggle Titanic dataset)

---

## 🛠 Tools & Libraries
- Python  
- Pandas, NumPy (data manipulation)  
- Matplotlib, Seaborn (visualization)  
- Jupyter Notebook  

---

## 🔍 Steps Performed
1. **Data Loading & Inspection**  
   - Used `.info()`, `.describe()`, `.head()`  
   - Checked for missing values and data types  

2. **Univariate Analysis**  
   - Histograms: Age, Fare  
   - Count plots: Survived, Sex, Pclass  

3. **Bivariate Analysis**  
   - Boxplot: Fare by Pclass  
   - Scatter: Age vs Fare (colored by survival)  
   - Survival rate by Sex, Pclass  

4. **Multivariate Analysis**  
   - Correlation heatmap of numeric variables  
   - Engineered features: Title (from Name), FamilySize, HasCabin  

5. **Observations & Insights**  
   - Missing values (Age ~20%, Cabin mostly missing)  
   - Fare distribution is **right-skewed** → log transform suggested  
   - Strong effect of **Sex** on survival (females survived more)  
   - **Pclass** correlated with both Fare and Survival  
   - New features like **Title** and **FamilySize** show patterns in survival  

---

## 📈 Key Findings
- **Overall survival rate:** ~38%  
- **Sex:** Females had much higher survival rates than males  
- **Pclass:** Higher classes (1st class) had better survival chances  
- **Age:** Younger passengers had slightly better survival, but data is incomplete (~20% missing)  
- **Fare:** Strongly skewed; passengers who paid more generally survived more  
- **Cabin:** 77% missing; converted into a binary `HasCabin` feature  

---

## 📂 Deliverables
- 📓 `Titanic_EDA_notebook.ipynb` (EDA code & analysis)  
- 📄 `Titanic_EDA_report.pdf` (EDA summary report with visuals)  
- 📊 `titanic_eda_outputs/` (all plots as images)  

---

## ❓ Interview Q&A
**Q1. What is EDA and why is it important?**  
EDA is the process of exploring datasets through statistics and visualization to find structure, patterns, and anomalies. It ensures cleaner data and better modeling decisions.

**Q2. Which plots do you use to check correlation?**  
- Correlation heatmap  
- Scatterplots  
- Pairplots (for multiple numeric variables)

**Q3. How do you handle skewed data?**  
- Apply transformations (log, sqrt)  
- Use robust statistics (median, IQR)  
- Select models less sensitive to skew (tree-based)

**Q4. How do you detect multicollinearity?**  
- Check correlation matrix  
- Calculate Variance Inflation Factor (VIF)

**Q5. Difference between univariate, bivariate, and multivariate analysis?**  
- Univariate → single variable (histogram, value_counts)  
- Bivariate → two variables (scatter, boxplot)  
- Multivariate → 3+ variables (pairplot, regression, PCA)

**Q6. Difference between heatmap and pairplot?**  
- Heatmap: shows numeric correlations in a matrix form  
- Pairplot: plots scatterplots/histograms for all variable pairs

**Q7. How do you summarize insights?**  
By creating a **short executive summary** of patterns (missing values, outliers, correlations, feature importance) supported by visuals.

---

## 🚀 How to Run
1. Clone the repository  
2. Install dependencies:  
   ```bash
   pip install pandas numpy matplotlib seaborn
