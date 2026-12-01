# Notebooks

This directory contains the Jupyter Notebook used for the Hospital Readmission Prediction and Patient Clustering project.

## Available Notebook

### `hospital_readmission_analysis.ipynb`

The main notebook contains the complete machine-learning workflow, including:

1. **Exploratory Data Analysis (EDA):** Understanding dataset structure, feature distributions, missing values, and readmission patterns.
2. **Data Preprocessing:** Handling missing values, encoding categorical variables, feature scaling, and patient-wise train-test splitting.
3. **Supervised Learning:** Implementing and comparing Logistic Regression, LDA, QDA, KNN, Decision Tree, Random Forest, and Artificial Neural Network models.
4. **Dimensionality Reduction:** Applying Truncated SVD and evaluating its effect on classification performance.
5. **Model Optimization:** Random Forest hyperparameter tuning, class weighting, and decision-threshold adjustment.
6. **Unsupervised Learning:** Applying K-Means, K-Medoids, and Hierarchical Clustering for patient encounter segmentation.
7. **Model Evaluation:** Comparing classification and clustering performance using appropriate evaluation metrics.
8. **Conclusion:** Discussing key findings, observations, and limitations.

## How to Run

1. Install the required Python dependencies using the `requirements.txt` file in the root directory.
2. Launch Jupyter Notebook or JupyterLab.
3. Open `hospital_readmission_analysis.ipynb`.
4. Execute the cells sequentially.

The notebook retrieves the dataset from the UCI Machine Learning Repository using `ucimlrepo`, so an active internet connection is required during data loading.

## Notes

- The notebook includes code, visualizations, model evaluations, and experimental findings.
- Results and observations are documented within the notebook.
- This project is intended for academic and exploratory machine-learning purposes.