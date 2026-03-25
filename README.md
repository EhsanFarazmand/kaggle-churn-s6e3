# Customer Churn Prediction - Kaggle Playground Series S6E3

A machine learning solution for predicting customer churn using advanced feature engineering, hyperparameter optimization, and ensemble methods.

**Live Competition:** [Playground Series - Season 6, Episode 3](https://www.kaggle.com/competitions/playground-series-s6e3)

---

## 📋 Overview

This repository contains a complete machine learning pipeline for predicting customer churn. The solution leverages:
- **XGBoost** classification with hyperparameter tuning
- **Optuna** for hyperparameter optimization
- Advanced **feature engineering** and encoding strategies
- **Cross-validation** and performance evaluation
- Data preprocessing and categorical encoding

The notebook demonstrates best practices in data science competitions including proper preprocessing, feature engineering, and model evaluation.

---

## ⚠️ Important: Data & Attribution

### Competition Attribution
- **Competition:** [Kaggle Playground Series - Season 6, Episode 3](https://www.kaggle.com/competitions/playground-series-s6e3)
- **Sponsor:** Google LLC
- **Data License:** [CC BY 4.0 (Attribution 4.0 International)](https://creativecommons.org/licenses/by/4.0/)
- **Official Rules:** [Competition Rules](https://www.kaggle.com/competitions/playground-series-s6e3/rules)

### Data Note ⚠️
**The competition data files (train.csv, test.csv) are NOT included in this repository.**

Per Kaggle competition rules (Section 2.4.b), competition data must be protected and not redistributed outside of authorized participants. To use this notebook:

1. **Download the data:**
   - Visit https://www.kaggle.com/competitions/playground-series-s6e3
   - Navigate to the "Data" tab
   - Download `train.csv` and `test.csv`

2. **Organize files:**
   ```
   project-root/
   ├── predict-customer-churn-pg-6-3.ipynb
   ├── README.md
   ├── requirements.txt
   ├── .gitignore
   └── input/
       ├── train.csv
       └── test.csv
   ```

3. **Update data paths** in the notebook if needed (default: `/kaggle/input/competitions/playground-series-s6e3/`)

---

## 🎯 Project Approach

### Pipeline Overview
```
Raw Data
    ↓
[Load & Concatenate Train/Test]
    ↓
[Data Encoding & Preprocessing]
├── Ordinal Encoding: Contract types
├── One-Hot Encoding: Categorical features
└── Feature Scaling: Numerical features
    ↓
[Feature Engineering]
├── Clustering features (KMeans)
├── PCA decomposition
└── Feature selection (mutual information)
    ↓
[Model Training & Optimization]
├── XGBoost Classifier
├── Optuna Hyperparameter Tuning
└── K-Fold Cross-Validation
    ↓
[Evaluation & Predictions]
└── ROC-AUC scoring & predictions
```

### Key Features
- **Automated Data Encoding:** Intelligent detection and encoding of categorical columns
- **Hyperparameter Optimization:** Bayesian optimization using Optuna
- **Cross-Validation:** K-Fold strategy for robust model evaluation
- **Feature Selection:** Mutual information-based feature importance
- **Train/Test Consistency:** Unified preprocessing pipeline for both datasets

---

## 📦 Requirements

### Python Version
- Python 3.8 or higher

### Dependencies
See `requirements.txt` for the complete list. Main packages:

```
pandas>=1.3.0          # Data manipulation
numpy>=1.21.0          # Numerical computing
scikit-learn>=1.0.0    # Machine learning
xgboost>=1.5.0         # Gradient boosting
optuna>=2.10.0         # Hyperparameter optimization
category-encoders      # Categorical encoding
matplotlib>=3.4.0      # Plotting
seaborn>=0.11.0        # Statistical visualization
```

### Installation

1. **Clone or download this repository:**
   ```bash
   git clone <repository-url>
   cd <repository-directory>
   ```

2. **Create a virtual environment (recommended):**
   ```bash
   # Using venv
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   
   # Or using conda
   conda create -n churn-prediction python=3.9
   conda activate churn-prediction
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

---

## 🚀 Usage

### Running the Notebook

1. **Launch Jupyter:**
   ```bash
   jupyter notebook
   ```

2. **Open the notebook:**
   - Navigate to `01_predict-customer-churn-pg-6-3.ipynb`
   - Ensure data files are in the correct location
   - Run cells sequentially (Kernel → Restart & Run All)

### Notebook Structure

The notebook is organized into logical sections:

1. **Imports & Configuration** - Load libraries and set visualization defaults
2. **Data Loading** - Load and concatenate train/test datasets
3. **Data Encoding** - Handle categorical variables
4. **Exploratory Data Analysis** - Understand data distributions
5. **Feature Engineering** - Create new features and select important ones
6. **Model Training** - Train XGBoost with Optuna optimization
7. **Evaluation** - Cross-validation scores and performance metrics
8. **Predictions** - Generate predictions for test set

### Key Functions

**`load_data()`** - Load, preprocess, and split data
```python
df_train, df_test, y_train, encoding_info = load_data()
```

**`encode()`** - Apply ordinal and one-hot encoding
```python
df_encoded, encoding_info = encode(df, ordinal_cols=['Contract'], target_col='Churn')
```

**Model Training** - XGBoost with cross-validation
```python
model = XGBClassifier(random_state=42)
scores = cross_val_score(model, X, y, cv=KFold(n_splits=5), scoring='roc_auc')
```

---

## 📊 Model Performance

The notebook tracks performance using:
- **Metric:** ROC-AUC Score
- **Validation:** K-Fold Cross-Validation (typically 5 splits)
- **Hyperparameter Search:** Optuna with Bayesian optimization

Expected results vary based on hyperparameters and random seeds. Cross-validation scores are reported for reliable performance estimation.

---

## 📁 Repository Structure

```
.
├── README.md                                    # This file
├── LICENSE                                      # MIT License
├── requirements.txt                             # Python dependencies
├── .gitignore                                   # Git ignore rules
├── 01_predict-customer-churn-pg-6-3.ipynb      # Main notebook
└── input/                                       # Data directory (add manually)
    ├── train.csv                                # Training data (not included)
    └── test.csv                                 # Test data (not included)
```

---

## 🔧 Configuration & Customization

### Modifying Hyperparameters

Edit the XGBoost parameters in the notebook:
```python
xgb_params = {
    'max_depth': 6,
    'learning_rate': 0.1,
    'n_estimators': 100,
    'subsample': 0.8,
    'colsample_bytree': 0.8,
    'random_state': 42
}
```

### Adjusting Feature Engineering

- **Add features:** Modify the feature engineering section
- **Change encodings:** Adjust `ordinal_cols` and `onehot_cols` in the `encode()` function
- **Feature selection:** Adjust `mutual_info_classif()` threshold

### Cross-Validation Splits

Change the number of folds in the `KFold` configuration:
```python
cv = KFold(n_splits=5, shuffle=True, random_state=42)
```

---

## ⚖️ License & Legal

### Code License
This code is released under the **MIT License**. See `LICENSE` file for details.

### Competition Rules Compliance
This repository adheres to [Kaggle Playground Series S6E3 Official Rules](https://www.kaggle.com/competitions/playground-series-s6e3/rules):

- ✅ **Code Sharing:** Public sharing of source code is permitted and encouraged (Section 3.6.b)
- ✅ **Attribution:** Competition data attribution included (CC BY 4.0 license)
- ❌ **Data Redistribution:** Competition data files are NOT included per Section 2.4.b
- ✅ **Open Source:** All open-source libraries used comply with OSI-approved licenses
- ✅ **Commercial Use:** Code can be used for commercial purposes

---

## 🤝 Contributing

Improvements and suggestions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -am 'Add improvement'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Submit a Pull Request

---

## 📚 Resources & References

### Competition Resources
- [Competition Overview](https://www.kaggle.com/competitions/playground-series-s6e3/overview)
- [Competition Discussion Forum](https://www.kaggle.com/competitions/playground-series-s6e3/discussion)
- [Competition Rules & Guidelines](https://www.kaggle.com/competitions/playground-series-s6e3/rules)
- [Kaggle Learn - Machine Learning](https://www.kaggle.com/learn/intro-to-machine-learning)

### Libraries Documentation
- [XGBoost Documentation](https://xgboost.readthedocs.io/)
- [Optuna Documentation](https://optuna.readthedocs.io/)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)

### Machine Learning Best Practices
- [Kaggle Winning Solutions](https://www.kaggle.com/discussions)
- [Feature Engineering Techniques](https://www.kaggle.com/learn/feature-engineering)
- [Data Preprocessing Guide](https://www.kaggle.com/learn/data-preprocessing)

---

## ❓ FAQ

**Q: Can I use this code for my own Kaggle competitions?**
A: Yes! The code is MIT licensed. Feel free to adapt and modify it for other projects.

**Q: Where do I get the data?**
A: Download from the [competition data page](https://www.kaggle.com/competitions/playground-series-s6e3/data). You must be logged into Kaggle to download.

**Q: Can I share this on GitHub?**
A: Yes, but do NOT include the competition data files (train.csv, test.csv) as per Kaggle rules. Include only your code and documentation.

**Q: How do I improve the model's performance?**
A: Try:
- Feature engineering (create new meaningful features)
- Hyperparameter tuning (adjust Optuna search space)
- Ensemble methods (combine multiple models)
- Different preprocessing techniques

**Q: What if I get an error about missing data?**
A: Ensure `train.csv` and `test.csv` are in the correct directory. Update the `data_dir` path in the notebook if needed.

---

## 📞 Support

- **Issues:** Open an issue on GitHub for bugs or questions
- **Discussions:** Visit the [Kaggle competition forum](https://www.kaggle.com/competitions/playground-series-s6e3/discussion)
- **Kaggle Support:** Contact Kaggle support for data access issues

---

## 📝 Citation

If you use this notebook in your work, please cite it as:

```bibtex
@misc{churn_prediction_2026,
  author = {Ehsan Farazmand},
  title = {Customer Churn Prediction - Kaggle Playground Series S6E3},
  year = {2026},
  publisher = {GitHub},
  howpublished = {\url{https://github.com/EhsanFarazmand/kaggle-churn-s6e3}}
}
```

---

## 🎓 Learning Outcomes

By studying this notebook, you'll learn:
- How to handle categorical data encoding
- Hyperparameter optimization with Optuna
- Cross-validation and model evaluation
- Feature engineering and selection
- Building end-to-end ML pipelines
- Kaggle competition best practices

---

**Last Updated:** March 25, 2026

**Kaggle Competition:** [Playground Series - Season 6, Episode 3](https://www.kaggle.com/competitions/playground-series-s6e3)
