# Used Car Sales Analysis

Machine learning project for analyzing used car sales data using classification, regression, and clustering techniques, created for the Intro to AI and Data Science class.

## Project Structure

```python
TK/
├── Datasets/
│   ├── used_car_sales_train_data.csv # Train dataset
│   ├── UCS_cla_x.csv # Classification dataset
│   └── UCS_reg_x.csv # Regression dataset
├── Notebooks/
│   ├── EDA.ipynb # EDA
│   └── Notebook.ipynb # Main notebook
├── Prediction Results/
│   ├── car_feedback_submission_RF.csv # Classification result
│   └── car_price_prediction_LR.csv # Regression result
└── Presentation/
    └── Kasbobby - UCS.pdf
```

## Datasets

- `used_car_sales_train_data.csv`: Training dataset containing 8000 records with 24 features
- `UCS_cla_x.csv`: Test dataset for classification task
- `UCS_reg_x.csv`: Test dataset for regression task

## Notebooks

### EDA.ipynb

Exploratory Data Analysis notebook covering:
- Data loading and basic information
- Missing values and duplicate detection
- Data distribution analysis
- Correlation matrix analysis
- Business problem analysis including:
  - Relationship between car age, engine power, and sales speed
  - Manufacturer distribution by transmission type
  - Purchase trends by energy type and year
  - Profit analysis by location
  - Highest profit manufacturers
  - Price impact on sales duration

### Notebook.ipynb

Machine learning implementation notebook with three main sections:

#### 1. Classification - Random Forest
- Data preprocessing and feature engineering
- Random Forest Classifier implementation
- Hyperparameter tuning using RandomizedSearchCV
- Model evaluation with accuracy, F1 score, precision, and recall metrics
- Feature importance analysis

#### 2. Regression - Linear Regression
- Data preprocessing for regression task
- Linear Regression model implementation
- Hyperparameter tuning
- Model evaluation with MSE, RMSE, MAE, and R2 score metrics

#### 3. Clustering - K-Means with PCA
- Data preprocessing for clustering
- Principal Component Analysis (PCA) for dimensionality reduction
- K-Means clustering implementation
- Silhouette score analysis for optimal cluster selection
- Cluster visualization and profiling
- Analysis of car characteristics by cluster


## Usage

1. Ensure all datasets are in the `Datasets/` folder
2. Open the notebooks in Jupyter or compatible environment
3. Run cells sequentially to reproduce the analysis

Note: Update file paths in the notebooks if running from a different directory structure.

## Results

The project demonstrates:
- Classification model for predicting car feedback
- Regression model for predicting purchased prices
- Clustering analysis to identify distinct car market segments

