# CS4503 – Data Analytics and Visualization Lab

This repository contains the practical experiments for **CS4503: Data Analytics and Visualization**. The experiments cover Python-based data handling, statistical analysis, visualization, hypothesis testing, regression, model validation, and time-series analysis.

## Software Requirements

- Python 3.13.2
- Jupyter Notebook 7.3.2
- Anaconda / Python environment

## Libraries Used

- NumPy
- SciPy
- Pandas
- Matplotlib
- Seaborn
- Plotly
- Bokeh
- Statsmodels
- Scikit-learn

---

## Experiments

### Experiment 1 – Installation and Exploration

**Objective:**  
Download, install, and explore the features of NumPy, SciPy, Jupyter, Statsmodels, Pandas, Matplotlib, Seaborn, Plotly, and Bokeh.

**Topics Covered:**
- Python and Jupyter environment setup
- Installation of data analytics libraries
- Verification of installed library versions
- Basic purpose and features of each library

**Installation command:**

```bash
pip install numpy scipy jupyter statsmodels pandas matplotlib seaborn plotly bokeh
```

---

### Experiment 2 – Data Handling and Analysis

#### 2A. Working with NumPy Arrays

**Objective:**  
Perform NumPy array creation and manipulation operations.

**Topics Covered:**
- 0D, 1D and 2D arrays
- Array indexing and slicing
- Element-wise arithmetic operations
- Scalar operations
- Sum, mean and standard deviation
- Boolean operations and masking
- Fancy indexing
- Reshaping arrays
- Structured arrays

#### 2B. Working with Pandas DataFrames

**Objective:**  
Explore Pandas DataFrame operations for data manipulation and analysis.

**Topics Covered:**
- Loading datasets
- Inspecting DataFrames
- Data types and information
- Descriptive statistics
- Handling missing values
- Creating new columns
- Series operations
- Filtering and boolean masking
- Grouping and aggregation
- Sorting
- Removing duplicates
- Selecting columns
- Exporting processed data

#### 2C. Reading Data from Text Files, Excel and the Web

**Objective:**  
Read and process data from different sources using Pandas.

**Data Sources:**
- Text/CSV files
- Excel spreadsheets
- Web-based CSV data

**Topics Covered:**
- Reading CSV files
- Reading Excel files
- Reading web-based datasets
- Handling missing values
- Saving processed datasets

#### 2D. Descriptive Analytics Using the Iris Dataset

**Objective:**  
Perform descriptive analytics on the Iris dataset using Pandas and Seaborn.

**Topics Covered:**
- Dataset information
- Summary statistics
- Species frequency
- Histograms
- Boxplots
- Pair plots
- Feature distributions
- Relationships between Iris features

---

### Experiment 3 – Statistical Analysis Using Diabetes Datasets

The experiment uses the **UCI Diabetes Dataset** and **Pima Indians Diabetes Dataset**.

#### 3A. Univariate Analysis

**Objective:**  
Perform statistical analysis of individual variables.

**Measures Covered:**
- Frequency
- Mean
- Median
- Mode
- Variance
- Standard deviation
- Skewness
- Kurtosis

#### 3B. Bivariate Analysis – Linear and Logistic Regression

**Objective:**  
Analyze relationships between variables and perform prediction/classification.

**Topics Covered:**
- Linear Regression
- Glucose and BMI relationship
- Logistic Regression
- Diabetes outcome prediction
- R² score
- Accuracy score
- Comparison between the two datasets

#### 3C. Multiple Regression Analysis

**Objective:**  
Predict BMI using multiple independent variables.

**Features Used:**
- Glucose
- Blood Pressure
- Age

**Topics Covered:**
- Training and testing data
- Multiple Linear Regression
- Prediction
- R² score
- Comparison of model performance

#### 3D. Comparison of Analysis Results

**Objective:**  
Compare the statistical and regression results obtained from the UCI Diabetes and Pima Indians Diabetes datasets.

**Comparison Includes:**
- Central tendency
- Data dispersion
- Skewness and kurtosis
- Regression performance
- Classification performance
- Differences in dataset characteristics

---

### Experiment 4 – Data Visualization and Hypothesis Testing

#### 4A. Normal Curves

**Objective:**  
Visualize the distribution of diabetes-related variables using normal curves.

**Topics Covered:**
- Glucose distribution
- BMI distribution
- Histograms
- KDE curves
- Normal probability curves
- Mean and standard deviation

#### 4B. Z-Test

**Objective:**  
Perform a Z-test on the UCI Diabetes dataset to determine whether the mean glucose level differs significantly from a specified population mean.

**Topics Covered:**
- Null hypothesis
- Alternative hypothesis
- Z-statistic
- P-value
- Significance level
- Hypothesis decision

#### 4C. T-Test

**Objective:**  
Compare the means of numerical variables between the UCI Diabetes and Pima Indians Diabetes datasets.

**Variables Considered:**
- Glucose
- Blood Pressure
- BMI

**Topics Covered:**
- Independent T-test
- T-statistic
- P-value
- Statistical significance

#### 4D. ANOVA

**Objective:**  
Perform ANOVA to analyze differences between group means in the diabetes datasets.

**Topics Covered:**
- One-way ANOVA
- F-statistic
- P-value
- Significance testing
- Comparison of Glucose, Blood Pressure and BMI

---

### Experiment 5 – Model Building and Validation

#### 5A. Building and Validating Linear Models

**Objective:**  
Build and validate Linear Regression models using the UCI Diabetes and Pima Indians Diabetes datasets.

**Topics Covered:**
- Feature and target selection
- Training/testing split
- Linear Regression
- Prediction
- R² score
- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)
- Actual vs predicted visualization

#### 5B. Building and Validating Logistic Models

**Objective:**  
Build and validate Logistic Regression models for predicting diabetes presence.

**Topics Covered:**
- Binary classification
- Training/testing split
- Logistic Regression
- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix
- Comparison of model performance

#### 5C. Time Series Analysis

**Objective:**  
Analyze diabetes-related glucose data over time to identify trends, seasonal patterns and residual variations.

**Topics Covered:**
- Date/time handling
- Time-series visualization
- Trend analysis
- Seasonality
- Residual analysis
- Moving average smoothing
- ARIMA forecasting

---

## Datasets

The experiments use datasets including:

- UCI Diabetes Dataset
- Pima Indians Diabetes Dataset
- Iris Dataset
- Other CSV/Excel/web-based datasets provided with the practical experiments

## Repository Structure

A suggested repository structure is:

```text
DAV-Lab/
│
├── README.md
│
├── Experiment-1/
│   └── Installation-and-Exploration.ipynb
│
├── Experiment-2/
│   ├── NumPy-Arrays.ipynb
│   ├── Pandas-DataFrames.ipynb
│   ├── Reading-Data.ipynb
│   └── Iris-Descriptive-Analytics.ipynb
│
├── Experiment-3/
│   ├── Univariate-Analysis.ipynb
│   ├── Bivariate-Analysis.ipynb
│   ├── Multiple-Regression.ipynb
│   └── Dataset-Comparison.ipynb
│
├── Experiment-4/
│   ├── Normal-Curves.ipynb
│   ├── Z-Test.ipynb
│   ├── T-Test.ipynb
│   └── ANOVA.ipynb
│
└── Experiment-5/
    ├── Linear-Models.ipynb
    ├── Logistic-Models.ipynb
    └── Time-Series-Analysis.ipynb
```

> 

## How to Run

1. Install Python and the required libraries.
2. Install or launch Jupyter Notebook.
3. Clone/download this repository.
4. Open the required experiment notebook.
5. Make sure the required dataset files are in the correct folder/path.
6. Run the notebook cells in order.
7. Observe the generated outputs, statistical results, and visualizations.

## Learning Outcomes

After completing these experiments, the learner will be able to:

- Work with NumPy arrays and Pandas DataFrames.
- Read and process data from multiple sources.
- Perform descriptive and statistical analysis.
- Visualize data using Python visualization libraries.
- Apply hypothesis-testing techniques.
- Perform Linear and Logistic Regression.
- Build and validate predictive models.
- Evaluate models using appropriate performance metrics.
- Analyze time-series data and perform forecasting.


