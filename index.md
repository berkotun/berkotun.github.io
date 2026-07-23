# Berk Ötün
**Computer Engineering | Machine Learning & Data Science**

Computer Engineering senior & R&D Team member at İstinye University AI Club. I focus on building measurable, leak-free machine learning models and end-to-end systems. 
Stack: Python, Pandas, NumPy, Scikit-learn, OpenCV.

---

## 🛠 Case Studies

### 1. FlyRank AI - SEO Content Decay Prediction
* **The Problem:** The goal was to predict which web pages would lose search traffic over time using noisy daily Google Search Console data (Parquet format). The biggest technical risk was target leakage—features that would falsely inflate the model's accuracy during training.
* **What I Did / Decided:** I processed the raw data using Pandas to design monthly analytic data contracts for over 330,000 rows. Instead of rushing to train, I built controlled leakage tests using Scikit-learn (DecisionTree Classifier) to identify and strip out features that leaked the target variable.
* **Outcome:** Deployed a reliable, leakage-free model. Exported automated action plans for 52,000+ pages and refined corporate decision rules by reporting edge cases like "zero-click" searches.

### 2. Kaggle - Predicting Irrigation Need
* **The Problem:** Predicting agricultural irrigation needs on a massive dataset (640,000 x 21). The critical issue was severe class imbalance; the "High" irrigation need class made up only 3.3% of the training data.
* **What I Did / Decided:** I managed the data preparation and cross-validation pipeline. To force the model to care about the minority class, I applied balanced class weights and added an extra 2x penalty multiplier specifically for the "High" class. I optimized decision thresholds on Out-Of-Fold predictions.
* **Outcome:** Achieved a 92% recall rate on the critical "High" class. The pipeline secured a top 19.7% finish (852nd out of 4,316 teams) globally.

---

## 🤖 Ask My AI Agent

Have specific questions about my data preparation pipelines, target leakage testing, or threshold optimization decisions? Chat with my AI representative to dive deeper into my technical architecture and problem-solving approach.
👉 **[Chat with my AI Copilot here](https://poe.com/berk-ai-bot)** 

---

## 📬 Contact
* **FlyRank Source Code & Leakage Tests:** [github.com/berkotun/flyrank-ml-internship](https://github.com/berkotun/flyrank-ml-internship)
* **GitHub:** [github.com/berkotun](https://github.com/berkotun)
* **Email:** berk.otunn@gmail.com
