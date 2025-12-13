# Bank Marketing Data Analysis Project

## Purpose
This project analyzes a Portuguese banking institution's direct marketing campaign data to predict whether a client will subscribe to a term deposit. The analysis includes data exploration, preprocessing, visualization, and machine learning model training (Logistic Regression and Random Forest) to identify key factors influencing customer decisions.

## Dataset
- **Source**: UCI Machine Learning Repository (Bank Marketing Dataset)
- **Size**: 41,188 instances, 21 features
- **Target**: Binary classification ('yes' or 'no' for term deposit subscription)
- **Features**: Client demographics (age, job, marital status), contact details, campaign information, and economic indicators

## Project Structure
```
Bank_MarketingProject/
├── code/
│   └── bank_analysis.ipynb    # Main Jupyter notebook with full analysis
├── data/
│   └── bank-additional-full.csv  # Raw dataset
├── project_outputs_2000/      # Generated outputs (plots, results)
│   ├── model_results.csv
│   ├── target_distribution.png
│   ├── correlation_heatmap.png
│   ├── age_distribution.png
│   └── job_vs_target.png
└── README.md
```

## Key Components
1. **Data Loading & Sampling**: Load full dataset and sample 2,000 instances for analysis
2. **Exploratory Data Analysis (EDA)**: Statistical summaries, missing value analysis, and visualizations
3. **Data Preprocessing**: Handle missing values, encode categorical variables (one-hot encoding), scale numerical features
4. **Model Training**: Train and evaluate Logistic Regression and Random Forest classifiers
5. **Evaluation**: Compare models using accuracy, precision, recall, F1-score, and training time
6. **Reporting**: Generate comprehensive analysis report

## Requirements
- Python 3.9+
- Libraries: pandas, numpy, matplotlib, seaborn, scikit-learn

## Usage
1. Clone the repository
2. Navigate to the `code/` directory
3. Open `bank_analysis.ipynb` in Jupyter Notebook or VS Code
4. Run cells sequentially to execute the full pipeline
5. View results in `project_outputs_2000/`

## Results
- **Logistic Regression**: Baseline model with solid performance
- **Random Forest**: Ensemble model typically showing improved accuracy
- Outputs include model comparison table, performance metrics, and EDA visualizations

## License
This project uses the UCI Bank Marketing dataset. Please refer to UCI's terms for data usage.

## Contributing
Feel free to fork and contribute improvements to the analysis pipeline.