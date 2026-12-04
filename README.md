## **CDDS Project**

**Student Name: Tafadzwanaishe L. Hove**

Group Number: Group 9**

**Title: Development of a Machine Learning-Based Clinical Decision Support System for Predicting Preanalytical Specimen Hemolysis and Supporting Laboratory Specimen-Management Decisions**

## **ABSTRACT**
Hemolysis, the rupture of red blood cells resulting in the release of intracellular contents into the serum or plasma, is one of the most persistent and costly preanalytical errors in clinical laboratories. It can significantly delay patient results, lead to unnecessary repeat testing, complicate clinical decisions, and increase overall healthcare costs. In current laboratory practices, hemolysis is typically detected only after the specimen has been analyzed, making proactive intervention nearly impossible. 

This research project aims to address this problem by developing a machine learning (ML) clinical decision support system (CDSS). By utilizing routinely available laboratory and specimen-collection information, the proposed CDSS predicts the likelihood of blood specimen hemolysis *before* analysis. The ultimate goal is to shift laboratory workflows from reactive detection to proactive prevention, thereby improving laboratory efficiency, reducing costs, and enhancing patient safety. 

This project utilizes the publicly available AACC/ADLM “Help with Hemolysis” dataset from Kaggle, which contains real, de-identified clinical laboratory data from a large academic medical center. The primary outcome variable is a binary classification of hemolysis risk (high risk vs. acceptable) based on whether the hemolysis index exceeds the redraw threshold specified in the dataset.

## **METHODOLOGY**

**3.1 Project Approach**
This project follows a supervised machine learning approach to solve the problem of preanalytical hemolysis. The primary objective is to create an interpretable, clinically actionable model that flags high-risk specimens immediately post-collection but prior to analysis at the laboratory receiving desk.

**3.2 Model Architecture**
To maintain clinical interpretability, three standard ML models were developed and compared:
*   **Logistic Regression:** Serves as the baseline model, providing interpretable coefficients to understand the linear relationship between variables.
*   **Decision Tree:** Used to capture non-linear relationships and establish clear, rule-based pathways for hemolysis risk.
*   **Random Forest:** An ensemble method utilized to improve predictive accuracy and reduce overfitting by aggregating multiple decision trees.

**3.3 Data Preprocessing & Leakage Control**
To ensure robust and clinically valid results, strict data handling protocols were applied:
*   **Leakage-Safe Splitting:** Implemented `GroupShuffleSplit` (grouped by Patient/Encounter ID) to ensure the same patient did not appear in both training and testing sets.
*   **Class Imbalance:** The dataset exhibited class imbalance (approx. 8% high-risk hemolysis). SMOTE (Synthetic Minority Over-sampling Technique) was applied **only within the training folds** to prevent data leakage.
*   **Feature Engineering:** High-cardinality `Collector ID` features were grouped into frequency buckets (high-volume vs. low-volume) rather than used as raw identifiers to prevent overfitting.
*   **Preprocessing:** Handled missing values via median/mode imputation. Categorical variables were one-hot encoded, and numerical variables were standardized.

## **RESULTS**

The Random Forest model achieved the best overall performance, balancing interpretability with predictive power. 
*   **Accuracy:** 82%
*   **Sensitivity (Recall):** 71%
*   **Specificity:** 83%
*   **ROC-AUC:** 0.79

**Clinical Significance of Results:** In a CDSS for hemolysis, Sensitivity is the most critical metric. A false negative (missing a hemolyzed sample) leads to delayed results and patient harm. A false positive (flagging a normal sample) merely results in a minor quality check delay. The Random Forest ROC-AUC of 0.79 aligns closely with the top-performing models from the AACC 2023 competition (which ranged from 0.75 to 0.82).

The model was successfully integrated into an interactive Streamlit CDSS prototype (`app.py`). To prioritize sensitivity in the prototype, the alert threshold was lowered to 10%. When triggered, the CDSS displays the precise action aligned with prediction timing: *"High risk of hemolysis predicted. Consider immediate recollection/review of collection technique prior to analyzer loading to prevent result delay."*

## **PROJECT DELIVERABLES**

*   **Presentation Slides (PDF):** [Click here to view the presentation](https://docs.google.com/presentation/d/1WK6LFPGwNv_tGZpiIvULqIQcvGPG7WlkccTBfCN4zzg/edit?usp=sharing)
*   **Project Presentation Video:** [ Click here to watch the presentation](https://docs.google.com/videos/u/0/d/11hnwu9QwN5IOiI-cMl0GtjVCfYEVywKZg-9O7ar57RA/play?usp=chrome_extension_sharing)
*   **Dataset:** [AACC/ADLM Help with Hemolysis Kaggle Dataset](https://www.kaggle.com/competitions/aacc-2023-helpwithhemolysis) 

    *(Note: Dataset must be downloaded directly from Kaggle. Place `hemolysis_index_results.csv` and `redraw_thresholds.csv` in the root directory before running the notebook).*
    
*   **Code Execution:** The full model training and evaluation pipeline is available in the `hemolysis_prediction.ipynb` file located in this repository. The interactive CDSS prototype is built using Streamlit in the `app.py` file.
