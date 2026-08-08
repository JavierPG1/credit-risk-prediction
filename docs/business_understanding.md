## Business Understanding 

NovaBank is a financial institution that provides personal loans to individual customers.
During the last few years, the bank has experienced an increase in loan defaults.
When a customer defaults, the bank may lose:
- The remaining loan balance.
- Expected interest revenue.
- Operational costs related to collection.
- Additional resources required for recovery.

At the same time, rejecting too many customers can also hurt the business because potentially good customers may be
denied credit.
Therefore, the Risk Department wants to improve the current credit assessment process.

### 1. Business Problem
NovaBank has experienced an increase in loan defaults and currently needs a better way to assess the risk associated with loan applicants. 

### 2. Business Objective
Improve the credit assessment process by identifying high-risk customers and reducing potential financial losses caused by loan defaults, while avoiding unnecessary rejection of low-risk customers.

### 3. Data Science Objective
This scenario is a classification and risk prediction problem. We will use historical data, to estimate the probability that a customer will default, while using machine learning algorithms to identify which characteristics are important to consider before approving a loan.

### 4. Stakeholders
- Data Science Team: Responsible for developing and evaluating the predictive solution.
- Risk Management: Responsible for evaluating whether the model meets business requerements and supports the bank's risk strategy.
- Credit Analysts: Use customer information and risk assessments to support credit approval decision. They need to assess the customer's credit risk before approving a loan.

### 5. Business Impact 
The proposed solution could help NovaBank:

- Reduce financial losses caused by loan defaults.
- Improve credit approval decisions.
- Improve the identification of high-risk customers.
- Avoid unnecessarily rejecting low-risk customers.
- Improve the allocation of credit and collection resources.

### 6. Success Criteria 

    - Business Success Criteria: 
    The business solution should provide useful risk information that helps the Risk Department make better credit decisions, while balancing the cost of approving high-risk customers and rejecting potentially good customers.

    - Model Success: 
    Accuracy alone is not sufficient for this problem. We will evaluate the model using the confusion matrix and metrics such as precision, recall, and F1-score. Additional metrics such as ROC-AUC and PR-AUC may also be considered depending on the class distribution and business requirements.

### 7. Prediction Errors 

![Confusion Matrix](../images/Matriz_confusion.png)

True / False - Did the model get it right?

Positive: Defaulter (Default)
Negative: Good customer (NO Default)

    - TP: Correctly identified a defaulter.
    - FP: Good customer incorrectly classified as high-risk
    - FN: Defaulter incorrectly classified as low-risk.
    - TN: Correctly identified a non-defaulter.

A false negative may be more costly because the bank may approve a loan to a high-risk customer who eventually defaults, potentially resulting in financial losses and collection costs. A false positive may represent a lost business opportunity because a potentially good customer could be rejected.


