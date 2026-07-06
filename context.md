# Project Specifications: Company Bankruptcy Prediction (Classification)

This document contains the exact specifications for generating machine learning code. Your role as an AI Agent is to generate **only** the code in a **Jupyter Notebook (.ipynb)** format.

**ATTENTION - EXECUTION ENVIRONMENT:** The code must run **fully and exclusively in Google Colab** (not locally). You must use appropriate Colab methods (e.g., file upload or Google Drive mount, but default to reading the file locally in the Colab environment).

All comments inside the code must be in **English**, according to the assignment requirements.

---

## 1. Data
The dataset to be used is the file: `Dataset`.
Each row refers to a separate company. The data includes:
- Company performance indicators (first 8 columns).
- Three binary activity indicators.
- Company status: The column `ΕΝΔΕΙΞΗ ΑΣΥΝΕΠΕΙΑΣ (=2) (ν+1)`. The value `1` means "all good" (healthy), while the value `2` means "declared bankruptcy".
- Year (the last column `ΕΤΟΣ`).

---

## 2. Code Implementation Steps (Data Preprocessing & EDA)
1. **Loading:** Read the data (Pandas) from the CSV file.
2. **Plots (Data Visualization):**
   - **Figure 1:** Display the number of healthy and bankrupt companies, per year.
   - **Figure 2:** The min, max, average value for each performance indicator. This must consist of 2 subfigures: one for healthy companies and one for bankrupt ones.
3. **Data Checking:** Check for missing records (NaNs) and print an appropriate warning message to the user.
4. **Normalization:** Normalize the data in the `[0,1]` range using a MinMaxScaler technique (Map MinMax).

---

## 3. Model Training and Evaluation
5. **Cross-Validation:** Use `Stratified K-Fold` with **4 folds**.
6. **Per-Fold Process (in a Loop):**
   - **Print Distribution:** Print to the screen the number of bankrupt and healthy companies in both the train set and the test set.
   - **Balancing the Train Set:** If the ratio is more than 3 healthy to 1 bankrupt, perform random sampling (undersampling) on the healthy companies of the train set, so that the final ratio is exactly **3 healthy / 1 bankrupt**.
     - *Attention:* The healthy companies removed from the train set **must not** be added to the test set.
     - Print the new distributions in the train / test sets after balancing.
   - **Models to Train:**
     1. Linear Discriminant Analysis (LDA)
     2. Logistic Regression
     3. Decision Trees
     4. Random Forests
     5. k-Nearest Neighbors (k-NN)
     6. Naïve Bayes
     7. Support Vector Machines (SVM)
     8. *One additional model of your choice* (e.g., XGBoost or Gradient Boosting) - Add a brief description (in a comment/print) of which one was chosen.
   - **Evaluation per Model:**
     - Create and display **Confusion Matrices (as figures)** for both the train and test sets.
     - Calculate the metrics: `Accuracy`, `Precision`, `Recall`, `F1 score`, `AUC ROC` for train and test sets.
     - The results must be printed with an accuracy of 2 decimal places.
     - Record in a central **Pandas DataFrame** the following information as a new row: `Classifier Name`, `Training or test set`, `Balanced or unbalanced train set`, `Number of training samples`, `Number of non-healthy companies in training sample`, `True positives TP`, `True negatives TN`, `False positives FP`, `False negatives FN`, `ROC-AUC`.

---

## 4. Exporting Results and Final Analysis
7. **Save CSV:** After all folds are completed, save the DataFrame with the results to a file named `balancedDataOutcomes.csv`.
8. **Automate Report Data:** Since post-processing is needed for the report, write code that:
   - Converts `balancedDataOutcomes.csv` to Excel (`.xlsx`).
   - Calculates (based on TP, TN, FP, FN columns) and adds as new columns to the DataFrame the metrics: Accuracy, Precision, Recall, F1 score, and two additional metrics of your choice (e.g., Specificity, False Positive Rate).
   - Creates plots comparing the F1 scores of the models (to highlight the best model).

---

**Final Reminders for the Agent:**
- Write ONLY the Python code, properly organized in cells.
- Ensure all libraries can be installed/are available in Google Colab.
- Do not write dummy/placeholder code. The implementation must be complete and ready to run.
