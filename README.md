# Loan Default Prediction

## Project Overview
The project used machine learning to predict whether a credit card customer is likely to default on their payment in the following month.
The project analyzed historical customer data, identified factors associated with payment default, and developed classification models that could help improve credit risk assessment.

## Problem Statement
Financial institutions face the risk of customers failing to make their required credit card payments.
This project aims to investigate patterns associated with payment default and build machine learning models to predict whether a customer will default on their next payment.

## Project Objectives
The main objectives are to:
- Explore and understand the credit card customer dataset.
- Identify factors associated with payment default.
- Perform data cleaning and exploratory data analysis (EDA).
- Build classification models to predict customer default.
-  Evaluate, analyse and compare the performance of the models.
-  Identify important features involving and influencing predictions.
-  Provide recommendations for improving credit risk assessment.

## Dataset  
The project used the Default of Credit Card Clients dataset from the UCI Machine Learning Repository.
Dataset source: https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients
The dataset contained information about credit card customers, including demographic information, credit limits, repayment history, bill amounts, payment amounts, and payment default status for 30,000 customers
The target variable is "default.payment.next.month".
0 – No default.
1 – Default.
The dataset was inspected for missing values and duplicate records. None were found. 

## Tools 
The project made use of:
- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- GitHub

## Machine Learning Models
The following classification algorithms were developed and compared:
1. Logistic Regression
2. Random Forest Classifier
Model evaluation included precision, recall, F1-score, and confusion matrices.

## Project Workflow
1. Data Preparation
  - Loaded and inspected the dataset
  - Checked for missing values and duplicates
  - Excluded the ID column from modelling.
  - Seperated the features and target variables
  - Split the data into 80% training and 20% testing sets.
    
2. Exploratory Data Analysis (EDA)
   The analysis explored:
   - Distribution of default and non-default customers.
   - Default rates across repayment status categories.
   - Six-month repayment delay trends.
   - Credit limit distribution by default status.
   - Credit utilization by default status.
     
3. Model Development
   Two classification algorithms were developed:
   **a. Logistic Regression**
   - Used as a baseline classification model.
   - Input features were standardised before training.
  
   **b. Random Forest**
   - Built using 200 decision trees
   - Balanced class weights were applied to address the target imbalance.
     
4. Model evaluation and comparison.
   Both model were evaluated using:
   - Accuracy
   - Precision
   - Recall
   - F1-score
   - Confusion Matrix
  
  # Model Result
  |Evaluation Metric | Logistic Regression | Random Forest
  |--- |---:|---:|
  | Accuracy | 80.77% | 81.33%
  | Precision | 68.68% | 64.72%
  | Recall | 23.96% | 34.29%
  | F1-score | 35.53% | 44.83%

 precision, recall and F1-score are reported for the default class(class 1).

The final Random Forest model was retrained on the full trainig set and evaluated on the held_out test dataset. it achieved the following results:
- Accuracy: 78.57%
- Precision: 51.47%
- Recall: 54.26%
- F1_score: 52.82%

Random Forest achieved recall and F1-score, identifying more actual defaulters than logistic Regression. it was therefore selected as the preferred model for this project.

  ## Key Findings
- Approximately 22.12% of customers in the dataset defaulted, while 77.88% did not.
- Recent repayment behaviour was strongly associated with default.
- Customer who eventually defaulted generally showed higher repayment delays.
- Defaulters had a higher median credit utilisation
- PAY_0 (recent repayment status) was the most important feature in the Random Forest Model.
Other important features included credit limit, age, bill amount and payment amounts.

## Recommendations
- Strengthen monitoring of customers with repeated repayment delays.
- Pay closer attention to customers with high credit utilisation.
- consider multiple customer characteristics when assessing credit risk.
- Further improve and validate predictive models before practical deployment.

## Project Limitations
Although Random Forest performed better in identifying defaulters, it still missed some actual defaulters. Further model improvement, evaluation and validation are necessary before the model before the model can be considered for real-world credit decisions.

The findings show associations between customers characteristics and payment default; they do not establish causation.

## Project Structure
The repository contains:
- README.md - Project introduction and documentation.
- Loan_default_prediction.ipynb - Main analysis and machine learning notebook
- Requirements.txt- Python libraries required for the project.
- Reports- Project report and presentation materials.

# How to Run the Project
## Prerequisites
To run this project, you will need:
- Python 3.x
- Anaconda Navigator or Jupyter Notebook or google colab
- Git (optional, for cloning the repository
## 1. Clone or Download the Repository
Clone the repository using:
git clone
https://github.com/gsaving43-code/loan-default-prediction.git
Alternatively,download the repository as a zip file from Github and extract it to your computer.
## 2. Download the Dataset
The dataset is provided through an external download link in this README. Download the dataset before running the notebook. Ensure that the dataset is accesible at the file location expected by the notebook.
## 3. Install Dependencies
Open Anaconda prompt or terminal, navigate to the project directory, and install the required python libraries:
'''bash
pip install -r requirements.txt
'''
## 4. Open the Project Notebook
Launch Jupyter Notebook or Jupyterlab and navigate to the project directory.
open:
'''bash
notebooks/Main_Credit_Card_Default_Prediction.ipynb
'''
## 5. Run the Notebook
Run the notebook cell sequentially, from the beginning to the end, to produce the projects data exploration, preprocessing, model development, evaluation and findings.

Note: Ensure that the dataset is downloaded and its file path is correctly specified before executing the notebook.

## Group Members
The project is being carried out collaboratively as part of a group Data Science Capstone Project and the members includes:
- Grace Olunumelu (@Graceugo)
- Adedamola Samuel(@adedamolasamuel)
- Winner Okoro (@gsaving)
- Osaze Daniel (@osazedaniel6)
- Abdulsamad Adeleye (@abdulsamadadeleye)
- Amah Excellence (@amahexcellence-source)
- Emmanuel Atem (@Agbatemma)
- Olabode Timilehin
- Usman Wasiu
- David Laaki

## Project Status
This project was completed collaboratively as part of the Techcrush Data Science programme.
