# Medical Insurance Cost Prediction

### Machine Learning | Python | Data Analysis | Feature Engineering

## 📌 Project Overview

This project focuses on analyzing medical insurance data and preparing it for predicting individual medical insurance charges using Machine Learning techniques.

The project explores the relationship between personal attributes such as age, BMI, gender, smoking habits, number of children, and geographical region with medical insurance costs.

It involves Exploratory Data Analysis (EDA), data preprocessing, feature engineering, feature selection, and statistical analysis to identify the most relevant factors influencing insurance charges.

## 🎯 Objectives

- Analyze medical insurance data to identify important patterns and relationships.
- Perform data cleaning and preprocessing.
- Convert categorical variables into numerical representations.
- Apply feature engineering to create meaningful features.
- Standardize numerical features.
- Identify relevant features using statistical techniques.
- Prepare a cleaned dataset for subsequent Machine Learning modeling.

## 📂 Dataset Description

The project uses the `insurance.csv` dataset containing information about individuals and their medical insurance charges.

**Dataset Features:**

| Feature | Description |
|---|---|
| age | Age of the individual |
| sex | Gender of the individual |
| bmi | Body Mass Index |
| children | Number of dependent children |
| smoker | Smoking status |
| region | Residential region |
| charges | Individual medical insurance charges (Target Variable) |

**Dataset Information:**
- Initial records: 1,338
- Features: 7
- Duplicate records removed: 1
- Records after cleaning: 1,337
- Missing values: None detected

## 🛠️ Technologies & Libraries

The project is developed using Python and the following libraries:

- **Python** – Programming language
- **NumPy** – Numerical computations
- **Pandas** – Data manipulation and analysis
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **SciPy** – Statistical analysis
- **Scikit-learn** – Data preprocessing and feature scaling

## ⚙️ Project Workflow

### 1. Exploratory Data Analysis (EDA)

Performed initial data exploration to understand the dataset structure and identify patterns.

Activities include:
- Dataset inspection using `head()`, `info()`, and `describe()`.
- Checking missing values and duplicate records.
- Analyzing numerical and categorical distributions.
- Identifying potential outliers using boxplots.
- Visualizing relationships using correlation heatmaps.

### 2. Data Cleaning & Preprocessing

Prepared the dataset for further analysis.

- Removed duplicate records.
- Checked for missing values.
- Converted categorical variables into numerical values.
- Renamed columns for better interpretability.

**Encoding techniques used:**
- Binary Encoding using mapping.
- One-Hot Encoding using `pd.get_dummies()`.

### 3. Feature Engineering

Created additional features to improve data representation.

A new feature called `bmi_category` was generated using BMI values.

BMI categories:
- Underweight
- Normal
- Overweight
- Obese

One-Hot Encoding was subsequently applied to represent these categories numerically.

### 4. Feature Scaling

Applied `StandardScaler` from Scikit-learn to standardize numerical features.

Features standardized:
- Age
- BMI
- Children

Standardization transforms numerical features to have a mean approximately equal to 0 and a standard deviation approximately equal to 1.

### 5. Feature Selection

Applied statistical techniques to identify relevant features associated with insurance charges.

**Pearson Correlation**

Used to measure the strength and direction of linear relationships between individual features and the target variable (`charges`).

Key observations:
- Smoking status showed a strong positive correlation with insurance charges.
- Age showed a positive correlation.
- BMI showed a positive correlation.

**Chi-Square Test**

Applied the Chi-Square statistical test to evaluate associations between categorical features and insurance charge categories.

Significance level:

`α = 0.05`

Features were evaluated based on their p-values to determine their statistical association with the categorized target variable.

### 6. Final Feature Preparation

After preprocessing and feature selection, a reduced dataset was created containing the following columns:

- age
- is_female
- bmi
- children
- is_smoker
- charges
- region_southeast
- bmi_category_Obese

The resulting dataset contains 1,337 records and 8 columns.

## 📊 Key Findings

Based on the statistical analysis:

- Smoking status has the strongest positive Pearson correlation with insurance charges (approximately 0.787).
- Age has a positive correlation of approximately 0.298.
- BMI has a positive correlation of approximately 0.196.
- BMI category and geographical region also show varying degrees of statistical association with insurance charge categories.

These findings highlight the importance of lifestyle and demographic attributes in understanding medical insurance costs.

## 📁 Repository Structure

```text
medical-insurance-cost-prediction/
│
├── insurance.csv
├── insurance_prdt.ipynb
├── README.md
│
└── .gitignore
```

## 🚀 Getting Started

### Prerequisites

Install Python 3.x and Jupyter Notebook.

### Installation

Clone the repository:

```bash
git clone https://github.com/Amreen1902/medical-insurance-cost-prediction.git
```

Navigate to the project directory:

```bash
cd medical-insurance-cost-prediction
```

Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `insurance_prdt.ipynb` and execute the cells.

## 🔮 Future Improvements

- Implement Machine Learning regression algorithms.
- Train and evaluate models using appropriate evaluation metrics.
- Compare model performance.
- Apply hyperparameter tuning.
- Visualize actual versus predicted insurance charges.
- Develop an interactive insurance cost prediction application.

## 👩‍💻 Author

**Amreen**

B.Tech – Computer Science and Engineering

GitHub: [@Amreen1902](https://github.com/Amreen1902)

---

⭐ If you find this project interesting, consider giving this repository a star!
