# Berk Ötün
**Computer Engineering | Machine Learning & Data Science**

Computer Engineering senior & R&D Team member at İstinye University AI Club. I focus on building measurable, leak-free machine learning models and end-to-end systems.
Stack: Python, Pandas, NumPy, Scikit-learn, OpenCV.

---

## Case Studies

### 1. FlyRank AI - SEO Content Decay Prediction
* **The Problem:** Predict which pages would lose search traffic over time, using noisy daily Google Search Console data in Parquet format. The main technical risk was target leakage: features that quietly inflate accuracy during training because they already contain the answer.
* **What I Did / Decided:** I processed the raw data with Pandas and designed monthly analytic data contracts for over 330,000 rows. Instead of rushing to train, I built controlled leakage tests with Scikit-learn (DecisionTree Classifier) to find and strip out the features that leaked the label.
* **Outcome:** A leakage-free Random Forest that beat the rule-based baseline on client domains it had never seen during training (F1 0.983 against 0.803). I exported a ranked action list for 52,000+ pages and tightened the decision rules by reporting edge cases such as "zero-click" searches. The output is a prioritization signal for human review, not an automated trigger.
* **Read the paper:** [Predicting SEO Content Decay](https://berkotun.github.io/flyrank-ml-internship/)

### 2. Kaggle - Predicting Irrigation Need
* **The Problem:** Predicting agricultural irrigation needs on a massive dataset (640,000 x 21). The critical issue was severe class imbalance; the "High" irrigation need class made up only 3.3% of the training data.
* **What I Did / Decided:** I managed the data preparation and cross-validation pipeline. To force the model to care about the minority class, I applied balanced class weights and added an extra 2x penalty multiplier specifically for the "High" class. I optimized decision thresholds on Out-Of-Fold predictions.
* **Outcome:** Achieved a 92% recall rate on the critical "High" class. The pipeline secured a top 19.7% finish (852nd out of 4,316 teams) globally.

---

## Ask My AI Agent

Want to know more about the data preparation, the leakage tests, or how I picked the thresholds? I set up an agent that answers questions about this work.

[Chat with my AI Copilot here](https://poe.com/berk-ai-bot)

---

## Contact
* **FlyRank source code & leakage tests:** [github.com/berkotun/flyrank-ml-internship](https://github.com/berkotun/flyrank-ml-internship)
* **GitHub:** [github.com/berkotun](https://github.com/berkotun)
* **Email:** berk.otunn@gmail.com
