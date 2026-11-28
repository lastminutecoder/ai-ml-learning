# Diabetes Prediction Using Machine Learning

## 📌 Project Overview

This project develops a machine learning-based classification system to predict diabetes status using health and demographic survey data from the 2015 Behavioral Risk Factor Surveillance System (BRFSS).

The dataset contains 253,680 survey responses and 21 predictor features, including BMI, blood pressure, cholesterol, physical health, age, education, and income.

The main objective is to explore the dataset, compare multiple classification algorithms, evaluate their performance, and develop a prediction function for hypothetical input records.

**Disclaimer:** This project is developed for educational purposes only. It is not a medical diagnostic tool and must not be used for clinical decisions or treatment recommendations.

## 🎯 Objectives

- Perform Exploratory Data Analysis (EDA).
- Analyze class imbalance and feature relationships.
- Handle duplicate records thoughtfully.
- Build machine learning classification pipelines.
- Compare multiple classification algorithms.
- Evaluate models using appropriate classification metrics.
- Develop a prediction function for new input records.
- Discuss model limitations and demographic fairness.

## 📂 Dataset Information

- **Dataset:** Diabetes Health Indicators Dataset
- **Original Data Source:** CDC Behavioral Risk Factor Surveillance System (BRFSS), 2015
- **Total Records:** 253,680
- **Total Columns:** 22
- **Predictors:** 21
- **Target Variable:** `Diabetes_binary`

### Dataset Sources

- **Official CDC source:** [https://www.cdc.gov/brfss/annual_data/annual_2015.html](https://www.cdc.gov/brfss/annual_data/annual_2015.html)
- **Cleaned dataset source:** [https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset)

### Target Classes

| Class | Description |
| ----- | ----------- |
| 0     | No Diabetes |
| 1     | Diabetes    |

The dataset has an imbalanced target distribution:

- Class 0: Approximately 86.07%
- Class 1: Approximately 13.93%

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## ⚙️ Project Workflow

### Phase 1: Data Understanding

- Dataset inspection
- Data types and statistical summaries
- Missing value analysis

### Phase 2: Exploratory Data Analysis

- Target distribution analysis
- Feature correlation analysis
- Diabetes prevalence across demographic groups
- Data visualization and pattern identification

### Phase 3: Data Preprocessing

- Duplicate analysis
- Feature classification
- Train-test splitting
- Feature preprocessing using Scikit-learn pipelines

### Phase 4: Model Development

The following classification algorithms were evaluated:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Decision Tree
4. Random Forest
5. Linear Support Vector Machine (SVM)

### Phase 5: Model Evaluation

Models were evaluated using 5-fold cross-validation and the following metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- PR-AUC
- Confusion Matrix

### Phase 6: Prediction Demo

A custom Python prediction function was developed to:

- Accept all 21 predictor values.
- Validate input values and feature ranges.
- Apply the trained preprocessing and classification pipeline.
- Generate predicted classes.
- Display estimated class probabilities.
- Test at least two hypothetical input examples.

### Phase 7: Conclusion and Reflection

- Best model selection
- Important feature patterns
- Dataset limitations
- Self-reporting bias
- Demographic fairness considerations
- Future improvement opportunities

## 📊 Model Performance Comparison

The following results were obtained using 5-fold cross-validation:

| Model               | Accuracy | Precision | Recall | F1-Score | ROC-AUC | PR-AUC |
| ------------------- | -------: | --------: | -----: | -------: | ------: | -----: |
| Logistic Regression |   86.39% |    53.93% | 15.81% |   24.45% |  82.28% | 40.75% |
| Linear SVM          |   86.37% |    59.11% |  7.15% |   12.76% |  82.31% | 40.71% |
| Random Forest       |   86.02% |    49.57% | 17.21% |   25.54% |  79.84% | 37.36% |

*Note: These are cross-validation results, not final held-out test-set metrics.*

### Selected Model: Random Forest

Random Forest was selected based on its highest F1-score and recall among the three models shown above.

However, its recall of 17.21% indicates that many positive cases were missed. Further threshold optimization and model evaluation are necessary.

## 🔍 Key Findings

- The dataset has significant class imbalance.
- BMI, Age, and PhysHlth showed positive correlations with diabetes status.
- Diabetes prevalence increased across poorer General Health categories.
- Accuracy alone was insufficient for evaluating model performance.
- Precision and Recall revealed important classification trade-offs.

**Important:** Correlation does not imply causation.

## ⚠️ Limitations

- The dataset relies on self-reported survey information.
- Survey responses may contain reporting and measurement errors.
- The dataset may not represent every population equally.
- Older survey data may not reflect current health trends.
- Demographic differences may introduce potential model bias.
- The selected model requires further validation before any real-world application.

## 🚀 Future Improvements

- Hyperparameter optimization
- Classification threshold tuning
- Demographic fairness evaluation
- External dataset validation
- Model explainability using feature importance and SHAP
- Streamlit or Gradio-based interactive interface

## 📁 Repository Structure

```text
Diabetes-Prediction/
│
├── Project-02_Disease_Prediction_System_fahimur_rahman.ipynb
├── diabetes_binary_health_indicators_BRFSS2015 - diabetes_binary_health_indicators_BRFSS2015.csv
├── Diabetes Prediction System.pdf
├── README.md
└── requirements.txt
```

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/lastminutecoder/ai-ml-learning.git
```

### 2. Navigate to the project directory

```bash
cd ai-ml-learning/Capstone-Project/Diabetes-Prediction
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open the notebook

Open `Project-02_Disease_Prediction_System_fahimur_rahman.ipynb` and run the cells sequentially.

## 👨‍💻 Author

**Md.Fahimur Rahman Khan Fahim**

Machine Learning Project — Diabetes Classification

Developed as part of a practical AI/ML learning project.

## ⚕️ Medical Disclaimer

This project is intended strictly for educational and research purposes. Its predictions are generated by a machine learning model trained on historical survey data.

The model has not been clinically validated and must not be used to diagnose diabetes, make medical decisions, or recommend treatments. Always consult qualified healthcare professionals for medical advice.

---

⭐ Feel free to explore the notebook, dataset, and model implementation.
