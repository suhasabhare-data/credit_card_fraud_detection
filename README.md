# CREDIT CARD FRAUD DETECTION
<img width="735" height="400" alt="image" src="https://github.com/user-attachments/assets/7fd03fa5-a9a9-4100-998e-dc4db30ac223" />

📁 Dataset Overview
File: creditcard_csv[1].csv
Contents: Anonymized credit card transactions with the following columns:
- V1 to V28: PCA-transformed features
- Time: Seconds elapsed between transactions
- Amount: Transaction value
- Class: Fraud indicator (1 = Fraud, 0 = Legitimate)
- ---

🧪 Project Workflow
✅ Step-by-Step Actions
- 🔹 Data Loading
df = pd.read_csv('creditcard_csv[1].csv')
- 🔹 Data Preparation
- Split features and target
- Train-test split
- Scale features using StandardScaler
- 🔹 Baseline Model
- Train Logistic Regression
- Evaluate accuracy, precision, recall, F1-score
- 🔹 Feature Engineering
df['Hour'] = df['Time'] // 3600
df['Log_Amount'] = np.log1p(df['Amount'])
- 🔹 Re-prepare Data
- Include new features
- Re-scale and split
- 🔹 Hyperparameter Tuning
GridSearchCV(LogisticRegression(), param_grid={'C': [...], 'solver': [...]})
- 🔹 Tuned Logistic Regression
- Train with best parameters
- Evaluate performance
- 🔹 Ensemble Model
RandomForestClassifier(class_weight='balanced')
- 🔹 Model Evaluation
- Compare metrics across models
- Visualize results
- ---

📊 Key Findings
- Logistic Regression had high accuracy but low recall for fraud detection.
- Feature engineering and tuning improved F1-score.
- RandomForestClassifier outperformed Logistic Regression in recall and overall robustness.
- ---

📈 Model Performance Summary

<img width="471" height="87" alt="image" src="https://github.com/user-attachments/assets/eb3cfe28-063b-475c-9896-36782e5cde93" />
<br>

 
🚀 How to Run This Project
🔧 Setup Instructions
- Download the Notebook
- Save the .ipynb file locally or open in Google Colab
- Mount Google Drive (if needed)
from google.colab import drive
drive.mount('/content/drive')
---

- Install Dependencies
pip install scikit-learn pandas numpy matplotlib seaborn
- Upload Dataset
- Place creditcard_csv[1].csv in /content/drive/MyDrive/Colab Notebooks/
- Or update the file_path variable accordingly
- Run the Notebook
- Execute cells sequentially from top to bottom
- View outputs and visualizations as they appear

