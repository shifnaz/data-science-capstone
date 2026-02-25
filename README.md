# data-science-capstone
Comprehensive final project integrating the full data science lifecycle (Report &amp; Presentation).

# Capstone Project: Predictive Analytics for Tourism Marketing (2021)

## 📌 Project Overview
This Capstone project aims to optimize marketing efforts for a tourism company by predicting which existing customers are most likely to purchase a newly launched long-term travel package. 

## 📊 Business Problem
The company needs to move away from "mass marketing" and toward "targeted marketing." By identifying the specific profile of a customer who buys a package, the company can increase its conversion rate and reduce marketing spend.

## 🛠️ Technical Workflow & Model Evolution
I implemented and compared four different classification algorithms to find the most robust solution:
1. **Logistic Regression & LDA:** Established a baseline for linear classification.
2. **Naive Bayes:** Tested for probabilistic stability.
3. **AdaBoost (The Best Performer):** Leveraged boosting to handle complex patterns in the data, achieving the highest predictive accuracy.

**Key Technical Challenge:** Addressed "Class Imbalance" (where the number of people who bought the package was much smaller than those who didn't) and evaluated the models using **Precision, Recall, and AUC-ROC** rather than just simple Accuracy.

## 📈 Key Business Recommendations
* **Segmented Targeting:** Most customers are salaried; long-term packages should be promoted during primary holiday seasons (Christmas/New Year).
* **Product Personalization:** Packages should be categorized by "Interest Groups" (Adventure, Relaxation, Children-centric) to increase the likelihood of purchase.

## 💡 2026 Perspective
Looking back at this project, I see how my documentation standards have matured:
* **Code Commenting:** Today, I would include detailed comments within the code blocks to explain the mathematical trade-offs between precision and recall, as well as the tuning of the AdaBoost hyperparameters, ensuring the model's logic is fully explainable to stakeholders.
