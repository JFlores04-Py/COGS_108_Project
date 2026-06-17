# Mental Health Subreddit NLP Analysis

**Classifying Depression vs. Anxiety posts using Machine Learning (90% Accuracy).**

## 🚀 The Project
Analyzed 40,000+ Reddit posts from r/depression and r/anxiety to detect seasonal trends and build a text classifier.  
**Business Application:** This pipeline can be used for customer feedback analysis, support ticket categorization, or chatbot triage in healthcare.

## 📊 Key Results
- **Model Accuracy:** 90% on test data (Logistic Regression + TF-IDF).
- **Confidence:** Model maintains >90% confidence on new, unseen text samples.
- **Feature Engineering:** Built custom keyword dictionaries (11 depression terms, 7 anxiety terms) and mapped seasonality from timestamps.

## 🛠️ Tech Stack
- Python (Pandas, NumPy)
- Scikit-learn (TF-IDF, Logistic Regression, Train/Test Split)
- Matplotlib / Seaborn (Visualizations)

## 📁 How to Run
Open the Jupyter Notebook: `03-FinalProject.ipynb`
Run all cells. The model trains automatically on the included `.csv` data.

## 🔍 Example Predictions
| Post | Prediction | Confidence |
| :--- | :--- | :--- |
| "I feel so empty and hopeless..." | Depression | 95.9% |
| "My heart won't stop racing..." | Anxiety | 90.2% |
