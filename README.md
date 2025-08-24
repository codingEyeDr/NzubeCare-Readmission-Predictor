# 🏥 Hospital Readmission Prediction

This project predicts the likelihood of **patient hospital readmission** using machine learning. By analyzing patient demographics, hospital details, test results, medications, and medical history, the system helps hospitals identify high-risk patients early, reduce unnecessary costs, and improve patient outcomes.

---

## 📌 Project Overview

Hospital readmissions are costly and often preventable. Using machine learning, this project builds a predictive system to flag patients at **high risk of being readmitted**.

The project workflow includes:

1. **Data Preprocessing:** Cleaning missing values, mapping IDs into meaningful categories (`IDS_mapping.csv`), encoding features, and scaling.
2. **Handling Class Imbalance:** Applied **SMOTE** to oversample minority (readmitted) cases.
3. **Model Training:** Trained multiple models — Logistic Regression, Random Forest, XGBoost, LightGBM.
4. **Model Selection:** Chose the best-performing model (LightGBM).
5. **Deployment:** Developed an interactive **Streamlit app** where users can adjust the probability threshold (via slider) and visualize predictions.

---

## 🔍 Key Highlights

* ✅ **Multiple models tested**: Logistic Regression, Random Forest, XGBoost, LightGBM
* ✅ **Best model: LightGBM**

  * **PR-AUC ≈ 0.19** → Prioritized because the dataset is **imbalanced** (most patients are not readmitted).
  * **ROC-AUC ≈ 0.65** → Shows the model captures meaningful patterns beyond random guessing.
* ✅ **Focus on PR-AUC**: Ensures the model emphasizes **catching true readmissions**, which is crucial in healthcare.
* ✅ **User-adjustable threshold**: Users can fine-tune the sensitivity of predictions via a Streamlit slider.

---

## 🛠 Tech Stack & Methods

* **Languages & Libraries**: Python, Pandas, NumPy, Scikit-learn, LightGBM, XGBoost, Matplotlib, Seaborn, Imbalanced-learn, Streamlit
* **Feature Engineering**:

  * One-Hot Encoding & Label Encoding
  * Standard Scaling
  * **SMOTE** for class balancing
* **Model Optimization**:

  * Hyperparameter tuning (GridSearchCV, RandomizedSearchCV)
* **Evaluation Metrics**:

  * **ROC-AUC** → General separation ability
  * **PR-AUC** → Crucial for imbalanced datasets

---

## 📂 Project Structure

```bash
├── Hospital_Readmission_Full_Updated.ipynb   # Full training notebook
├── best_model.pkl                            # Saved best model (LightGBM)
├── expected_columns.csv                      # Feature schema for inference                          # Mapping of IDs → readable categories
├── app.py                                    # Streamlit app for deployment
├── requirements.txt                          # Dependencies
└── README.md                                 # Project documentation
```

---

## 🚀 How to Run

1. **Clone the repo**

   ```bash
   git clone https://github.com/your-username/hospital-readmission-prediction.git
   cd hospital-readmission-prediction
   ```

2. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Streamlit app**

   ```bash
   streamlit run app.py
   ```

---

## 🌍 Impact

This project demonstrates how AI and data science can:
✔️ Identify **high-risk patients early**
✔️ Reduce **avoidable readmissions and healthcare costs**
✔️ Improve **patient outcomes and satisfaction**

---

## 📊 Results & Insights

* The dataset was **heavily imbalanced** (few readmissions vs. many non-readmissions).
* Models performed better when **PR-AUC** was prioritized.
* LightGBM outperformed other models in capturing **rare readmission events**.

---

## 🔮 Future Work

* Expand dataset with more real-world hospital data
* Incorporate **temporal features** (time since last visit, medication changes, etc.)
* Experiment with **deep learning models** (RNNs for sequential medical data)
* Deploy as a **web API** for integration with hospital systems

---

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-app-red)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 👨‍⚕️ Author

**Dr. Nzube Anthony Anyanwu**

* 👁️ Optometrist | Full-stack Data Scientist | AI & Machine Learning Engineer
* 🌐 [LinkedIn](https://www.linkedin.com/in/dr-nzube-anthony-anyanwu) | [GitHub](https://github.com/codingEyeDr)

---

✨ *This project combines healthcare expertise and machine learning to tackle one of the most pressing challenges in hospital management: avoidable readmissions.*