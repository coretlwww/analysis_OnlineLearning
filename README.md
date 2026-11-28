# 📊 Analysis of Online Learning Courses

## ℹ️ About the Project
This project contains an exploratory data analysis (EDA) of online course users.  
The goal is to identify key factors associated with course completion, reasons for dropping out, and user satisfaction.

The data covers 500 users and includes 10 features, such as experience level, course type, platform, time spent, and ratings.

## 🛠 Tools Used
- **Python 3**
- **Pandas, NumPy** — data processing
- **Matplotlib, Seaborn** — visualization
- **SciPy** — statistical tests (t-test, ANOVA, Levene, Kruskal-Wallis)

## 🔍 Project Stages
1. **Data preparation**
   - Check data types, missing values, and duplicates
   - Explore unique values of categorical and ordinal features

2. **Exploratory data analysis (EDA)**
   - Generate descriptive statistics for numerical features
   - Visualize distributions and identify outliers
   - Analyze relationships between features and course completion status

3. **Hypothesis testing**
   The project tests 10 hypotheses, including:
   - More than half of the users take technical courses
   - Professionals are more likely to drop out
   - The effect of time spent on course completion
   - The relationship between course rating and platform
   - The mean course rating is 3

   The following tests are used:
   - **t-test** to compare means between two groups
   - **ANOVA** and **Kruskal-Wallis** to compare several groups
   - **Levene's test** to check equality of variances

4. **Conclusions**
   - Most users choose **non-technical courses**
   - **Beginners** most often discontinue their studies, while **professionals** do so least often
   - The main dropout reasons are **Time Constraint** and **Too Difficult**
   - The average course rating is **3**, and the platform has no significant effect

## 📝 Key Findings
- Course completion success is determined by participants' individual characteristics and their perception of difficulty and time requirements rather than by formal course characteristics
- The average course rating is 3
- The main dropout reasons are “Time Constraint” and “Too Difficult”

## 🚀 How to Use
1. Clone the repository:
```bash
git clone https://github.com/coretlwww/analysis_OnlineLearning.git
```
2. Open `main_notebook.ipynb` in Jupyter Notebook and follow the analysis steps.