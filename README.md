# Loan Default Prediction and Expected Loss Calculation
This project focuses on building and evaluating machine learning models to predict the probability of loan default. Using this prediction, it further calculates the Expected Loss (EL) for each loan, a critical metric in financial risk management.

 Dataset
The analysis is performed on the Task 3 and 4_Loan_Data.csv dataset, which contains the following key features:

customer_id: Unique identifier for each customer.

credit_lines_outstanding: Number of open credit lines.

loan_amt_outstanding: The outstanding amount of the loan.

total_debt_outstanding: The total outstanding debt of the customer.

income: The customer's income.

years_employed: Number of years the customer has been employed.

fico_score: The customer's FICO credit score.

default: The target variable (1 if the customer defaulted, 0 otherwise).

 Methodology & Workflow
The project follows a structured machine learning workflow:

Data Preprocessing: The features are scaled using StandardScaler to ensure that all variables contribute equally to model performance.

Model Training: Three different classification algorithms are trained and evaluated:

Logistic Regression

Decision Tree Classifier

Random Forest Classifier

Model Evaluation: Models are compared based on their ROC AUC score and a detailed classification_report (including precision, recall, and F1-score). The class_weight='balanced' parameter is used to handle the imbalance in the target variable.

Expected Loss (EL) Calculation: The best-performing model is used to predict the Probability of Default (PD). The Expected Loss is then calculated using the industry-standard formula:

EL = PD × EAD × LGD

PD (Probability of Default): Predicted by our final model.

EAD (Exposure at Default): The outstanding loan amount (loan_amt_outstanding).

LGD (Loss Given Default): Calculated as 1 - Recovery Rate. A Recovery Rate of 10% is assumed for this project.

Output: The final predictions, including the calculated Expected Loss for each loan in the test set, are saved to expected_loss_predictions.csv.

 Tech Stack
Python 3.x

Pandas: For data manipulation and analysis.

NumPy: For numerical operations.

Scikit-learn: For machine learning model implementation, preprocessing, and evaluation.

Jupyter Notebook: For interactive development and analysis.

 File Structure
.
├── main.ipynb                 # The main Jupyter Notebook with all the analysis and modeling code.
├── Task 3 and 4_Loan_Data.csv      # The raw input dataset used for training and testing.
└── expected_loss_predictions.csv   # The output file with test data and calculated Expected Loss.

 How to Run the Project
Prerequisites: Ensure you have Python and the necessary libraries installed. You can install them using pip:

pip install pandas numpy scikit-learn jupyterlab

Clone the Repository:

git clone https://github.com/your-username/your-repository-name.git
cd your-repository-name

Launch Jupyter:

jupyter lab

Run the Notebook: Open project 7.ipynb and run the cells sequentially from top to bottom. The script will process the data, train the models, and generate the expected_loss_predictions.csv output file.

许可 (License)
This project is licensed under the MIT License. See the LICENSE file for details.