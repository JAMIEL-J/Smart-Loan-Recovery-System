# Smart Loan Recovery System with Machine Learning

This project focuses on building a smart loan recovery system using machine learning. The system analyzes borrower data to predict the likelihood of loan default and assigns a dynamic recovery strategy based on the borrower's risk profile. This helps financial institutions to optimize their collection efforts, reduce costs, and improve recovery rates.

## Dataset

The project uses a loan recovery dataset (`loan-recovery.csv`) that contains borrower profiles, loan details, and repayment histories. The key attributes in the dataset include:

*   **Demographic Information:** Age, gender, employment type, monthly income, and number of dependents.
*   **Loan Details:** Loan amount, loan tenure, interest rate, and collateral value.
*   **Repayment History:** Payment history (on-time, delayed, missed), number of missed payments, and days past due.
*   **Collection Efforts:** Collection methods used, number of recovery attempts, and legal actions taken.
*   **Loan Recovery Status:** Whether the loan was fully recovered, partially recovered, or written off.

## Analysis and Modeling

The project involves the following steps:

1.  **Exploratory Data Analysis (EDA):** The notebook `main.ipynb` performs a detailed EDA to understand the relationships between different variables. It includes visualizations of:
    *   Loan amount distribution and its relationship with monthly income.
    *   The impact of payment history on loan recovery status.
    *   The effect of missed payments on loan recovery.
    *   The relationship between monthly income, loan amount, and recovery status.

2.  **Borrower Segmentation:** K-Means clustering is used to segment borrowers into different risk categories based on their financial and behavioral data. The segments are:
    *   High Income, Low Default Risk
    *   Moderate Income, High Loan Burden
    *   Moderate Income, Medium Risk
    *   High Loan, Higher Default Risk

3.  **Predictive Modeling:** A Random Forest Classifier is trained to predict the probability of a borrower defaulting. The model uses features like age, monthly income, loan amount, and payment history to generate a risk score for each borrower.

4.  **Dynamic Recovery Strategy:** Based on the predicted risk score, a dynamic recovery strategy is assigned to each borrower. The strategies include:
    *   **Low Risk (Risk Score < 0.50):** Automated reminders and monitoring.
    *   **Moderate Risk (0.50 <= Risk Score <= 0.75):** Settlement offers and repayment plans.
    *   **High Risk (Risk Score > 0.75):** Immediate legal notices and aggressive recovery attempts.

## Files

*   `main.ipynb`: Jupyter Notebook containing the complete analysis, modeling, and strategy assignment.
*   `loan-recovery.csv`: The dataset used for the analysis.
*   `requirements.txt`: A list of Python libraries required to run the project.

## How to Use

1.  **Clone the repository:**
    ```
    git clone https://github.com/your-username/smart-loan-recovery-system.git
    ```
2.  **Install the dependencies:**
    ```
    pip install -r requirements.txt
    ```
3.  **Run the Jupyter Notebook:**
    ```
    jupyter notebook main.ipynb
    ```

