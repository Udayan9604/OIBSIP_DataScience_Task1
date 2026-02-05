# Iris Flower Classification 🌸

## 📌 Project Overview
This project applies machine learning techniques to classify Iris flowers into three species (*setosa, versicolor, virginica*) based on their sepal and petal measurements. The solution moves beyond basic classification by implementing a **Model Comparison Pipeline** and **Principal Component Analysis (PCA)** for dimensionality reduction and visualization.

## 📊 Dataset
- **Source:** Iris Dataset (Scikit-learn / Kaggle)
- **Features:** Sepal Length, Sepal Width, Petal Length, Petal Width
- **Target:** Species (Setosa, Versicolor, Virginica)

## 🛠 Tech Stack
- **Language:** Python 3.8+
- **Libraries:**
  - `pandas`, `numpy` (Data Manipulation)
  - `matplotlib`, `seaborn` (Visualization)
  - `scikit-learn` (Machine Learning, PCA, Pipelines)

## ⚙️ Methodology
1. **Data Preprocessing:** Loaded data and checked for consistency.
2. **EDA (Exploratory Data Analysis):** Used **Pairplots** to visualize clusters and relationships between features.
3. **Dimensionality Reduction:** Applied **PCA (Principal Component Analysis)** to project 4D feature space into 2D for visualization.
4. **Model Selection:** Compared multiple algorithms:
   - *K-Nearest Neighbors (KNN)*
   - *Logistic Regression*
   - *Random Forest Classifier*
5. **Evaluation:** Selected the best performing model based on **Accuracy Score** and analyzed errors using a **Confusion Matrix**.

## 📈 Key Results
- **Best Model:** K-Nearest Neighbors (KNN) / Logistic Regression
- **Accuracy:** ~96-100%
- **Visuals:** Generated PCA scatter plots and Confusion Matrix heatmaps to validate class separation.

## 📂 File Structure
- `task1_iris.py`: Main script containing the classification pipeline.
- `Iris.csv`: Dataset file.
- `task1_visual_pairplot.png`: Feature comparison visualization.
- `task1_confusion_matrix.png`: Model performance heatmap.

---
*Submitted by Udayan Dattatray Dusane for the Oasis Infobyte Data Science Internship (OIBSIP).*