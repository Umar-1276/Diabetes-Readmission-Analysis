🩺 Diabetes Readmission Analysis: Patterns, Predictors, and Prevention

📘 Overview
Hospital readmissions among diabetes patients are both **costly** and often **preventable**.  
This project uses data science and machine learning to identify **key predictors of readmission** and **improve healthcare outcomes**.

---

📂 Project Files
| File Name | Description |
|------------|--------------|
| `diabetes_analysis.ipynb` | Main Colab notebook containing data cleaning, visualization, and modeling |
| `diabetic_data.csv` | Dataset (UCI Diabetes 130-US Hospitals) *(optional upload)* |
| `README.md` | Project documentation file |

---

🧠 Objective
To analyze hospital readmission data and predict which patients are more likely to be readmitted, using:
- Descriptive statistics  
- Visual analytics  
- Machine learning models  

---

⚙️ Tools and Libraries
- **Python**
- **Pandas**, **NumPy**
- **Matplotlib**, **Seaborn**
- **Scikit-learn**
- **Google Colab**

---

📊 Analysis Highlights
- Readmission rates analyzed by **age group**, **race**, and **insulin usage**  
- Correlation heatmap between **medical procedures** and **readmission**
- Multiple models compared:
  - Logistic Regression  
  - Random Forest  
  - Gradient Boosting  
  - AdaBoost  
  - Decision Tree  
  - Naive Bayes  
  - KNN  

---

🏆 Model Comparison Summary
| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|-------|-----------|-----------|---------|-----------|----------|
| Random Forest | High | Good | Balanced | 👍 | Best |
| Gradient Boosting | Strong | Good | Stable | 👍 | Excellent |
| Logistic Regression | Simple | Fast | Reliable | ✅ | Good |

---

💡 Key Findings
- **Older age groups** show higher readmission rates.  
- **Insulin usage** and **HbA1c levels** are strong predictors.  
- **Random Forest** achieved the best performance overall.  

---

🚀 How to Run
1. Open the notebook in Google Colab or Jupyter.  
2. Upload `diabetic_data.csv`.  
3. Run all cells step-by-step.  
4. View output plots and model results.


👨‍💻 Author
**Muhammad Umar Zahid**  
MS Data Science — *Air University Islamabad*  
📅 Year: 2025

## 🪪 License
MIT License — Free for educational and research
