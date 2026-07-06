# Corporate Bankruptcy Prediction

## Description
This repository contains a supervised machine learning classification project aimed at predicting company bankruptcy from financial performance indicators and related company activity features.

## Full Project Report
> 📖 **Comprehensive Project Report:** A detailed write-up including error analysis, algorithm comparisons, and business constraints is available [here on Notion](https://yellow-cave-99e.notion.site/Corporate-Bankruptcy-Prediction-39555a554eb1809eb951cbf07d20e35a).

## Report Table of Contents
<details>
<summary>Open report outline</summary>

1. Introduction
   - Problem Description
   - Data Description
   - Purpose
2. Data Preprocessing & Visualization
   - Missing Values
   - Visualization
   - Normalization
3. Methodology
   - Data Splitting
   - Handling Class Imbalance
   - Classification Models
4. Results and Evaluation
   - Metrics
   - Confusion Matrices
   - Algorithm Comparison
   - Business Constraints
5. Conclusions
   - Summary of Findings
   - Final Recommendation

</details>

## Repository Structure
- `Company_Bankruptcy_Prediction.ipynb`: Main Google Colab notebook containing the full preprocessing, training, cross-validation, balancing, and evaluation pipeline.
- `context.md`: Original project specifications and assignment instructions used to shape the implementation.
- `Dataset.xlsx`: Raw dataset with financial indicators, activity flags, bankruptcy status, and year information.
- `balancedDataOutcomes.xlsx`: Exported evaluation workbook summarizing model performance across folds and train/test splits.

## Models Evaluated
The pipeline evaluates multiple classification algorithms, including Linear Discriminant Analysis (LDA), Logistic Regression, Decision Tree, Random Forest, k-Nearest Neighbors (k-NN), Naive Bayes, Support Vector Machine (SVM), and Gradient Boosting.

## Usage
This project is intended to be run in Google Colab.

1. Open `Company_Bankruptcy_Prediction.ipynb` in Google Colab.
2. Upload `Dataset.xlsx` to your Colab environment when prompted, or place it in the working directory used by the notebook.
3. Run the notebook cells in order to preprocess the data, train the models, perform cross-validation, and generate the evaluation outputs.

## Notes
- The notebook was designed for a Colab execution environment rather than local execution.
- The generated CSV and Excel outputs capture the model evaluation results for later reporting and comparison.