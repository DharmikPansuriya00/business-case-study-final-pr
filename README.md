# 🚀 Holistic Data Preparer

## 📋 Overview

This project provides a comprehensive, end-to-end data preparation pipeline for loan default prediction using machine learning. It encompasses data acquisition from multiple sources, rigorous cleaning, outlier detection and handling, advanced feature engineering, scaling, and transformation techniques to produce high-quality datasets ready for predictive modeling.

Designed for financial institutions and data scientists, this pipeline addresses the critical preprocessing steps required for building accurate credit risk models.

## ✨ Features

- **📊 Data Acquisition**: Seamlessly collects and integrates data from diverse sources including customer metadata (JSON), transaction records (CSV), economic indicators (API JSON), and loan repayment databases (SQLite).
  - Functions: `pandas.read_csv()`, `pandas.read_json()`, `sqlite3.connect()` with `pandas.read_sql_query()`, `json.load()` with `pandas.json_normalize()`.

- **🧹 Data Cleaning**: Robust handling of missing values using state-of-the-art imputation techniques such as KNN Imputation and MICE (Multiple Imputation by Chained Equations).
  - Functions: `sklearn.impute.SimpleImputer` (strategies: 'mean', 'median', 'most_frequent'), custom random sample imputation, `sklearn.impute.MissingIndicator`, `sklearn.impute.KNNImputer`, `sklearn.impute.IterativeImputer` (MICE), `sklearn.preprocessing.OrdinalEncoder`.

- **🔍 Outlier Detection & Handling**: Implements multiple statistical methods including Z-score analysis, IQR (Interquartile Range), percentile-based removal, and Winsorization for optimal data integrity.
  - Functions: Custom Z-score (using `numpy.mean()`/`numpy.std()`), custom IQR (using `pandas.DataFrame.quantile()`), custom percentile removal, custom Winsorization (using `pandas.DataFrame.clip()`).

- **⚙️ Feature Engineering**: Creates domain-specific features like debt-to-income ratio, average monthly transactions, and spending-to-income ratio.
  - Functions: Pandas arithmetic operations and `pandas.to_datetime()` with date attributes (`.dt.year`, `.dt.month`, etc.).

- **🔢 Encoding & Scaling**: Applies ordinal encoding, binning, and various scaling techniques (StandardScaler, MinMaxScaler, etc.).
  - Functions: `sklearn.preprocessing.OrdinalEncoder`, `sklearn.preprocessing.LabelEncoder`, `sklearn.preprocessing.OneHotEncoder`, `sklearn.preprocessing.KBinsDiscretizer` (strategies: 'uniform', 'quantile', 'kmeans'), `sklearn.preprocessing.Binarizer`, `sklearn.preprocessing.StandardScaler`, `sklearn.preprocessing.MinMaxScaler`, `sklearn.preprocessing.MaxAbsScaler`, `sklearn.preprocessing.RobustScaler`.

- **🔄 Transformations**: Utilizes mathematical transformations including log, square root, reciprocal, Box-Cox, and Yeo-Johnson to normalize distributions and reduce skewness.
  - Functions: `sklearn.preprocessing.FunctionTransformer` (with `numpy.log1p`, `numpy.sqrt`, lambda for reciprocal), `sklearn.preprocessing.PowerTransformer` (methods: 'box-cox', 'yeo-johnson').

- **📈 Data Profiling**: Generates interactive HTML reports for comprehensive data quality assessment and visualization.
  - Functions: `ydata_profiling.ProfileReport`.

## 🛠️ Installation

### 📋 Prerequisites

- Python 3.8 or higher
- Jupyter Notebook or JupyterLab
- pip package manager

### 🚀 Setup

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd holistic-data-preparer
   ```

2. **Install dependencies**:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn ydata-profiling jupyter
   ```

   *Key libraries and their purposes:*
   - `pandas` & `numpy` for data manipulation and numerical operations
   - `scikit-learn` for ML preprocessing, imputation, scaling, and transformations
   - `matplotlib` & `seaborn` for data visualization
   - `ydata-profiling` for automated data profiling reports
   - `jupyter` for running the notebook

3. **Launch the notebook**:
   ```bash
   jupyter notebook fixed_Holistic_data_preparer.ipynb
   ```

## 📖 Usage

Execute the Jupyter notebook `fixed_Holistic_data_preparer.ipynb` to run the complete data preparation pipeline. The notebook is structured into logical sections for clarity:

- **📚 Part A: Conceptual Foundation** - Problem framing and ML approach
- **📥 Part B: Data Acquisition** - Loading data using `pandas.read_csv()`, `pandas.read_json()`, `pandas.read_sql_query()`, `pandas.json_normalize()`
- **🔍 Part C: Data Understanding and Cleaning** - Exploratory analysis with `pandas.DataFrame.info()`, `pandas.DataFrame.describe()`, `pandas.DataFrame.isnull().sum()`, and imputation using `SimpleImputer`, `KNNImputer`, `IterativeImputer`
- **📊 Part D: Outlier Handling** - Statistical outlier detection using custom functions for Z-score, IQR, percentile, and Winsorization
- **⚙️ Part E: Feature Engineering** - Creation of derived features using pandas operations and date handling with `pandas.to_datetime()`
- **📏 Part F: Feature Scaling** - Normalization using `StandardScaler`, `MinMaxScaler`, `MaxAbsScaler`, `RobustScaler`, and encoding with `OrdinalEncoder`, `LabelEncoder`, `OneHotEncoder`, `KBinsDiscretizer`
- **🔧 Part G: Feature Construction and Transformation** - Advanced transformations using `FunctionTransformer` and `PowerTransformer`
- **✅ Part H: Final Deliverables** - Output generation with `pandas.DataFrame.to_csv()`

**Output**: The pipeline produces `final_cleaned_data.csv`, a fully prepared dataset with:
- No missing values
- Handled outliers
- Engineered features
- Scaled and transformed variables
- Ready for ML model training (e.g., logistic regression, random forest, gradient boosting)

## 📁 File Structure

```
holistic-data-preparer/
├── 📓 fixed_Holistic_data_preparer.ipynb    # Main pipeline notebook
├── 📄 customer_metadata.json               # Customer demographic data
├── 📊 transactions_main.csv                # Transaction history
├── 🗄️ loan_repayment.db                     # SQLite database with repayment records
├── 🌐 economic_indicators_api.json         # External economic data
├── 📈 data_profiling_report.html           # Interactive data quality report
├── 📋 final_cleaned_data.csv               # Final processed dataset
└── 📖 README.md                             # This documentation
```

## 🤝 Contributing

We welcome contributions from the community! Here's how to get involved:

1. 🍴 Fork the repository
2. 🌿 Create a feature branch (`git checkout -b feature/amazing-enhancement`)
3. 💻 Make your changes
4. 🧪 Test thoroughly
5. 📝 Update documentation if needed
6. 🔄 Submit a pull request

**Guidelines**:
- Follow PEP 8 style guidelines
- Add tests for new features
- Update the README for significant changes
- Ensure compatibility with Python 3.8+
