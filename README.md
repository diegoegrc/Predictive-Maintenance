# Predictive Maintenance — Machine Failure Classification

An end-to-end machine learning project focused on identifying industrial operating conditions associated with equipment failure.

## Project Overview

Unexpected equipment failures can disrupt manufacturing operations, increase maintenance costs, and reduce productivity.

This project applies supervised machine learning to identify machine failures using industrial operating variables and domain-driven feature engineering.

## Key Results

| Metric | Logistic Regression | Optimized Random Forest |
|---|---:|---:|
| Accuracy | 85.70% | 98.85% |
| Precision | 17.56% | 81.69% |
| Recall | 86.76% | 85.29% |
| F1-score | 29.21% | 83.45% |
| F2-score | 48.52% | 84.55% |
| False positives | 277 | 13 |
| False negatives | 9 | 10 |

The optimized Random Forest model achieved a **95.31% reduction in false alarms** compared with the Logistic Regression baseline while maintaining comparable failure detection performance.

## Business Objectives

- Support the reduction of unplanned equipment downtime.
- Optimize maintenance resource allocation.
- Reduce unnecessary maintenance inspections.
- Identify operating conditions associated with machine failure.

## Dataset

The project uses the AI4I 2020 Predictive Maintenance Dataset from the UCI Machine Learning Repository.

- 10,000 synthetic industrial observations.
- 14 original variables.
- Binary classification target.
- 3.39% machine failure rate.
- CC BY 4.0 license.

[Access the original dataset](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset)

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Git and GitHub

## Methodology

1. Business understanding
2. Data collection
3. Data quality assessment
4. Exploratory data analysis
5. Domain-driven feature engineering
6. Data preprocessing
7. Model development
8. Stratified cross-validation
9. Hyperparameter optimization
10. Classification threshold optimization
11. Final model evaluation
12. Business recommendations

## Feature Engineering

Two additional features were developed using engineering principles:

| Feature | Purpose |
|---|---|
| Temperature difference | Characterize thermal operating conditions. |
| Mechanical power | Characterize rotational mechanical power using torque and angular velocity. |

## Final Model Configuration

**Algorithm:** Random Forest Classifier

| Parameter | Value |
|---|---|
| Number of estimators | 200 |
| Maximum depth | 20 |
| Minimum samples per leaf | 5 |
| Class weights | Balanced |
| Classification threshold | 0.45 |
| Optimization metric | F2-score |
| Random state | 42 |

## Final Confusion Matrix

| Actual / Predicted | No Failure | Failure |
|---|---:|---:|
| No Failure | 1,919 | 13 |
| Failure | 10 | 58 |

The model successfully identified 58 out of 68 actual machine failures in the test set.

## Repository Structure

- `predictive_maintenance.ipynb` — Complete analysis, implementation, visualizations, and conclusions.
- `README.md` — Project documentation.
- `.gitignore` — Git exclusion configuration.
- - `requirements.txt` — Python project dependencies.

## Getting Started

Clone the repository:

```bash
git clone https://github.com/diegoegrc/Predictive-Maintenance.git
cd Predictive-Maintenance
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn notebook
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `predictive_maintenance.ipynb` and run all cells.

Internet access is required to retrieve the original dataset.

## Limitations

- The dataset is synthetic.
- The absence of timestamps prevents temporal failure forecasting.
- Actual industrial maintenance and downtime costs were unavailable.
- Probability calibration was not independently assessed.
- Independent external validation is required before industrial deployment.

The model is intended as a maintenance decision-support tool rather than an autonomous failure forecasting system.

## Future Improvements

- Real-world industrial data validation.
- Time-series failure forecasting.
- Model interpretability and feature importance analysis.
- Cost-sensitive optimization.
- Maintenance monitoring dashboard.

## References

### Dataset

AI4I 2020 Predictive Maintenance Dataset [Dataset]. (2020).
UCI Machine Learning Repository.
https://doi.org/10.24432/C5HS5C

- [Original dataset and documentation](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset)
- [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/)

### Associated Research

Matzka, S. (2020). *Explainable Artificial Intelligence for Predictive Maintenance Applications*. International Conference on Artificial Intelligence for Industries.

### Dataset Attribution

The original dataset is licensed under CC BY 4.0.

The data was processed and adapted for this project, including the creation of two engineered features: temperature difference and mechanical power.

### Technical Documentation

- [Python](https://docs.python.org/3/)
- [Pandas](https://pandas.pydata.org/docs/)
- [NumPy](https://numpy.org/doc/)
- [Matplotlib](https://matplotlib.org/stable/)
- [Seaborn](https://seaborn.pydata.org/)
- [Scikit-learn](https://scikit-learn.org/stable/)
- [Jupyter Notebook](https://jupyter-notebook.readthedocs.io/)


## Author

**Diego Garcia**

Nanotechnology Engineering | Data Science | Machine Learning

[GitHub Profile](https://github.com/diegoegrc)

