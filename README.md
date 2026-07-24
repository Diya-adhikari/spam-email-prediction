# 📧 Email Spam Detection using Machine Learning

## 📌 Project Overview
This project implements a **Spam Email Classification Model** using **TF-IDF vectorization** and a **Naive Bayes classifier**.  
The goal is to automatically classify emails as **Spam** or **Not Spam** based on their textual content.

---

## ⚙️ Tech Stack
- **Python**
- **Libraries**: NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn
- **Model**: Multinomial Naive Bayes
- **Dataset**: `email_spam.csv` (3,000 emails with labels)

---

## 📂 Repository Structure
- `mail.ipynb` → Jupyter Notebook with preprocessing, training, and evaluation steps.
- `email_spam.csv` → Dataset containing email text and labels.
- `results/` → Contains confusion matrix and classification report visualizations.

---

## 🧹 Data Preprocessing
- Removed missing/empty email entries.
- Converted text to lowercase and stripped whitespace.
- Applied **TF-IDF Vectorization** for feature extraction.
- Split dataset into **Training (80%)** and **Testing (20%)** sets.

---

## 📊 Model Performance

### ✅ Accuracy
- Overall accuracy: **~89.8%**

### 📉 Confusion Matrix
|                | Predicted Not Spam | Predicted Spam |
|----------------|--------------------|----------------|
| **Actual Not Spam** | 501                | 0              |
| **Actual Spam**     | 61                 | 38             |

### 📑 Classification Report
- **Not Spam** → Precision: 0.89, Recall: 1.00, F1-score: 0.94  
- **Spam** → Precision: 1.00, Recall: 0.38, F1-score: 0.55  
- **Overall Accuracy** → 0.90  
- **Macro Avg** → Precision: 0.95, Recall: 0.69, F1-score: 0.75  
- **Weighted Avg** → Precision: 0.91, Recall: 0.90, F1-score: 0.88  

---

## 📈 Visualizations
- Confusion Matrix Heatmap
- Classification Report Table
<img width="1293" height="948" alt="Screenshot 2026-07-24 214728" src="https://github.com/user-attachments/assets/ee3c3736-497b-4832-9f6a-305786044262" />


<img width="1092" height="358" alt="Screenshot 2026-07-24 214736" src="https://github.com/user-attachments/assets/8b989a0f-d865-4aa7-94d0-17fdf5d4c6a0" />

---

