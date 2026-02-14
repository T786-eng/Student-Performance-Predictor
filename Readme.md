# Student Performance Prediction 🎓

This project implements a **Linear Regression** model to predict a student's performance index based on academic and lifestyle factors. It demonstrates a complete machine learning workflow, from data preprocessing to model evaluation and visualization.

---

## 📊 Features
* **Automated Preprocessing**: Converts categorical data (Extracurricular Activities) into numerical format using binary mapping.
* **Supervised Learning**: Utilizes Scikit-learn's `LinearRegression` to identify patterns between study habits and grades.
* **Performance Metrics**: Calculates **Mean Squared Error (MSE)** and **R-squared (R²)** scores to validate prediction accuracy.
* **Visual Analysis**: Automatically generates and saves a scatter plot (`student_performance_graph.png`) comparing actual vs. predicted values.

---

## 🛠️ Tech Stack
* **Language**: Python
* **Libraries**: 
    * `Pandas` (Data manipulation)
    * `NumPy` (Numerical operations)
    * `Scikit-learn` (Machine Learning)
    * `Matplotlib` (Data visualization)

---

## 🚀 How to Run
1. Ensure you have the dataset `Student_Performance.csv` in the root directory.
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib scikit-learn
   ```

3. Execute the script:
   ```bash
   python main.py
   ```

